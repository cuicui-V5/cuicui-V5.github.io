---
title: "EdgeRouter X 精细化控制 IPv6：仅对主力电脑与旁路由下发 IPv6，并彻底解决 DNS 泄漏"
date: "2026-12-01 13:01:22"
description: "记录在同一二层局域网（不拆网段、不换交换机）下，如何通过 EdgeRouter X (EdgeOS) 关闭 SLAAC 自主生成，利用 Dnsmasq 的 static 模式 DHCPv6 与 constructor 动态前缀绑定仅对主力电脑（BT 做种）和 OpenWrt 旁路由（Tailscale UDP 打洞）下发公网 IPv6，并通过 dhcp-option=option6:dns-server 彻底解决 IPv6 DNS 泄漏问题。"
categories:
  - "硬件折腾"
  - "软件技巧"
tags:
  - "EdgeRouter"
  - "IPv6"
  - "Dnsmasq"
  - "Tailscale"
  - "DNS泄漏"
  - "网络优化"
  - "旁路由"
  - "软路由"
  - "折腾"
draft: false
---

## 背景与需求

家里的宽带由光猫拨号并下发了一个动态 `/64` IPv6 前缀。平时并不希望手机、智能家居（IoT）以及其他有线设备都暴露在公网 IPv6 下（部分设备走旁路由分流不需要 IPv6，且部分 App / IoT 设备在双栈环境下容易出现连接异常）。

我需要 IPv6 仅用于两个明确场景：
1. **主力 Windows 电脑**：没有公网 IPv4，需要原生公网 IPv6 增强 **BT 下载/做种** 速度；
2. **OpenWrt 旁路由**：运行着 **Tailscale**，需要公网 IPv6 增强 **UDP 打洞直连** 成功率；
3. **其余所有设备**（全部 Wi-Fi 设备 + 交换机下的其他有线设备）：只保留链路本地地址 `fe80::`，完全不获取公网 IPv6；
4. **保持同网段**：主力电脑需要将 IPv4 网关和 DNS 指向同网段的 OpenWrt 旁路由，因此不能拆成独立网段。

---

## 现有组网拓扑

```text
光猫 (192.168.1.1，拨号 + 下发 IPv6 PD /64)
  └── eth0 (192.168.1.2)
Ubiquiti EdgeRouter X (ERX，LAN switch0: 192.168.2.1/24)
  ├── eth2 ──► 华为网管交换机
  │             ├── PVE 宿主机 (192.168.2.5)
  │             │     ├── VM 100: OpenWrt 旁路由 (192.168.2.253，已关闭自身 RA/DHCPv6，跑 Tailscale)
  │             │     └── VM 101: Ubuntu / Docker (192.168.2.250，跑 UniFi Controller 等)
  │             ├── 主力电脑 (192.168.2.133，跑 qBittorrent)
  │             └── 其他有线设备
  └── eth4 (PoE 直连) ──► UAP-AC-LR (192.168.2.39，固件 6.8.2) ──► 家庭 Wi-Fi / IoT
```

---

## 踩坑与排查记录

### 坑 1：在 AP（UAP-AC-LR）二层用 `ebtables` 拦截 —— 走不通
起初想在 `UAP-AC-LR` 上直接用 `ebtables` 丢弃无线接口的 IPv6（`0x86dd`）帧，让无线设备收不到 RA 广播。
- 检查 AP 发现 `/usr/sbin/ebtables` 及 `ebt_ip6` 模块都已加载，也没有 `/proc/nfbypass/netdevs`。
- 但实测下发规则后，哪怕在 `ebtables` 的 `FORWARD` 和 `INPUT` 链加上**无条件计数规则**（`-j CONTINUE`），数据包计数 `pcnt` 始终为 `0`；开启 `bridge-nf-call-ip6tables=1` 后 `ip6tables` 计数同样为 `0`。
- **结论**：UAP-AC-LR `6.8.2` 固件的 QCA 无线驱动在底层直接旁路了 Linux 网桥的 Netfilter 钩子，AP 本机二层过滤无效。

### 坑 2：只在 ERX 防火墙做 MAC 白名单 —— 会导致卡顿
如果在 ERX 的 `LANv6_IN` / `LANv6_LOCAL` 里把默认动作改成 `drop`、只放行白名单 MAC，虽然能拦住出站包，但**拦不住 ERX 向外发的 RA 广播**。其他设备依然会拿到公网 IPv6，访问双栈网站时会出现“先尝试 IPv6 握手卡顿几秒再回退 IPv4”的糟糕体验。

### 坑 3：开启 DHCPv6 后，外网（Google 等）突然打不开了（IPv6 DNS 泄漏）
在 ERX 改成 DHCPv6 白名单分配后，一度出现主力电脑打不开 Google、但禁用再启用 IPv6 后又临时恢复的现象。
- **排查定位**：在 Windows 上执行 `Get-DnsClientServerAddress` 后发现，`以太网` 网卡除了手动设置的 IPv4 DNS（`192.168.2.253`）外，**还自动从 ERX 拿到了一个 IPv6 DNS（ERX 的 `2408:xxxx::1`）**！
- **根因**：此前纯 SLAAC 时 `other-config-flag` 和 `managed-flag` 都是 `false`，ERX 不下发 IPv6 DNS；开启 `dnsmasq` DHCPv6 后，ERX 默认把自己当作 IPv6 DNS 下发给了 Windows。Windows 优先用 ERX 的 IPv6 DNS 解析了海外域名，绕过了旁路由的 Fake-IP / `AAAA` 过滤，拿到真实海外 IPv6 后直接从 ERX IPv6 网关出站导致被阻断。
- **避坑提醒**：在 `dnsmasq` 中，网上常有人写 `dhcp-option=option6:dns-server,[::]` 来禁止下发 IPv6 DNS，但实际上 `[::]` 在 `dnsmasq` 里是占位符，意思是**“自动填入服务器自身的 IPv6 地址”**（类似 IPv4 的 `0.0.0.0`），写了反而继续下发！正确禁止下发 IPv6 DNS 的写法是**不带任何地址**：`dhcp-option=option6:dns-server`。

---

## 最终解决方案：ERX 关闭 SLAAC + `dnsmasq` 静态白名单 DHCPv6 + 禁止下发 IPv6 DNS

核心思路：
1. **ERX `switch0` 保留 RA 广播（只提供默认网关）**，但关闭 `autonomous-flag`（禁止所有设备通过 SLAAC 自动生成公网 IPv6），开启 `managed-flag`（引导使用有状态 DHCPv6）。
2. **用 ERX 自带的 `Dnsmasq 2.85` 开启 `static` 模式 DHCPv6**：通过 `constructor:switch0` 自动跟随光猫下发的动态 `/64` 前缀，**只给白名单 MAC（主力电脑 `::100`、旁路由 `::253`）分配 IPv6**。
3. **禁止 ERX 下发 IPv6 DNS**：让终端 100% 使用 IPv4 DNS（`192.168.2.253` 旁路由）完成所有 `A` 与 `AAAA` 解析——既不影响国内站点的直连 IPv6 访问，又能保证海外/代理域名完全走旁路由分流。

### ERX 最终配置（EdgeOS CLI）

```bash
configure

# 1. switch0：保留 RA 网关广播，关闭 SLAAC，开启有状态 DHCPv6，不诱导请求无状态 DNS
set interfaces switch switch0 ipv6 router-advert send-advert true
set interfaces switch switch0 ipv6 router-advert managed-flag true
set interfaces switch switch0 ipv6 router-advert other-config-flag false
set interfaces switch switch0 ipv6 router-advert prefix '::/64' autonomous-flag false

# 2. dnsmasq：动态跟随 switch0 前缀 + 静态白名单分配 + 禁止下发 IPv6 DNS
set service dns forwarding options 'dhcp-range=::,constructor:switch0,static,64,12h'
set service dns forwarding options 'dhcp-host=<主力电脑MAC>,[::100]'
set service dns forwarding options 'dhcp-host=<OpenWrt旁路由MAC>,[::253]'
set service dns forwarding options 'dhcp-option=option6:dns-server'

# 3. 确认 WANv6_IN 放行 BT 监听端口（例：41534）
# set firewall ipv6-name WANv6_IN rule 30 action accept
# set firewall ipv6-name WANv6_IN rule 30 destination port 41534
# set firewall ipv6-name WANv6_IN rule 30 protocol tcp_udp

commit
save
exit
```

---

## 效果验证

1. **主力电脑（Windows）**：
   - 执行 `ipconfig /release6` 与 `ipconfig /renew6` 后，成功获取到 `<当前PD前缀>::100`；
   - `Get-DnsClientServerAddress` 显示 IPv4 DNS 为 `192.168.2.253`，IPv6 DNS 为 `{}`（空）；
   - `ping -6 2400:3200::1` 延迟 `8~9ms`，BT 可正常走 IPv6 进出站；
   - `Resolve-DnsName www.google.com` 仅返回 IPv4 `A` 记录，`curl https://www.google.com` 返回 `HTTP 200`，稳定走旁路由。
2. **OpenWrt 旁路由**：
   - 原有 `lan6`（`odhcp6c`）无需改动，续租或重连 `lan6` 后即可获取 `<当前PD前缀>::253`，Tailscale 正常使用 IPv6 UDP 打洞（回程命中 `WANv6_IN` `established/related` 规则，无需额外开入站端口）。
3. **其他全屋有线/无线设备**：
   - 重连 Wi-Fi 或租期刷新后，全部只有 `fe80::` 链路本地地址，彻底回归干净的 IPv4。

---

## 备忘补充

- **动态前缀适应**：因使用了 `constructor:switch0`，光猫重拨更换 IPv6 `/64` 前缀后，`dnsmasq` 会自动切换新前缀下发 `::100` 和 `::253`，无需人工维护。
- **后续扩展**：如果以后有新设备需要开启 IPv6，只需在 ERX 的 `service dns forwarding options` 里追加一条 `dhcp-host=<MAC>,[::101]` 并 `commit && save`。
- **冷知识备忘**：ERX 的 WAN 口（`eth0`）从光猫拿到了 `192.168.1.2`，因为 `switch0` 未限制 IPv4 的 `local` 访问，所以在 `192.168.2.x` 内网里 SSH 连 `192.168.1.2` 和 `192.168.2.1` 都能连上同一台 ERX；若以后光猫改桥接，以 `192.168.2.1` 为准。
