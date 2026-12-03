# MPLS VPN 基础

## 8.MPLS VPN 中的 BGP AS 号复用与路由防环

### 8.1 AS 替换

在 PE-CE 使用 BGP 的 MPLS VPN 环境中，因为 BGP 传递路由时会携带 AS-PATH 属性，如果同个 VPN 用户各站点使用不同的 AS 号，站点之间可以进行正常的路由交换；如果同个用户的站点都使用相同的 AS 号，那么必须使能 BGP 协议的某些特性，以使 BGP 能正常学习到路由，这些特性包括 AS 替换（Substitute-as）和 Allow-as-loop。下面分别讲述一下这两个特性的功能及使用方法。

如下图所示，用户的两个站点使用的 AS 号都是 65000。

<div align="center">
    <img src="mpls_static/71.png" width="550"/>
</div>

当 PE1 路由器将 Site1 的 VPNv4 路由通告给 PE2 时，AS-PATH 中携带了 AS 号 65000，CE2 接收后，因为在路由的 AS-PATH 中发现了自己的 AS 号，会丢弃该路由。同样的，Site2 的路由也无法被 Site1 接收。一种解决办法是为各站点分配不同的 AS 号，这种方案需要修改很多配置，比较麻烦。另一种比较简单的解决办法是利用 BGP 的 AS 替换功能。**<font color="red">AS 替换的操作原理是在 PE 路由器向用户 CE 通告路由之前，将 AS-PATH 中出现的用户 AS 号替换成运营商的 AS 号</font>**。这样，远端 CE 就会接收路由了，因为在 AS-PATH 中看不到自己的 AS 号了。当启用 AS 替换功能后，PE2 检查到 CE2 的 AS 号为 65000，在路由通告给 CE2 之前，将 **`AS-PATH 100 65000`** 替换成 **`100 100`**。

华为 VRP 系统配置 AS 替换的命令是：**`peer { group-name | ipv4-address } substitute-as`**，如下输出显示了 PE2 上相关配置命令，**`10.1.35.1`** 为 CE2 的地址。

```java{.line-numbers}
#
bgp 100
...
Ipv4-family vpn-instance VPN-A
 peer 10.1.35.1 substitute-as
#
```

>在 CE 双归属的场景下，使用 AS 替换功能可能会引起路由环路。

### 8.2 Allow-as-loop

Allow-as-loop 是另一种解决方法，启用此特性后，允许 CE 路由器接收带有自己 AS 号的 BGP 路由，如下输出所示，可以在 CE 端利用 Allow-as-loop 特性来接收远端站点传送过来的路由，显示了该特性的使能方法。

```java{.line-numbers}
#
 Sysname CE
#
bgp 65000
...
 Ipv4-family unicast
  Peer 10.1.35.2 allow-as-loop
#
```

在 Hub-and-spoke 组网环境中，用户可能不希望 Spoke 站点之间直接通信，而是需要经过 Hub 站点通信，这时，Spoke 站点之间的路由也必须先通告给 Hub 站点，然后再由 Hub 站点传递到其他站点，也就是说，Hub 站点的 CE 路由器在接收到一个 Spoke 站点的路由后，又需要再将其通告回给 PE 路由器，这时必须在 PE 路由器上启用 Allow-as-loop 才能接收路由，如下图所示。

<div align="center">
    <img src="mpls_static/72.png" width="500"/>
</div>

### 8.3 SoO

前面我们讲到，在 CE 双归属的 MPLS VPN 环境中，容易发生路由环路。同时还介绍了两个 BGP 的特性为 AS 替换和 Allow-as-loop，这两个特性完成了一定的功能，却使得 AS-PATH 防环机制失效了，这就造成了环路隐患。

如下图所示，CE1 和 CE2 位于同一个 VPN 站点，CE1 接入 PE1，CE2 接入 PE2，PE1 从 CE1 接收到路由后，通过 MP-iBGP 通告给其他 PE（包括 PE2），PE2 进而将路由转发给 CE2，而 CE2 已通过 Site1 内的 IGP 学习到该路由，这样有可能会引起 Site1 内部的路由环路。

<div align="center">
    <img src="mpls_static/73.png" width="550"/>
</div>

这种情况最好利用 BGP 的另一个特性——SoO 来避免环路的隐患。SoO（Site-of-Origin）叫作起源站点，用于标识路由的发源站点，而 SoO 是一种 BGP 的扩展团体属性，用来防止路由环路。在 PE-CE 之间使用的是 BGP 协议才可以使用 SoO。**<font color="red">在配置了 SoO 的 PE 路由器上，当 VPN 实例中的路由被引入到 BGP 后会携带上 SoO 值。在同一站点的其他 PE 从公网中接收到带有 SoO 值的 VPNv4 路由时，通过比较该 VPNv4 路由中的 SoO 值是否和本端配置的一样，如果一样就不引入回给 VPN 实例</font>**，从而避免将路由又发布回给源站点，如下图所示。

<div align="center">
    <img src="mpls_static/74.png" width="500"/>
</div>

如下输出所示，华为 VRP 系统中 SoO 的配置方法。PE2 上针对 CE2（**`192.168.1.2`**）应用了 AS 替换特性，并且设置 SoO 值为 **`100:101`**。

```java{.line-numbers}
#
 Sysname PE2

bgp 100
...
#
 Ipv4-family vpn-instance VPN-A
  peer 192.168.1.2 substitute-as
  peer 192.168.1.2 SoO 100:101
```

## 9.MCE 实验

### 9.1 网络拓扑

MCE 是 Multi-VPN-Instance-CE（多实例 CE）的缩写，**<font color="red">这个特性让 CE 具备 PE 的功能，可承载多个 VPN 实例，使得多个用户或业务可以共享一个 CE</font>**。MCE 以较低的成本解决了大型站点中的业务隔离和安全问题。

在大型企业站点中，用户不同业务或部门之间的网络需要相互隔离以保证私密性，使用 MPLS VPN 连接到骨干网，如果使用传统的 VLAN 技术隔离不同业务需要花费很大的代价，使用不同的 CE 设备又不经济，这时最廉价和简单的方法就是使用 MCE 技术，通过 CE 的 VPN 实例来实现业务或部门隔离。**<font color="red">MCE 可以在用户的私有网络中创建出多个 VPN，一个业务或部门对应一个 VPN，不同 VPN 之间相互隔离</font>**，如下图所示。

<div align="center">
    <img src="mpls_static/75.png" width="400"/>
</div>

**MCE 设备并不需要支持任何标签交换协议**，只需要为不同的 VPN 创建各自的路由转发表，并绑定到相应的接口。同时在 PE 上也需要将连接 MCE 的接口与 VPN 实例进行绑定，绑定的方式和 MCE 是一样的。

但是如何区分从哪条路径接收到哪个 VPN 的报文呢？这就需要在 MCE 和 PE 之间建立多条物理连接。MCE 采用三层以太网子接口解决了这个问题，也就是在 MCE 和 PE 相连的物理接口上创建多个子接口，每个子接口关联不同的 VPN 实例，这样只需要一条物理链路就可以用来传递不同 VPN 的报文了。

MCE 和 PE 之间可以配置静态路由、RIP、OSPF、IS-IS 或 BGP，在 CE 双归属环境下，PE 为了防止环路，需要检查 DN 位和 Route-tag。**MCE 特性使得 CE 变成了 PE，这时必须关闭这两种检查，才能正常计算路由**。下面介绍一个 MCE 组网的实际案例。

某公司需要通过 MPLS VPN 实现总部和分支间的互通，同时需要隔离两种不同的业务。为节省开支，希望分支通过一台 CE 设备接入 PE，如下图所示。

<div align="center">
    <img src="mpls_static/76.png" width="800"/>
</div>

CE1、CE2 连接企业总部，CE1 属于 vpnA，CE2 属于 vpnB，MCE 连接企业分支，通过 CE3 和 CE4 分别连接 vpnA 和 vpnB。要求属于相同 VPN 的用户之间能互相访问，不同 VPN 的用户之间不能互相访问，从而实现不同业务间隔离。

- PE 之间配置 OSPF 协议，实现 PE 之间的互通，配置 MP-iBGP 交换 VPN 路由信息。
- PE 上配置 MPLS 基本能力和 MPLS LDP，建立 LDP LSP。
- PE 和 MCE 上创建不同的 VPN 实例（vpnA 和 vpnB），实现不同 VPN 间的业务隔离。
- PE1 与相连的 CE1/CE2 之间建立 eBGP 对等体，引入 VPN 路由表中。
- MCE 与 CE3/CE4 之间配置静态路由、MCE 与 PE2 之间配置 OSPF 路由，引入 VPN 路由信息。

### 9.2 路由配置

#### 9.2.1 AR1 的配置

上述拓扑图中 AR1 的配置如下所示：

```java{.line-numbers}
#
 sysname AR1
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
mpls lsr-id 1.1.1.1
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.1.12.1 255.255.255.0 
#
interface GigabitEthernet0/0/1
 ip binding vpn-instance vpnb
 ip address 10.1.13.1 255.255.255.0 
#
interface GigabitEthernet0/0/2
 ip address 10.1.14.1 255.255.255.0 
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 1.1.1.1 255.255.255.255 
#
interface LoopBack1
 ip address 11.11.11.11 255.255.255.255 
#
bgp 100
 router-id 1.1.1.1
 undo default ipv4-unicast
 peer 4.4.4.4 as-number 100 
 peer 4.4.4.4 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 4.4.4.4 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 4.4.4.4 enable
 #
 ipv4-family vpn-instance vpna 
  network 10.1.12.0 255.255.255.0 
  peer 10.1.12.2 as-number 65001 
 #
 ipv4-family vpn-instance vpnb 
  network 10.1.13.0 255.255.255.0 
  peer 10.1.13.3 as-number 65002 
#
ospf 1 router-id 1.1.1.1 
 area 0.0.0.0 
  network 1.1.1.1 0.0.0.0 
  network 10.1.14.0 0.0.0.255 
  network 11.11.11.11 0.0.0.0 
```

**（1）ipv4-family vpnv4**

**`ipv4-family vpnv4`** 是 BGP 的 VPNv4 地址族视图，它的主要作用包括使能 PE 间的 MP-BGP VPNv4 邻居关系，通过 **`peer 4.4.4.4 enable`** 等命令让原本只能传公网单播路由的 BGP 会话具备传递 VPNv4 路由的能力，并且可以携带 RT、RD 和私网标签。并且该视图下默认开启 **`policy vpn-target`** 命令，用于对收到的 VPNv4 路由执行 RT 过滤。

**（2）ipv4-family vpn-instance vpna**

这是 BGP VPNA 实例 IPv4 地址族视图，**<font color="red">该视图对应的是 vpna 的 BGP 路由表，而不是 vpna 的 IP 路由表</font>**。在该视图下，可以将对应 VPNA 实例 ip 路由表中的活跃直连路由、静态路由、OSPF 路由，通过 network 或者 import-route 命令引入 BGP VPNA 路由表中（可以通过 **`display bgp vpnv4 vpn-instance vpna routing-table`** 命令查看）。

对于 **`network 10.1.12.0 255.255.255.0`** 命令，由于 AR1 的 **`GE0/0/0`** 接口已经绑定了 VPN 实例 vpna，并且配置了 IP 地址 **`10.1.12.1/24`**，因此只要接口正常工作，AR1 的 vpna IP 路由表中就会自动存在一条 **`10.1.12.0/24`** 的直连路由。

```java{.line-numbers}
<AR1>display ip routing-table vpn-instance vpna 10.1.12.0
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpna
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
      10.1.12.0/24  Direct  0    0           D   10.1.12.1       GigabitEthernet0/0/0
```

但是，存在于 vpna 实例 ip 路由表中的直连路由，并不会仅仅因为 PE-CE 之间建立了 BGP 邻居关系，就自动被引入 BGP 路由表。因此，需要通过 **`network`** 或 **`import-route direct`** 将这条直连路由从 vpna ip 路由表中引入 BGP VPNA 路由表。因此配置了 network 命令之后，AR1 会在 vpna 的 IP 路由表中查找与 **`10.1.12.0/24`** 完全匹配的有效路由，并将其引入 vpna 的 BGP 路由表。随后，添加 RD、RT，分配私网标签，将其转换为 VPNv4 路由，再通过 MP-BGP 发布给 AR4。

因此，理解这一架构需要严格区分 **BGP 路由表 与 IP 路由表**。在路由器中，BGP 的各个地址族视图对应的都是各自的 BGP 路由表，而不是 IP 路由表，如下所示。无论是通过 BGP 邻居学习到的路由，还是通过 **`network`**、**`import-route`** 命令引入的路由，都会首先进入对应地址族的 BGP 路由表，而不会直接写入对应的 IP 路由表。

```java{.line-numbers}
ipv4-family unicast // 对应公网 BGP IPv4 单播路由表
ipv4-family vpn-instance vpna // 对应 vpna 实例中的 BGP IPv4 单播路由表
ipv4-family vpn-instance vpnb // 对应 vpnb 实例中的 BGP IPv4 单播路由表
```

另外还要理解 BGP 表与 IP 路由表的双向流转机制，首先是进 BGP 表，通过 network 或 import-route 把 IP 路由表里的路由引进 BGP 表；其次是进 IP 路由表，**<font color="red">BGP 表里的路由不会直接指导转发，必须先经过 BGP 选路规则优选出最佳路由，再与 OSPF、静态路由等其他协议比较协议优先级，胜出后才会下发到对应的 IP 路由表</font>**。如下所示。

<div align="center">
    <img src="mpls_static/77.png" width="450"/>
</div>

另外相比于公网，VPN 实例中的 BGP 路由表多了一步私网和 VPNv4 路由的转换，公网 **`ipv4-family unicast`** 下，**<font color="red">公网 BGP 表里的优选路由直接发给公网 BGP 邻居即可</font>**。私网 **`ipv4-family vpn-instance vpna`** 下，vpna 的 BGP 表除了能与 CE（如通过 EBGP）交互外，还会自动触发私网 IPv4 到 VPNv4 的转换，为其打上 RD、Export RT 并分配私网标签，进入公网的 MP-BGP VPNv4 路由表发布给远端 PE。反之，远端 PE 发来的 VPNv4 路由如果匹配本地 Import RT，也会剥离封装进入 vpna 的 BGP 表，最后优选下发至 vpna 的 IP 路由表。

#### 9.2.2 AR2 的配置

AR2 的配置如下所示：

```java{.line-numbers}
#
 sysname AR2
#
interface GigabitEthernet0/0/0
 ip address 10.1.12.2 255.255.255.0 
#
interface LoopBack0
 ip address 2.2.2.2 255.255.255.255 
#
bgp 65001
 router-id 2.2.2.2
 peer 10.1.12.1 as-number 100 
 #
 ipv4-family unicast
  undo synchronization
  network 2.2.2.2 255.255.255.255 
  peer 10.1.12.1 enable
```

由于 AR2 的 Loopback0 接口配置了 **`2.2.2.2/32`**，因此 AR2 的公网 IP 路由表中已经存在一条 **`2.2.2.2/32`** 的 Direct 路由。但是，这条直连路由不会自动进入 BGP 路由表。因此需要执行 **`network 2.2.2.2 255.255.255.255`**。由于这条命令是在 **`ipv4-family unicast`** 视图下执行的，**<font color="red">所以其作用是将 AR2 公网 IP 路由表中的 **`2.2.2.2/32`** 引入 AR2 公网 BGP IPv4 单播路由表</font>**。

随后，AR2 通过 eBGP 将该路由通告给 AR1。AR1 首先在 vpna 的 BGP 路由表中接收并处理该路由，经过 BGP 选路及路由管理模块的优选后，才会将其安装至 vpna 的 IP 路由表。

#### 9.2.3 AR4 的配置

AR4 的配置如下所示：

```java{.line-numbers}
#
 sysname AR4
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 200:1
  vpn-target 111:1 export-extcommunity
  vpn-target 111:1 import-extcommunity
#
ip vpn-instance vpnb
 ipv4-family
  route-distinguisher 200:2
  vpn-target 222:2 export-extcommunity
  vpn-target 222:2 import-extcommunity
#
mpls lsr-id 4.4.4.4
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.1.14.4 255.255.255.0 
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1.1
 dot1q termination vid 10
 ip binding vpn-instance vpna
 ip address 10.1.45.41 255.255.255.0 
 arp broadcast enable
#
interface GigabitEthernet0/0/1.2
 dot1q termination vid 20
 ip binding vpn-instance vpnb
 ip address 10.1.45.42 255.255.255.0 
 arp broadcast enable
#
interface LoopBack0
 ip address 4.4.4.4 255.255.255.255 
#
interface LoopBack1
 ip address 44.44.44.44 255.255.255.255 
#
bgp 100
 router-id 4.4.4.4
 undo default ipv4-unicast
 peer 1.1.1.1 as-number 100 
 peer 1.1.1.1 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 1.1.1.1 enable
 # 
 ipv4-family vpnv4
  policy vpn-target
  peer 1.1.1.1 enable
 #
 ipv4-family vpn-instance vpna 
  network 10.1.45.0 255.255.255.0 
  import-route ospf 2
 #
 ipv4-family vpn-instance vpnb 
  network 10.1.45.0 255.255.255.0 
  import-route ospf 3
#
ospf 1 router-id 4.4.4.4 
 area 0.0.0.0 
  network 4.4.4.4 0.0.0.0 
  network 10.1.14.0 0.0.0.255 
  network 44.44.44.44 0.0.0.0 
#
ospf 2 router-id 4.4.4.4 vpn-instance vpna
 import-route bgp
 area 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
#
ospf 3 router-id 4.4.4.4 vpn-instance vpnb
 import-route bgp
 area 0.0.0.0 
  network 10.1.45.42 0.0.0.0 
```

在 AR4 的配置中，**`ospf 2 router-id 4.4.4.4 vpn-instance vpna`** 是 **<font color="red">将 OSPF 2 进程与 VPN 实例 vpna 绑定，而不仅仅是与某一张 OSPF 路由表绑定</font>**。绑定之后，OSPF 2 进程独立维护自己的邻居表、LSDB 和 OSPF 路由表，**并将计算出的、满足安装条件的路由提交至 vpna 的 IP 路由表**。而没有绑定 VPN 实例的 OSPF 1 进程，则属于公网路由域，其计算出的路由将提交至 Public IP 全局路由表。

一台 OSPF 路由器支持同时运行多个独立的 OSPF 进程（如 ospf 1、ospf 2、ospf 3）。**<font color="red">各进程均维护相互独立的邻居表、链路状态数据库（LSDB）及 OSPF 路由表，在 OSPF 协议层面天然实现路由隔离</font>**。在 MPLS L3VPN 场景中，配置 **`ospf 2 vpn-instance vpna`** 表示将 OSPF 进程 2 独占绑定至 VPN 实例 vpna。因此，执行 **`display ospf 2 routing`** 即可直接查看 vpna 对应的 OSPF 路由表，无需在命令中指定 **`vpn-instance`** 参数。

将 OSPF 进程与 VPN 实例绑定，主要的作用有 3 个：首先限定 OSPF 运行在哪些接口上，由于 OSPF 2 已经与 vpna 绑定，因此 OSPF 2 只能在属于 vpna 的接口上使能，而不能在属于 vpnb 或 Public 的接口上使能；其次就是限定 OSPF 引入路由的范围，由于 OSPF 2 在创建时就已经绑定了 vpna，因此配置 **`import-route bgp`**  命令后，它已经知道应该从 vpna ip 中引入 BGP 路由；最后就是限定 OSPF 计算出的路由安装到哪张 IP 路由表，比如公共 ip 路由表还是 vpna ip 路由表、vpnb ip 路由表。

<div align="center">
    <img src="mpls_static/78.png" width="450"/>
</div>

一台 BGP 路由器通常仅运行单一 BGP 进程（如 bgp 100），公网单播、VPNv4 以及各私网 VPN 实例的路由均由该进程统一承载。为实现不同路由空间的逻辑隔离，BGP 在单一进程内部划分不同的地址族（如 **`ipv4-family unicast`**、**`ipv4-family vpn-instance vpna`** 等），从而为公网及各 VPN 实例分别维护独立的 BGP 路由表。因此查询私网路由时必须显式指明 VPN 实例名称（如 **`display bgp vpnv4 vpn-instance vpna routing-table`**）。

下面详细解释一下这段配置：

```java{.line-numbers}
ospf 2 router-id 4.4.4.4 vpn-instance vpna
 import-route bgp
 area 0.0.0.0
  network 10.1.45.41 0.0.0.0
```

**`network 10.1.45.41 0.0.0.0`** 命令按照发生的先后顺序进行分析：

- AR4 根据 **`network 10.1.45.41 0.0.0.0`** 命令匹配 **`GE0/0/1.1`** 子接口，在该接口上使能 OSPF 2；
- AR4 通过该子接口与 AR5 建立 OSPF 邻接关系，并交换 LSA；
- 由于该接口运行的是 OSPF 2，因此收到的 LSA 将保存至 OSPF 2 的 LSDB；
- OSPF 2 根据自己的 LSDB 进行路由计算，将计算出的有效路由保存至 OSPF 2 路由表。
- OSPF 2 将路由提交给路由管理模块，经过路由优选后，将其安装至 VPNA IP 路由表。

**`import-route bgp`** 命令按照发生的先后顺序进行分析（假设 AR4 已经通过 MP-BGP 从 AR1 学习到了 **`2.2.2.2/32`** 这条 VPN 路由）：

- AR4 收到 AR1 发布的 VPNv4 路由，根据 RT 匹配结果将其导入 vpna 的 BGP 路由表；
- 经过 BGP 选路和路由管理模块的优选后，该路由被安装到 vpna 的 IP 路由表中，协议类型为 IBGP；
- 由于配置了 **`import-route bgp`**，因此 OSPF 2 将 BGP 路由引入 OSPF 协议，并生成相应的 Type5 LSA；
- AR4 将自己生成的 Type5 LSA 保存到 OSPF 2 进程的 LSDB 中，并向 AR5（MCE）泛洪；
- AR5 收到该 LSA 后，保存至对应 OSPF 进程的 LSDB 中。如果满足路由计算条件（包括 DN Bit、Route-tag 防环检查等），则计算出对应的 OSPF 外部路由（保存在 OSPF 路由表中），并在优选后安装至 AR5 的 vpna IP 路由表中。

#### 9.2.4 AR5 的配置

AR5 的配置如下所示：

```java{.line-numbers}
#
 sysname AR5
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 300:1
  vpn-target 111:1 export-extcommunity
  vpn-target 111:1 import-extcommunity
#
ip vpn-instance vpnb
 ipv4-family
  route-distinguisher 300:2
  vpn-target 222:2 export-extcommunity
  vpn-target 222:2 import-extcommunity
#
interface GigabitEthernet0/0/0.1
 dot1q termination vid 10
 ip binding vpn-instance vpna
 ip address 10.1.45.51 255.255.255.0 
 arp broadcast enable
#
interface GigabitEthernet0/0/0.2
 dot1q termination vid 20
 ip binding vpn-instance vpnb
 ip address 10.1.45.52 255.255.255.0 
 arp broadcast enable
#
interface GigabitEthernet0/0/1
 ip binding vpn-instance vpna
 ip address 10.1.56.5 255.255.255.0 
#
interface GigabitEthernet0/0/2
 ip binding vpn-instance vpnb
 ip address 10.1.57.5 255.255.255.0 
#
interface LoopBack0
 ip address 5.5.5.5 255.255.255.255 
#
ospf 2 router-id 5.5.5.5 vpn-instance vpna
 import-route direct route-policy ACCESS-A
 import-route static
 vpn-instance-capability simple
 area 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
#
ospf 3 router-id 5.5.5.5 vpn-instance vpnb
 import-route direct route-policy ACCESS-B
 import-route static
 vpn-instance-capability simple
 area 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
#
route-policy ACCESS-A permit node 10 
 if-match ip-prefix ACCESS-A 
#
route-policy ACCESS-B permit node 10 
 if-match ip-prefix ACCESS-B 
#
ip ip-prefix ACCESS-A index 10 permit 10.1.56.0 24
ip ip-prefix ACCESS-B index 10 permit 10.1.57.0 24
#
ip route-static vpn-instance vpna 6.6.6.6 255.255.255.255 10.1.56.6
ip route-static vpn-instance vpnb 7.7.7.7 255.255.255.255 10.1.57.7
```

接下来讲解一下 AR4 如何与 AR5 确定与对方的哪个 OSPF 进程建立邻居关系。以 VPNA 为例，AR4 上的配置为：

```java{.line-numbers}
// AR4 上和 VPNA 实例绑定的 OSPF 
ospf 2 router-id 4.4.4.4 vpn-instance vpna
 import-route bgp
 area 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
// AR5 上和 VPNA 实例绑定的 OSPF
ospf 2 router-id 5.5.5.5 vpn-instance vpna
 import-route direct route-policy ACCESS-A
 import-route static
 vpn-instance-capability simple
 area 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
```

邻居的建立过程如下所示：

- AR4 根据 OSPF 2 进程下的 **`network 10.1.45.41 0.0.0.0`** 命令，匹配到 **`GE0/0/1.1`** 子接口，在该子接口上使能 OSPF 2，并将其划入 Area 0；
- AR5 根据 OSPF 2 进程下的 **`network 10.1.45.51 0.0.0.0`** 命令，匹配到 **`GE0/0/0.1`** 子接口，在该子接口上使能 OSPF 2，并将其划入 Area 0；
- AR4 的 OSPF 2 进程通过 **`GE0/0/1.1`** 子接口发送 Hello 报文（带有 **`vlan id 10`**）；
- 当 AR5 的 **`GE0/0/0`** 物理接口收到该报文后，根据 VLAN Tag 中的 **`VLAN ID 10`**，将该报文交给 **`GE0/0/0.1`** 子接口进行处理。由于 **`GE0/0/0.1`** 子接口运行的是 OSPF 2，因此该 Hello 报文会交给 AR5 的 OSPF 2 进程处理；
- AR5 的 OSPF 2 进程收到 Hello 报文后，检查其中的参数。如果符合邻居建立条件，就与 AR4 建立邻居关系；
- 随后，双方通过 DD、LSR、LSU、LSAck 等报文完成链路状态数据库的同步，最终建立 Full 状态的 OSPF 邻接关系；

整个过程中，**<font color="red">AR5 并不是通过检查 Hello 报文中的 OSPF 进程号来决定将其交给哪个 OSPF 进程，而是根据报文的接收接口及该接口所属的 OSPF 进程来决定的</font>**。

### 9.3 实验结果

经过实验验证，AR2 可以和 AR6 互相访问，AR3 可以和 AR7 互相访问。

```java{.line-numbers}
<AR2>ping -a 2.2.2.2 6.6.6.6
  PING 6.6.6.6: 56  data bytes, press CTRL_C to break
    Request time out
    Reply from 6.6.6.6: bytes=56 Sequence=2 ttl=252 time=60 ms
    Reply from 6.6.6.6: bytes=56 Sequence=3 ttl=252 time=40 ms
    Reply from 6.6.6.6: bytes=56 Sequence=4 ttl=252 time=40 ms
    Reply from 6.6.6.6: bytes=56 Sequence=5 ttl=252 time=30 ms

  --- 6.6.6.6 ping statistics ---
    5 packet(s) transmitted
    4 packet(s) received
    20.00% packet loss
    round-trip min/avg/max = 30/42/60 ms
<AR3>ping -a 3.3.3.3 7.7.7.7
  PING 7.7.7.7: 56  data bytes, press CTRL_C to break
    Request time out
    Reply from 7.7.7.7: bytes=56 Sequence=2 ttl=252 time=60 ms
    Reply from 7.7.7.7: bytes=56 Sequence=3 ttl=252 time=40 ms
    Reply from 7.7.7.7: bytes=56 Sequence=4 ttl=252 time=30 ms
    Reply from 7.7.7.7: bytes=56 Sequence=5 ttl=252 time=30 ms

  --- 7.7.7.7 ping statistics ---
    5 packet(s) transmitted
    4 packet(s) received
    20.00% packet loss
    round-trip min/avg/max = 30/40/60 ms
```

AR2 和 AR3 之间相互隔离，AR2 和 AR7 之间也是相互隔离，无法互相访问。同理，AR3 和 AR6 之间相互隔离，AR6 和 AR7 之间也是相互隔离。

```java{.line-numbers}
<AR2>ping -a 2.2.2.2 3.3.3.3
  PING 3.3.3.3: 56  data bytes, press CTRL_C to break
    Request time out
    Request time out
    Request time out
    Request time out
    Request time out

  --- 3.3.3.3 ping statistics ---
    5 packet(s) transmitted
    0 packet(s) received
    100.00% packet loss
<AR2>ping -a 2.2.2.2 7.7.7.7
  PING 7.7.7.7: 56  data bytes, press CTRL_C to break
    Request time out
    Request time out
    Request time out
    Request time out
    Request time out

  --- 7.7.7.7 ping statistics ---
    5 packet(s) transmitted
    0 packet(s) received
    100.00% packet loss
<AR3>ping -a 3.3.3.3 6.6.6.6
  PING 6.6.6.6: 56  data bytes, press CTRL_C to break
    Request time out
    Request time out
    Request time out
    Request time out
    Request time out

  --- 6.6.6.6 ping statistics ---
    5 packet(s) transmitted
    0 packet(s) received
    100.00% packet loss
<AR6>ping -a 6.6.6.6 7.7.7.7
  PING 7.7.7.7: 56  data bytes, press CTRL_C to break
    Request time out
    Request time out
    Request time out
    Request time out
    Request time out

  --- 7.7.7.7 ping statistics ---
    5 packet(s) transmitted
    0 packet(s) received
    100.00% packet loss
```

## 10.Intranet 与 Extranet 组网实验

### 10.1 网络拓扑图

接下来，我们通过如下网络拓扑来介绍 MPLS VPN 的 Intranet 和 Extranet 组网方式，重点研究如何通过路由泄漏实现不同 VPN 实例之间的选择性互通。

<div align="center">
    <img src="mpls_static/79.png" width="750"/>
</div>

在上述网络拓扑中，AR1（CE1）和 AR5（CE3）分别代表 A 公司的总部和分公司，属于 VPN A。AR11（CE2）和 AR55（CE4）分别代表 B 公司的总部和分公司，属于 VPN B。AR2 和 AR4 分别作为运营商的 PE1 和 PE2。运营商骨干网运行 OSPF 和 MPLS LDP，PE1 与 PE2 之间建立 MP-iBGP 邻居关系。PE 与 CE 之间均使用 OSPF 交换私网路由信息。

本次实验需要实现以下组网需求：

- A 公司总部与分公司之间能够相互访问。
- B 公司总部与分公司之间能够相互访问。
- **<font color="red">A 公司总部与 B 公司总部之间能够共享部分业务资源，即 AR1 的 **`10.1.11.11/32`** 与 AR11 的 **`10.11.11.11/32`** 能够相互访问，但 B 公司总部不能访问 AR1 的 **`10.1.22.22/32`**</font>**。
- 除上述允许共享的业务地址外，其余不同 VPN 之间的业务网络仍然保持隔离。

**同一公司内部总部与分公司之间的互通属于 Intranet 组网，而不同公司总部之间的部分业务互通则属于 Extranet 组网**。本次实验首先利用 MPLS VPN 实现 VPN A 和 VPN B 各自内部站点之间的互通以及不同 VPN 之间的路由隔离，然后在 AR2 上通过 Route-Policy 和 RT 属性控制指定业务路由在不同 VPN 实例之间的交叉导入，从而实现两个 VPN 之间的选择性路由泄漏。

上述网络拓扑对应的逻辑拓扑图如下所示：

<div align="center">
    <img src="mpls_static/80.png" width="650"/>
</div>

### 10.2 网络配置

AR2 的配置如下所示：

```java{.line-numbers}
#
 sysname AR2
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:1
  vpn-target 111:1 export-extcommunity
  vpn-target 111:1 333:3 import-extcommunity
  export route-policy A-EXPORT
#
ip vpn-instance vpnb
 ipv4-family
  route-distinguisher 100:2
  vpn-target 222:2 export-extcommunity
  vpn-target 222:2 333:3 import-extcommunity
  export route-policy B-EXPORT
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
 ip binding vpn-instance vpnb
 ip address 10.1.211.2 255.255.255.0 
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
  undo peer 10.1.4.4 enable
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
 import-route bgp
 domain-id 0.0.0.10
 area 0.0.0.0 
  network 10.1.12.0 0.0.0.255 
#
ospf 3 router-id 2.2.2.2 vpn-instance vpnb
 import-route bgp
 domain-id 0.0.0.20
 area 0.0.0.0 
  network 10.1.211.0 0.0.0.255 
#
route-policy A-EXPORT permit node 10 
 if-match ip-prefix A-SHARED 
 apply extcommunity rt 333:3 additive 
#
route-policy A-EXPORT permit node 20 
#
route-policy B-EXPORT permit node 10 
 if-match ip-prefix B-SHARED 
 apply extcommunity rt 333:3 additive 
#
route-policy B-EXPORT permit node 20 
#
ip ip-prefix A-SHARED index 10 permit 10.1.11.11 32
ip ip-prefix B-SHARED index 10 permit 10.11.11.11 32
```

AR4 的配置如下所示：

```java{.line-numbers}
#
 sysname AR4
#
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 200:1
  vpn-target 111:1 export-extcommunity
  vpn-target 111:1 import-extcommunity
#
ip vpn-instance vpnb
 ipv4-family
  route-distinguisher 200:2
  vpn-target 222:2 export-extcommunity
  vpn-target 222:2 import-extcommunity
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
interface GigabitEthernet0/0/2
 ip binding vpn-instance vpnb
 ip address 10.1.55.4 255.255.255.0 
#
interface LoopBack0
 ip address 10.1.4.4 255.255.255.255 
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
 ipv4-family vpn-instance vpna 
  import-route ospf 2
 #
 ipv4-family vpn-instance vpnb 
  import-route ospf 3
#
ospf 1 router-id 4.4.4.4 
 area 0.0.0.0 
  network 10.1.4.4 0.0.0.0 
  network 10.1.34.0 0.0.0.255 
#
ospf 2 router-id 3.3.3.3 vpn-instance vpna
 import-route bgp
 domain-id 0.0.0.10
 area 0.0.0.0 
  network 10.1.45.0 0.0.0.255 
#
ospf 3 router-id 3.3.3.3 vpn-instance vpnb
 import-route bgp
 domain-id 0.0.0.20
 area 0.0.0.0 
  network 10.1.55.0 0.0.0.255 
```

### 10.3 路由泄露

在 AR2 上创建 VPNA 和 VPNB 以后，各 VPN-instance 之间相互独立，并且也与公网路由转发表相互独立。为了实现 A 总公司与 B 总公司之间的部分业务互通，可以在 AR2 上通过出口路由策略（Export Route-Policy），为指定的 VPN 路由（**`10.1.11.11/32`** 和 **`10.11.11.11/32`**）额外添加 **`RT 333:3`**，同时让 vpna 和 vpnb 都配置该 Import RT，从而实现选择性的路由泄漏。

由于两个 VPN 实例位于同一台 PE 路由器上，因此这种路由泄漏也称为本地路由交叉（LocalCross）。根据 RFC 4364 可知，It is possible to distribute routes from one VRF to another, even if both VRFs are in the same PE, even though in this case one cannot say that the route has been distributed by BGP.  Nevertheless, the decision to distribute a particular route from one VRF to another within a single PE is the same decision that would be made if the VRFs were on different PEs.  That is, it depends on the Route Target attribute that is assigned to the route (or would be assigned if the route were distributed by BGP), and the import target of the second VRF. 也就是说即使两个 VRF 位于同一台 PE 路由器上，也可以将路由从一个 VRF 分发到另一个 VRF，所依据的规则与两个 VRF 位于不同 PE 上时完全相同。

**<font color="red">因此 RT 本地交叉就是在同一台 PE 路由器内部，通过匹配 Export RT 和 Import RT，将一个 VPN 实例中的符合条件的 BGP 路由导入另一个 VPN 实例</font>**。

#### 10.3.1 vpna 中的路由泄漏到 vpnb

vpna 中的路由（**`10.1.11.11/32`**）泄漏到 vpnb 中的过程如下所示：

- AR2 通过 OSPF 2 学习该路由，并将其安装到 vpna IP 路由表中。

```java{.line-numbers}
<AR2>display ip routing-table vpn-instance vpna 10.1.11.11
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpna
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
     10.1.11.11/32  OSPF    10   1           D   10.1.12.1       GigabitEthernet0/0/0
```

- BGP vpna 通过 **`import-route ospf 2`** 将该路由引入 BGP vpna 路由表。
- 在导出 VPN 路由时，出口策略 A-EXPORT 匹配该路由，并通过 **`apply extcommunity rt 333:3 additive`** 追加 **`RT 333:3`**，此时该 VPN 路由携带的 RT 为 **`111:1`** 和 **`333:3`**。

```java{.line-numbers}
[AR2]display bgp vpnv4 vpn-instance vpnb routing-table 10.1.11.11

 BGP local router ID : 10.1.2.2
 Local AS number : 100

 VPN-Instance vpnb, Router ID 10.1.2.2:
 Paths:   1 available, 1 best, 1 select
 BGP routing table entry information of 10.1.11.11/32:
 Route Duration: 00h01m41s  
 Direct Out-interface: GigabitEthernet0/0/0
 Original nexthop: 10.1.12.1
 Qos information : 0x0
 Ext-Community:RT <333 : 3>, RT <111 : 1>, 
               OSPF DOMAIN ID <0.0.0.10 : 0>, OSPF RT <0.0.0.0 : 1 : 0>, 
               OSPF ROUTER ID <2.2.2.2 : 0>
 AS-path Nil, origin incomplete, MED 2, pref-val 0, valid, local, best, select, active, pre 255
 Not advertised to any peer yet
```

- 由于该路由携带的 **`RT 333:3`** 与 vpnb 的 **`Import RT (222:2 333:3)`** 匹配，因此该路由被本地交叉导入 BGP vpnb，经过优选后进入 vpnb IP 路由表。

```java{.line-numbers}
[AR2]display ip routing-table vpn-instance vpnb 10.1.11.11
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpnb
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
     10.1.11.11/32  BGP     255  2           D   10.1.12.1       GigabitEthernet0/0/0
```

- OSPF 3 通过 **`import-route bgp`** 引入该路由，并向 AR11 通告。由于 A 公司的 domain id 为 **`0.0.0.10`**，B 公司的 domain id 为 **`0.0.0.20`**，因为两个 OSPF Domain ID 不同，因此 AR2 使用 LSA 向 AR11 通告该路由时，使用 OSPF 外部路由（Type5 LSA）。

#### 10.3.2 vpnb 中的路由泄漏到 vpna

vpnb 中的路由（**`10.11.11.11/32`**）泄漏到 vpna 中的过程如下所示：

- AR2 通过 OSPF 3 学习该路由，并将其安装到 vpnb IP 路由表中。

```java{.line-numbers}
[AR2]display ip routing-table vpn-instance vpnb 10.11.11.11
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpnb
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
    10.11.11.11/32  OSPF    10   1           D   10.1.211.11     GigabitEthernet0/0/1
```

- BGP vpnb 通过 **`import-route ospf 3`** 将该路由引入 BGP vpnb 路由表。
- 在导出 VPN 路由时，出口策略 B-EXPORT 匹配该路由，并通过 **`apply extcommunity rt 333:3 additive`** 追加 **`RT 333:3`**，此时该 VPN 路由携带的 RT 为 **`222:2`** 和 **`333:3`**。

```java{.line-numbers}
[AR2]display bgp vpnv4 vpn-instance vpna routing-table 10.11.11.1

 BGP local router ID : 10.1.2.2
 Local AS number : 100

 VPN-Instance vpna, Router ID 10.1.2.2:
 Paths:   1 available, 1 best, 1 select
 BGP routing table entry information of 10.11.11.11/32:
 Route Duration: 00h09m45s  
 Direct Out-interface: GigabitEthernet0/0/1
 Original nexthop: 10.1.211.11
 Qos information : 0x0
 Ext-Community:RT <333 : 3>, RT <222 : 2>, 
               OSPF DOMAIN ID <0.0.0.20 : 0>, OSPF RT <0.0.0.0 : 1 : 0>, 
               OSPF ROUTER ID <2.2.2.2 : 0>
 AS-path Nil, origin incomplete, MED 2, pref-val 0, valid, local, best, select, active, pre 255
 Not advertised to any peer yet
```

- 由于该路由携带的 **`RT 333:3`** 与 vpna 的 **`Import RT (111:1 333:3)`** 匹配，因此该路由被本地交叉导入 BGP vpna，经过优选后进入 vpna IP 路由表。

```java{.line-numbers}
[AR2]display ip routing-table vpn-instance vpna 10.11.11.11
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : vpna
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
    10.11.11.11/32  BGP     255  2           D   10.1.211.11     GigabitEthernet0/0/1
```

- OSPF 2 通过 **`import-route bgp`** 引入该路由，并向 AR1 通告。由于 A 公司的 domain id 为 **`0.0.0.10`**，B 公司的 domain id 为 **`0.0.0.20`**，因为两个 OSPF Domain ID 不同，因此 AR2 使用 LSA 向 AR1 通告该路由时，使用 OSPF 外部路由（Type5 LSA）。

>BGP 的 **`import-route ospf 2`** 不仅可以引入 vpna ip 路由表中的活跃 OSPF 路由，还可以引入 OSPF 2 使能接口对应的活跃直连网段路由。

### 10.4 数据层面

这里以 AR11 的 Loopback0 地址 **`10.11.11.11`** 访问 AR1 的 Loopback0 地址 **`10.1.11.11`** 为例，分析整个数据转发过程。

```java{.line-numbers}
<AR11>ping -a 10.11.11.11 10.1.11.11
  PING 10.1.11.11: 56  data bytes, press CTRL_C to break
    Reply from 10.1.11.11: bytes=56 Sequence=1 ttl=254 time=70 ms
    Reply from 10.1.11.11: bytes=56 Sequence=2 ttl=254 time=30 ms
    Reply from 10.1.11.11: bytes=56 Sequence=3 ttl=254 time=30 ms
    Reply from 10.1.11.11: bytes=56 Sequence=4 ttl=254 time=20 ms
    Reply from 10.1.11.11: bytes=56 Sequence=5 ttl=254 time=30 ms

  --- 10.1.11.11 ping statistics ---
    5 packet(s) transmitted
    5 packet(s) received
    0.00% packet loss
    round-trip min/avg/max = 20/36/70 ms
```

首先，AR11 查询本地 IP 路由表，匹配到通过 OSPF Type5 LSA 学习到的 **`10.1.11.11/32`** 路由，该路由的下一跳为 AR2 的接口地址 **`10.1.211.2`**。因此，AR11 通过普通 IP 转发的方式，将 ICMP 报文发送给 AR2。

```java{.line-numbers}
<AR11>display ip routing-table 10.1.11.11
Route Flags: R - relay, D - download to fib
------------------------------------------------------------------------------
Routing Table : Public
Summary Count : 1
Destination/Mask    Proto   Pre  Cost      Flags NextHop         Interface
     10.1.11.11/32  O_ASE   150  2           D   10.1.211.2      GigabitEthernet0/0/0
```

AR2 从 **`GE0/0/1`** 接口接收到该 IP 报文后，根据入接口绑定的 VPN 实例 vpnb，查询 vpnb 对应的 FIB 表，匹配到通过路由泄露导入 vpnb 实例的 **`10.1.11.11/32`** 转发表项。由于该路由是从 vpna 本地交叉导入的，**<font color="red">因此其转发信息能够关联到原始 vpna 路由对应的转发路径，最终获得实际下一跳 `10.1.12.1` 和出接口 `GE0/0/0`，整个数据层面转发过程中没有压入私网标签</font>**。

```java{.line-numbers}
<AR2>display fib vpn-instance vpnb 10.1.11.11
  Route Entry Count: 1
Destination/Mask   Nexthop         Flag  TimeStamp     Interface      TunnelID
10.1.11.11/32      10.1.12.1       DGHU  t[3662]       GE0/0/0        0x0
<AR2>display fib vpn-instance vpnb 10.1.11.11 verbose 
  Route Entry Count: 1
 Destination: 10.1.11.11          Mask     : 255.255.255.255     
 Nexthop    : 10.1.12.1           OutIf    : GigabitEthernet0/0/0
 LocalAddr  : 10.1.12.2           LocalMask: 0.0.0.0             
 Flags      : DGHU                Age      : 1355sec             
 ATIndex    : 0                   Slot     : 0                   
 LspFwdFlag : 0                   LspToken : 0x0                 
 InLabel    : NULL                OriginAs : 0  
```

### 10.5 跨 VPN 实例的静态路由

