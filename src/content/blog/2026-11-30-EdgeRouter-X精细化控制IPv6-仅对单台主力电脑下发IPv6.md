---
title: "EdgeRouter X 精细化控制 IPv6：仅对单台主力电脑下发 IPv6，其余有线/无线设备全禁用"
date: "2026-11-30 23:05:13"
description: "记录在同一二层局域网（不拆网段、不换交换机）下，如何通过 EdgeRouter X (EdgeOS) 关闭 SLAAC 自主生成，并利用 Dnsmasq 的有状态 static DHCPv6 与 constructor 动态前缀绑定，实现仅对单台指定 MAC 的主力电脑下发公网 IPv6，其余所有无线与有线设备全禁用的实战方案。"
categories:
  - "硬件折腾"
  - "软件技巧"
tags:
  - "EdgeRouter"
  - "IPv6"
  - "Dnsmasq"
  - "网络优化"
  - "旁路由"
  - "软路由"
  - "折腾"
draft: false
---

## 背景与需求

家里的宽带由光猫拨号并下发了一个动态 `/64` IPv6 前缀。平时并不希望手机、智能家居（IoT）以及其他有线设备都暴露在公网 IPv6 下（一方面部分设备走旁路由分流不需要 IPv6，另一方面部分国产 App / IoT 设备在双栈环境下容易出现莫名其妙的连接问题）。

**最终目标：**
- **仅保留一台主力 Windows 电脑**使用原生公网 IPv6；
- **其余所有设备**（全部 Wi-Fi 设备 + 交换机下的其他有线设备）只保留链路本地地址 `fe80::`，完全不获取公网 IPv6；
- **保持同网段**：主力电脑需要把 IPv4 网关指向同网段的 OpenWrt 旁路由，因此不能把电脑拆到独立网段。

---

## 现有组网拓扑

```text
光猫 (192.168.1.1，拨号 + 下发 IPv6 PD /64)
  └── eth0 (192.168.1.2)
Ubiquiti EdgeRouter X (ERX，LAN switch0: 192.168.2.1/24)
  ├── eth2 ──► 华为网管交换机 ──► 各类有线设备 + PVE/Docker (192.168.2.250) + OpenWrt 旁路由 (192.168.2.253) + 主力电脑 (192.168.2.133)
  └── eth4 (PoE 直连) ──► UAP-AC-LR (192.168.2.39，固件 6.8.2) ──► 家庭 Wi-Fi / IoT
```

*(注：OpenWrt 旁路由 `192.168.2.253` 上已关闭自身的 `ra` 和 `dhcpv6`，局域网 IPv6 统一由 ERX 负责。)*

---

## 踩坑与排查过程

### 1. 尝试在 AP（UAP-AC-LR）二层用 `ebtables` 拦截 —— 行不通
起初想在 `UAP-AC-LR` 上直接用 `ebtables` 丢弃无线接口的 IPv6（`0x86dd`）帧，让无线设备收不到 RA 广播。
- 检查 AP 发现 `/usr/sbin/ebtables` 及 `ebt_ip6` 等内核模块都已加载，也没有 `/proc/nfbypass/netdevs`。
- 但实际下发规则后发现，哪怕在 `ebtables` 的 `FORWARD` 和 `INPUT` 链加上**无条件计数规则**（`-j CONTINUE`），数据包计数 `pcnt` 始终为 `0`。
- 开启 `bridge-nf-call-ip6tables=1` 并测试 `ip6tables -A FORWARD` 计数同样为 `0`。
- **结论**：UAP-AC-LR `6.8.2` 固件的 QCA 无线驱动在底层直接旁路了 Linux 网桥的 Netfilter 钩子，AP 本机二层过滤无效。

### 2. 为什么不在 ERX 上直接用防火墙 MAC 白名单？
如果在 ERX 的 `LANv6_IN` / `LANv6_LOCAL` 里把默认动作改成 `drop`、只放行主力电脑 MAC，虽然能拦住其他设备的 IPv6 出站流量，但**拦不住 ERX 自己向外发送的 RA（Router Advertisement）广播**。
结果就是手机和其他设备依然会通过 SLAAC 自动生成公网 IPv6 地址，访问双栈网站时会“先尝试 IPv6 握手卡顿几秒，超时后再回退 IPv4”，体验极差。

### 3. 为什么不拆独立物理口 / 不折腾交换机？
- **交换机**：AP 直接插在 ERX 的 `eth4` 上，不经过华为交换机，配交换机管不到无线设备。
- **独立网段**：主力电脑需要使用 `192.168.2.253` 作为 IPv4 旁路由网关，必须留在 `192.168.2.0/24` 同一个二层网段。

---

## 最终解决方案：ERX 关闭 SLAAC + `dnsmasq` 静态白名单 DHCPv6

核心思路非常简单：**让路由器继续发 RA（只负责告诉大家默认网关是谁），但禁止通过 SLAAC 自动生成公网 IPv6；改用有状态 DHCPv6，并且 DHCPv6 服务器只认白名单里的这一台电脑。**

ERX 自带的 `Dnsmasq 2.85` 编译了完整的 `DHCPv6` 支持，且支持 `constructor:switch0` 自动跟随动态前缀，无需写死光猫前缀。

### 具体配置（EdgeOS CLI）

```bash
configure

# 1. 在 switch0 上关闭 SLAAC 自动生成地址，开启有状态 DHCPv6 引导
set interfaces switch switch0 ipv6 router-advert managed-flag true
set interfaces switch switch0 ipv6 router-advert other-config-flag true
set interfaces switch switch0 ipv6 router-advert prefix '::/64' autonomous-flag false

# 2. 通过 dnsmasq 开启 static 模式 DHCPv6，动态跟随 switch0 的 /64 前缀
#    仅给白名单 MAC 分配后缀 ::100，其余设备一律不发地址
set service dns forwarding options 'dhcp-range=::,constructor:switch0,static,64,12h'
set service dns forwarding options 'dhcp-host=xx:xx:xx:xx:xx:xx,[::100]'

commit
save
exit
```

---

## 效果验证

1. **主力电脑（Windows）**：
   执行 `ipconfig /release6` 与 `ipconfig /renew6` 后，成功通过 DHCPv6 获取到 `<当前PD前缀>::100`（`PrefixOrigin: Dhcp`），`ping -6 2400:3200::1` 正常连通；IPv4 网关依然指向 `192.168.2.253`，旁路由分流不受影响。
2. **其他设备（手机、IoT、其他有线设备）**：
   断开重连 Wi-Fi 或租期刷新后，全部只保留 `fe80::` 链路本地地址，不再生成任何公网 IPv6 地址，彻底回归干净的 IPv4 体验。
3. **动态前缀适应性**：
   由于使用了 `constructor:switch0`，后续光猫重拨导致 IPv6 `/64` 前缀变化时，`dnsmasq` 会自动切换新前缀下发 `<新前缀>::100`，无需人工维护。

---

## 备忘补充

- 以后如果家里还有另一台电脑/服务器需要临时或长期开启 IPv6，只需在 ERX 的 `service dns forwarding options` 里再追加一条 `dhcp-host=<对应MAC>,[::101]` 并 `commit && save` 即可。
- 顺便记录一个排查时发现的冷知识：ERX 的 WAN 口（`eth0`）从光猫拿到了 `192.168.1.2`，因为 `switch0` 没有限制 IPv4 的 `local` 访问，所以在 `192.168.2.x` 内网里 SSH 连 `192.168.1.2` 和 `192.168.2.1` 都能连上同一台 ERX；不过如果以后光猫改桥接，还是以 `192.168.2.1` 为准。
