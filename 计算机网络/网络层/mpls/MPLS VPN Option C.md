# MPLS VPN Option C

## 一、MPLS VPN Option C 方案一

### 1.网络拓扑

<div align="center">
    <img src="mpls_static/102.png" width="850"/>
</div>

我们使用如上网络拓扑来进行 MPLS L3VPN 跨域 Option C 方案一的实验，上面实验的设计如下所示：

- AR3、AR6 分别作为 AS 234、AS 567 的公网 IPv4 路由反射器 RR。
- AR4、AR5 作为 ASBR，负责 **<font color="red"> BGP 公网标签</font>** 的分配和交换。
- AR2、AR7 直接建立多跳 MP-eBGP VPNv4 邻居。
- AR1、AR8 通过 OSPF 与各自的 PE 交换私网路由。
- AS 内部运行 MPLS LDP 和 OSPF 路由协议，ASBR 之间只开启 MPLS，不建立 LDP 邻居。
- ASBR 和 RR 均不需要配置 VPN 实例及 VPNv4 邻居。

上述网络拓扑的逻辑拓扑图如下所示：

<div align="center">
    <img src="mpls_static/103.png" width="800"/>
</div>

### 2.网络配置

AR2 的配置如下所示：

```java{.line-numbers}
#
 sysname AR2
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 234:1
  vpn-target 100:1 export-extcommunity
  vpn-target 100:1 import-extcommunity
#
mpls lsr-id 10.1.2.2
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.1.12.2 255.255.255.0 
#
interface GigabitEthernet0/0/1
 ip address 10.1.23.2 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.2.2 255.255.255.255 
#
interface LoopBack1
 ip address 10.1.22.22 255.255.255.255 
#
bgp 234
 router-id 10.1.2.2
 peer 10.1.3.3 as-number 234 
 peer 10.1.3.3 connect-interface LoopBack0
 peer 10.1.7.7 as-number 567 
 peer 10.1.7.7 ebgp-max-hop 255 
 peer 10.1.7.7 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.22.22 255.255.255.255 
  peer 10.1.3.3 enable
  peer 10.1.3.3 label-route-capability
  undo peer 10.1.7.7 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.7.7 enable
 #
 ipv4-family vpn-instance vpna 
  import-route ospf 2
#
ospf 1 router-id 2.2.2.2 
 area 0.0.0.0 
  network 10.1.2.2 0.0.0.0 
  network 10.1.23.0 0.0.0.255 
#
ospf 2 router-id 10.1.2.2 vpn-instance vpna
 import-route bgp
 area 0.0.0.0 
  network 10.1.12.0 0.0.0.255 
```

AR4 的配置如下所示：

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
interface GigabitEthernet0/0/1
 ip address 10.1.45.4 255.255.255.0 
 mpls
#
interface LoopBack0
 ip address 10.1.4.4 255.255.255.255 
#
bgp 234
 router-id 10.1.4.4
 peer 10.1.3.3 as-number 234 
 peer 10.1.3.3 connect-interface LoopBack0
 peer 10.1.45.5 as-number 567 
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.2.2 255.255.255.255 
  peer 10.1.3.3 enable
  peer 10.1.3.3 route-policy TO-RR export
  peer 10.1.3.3 next-hop-local 
  peer 10.1.3.3 label-route-capability
  peer 10.1.45.5 enable
  peer 10.1.45.5 route-policy TO-ASBR export
  peer 10.1.45.5 label-route-capability
#
ospf 1 router-id 4.4.4.4 
 area 0.0.0.0 
  network 10.1.4.4 0.0.0.0 
  network 10.1.34.0 0.0.0.255 
#
route-policy TO-ASBR permit node 10 
 if-match ip-prefix LOCAL_PE 
 apply mpls-label
#
route-policy TO-RR permit node 10 
 if-match ip-prefix REMOTE_PE 
 apply mpls-label
#
ip ip-prefix LOCAL_PE index 10 permit 10.1.2.2 32
ip ip-prefix REMOTE_PE index 10 permit 10.1.7.7 32
```

AR5 的配置如下所示：

```java{.line-numbers}
#
 sysname AR5
#
mpls lsr-id 10.1.5.5
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.45.5 255.255.255.0 
 mpls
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
 peer 10.1.6.6 as-number 567 
 peer 10.1.6.6 connect-interface LoopBack0
 peer 10.1.45.4 as-number 234 
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.7.7 255.255.255.255 
  peer 10.1.6.6 enable
  peer 10.1.6.6 route-policy TO-RR export
  peer 10.1.6.6 next-hop-local 
  peer 10.1.6.6 label-route-capability
  peer 10.1.45.4 enable
  peer 10.1.45.4 route-policy TO-ASBR export
  peer 10.1.45.4 label-route-capability
#
ospf 1 router-id 5.5.5.5 
 area 0.0.0.0 
  network 10.1.5.5 0.0.0.0 
  network 10.1.56.0 0.0.0.255 
#
route-policy TO-ASBR permit node 10 
 if-match ip-prefix LOCAL_PE 
 apply mpls-label
#
route-policy TO-RR permit node 10 
 if-match ip-prefix REMOTE_PE 
 apply mpls-label
#
ip ip-prefix LOCAL_PE index 10 permit 10.1.7.7 32
ip ip-prefix REMOTE_PE index 10 permit 10.1.2.2 32
```

AR7 的配置如下所示：

```java{.line-numbers}
#
 sysname AR7
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 567:1
  vpn-target 100:1 export-extcommunity
  vpn-target 100:1 import-extcommunity
#
mpls lsr-id 10.1.7.7
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.67.7 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip binding vpn-instance vpna
 ip address 10.1.78.7 255.255.255.0 
#
interface LoopBack0
 ip address 10.1.7.7 255.255.255.255 
#
interface LoopBack1
 ip address 10.1.77.77 255.255.255.255 
#
bgp 567
 router-id 10.1.7.7
 peer 10.1.2.2 as-number 234 
 peer 10.1.2.2 ebgp-max-hop 255 
 peer 10.1.2.2 connect-interface LoopBack0
 peer 10.1.6.6 as-number 567 
 peer 10.1.6.6 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.77.77 255.255.255.255 
  undo peer 10.1.2.2 enable
  peer 10.1.6.6 enable
  peer 10.1.6.6 label-route-capability
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.2.2 enable
 #
 ipv4-family vpn-instance vpna 
  import-route ospf 2
#
ospf 1 router-id 10.1.7.7 
 area 0.0.0.0 
  network 10.1.7.7 0.0.0.0 
  network 10.1.67.0 0.0.0.255 
#
ospf 2 router-id 10.1.7.7 vpn-instance vpna
 import-route bgp
 area 0.0.0.0 
  network 10.1.78.0 0.0.0.255 
```

### 3.Option C 方案一的转发原理

#### 3.1 实现跨 AS 的 PE 公网地址互通

在 Option C 方案一中，AR2 和 AR7 作为不同 AS 中的 PE 路由器，使用各自的 LoopBack0 接口地址建立 **`Multi-hop MP-EBGP VPNv4`** 邻居关系，直接交换 VPNv4 路由。但是，由于 AS234 和 AS567 分别独立运行 OSPF 协议，两个 AS 之间没有实现公网路由互通，因此：

- AR2 上没有到达 **`10.1.7.7/32`** 的路由。
- AR7 上没有到达 **`10.1.2.2/32`** 的路由。

BGP 基于 TCP 建立连接，使用 TCP 179 端口。建立 BGP 邻居关系的前提是双方建立邻居关系所用的地址必须 IP 双向可达。因此，首先需要通过 BGP IPv4 Unicast 实现 AR2 和 AR7 这两个 PE 路由器上的 loopback0 地址互通。

然后由于 AR4 和 AR5 已经通过各自 AS 内部的 OSPF 分别学习到了本端 PE 的 LoopBack0 地址（**`10.1.2.2`** 和 **`10.1.7.7`**），因此可以分别在 BGP IPv4 Unicast 地址族下做如下配置，**<font color="red">通过 network 命令将各自 AS 内部 PE 的 loopback0 地址引入 BGP，并通过 eBGP 邻居关系传递给对端 ASBR</font>**。

```java{.line-numbers}
// AR4
bgp 234
 ipv4-family unicast
  network 10.1.2.2 32
// AR5
bgp 567
 ipv4-family unicast
  network 10.1.7.7 32
```

BGP 中的 network 命令执行流程如下所示：

<div align="center">
    <img src="mpls_static/104.png" width="450"/>
</div>

最终，AR2 和 AR7 分别学习到对端 PE 的 loopback0 路由，至此，AR2 和 AR7 的建邻地址已经实现双向 IP 可达，双方可建立 VPNv4 邻居关系。

```java{.line-numbers}
<AR2>display ip routing-table 10.1.7.7
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.7.7/32  IBGP    255  2          RD   10.1.4.4        GigabitEthernet0/0/1
<AR7>display ip routing-table 10.1.2.2
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.2.2/32  IBGP    255  2          RD   10.1.5.5        GigabitEthernet0/0/0
<AR2>display bgp vpnv4 all peer 
 BGP local router ID : 10.1.2.2
 Local AS number : 234
 Total number of peers : 1		  Peers in established state : 1
  Peer            V          AS  MsgRcvd  MsgSent  OutQ  Up/Down       State Pre fRcv
  10.1.7.7        4         567       35       36     0 00:31:16  Established   2
```

#### 3.2 通过 VPNv4 邻居传递私网路由

在 AR2 和 AR7 之间的 VPNv4 连接建立好之后，AR7 首先通过 VPN 实例 VPNA 下的 OSPF 进程学习到 **`10.1.8.8/32`**，随后通过 **`import-route ospf 2`** 将该路由引入 BGP VPN 实例 IPv4 路由表中。AR7 将该 IPv4 私网路由转换为 VPNv4 路由，添加相应的 RD、RT 和私网标签 1027，并通过 MP-EBGP VPNv4 邻居关系通告给 AR2，下一跳为 **`10.1.7.7`**。

```java{.line-numbers}
<AR2>display bgp vpnv4 all routing-table 10.1.8.8
 BGP local router ID : 10.1.2.2
 Local AS number : 234
 Total routes of Route Distinguisher(567:1): 1
 BGP routing table entry information of 10.1.8.8/32:
 Label information (Received/Applied): 1027/NULL
 From: 10.1.7.7 (10.1.7.7)
 Route Duration: 00h33m53s  
 Relay IP Nexthop: 10.1.23.3
 Relay IP Out-Interface: GigabitEthernet0/0/1
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x5
 Original nexthop: 10.1.7.7
 Qos information : 0x0
 Ext-Community:RT <100 : 1>, OSPF DOMAIN ID <0.0.0.0 : 0>, OSPF RT <0.0.0.0 : 1 : 0>, OSPF ROUTER ID <10.1.7.7 : 0>
 AS-path 567, origin incomplete, MED 2, pref-val 0, valid, external, best, select, pre 255, IGP cost 2
 Not advertised to any peer yet
```

AR2 收到该 VPNv4 路由后，根据携带的 RT 属性与本地 VPN 实例的 Import RT 进行匹配，满足导入条件后，该路由即被添加到 AR2 的 VPNA 实例的 IPv4 路由表中。

#### 3.3 仅有 BGP IPv4 路由和 LDP LSP 无法实现跨域 VPN 互通

虽然 AR2 已经拥有到达 **`10.1.7.7/32`** 的公网 IP 路由，但两个 AS 仅在各自内部运行 OSPF 和 MPLS LDP。在本实验的默认配置下，LDP 不会为普通 BGP 路由分配标签并建立相应的 LDP LSP。

具体而言，虽然 AR4 的公网路由表中存在到达 **`10.1.7.7/32`** 的 BGP 路由，但并未建立与该目的地址对应的 LDP LSP。因此，AR2 虽然具备到达 **`10.1.7.7`** 的 IP 层可达性，却无法迭代到相应的公网 MPLS 隧道。

```java{.line-numbers}
<AR4>display ip routing-table 10.1.7.7
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.7.7/32  EBGP    255  2          RD   10.1.45.5       GigabitEthernet0/0/1
```

注意，根据 AR2 的 IP 路由表，AR2 确实可以根据 **`10.1.7.7/32`** 的公网路由所提供的下一跳和出接口，将目的 IP 地址为 **`10.1.8.8`** 的普通 IPv4 报文转发出去。但是，**<font color="red">现在 AR2 需要转发的是 AR1 访问 AR8 的私网业务报文，其目的 IP 地址为 10.1.8.8</font>**，并且报文还携带 AR7 分配的私网标签。而 AR3 的 IP 路由表中没有去往 **`10.1.8.8`** 的路由。即使 AR2 将目的 IP 地址为 **`10.1.7.7`** 的普通 IPv4 报文转发出去的同时带上了私网标签 1027，但是 AR3 识别不了这个标签（不是 AR3 分配的，MPLS 标签具有本地意义），无法进行正确转发。

```java{.line-numbers}
<AR3>display ip routing-table 10.1.8.8
<AR3>
```

>公网 IP 路由迭代是 AR2 根据 BGP Next Hop **`10.1.7.7`** 查询公网 IP 路由表，获得实际下一跳和出接口，解决的是如果需要到达 AR7，报文应该从哪个接口发送给哪台相邻设备；公网隧道迭代是 AR2 **<font color="red">根据 BGP Next Hop **`10.1.7.7`** 查找能够承载 VPN 业务的公网隧道，获得相应的隧道及标签转发信息</font>**，解决的问题是如何让沿途的中间设备将携带私网标签的报文正确传递至 AR7。

#### 3.4 通过 BGP-LU 建立跨域公网隧道

BGP-LU 是 BGP 的一种扩展机制，支持将 MPLS 标签与 IP 地址前缀进行绑定，并通过 BGP UPDATE 报文将这种绑定关系通告给其他 BGP 路由器。在本实验中，需要在 **`AR2-AR3-AR4-AR5-AR6-AR7`** 之间的 BGP IPv4 邻居上分别配置 **`label-route-capability`** 命令，使能 IPv4 标签路由交换能力。

需要注意的是，**<font color="red">配置 **`label-route-capability`** 命令后，BGP 邻居双方仅具备了交换 IPv4 标签路由的能力</font>**。要为指定的 IPv4 路由分配 MPLS 标签，还需要在 ASBR 上结合路由策略（Route-Policy）和 **`apply mpls-label`** 命令实现。

以 **`10.1.7.7/32`** 路由为例，AR5 通过路由策略匹配该路由，为其分配 BGP 标签，并将携带标签的路由通告给 AR4。AR4 收到该 BGP 标签路由后，在向 AR3 通告时为该路由重新分配 BGP 标签。随后，AR3 作为路由反射器，将该标签路由反射给 AR2，下一跳为 **`10.1.4.4`**。

至此，AR2 上的 VPNv4 路由便可以根据其下一跳 **`10.1.7.7`** 迭代到对应的 BGP LSP。由于该 BGP 标签路由的下一跳为 **`10.1.4.4`**，因此还需要进一步迭代到 AS234 内部去往 **`10.1.4.4`** 的 LDP LSP。最终，AR2 在转发 VPN 业务报文时，依次压入私网 VPN 标签、BGP 公网标签和 LDP 公网标签，形成三层 MPLS 标签栈，从而实现跨 AS 的 VPN 业务转发。

```java{.line-numbers}
<AR2>display bgp routing-table label 
 BGP Local router ID is 10.1.2.2 
 Total Number of Routes: 1
        Network           NextHop           In/Out Label
 *>i    10.1.7.7          10.1.4.4          NULL/1027
```

#### 3.5 AR2 上的 VPNv4 路由与公网隧道迭代

**第一步，查找 VPN 实例中的私网路由**。AR2 收到 AR1 发往 **`10.1.8.8`** 的 IP 报文后，根据入接口绑定的 VPN 实例查找 VPNA 路由表，匹配到 **`10.1.8.8/32`** 路由。该路由的 VPNv4 原始下一跳为 **`10.1.7.7`**，对应的私网标签为 1027，由远端 PE（AR7）分配。因此，AR2 需要进一步查找能够到达 **`10.1.7.7`** 的公网隧道。

**第二步，迭代到远端 PE 的 BGP LSP**。AR2 根据 VPNv4 路由的下一跳 **`10.1.7.7`**，迭代到对应的 BGP 标签路由。该路由的下一跳为 **`10.1.4.4`**，对应的 BGP 出标签为 1027，由本端 ASBR（AR4）分配。由于 AR2 与 AR4 之间并非直连，因此还需要进一步迭代到能够到达 **`10.1.4.4`** 的公网隧道。

**第三步，迭代到本端 ASBR 的 LDP LSP**。AR2 根据 BGP 标签路由的下一跳 **`10.1.4.4`**，继续迭代到 AS234 内部已经建立的 LDP LSP，获得由 AR3 分配的 LDP 出标签 1024。AR2 在转发报文时依次压入私网标签 1027、BGP 标签 1027 和 LDP 标签 1024，形成三层 MPLS 标签栈，并将报文发送给 AR3。

```java{.line-numbers}
<AR2>display mpls lsp | include 10.1.4.4
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.4.4/32        NULL/1024     -/GE0/0/1
10.1.4.4/32        1025/1024     -/GE0/0/1
```

### 4.控制层面

#### 4.1 AS 内部 LDP 公网标签的传递

在 Option C 方案一中，首先需要在两个 AS 内部分别建立独立的 LDP LSP，即 **`AR2(Ingress)—AR3—AR4(Egress)`** 和 **`AR5(Ingress)—AR6—AR7(Egress)`**。

**（1）AS 234 内部的 LDP 公网标签分配**

AR4 作为 **`FEC 10.1.4.4/32`** 对应的 Egress LSR，向 AR3 通告隐式空标签 3。AR3 根据 OSPF 路由确定到达 **`10.1.4.4/32`** 的下一跳为 **`10.1.34.4`**，并分配标签 1024，并且将该标签通告给 AR2。AR2 根据 OSPF 路由确定到达 **`10.1.4.4/32`** 的下一跳为 **`10.1.23.3`**。

```java{.line-numbers}
<AR2>display mpls lsp | include 10.1.4.4
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.4.4/32        NULL/1024     -/GE0/0/1
10.1.4.4/32        1025/1024     -/GE0/0/1
```

**（2）AS 567 内部的 LDP 公网标签分配**

AR7 作为 FEC **`10.1.7.7/32`** 对应的 Egress LSR，向 AR6 通告隐式空标签 3。AR6 根据 OSPF 路由确定到达 **`10.1.7.7/32`** 的下一跳为 **`10.1.67.7`**，并为该 FEC 分配本地标签 1025，并将该标签通告给 AR5。AR5 根据 OSPF 路由确定到达 **`10.1.7.7/32`** 的下一跳为  **`10.1.56.6`**。

```java{.line-numbers}
<AR5>display mpls ldp lsp | include 10.1.7.7
 LDP LSP Information
 -------------------------------------------------------------------------------
 DestAddress/Mask   In/OutLabel    UpstreamPeer    NextHop         OutInterface
 -------------------------------------------------------------------------------
 10.1.7.7/32        NULL/1025      -               10.1.56.6       GE0/0/1
 10.1.7.7/32        1026/1025      10.1.6.6        10.1.56.6       GE0/0/1
<AR6>display mpls lsp | include 10.1.7.7
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.7.7/32        NULL/3        -/GE0/0/1
10.1.7.7/32        1025/3        -/GE0/0/1
<AR7>display mpls lsp | include 10.1.7.7
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.7.7/32        3/NULL        -/-
```

虽然两个 AS 内部已经分别建立了 LDP LSP，**<font color="red">但是 AR4 和 AR5 之间仅开启了 MPLS，并没有建立 LDP 邻居关系（因为 AR4 和 AR5 是直连，并且使用 BGP-LU 来交换公网标签）</font>**。同时，AR2 也没有通过 LDP 建立到达 **`10.1.7.7/32`** 的公网 LSP（LDP 默认不为 BGP 路由分配标签）。因此，还需要通过 BGP-LU 交换携带 BGP 标签的 BGP IPv4 路由，将两个 AS 内部独立的 LDP LSP 衔接起来。

#### 4.2 跨 AS BGP 公网标签的传递

**（1）AR5 向 AR4 发布携带 BGP 标签的 IPv4 路由**

首先，AR5 通过 OSPF 学习到路由 **`10.1.7.7`**，其下一跳为 **`10.1.56.6`**。同时，AR5 已经通过 MPLS LDP 建立了到达 **`10.1.7.7/32`** 的公网 LSP，并获得了由 AR6 分配的 LDP 出标签。接着，AR5 在 BGP IPv4 Unicast 地址族下通过 **`network 10.1.7.7 32`** 命令，将公网 IP 路由表中的 **`10.1.7.7/32`** 路由引入 BGP IPv4 路由表。

AR5 与 AR4 之间已经建立了 eBGP 邻居关系，并且双方均配置了 **`label-route-capability`** 命令，因此双方具备交换 BGP IPv4 标签路由的能力。AR5 在向 AR4 发布 **`10.1.7.7/32`** 路由时，通过出方向的路由策略 TO-ASBR 匹配该路由，并通过 **`apply mpls-label`** 为其分配一个本地 BGP 标签 1024。同时，将 BGP Next Hop 设置为 **`10.1.45.5`**。

```java{.line-numbers}
<AR5>display bgp routing-table label 
 BGP Local router ID is 10.1.5.5 
 Total Number of Routes: 2
        Network           NextHop           In/Out Label
 *>     10.1.2.2          10.1.45.4         1027/1025
 *>     10.1.7.7          10.1.56.6         1024/NULL
```

AR5 在本地建立 BGP 入标签 1024 与去往 **`10.1.7.7/32`** 的 LDP 出标签 1025 之间的转发关系，从而实现 BGP LSP 与 AS567 内部 LDP LSP 的衔接。

```java{.line-numbers}
<AR5>display mpls lsp | include 10.1.7.7
                 LSP Information: BGP  LSP
10.1.7.7/32        1024/NULL     -/-
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
10.1.7.7/32        NULL/1025     -/GE0/0/1
10.1.7.7/32        1026/1025     -/GE0/0/1
```

**（2）AR4 向 AR3 发布携带 BGP 标签的 IPv4 路由**

AR4 收到 AR5 通告的 BGP IPv4 标签路由后，将该路由保存在 BGP IPv4 路由表中。经过路由优选后，该路由进入公网 IP 路由表，其下一跳为 **`10.1.45.5`**，对应的 BGP 出标签为 1024。由于 AR4 与 AR3 之间建立了 IBGP 邻居关系，并且双方均开启了标签路由交换能力，因此 AR4 可以继续将从 AR5 学习到的路由 **`10.1.7.7`** 通告给 AR3。

同时，AR4 通过出方向的路由策略 TO-RR 匹配 **`10.1.7.7/32`** 路由，并通过 **`apply mpls-label`** 为该路由重新分配本地 BGP 标签 1027，在本地建立入标签 1027 与出标签 1024 之间的标签交换关系。

```java{.line-numbers}
<AR4>display bgp routing-table label 
 BGP Local router ID is 10.1.4.4 
 Total Number of Routes: 2
        Network           NextHop           In/Out Label
 *>     10.1.2.2          10.1.34.3         1025/NULL
 *>     10.1.7.7          10.1.45.5         1027/1024
```

**（3）AR2 完成 BGP LSP 与 LDP LSP 的迭代**

AR2 收到 AR3 反射的 IPv4 标签路由后，获得去往 **`10.1.7.7/32`** 的 BGP 出标签 1027，其 BGP Next Hop 为 **`10.1.4.4`**。由于 AR2 与 AR4 之间并非直连，因此 AR2 需要进一步进行公网路由及隧道迭代，最终迭代到 AS234 内部已经建立的 LDP LSP，获得实际下一跳 **`10.1.23.3`**、出接口 **`G0/0/1`** 以及由 AR3 分配的 LDP 出标签 1024。

注意，AR3 同时承担 P 路由器和 RR 两种角色。作为 P 路由器时，AR3 通过 LDP 为 **`10.1.4.4/32`** 分配公网标签 1024。作为 RR 时，AR3 将 AR4 为 **`10.1.7.7/32`** 分配的 BGP 标签 1027 反射给 AR2，无需重新分配 BGP 标签。这是因为根据 RFC 8277，When a SAFI-4 or SAFI-128 route is propagated, if the Network Address of Next Hop field is left unchanged, the Label field(s) MUST also be left unchanged. 也就是说如果 BGP 标签路由在传递过程中保持下一跳不变，那么其携带的标签也必须保持不变。

#### 4.3 VPNv4 私网路由及私网标签的传递

首先，AR8 发布 **`10.1.8.8/32`** 路由，AR7 通过与 vpna 实例关联的 OSPF 2 进程学习到该路由，经过路由优选后将其安装到 vpna IP 路由表中，下一跳为 **`10.1.78.8`**。

接着，AR7 通过 **`import-route ospf 2`** 命令将该路由引入 vpna 实例的 BGP IPv4 路由表，并将其转换为 VPNv4 路由，添加 **`RD 567:1`**、**`RT 100:1`**，分配私网标签 1027，同时将 BGP Next Hop 设置为 **`10.1.7.7`**，通过 MP-EBGP VPNv4 邻居关系直接通告给 AR2。

控制层面的过程总结如下所示：

<div align="center">
    <img src="mpls_static/106.png" width="850"/>
</div>

### 5.数据层面

以 AR1 访问 AR8 的 **`10.1.8.8/32`** 为例，AR1 根据 IP 路由表将目的地址为 **`10.1.8.8`** 的 IPv4 报文转发给 AR2。

AR2 收到该报文后，根据入接口绑定的 VPN 实例查找 vpna IP 路由表，匹配到 **`10.1.8.8/32`** 路由。根据控制平面完成的路由及隧道迭代结果，**<font color="red">AR2 依次压入由 AR7 分配的私网标签 1027、AR4 分配的 BGP 标签 1027 以及 AR3 分配的 LDP 公网标签 1024，形成三层 MPLS 标签栈</font>**，并通过 **`GE0/0/1`** 接口将报文发送给 AR3。

AR3 收到 MPLS 报文后，根据栈顶标签 1024 查找标签转发表。由于 AR4 为 **`10.1.4.4/32`** 分配了隐式空标签 3，因此 AR3 执行 PHP，弹出最外层的 LDP 标签 1024，并将携带两层标签 **`（1027/1027）`** 的 MPLS 报文转发给 AR4。

AR4 收到报文后，根据栈顶的 BGP 标签 1027 查找标签转发表，将其交换为 AR5 分配的 BGP 标签 1024，并将报文转发给 AR5。AR5 收到报文后，将栈顶的 BGP 标签 1024 替换为 AR6 分配的 LDP 标签 1025，使报文进入 AS567 内部去往 **`10.1.7.7/32`** 的 LDP LSP，并转发给 AR6。

AR6 收到报文后，由于 AR7 为 **`10.1.7.7/32`** 分配了隐式空标签 3，因此 AR6 同样执行 PHP，弹出 LDP 标签 1025，并将仅携带私网标签 1027 的 MPLS 报文转发给 AR7。

最后，AR7 根据私网标签 1027 查找对应的转发信息，弹出私网标签，将原始 IPv4 报文通过 **`GE0/0/1`** 接口转发给 AR8，下一跳为 **`10.1.78.8`**。

<div align="center">
    <img src="mpls_static/105.png" width="700"/>
</div>

## 二、MPLS VPN Option C 方案二

### 1.网络拓扑

<div align="center">
    <img src="mpls_static/107.png" width="900"/>
</div>

我们使用如上的拓扑图来进行 MPLS VPN Option C 方案二的实验，某企业的两个分支机构分别通过 CE 路由器 AR1 和 AR9 接入运营商提供的 MPLS VPN 骨干网络。其中，AR1 通过 PE 路由器 AR2 接入 AS 234，AR9 通过 PE 路由器 AR8 接入 AS 567。两个 AS 内部独立运行 OSPF 和 MPLS LDP，边界路由器 AR4 和 AR6 通过中间 MPLS 路由器 AR5 互联。具体的组网需求如下所示：

- **<font color="red">两个 AS 内部分别独立运行 MPLS LDP 和 OSPF 路由协议，两个 AS 内部路由器之间无需建立 iBGP 关系</font>**。
- ASBR 和 P 路由器均不需要配置 VPN 实例及 VPNv4 邻居。
- AR4、AR6 作为 ASBR，**<font color="red">通过 LoopBack1 接口地址建立多跳 eBGP-LU 邻居，负责 BGP 公网标签的分配和交换</font>**。
- AR5 作为中间的 LSR，与 AR4、AR6 之间运行 OSPF 和 MPLS LDP，并通过静态路由补充到两端 ASBR 的 LDP 传输地址的可达性。
- AR4、AR6 将从对端 ASBR 学习到的远端 PE 公网路由引入本地 OSPF，并配置 **`lsp-trigger bgp-label-route`**，实现 LDP LSP 与 BGP LSP 的衔接。
- AR2、AR8 直接建立多跳 MP-eBGP VPNv4 邻居，交换 VPNv4 路由及私网标签。
- AR1、AR9 通过 OSPF 与各自的 PE 交换私网路由。

<div align="center">
    <img src="mpls_static/108.png" width="900"/>
</div>

### 2.网络配置

AR2 的网络配置如下所示：

```java{.line-numbers}
#
 sysname AR2
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 234:1
  vpn-target 100:1 export-extcommunity
  vpn-target 100:1 import-extcommunity
#
mpls lsr-id 10.1.2.2
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.1.12.2 255.255.255.0 
#
interface GigabitEthernet0/0/1
 ip address 10.1.23.2 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.2.2 255.255.255.255 
#
bgp 234
 router-id 10.1.2.2
 undo default ipv4-unicast
 peer 10.1.8.8 as-number 567 
 peer 10.1.8.8 ebgp-max-hop 255 
 peer 10.1.8.8 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  peer 10.1.8.8 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.8.8 enable
 #
 ipv4-family vpn-instance vpna 
  import-route ospf 2
#
ospf 1 router-id 2.2.2.2 
 area 0.0.0.0 
  network 10.1.2.2 0.0.0.0 
  network 10.1.23.0 0.0.0.255 
#
ospf 2 router-id 10.1.2.2 vpn-instance vpna
 import-route bgp
 area 0.0.0.0 
  network 10.1.12.0 0.0.0.255 
```

AR4 的网络配置如下所示，AR4 将 **`10.1.8.8/32`** 这个 BGP 路由（通过和 AR6 之间的多跳 eBGP-LU 获得）引入到 OSPF 1 中，AR2、AR3、AR4 上到达 **`10.1.7.7/32`** 的路由如下所示。虽然 AR4 已经将 BGP 路由引入了 OSPF，但是要注意，**<font color="red">路由引入并不会改变 AR4 自身 IP 路由表中这条路由的协议类型</font>**。AR2 和 AR3 学习到的是 OSPF 路由 **`O_ASE`**，而 AR4 本地使用的仍然是从 AR5 学习到的 EBGP 路由。由于 LDP 默认不会为这条 BGP 公网路由建立 LDP LSP，因此 AR4 无法为 **`10.1.7.7/32`** 向 AR3 提供所需的 LDP 标签绑定。

所以需要在 AR4（AR6 上也是同理）配置 **`lsp-trigger bgp-label-route`** 命令，**<font color="blue">用于使能 LDP 为带标签的公网 BGP 路由分配标签，触发 LDP LSP 的建立</font>**。

```java{.line-numbers}
<AR2>display ip routing-table 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  O_ASE   150  1           D   10.1.23.3       GigabitEthernet0/0/1
<AR3>display ip routing-table 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  O_ASE   150  1           D   10.1.34.4       GigabitEthernet0/0/1
<AR4>display ip routing-table 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  EBGP    255  2          RD   10.1.66.66      GigabitEthernet0/0/1
```

```java{.line-numbers}
#
 sysname AR4
#
mpls lsr-id 10.1.4.4
mpls
 lsp-trigger bgp-label-route
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.34.4 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip address 10.1.45.4 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.4.4 255.255.255.255 
#
interface LoopBack1
 ip address 10.1.44.44 255.255.255.255 
#
bgp 234
 router-id 10.1.44.44
 peer 10.1.66.66 as-number 567 
 peer 10.1.66.66 ebgp-max-hop 255 
 peer 10.1.66.66 connect-interface LoopBack1
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.2.2 255.255.255.255 
  peer 10.1.66.66 enable
  peer 10.1.66.66 route-policy TO-ASBR export
  peer 10.1.66.66 label-route-capability
#
ospf 1 router-id 4.4.4.4 
 import-route bgp route-policy TO-IGP
 area 0.0.0.0 
  network 10.1.4.4 0.0.0.0 
  network 10.1.34.0 0.0.0.255 
#
ospf 2 router-id 4.4.4.4 
 area 0.0.0.0 
  network 10.1.44.44 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
#
route-policy TO-ASBR permit node 10 
 if-match ip-prefix LOCAL_PE 
 apply mpls-label
#
route-policy TO-IGP permit node 10 
 if-match ip-prefix REMOTE_PE 
#
ip ip-prefix LOCAL_PE index 10 permit 10.1.2.2 32
ip ip-prefix REMOTE_PE index 10 permit 10.1.8.8 32
```

AR5 的网络配置如下所示，这里解释一下为什么要配置最后两条静态路由，因为 LDP 默认使用 MPLS LSR ID 作为 TCP 连接的传输地址。建立 LDP 会话之前，双方必须保证 LDP 传输地址可达，也就是作为 LSR ID 的 LoopBack 地址可达。但是由于 AR4 和 AR6 分别在各自的 OSPF 1 进程中对 **`10.1.4.4/32`** 和 **`10.1.6.6/32`** 进行宣告，因此 AR5 上没有这两条路由。因此 AR5 无法到达 **`10.1.4.4/32`** 和 **`10.1.6.6/32`**，LDP 会话也就无法建立，自然无法交换标签。

```java{.line-numbers}
#
 sysname AR5
#
mpls lsr-id 10.1.5.5
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.45.5 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip address 10.1.56.5 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.5.5 255.255.255.255 
#
ospf 1 router-id 5.5.5.5 
 area 0.0.0.0 
  network 10.1.5.5 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
  network 10.1.56.0 0.0.0.255 
#
ip route-static 10.1.4.4 255.255.255.255 10.1.45.4
ip route-static 10.1.6.6 255.255.255.255 10.1.56.6
```

AR6 的配置如下所示：

```java{.line-numbers}
#
 sysname AR6
#
mpls lsr-id 10.1.6.6
mpls
 lsp-trigger bgp-label-route
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.56.6 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip address 10.1.67.6 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.1.6.6 255.255.255.255 
#
interface LoopBack1
 ip address 10.1.66.66 255.255.255.255 
#
bgp 567
 router-id 10.1.66.66
 peer 10.1.44.44 as-number 234 
 peer 10.1.44.44 ebgp-max-hop 255 
 peer 10.1.44.44 connect-interface LoopBack1
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.8.8 255.255.255.255 
  peer 10.1.44.44 enable
  peer 10.1.44.44 route-policy TO-ASBR export
  peer 10.1.44.44 label-route-capability
#
ospf 1 router-id 6.6.6.6 
 import-route bgp route-policy TO-IGP
 area 0.0.0.0 
  network 10.1.6.6 0.0.0.0 
  network 10.1.67.0 0.0.0.255 
#
ospf 2 router-id 6.6.6.6 
 area 0.0.0.0 
  network 10.1.56.0 0.0.0.255 
  network 10.1.66.66 0.0.0.0 
#
route-policy TO-ASBR permit node 10 
 if-match ip-prefix LOCAL_PE 
 apply mpls-label
#
route-policy TO-IGP permit node 10 
 if-match ip-prefix REMOTE_PE
#
ip ip-prefix LOCAL_PE index 10 permit 10.1.8.8 32
ip ip-prefix REMOTE_PE index 10 permit 10.1.2.2 32
```

AR8 的配置如下所示：

```java{.line-numbers}
#
 sysname AR8
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 567:1
  vpn-target 100:1 export-extcommunity
  vpn-target 100:1 import-extcommunity
#
mpls lsr-id 10.1.8.8
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.78.8 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip binding vpn-instance vpna
 ip address 10.1.89.8 255.255.255.0 
#
interface LoopBack0
 ip address 10.1.8.8 255.255.255.255 
#
bgp 567
 router-id 10.1.8.8
 undo default ipv4-unicast
 peer 10.1.2.2 as-number 234 
 peer 10.1.2.2 ebgp-max-hop 255 
 peer 10.1.2.2 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  peer 10.1.2.2 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 10.1.2.2 enable
 #
 ipv4-family vpn-instance vpna 
  import-route ospf 2
#
ospf 1 router-id 8.8.8.8 
 area 0.0.0.0 
  network 10.1.8.8 0.0.0.0 
  network 10.1.78.0 0.0.0.255 
#
ospf 2 router-id 10.1.8.8 vpn-instance vpna
 import-route bgp
 area 0.0.0.0 
  network 10.1.89.0 0.0.0.255 
```

### 3.控制层面

以 AR1 访问 AR9 的 **`10.1.9.9/32`** 为例，控制层面需要先解决两个问题。第一，AR2 如何获得到达远端 PE **`10.1.8.8/32`** 的公网 LSP。第二，AR2 如何获得到达远端 CE **`10.1.9.9/32`** 的私网路由及私网标签。

#### 3.1 AS 567 内部及 ASBR 之间的 LDP 公网标签传递

**（1）AS 567 内部建立到达 AR8 的 LDP LSP**

在 AS 567 内部，AR6、AR7 和 AR8 运行 OSPF 协议和 MPLS LDP，建立到达 **`10.1.8.8/32`** 的公网 LSP，即 **`AR6(Ingress)—AR7—AR8(Egress)`**。AR8 作为 FEC **`10.1.8.8/32`** 对应的 Egress LSR，向 AR7 通告隐式空标签 3。AR7 根据 OSPF 路由确定到达该 FEC 的下一跳为 **`10.1.78.8`**，为其分配本地 LDP 标签 1025，并将该标签通告给 AR6。

```java{.line-numbers}
<AR7>display mpls lsp | include 10.1.8.8
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.8.8/32        NULL/3        -/GE0/0/1
10.1.8.8/32        1025/3        -/GE0/0/1
```

AR6 确定到达 **`10.1.8.8/32`** 的下一跳为 **`10.1.67.7`**，因此将 AR7 通告的 1025 作为出标签。

```java{.line-numbers}
<AR6>display mpls lsp | include 10.1.8.8
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.8.8/32        NULL/1025     -/GE0/0/1
10.1.8.8/32        1025/1025     -/GE0/0/1
```

**（2）AR4 和 AR6 之间建立到达对端 LoopBack1 的 LDP LSP**

由于 AR4 和 AR6 之间还存在一台 AR5，因此需要考虑一个问题。后续 AR4 收到 AR6 通告的 BGP IPv4 标签路由时，其 BGP Next Hop 为 **`10.1.66.66`**，而 AR5 并未运行 BGP 路由协议，也无法识别 AR6 分配的 BGP 标签。那么，AR4 如何将携带该 BGP 标签的报文穿过 AR5，送到 AR6？

因此需要在 **`AR4(Ingress)-AR5-AR6(Egress)`** 之间建立一条到达 **`10.1.66.66/32`** 的 LDP LSP。这样，AR4 就可以在 AR6 分配的 BGP 标签外层再压入一层 LDP 公网标签，AR5 只需要根据最外层的 LDP 标签进行转发，无需关心内层的 BGP 标签，从而将携带 BGP 标签的报文送达 AR6。

接着，在 AR4、AR5 和 AR6 之间开启 MPLS 和 MPLS LDP 协议。**<font color="red">由于 LDP 默认使用 MPLS LSR ID 作为建立 TCP 连接的传输地址</font>**，而 AR4 和 AR6 的 MPLS LSR ID 分别为 **`10.1.4.4`** 和 **`10.1.6.6`**，这两个地址仅在各自 AS 内部的 OSPF 1 进程中发布，因此 AR5 无法通过 OSPF 学习到这两个地址的路由。为此，需要在 AR5 上配置以下两条静态路由，使 AR5 能够分别与 AR4 和 AR6 建立 LDP 会话。

```java{.line-numbers}
ip route-static 10.1.4.4 255.255.255.255 10.1.45.4
ip route-static 10.1.6.6 255.255.255.255 10.1.56.6
```

LDP 会话建立完成后，AR6 作为 FEC **`10.1.66.66/32`** 对应的 Egress LSR，向 AR5 通告隐式空标签 3。AR5 为该 FEC 分配本地 LDP 标签 1027，通过 LDP 将该标签通告给 AR4。AR4 根据 OSPF 路由确定到达 **`10.1.66.66/32`** 的下一跳为 **`10.1.45.5`**，因此将 AR5 通告的标签 1027 作为该 LDP LSP 的出标签。

```java{.line-numbers}
<AR5>display mpls lsp | include 10.1.66.66
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.66.66/32      NULL/3        -/GE0/0/1
10.1.66.66/32      1027/3        -/GE0/0/1
```

#### 3.2 跨 AS BGP 公网标签的传递及与 LDP LSP 的衔接

**（1）AR6 向 AR4 发布携带 BGP 标签的 IPv4 路由**

首先，AR6 通过 OSPF 学习到路由 **`10.1.8.8/32`**，同时，AR6 已经通过 MPLS LDP 建立了到达 **`10.1.8.8/32`** 的公网 LSP，并获得了由 AR7 分配的 LDP 出标签 1025。接着，AR6 在 BGP IPv4 Unicast 地址族下通过 **`network 10.1.8.8 32`** 命令，将公网 IP 路由表中的 **`10.1.8.8/32`** 路由引入 BGP IPv4 路由表。

```java{.line-numbers}
<AR6>display ip routing-table 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  OSPF    10   2           D   10.1.67.7       GigabitEthernet0/0/1
```

由于 AR6 与 AR4 之间通 LoopBack1 接口建立了多跳 eBGP 邻居关系，并且双方均配置了 **`label-route-capability`** 命令，因此双方具备交换 BGP IPv4 标签路由的能力。AR6 在向 AR4 发布 **`10.1.8.8/32`** 路由时，通过出方向的路由策略 TO-ASBR 匹配该路由，并通过 **`apply mpls-label`** 为其分配一个本地 BGP 标签 1026，同时将 BGP Next Hop 设置为 **`10.1.66.66`**。

```java{.line-numbers}
<AR6>display bgp routing-table label 
 BGP Local router ID is 10.1.66.66 
 Total Number of Routes: 2
        Network           NextHop           In/Out Label
 *>     10.1.2.2          10.1.44.44        NULL/1026
 *>     10.1.8.8          10.1.67.7         1026/NULL
```

AR6 在本地建立 BGP 入标签 1026 与去往 **`10.1.8.8/32`** 的 LDP 出标签 1025 之间的转发关系，**<font color="red">从而实现 BGP LSP 与 AS 567 内部 LDP LSP 的衔接</font>**。

```java{.line-numbers}
<AR6>display mpls lsp | include 10.1.8.8
-------------------------------------------------------------------------------
                 LSP Information: BGP  LSP
-------------------------------------------------------------------------------
10.1.8.8/32        1026/NULL     -/-
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.8.8/32        NULL/1025     -/GE0/0/1
10.1.8.8/32        1025/1025     -/GE0/0/1
```

**（2）AR4 完成 BGP LSP 与中间传输网络 LDP LSP 的迭代**

AR4 收到 AR6 通告的 BGP IPv4 标签路由后，获得了到达 **`10.1.8.8/32`** 的路由，其 BGP Next Hop 为 **`10.1.66.66`**，对应的 BGP 出标签为 1026，由 AR6 分配。

```java{.line-numbers}
<AR4>display ip routing-table 10.1.8.8
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
       10.1.8.8/32  EBGP    255  2          RD   10.1.66.66      GigabitEthernet0/0/1
<AR4>display mpls lsp | include 10.1.8.8
-------------------------------------------------------------------------------
                 LSP Information: BGP  LSP
-------------------------------------------------------------------------------
10.1.8.8/32        NULL/1026     -/-
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.8.8/32        1027/1026     -/-
```

但是，由于 AR4 和 AR6 之间并非直连，中间还存在一台 AR5，**<font color="red">AR4 还需要在 BGP 标签 1026 的外层再封装一层 LDP 公网标签，使携带 BGP 标签的报文能够穿过 AR5，到达能够识别该 BGP 标签的 AR6</font>**。由于 AR4 在前面的配置中已经通过 MPLS LDP 建立了到达 **`10.1.66.66`** 地址的公网 LSP，因此 AR4 可以直接迭代到该 LDP LSP，获得实际下一跳 **`10.1.45.5`** 以及由 AR5 分配的 LDP 出标签 1027。

```java{.line-numbers}
<AR4>display mpls lsp | include 10.1.66.66
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.66.66/32      NULL/1027     -/GE0/0/1
10.1.66.66/32      1029/1027     -/GE0/0/1
```

**（3）AR4 将远端 PE 的 BGP 公网路由引入 OSPF**

在 Option C 方案二中，**<font color="red">AR3 仅作为普通的 P 路由器，AR2、AR3 和 AR4 之间并未建立用于传递公网路由的 IBGP 邻居关系</font>**。因此，AR4 需要将 BGP 路由 **`10.1.8.8/32`** 引入到 OSPF 1 进程中，进而传递给 AR3 和 AR2。由于该路由是从 BGP 引入 OSPF 的外部路由，因此 AR4 生成对应的 Type5 LSA，并在 AS 234 内部进行泛洪。AR3 和 AR2 收到该 LSA 后，通过 OSPF 路由计算获得到达 **`10.1.8.8/32`** 的路由。

**（4）AR4 为带标签的 BGP 公网路由分配 LDP 标签**

虽然 AR3 和 AR2 已经通过 OSPF 学习到了 **`10.1.8.8/32`** 路由，但是对于 AR4 而言，其 IP 路由表中的 **`10.1.8.8/32`** 仍然是一条 EBGP 路由。由于 LDP 默认不会为 BGP 路由触发 LDP LSP 的建立，因此需要在 AR4 中配置 **`lsp-trigger bgp-label-route`** 命令，使 LDP 能够为携带标签的公网 BGP 路由分配标签并建立 LDP LSP。

配置该命令后，AR4 为 FEC **`10.1.8.8/32`** 分配本地 LDP 标签 1027，并通过 LDP 将该标签通告给 AR3。同时，AR4 在本地建立 LDP 入标签 1027 与 BGP 出标签 1026 之间的转发关系，并进一步关联到去往 **`10.1.66.66/32`** 的 LDP 出标签 1027。接着，AR3 为 FEC **`10.1.8.8/32`** 分配本地 LDP 标签 1026，并将该标签通告给 AR2。

```java{.line-numbers}
<AR3>display mpls lsp | include 10.1.8.8
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.8.8/32        NULL/1027     -/GE0/0/1
10.1.8.8/32        1026/1027     -/GE0/0/1
<AR2>display mpls lsp | include 10.1.8.8
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.8.8/32        NULL/1026     -/GE0/0/1
10.1.8.8/32        1026/1026     -/GE0/0/1
```

#### 3.3 私网标签的传递

首先，AR9 通过 OSPF 2 进程发布其 LoopBack0 接口的 **`10.1.9.9/32`** 路由。AR8 通过与 VPN 实例 vpna 关联的 OSPF 2 进程学习到该路由，经过路由优选后将其安装到 vpna IP 路由表中。

接着，AR8 通过 **`import-route ospf 2`** 命令，将该路由引入 vpna 实例的 BGP IPv4 路由表，并将其转换为 VPNv4 路由，添加 **`RD 567:1`**、**`RT 100:1`**，分配私网标签 1028，同时将 BGP Next Hop 设置为 **`10.1.8.8`**，通过多跳 MP-eBGP VPNv4 邻居关系直接通告给 AR2。

```java{.line-numbers}
<AR2>display bgp vpnv4 all routing-table 10.1.9.9
 BGP local router ID : 10.1.2.2
 Local AS number : 234

 Total routes of Route Distinguisher(567:1): 1
 BGP routing table entry information of 10.1.9.9/32:
 Label information (Received/Applied): 1028/NULL
 From: 10.1.8.8 (10.1.8.8)
 Route Duration: 02h16m04s  
 Relay IP Nexthop: 10.1.23.3
 Relay IP Out-Interface: GigabitEthernet0/0/1
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x7
 Original nexthop: 10.1.8.8
 Qos information : 0x0
 Ext-Community:RT <100 : 1>, OSPF DOMAIN ID <0.0.0.0 : 0>, OSPF RT <0.0.0.0 : 1 : 0>, OSPF ROUTER ID <10.1.8.8 : 0>
 AS-path 567, origin incomplete, MED 2, pref-val 0, valid, external, best, select, pre 255, IGP cost 1
 Not advertised to any peer yet
```

上述控制层面的示意图如下所示：

<div align="center">
    <img src="mpls_static/109.png" width="850"/>
</div>

### 4.数据层面

以 AR1 访问 AR9 的 **`10.1.9.9/32`** 为例，AR1 根据 IP 路由表，将目的地址为 **`10.1.9.9`** 的 IPv4 报文转发给 AR2。

AR2 根据接口绑定的 VPN 实例查找 vpna IP 路由表，匹配到 **`10.1.9.9/32`** 路由。根据控制层面的隧道迭代结果，AR2 先压入 AR8 分配的私网标签 1028，再压入 AR3 分配的 LDP 公网标签 1026，通过 **`GE0/0/1`** 接口将报文发送给 AR3。AR3 将栈顶的 LDP 标签 1026 替换为 1027，随后将报文转发给 AR4。

AR4 先将栈顶的 LDP 标签 1027 替换为 AR6 分配的 BGP 标签 1026，再压入 AR5 为 FEC **`10.1.66.66`** 分配的 LDP 标签 1027。此时，报文由外到内携带三层标签 **`LDP 1027/BGP 1026/VPN 1028`**。AR4 收到和发出的栈顶标签数值相同，但分别由 AR4 和 AR5 分配。

AR5 执行 PHP，弹出最外层的 LDP 标签 1027，将报文转发给 AR6。AR6 根据 BGP 标签 1026，将报文转入 AS 567 内部去往 **`10.1.8.8/32`** 的 LDP LSP，使用 AR7 分配的 LDP 标签 1025 转发给 AR7。

AR7 再次执行 PHP，弹出 LDP 标签 1025，仅保留私网标签 1028。最后，AR8 根据该私网标签找到对应的转发信息，弹出标签，通过 **`GE0/0/1`** 接口将 IPv4 报文转发给 AR9。

上述数据层面的示意图如下所示：

<div align="center">
    <img src="mpls_static/110.png" width="650"/>
</div>
