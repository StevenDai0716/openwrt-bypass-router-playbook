# OpenWrt 旁路由最佳部署实战手册

> 一份从「在 NAS 上开一台 OpenWrt 虚拟机」到「国内域名全自动直连、海外流量稳定代理、远程控制永不断线」的完整部署方案。照本手册一步步执行即可一次到位，无需手工维护域名列表。

---

## 目录

1. [方案总览与架构设计](#1-方案总览与架构设计)
2. [部署前准备](#2-部署前准备)
3. [步骤 1：在 NAS 上创建 OpenWrt 旁路由虚拟机](#步骤-1在-nas-上创建-openwrt-旁路由虚拟机)
4. [步骤 2：配置 DNS 链路与 AdGuard Home](#步骤-2配置-dns-链路与-adguard-home)
5. [步骤 3：安装 OpenClash（Mihomo Meta）并导入订阅](#步骤-3安装-openclashmihomo-meta并导入订阅)
6. [步骤 4：配置免维护的 CN 域名直连](#步骤-4配置免维护的-cn-域名直连)
7. [步骤 5：客户端接入与远程控制保底](#步骤-5客户端接入与远程控制保底)
8. [步骤 6：自动更新、备份与日常运维](#步骤-6自动更新备份与日常运维)
9. [附录：部署验收清单与应急恢复](#附录部署验收清单与应急恢复)

---

## 1. 方案总览与架构设计

### 1.1 设计目标

| 需求 | 落地方式 |
|---|---|
| 不动主路由，给指定设备加速/分流 | 旁路由旁挂，设备按需把网关指向旁路由 |
| 国内网站、视频、CDN 快且稳定 | 自动更新的 CN 域名库 + GeoSite + GEOIP 三重直连 |
| 海外服务正常代理 | 订阅规则优先，CN 域名库不抢占代理规则 |
| 广告拦截 | AdGuard Home 作为 DNS 第一入口 |
| 订阅更新不覆盖配置 | OpenClash 双自定义规则文件（top / bottom），全部位于订阅目录之外 |
| 远程控制永远在线 | 远程控制域名显式 DIRECT + 管理机 DNS 不经过旁路由 |
| 零手工维护 | 22 万+ CN 域名由每日/每周任务自动更新 |

### 1.2 为什么选这套组合

- **OpenClash + Mihomo Meta 内核**：原生支持 `RULE-SET`、`GEOSITE`、`.mrs`，可直接加载社区维护的自动更新域名库，是「免维护」的前提。
- **双自定义规则文件**：OpenClash 提供两个订阅更新不会触碰的规则文件，一个插在订阅规则之前（放必须最高优先的精确例外），一个插在 `GEOIP,CN` 之后、`MATCH` 之前（放大批量自动更新域名库），从而同时满足「精确例外优先」与「海量域名兜底」。
- **域名类规则优先于 IP 类规则**：DNS 污染或 CDN 调度可能把国内服务域名解析到境外 IP、或把境外服务解析到归入 CN 的 IP，只看 `GEOIP` 会误判；因此分流主力必须是域名库，`GEOIP,CN` 只作兜底。

### 1.3 网络拓扑

```
                       ┌──────────────────────────────┐
                       │   主路由 <MAIN_GW>            │
                       │   DHCP + LAN 网关             │
                       └──────┬───────────────┬───────┘
                              │               │
             ┌────────────────┘               └────────────────┐
             │                                                 │
   ┌─────────▼──────────┐                          ┌───────────▼───────────┐
   │ 普通设备（按需）     │                          │ 指定设备（永久/按需）   │
   │ 网关 = <MAIN_GW>    │                          │ 网关 = <ROUTER_IP>    │
   │ DNS = <MAIN_GW>     │                          │ DNS = 公共 DNS 或旁路由 │
   └────────────────────┘                          └───────────┬───────────┘
                                                               │
                       ┌───────────────────────────────────────▼───────┐
                       │  NAS / 虚拟化宿主 <NAS_IP>                     │
                       │  ┌─────────────────────────────────────────┐  │
                       │  │  OpenWrt 旁路由虚拟机 <ROUTER_IP>        │  │
                       │  │  :53   AdGuard Home   (广告过滤)         │  │
                       │  │  :1745 dnsmasq        (本地转发)         │  │
                       │  │  :7874 Clash DNS      (fake-ip)         │  │
                       │  │  :7890/7891/7893  HTTP/SOCKS/Mixed      │  │
                       │  │  :9090 Clash RESTful API                │  │
                       │  └─────────────────────────────────────────┘  │
                       └───────────────────────────────────────────────┘
```

### 1.4 DNS 与流量链路（最终态）

```
客户端请求
  → AdGuard Home 0.0.0.0:53          （广告拦截；上游 127.0.0.1:1745）
  → dnsmasq :1745                    （noresolv=1；上游 127.0.0.1#7874）
  → Clash DNS :7874                  （fake-ip，DoH 上游）
  → 规则链从上到下首次命中
      ├─ ① 精确例外（top 自定义规则）：远程控制保底 / 代理防误伤
      ├─ ② 订阅自带规则：Google / YouTube / GitHub / AI 等
      ├─ ③ 全部 .cn 后缀 + GEOIP,CN（订阅原有）
      ├─ ④ 自动更新 CN 域名库（bottom 自定义规则：RULE-SET + GEOSITE）
      └─ ⑤ MATCH → 漏网之鱼走代理
```

三层职责划分：

| 层级 | 所在文件 | 职责 |
|---|---|---|
| ① 精确例外 | `openclash_custom_rules.list`（top） | 必须高于一切规则生效的例外：远程控制 DIRECT、海外 CDN 防误伤 |
| ② 订阅规则 | `/etc/openclash/config/<SUB_PROFILE>.yaml` | 由订阅维护，原样不动 |
| ④ 自动域名库 | `openclash_custom_rules_2.list`（bottom） | 22 万+ CN 域名，每日/每周自动更新，长尾国内站全覆盖 |

### 1.5 端口与关键路径规划

| 服务 / 文件 | 端口或路径 | 说明 |
|---|---|---|
| AdGuard Home DNS | `0.0.0.0:53` | 客户端第一入口，负责广告拦截 |
| AdGuard Home Web | `0.0.0.0:3000` | 管理界面 |
| dnsmasq | `127.0.0.1:1745` | **绝不能占用 :53**，只做本地转发，不提供 DHCP |
| Clash DNS | `0.0.0.0:7874` | fake-ip 模式 |
| Clash HTTP / SOCKS / Mixed | `7890` / `7891` / `7893` | `7892` redir、`7895` tproxy |
| Clash RESTful API | `9090` | 需 Bearer `<API_SECRET>` |
| AGH 配置文件 | `/etc/AdGuardHome.yaml` | 上游 DNS 设置 |
| 订阅配置目录 | `/etc/openclash/config/` | **订阅更新会覆盖此目录，绝不手工改这里** |
| 运行态配置 | `/etc/openclash/<SUB_PROFILE>.yaml` | OpenClash 合并生成，勿手改 |
| top 自定义规则 | `/etc/openclash/custom/openclash_custom_rules.list` | 插在所有订阅规则之前 |
| bottom 自定义规则 | `/etc/openclash/custom/openclash_custom_rules_2.list` | 插在 `GEOIP,CN` 之后、`MATCH` 之前 |
| 规则集缓存 | `/etc/openclash/rule_provider/` | 由内核自动下载维护 |
| Geo 数据库 | `/etc/openclash/GeoSite.dat`、`Country.mmdb` | 每周五自动更新 |

---

## 2. 部署前准备

### 2.1 占位符约定

下文所有 `<...>` 均为需要替换为你自己环境的占位符：

| 占位符 | 含义 | 示例取值（非真实地址） |
|---|---|---|
| `<ROUTER_IP>` | 旁路由 LAN 地址 | `192.168.1.99` |
| `<MAIN_GW>` | 主路由 / LAN 网关 / 备用 DNS | `192.168.1.1` |
| `<NAS_IP>` | 虚拟化宿主（NAS）地址 | `192.168.1.2` |
| `<CLIENT_IP>` | 管理用电脑地址 | `192.168.1.50` |
| `<PASS_FILE>` | 存放 SSH 密码的本地凭据文件 | 不入库，权限设为仅自己可读 |
| `<ROOT_PASS>` | OpenWrt root 密码 | 自行设置强密码 |
| `<SSH_KEY>` | SSH 公钥 | 自己生成 |
| `<API_SECRET>` | Clash RESTful API Bearer secret | 由订阅配置文件生成 |
| `<PROXY_USER>` / `<PROXY_PASS>` | Clash HTTP/SOCKS 代理认证 | 自行设置 |
| `<SUB_URL>` | 订阅链接（含 token） | 服务商提供 |
| `<SUB_PROFILE>` | 订阅生成的配置文件名 | 如 `myprofile` |
| `<NODE_GROUP>` | 代理策略组名 | 如「节点选择」 |
| `<REMOTE_DOMAIN>` | 远程控制软件服务域名 | 向日葵 / Oray 等 |
| `<NAS_VENDOR>` | NAS 品牌型号 | 群晖等 |

### 2.2 组件版本与资源

| 组件 | 版本 / 规格 |
|---|---|
| OpenWrt | x86_64 通用镜像，UEFI + squashfs，25.12.6 系衍生版 |
| 虚拟机 | 2 vCPU / 1024 MiB RAM，网卡**桥接 LAN**（非 NAT） |
| AdGuard Home | 装在 OpenWrt 虚拟机本机，DNS `:53`，Web `:3000` |
| dnsmasq | 仅做本地转发，监听 `:1745`，不提供 DHCP |
| OpenClash | 内核 **Mihomo Meta**（必须支持 `GEOSITE` / `RULE-SET` / `.mrs`） |
| Geo 数据库 | `GeoSite.dat`（Loyalsoldier/v2ray-rules-dat，9.9 MB）、`Country.mmdb` |
| 规则集 | `china-direct.yaml`（Loyalsoldier/clash-rules `direct.txt`，每日更新） |

### 2.3 前置检查

- 主路由 LAN 网段为 `<MAIN_GW>/24`，旁路由有空闲地址 `<ROUTER_IP>`；
- NAS 虚拟化功能可用，网卡可桥接到 LAN 物理网卡；
- 已从服务商取得订阅 `<SUB_URL>`，并确认节点入口端口可达（不是仅 ping 通）；
- 准备一台管理电脑，用于 SSH 与浏览器配置。

---

## 步骤 1：在 NAS 上创建 OpenWrt 旁路由虚拟机

### 1.1 下载镜像与创建虚拟机

1. 下载 `openwrt-x86-64-generic-squashfs-uefi.img`（约 500 MB）。**必须是 `-uefi` 版本**，否则 UEFI 启动失败。
2. 在 NAS 虚拟化管理界面新建虚拟机：
   - 类型：Linux（Kernel 5.x / 通用）
   - CPU / 内存：2 vCPU、1024 MiB
   - 固件：UEFI
   - 磁盘：直接挂载 `.img` 裸镜像
   - 网络：**桥接到 LAN 物理网卡**，与 `<MAIN_GW>` 同二层网段。**不要选默认的 NAT 虚拟机网络**，否则无法作为旁路由。

### 1.2 初始化网络与密码

启动后进入虚拟机控制台，配置静态地址与 root 密码：

```sh
uci set network.lan.proto='static'
uci set network.lan.ipaddr='<ROUTER_IP>'
uci set network.lan.netmask='255.255.255.0'
uci set network.lan.gateway='<MAIN_GW>'
uci set network.lan.dns='<MAIN_GW> 223.5.5.5'
uci commit network && /etc/init.d/network restart

(echo '<ROOT_PASS>'; echo '<ROOT_PASS>') | passwd
```

从管理电脑验证：`ping <ROUTER_IP>`、`ssh root@<ROUTER_IP>`、浏览器访问 `http://<ROUTER_IP>`。

### 1.3 配置 SSH 免密（推荐）

把管理机的 `<SSH_KEY>` 写入旁路由 `~/.ssh/authorized_keys`，后续批量操作无需反复输入密码。

可选的极简远程执行助手（Windows 管理机，密码从独立凭据文件读取，不出现在命令行）：

```python
# ssh_helper.py（示意，凭据文件不入库）
import sys, paramiko
HOST, USER = '<ROUTER_IP>', 'root'
PASSWORD = open('<PASS_FILE>', encoding='utf-8').read().strip()
c = paramiko.SSHClient()
c.set_missing_host_key_policy(paramiko.AutoAddPolicy())
c.connect(HOST, username=USER, password=PASSWORD, timeout=10)
_, out, err = c.exec_command(sys.argv[1])
print(out.read().decode('utf-8', 'replace'))
print(err.read().decode('utf-8', 'replace'), file=sys.stderr)
c.close()
```

> **部署脚本到 busybox 的规范**：Windows 编辑器会产生 CRLF，直接贴 heredoc 会因 `\r` 报语法错。先统一 `replace(b'\r\n', b'\n')`，再用 base64 编码推送，落地后用 `head -3 <file> | cat -A` 确认无 `^M$`。

### 1.4 环境注意事项

| 事项 | 说明 |
|---|---|
| DSM 虚拟化无 systemd 单元 | 用 `synopkg status Virtualization` 与 Web UI 判断状态，不要找 `systemctl status virtualization` |
| 虚拟机由 Web API 托管 | 不存在可浏览的 guests 磁盘目录，用 Web 向导创建 |
| 重建后 SSH host key 变化 | 执行 `ssh-keygen -R <ROUTER_IP>`；使用 AutoAddPolicy 的助手脚本可免疫 |
| busybox 命令精简 | 无 `ps aux`（用 `ps w`）、无 `python3`、无 `iptables`；防火墙为 nftables 或 uci |

---

## 步骤 2：配置 DNS 链路与 AdGuard Home

### 2.1 安装并配置 AdGuard Home

安装 AdGuard Home 后在 Web UI（`http://<ROUTER_IP>:3000`）完成向导，让 DNS 监听 `0.0.0.0:53`，然后编辑 `/etc/AdGuardHome.yaml` 将上游指向本机 dnsmasq：

```yaml
# /etc/AdGuardHome.yaml（关键片段）
dns:
  bind_hosts:
    - 0.0.0.0
  port: 53
  upstream_mode: load_balance
  upstream_dns:
    - 127.0.0.1:1745
```

`upstream_dns` 将来在紧急停用 Clash 时可临时改为公共 DoH（见附录应急恢复）。

### 2.2 配置 dnsmasq 为纯转发

```sh
uci set dhcp.@dnsmasq[0].server='127.0.0.1#7874'
uci set dhcp.@dnsmasq[0].noresolv='1'
uci set dhcp.@dnsmasq[0].port='1745'
uci commit dhcp && /etc/init.d/dnsmasq restart
/etc/init.d/adguardhome restart
```

要点：

- `noresolv=1` 禁用 `/etc/resolv.conf` 回退，保证所有解析都走 Clash DNS；
- `port=1745` 让出 `:53` 给 AGH；改端口后务必用 `netstat -lnup | grep -E 'dnsmasq|:53'` 确认真实监听；
- 旁路由 **DHCP 保持关闭**，避免与主路由双 DHCP 冲突；
- 防火墙 `lan` 区保持默认 ACCEPT/ACCEPT，无需改动。

### 2.3 NAT DNS 劫持规则核对

OpenClash 的 DNS 劫持会把客户端硬编码的外部 DNS（如 `8.8.8.8`）转到 Clash DNS，这条规则应当保留。检查是否存在「把 53 重定向到本机 53」的空操作残留规则，如有则清理：

```sh
iptables -t nat -D PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 53
iptables -t nat -D PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 53
```

### 2.4 本步验收

```sh
nslookup baidu.com <ROUTER_IP>           # 正常域名 → 真实 IP
nslookup ad.doubleclick.net <ROUTER_IP>  # 广告域名 → 0.0.0.0
```

---

## 步骤 3：安装 OpenClash（Mihomo Meta）并导入订阅

### 3.1 安装与内核确认

通过 LuCI 软件中心或官方 ipk 安装 OpenClash，确认内核为 **Mihomo Meta**（必须支持 `GEOSITE`、`RULE-SET`、`.mrs`）：

```sh
/etc/openclash/clash -v
```

### 3.2 关键 UCI 设置

```sh
uci set openclash.config.enabled='1'
uci set openclash.config.proxy_mode='rule'
uci set openclash.config.en_mode='fake-ip'
uci set openclash.config.enable_custom_clash_rules='1'
uci set openclash.config.enable_redirect_dns='1'
uci set openclash.config.geo_auto_update='1'
uci set openclash.config.geosite_auto_update='1'
uci set openclash.config.http_port='7890'
uci set openclash.config.socks_port='7891'
uci set openclash.config.redir_port='7892'
uci set openclash.config.mixed_port='7893'
uci set openclash.config.tproxy_port='7895'
uci set openclash.config.dns_port='7874'
uci set openclash.config.cn_port='9090'
uci commit openclash
```

### 3.3 导入订阅并检查配置

在 OpenClash 的「订阅管理」中导入 `<SUB_URL>` 并更新配置，生成 `/etc/openclash/config/<SUB_PROFILE>.yaml`。检查以下关键段：

```yaml
secret: <API_SECRET>                 # Clash API Bearer token
authentication:
  - <PROXY_USER>:<PROXY_PASS>        # 若设置了代理认证，curl -x 必须带凭据
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  listen: 0.0.0.0:7874
  default-nameserver: [223.5.5.5, 119.29.29.29]
  nameserver:
    - https://223.5.5.5/dns-query
    - https://223.6.6.6/dns-query
    - https://doh.pub/dns-query
```

启动并确认组件在线：

```sh
/etc/init.d/openclash restart
ps w | grep -E 'AdGuard|dnsmasq|clash' | grep -v grep
netstat -lntp | grep -E ':53|:1745|:7874|:789[0-9]|:9090|:3000'
```

### 3.4 本步验收

验证 DoH 上游健康（fake-ip 模式下 DNS 是命门）：

```sh
curl --noproxy '*' -s -o /dev/null -w 'HTTP=%{http_code} time=%{time_total}\n' \
  -m 6 -H 'accept: application/dns-message' \
  'https://223.5.5.5/dns-query?dns=<BASE64URL_DNS_QUERY>'
```

验证代理端口与 API：

```sh
curl -x http://<PROXY_USER>:<PROXY_PASS>@127.0.0.1:7893 \
  --max-time 8 -s -o /dev/null -w '%{http_code}\n' https://www.baidu.com

curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/proxies
```

> busybox 的 `/dev/tcp` 对 IPv6 通配监听可能误报 CLOSED，**验证代理端口一律用 curl**。

确认节点入口 TCP 端口可达（`-p` 是端口，不是位置参数）：

```sh
tcping -c 2 -t 5 -p <PORT> <AIRPORT_ENTRY_IP>
```

---

## 步骤 4：配置免维护的 CN 域名直连

这是整套方案的核心：**不手工收集域名，而是接入每日/每周自动更新的社区 CN 域名库**。

### 4.1 原理：双自定义规则文件

`/usr/share/openclash/yml_rules_change.sh` 会把两个文件的规则合并进运行配置，位置固定且不受订阅更新影响：

| 文件 | 合并位置 | 放什么 |
|---|---|---|
| `/etc/openclash/custom/openclash_custom_rules.list` | **所有订阅规则之前**（top） | 必须最高优先的精确例外（远程控制保底、海外 CDN 防误伤） |
| `/etc/openclash/custom/openclash_custom_rules_2.list` | `GEOIP,CN` 之后、`MATCH` 之前（bottom） | 大批量自动更新 CN 域名库 |

### 4.2 top 文件：精确例外

写入 `/etc/openclash/custom/openclash_custom_rules.list`：

```yaml
rule-providers:

rules:
# 代理防误伤：这些域名虽含 Google/海外 CDN 字样，但必须走代理
- DOMAIN-SUFFIX,v2ex.com,节点选择
- DOMAIN-SUFFIX,gstatic.com,谷歌服务
- DOMAIN-SUFFIX,googleapis.com,谷歌服务
- DOMAIN-SUFFIX,googleusercontent.com,谷歌服务
- DOMAIN-SUFFIX,ytimg.com,流媒体
- DOMAIN-SUFFIX,githubusercontent.com,节点选择

# 远程控制与 NAS 保底：任何情况下必须直连
- DOMAIN-SUFFIX,oray.com,DIRECT
- DOMAIN-SUFFIX,sunlogin.net,DIRECT
- DOMAIN-SUFFIX,sunlogin.com,DIRECT
- DOMAIN-SUFFIX,awesun.com,DIRECT
- DOMAIN-SUFFIX,awesun.cn,DIRECT
- DOMAIN-SUFFIX,oray.net,DIRECT
- DOMAIN-SUFFIX,synology.com,DIRECT
- DOMAIN-SUFFIX,quickconnect.to,DIRECT
- DOMAIN-SUFFIX,synology.me,DIRECT
- DOMAIN-SUFFIX,zerotier.com,DIRECT

# 实测高频国内 CDN 精确兜底（可选，进一步降低首次解析延迟）
- DOMAIN-SUFFIX,vvfsdmt.com,DIRECT
- DOMAIN-SUFFIX,ccdntech.com,DIRECT
- DOMAIN-SUFFIX,bilivideo.cn,DIRECT
- DOMAIN-SUFFIX,hdslb.com,DIRECT
- DOMAIN-SUFFIX,douyucdn.com,DIRECT
- DOMAIN-SUFFIX,bdimg.com,DIRECT
- DOMAIN-SUFFIX,alicdn.com,DIRECT
- DOMAIN-SUFFIX,360buyimg.com,DIRECT
- DOMAIN-SUFFIX,pstatp.com,DIRECT
```

> **为什么必须有代理防误伤层**：本地 `GeoSite.dat` 的 `CN` 标签含少量 Google/Apple/Microsoft 的 CDN 域名（如 `dl.google.com`、`www.gstatic.com`），若把 `GEOSITE,cn` 放在最前面会抢先于订阅的代理规则。把 Google 相关后缀顶置到 top 文件即可杜绝误伤。

> **代理组名按实际订阅填写**：上面用了「节点选择」「谷歌服务」「流媒体」作示例，请替换为 `<SUB_PROFILE>` 中实际存在的策略组名。

### 4.3 bottom 文件：自动更新 CN 域名库

写入 `/etc/openclash/custom/openclash_custom_rules_2.list`：

```yaml
rule-providers:
  china-direct:
    type: http
    behavior: domain
    format: yaml
    url: https://testingcf.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt
    path: ./ruleset/china-direct.yaml
    interval: 86400

rules:
- RULE-SET,china-direct,DIRECT
- GEOSITE,cn,DIRECT
- GEOSITE,geolocation-cn,DIRECT
- DOMAIN-SUFFIX,cn,DIRECT
```

覆盖量与更新机制：

| 来源 | 条目数（部署实测） | 更新频率 |
|---|---|---|
| `china-direct`（Loyalsoldier `direct.txt`） | 108,202 | 每日经 jsDelivr CDN 自动更新 |
| `GeoSite.dat` → `CN` | 112,604 | 每周五由 OpenClash 自动更新 |
| `GeoSite.dat` → `GEOLOCATION-CN` | 4,736 | 同上 |
| `DOMAIN-SUFFIX,cn` + `GEOIP,CN` | 全 `.cn` + 国内 IP 段 | 内置 |

合并去重后有效 CN 域名覆盖 **22 万条以上**，新站点会自动进入每日/每周更新的数据库。

> OpenClash 会把 `path: ./ruleset/...` 规范化到 `./rule_provider/...`，属正常行为。

### 4.4 生效与本步验收

```sh
/etc/init.d/openclash restart
sleep 8

# 1. 确认 GeoSite 加载
grep -i 'Finished initial GeoSite rule' /tmp/openclash.log | tail -5
# 期望：cn => DIRECT, records: 112604 / geolocation-cn => DIRECT, records: 4736

# 2. 确认规则集已下载
curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/providers/rules

# 3. 确认规则顺序（top 在前，RULE-SET/GEOSITE 在 GEOIP 之后、MATCH 之前）
grep -nE 'DOMAIN-SUFFIX,v2ex.com|GEOIP,CN|RULE-SET,china-direct|GEOSITE,cn|MATCH,' \
  /etc/openclash/<SUB_PROFILE>.yaml | head -20
```

**实测分流方向**：不能只 grep 日志（warning 级别只记录失败连接），要用 Clash RESTful API `/connections`，配合 `--limit-rate 1k` 保持连接存活再抓取 `rule` 与 `chains`：

```sh
curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/connections
```

预期：国内常用站与 CDN 命中 `DomainSuffix` / `GeoSite` / `RuleSet` / `GeoIP` → `DIRECT`；Google / YouTube / GitHub / OpenAI / `v2ex.com` 命中订阅规则 → 代理节点组；远程控制服务 → `DIRECT`。

---

## 步骤 5：客户端接入与远程控制保底

### 5.1 客户端接入策略

| 设备类型 | 网关 | DNS | 理由 |
|---|---|---|---|
| 主力电脑（需要完整分流） | `<ROUTER_IP>` | 保持公共 DNS 或指向旁路由 | 网关走旁路由即可接管流量；DNS 保持公共地址可在旁路由异常时保底 |
| 其他设备（按需） | `<MAIN_GW>` | `<MAIN_GW>` | 完全不受旁路由影响 |
| 远程控制所在管理机 | 任意 | **不要指向旁路由** | 确保远程控制始终用真实 IP 直连，不受 fake-ip / 订阅故障影响 |

把电脑默认网关改为 `<ROUTER_IP>` 即可获得完整分流，其他设备按需接入，互不干扰。

### 5.2 远程控制保底三原则

无论后续如何调整代理，务必同时做到：

1. 远程控制相关域名在 **top 自定义规则** 中显式 `DIRECT`（步骤 4.2 已配置）；
2. 管理电脑的 DNS **不指向旁路由**（如保留 `114.114.114.114` / `223.5.5.5`）；
3. 不修改管理电脑的防火墙与网卡配置。

这样即使旁路由彻底宕机，仍可通过远程控制登录电脑修复。

---

## 步骤 6：自动更新、备份与日常运维

### 6.1 定时更新任务

OpenClash 会自动写入以下 cron（每周五凌晨更新 Geo 数据库）：

```cron
0 4 * * 5 /usr/share/openclash/openclash_geo.sh ipdb #openclash-cron-task
0 4 * * 5 /usr/share/openclash/openclash_geo.sh geosite #openclash-cron-task
0 4 * * 5 /usr/share/openclash/openclash_geo.sh geoip #openclash-cron-task
```

`china-direct` 规则集由 Mihomo 内核按 `interval: 86400` 自行刷新，无需额外 cron。

### 6.2 配置备份

```sh
mkdir -p /tmp/backup_$(date +%Y%m%d)
cp -p /etc/AdGuardHome.yaml /etc/config/openclash /etc/config/dhcp /etc/config/network \
      /etc/openclash/custom/*.list /tmp/backup_$(date +%Y%m%d)/
```

建议把备份同步到 NAS 或管理电脑长期保存。

### 6.3 运维速查表

| 症状 | 优先检查 | 处理 |
|---|---|---|
| 国内站点变慢 | `/connections` 命中规则 | 确认是否走代理；新站一般已在自动库中，若个别漏网可在 top 补一条 `DIRECT` |
| 海外站点打不开 | `/connections`、组延迟测试 | 是否被 CN 库误判；在 top 加代理例外；检查节点入口端口 |
| 订阅更新后规则变化 | `enable_custom_clash_rules` 与 `custom/` 目录 | 自定义规则不放在 `config/`，订阅更新永不覆盖 |
| 解析全是 `198.18.x.x` 且断网 | fake-ip + 节点全挂 | 按附录应急恢复，务必同时回退 AGH 上游 |
| AGH 日志无客户端 IP | DHCP 归属、客户端 DNS | 把客户端 DNS/网关指向旁路由（步骤 5.1） |
| dnsmasq 无监听 | `:53` 被 AGH 占用 | dnsmasq 保持在 `1745` |
| 脚本报语法错 | CRLF 行尾 | 去 `\r`，用 base64 推送 |
| 代理 localhost 报 407 | 未带认证 | `-x http://<PROXY_USER>:<PROXY_PASS>@127.0.0.1:7893` |
| Clash API 401 | 缺 `Bearer ` 前缀 | `-H 'Authorization: Bearer <API_SECRET>'` |

### 6.4 常用命令速记

```sh
# 重启组件
/etc/init.d/openclash restart
/etc/init.d/adguardhome restart
/etc/init.d/dnsmasq restart

# 规则集加载状态
curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/providers/rules

# 策略组当前节点
curl -s -H 'Authorization: Bearer <API_SECRET>' \
  "http://127.0.0.1:9090/proxies/<URLENCODED_GROUP>"

# 整组延迟测试
curl -s -H 'Authorization: Bearer <API_SECRET>' \
  'http://127.0.0.1:9090/group/<URLENCODED_GROUP>/delay?url=http%3A%2F%2Fwww.gstatic.com&timeout=3000'
```

---

## 附录：部署验收清单与应急恢复

### A.1 部署验收清单

按顺序逐项确认：

- [ ] 组件在线、端口正确：`ps w | grep -E 'AdGuard|dnsmasq|clash'` 与 `netstat -lntp | grep -E ':53|:1745|:7874|:789[0-9]|:9090|:3000'`
- [ ] DNS 正常：`nslookup baidu.com <ROUTER_IP>` 返回真实 IP
- [ ] 广告拦截生效：`nslookup ad.doubleclick.net <ROUTER_IP>` 返回 `0.0.0.0`
- [ ] DoH 上游健康（HTTP 200）
- [ ] GeoSite 日志出现 `cn => DIRECT, records: 112604` 与 `geolocation-cn => DIRECT, records: 4736`
- [ ] `providers/rules` 中 `china-direct` 显示 10 万+ 条规则且更新时间为当天
- [ ] `/connections` 实测：国内站 DIRECT、Google/YouTube/GitHub/OpenAI/v2ex 走代理、远程控制 DIRECT
- [ ] 管理机远程控制在线，DNS 不指向旁路由

### A.2 应急恢复（订阅节点全挂时）

当节点入口不可达时，fake-ip 会让所有域名（含国内站）都指向 `198.18.x.x` 并超时。**仅停 OpenClash 不够**，必须同时把 AGH 上游切回公共 DoH：

```sh
# 1. 停止 OpenClash 并关闭开机自启
/etc/init.d/openclash stop
uci set openclash.config.enabled='0' && uci commit openclash

# 2. 备份并把 /etc/AdGuardHome.yaml 的 upstream_dns 从 127.0.0.1:1745 改为：
#    https://223.5.5.5/dns-query
#    https://120.53.53.53/dns-query
#    119.29.29.29
cp /etc/AdGuardHome.yaml /etc/AdGuardHome.yaml.bak.$(date +%s)

# 3. 重启 AGH 清空 fake-ip 缓存
/etc/init.d/adguardhome restart

# 4. 确认解析恢复真实 IP
nslookup baidu.com 127.0.0.1
curl -s -o /dev/null -w '%{http_code}\n' https://www.baidu.com
```

> 编辑 YAML 时不要用 `sed '/a:/,/b:/c\...'` 多行替换，会把整段压成一行导致解析静默失败；使用单行 `sed` 保留缩进，改完立刻 `sed -n '24,35p'` 核对。

节点恢复后，把 AGH 上游改回 `127.0.0.1:1745`、重新启用 OpenClash 并重启即可。

---

*文档基于真实部署与验收过程整理，覆盖 OpenWrt x86_64 旁路由 + AdGuard Home + OpenClash/Mihomo Meta 的完整实践。*
