# MPLS VPN Option A 和 Option B

## 一、Option A

### 1.Option A 介绍

OptionA 也叫 VRF-to-VRF 方式，是指 ASBR 之间背靠背相连，**<font color="red">这些 ASBR 同时作为各自 AS 的 PE 路由器，每台 ASBR 把对端 ASBR 看作自己的 CE 设备</font>**。因此，会为每个 VPN 创建一个 VPN 实例，并使用子接口将它们分别绑定到对应的 VPN 实例中。

<div align="center">
    <img src="mpls_static/87.png" width="550"/>
</div>

**因为 OptionA 的 ASBR 之间互为 CE 的关系，所以 ASBR 之间不需要任何标签，不用运行 LDP**。ASBR 之间可以运行多种路由协议，包括 BGP、OSPF 和静态路由。在目前的实际网络中，以静态路由配置为主。从转发角度来看，ASBR 之间特定 VPN 的报文是不带任何标签的纯 IP 转发，类似于 CE 和 PE 之间的转发。上图所示为一个使用 OptionA 的 VPN 网络。

如下图所示，两个 VPN（VPN1 和 VPN2）都需要穿越 AS100 和 AS200，AS100 的 ASBR-1 和 AS200 的 ASBR-2 进行背靠背连接，并建立 eBGP 邻居关系。

<div align="center">
    <img src="mpls_static/88.png" width="600"/>
</div>

站点 VPN1-CE1 的路由 **`161.10.1.0/24`** 先由 VPN1-CE1 路由器通告给 PE1，PE1 将其变成 VPNv4 路由，并为其分配了一个内网标签 L1，然后通告到了 ASBR-1。ASBR-1 将其变成普通 IPv4 路由后通告给 ASBR-2（这里没有为路由分配标签了），ASBR-2 从 VPN 实例的接口收到路由后，再一次将路由变成 VPNv4 路由并为其分配一个内网标签 L2，然后在 AS200 中扩散到其他 PE。

PE3 接收到 VPNv4 路由后，将路由还原成 IPv4 路由，最后通告到 VPN1-CE2。**<font color="red">在每个 AS 内，PE 需要建立到达该 AS 内 ASBR 的 LSP，这通过域内配置的 LDP 协议来完成，在 ASBR 之间不需要配置 LDP</font>**。

<div align="center">
    <img src="mpls_static/89.png" width="600"/>
</div>

上图是 OptionA 的数据转发过程，Ly 是 AS100 内 ASBR-1 到 PE1 的公网标签，Lx 是 AS200 内 PE3 到 ASBR-2 的公网标签，L1 和 L2 分别是 AS100 和 AS200 的私网标签。

OptionA 优点：简单也是实用的，因为在 ASBR 之间不需要运行 MPLS，**<font color="red">所以不要扩展协议和做特殊的配置，属于天然支持</font>**。在需要跨域的 VPN 数量比较少的情况下可以考虑使用。

OptionA 缺点：**ASBR 需要为每个 VPN 创建一个 VPN 实例**，需要管理和维护所有 VPN 路由，如果 VPN 数量众多，将导致 ASBR 的 VPNv4 路由表空间过于庞大，资源开销大。如果跨多个域，配置的工作量很大，扩展性太差。

### 2.网络拓扑

我们使用如下所示的拓扑图，来演示 OptionA 的配置和数据转发过程，实验的具体需求是某企业的两个站点分别接入不同运营商的 MPLS VPN 骨干网，其中运营商 A 使用 AS 234，运营商 B 使用 AS 567。通过跨域 MPLS VPN Option A 实现两个站点之间的私网通信，具体需求如下：

- 两个 AS 内部分别运行 OSPF 和 MPLS LDP，建立各自独立的公网 LSP。
- **<font color="red">AS 内部的 PE 与 ASBR-PE 之间通过 MP-iBGP 交换 VPNv4 路由</font>**。
- AR2、AR4、AR5、AR7 分别创建 VPN 实例 vpna。
- AR4 与 AR5 之间采用 **`VRF-to-VRF`** 互联方式，通过 eBGP 交换普通 IPv4 单播路由。
- AR1 与 AR2、AR7 与 AR8 之间运行 OSPF，实现 PE-CE 路由交换。
- 最终实现 AR1 的 **`10.1.1.1/32`** 与 AR8 的 **`10.1.8.8/32`** 双向通信。

<div align="center">
    <img src="mpls_static/90.png" width="850"/>
</div>

上述网络拓扑图的逻辑图如下所示：

<div align="center">
    <img src="mpls_static/91.png" width="500"/>
</div>

### 3.实验配置

#### 3.1 AR4 和 AR5 配置

AR4 的配置如下所示：

```java{.line-numbers}
#
 sysname AR4
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 234:4
  vpn-target 234:234 export-extcommunity
  vpn-target 234:234 import-extcommunity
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
 ip address 10.1.45.4 255.255.255.0 
#
interface LoopBack0
 ip address 10.1.4.4 255.255.255.255 
#
bgp 234
 router-id 10.1.4.4
 undo default ipv4-unicast
 peer 10.1.2.2 as-number 234 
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
 ipv4-family vpn-instance vpna 
  peer 10.1.45.5 as-number 567 
#
ospf 1 router-id 10.1.4.4 
 area 0.0.0.0 
  network 10.1.4.4 0.0.0.0 
  network 10.1.34.0 0.0.0.255 
```

AR5 的配置如下所示：

```java{.line-numbers}
#
 sysname AR5
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 567:5
  vpn-target 567:567 export-extcommunity
  vpn-target 567:567 import-extcommunity
#
mpls lsr-id 10.1.5.5
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.1.45.5 255.255.255.0 
#
interface GigabitEthernet0/0/1
 ip address 10.1.56.5 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.5.5 255.255.255.255 
#
bgp 567
 router-id 10.1.5.5
 undo default ipv4-unicast
 peer 10.1.7.7 as-number 567 
 peer 10.1.7.7 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 10.1.7.7 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.7.7 enable
 #
 ipv4-family vpn-instance vpna 
  peer 10.1.45.4 as-number 234 
#
ospf 1 router-id 10.1.5.5 
 area 0.0.0.0 
  network 10.1.5.5 0.0.0.0 
  network 10.1.56.0 0.0.0.255 
```

#### 3.2 VPNv4 和 BGP IPv4 路由表

在传统 MPLS L3VPN 中，**<font color="red">一台 PE 路由器在逻辑上维护设备级的 BGP VPNv4 路由表/地址族，同时为不同的 VPN 实例分别维护各自的 BGP IPv4 路由表及 IP 路由表</font>**。PE 上的 VPNv4 路由表和 VPN 实例的 BGP IPv4 路由表之间的逻辑关系如下：

<div align="center">
    <img src="mpls_static/86.png" width="500"/>
</div>

如上图所示，假设 AR4（PE）上存在 vpna 和 vpnb 两个 VPN 实例，两个 VPN 实例中的客户均使用 **`10.1.1.1/32`** 地址。在 PE 之间通过 MP-BGP 传递客户路由时，为 IPv4 前缀添加不同的 RD，将其转换为 VPNv4 路由，从而使这两条路由能够同时存在于 PE 的 BGP VPNv4 路由表中。BGP VPNv4 路由表依据路由携带的 RT 属性（**`234:1`** 和 **`234:2`**），精准交叉导入到对应 VPN 实例的 BGP IPv4 路由表（**`ipv4-family vpn-instance`**）中，同时剥离 RD 还原为纯 IPv4 路由。各 VRF 内的 BGP IPv4 路由表独立完成路由优选后，将最优路由安装至各自独立的 VRF IP 路由表（RIB）。

BGP VPNv4 路由表主要用于维护和交换 VPNv4 路由，**<font color="red">其作用范围是设备的 BGP VPNv4 地址族，可以包含与多个 VPN 实例相关的路由</font>**。对应的 BGP 配置视图为：

```java{.line-numbers}
bgp 234
 ipv4-family vpnv4
```

VPN 实例 BGP IPv4 路由表用于维护特定 VPN 实例中的 BGP 路由，对应的 BGP 配置视图为：

```java{.line-numbers} 
bgp 234
 ipv4-family vpn-instance vpna
```

该路由表中的 BGP 路由主要可以来自以下几种途径：

- 通过 RT 匹配机制，从 BGP VPNv4 路由表中导入远端 VPN 路由。
- 通过 **`import-route ospf`**、**`import-route direct`** 等命令引入本 VPN 实例 ip 路由表中的其他协议路由。
- 通过 **`network`** 命令将本 VPN 实例 ip 路由表中符合条件的 IPv4 路由引入 BGP IPv4 路由表中。
- 通过 VPN 实例下建立的普通 IPv4 BGP 邻居关系学习路由。

#### 3.3 VPNv4 和 BGP IPv4 路由表分析

我们在 AR4 上执行 **`display bgp vpnv4 all routing-table`** 命令，得到 3 个分组，其中 **`Route Distinguisher: 234:2`** 是 BGP VPNv4 路由表中 RD 为 **`234:2`** 的路由集合，**`Route Distinguisher: 234:4`** 是 BGP VPNv4 路由表中 RD 为 **`234:4`** 的路由集合，**`VPN-Instance vpna`** 是 vpna 对应的 BGP IPv4 路由表。

```java{.line-numbers}
<AR4>display bgp vpnv4 all routing-table 
 BGP Local router ID is 10.1.4.4 
 Status codes: * - valid, > - best, d - damped,
               h - history,  i - internal, s - suppressed, S - Stale
               Origin : i - IGP, e - EGP, ? - incomplete

 Total number of routes from all PE: 4
 Route Distinguisher: 234:2 
      Network            NextHop        MED        LocPrf    PrefVal Path/Ogn

 *>i  10.1.1.1/32        10.1.2.2        2          100        0      ?
 *>i  10.1.12.0/24       10.1.2.2        0          100        0      ?

 Route Distinguisher: 234:4 
      Network            NextHop        MED        LocPrf    PrefVal Path/Ogn

 *>   10.1.8.8/32        10.1.45.5                             0      567?
 *>   10.1.78.0/24       10.1.45.5                             0      567?

 VPN-Instance vpna, Router ID 10.1.4.4:
 Total Number of Routes: 4
      Network            NextHop        MED        LocPrf    PrefVal Path/Ogn
 *>i  10.1.1.1/32        10.1.2.2        2          100        0      ?
 *>   10.1.8.8/32        10.1.45.5                             0      567?
 *>i  10.1.12.0/24       10.1.2.2        0          100        0      ?
 *>   10.1.78.0/24       10.1.45.5                             0      567?
```

接下来执行 **`display bgp vpnv4 all routing-table 10.1.8.8 32`** 命令，输出中出现了两次 **`10.1.8.8/32`** 路由，分别属于 BGP VPNv4 路由表和 vpna 的 BGP IPv4 路由表。

```java{.line-numbers}
<AR4>display bgp vpnv4 all routing-table 10.1.8.8 32
 BGP local router ID : 10.1.4.4
 Local AS number : 234

 Total routes of Route Distinguisher(234:4): 1
 BGP routing table entry information of 10.1.8.8/32:
 Label information (Received/Applied): NULL/1026
 From: 10.1.45.5 (10.1.5.5)
 Route Duration: 00h10m49s  
 Direct Out-interface: GigabitEthernet0/0/1
 Original nexthop: 10.1.45.5
 Qos information : 0x0
 Ext-Community:RT <234 : 234>
 AS-path 567, origin incomplete, pref-val 0, valid, external, best, select, pre 255
 Advertised to such 1 peers:
    10.1.2.2

 VPN-Instance vpna, Router ID 10.1.4.4:
 Total Number of Routes: 1
 BGP routing table entry information of 10.1.8.8/32:
 From: 10.1.45.5 (10.1.5.5)
 Route Duration: 00h10m49s  
 Direct Out-interface: GigabitEthernet0/0/1
 Original nexthop: 10.1.45.5
 Qos information : 0x0
 AS-path 567, origin incomplete, pref-val 0, valid, external, best, select, active, pre 255
 Not advertised to any peer yet
```

>**`display bgp vpnv4 all routing-table`**:查询设备的 BGP VPNv4 路由信息，以及各 VPN 实例的 BGP 路由信息；
>**`display bgp vpnv4 vpn-instance vpna routing-table`**:查询 vpna 的 BGP IPv4 路由表；
>**`display ip routing-table vpn-instance vpna`**:查询 vpna 的 IP 路由表

### 4.控制层面

#### 4.1 公网标签的传递

由于 Option A 在 ASBR 之间采用普通 IP 转发，因此整个网络并不需要建立一条从 AR2 到 AR7 的端到端公网 LSP，而是分别建立两个独立的公网 LSP，即 **`AR2 (Ingress)——AR3——AR4 (Egress)`** 的公网 LSP，以及 **`AR5 (Ingress)——AR6——AR7 (Egress)`** 的公网 LSP。这里的 LSP 方向是针对 AR1 访问 **`10.1.8.8/32`** 的业务流量而言的。

对于 AS 234 中的公网标签分配，AR4 作为 FEC **`10.1.4.4/32`** 对应的 Egress LSR，向 AR3 通告隐式空标签 3。AR3 确定到达 **`10.1.4.4/32`** 的下一跳为 AR4，即 **`10.1.34.4`**。AR3 为该 FEC 分配本地标签 1025，并通过 LDP 将该标签通告给 AR2。AR2 确定到达 **`10.1.4.4/32`** 的下一跳为 AR3，即 **`10.1.23.3`**，因此将 AR3 通告的标签 1025 作为该 LSP 的出标签。

```java{.line-numbers}
<AR3>display mpls lsp 
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
FEC                In/Out Label  In/Out IF                      Vrf Name       
10.1.3.3/32        3/NULL        -/-                                           
10.1.2.2/32        NULL/3        -/GE0/0/0                                     
10.1.2.2/32        1024/3        -/GE0/0/0                                     
10.1.4.4/32        NULL/3        -/GE0/0/1                                     
10.1.4.4/32        1025/3        -/GE0/0/1   
<AR2>display mpls lsp 
-------------------------------------------------------------------------------
                 LSP Information: BGP  LSP
-------------------------------------------------------------------------------
FEC                In/Out Label  In/Out IF                      Vrf Name       
10.1.1.1/32        1026/NULL     -/-                            vpna           
10.1.12.0/24       1027/NULL     -/-                            vpna           
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
FEC                In/Out Label  In/Out IF                      Vrf Name       
10.1.3.3/32        NULL/3        -/GE0/0/1                                     
10.1.3.3/32        1024/3        -/GE0/0/1                                     
10.1.2.2/32        3/NULL        -/-                                           
10.1.4.4/32        NULL/1025     -/GE0/0/1                                     
10.1.4.4/32        1025/1025     -/GE0/0/1  
```

对于 AS 567 中的公网标签分配，AR7 作为 Egress LSR，向 AR6 通告隐式空标签 3。AR6 为 FEC **`10.1.7.7/32`** 分配本地标签 1025，并通过 LDP 向 AR5 通告。AR5 确定到达 **`10.1.7.7/32`** 的下一跳为 AR6，即 **`10.1.56.6`**，因此使用 1025 作为该 LSP 的出标签。

```java{.line-numbers}
<AR6>display mpls lsp
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
FEC                In/Out Label  In/Out IF                      Vrf Name       
10.1.6.6/32        3/NULL        -/-                                           
10.1.5.5/32        NULL/3        -/GE0/0/0                                     
10.1.5.5/32        1024/3        -/GE0/0/0                                     
10.1.7.7/32        NULL/3        -/GE0/0/1                                     
10.1.7.7/32        1025/3        -/GE0/0/1
<AR5>display mpls lsp 
-------------------------------------------------------------------------------
                 LSP Information: BGP  LSP
-------------------------------------------------------------------------------
FEC                In/Out Label  In/Out IF                      Vrf Name       
10.1.1.1/32        1026/NULL     -/-                            vpna           
10.1.12.0/24       1027/NULL     -/-                            vpna           
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
FEC                In/Out Label  In/Out IF                      Vrf Name       
10.1.6.6/32        NULL/3        -/GE0/0/1                                     
10.1.6.6/32        1024/3        -/GE0/0/1                                     
10.1.5.5/32        3/NULL        -/-                                           
10.1.7.7/32        NULL/1025     -/GE0/0/1                                     
10.1.7.7/32        1025/1025     -/GE0/0/1      
```

#### 4.2 私网路由和私网标签的传递

首先，AR8 通过 OSPF 2 进程向 AR7 通告其 Loopback0 接口对应的 **`10.1.8.8/32`** 路由。由于 AR7 的 **`GE0/0/1`** 接口绑定了 VPN 实例 vpna，**<font color="red">并且运行了与 vpna 关联的 OSPF 2 进程</font>**，因此 AR7 通过该 OSPF 进程学习到的路由（位于 OSPF 2 进程的 OSPF 路由表中），经过路由优选后进入 vpna IP 路由表。接着，AR7 通过 BGP 命令下的 **`import-route ospf 2`** 命令，将该 OSPF 路由从 vpna IP 路由表引入 AR7 vpna BGP IPv4 路由表。

```java{.line-numbers}
<AR7>display ip routing-table vpn-instance vpna 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpna
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  OSPF    10   1           D   10.1.78.8       GigabitEthernet0/0/1
```

由于 AR7 与 AR5 之间建立了 MP-iBGP VPNv4 邻居关系，因此 AR7 在向 AR5 通告该路由时，将普通 IPv4 路由转换为 VPNv4 路由。在此过程中，AR7 执行如下操作：

- 添加 vpna 对应的 **`RD 567:7`**，生成 VPNv4 前缀。
- 添加 vpna 对应的 **`Export RT 567:567`**。
- 为该 VPN 路由建立本地私网标签 1027 绑定关系。
- 将通告给 AR5 的 BGP Next Hop 设置为 **`10.1.7.7`**。

```java{.line-numbers}
<AR5>display bgp vpnv4 all routing-table 10.1.8.8 32
 BGP local router ID : 10.1.5.5
 Local AS number : 567

 Total routes of Route Distinguisher(567:7): 1
 BGP routing table entry information of 10.1.8.8/32:
 Label information (Received/Applied): 1027/NULL
 From: 10.1.7.7 (10.1.7.7)
 Route Duration: 01h01m26s  
 Relay IP Nexthop: 10.1.56.6
 Relay IP Out-Interface: GigabitEthernet0/0/1
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x3
 Original nexthop: 10.1.7.7
 Qos information : 0x0
 Ext-Community:RT <567 : 567>, OSPF DOMAIN ID <0.0.0.20 : 0>, OSPF RT <0.0.0.0 : 1 : 0>, OSPF ROUTER ID <10.1.7.7 : 0>
 AS-path Nil, origin incomplete, MED 2, localpref 100, pref-val 0, valid, internal, best, select, pre 255, IGP cost 2
 Not advertised to any peer yet
```

AR5 收到 AR7 通告的 VPNv4 路由之后，首先根据该路由携带的 **`RT 567:567`** 与本地 vpna 的 Import RT 进行匹配。由于两者相同，因此该路由可以被导入 AR5 的 vpna BGP IPv4 路由表。然后 AR5 根据 BGP Next Hop **`10.1.7.7`** 进行公网路由及隧道迭代，获得到达 **`10.1.7.7/32`** 的实际下一跳 **`10.1.56.6`**，同时迭代到之前由 MPLS LDP 建立的公网 LSP，获得对应的公网出标签 1025。

由于 AR5 的 **`GE0/0/0`** 接口和 AR4 的 **`GE0/0/1`** 接口均绑定了 VPN 实例 vpna，并且两台设备在 BGP VPN 实例 IPv4 地址族下建立了 eBGP 邻居关系，**<font color="red">因此，AR5 可以将 vpna BGP IPv4 路由表的路由 **`10.1.8.8/32`**，通过 eBGP 直接通告给 AR4</font>**。在此过程中，AR5 通告的是普通 IPv4 单播路由，而不是 VPNv4 路由。这个过程如下图所示（注意 VPNv4 和 IPv4 路由表之间的关系）：

<div align="center">
    <img src="mpls_static/85.png" width="500"/>
</div>

AR4 收到 AR5 通告的 IPv4 BGP 路由后，该路由直接进入 AR4 的 vpna BGP IPv4 路由表，经过路由优选后，该路由进入 AR4 的 vpna IP 路由表。由于 AR4 与 AR2 之间建立了 MP-iBGP VPNv4 邻居关系，因此 AR4 将该 IPv4 BGP 路由重新转换为 VPNv4 路由，再向 AR2 通告。AR4 执行如下操作：

- 添加本地 vpna 对应的 **`RD 234:4`**。
- 添加本地 vpna 对应的 **`Export RT 234:234`**。
- 为该路由建立新的私网标签 1026 绑定关系。
- 将通告给 AR2 的 BGP Next Hop 设置为自身 Loopback0 地址 **`10.1.4.4`**。

```java{.line-numbers}
<AR2>display bgp vpnv4 all routing-table 10.1.8.8
 BGP local router ID : 10.1.2.2
 Local AS number : 234

 Total routes of Route Distinguisher(234:4): 1
 BGP routing table entry information of 10.1.8.8/32:
 Label information (Received/Applied): 1026/NULL
 From: 10.1.4.4 (10.1.4.4)
 Route Duration: 00h05m16s  
 Relay IP Nexthop: 10.1.23.3
 Relay IP Out-Interface: GigabitEthernet0/0/1
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x3
 Original nexthop: 10.1.4.4
 Qos information : 0x0
 Ext-Community:RT <234 : 234>
 AS-path 567, origin incomplete, localpref 100, pref-val 0, valid, internal, best, select, pre 255, IGP cost 2
 Not advertised to any peer yet
```

AR2 收到 AR4 通告的 VPNv4 路由之后（保存到 VPNv4 路由表中），根据该路由携带的 **`RT 234:234`** 与本地 vpna 的 Import RT 进行匹配。匹配成功后，该路由被导入 AR2 的 vpna BGP IPv4 路由表。接着，AR2 根据该路由的 **`BGP Next Hop 10.1.4.4`** 进行公网 IP 路由及隧道迭代。最后该路由进入 AR2 的 vpna IP 路由表中。

```java{.line-numbers}
<AR2>display ip routing-table vpn-instance vpna 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpna
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  IBGP    255  0          RD   10.1.4.4        GigabitEthernet0/0/1
```

最后，AR2 通过与实例 vpna 关联的 OSPF 2 进程下的 **`import-route bgp`** 命令，将 vpna IP 路由表的 BGP 路由 **`10.1.8.8/32`** 重新引入 OSPF。由于在本次实验中，AR2 和 AR7 上与 vpna 实例关联的 OSPF 进程使用了不同的 Domain ID，因此 AR2 将该路由作为 OSPF 外部路由重新引入传递给 AR1。

```java{.line-numbers}
<AR2>display ospf 2 lsdb ase 10.1.8.8
	 OSPF Process 2 with Router ID 10.1.2.2
		 Link State Database
  Type      : External
  Ls id     : 10.1.8.8
  Adv rtr   : 10.1.2.2  
  Ls age    : 592 
  Len       : 36 
  Options   :  E  DN  
  seq#      : 80000001 
  chksum    : 0x72f8
  Net mask  : 255.255.255.255 
  TOS 0  Metric: 1 
  E type    : 2
  Forwarding Address : 0.0.0.0 
  Tag       : 3489661162 
  Priority  : Low
```

最终在 AR1 上查看到的路由信息如下所示：

```java{.line-numbers}
<AR1>display ip routing-table 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  O_ASE   150  1           D   10.1.12.2       GigabitEthernet0/0/0
```

### 5.数据层面

在完成上述控制层面的路由传递、公网标签及私网标签分配之后，接下来分析 CE1（AR1）使用 Loopback0 接口地址 **`10.1.1.1`** 访问 CE2（AR8）的 Loopback0 接口地址 **`10.1.8.8`** 时，整个业务报文的转发过程。由于 Option A 在两个 ASBR 之间采用 **`VRF-to-VRF`** 的互联方式，因此整个数据转发过程可以划分为三个部分：AS 234 内部的 MPLS 标签转发、AR4 与 AR5 之间的普通 IPv4 转发，以及 AS 567 内部的 MPLS 标签转发。

首先，AR1 生成 ICMP 报文，源 IP 地址为 **`10.1.1.1`**，目的 IP 地址为 **`10.1.8.8`**。AR1 根据目的 IP 地址查询本地 FIB 表，匹配到通过 OSPF 学习到的 **`10.1.8.8/32`** 路由，其下一跳为 **`10.1.12.2`**。

```java{.line-numbers}
<AR1>display fib 10.1.8.8
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
10.1.8.8/32        10.1.12.2       DGHU  t[92]         GE0/0/0        0x0
<AR1>display ip routing-table 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  O_ASE   150  1           D   10.1.12.2       GigabitEthernet0/0/0
```

AR2 从 **`GE0/0/0`** 接口收到 AR1 发送的报文。由于该接口绑定了 VPN 实例 vpna，因此 AR2 根据报文的目的 IP 地址查询 vpna ip 路由表。在控制层面，AR2 已经通过 MP-iBGP 获得 AR4 分配的私网标签 1026，并根据 BGP Next Hop **`10.1.4.4`** 完成公网路由及隧道迭代，获得到达 AR4 所需的公网标签 1025。形成携带两层 MPLS 标签的报文。

```java{.line-numbers}
<AR2>display fib vpn-instance vpna 10.1.8.8
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
10.1.8.8/32        10.1.23.3       DGHU  t[101]        GE0/0/1        0x3
<AR2>display tunnel-info tunnel-id 0x3
Tunnel ID:                    0x3
Tunnel Token:                 3
Type:                         lsp
Destination:                  10.1.4.4
Out Slot:                     0
Instance ID:                  0
Out Interface:                GigabitEthernet0/0/1
Out Label:                    1025
Next Hop:                     10.1.23.3
Lsp Index:                    6147
<AR2>display bgp vpnv4 all routing-table 10.1.8.8
 BGP local router ID : 10.1.2.2
 Local AS number : 234

 Total routes of Route Distinguisher(234:4): 1
 BGP routing table entry information of 10.1.8.8/32:
 Label information (Received/Applied): 1026/NULL
 From: 10.1.4.4 (10.1.4.4)
 Route Duration: 00h05m15s  
 Relay IP Nexthop: 10.1.23.3
 Relay IP Out-Interface: GigabitEthernet0/0/1
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x3
 Original nexthop: 10.1.4.4
 Qos information : 0x0
 Ext-Community:RT <234 : 234>
 AS-path 567, origin incomplete, localpref 100, pref-val 0, valid, internal, best, select, pre 255, IGP cost 2
 Not advertised to any peer yet
```

AR3 从 **`GE0/0/0`** 接口收到 AR2 发送的 MPLS 报文之后，根据报文最外层的公网标签 1025 查询本地 MPLS 标签转发表。由于该表项的出标签为隐式空标签 3，因此 AR3 直接执行 PHP 操作，将报文最外层的公网标签 1025 弹出，并保留内层的私网标签 1026。

```java{.line-numbers}
FEC                In/Out Label    In/Out IF
10.1.4.4/32        1025/3          -/GE0/0/1
```

AR4 从 **`GE0/0/0`** 接口收到 AR3 发送的 MPLS 报文，此时报文仅携带一层私网标签 1026。AR4 弹出私网标签 1026，依据该标签关联的 VPN 转发信息，将恢复后的普通 IPv4 报文通过 **`GE0/0/1`** 接口转发给 AR5。

AR5 从 **`GE0/0/0`** 接口收到 AR4 发送的普通 IPv4 报文之后，由于该接口绑定了 VPN 实例 vpna，因此 AR5 根据报文的目的 IP 地址查询本地 vpna FIB 表，匹配到 **`10.1.8.8/32`** 转发表项。在控制层面，AR5 已经通过 MP-iBGP 获得 AR7 分配的私网标签 1027，并根据 BGP Next Hop **`10.1.7.7`** 完成公网路由及隧道迭代，获得到达 AR7 所需的公网标签 1025。

```java{.line-numbers}
<AR5>display fib vpn-instance vpna 10.1.8.8
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
10.1.8.8/32        10.1.56.6       DGHU  t[78]         GE0/0/1        0x3
<AR5>display tunnel-info tunnel-id 0x3
Tunnel ID:                    0x3
Tunnel Token:                 3
Type:                         lsp
Destination:                  10.1.7.7
Out Slot:                     0
Instance ID:                  0
Out Interface:                GigabitEthernet0/0/1
Out Label:                    1025
Next Hop:                     10.1.56.6
Lsp Index:                    6147
<AR5>display bgp vpnv4 all routing-table 10.1.8.8
 BGP local router ID : 10.1.5.5
 Local AS number : 567

 Total routes of Route Distinguisher(567:7): 1
 BGP routing table entry information of 10.1.8.8/32:
 Label information (Received/Applied): 1027/NULL
 From: 10.1.7.7 (10.1.7.7)
 Route Duration: 00h17m29s  
 Relay IP Nexthop: 10.1.56.6
 Relay IP Out-Interface: GigabitEthernet0/0/1
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x3
 Original nexthop: 10.1.7.7
 Qos information : 0x0
 Ext-Community:RT <567 : 567>, OSPF DOMAIN ID <0.0.0.20 : 0>, OSPF RT <0.0.0.0 : 1 : 0>, OSPF ROUTER ID <10.1.7.7 : 0>
 AS-path Nil, origin incomplete, MED 2, localpref 100, pref-val 0, valid, internal, best, select, pre 255, IGP cost 2
 Not advertised to any peer yet
```

AR6 从 **`GE0/0/0`** 接口收到 AR5 发送的 MPLS 报文之后，根据报文最外层的公网标签 1025 查询本地 MPLS 标签转发表。由于 AR6 对应的出标签为隐式空标签 3，因此 AR6 执行 PHP 操作，将报文最外层的公网标签 1025 弹出，并保留内层的私网标签 1027。

```java{.line-numbers}
FEC                In/Out Label    In/Out IF
10.1.7.7/32        1025/3          -/GE0/0/1
```

AR7 从 **`GE0/0/0`** 接口收到 AR5 发送的 MPLS 报文，此时报文仅携带一层私网标签 1027。AR7 弹出私网标签 1027，依据该标签关联的 VPN 转发信息，将恢复后的普通 IPv4 报文通过 **`GE0/0/1`** 接口转发给 AR8。

AR8 收到报文之后，发现目的 IP 地址 **`10.1.8.8`** 为本地 Loopback0 接口地址，因此将报文上送至本地协议栈进行处理，并生成 ICMP Echo Reply 报文。

## 二、Option B

### 1.Option B 介绍

OptionB 称为单跳 MP-eBGP 方案，也称为 eBGP 再分配方式，在这种方案中，**<font color="red">ASBR 不需要为每个 VPN 创建一个 VPN 实例，ASBR 和 AS 内的 PE 通过 iBGP 会话来学习各自的 VPNv4 路由，再通过 eBGP 会话将 VPNv4 路由发布给其他 AS 的 ASBR</font>**。在基本的 MPLS VPN 实现中，PE 只保存与本地 VPN 实例的 RT 值相匹配的 VPN 路由，通过对标签 VPNv4 路由进行特殊处理，使 ASBR 不对 VPNv4 路由进行 RT 值的匹配，从而不管本地是否存在与之匹配的 VPN 实例，都会将收到的所有 VPNv4 路由保存下来。

在普通 MPLS VPN 组网中，华为 PE 设备默认会对收到的 VPNv4 路由进行 RT 过滤，即将 VPNv4 路由携带的 RT 与本地所有 VPN 实例的 Import RT 进行匹配。如果不存在能够匹配的 VPN 实例，则过滤该 VPNv4 路由，从而避免 PE 保存大量与本地 VPN 业务无关的路由。

但是，在 Option B 组网中，由于 ASBR 不需要创建 VPN 实例（ASBR 没有连接 CE，所以没有必要创建 VPN 实例），因此本地不存在对应的 Import RT。如果仍然采用默认的 RT 过滤机制，那么 ASBR 收到的 VPNv4 路由将被过滤，无法继续通告给其他 BGP 邻居。**<font color="red">因此，需要在 ASBR 的 BGP VPNv4 地址族下配置 **`undo policy vpn-target`** 命令，取消基于本地 VPN 实例 Import RT 的过滤机制，这样 ASBR 会将所有收到的 VPNv4 路由保存下来</font>**。

如下图所示，ASBR-1 和 ASBR-2 建立 MP-eBGP 邻居关系，从而互相交换各自的 VPNv4 路由，图中的 VPN-LSP 代表私网转发隧道，LSP 代表公网转发隧道。从转发角度来看，两个 ASBR 之间的 VPN 报文只带有一层标签，这层标签是由 ASBR 之间的 MP-eBGP 协议来分配的。

<div align="center">
    <img src="mpls_static/92.png" width="600"/>
</div>

#### 1.1 Option B 的路由发布

下图显示了 OptionB 的路由发布过程，这里以 VPN1 的站点 VPN1-CE1 发布路由 **`161.10.1.0/24`** 给 VPN1-CE2 为例，图中的 100、200、300 指 VPNv4 路由所携带的私网标签。

<div align="center">
    <img src="mpls_static/93.png" width="650"/>
</div>

具体过程如：

- VPN1-CE1 通过 BGP、OSPF 或 RIP 方式将路由发布给 AS100 内的 PE1。
- AS100 内的 PE1 先通过 MP-iBGP 方式把 VPNv4 路由及私网标签（L1）发布给 AS100 的 ASBR-1。
- 由于 MP-eBGP 在传递路由时，需要改变路由的下一跳，ASBR-1 向外发布时会为 VPNv4 路由信息分配新标签（L2）。
- 由于 ASBR-2 向域内的 MP-iBGP 对等体发布路由时，将下一跳改为自己，所以要为 VPNv4 路由信息分配新标签（L3）。
- **AS200 内的 PE3 将 VPNv4 路由发布进 VPN 实例中，然后通过 BGP、OSPF 或 RIP 路由的方式将 IPv4 路由发布给 VPN1-CE2**。

由上面的过程可以看出，在两个 ASBR 之间也交换了私网标签，这个标签是由 MP-BGP 来产生和传递的，不需要配置 LDP 协议。

#### 1.2 Option B 的数据交换过程

在 OptionB 解决方案中，报文在 ASBR 之间的转发是携带标签的，ASBR 将报文转发至另一个 AS 的 ASBR 时，需要进行一次标签交换操作，如下图所示，图中 L1、L2、L3 是私网标签，Lx 和 Ly 分别是两个 AS 内的公网标签。

<div align="center">
    <img src="mpls_static/94.png" width="650"/>
</div>

如上图所示，这里以 VPN1-CE2 访问 VPN1-CE1 的 **`161.10.1.1`** 的主机为例，分析一下 OptionB 中报文的转发流程。

- VPN1-CE2 将 IPv4 报文转发至 PE3。
- PE3 在报文中压入私网标签（L3）和公网标签 Lx 后，转发给下一跳。
- 报文到达 AS200 的 ASBR-2 时，只有私网标签（L3），ASBR-2 根据标签转发表将标签 L3 替换成 L2，并转发给 AS100 的 ASBR-1。
- ASBR-1 将报文中的私网标签 L2 替换成 L1，并在报文外面再压入一层 AS100 的公网标签 Ly，转发至下一跳。
- 报文到达 PE1 时只有一层私网标签 L1，移除私网标签并以 IP 转发的方式发布给 CE1。