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


