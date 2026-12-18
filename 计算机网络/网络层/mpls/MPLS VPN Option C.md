# MPLS VPN Option C

## 一、MPLS VPN Option C 方案一

### 1.网络拓扑

<div align="center">
    <img src="mpls_static/102.png" width="850"/>
</div>

我们使用如上网络拓扑来进行 MPLS L3VPN 跨域 Option C 实验，上面实验的设计如下所示：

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
 Route Duration: 00h11m58s  
 Relay IP Nexthop: 10.1.23.3
 Relay IP Out-Interface: GigabitEthernet0/0/1
 Relay Tunnel Out-Interface: GigabitEthernet0/0/1
 Relay token: 0x8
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
 Status codes: * - valid, > - best, d - damped,
               h - history,  i - internal, s - suppressed, S - Stale
               Origin : i - IGP, e - EGP, ? - incomplete
 Total Number of Routes: 1
        Network           NextHop           In/Out Label
 *>i    10.1.7.7          10.1.4.4          NULL/1030
```

#### 3.5 AR2 上的 VPNv4 路由与公网隧道迭代

**第一步，查找 VPN 实例中的私网路由**。AR2 收到 AR1 发往 **`10.1.8.8`** 的 IP 报文后，根据入接口绑定的 VPN 实例查找 VPNA 路由表，匹配到 **`10.1.8.8/32`** 路由。该路由的 VPNv4 原始下一跳为 **`10.1.7.7`**，对应的私网标签为 1027，由远端 PE（AR7）分配。因此，AR2 需要进一步查找能够到达 **`10.1.7.7`** 的公网隧道。

**第二步，迭代到远端 PE 的 BGP LSP**。AR2 根据 VPNv4 路由的下一跳 **`10.1.7.7`**，迭代到对应的 BGP 标签路由。该路由的下一跳为 **`10.1.4.4`**，对应的 BGP 出标签为 1030，由本端 ASBR（AR4）分配。由于 AR2 与 AR4 之间并非直连，因此还需要进一步迭代到能够到达 **`10.1.4.4`** 的公网隧道。

**第三步，迭代到本端 ASBR 的 LDP LSP**。AR2 根据 BGP 标签路由的下一跳 **`10.1.4.4`**，继续迭代到 AS234 内部已经建立的 LDP LSP，获得由 AR3 分配的 LDP 出标签 1025。AR2 在转发报文时依次压入私网标签 1027、BGP 标签 1030 和 LDP 标签 1025，形成三层 MPLS 标签栈，并将报文发送给 AR3。

```java{.line-numbers}
<AR2>display mpls lsp | include 10.1.4.4
-------------------------------------------------------------------------------
                 LSP Information: LDP LSP
-------------------------------------------------------------------------------
10.1.4.4/32        NULL/1025     -/GE0/0/1
10.1.4.4/32        1025/1025     -/GE0/0/1
```