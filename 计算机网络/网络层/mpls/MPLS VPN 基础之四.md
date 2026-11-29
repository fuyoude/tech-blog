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

## 9.MCE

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


我们来看 AR2（CE1）的配置：

bgp 65001
 router-id 2.2.2.2
 peer 10.1.12.1 as-number 100
 #
 ipv4-family unicast
  undo synchronization
  network 2.2.2.2 255.255.255.255
  peer 10.1.12.1 enable

由于 AR2 的 Loopback0 接口配置了 2.2.2.2/32，因此 AR2 的公网 IP 路由表中已经存在一条 2.2.2.2/32 的 Direct 路由。

但是，这条直连路由不会自动进入 BGP 路由表。因此需要执行：

network 2.2.2.2 255.255.255.255

由于这条命令是在 ipv4-family unicast 视图下执行的，所以其作用是将 AR2 公网 IP 路由表中的 2.2.2.2/32 引入 AR2 公网 BGP IPv4 单播路由表。

AR2 执行 network 2.2.2.2 255.255.255.255，首先是将 AR2 公网 IP 路由表中的 2.2.2.2/32 路由引入 AR2 自己的 BGP IPv4 单播路由表。

随后，AR2 通过 eBGP 将该路由通告给 AR1。AR1 首先在 vpna 的 BGP 路由表中接收并处理该路由，经过 BGP 选路及路由管理模块的优选后，才会将其安装至 vpna 的 IP 路由表。

按照发生的先后顺序，可以分为以下几个步骤：

① AR2 根据 Loopback0 接口的 IP 地址，在自己的公网 IP 路由表中生成 2.2.2.2/32 的直连路由。

② AR2 通过 network 命令，将该直连路由引入自己的公网 BGP 路由表。

③ AR2 通过 BGP Update 报文，将 2.2.2.2/32 通告给 eBGP 邻居 AR1，此时携带的主要路由信息为：

④ AR1 收到该 BGP Update 报文。由于 AR1 是在以下视图中配置与 AR2 的 eBGP 邻居关系的：

bgp 100
 ipv4-family vpn-instance vpna
  peer 10.1.12.2 as-number 65001

因此，AR1 将收到并接受的 BGP 路由放入 vpna 的 BGP 路由表，而不是公网 BGP 路由表。

⑤ AR1 对 vpna BGP 路由表中的路由进行 BGP 优选，然后将优选路由提交给路由管理模块。在满足下一跳可达、协议优选等条件后，将该路由安装至 vpna 的 IP 路由表，协议类型为 EBGP。

RFC 4271 §9.1.2 也明确区分了 BGP 自身的路由优选与 IP 路由表的安装过程。即使某条路由被 BGP 优选，也不代表它一定能够取代 IP 路由表中其他协议的路由。
rfc-editor.org

⑥ 此外，AR1 还可以将满足发布条件的这条 BGP 路由添加 RD、Export RT，并分配 VPN 标签，转换为 VPNv4 路由，通过 MP-BGP 发布给 AR4。

ospf 2 router-id 4.4.4.4 vpn-instance vpna 是将 OSPF 2 进程与 VPN 实例 vpna 绑定，而不仅仅是与某一张 OSPF 路由表绑定。

绑定之后，OSPF 2 进程独立维护自己的邻居表、LSDB 和 OSPF 协议路由表，并将计算出的、满足安装条件的路由提交至 vpna 的 IP 路由表。

而没有绑定 VPN 实例的 OSPF 1 进程，则属于公网路由域，其计算出的路由将提交至 Public IP 全局路由表。

ospf 2 router-id 4.4.4.4 vpn-instance vpna
 import-route bgp
 area 0.0.0.0
  network 10.1.45.41 0.0.0.0

按照发生的先后顺序进行分析：

① AR4 根据 network 10.1.45.41 0.0.0.0 命令匹配 GE0/0/1.1 子接口，在该接口上使能 OSPF 2，并将其划入 Area 0。

② AR4 通过该子接口与 AR5 建立 OSPF 邻接关系，并交换 LSA。

③ 由于该接口运行的是 OSPF 2，因此收到并接受的 LSA 将保存至 OSPF 2 的 LSDB，而不会进入 OSPF 1 或 OSPF 3 的 LSDB。

④ OSPF 2 根据自己的 LSDB 进行路由计算，将计算出的有效路由保存至 OSPF 2 协议路由表，也就是你所理解的 VPNA OSPF 路由表。

⑤ OSPF 2 将符合条件的路由提交给路由管理模块，经过路由优选后，将其安装至 VPNA IP 路由表，而不是 Public IP 路由表或者 VPNB IP 路由表。

OSPF 是以进程为单位独立维护邻居表、LSDB 和 OSPF 协议路由表的。因此，OSPF 1、OSPF 2 和 OSPF 3 本身就是相互独立的进程，并不依赖 VPN 实例来区分各自的协议路由表。在查询 OSPF 协议路由表或 LSDB 时，只需要指定 OSPF 进程号，无须再指定 VPN 实例名称。

将 OSPF 进程与 VPN 实例绑定，主要是为了明确该 OSPF 进程所属的路由域，使其能够在对应 VPN 实例中运行，并将计算出的、满足安装条件的路由提交至该 VPN 实例的 IP 路由表。

与 OSPF 不同，在本实验的华为 VRP 系统中，同一个 BGP 进程下可以包含公网 IPv4 单播地址族以及多个 VPN 实例 IPv4 地址族。因此，在单独查询某个 VPN 实例的 BGP 路由表时，需要指定相应的 VPN 实例名称。

假设 AR4 已经通过 MP-BGP 从 AR1 学习到了 2.2.2.2/32 这条 VPN 路由，那么按照发生的先后顺序：

① AR4 收到 AR1 发布的 VPNv4 路由，根据 RT 匹配结果将其导入 vpna 的 BGP 路由表。

② 经过 BGP 选路和路由管理模块的优选后，该路由被安装到 vpna 的 IP 路由表中，协议类型为 IBGP。

③ 由于 AR4 的 OSPF 2 进程配置了 import-route bgp，因此 OSPF 2 将符合引入条件的 BGP 路由引入 OSPF 协议，并生成相应的 LSA。

在本实验中，由于 2.2.2.2/32 最初是 AR2 通过 eBGP 发布给 AR1 的，并非来自 OSPF 域，因此按照 RFC 4577 的规定，AR4 正常情况下会为其生成一条 Type 5 LSA。

④ AR4 将自己生成的 Type 5 LSA 保存到 OSPF 2 进程的 LSDB 中，并向 AR5（MCE）泛洪。

1. import-route bgp：将 BGP 路由引入 OSPF，以 LSA 的形式发布

以 AR4 的 OSPF 2 进程为例：

ospf 2 router-id 4.4.4.4 vpn-instance vpna
 import-route bgp

假设 AR4 已经通过 MP-BGP 从 AR1 学习到了 2.2.2.2/32 这条 VPN 路由，那么按照发生的先后顺序：

① AR4 收到 AR1 发布的 VPNv4 路由，根据 RT 匹配结果将其导入 vpna 的 BGP 路由表。

② 经过 BGP 选路和路由管理模块的优选后，该路由被安装到 vpna 的 IP 路由表中，协议类型为 IBGP。

③ 由于 AR4 的 OSPF 2 进程配置了 import-route bgp，因此 OSPF 2 将符合引入条件的 BGP 路由引入 OSPF 协议，并生成相应的 LSA。

在本实验中，由于 2.2.2.2/32 最初是 AR2 通过 eBGP 发布给 AR1 的，并非来自 OSPF 域，因此按照 RFC 4577 的规定，AR4 正常情况下会为其生成一条 Type 5 LSA。

④ AR4 将自己生成的 Type 5 LSA 保存到 OSPF 2 进程的 LSDB 中，并向 AR5（MCE）泛洪。

⑤ AR5 收到该 LSA 后，将其保存至对应 OSPF 进程的 LSDB 中。如果满足路由计算条件（包括 DN Bit、Route-tag 防环检查等），则计算出对应的 OSPF 外部路由，并在优选后安装至 AR5 的 vpna IP 路由表中。

3. network 10.1.45.41 0.0.0.0：在指定接口上使能 OSPF

再来看另外一条命令：

ospf 2 router-id 4.4.4.4 vpn-instance vpna
 area 0.0.0.0
  network 10.1.45.41 0.0.0.0

这里的 network 命令与 BGP 的 network 命令有本质区别。

OSPF 的 network 命令不是从 IP 路由表中匹配某条路由并进行引入，而是根据 IP 地址和反掩码匹配本地接口，使匹配的接口运行 OSPF，并将其划入指定的 OSPF 区域。

华为官方文档中也明确指出，OSPF 的 network 命令需要匹配接口的主 IP 地址，或者可以直接在接口下使用 ospf enable 命令使能 OSPF。

结合本实验，该命令匹配 AR4 的 GE0/0/1.1 子接口。

执行该命令后，会发生以下过程：

AR4 匹配 IP 地址为 10.1.45.41 的本地子接口。

在该接口上使能 OSPF 2，并将其划入 Area 0。

在满足条件的情况下，通过 Hello 报文与 AR5 建立 OSPF 邻居关系。

生成相应的 Router-LSA，描述接口及链路状态信息；如果是广播型网络且满足条件，DR 还会生成 Network-LSA。

将相应的 LSA 保存至 OSPF 2 的 LSDB，并进行泛洪。

这里还需要注意，0.0.0.0 是用于精确匹配接口 IP 地址的反掩码，并不代表 OSPF 要发布一条 10.1.45.41/32 的主机路由。实际通告的网络信息取决于接口的实际掩码、OSPF 网络类型及邻接状态。

2. AR4 和 AR5 是如何确定与对方的哪个 OSPF 进程建立邻居关系的？

以 VPNA 为例，AR4 上的配置为：

ospf 2 router-id 4.4.4.4 vpn-instance vpna
 import-route bgp
 area 0.0.0.0
  network 10.1.45.41 0.0.0.0

假设 AR5 上对应的配置为：

ospf 2 router-id 5.5.5.5 vpn-instance vpna
 area 0.0.0.0
  network 10.1.45.51 0.0.0.0

按照发生的先后顺序进行分析。

① AR4 根据 OSPF 2 进程下的 network 10.1.45.41 0.0.0.0 命令，匹配到 GE0/0/1.1 子接口，在该子接口上使能 OSPF 2，并将其划入 Area 0。

② AR5 根据 OSPF 2 进程下的 network 10.1.45.51 0.0.0.0 命令，匹配到 GE0/0/0.1 子接口，在该子接口上使能 OSPF 2，并将其划入 Area 0。

③ AR4 的 OSPF 2 进程通过 GE0/0/1.1 子接口发送 Hello 报文。在默认以太网 Broadcast 网络类型下，报文的封装如下：

AR4 → AR5 · OSPF Hello Packet

VLAN ID	10
Source IP	10.1.45.41
Destination IP	224.0.0.5
IP Protocol	89（OSPF）
Router ID	4.4.4.4
Area ID	0.0.0.0
OSPF Process ID	

不存在该字段

④ 当 AR5 的 GE0/0/0 物理接口收到该报文后，根据 VLAN Tag 中的 VLAN ID 10，将该报文交给 GE0/0/0.1 子接口进行处理。

由于 GE0/0/0.1 子接口绑定了 VPN 实例 vpna，并且在该接口上运行的是 OSPF 2，因此该 Hello 报文会交给 AR5 的 OSPF 2 进程处理。

⑤ AR5 的 OSPF 2 进程收到 Hello 报文后，检查其中的 Area ID、Hello Interval、Dead Interval、网络掩码、认证信息等参数。如果符合邻居建立条件，就与 AR4 建立邻居关系。

⑥ 随后，双方通过 DD、LSR、LSU、LSAck 等报文完成链路状态数据库的同步，最终建立 Full 状态的 OSPF 邻接关系。

VPNB 的 OSPF 邻居建立过程完全类似，只不过使用的是 VLAN 20 和对应的子接口。

整个过程中，AR5 并不是通过检查 Hello 报文中的 OSPF 进程号来决定将其交给哪个 OSPF 进程，而是根据报文的接收接口及该接口所属的 OSPF 进程来决定的。