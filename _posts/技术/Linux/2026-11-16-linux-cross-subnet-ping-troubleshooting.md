---
layout: default2
title: "Linux 跨网段 ping 不通？7 步排查方法论"
date: 2026-11-16
categories: ['Linux']
tags: ['网络', 'iptables']
author: LiGen
---

某天你接到一个工单：一台 Linux 服务器访问隔壁网段就是 ping 不通，但同网段随便找台 Windows 配好 IP 和网关后，立刻能通。

这个现象本身已经帮你排除了 90% 的嫌疑——交换机没问题、目标主机没问题、中间路由也没问题。问题**几乎肯定在这台 Linux 本机**：IP 配错了？网关没设？多网卡抢路由？防火墙偷偷丢包？还是 rp_filter 在静默拦截？

这篇整理一套可复用的排查顺序，从最常见的原因开始，按优先级一步步锁定根因。基本在前 5 步就能定位，实在拿不准的第 5 步 tcpdump 一抓包，直接"一锤定音"。

## 适用场景

- **现象**：同网段 Windows 能 ping 通目标，但本机 Linux 不通
- **前提工具**：`iproute2`（`ip` 命令）、`tcpdump`、`iptables` 或 `nft`
- **适用发行版**：RHEL / CentOS / Ubuntu / Debian

## 排查步骤（按优先级依次执行）

### 第 1 步：确认本机 IP 与网关（90% 的问题在这里）

```bash
ip addr show            # 确认目标 IP 是否真的在本机某块网卡上
ip route show           # 看 default via 是否正确指向本网段网关
```

重点盯住输出里的 `default via X.X.X.X dev ethX` 这一行：

- **没有 default 路由** → 跨网段必然不通
- **网关错误**（比如配成了异网段地址）→ 不通
- **有多个默认路由 / 多网卡抢路由** → 出接口可能走错了

最稳妥的验证方式：对比能通的那台 Windows 的网关地址，Linux 必须用**同一个网关**。

```bash
ping -c 3 <本网段网关IP>    # 快速验证网关本身通不通
arping -I eth0 <网关IP>     # ping 网关不通时先解决这一层
```

> 如果这一步就定位到了，后面可以跳过。但如果网关通了、默认路由也看着没毛病，继续往下走。

### 第 2 步：看路由选择（多网卡场景必查）

```bash
ip route get <目标IP>
```

这条命令会直接告诉你：**内核准备用哪块网卡、哪个源 IP、下一跳是谁**去发包。

- 如果 `dev` 不是你以为的那块网卡 → 路由表有问题
- 如果 `src` 不是本网段 IP → 多 IP/多网卡导致源地址选择错误，对方回包回不来

如果是多网卡服务器，再补两条：

```bash
ip route show table all    # 检查策略路由/多路由表干扰
ip rule show               # 看有没有 ip rule 把流量导到别的表
```

### 第 3 步：防火墙（第二大嫌疑）

```bash
iptables -nvL
iptables -t nat -nvL
iptables -t mangle -nvL
# 或 nftables / firewalld
nft list ruleset
systemctl status firewalld
firewall-cmd --list-all
```

ping 走 ICMP 协议，在 iptables 里属于 OUTPUT 链。**很多安全加固脚本会默认 DROP ICMP echo-request**，这是高频坑。先临时放开测试：

```bash
iptables -I OUTPUT -p icmp -j ACCEPT
iptables -I INPUT  -p icmp -j ACCEPT
```

放开后如果立刻通了，回去改你的防火墙规则，把 ICMP 加回 ACCEPT 或者限制来源网段后 ACCEPT。

### 第 4 步：rp_filter（反向路径过滤，跨网段经典坑）

如果服务器是多网卡配置，且回包从另一块网卡进来，严格模式的 rp_filter 会**静默丢包**——ping 看起来"发出去了"但永远收不到回包。

```bash
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.eth0.rp_filter
```

值为 `1` 时是严格模式，先临时改为 `2`（loose 模式）测试：

```bash
sysctl -w net.ipv4.conf.all.rp_filter=2
sysctl -w net.ipv4.conf.eth0.rp_filter=2
```

如果改完就通了，再决定要不要持久化（生产环境谨慎，loose 模式有安全权衡）。

### 第 5 步：抓包定位（一锤定音）

前面都没定位到？开 tcpdump，基本能在 30 秒内看清卡在哪一层。

```bash
tcpdump -i any -nn icmp and host <目标IP>
```

在另一个窗口执行 `ping -c 3 <目标IP>`，观察 tcpdump 输出：

| 现象 | 结论 |
|---|---|
| 只有 `echo request` 出去，**没有 reply 回来** | 包发出去了，问题在对端丢弃 / 回程路由 / rp_filter / 中间设备 ACL |
| **连 request 都没有** | 本机根本没发出去 → 路由表 / 防火墙 OUTPUT / netfilter 拦截 |
| request 出去了，但 src 不是本网段 IP | 源地址选错 → 对端回包不回本网段 → 回到第 2 步 |

对比 Windows 能通、Linux 不通时，**抓包看 src IP 是否一致**是最关键的对比手段。

### 第 6 步：目标侧禁 ping（排除项）

既然同网段 Windows 都能 ping 通，这一条通常可以排除。但如果 Windows 只是"某台特定机器、某次"通的，建议再确认一次——有些机器按源 IP 做了 ACL 放行。

```bash
nc -zv <目标IP> 22          # 用 TCP 探测代替 ICMP 验证链路
traceroute -I <目标IP>      # ICMP traceroute
traceroute -T <目标IP>      # TCP traceroute，卡在哪一跳就是哪一跳丢的
```

### 第 7 步：其它杂项

上面都查过还没定位？再看这几个：

```bash
getenforce                  # SELinux 有时拦截
nmcli connection show       # 检查 NetworkManager / 手动配置冲突
cat /etc/sysconfig/network-scripts/ifcfg-*
ip neigh show               # 检查 ARP 表网关是否学到
```

## 排查路径总结

把上面的步骤串成一张流程图，遇到问题直接按箭头走：

```
ip route show            ← 先看默认网关（90% 的问题在这）
        │
        ├─ 无网关/网关错 → 修正网关，对比 Windows 配置
        │
        └─ 有网关 → ping 网关通不通
                       │
                       ├─ 不通 → 二层/网关本身问题
                       └─ 通 → ip route get 目标
                                 │
                                 ├─ 出接口/源IP 不对 → 多网卡/策略路由/rp_filter
                                 └─ 正常 → tcpdump 抓包看 request/reply
                                             │
                                             ├─ request 没发出 → 防火墙 OUTPUT
                                             ├─ 发出无 reply  → rp_filter / 对端 ACL / 回程路由
                                             └─ 都有         → 已经通了 :)
```

## 常见根因速查

按发生频率排序，前三个基本覆盖了大部分场景：

| 现象 | 最可能原因 | 验证命令 |
|---|---|---|
| 有多个 `default via`，metric 小者指向错误网关 | 双默认路由 + metric 选错出口 | `ip route show` |
| 源 IP 不是本网段地址 | 多网卡 / 多 IP 导致源地址选择错误 | `ip route get <目标IP>` |
| `tcpdump` 看不到任何 echo request 发出 | 防火墙 OUTPUT 链拦截 ICMP | `iptables -nvL OUTPUT` |
| request 发出去了但 reply 回不来 | rp_filter=1 严格模式丢包 / 对端 ACL | `sysctl net.ipv4.conf.all.rp_filter` |
| 网卡上 Secondary IP 抢路由 | 多 IP 配置冲突 | `ip addr show` |

## 修复方案

定位到根因后，按场景选一种修复方式。

### 方案 A（推荐）：加一条明细路由

最不影响现有网络的改法，**不改动默认路由**。适用于只有个别网段需要走特定出口的场景。

```bash
# 临时生效
ip route add <目标网段>/24 via <本网段网关> dev <正确网卡>

# 验证
ip route get <目标IP>      # 应变成 via <本网段网关> dev <正确网卡> src <本网段IP>
ping -c 3 <目标IP>

# 持久化（按发行版选一个）
# RHEL/CentOS 7 及以前
echo "<目标网段>/24 via <本网段网关> dev <正确网卡>" > /etc/sysconfig/network-scripts/route-<网卡名>
# NetworkManager 管理时
nmcli connection modify <网卡名> +ipv4.routes "<目标网段>/24 <本网段网关>"
nmcli connection up <网卡名>
# Ubuntu/Debian netplan（在对应网卡配置下加 routes 节点）
```

如果目标只是单个主机，也可以写 `/32` 掩码，但用 `/24` 通常更稳妥。

### 方案 B：调整 metric，让本网段成为主默认网关

如果**所有跨网段流量本来就该走本网段**（另一网段只是内部互联/管理网/存储网，不需要做跨网段出口）。

```bash
# 临时（重启失效）
ip route del default via <错误网关> dev <错误网卡>
ip route del default via <正确网关> dev <正确网卡>
ip route add default via <正确网关> dev <正确网卡> metric 100
ip route add default via <错误网关> dev <错误网卡> metric 200
```

> ⚠️ 这会影响**所有**跨网段流量（包括访问外网）。如果另一网段网关是你原本的主出口，别随便这么改。

### 方案 C：去掉不需要的默认路由

如果某块网卡只是同网段通信、根本不需要跨网段出口（管理网/存储网常见这种配置）。

```bash
ip route del default via <不需要的网关> dev <不需要的网卡>
```

改完之后，**双网卡场景顺手再确认两件事**（经典坑）：

```bash
sysctl net.ipv4.conf.all.rp_filter net.ipv4.conf.<网卡1>.rp_filter net.ipv4.conf.<网卡2>.rp_filter
# 如果是 1 且后续还有诡异丢包，临时放宽测试
sysctl -w net.ipv4.conf.all.rp_filter=2
sysctl -w net.ipv4.conf.<正确网卡>.rp_filter=2

# 确认防火墙没拦 ICMP
iptables -nvL OUTPUT | grep -i icmp
```

## 一句话总结

> **90% 的跨网段 ping 不通问题，根因要么是网关配错，要么是双默认路由导致的出口选错。**
>
> 先跑 `ip route show` 和 `ip route get`，大概率 2 分钟就能定位。实在拿不准就 `tcpdump` 抓一下，一锤定音。
