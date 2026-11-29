# Enterprise Network Lab · 双核心冗余企业园区网

> 基于 Huawei eNSP 设计并落地的中型企业园区网：三层组网、双核心冗余、多协议协同，含完整设计文档、设备配置与验证记录。

![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Huawei%20eNSP-blue)
![Devices](https://img.shields.io/badge/devices-15-orange)
![Protocols](https://img.shields.io/badge/MSTP%20%7C%20VRRP%20%7C%20LACP%20%7C%20OSPF%20%7C%20DHCP%20%7C%20ACL%20%7C%20NAT-7ab87a)

![网络拓扑](docs/images/topology.png)

## 项目概述

面向三层楼办公场景的中小企业园区网，覆盖 **5 个业务部门 + 独立服务器区**，采用「接入层 — 核心层 — 出口层」三层标准化架构：

| 层次 | 设备 | 职责 |
|---|---|---|
| 出口层 | AR2240 ×1（+ 运营商模拟 AR2240 ×1） | ACL 上网权限管控、Easy-IP 动态 NAT、Web 服务器静态 NAT 发布 |
| 核心层 | S5700 三层交换机 ×2 | VLAN 间路由、MSTP + VRRP 双核心冗余、LACP 链路聚合、全局 DHCP |
| 接入层 | S3700 二层交换机 ×3 | 楼层终端接入、VLAN 划分、双上联核心 |

**设计目标**：内网按部门隔离、任意单点故障不影响业务、终端地址自动分配、内网受控访问外网、Web 业务对外发布。

## 网络架构

```mermaid
graph LR
    subgraph WAN["外网模拟"]
        CLIENT["外网终端<br>200.200.2.0/24"] --- AR2["AR2 运营商<br>200.200.1.2/24"]
    end
    AR2 --- AR1["AR1 出口路由器<br>ACL + NAT / 200.200.1.1/24"]
    AR1 --- CORE1
    AR1 --- CORE2
    subgraph CORE["核心层 · 双核心冗余"]
        CORE1["Core1 (S5700)<br>MSTP 实例1 根桥<br>VRRP Master: VLAN10/20/30"]
        CORE2["Core2 (S5700)<br>MSTP 实例2 根桥<br>VRRP Master: VLAN40/50/60"]
    end
    CORE1 === LACP["Eth-Trunk1 · LACP"] === CORE2
    CORE1 --- ACC1["接入 SW（1F）"]
    CORE1 --- ACC2["接入 SW（2F）"]
    CORE1 --- ACC3["接入 SW（3F）"]
    CORE2 --- ACC1
    CORE2 --- ACC2
    CORE2 --- ACC3
    ACC1 --- PC1["市场部 VLAN10"]
    ACC1 --- PC2["财务部 VLAN40"]
    ACC2 --- PC3["人力部 VLAN30"]
    ACC2 --- PC4["财务部 VLAN40"]
    ACC3 --- PC5["市场部 VLAN10"]
    ACC3 --- PC6["采购部 VLAN50"]
    CORE1 --- SRV["Web 服务器<br>192.168.60.2 · VLAN60"]
```

核心交换机之间通过 **Eth-Trunk（LACP）** 互联；三台接入交换机全部 **双上联** 两台核心，消除单链路故障；服务器区挂载在核心层 VLAN60 下，与办公网段逻辑隔离。

## 核心设计

### 1. MSTP + VRRP 上下层联动，双核心负载分担

这是本项目最核心的设计决策：**二层根桥与三层网关主备保持同侧**，流量路径最优，杜绝跨核心绕转。

| 实例 / 备份组 | VLAN 范围 | MSTP 根桥 | VRRP Master（优先级 120） |
|---|---|---|---|
| MSTP 实例 1 / VRID 10·20·30 | 市场部、信息部、人力部 | **Core1** | **Core1** |
| MSTP 实例 2 / VRID 40·50·60 | 财务部、采购部、服务器区 | **Core2** | **Core2** |

<details>
<summary>MSTP 域配置（所有交换机一致，域名 / 修订级别 / 实例映射三项必须匹配）</summary>

```vrp
stp region-configuration
 region-name MSTP-DOMAIN
 revision-level 1
 instance 1 vlan 10 20 30
 instance 2 vlan 40 50 60
 active region-configuration
#
stp instance 1 root primary      # Core1
stp instance 2 root secondary    # Core1（Core2 反向对称配置）
```

</details>

<details>
<summary>VRRP 网关冗余（每个 VLAN 一个备份组，虚拟网关 192.168.x.1）</summary>

```vrp
interface Vlanif10
 ip address 192.168.10.2 255.255.255.0        # Core1 实体地址
 vrrp vrid 10 virtual-ip 192.168.10.1          # 业务网关
 vrrp vrid 10 priority 120                     # Core1 为 VLAN10/20/30 主
```

</details>

### 2. LACP 链路聚合骨干

双核心之间 GE0/0/23–24 两条物理链路捆绑为 Eth-Trunk1（`mode lacp-static`），带宽翻倍且单链路故障零中断，Trunk 放行全部业务 VLAN。

### 3. OSPF 动态路由 + 默认路由下发

全网（两台核心 + 出口路由器）运行 OSPF Area 0，业务网段与 /30 骨干互联网段统一宣告；出口路由器通过 `default-route-advertise` 向全网下发默认路由，内网设备零静态路由即可到达外网。链路故障时路由自动收敛，与二层冗余形成端到端自愈。

### 4. 边界安全：ACL + NAT 组合

- **上网权限**：基础 ACL 2000 仅放行市场部（VLAN10）、采购部（VLAN50）及服务器区网段，其余部门外网访问在出口被拦截
- **动态 NAT**：Easy-IP 方式复用出口公网地址，授权网段共享出网
- **业务发布**：Web 服务器 192.168.60.2 与公网 200.200.1.10 一对一静态映射，外网用户经固定公网地址访问内网业务，同时隐藏内网真实拓扑

<details>
<summary>出口路由器 NAT / ACL 配置节选</summary>

```vrp
acl number 2000
 rule 5 permit source 192.168.10.0 0.0.0.255    # 市场部
 rule 10 permit source 192.168.50.0 0.0.0.255   # 采购部
 rule 15 permit source 192.168.60.0 0.0.0.255   # 服务器区
 rule 20 deny
#
interface GigabitEthernet0/0/2
 ip address 200.200.1.1 255.255.255.0
 nat static global 200.200.1.10 inside 192.168.60.2 netmask 255.255.255.255
 nat outbound 2000
#
ospf 1 router-id 10.0.0.3
 default-route-advertise
```

</details>

### 5. 全局 DHCP 地址自动分配

双核心均部署全局地址池（vlan10–60 各一池），网关统一指向 VRRP 虚拟地址，排除实体地址与服务器静态地址，DNS 8.8.8.8、租期 7 天。终端即插即用，杜绝地址冲突。

## 快速开始

1. 安装 Huawei eNSP（需 VirtualBox 支持）
2. 解压 `ensp/enterprise-network.zip`，双击 `enterprise-network.topo` 打开拓扑
3. 全部设备启动后，逐台加载 `configs/` 下对应配置（或直接使用工程内已保存配置）
4. 终端网卡设置为 DHCP 自动获取，验证项参见 [docs/verification.md](docs/verification.md)

## 仓库结构

```
enterprise-network-lab/
├── README.md                    # 项目总览（本文件）
├── configs/                     # 7 台设备完整配置（VRP 纯文本，可 diff / 可检索）
│   ├── AR1.txt                  # 出口路由器：OSPF / ACL / NAT / 静态默认路由
│   ├── AR2.txt                  # 运营商模拟：接口 IP / 回程路由
│   ├── LSW1.txt LSW2.txt        # 核心：VLAN / MSTP / VRRP / Eth-Trunk / DHCP / OSPF
│   └── LSW3~5.txt               # 接入：VLAN / Access / Trunk / MSTP 域
├── docs/
│   ├── design.md                # 设计文档：需求分析 → 分层设计 → 冗余方案 → 边界安全
│   ├── ip-plan.md               # VLAN / IP / 网关 / 互联网段完整规划表
│   ├── verification.md          # 验证记录：连通性、ACL 放行拦截、NAT、DHCP、OSPF 全套截图
│   ├── troubleshooting.md       # 故障排查案例：外网访问 Web 失败的定位与恢复全过程
│   └── images/                  # 拓扑图、协议运行状态、测试截图
└── ensp/
    └── enterprise-network.zip   # eNSP 原始工程（可直接打开复现）
```

## 验证结果

全部测试项通过，完整过程与截图见 [docs/verification.md](docs/verification.md)：

| 测试项 | 结果 |
|---|---|
| 终端 DHCP 自动获取地址 | ✅ 全部终端正确获取网段 / 网关 / DNS |
| 部门内 / 跨部门连通 | ✅ 全网互通 |
| 放行网段访问外网（市场部 / 采购部） | ✅ NAT 转换正常 |
| 未授权网段访问外网 | ✅ ACL 拦截生效 |
| 外网访问 Web 服务器（200.200.1.10） | ✅ 静态 NAT 发布正常 |
| 核心冗余切换 | ✅ MSTP / VRRP 主备按规划切换 |

## 文档导航

- [设计文档 · design.md](docs/design.md) —— 为什么这样设计：需求 → 架构 → 冗余 → 路由 → 安全
- [地址规划 · ip-plan.md](docs/ip-plan.md) —— 全网 VLAN / IP / 网关 / 互联网段速查表
- [验证记录 · verification.md](docs/verification.md) —— 每一项功能如何被证明工作正常
- [故障排查 · troubleshooting.md](docs/troubleshooting.md) —— 一次真实故障的定位与恢复全过程

## 涉及技术

`VLAN` · `Trunk` · `MSTP 多实例` · `VRRP 网关冗余` · `LACP 链路聚合` · `DHCP 全局地址池` · `OSPF 单区域` · `ACL 访问控制` · `Easy-IP / 静态 NAT` · `华为 VRP` · `eNSP`

## License

[MIT](LICENSE)
