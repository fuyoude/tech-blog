# MPLS VPN 基础

## 11.互联网访问实验

### 11.1 网络拓扑图

我们以下面的拓扑图为例，讲解如果运营商公网有互联网出口，如何让客户通过私网访问互联网。

<div align="center">
    <img src="mpls_static/81.png" width="750"/>
</div>

在上述网络拓扑中，AR1（CE1）和 AR11（CE2）分别代表 A 公司和 B 公司，属于 VPN A 和 VPN B。AR2 作为运营商的 PE 路由器，在其上创建两个相互独立的 VPN 实例 vpna 和 vpnb。AR3 为运营商骨干网中的中间路由器，AR4 为 Internet 出口路由器，通过其 Loopback11 接口地址 **`144.4.4.4/24`** 来模拟 Internet 中的业务地址。运营商骨干网运行 OSPF 路由协议，PE 与 CE 之间也运行 OSPF 协议。其中 AR2 上的 OSPF 2 和 OSPF 3 分别绑定 VPN 实例 vpna 和 vpnb。

本次实验需要实现以下组网需求：**<font color="red">VPN A 中的用户（CE1/AR1）能够访问 Internet，而 VPN B 中的用户（CE2/AR11）无法访问 Internet</font>**，同时 VPN A 和 VPN B 之间仍然保持隔离。

### 11.2 路由配置

AR2 的路由配置如下所示：

```java{.line-numbers}
#
 sysname AR2
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:1
  vpn-target 111:1 export-extcommunity
  vpn-target 111:1 import-extcommunity
#
ip vpn-instance vpnb
 ipv4-family
  route-distinguisher 100:2
  vpn-target 222:2 export-extcommunity
  vpn-target 222:2 import-extcommunity
#
mpls lsr-id 10.1.2.2
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 172.16.12.2 255.255.255.0 
#
interface GigabitEthernet0/0/1
 ip binding vpn-instance vpnb
 ip address 172.16.211.2 255.255.255.0 
#
interface GigabitEthernet0/0/2
 ip address 10.1.23.2 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.2.2 255.255.255.255 
#
bgp 100
 router-id 10.1.2.2
 undo default ipv4-unicast
 peer 10.1.4.4 as-number 100 
 peer 10.1.4.4 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  peer 10.1.4.4 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.4.4 enable
 #
 ipv4-family vpn-instance vpna 
  import-route ospf 2
 #
 ipv4-family vpn-instance vpnb 
  import-route ospf 3
#
ospf 1 router-id 2.2.2.2 
 area 0.0.0.0 
  network 10.1.2.2 0.0.0.0 
  network 10.1.23.0 0.0.0.255 
#
ospf 2 router-id 2.2.2.2 vpn-instance vpna
 area 0.0.0.0 
  network 172.16.12.0 0.0.0.255 
#
ospf 3 router-id 2.2.2.2 vpn-instance vpnb
 area 0.0.0.0 
  network 172.16.211.0 0.0.0.255 
#
```

AR4 的路由配置如下所示：

```java{.line-numbers}
#
 sysname AR4
#
mpls lsr-id 10.1.4.4
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.34.4 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.4.4 255.255.255.255 
#
interface LoopBack11
 ip address 144.4.4.4 255.255.255.255 
#
bgp 100
 router-id 10.1.4.4
 undo default ipv4-unicast
 peer 10.1.2.2 as-number 100 
 peer 10.1.2.2 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 10.1.2.2 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.2.2 enable
#
ospf 1 router-id 4.4.4.4 
 area 0.0.0.0 
  network 10.1.4.4 0.0.0.0 
  network 10.1.34.0 0.0.0.255 
```

### 11.3 路由泄露

在完成上述基础路由配置之后，AR1 没有办法访问互联网。因此，首先在 AR4 上做如下配置，由于 AR4 本身并不存在默认路由，因此这里需要使用 always 参数，强制 AR4 向运营商的 OSPF 域（公网）发布默认路由。

```java{.line-numbers}
ospf 1
 default-route-advertise always
quit
```

在 AR2 上查看公网 public 的路由表，发现 AR2 已经学习到了 AR4 的去往互联网的默认路由。但是在 AR2 的 vpna IP 路由表中没有找到默认路由，因此 VPN A 的用户无法访问互联网。

```java{.line-numbers}
[AR2]display ip routing-table 144.4.4.4
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
        0.0.0.0/0   O_ASE   150  1           D   10.1.23.3       GigabitEthernet0/0/2
[AR2]display ip routing-table vpn-instance vpna 144.4.4.4
[AR2]
```

为了实现组网需求，需要将将公网默认路由泄漏到 vpna 中。AR2 的路由配置如下所示：

```java{.line-numbers}
ip route-static vpn-instance vpna 0.0.0.0 0 10.1.4.4 public
```

这个配置表明在 VPN 实例 vpna 的私网路由表中配置一条缺省路由，指定下一跳为 **`10.1.4.4`**，并且要求设备 **<font color="red">在公网路由表（public）中对该下一跳地址进行路由迭代，而不是在 vpna 的私网路由表中进行迭代</font>**。所谓迭代也就是拿着配置的逻辑下一跳 **`10.1.4.4`**，到公网路由表（public）中进行匹配，找到对应路由，获取其下一跳和出接口。

```java{.line-numbers}
[AR2]display ip routing-table vpn-instance vpna 144.4.4.4
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpna
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
        0.0.0.0/0   Static  60   0          RD   10.1.4.4        GigabitEthernet0/0/2
```

此时虽然 AR2 的 vpna IP 路由表中已经具有默认路由，但是 AR1 还没有学习到这条路由，VPNA 的用户还是访问不了互联网。因此还要继续在 AR2 上配置 **`default-route-advertise`**。

```java{.line-numbers}
[AR2-ospf-2]display ospf 2 lsdb 

	 OSPF Process 2 with Router ID 2.2.2.2
		 Link State Database 

		         Area: 0.0.0.0
 Type      LinkState ID    AdvRouter          Age  Len   Sequence   Metric
 Router    2.2.2.2         2.2.2.2            951  36    80000006       1
 Router    1.1.1.1         1.1.1.1            962  48    80000008       1
 Network   172.16.12.2     2.2.2.2            951  32    80000004       0
 	
[AR2-ospf-2]display ospf 2 lsdb 
	 OSPF Process 2 with Router ID 2.2.2.2
		 Link State Database 

		         Area: 0.0.0.0
 Type      LinkState ID    AdvRouter          Age  Len   Sequence   Metric
 Router    2.2.2.2         2.2.2.2            962  36    80000006       1
 Router    1.1.1.1         1.1.1.1            973  48    80000008       1
 Network   172.16.12.2     2.2.2.2            962  32    80000004       0
 
		 AS External Database
 Type      LinkState ID    AdvRouter          Age  Len   Sequence   Metric
 External  0.0.0.0         2.2.2.2              3  36    80000001       1
```

接着查看 AR1 的 IP 路由表，发现 AR1 已经学习到了默认路由。但是 AR1 还是无法 ping 通互联网，这是因为虽然已经具有去程路由，但 AR4 的公网路由表中还没有访问 **`172.16.1.1`** 的回程路由。

```java{.line-numbers}
<AR1>display ip routing-table 144.4.4.4
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
        0.0.0.0/0   O_ASE   150  1           D   172.16.12.2     GigabitEthernet0/0/0
```

为了让 AR4 能够将应答报文返回给 AR1，需要在 AR2 的公网 IP 路由表中配置一条访问 VPN A 用户网络的静态路由。并且将这个静态路由引入到运营商 OSPF 公网中。

```java{.line-numbers}
ip route-static 172.16.1.0 24 vpn-instance vpna 172.16.1.1
ospf 1
 import-route static
```

上述静态路由的原始下一跳为 **`172.16.1.1`**，设备需要在 vpna IP 路由表中对该下一跳进行路由迭代，最终获得实际下一跳 **`172.16.12.1`** 和出接口 **`GE0/0/0`**。**AR2 将该静态路由引入公网 OSPF 1 后，生成描述 **`172.16.1.0/24`** 的 Type5 LSA，使 AR3 和 AR4 获得访问 VPN A 用户网络的回程路由**。此时，AR4 的公网路由表中已经具有访问 VPN A 用户网络的回程路由，AR1 也可以 ping 通互联网。

```java{.line-numbers}
<AR1>ping -a 172.16.1.1 144.4.4.4
  PING 144.4.4.4: 56  data bytes, press CTRL_C to break
    Reply from 144.4.4.4: bytes=56 Sequence=1 ttl=253 time=50 ms
    Reply from 144.4.4.4: bytes=56 Sequence=2 ttl=253 time=30 ms
    Reply from 144.4.4.4: bytes=56 Sequence=3 ttl=253 time=30 ms
    Reply from 144.4.4.4: bytes=56 Sequence=4 ttl=253 time=30 ms
    Reply from 144.4.4.4: bytes=56 Sequence=5 ttl=253 time=30 ms

  --- 144.4.4.4 ping statistics ---
    5 packet(s) transmitted
    5 packet(s) received
    0.00% packet loss
    round-trip min/avg/max = 30/34/50 ms
```

### 11.4 控制层面

为了实现 VPN A 中的用户与 Internet 之间的互通，需要解决两个方向可达性问题：一方面，需要使 VPN A 中的用户获得访问 Internet 的默认路由；另一方面，需要使公网设备获得访问 VPN A 用户网络的回程路由。

#### 11.4.1 公网默认路由的通告

首先，AR4 通过公网 OSPF 1 进程下的 **`default-route-advertise always`** 命令，生成描述默认路由 **`0.0.0.0/0`** 的 Type5 LSA，并在公网 OSPF 路由域中进行泛洪。AR3 和 AR2 接收到该 LSA 后，将相应的 OSPF 外部路由（**`0.0.0.0/0`**）安装到各自的公网 IP 路由表中。

此时，虽然 AR2 的公网 IP 路由表中已经存在访问 Internet 的默认路由，但是由于 Public 和 vpna 相互隔离，因此 vpna 实例无法直接使用该默认路由。为了实现 vpna 中的用户访问 Internet，在 AR2 上配置跨路由表静态路由 **`ip route-static vpn-instance vpna 0.0.0.0 0 10.1.4.4 public`**。该命令在 vpna IP 路由表中创建了一条默认路由，并指定其下一跳 **`10.1.4.4`** 在公网 IP 路由表中进行递归解析。由于 AR2 已经通过公网 OSPF 1 学习到了 **`10.1.4.4/32`** 路由，因此可以进一步解析出实际下一跳 **`10.1.23.3`** 和出接口 **`GE0/0/2`**。

随后，AR2 通过 OSPF 2 进程（绑定了 vpna 实例）下的 **`default-route-advertise`** 命令，生成描述默认路由的 Type5 LSA，并通告给 AR1。至此，VPN A 中的用户已经具备访问 Internet 的去程路由。具体的过程如下所示：

<div align="center">
    <img src="mpls_static/82.png" width="450"/>
</div>

#### 11.4.2 私网业务路由的通告

首先，AR1 通过 OSPF 2 向 AR2 通告其 Loopback0 接口对应的 **`172.16.1.1/32`** 路由。由于 AR2 的 **`GE0/0/0`** 接口绑定了 vpna 实例，因此该路由经过路由计算及优选后，被安装到 AR2 的 vpna IP 路由表中。

为了使公网设备获得访问 VPN A 用户网络的回程路由，在 AR2 上配置跨路由表静态路由 **`ip route-static 172.16.1.0 255.255.255.0 vpn-instance vpna 172.16.1.1`**，该命令在公网 IP 路由表中创建了一条目的网段为 **`172.16.1.0/24`** 的静态路由，并指定其下一跳 **`172.16.1.1`** 在 vpna 实例中进行递归解析。

由于 AR2 的 vpna IP 路由表中已经存在通过 OSPF 2 学习到的 **`172.16.1.1/32`** 路由，因此该静态路由能够通过递归解析，最终获得实际下一跳 **`172.16.12.1`** 和出接口 **`GE0/0/0`**。具体的过程如下所示：

<div align="center">
    <img src="mpls_static/83.png" width="450"/>
</div>

### 11.5 数据层面

这里以 AR1 的 Loopback0 接口地址 **`172.16.1.1`** 访问 AR4 的 Loopback11 接口地址 **`144.4.4.4`** 为例，分析 ICMP 请求送达 AR4 的过程。

第 1 步是 AR1 将报文转发给 AR2，AR1 根据报文的目的 IP 地址查询 FIB 表，匹配到通过 OSPF 2 学习到的默认路由 **`0.0.0.0/0`**，该路由对应的下一跳为 **`172.16.12.2`**，出接口为 **`GE0/0/0`**。

```java{.line-numbers}
<AR1>display fib 144.4.4.4
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
0.0.0.0/0          172.16.12.2     DGU   t[6550]       GE0/0/0        0x0
```

第 2 步是 AR2 实现从私网到公网的报文转发，AR2 从 **`GE0/0/0`** 接口接收到该 IP 报文后，由于该接口绑定了 VPN 实例 vpna，因此 AR2 直接查询 vpna FIB 表。AR2 匹配到之前建立的跨路由表默认路由，在控制层面，该静态默认路由的原始下一跳 **`10.1.4.4`** 已经通过公网 IP 路由表完成递归解析，并获得了实际下一跳 **`10.1.23.3`** 和出接口 **`GE0/0/2`**。

通过查看 AR2 上 vpna 的 FIB 表，可以发现该表项对应的 TunnelID 为 0x0，LspToken 为 0x0，说明该表项并没有关联 MPLS LSP 隧道。因此，虽然 AR2 与 AR4 之间已经建立了 LDP LSP，但是本次报文并不会通过该 LSP 进行转发。

```java{.line-numbers}
<AR2>display fib vpn-instance vpna 144.4.4.4
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
0.0.0.0/0          10.1.23.3       GSU   t[6509]       GE0/0/2        0x0
<AR2>display ip routing-table 10.1.4.4
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.4.4/32  OSPF    10   2           D   10.1.23.3       GigabitEthernet0/0/2
<AR2>display fib vpn-instance vpna 144.4.4.4 verbose 
  Route Entry Count: 1
 Destination: 0.0.0.0             Mask     : 0.0.0.0             
 Nexthop    : 10.1.23.3           OutIf    : GigabitEthernet0/0/2
 LocalAddr  : 10.1.23.2           LocalMask: 0.0.0.0             
 Flags      : GSU                 Age      : 2487sec             
 ATIndex    : 0                   Slot     : 0                   
 LspFwdFlag : 0                   LspToken : 0x0                 
 InLabel    : NULL                OriginAs : 0  
```

>**<font color="red">需要注意的是，下一跳的递归解析主要在控制层面完成，而不是每收到一个数据报文，都重新在公网 RIB 中进行一次路由递归</font>**。

第 3 步是 AR3 将报文转发给 AR4。AR3 从 **`GE0/0/0`** 接口接收到报文后，根据目的 IP 地址 **`144.4.4.4`** 查询公网 FIB 表，匹配到通过公网学习到的默认路由 **`0.0.0.0/0`**。因此 AR3 将报文转发给 AR4。

```java{.line-numbers}
<AR3>display fib 144.4.4.4
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
0.0.0.0/0          10.1.34.4       DGU   t[6363]       GE0/0/1        0x0
```

第 4 步 AR4 接收并处理报文。

## 12.hub-spoke 组网实验

### 12.1 网络拓扑图

本实验采用 Hub-Spoke（中心—分支）组网架构，其中，AR1 和 AR5 是两个分支站点的 Spoke-CE，AR2 和 AR4 为连接分支站点的 Spoke-PE，AR6 作为中心站点的 Hub-PE，AR7 是 Hub-CE。**<font color="red">AR3 位于 MPLS VPN 骨干网络的中心位置，在数据平面承担 P 路由器的 MPLS 标签转发功能，在控制平面同时承担 VPNv4 路由反射器的功能</font>**，AR2、AR4 和 AR6 均为 AR3 的 RR Client。

<div align="center">
    <img src="mpls_static/84.png" width="850"/>
</div>

上述拓扑图中的红色区域为 MPLS VPN Backbone，内部运行 OSPF Area 0、MPLS LDP 和 AS 100 的 MP-IBGP。其中，公网 OSPF 负责运营商设备之间的 IP 可达性，MPLS LDP 负责为公网 FEC 分配标签并建立公网 LSP，而 MP-BGP 则负责在不同 PE 之间传递 VPNv4 路由。黄色区域为客户侧网络，所有 PE-CE 之间均运行 OSPF 路由协议。

### 12.2 路由器配置

AR2 的配置如下所示：

```java{.line-numbers}
#
 sysname AR2
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:2
  vpn-target 100:1 export-extcommunity
  vpn-target 100:2 import-extcommunity
#
mpls lsr-id 10.1.2.2
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 192.168.12.2 255.255.255.0 
#
interface GigabitEthernet0/0/1
 ip address 10.1.23.2 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.2.2 255.255.255.255 
#
bgp 100
 router-id 10.1.2.2
 undo default ipv4-unicast
 peer 10.1.3.3 as-number 100 
 peer 10.1.3.3 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  peer 10.1.3.3 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.3.3 enable
 #
 ipv4-family vpn-instance vpna 
  import-route ospf 100
#
ospf 1 router-id 2.2.2.2 
 area 0.0.0.0 
  network 10.1.2.2 0.0.0.0 
  network 10.1.23.0 0.0.0.255 
#
ospf 100 router-id 2.2.2.2 vpn-instance vpna
 import-route bgp
 domain-id 0.0.0.10
 area 0.0.0.0 
  network 192.168.12.0 0.0.0.255 
```

AR3 的配置如下所示：

```java{.line-numbers}
#
 sysname AR3
#
mpls lsr-id 10.1.3.3
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.23.3 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip address 10.1.34.3 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/2
 ip address 10.1.36.3 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.3.3 255.255.255.255 
#
bgp 100
 router-id 10.1.3.3
 undo default ipv4-unicast
 peer 10.1.2.2 as-number 100 
 peer 10.1.2.2 connect-interface LoopBack0
 peer 10.1.4.4 as-number 100 
 peer 10.1.4.4 connect-interface LoopBack0
 peer 10.1.6.6 as-number 100 
 peer 10.1.6.6 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  peer 10.1.2.2 enable
  peer 10.1.4.4 enable
  peer 10.1.6.6 enable
 # 
 ipv4-family vpnv4
  undo policy vpn-target
  peer 10.1.2.2 enable
  peer 10.1.2.2 reflect-client
  peer 10.1.4.4 enable
  peer 10.1.4.4 reflect-client
  peer 10.1.6.6 enable
  peer 10.1.6.6 reflect-client
#
ospf 1 router-id 3.3.3.3 
 area 0.0.0.0 
  network 10.1.3.3 0.0.0.0 
  network 10.1.23.0 0.0.0.255 
  network 10.1.34.0 0.0.0.255 
  network 10.1.36.0 0.0.0.255 
```

当 RR R3 没有配置 VPN 实例时，需要使用 **`undo policy vpn-target`** 关闭基于 RT 的 VPN 路由接收过滤功能，否则无法正常接收并反射相应的 VPNv4 路由。**<font color="red"> 因为华为设备默认开启基于 RT 的 VPN 路由接收过滤功能，如果设备没有配置 VPN 实例，或者没有能够匹配所接收 VPNv4 路由的 Import RT，那么在默认过滤机制下，相应的 VPNv4 路由就会被丢弃</font>**。AR4 发布的 VPNv4 路由携带 **`Export RT 100:1`**，但是 AR3 没有配置任何 VPN 实例，也就没有能够匹配的 Import RT，因此该路由被过滤，无法继续反射给 AR6，会造成 AR1 和 AR5 无法互通。

AR4 的配置如下所示：

```java{.line-numbers}
#
 sysname AR4
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:4
  vpn-target 100:1 export-extcommunity
  vpn-target 100:2 import-extcommunity
#
mpls lsr-id 10.1.4.4
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.34.4 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip binding vpn-instance vpna
 ip address 192.168.45.4 255.255.255.0 
#
interface LoopBack0
 ip address 10.1.4.4 255.255.255.255 
#
bgp 100
 router-id 10.1.4.4
 undo default ipv4-unicast
 peer 10.1.3.3 as-number 100 
 peer 10.1.3.3 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  peer 10.1.3.3 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.3.3 enable
 #
 ipv4-family vpn-instance vpna 
  import-route ospf 100
#
ospf 1 router-id 4.4.4.4 
 area 0.0.0.0 
  network 10.1.4.4 0.0.0.0 
  network 10.1.34.0 0.0.0.255 
#
ospf 100 router-id 4.4.4.4 vpn-instance vpna
 import-route bgp
 domain-id 0.0.0.10
 area 0.0.0.0 
  network 192.168.45.0 0.0.0.255 
```

AR6 的配置如下所示：

```java{.line-numbers}
#
 sysname AR6
#
ip vpn-instance hub-in
 ipv4-family
  route-distinguisher 100:61
  vpn-target 100:1 import-extcommunity
#
ip vpn-instance hub-out
 ipv4-family
  route-distinguisher 100:62
  vpn-target 100:2 export-extcommunity
#
mpls lsr-id 10.1.6.6
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.36.6 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip binding vpn-instance hub-out
 ip address 192.168.167.6 255.255.255.0 
#
interface GigabitEthernet0/0/2
 ip binding vpn-instance hub-in
 ip address 192.168.67.6 255.255.255.0 
#
interface LoopBack0
 ip address 10.1.6.6 255.255.255.255 
#
bgp 100
 router-id 10.1.6.6
 undo default ipv4-unicast
 peer 10.1.3.3 as-number 100 
 peer 10.1.3.3 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 10.1.3.3 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.3.3 enable
 #
 ipv4-family vpn-instance hub-out 
  import-route ospf 200
#
ospf 1 router-id 6.6.6.6 
 area 0.0.0.0 
  network 10.1.6.6 0.0.0.0 
  network 10.1.36.0 0.0.0.255 
#
ospf 100 router-id 6.6.6.6 vpn-instance hub-in
 import-route bgp
 domain-id 0.0.0.10
 area 0.0.0.0 
  network 192.168.67.0 0.0.0.255 
#
ospf 200 router-id 6.6.6.6 vpn-instance hub-out
 domain-id 0.0.0.10
 vpn-instance-capability simple
 area 0.0.0.0 
  network 192.168.167.0 0.0.0.255 
```

### 12.3 控制层面

AR5 作为 Spoke-CE，通过 Type1 LSA 描述自身的 Loopback1 地址 **`192.168.5.5/32`**。AR4 从 **`GE0/0/1`** 接口（绑定了 VPN 实例 A）收到该 LSA，因此该路由被安装到 AR4 VRF A 的路由表中，下一跳为 **`192.168.45.5`**。AR4 将该路由引入到 BGP 中，并且转换为 VPNv4 路由，添加 RD、Export RT，分配私网标签 1027，通过 MP-IBGP 发布给 AR3，并将自身公网 Loopback 地址 **`10.1.4.4`** 作为 BGP Next Hop。

```java{.line-numbers}
<AR4>display bgp vpnv4 all routing-table 192.168.5.5
 BGP local router ID : 10.1.4.4
 Local AS number : 100
 Total routes of Route Distinguisher(100:4): 1
 BGP routing table entry information of 192.168.5.5/32:
 Imported route. 
 Label information (Received/Applied): NULL/1027
 From: 0.0.0.0 (0.0.0.0)
 Route Duration: 02h52m13s  
 Direct Out-interface: GigabitEthernet0/0/1
 Original nexthop: 192.168.45.5
 Qos information : 0x0
 Ext-Community:RT <100 : 1>, OSPF DOMAIN ID <0.0.0.10 : 0>, 
               OSPF RT <0.0.0.0 : 1 : 0>, OSPF ROUTER ID <4.4.4.4 : 0>
 AS-path Nil, origin incomplete, MED 2, pref-val 0, valid, local, best, select, pre 255
 Advertised to such 1 peers:
    10.1.3.3
```

AR3 作为 VPNv4 RR，将 AR4 发布的 VPNv4 路由反射给 AR2 和 AR6，不修改原有的 RD、RT、BGP Next Hop 和私网标签 1027。

AR4 发布的 VPNv4 路由 **`192.168.5.5/32`** 携带 **`Export RT 100:1`**，而 AR2 的 VRF A 的 Import RT 为 **`100:2`**，由于 RT 不匹配，因此 AR2 无法导入该路由，因此阻止了两个 Spoke 站点之间的直接通信。相反，AR6 的 **`hub-in`** 配置了 **`Import RT 100:1`**，可以正常导入该路由，其 BGP Next Hop 仍为 **`10.1.4.4`**，私网标签 1027 不变，并递归到对应的公网 LDP LSP。

AR6 在 **`hub-in`** 中执行 **`import-route bgp`**，将 VPN 路由重新发布给 AR7。由于原始路由属于 OSPF 内部路由，且各个 PE 都使用相同的 OSPF Domain ID，因此该路由被转换为 Type3 LSA。同时，**`hub-in`** 将 LSA 中的 DN Bit 置为 1，用于防止该路由被其他 PE 再次引入 MP-BGP 而形成环路。

```java{.line-numbers}
<AR6>display ospf 100 lsdb summary 192.168.5.5
	 OSPF Process 100 with Router ID 192.168.67.6
		         Area: 0.0.0.0
		 Link State Database 
  Type      : Sum-Net
  Ls id     : 192.168.5.5
  Adv rtr   : 192.168.67.6  
  Ls age    : 484 
  Len       : 28 
  Options   :  E  DN  
  seq#      : 80000003 
  chksum    : 0xd1e0
  Net mask  : 255.255.255.255
  Tos 0  metric: 2
  Priority  : Low
```

AR7 学习到 **`192.168.5.5/32`** 的 OSPF 区域间路由，其下一跳为 **`192.168.67.6`**，AR7 会将收到的 Type3 LSA 继续泛洪给 hub-out。

>注意这里是 LSA 的泛洪，而不是 LSA 的重新生成，因此 **`Advertising Router`** 保持不变，DN Bit 仍然为 1。

```java{.line-numbers}
<AR7>display ospf 100 lsdb summary 192.168.5.5
	 OSPF Process 100 with Router ID 7.7.7.7
		         Area: 0.0.0.0
		 Link State Database 
  Type      : Sum-Net
  Ls id     : 192.168.5.5
  Adv rtr   : 192.168.67.6  
  Ls age    : 699 
  Len       : 28 
  Options   :  E  DN  
  seq#      : 80000003 
  chksum    : 0xd1e0
  Net mask  : 255.255.255.255
  Tos 0  metric: 2
  Priority  : Medium
```

默认情况下，hub-out 收到 DN Bit 置位的 Type3 LSA 后，将其保存到 LSDB 中，但不会使用该 LSA 计算相应的路由。因此，需要在 hub-out 对应的 OSPF 进程下执行 **`vpn-instance-capability simple`**，关闭对 Type3 LSA 的 DN Bit 检查，使其能够正常学习到 **`192.168.5.5/32`** 的 OSPF 区域间路由。AR6 将 hub-out 中重新学习到的 OSPF 路由引入 MP-BGP，生成新的 VPNv4 路由，添加 RD、Export RT，重新分配私网标签 1032，并将自身公网 Loopback 地址 **`10.1.6.6`** 作为 BGP Next Hop，随后发布给 AR3。

```java{.line-numbers}
<AR6>display bgp vpnv4 all routing-table 192.168.5.5
 Total routes of Route Distinguisher(100:62): 1
 BGP routing table entry information of 192.168.5.5/32:
 Imported route. 
 Label information (Received/Applied): NULL/1032
 From: 0.0.0.0 (0.0.0.0)
 Route Duration: 02h41m44s  
 Direct Out-interface: GigabitEthernet0/0/1
 Original nexthop: 192.168.167.67
 Qos information : 0x0
 Ext-Community:RT <100 : 2>
 AS-path Nil, origin incomplete, MED 4, pref-val 0, valid, local, best, select, pre 255
 Advertised to such 1 peers:
    10.1.3.3
```

AR3 将 AR6 重新生成的 VPNv4 路由反射给 AR2。由于与 AR2 的 **`Import RT 100:2`** 匹配，因此该路由正常导入 VRF A，其 BGP Next Hop 为 **`10.1.6.6`**，私网标签为 1032。最后，AR2 将该 VPN 路由引入 OSPF，生成 Type5 LSA 发布给 AR1，使 AR1 最终学习到 **`192.168.5.5/32`** 路由，下一跳为 **`192.168.12.2`**。

### 12.4 数据层面

AR1 向 **`192.168.5.5`** 发送数据，AR2 收到报文后，由于入接口 **`GE0/0/0`** 绑定了 VRF A，因此查询 VRF A 对应的转发表，其公网标签为 1026，私网标签为 1032，下一跳为 **`10.1.23.3`**。AR2 首先压入私网标签 1032，再压入公网标签 1026，最后通过 **`GE0/0/1`** 接口将报文发送给 AR3。

```java{.line-numbers}
<AR2>display fib vpn-instance vpna 192.168.5.5
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
192.168.5.5/32     10.1.23.3       DGHU  t[1125]       GE0/0/1        0x5
<AR2>display tunnel-info tunnel-id 0x5
Tunnel ID:                    0x5
Tunnel Token:                 5
Type:                         lsp
Destination:                  10.1.6.6
Out Slot:                     0
Instance ID:                  0
Out Interface:                GigabitEthernet0/0/1
Out Label:                    1026
Next Hop:                     10.1.23.3
Lsp Index:                    6149
<AR2>display bgp  vpnv4 vpn-instance vpna routing-table 192.168.5.5

 BGP local router ID : 10.1.2.2
 Local AS number : 100

 VPN-Instance vpna, Router ID 10.1.2.2:
 Paths:   1 available, 1 best, 1 select
 BGP routing table entry information of 192.168.5.5/32:
 Label information (Received/Applied): 1032/NULL
 From: 10.1.3.3 (10.1.3.3)
 Route Duration: 01h33m09s  
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x5
 Original nexthop: 10.1.6.6
 Qos information : 0x0
 Ext-Community:RT <100 : 2>
 AS-path Nil, origin incomplete, MED 4, localpref 100, pref-val 0, valid, internal, best, select, active, pre 255, IGP cost 2
 Originator:  10.1.6.6
 Cluster list: 10.1.3.3
 Not advertised to any peer yet
```

AR3 作为 P 路由器，根据外层公网标签 1026 查询 LFIB。由于 AR6 针对 **`FEC 10.1.6.6/32`** 通告了隐式空标签 3，因此 AR3 执行 PHP 操作，弹出公网标签 1026，保留私网标签 1032，通过 **`GE0/0/2`** 接口将报文发送给 AR6。

```java{.line-numbers}
<AR3>display mpls lsp in-label 1026 verbose
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
  No                  :  1
  VrfIndex            :        
  Fec                 :  10.1.6.6/32
  Nexthop             :  10.1.36.6
  In-Label            :  1026
  Out-Label           :  3
  In-Interface        :  ----------
  Out-Interface       :  GigabitEthernet0/0/2
  LspIndex            :  6150
  Token               :  0x6
  FrrToken            :  0x0
  LsrType             :  Transit
  Outgoing token      :  0x0
  Label Operation     :  SWAP
  Mpls-Mtu            :  ------
  TimeStamp           :  7022sec
  Bfd-State           :  ---
  BGPKey              :  ------
```

AR6 根据私网标签 1032 查询 MPLS 转发表，获得 hub-out 对应的 VPN 转发信息。根据 hub-out 实例的 ip 路由表中的 OSPF 路由，下一跳为 **`192.168.167.67`**，出接口为 **`GE0/0/1`**。随后移除私网标签 1032，将普通 IP 报文发送给 AR7。

```java{.line-numbers}
<AR6>display ip routing-table vpn-instance hub-out 192.168.5.5
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : hub-out
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
    192.168.5.5/32  OSPF    10   4           D   192.168.167.67  GigabitEthernet0/0/1
```

AR7 作为普通 Hub-CE，通过 **`GE0/0/2`** 接口将报文重新发送给 AR6，使报文从 hub-in 实例进入。AR6 从 **`GE0/0/2`** 接口收到报文后，查询 hub-in 对应的私网转发表，匹配到 AR4 原始发布的 VPN 路由，其 BGP Next Hop 为 **`10.1.4.4`**，私网标签为 1027。AR6 首先压入 AR4 分配的私网标签 1027，然后压入 AR3 分配的公网标签 1024，然后将报文发送给 AR3，开始第二段 MPLS VPN 转发。

```java{.line-numbers}
<AR6>display fib vpn-instance hub-in 192.168.5.5
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
192.168.5.5/32     10.1.36.3       DGHU  t[1120]       GE0/0/0        0x5	
<AR6>display tunnel-info tunnel-id 0x5
Tunnel ID:                    0x5
Tunnel Token:                 5
Type:                         lsp
Destination:                  10.1.4.4
Out Slot:                     0
Instance ID:                  0
Out Interface:                GigabitEthernet0/0/0
Out Label:                    1024
Next Hop:                     10.1.36.3
Lsp Index:                    6148
<AR6>display bgp vpnv4 vpn-instance hub-in routing-tabl 192.168.5.5

 BGP local router ID : 10.1.6.6
 Local AS number : 100

 VPN-Instance hub-in, Router ID 10.1.6.6:
 Paths:   1 available, 1 best, 1 select
 BGP routing table entry information of 192.168.5.5/32:
 Label information (Received/Applied): 1027/NULL
 From: 10.1.3.3 (10.1.3.3)
 Route Duration: 01h51m25s  
 Relay Tunnel Out-Interface: GigabitEthernet0/0/0
 Relay token: 0x5
 Original nexthop: 10.1.4.4
 Qos information : 0x0
 Ext-Community:RT <100 : 1>, OSPF DOMAIN ID <0.0.0.10 : 0>, OSPF RT <0.0.0.0 : 1 : 0>, OSPF ROUTER ID <4.4.4.4 : 0>
 AS-path Nil, origin incomplete, MED 2, localpref 100, pref-val 0, valid, internal, best, select, active, pre 255, IGP cost 2
 Originator:  10.1.4.4
 Cluster list: 10.1.3.3
 Not advertised to any peer yet
```

AR3 根据外层公网标签 1024 查询 LFIB。由于 AR4 针对 **`FEC 10.1.4.4/32`** 通告了隐式空标签 3，因此 AR3 再次执行 PHP 操作，弹出公网标签 1024，保留私网标签 1027，通过 **`GE0/0/1`** 接口将报文发送给 AR4。

```java{.line-numbers}
<AR3>display mpls lsp in-label 1024 verbose 
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
  No                  :  1
  VrfIndex            :        
  Fec                 :  10.1.4.4/32
  Nexthop             :  10.1.34.4
  In-Label            :  1024
  Out-Label           :  3
  In-Interface        :  ----------
  Out-Interface       :  GigabitEthernet0/0/1
  LspIndex            :  6146
  Token               :  0x2
  FrrToken            :  0x0
  LsrType             :  Transit
  Outgoing token      :  0x0
  Label Operation     :  SWAP
  Mpls-Mtu            :  ------
  TimeStamp           :  7710sec
  Bfd-State           :  ---
  BGPKey              :  ------
```

AR4 根据私网标签 1027 查询 MPLS 转发表，获得 VRF A 对应的 VPN 转发信息，移除私网标签 1027，将普通 IP 报文发送给 AR5，至此整个数据平面转发过程结束。
