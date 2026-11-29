# 验证记录

> 设计是否落地以运行证据为准。本文档按协议模块记录全网配置完成后的验证过程：`display` 运行状态核查 + 端到端连通性测试。全部设备配置见 [configs/](../configs/)。

## 测试总览

| 模块 | 验证点 | 方法 | 结果 |
|---|---|---|---|
| 基础链路 | 全部接口/邻居状态正常 | 拓扑接口状态核查 | ✅ |
| DHCP | 终端自动获取地址/网关/DNS | 地址池统计 + 终端实测 | ✅ |
| MSTP | 域一致、实例根桥符合规划、端口收敛 | display stp 系列 | ✅ |
| VRRP | 主备角色与规划一致、心跳正常 | display vrrp 系列 | ✅ |
| OSPF | 邻接 Full、LSA 同步、路由表完整 | display ospf 系列 | ✅ |
| ACL | 放行网段可出网、未授权网段被拦截 | 终端 ping 外网 | ✅ |
| NAT | 静态映射发布 Web、动态转换出网 | 外网终端实测 | ✅ |
| Web 业务 | 外网访问、服务器外联、页面服务 | HTTP 实测 | ✅ |

## 1. 基础链路状态

全网设备启动并完成收敛后，所有互联接口均为 Up 状态：

![所有接口连接状态](images/tests/interfaces-up.png)

终端侧首项验证：PC1（市场部）ping 本网段 VRRP 网关 `192.168.10.1`，5/5 通、0% 丢包——网关可达，VRRP Master 正常响应：

![PC1 网关连通性](images/tests/pc1-gateway.png)

## 2. DHCP 地址分配

核查地址池配置（网段、网关、DNS、租期、保留地址）：

![DHCP 地址池配置](images/dhcp-pools.png)

服务器级统计：地址总量、已分配、冲突数、过期回收等指标均正常，无地址冲突：

![DHCP 分配统计](images/dhcp-statistics.png)

地址池实际下发记录：

![DHCP 已分配地址](images/dhcp-assigned.png)

## 3. MSTP 运行验证

域配置核查（域名 / 修订级别 / 实例映射三项与规划一致）：

![MSTP 域配置](images/mstp-region.png)

全局运行状态：

![MSTP 运行状态](images/mstp-status.png)

端口状态：所有端口收敛至指定转发/阻塞角色，实例 1、实例 2 的根桥与阻塞端口分布符合「双实例负载分担」规划（见 [design.md](design.md#41-mstp-多实例负载分担)）：

![MSTP 端口状态](images/mstp-ports.png)

## 4. VRRP 网关冗余验证

备份组摘要：每个 VLAN 的 VRID、虚拟 IP、Master/Backup 角色与规划一致（Core1 主 10/20/30，Core2 主 40/50/60，优先级 120）：

![VRRP 备份组摘要](images/vrrp-summary.png)

报文统计：Advertisement 收发计数正常增长，无错误计数，主备心跳稳定：

![VRRP 报文统计](images/vrrp-statistics.png)

## 5. OSPF 动态路由验证

邻居状态：核心与出口路由器邻接关系稳定在 Full：

![OSPF 运行状态](images/ospf-status.png)

路由表：全网业务网段 + /30 骨干段均由 OSPF 学习，下一跳与开销值符合拓扑预期；出口默认路由经 `default-route-advertise` 下发全网：

![OSPF 路由表](images/ospf-routes.png)

LSA 数据库：区域内 LSA 同步完整、序列号一致：

![OSPF LSA 摘要](images/ospf-lsdb.png)

接口核查：OSPF 在规划的骨干链路上正常激活、区域归属正确：

![OSPF 接口信息](images/ospf-interfaces.png)

## 6. 边界策略验证（ACL + NAT）

出口路由器策略配置核查：

![ACL 与 NAT 配置](images/acl-nat-config.png)

ACL 规则明细：仅放行市场部（192.168.10.0）、采购部（192.168.50.0）、服务器区（192.168.60.0）：

![ACL 规则](images/acl-rules.png)

静态 NAT 映射：200.200.1.10 ↔ 192.168.60.2（Web 服务器）一对一绑定：

![静态 NAT 映射](images/nat-static.png)

动态 NAT 与 ACL 绑定关系（Easy-IP）：

![NAT outbound](images/nat-outbound.png)

**放行网段实测**——市场部 PC5、采购部 PC6 ping 外网终端 `200.200.2.1`，全部 0% 丢包（TTL 253 = 经 AR1 NAT 后两跳到达）：

![PC5（市场部）出网成功](images/tests/pc5-allowed.png)

![PC6（采购部）出网成功](images/tests/pc6-allowed.png)

**拦截网段实测**——财务部 PC2、PC4（1 楼 / 2 楼）ping 外网终端，全部 `Request timeout`，ACL 拦截生效：

![PC2 被拦截](images/tests/pc2-blocked.png)

![PC4 被拦截](images/tests/pc4-blocked.png)

## 7. Web 业务发布验证

**外网 → 内网**：外网终端访问公网映射地址 `200.200.1.10`，静态 NAT 转换后可达内网 Web 服务器：

![外网访问 Web 服务器](images/tests/web-external-access.png)

**内网 → 外网**：Web 服务器主动外联正常（服务器区网段在 ACL 中放行出网）：

![Web 服务器访问外网](images/tests/web-outbound.png)

**业务页面**：Web 服务正常响应：

![Web 服务页面](images/tests/web-service.png)

## 验证命令速查

| 模块 | 命令 |
|---|---|
| MSTP | `display stp region-configuration` / `display stp brief` / `display stp topology-change` |
| VRRP | `display vrrp` / `display vrrp statistics` |
| DHCP | `display ip pool` / `display ip pool name <pool> used` / `display dhcp server statistics` |
| OSPF | `display ospf peer brief` / `display ospf lsdb` / `display ip routing-table protocol ospf` |
| ACL / NAT | `display acl all` / `display nat static` / `display nat outbound` / `display nat session all` |
| 接口 | `display ip interface brief` / `display eth-trunk 1` |
