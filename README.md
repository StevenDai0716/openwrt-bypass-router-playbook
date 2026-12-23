# OpenWrt 旁路由最佳部署实战手册

> 一份从「在 NAS 上开一台 OpenWrt 虚拟机」到「国内域名全自动直连、海外流量稳定代理、远程控制永不断线」的完整复盘与可复现配置。
>
> 全部内容已脱敏：真实 IP、口令、订阅链接、节点名称、设备序列号、账号与路径均已用 `<占位符>` 替换，可直接公开分享。

---

## 目录

1. [设计目标与网络拓扑](#1-设计目标与网络拓扑)
2. [符号约定与组件清单](#2-符号约定与组件清单)
3. [阶段 0：在 NAS 上创建 OpenWrt 旁路由虚拟机](#3-阶段-0在-nas-上创建-openwrt-旁路由虚拟机)
4. [阶段 1：DNS 链路与 AdGuard Home](#4-阶段-1dns-链路与-adguard-home)
5. [阶段 2：OpenClash / Mihomo Meta 接入](#5-阶段-2openclash--mihomo-meta-接入)
6. [阶段 3：故障复盘 A —— 订阅节点全挂导致全网断网](#6-阶段-3故障复盘-a--订阅节点全挂导致全网断网)
7. [阶段 4：故障复盘 B —— 客户端绕过 AdGuard Home](#7-阶段-4故障复盘-b--客户端绕过-adguard-home)
8. [阶段 5：中间方案试错与回退经验](#8-阶段-5中间方案试错与回退经验)
9. [阶段 6：国内域名分流从「手工补漏」到「一劳永逸」](#9-阶段-6国内域名分流从手工补漏到一劳永逸)
10. [最终最佳部署配置（脱敏）](#10-最终最佳部署配置脱敏)
11. [运维与排障速查表](#11-运维与排障速查表)
12. [隐私处理说明](#12-隐私处理说明)

---

## 1. 设计目标与网络拓扑

### 1.1 目标

| 需求 | 落地方式 |
|---|---|
| 不动主路由，就能给指定设备加速/分流 | 旁路由旁挂，设备按需把网关指向旁路由 |
| 国内网站、视频、CDN 快且稳定 | 域名库 + GeoSite + GEOIP 三重直连，自动更新 |
| 海外服务正常代理 | 订阅规则优先，CN 域名库不抢占代理规则 |
| 广告拦截 | AdGuard Home 作为 DNS 第一入口 |
| 断网/订阅失效时能快速恢复 | DNS 上游可回退、配置有备份、恢复步骤固化 |
| 远程控制（向日葵等）永远在线 | 远程控制域名显式 DIRECT + 管理终端 DNS 不经过旁路由 |
| 订阅更新不覆盖手工规则 | OpenClash 双自定义规则文件（top / bottom） |

### 1.2 拓扑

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

### 1.3 DNS / 流量链路（最终态）

```
客户端请求
  → AdGuard Home 0.0.0.0:53          （广告拦截；上游 127.0.0.1:1745）
  → dnsmasq :1745                    （noresolv=1；上游 127.0.0.1#7874）
  → Clash DNS :7874                  （fake-ip，DoH 上游）
  → 规则链从上到下首次命中
      ├─ 前置精确规则（远程控制 / 代理例外 / 国内 CDN）
      ├─ 订阅自带规则（Google / YouTube / GitHub / AI 等）
      ├─ 全部 .cn 后缀 + GEOIP,CN
      ├─ 后置自动 CN 域名库（RULE-SET + GEOSITE）
      └─ MATCH → 代理兜底
```

> 关键设计：**域名类规则优先于 IP 类规则**。因为 DNS 污染或 CDN 调度可能把国内服务的域名解析到境外 IP、或把境外服务解析到归入 CN 的 IP，只看 GEOIP 会误判。

---

## 2. 符号约定与组件清单

### 2.1 占位符

| 占位符 | 含义 | 示例取值（非真实地址） |
|---|---|---|
| `<ROUTER_IP>` | 旁路由 LAN 地址 | `192.168.1.99` |
| `<MAIN_GW>` | 主路由 / LAN 网关 / 备用 DNS | `192.168.1.1` |
| `<NAS_IP>` | 虚拟化宿主（NAS）地址 | `192.168.1.2` |
| `<CLIENT_IP>` | 管理用电脑地址 | `192.168.1.50` |
| `<PASS_FILE>` | 存放 SSH 密码的本地凭据文件 | 不入库，权限设为仅自己可读 |
| `<ROOT_PASS>` | OpenWrt root 密码 | 自行设置强密码 |
| `<SSH_KEY>` | SSH 公钥/免密凭据 | — |
| `<API_SECRET>` | Clash RESTful API Bearer secret | 由配置文件生成 |
| `<PROXY_USER>` / `<PROXY_PASS>` | Clash HTTP/SOCKS 代理认证 | 自行设置 |
| `<SUB_URL>` | 订阅链接（含 token） | 服务商提供 |
| `<SUB_PROFILE>` | 订阅生成的配置文件名 | `<SUB_PROFILE>.yaml` |
| `<NODE_GROUP>` | 代理策略组名 | 如「节点选择」「自动选择」 |
| `<NODE_NAME>` | 具体节点名 | 订阅自带 |
| `<AIRPORT_ENTRY>` | 订阅节点入口域名 | 订阅自带 |
| `<REMOTE_APP>` / `<REMOTE_DOMAIN>` | 远程控制软件及其域名 | 向日葵 / Oray 等 |
| `<NAS_VENDOR>` | NAS 品牌型号 | 群晖等 |
| `<USER>` | 系统用户名 | — |
| `<WORKDIR>` | 本地工作目录 | — |

### 2.2 组件版本与资源（实际部署快照）

| 组件 | 版本 / 说明 |
|---|---|
| OpenWrt | x86_64 通用镜像，UEFI + squashfs，实际运行 25.12.6 系衍生版 |
| 虚拟化 | NAS 内置虚拟机管理器，2 vCPU / 1024 MiB RAM，网卡**桥接 LAN**（非 NAT） |
| AdGuard Home | 装在 OpenWrt 虚拟机本机，Web UI `:3000`，DNS `:53` |
| dnsmasq | 仅做本地转发，监听 `:1745`，不提供 DHCP |
| OpenClash | 内核 **Mihomo Meta**（支持 `GEOSITE` / `RULE-SET` / `.mrs`） |
| Geo 数据库 | `GeoSite.dat`（Loyalsoldier/v2ray-rules-dat，9.9 MB，每周自动更新）、`Country.mmdb` |
| 规则集 | `china-direct.yaml`（Loyalsoldier/clash-rules `direct.txt`，每日自动更新） |

---

## 3. 阶段 0：在 NAS 上创建 OpenWrt 旁路由虚拟机

### 3.1 镜像与虚拟机参数

1. 下载 `openwrt-x86-64-generic-squashfs-uefi.img`（约 500 MB）。**必须是 `-uefi` 版本**，否则 UEFI 启动失败。
2. 在虚拟化管理界面新建虚拟机：
   - 类型：Linux（Kernel 5.x / 通用）
   - CPU / 内存：2 vCPU、1024 MiB
   - 固件：UEFI
   - 磁盘：直接挂载 `.img`（VMM 通常接受裸镜像）
   - 网络：**桥接到 LAN 物理网卡**，与 `<MAIN_GW>` 同二层网段。**不要选默认的 NAT 虚拟机网络**，否则无法作为旁路由。
3. 启动后进入控制台配置静态地址与密码：

```sh
uci set network.lan.ipaddr='<ROUTER_IP>'
uci set network.lan.netmask='255.255.255.0'
uci set network.lan.gateway='<MAIN_GW>'
uci set network.lan.dns='<MAIN_GW> 223.5.5.5'
uci commit network && /etc/init.d/network restart

(echo '<ROOT_PASS>'; echo '<ROOT_PASS>') | passwd
```

4. 验证：`ping <ROUTER_IP>`、`ssh root@<ROUTER_IP>`、浏览器访问 `http://<ROUTER_IP>`。
5. 建议从管理终端配置 SSH 免密（把 `<SSH_KEY>` 写入 `~/.ssh/authorized_keys`），后续批量操作会轻松很多。

### 3.2 已踩过的坑（不用再排查）

| 现象 | 真相 |
|---|---|
| 虚拟化服务 `systemctl status virtualization` 显示 not-found | NAS 的 DSM 虚拟化套件本来就没有该 systemd 单元，用 `synopkg status Virtualization` 和 Web UI 判断 |
| 找不到虚拟机磁盘目录 | 虚拟机由 DSM Web API 托管，不存在可浏览的 guests 目录；用 Web 向导创建 |
| 调用 SYNO API 返回 code 101 | 需要真实登录会话，手工 curl 走不通，直接用 Web UI |
| 刷机/重建后 SSH host key 变化 | `ssh-keygen -R <ROUTER_IP>`；使用 paramiko AutoAddPolicy 的助手脚本可免疫 |
| busybox 无 `ps aux` / 无 `python3` / 无 `iptables` | 用 `ps w`；复杂脚本从本地推送；防火墙为 nftables 或 uci |

### 3.3 远程执行助手（可选）

本地 Windows 管理机可用一个极简 paramiko 封装执行单条命令，密码从独立文件读取，不出现在命令行中：

```python
# ssh_helper.py（示意，凭据从独立凭据文件读取，不入库）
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

> **向 busybox 部署脚本的经验**：Windows 编辑器会产生 CRLF，直接贴 heredoc 会因 `\r` 报语法错。稳妥做法是先 `replace(b'\r\n', b'\n')`，再 base64 编码推送，落地后用 `head -3 <file> | cat -A` 确认没有 `^M$`。

---

## 4. 阶段 1：DNS 链路与 AdGuard Home

### 4.1 端口规划（最容易冲突的地方）

| 服务 | 端口 | 说明 |
|---|---|---|
| AdGuard Home DNS | `0.0.0.0:53` | 客户端第一入口，负责广告拦截 |
| AdGuard Home Web | `0.0.0.0:3000` | 管理界面 |
| dnsmasq | `127.0.0.1:1745` | **绝不能占用 :53**，只做本地转发 |
| Clash DNS | `0.0.0.0:7874` | fake-ip 模式 |
| Clash HTTP / SOCKS / Mixed | `7890` / `7891` / `7893` | 另 `7892` redir、`7895` tproxy |
| Clash RESTful API | `9090` | 需 Bearer `<API_SECRET>` |

### 4.2 核心配置

AdGuard Home 上游指向本机 dnsmasq（当 OpenClash 暂停时可切回公共 DoH）：

```yaml
# /etc/AdGuardHome.yaml（节选）
dns:
  bind_hosts:
    - 0.0.0.0
  port: 53
  upstream_dns:
    - 127.0.0.1:1745
```

dnsmasq 关闭 resolv 回退、固定上游为 Clash DNS：

```sh
uci set dhcp.@dnsmasq[0].server='127.0.0.1#7874'
uci set dhcp.@dnsmasq[0].noresolv='1'
uci set dhcp.@dnsmasq[0].port='1745'
uci commit dhcp && /etc/init.d/dnsmasq restart
```

### 4.3 端口 53 冲突教训

曾把 `dhcp.@dnsmasq[0].port` 改回 `53`，结果 dnsmasq 进程还在但**完全失去监听**（AGH 已占用 `:::53`）。改端口后务必执行：

```sh
netstat -lnup | grep -E 'dnsmasq|:53'
```

### 4.4 防火墙 / NAT 规则卫生

卸载或重启代理组件后，NAT PREROUTING 常残留 53 端口规则。分类处理：

- **保留**：把客户端硬编码的外部 DNS（如 8.8.8.8/8.8.4.4）劫持到 Clash DNS 的规则。
- **删除**：`REDIRECT ... udp dpt:53 redir ports 53` 这类「把 53 重定向到本机 53」的空操作规则。

```sh
iptables -t nat -D PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 53
iptables -t nat -D PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 53
```

> `enable_redirect_dns='0'` 并不保证旧规则已清除，需手动核对。

### 4.5 验证

```sh
nslookup baidu.com <ROUTER_IP>           # 正常域名 → 真实 IP
nslookup ad.doubleclick.net <ROUTER_IP>  # 广告域名 → 0.0.0.0
nslookup ad.doubleclick.net <NAS_IP>     # 对比基线（如 NAS 也跑 AGH）
```

---

## 5. 阶段 2：OpenClash / Mihomo Meta 接入

1. 安装 OpenClash，确认内核为 **Mihomo Meta**（必须支持 `GEOSITE`、`RULE-SET`、`.mrs`）。
2. 关键 UCI 设置：

```sh
uci set openclash.config.enabled='1'
uci set openclash.config.proxy_mode='rule'
uci set openclash.config.en_mode='fake-ip'
uci set openclash.config.enable_custom_clash_rules='1'
uci set openclash.config.geo_auto_update='1'
uci set openclash.config.geosite_auto_update='1'
uci commit openclash
```

3. 导入订阅 `<SUB_URL>`，生成配置 `<SUB_PROFILE>.yaml`。配置文件中需关注：

```yaml
secret: <API_SECRET>                 # Clash API Bearer token
authentication:
  - <PROXY_USER>:<PROXY_PASS>        # 无认证时 curl -x 会返回 407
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

4. 验证 DoH 上游健康（fake-ip 下 DNS 是命门）：

```sh
curl --noproxy '*' -s -o /dev/null -w 'HTTP=%{http_code} time=%{time_total}\n' \
  -m 6 -H 'accept: application/dns-message' \
  'https://223.5.5.5/dns-query?dns=<BASE64URL_DNS_QUERY>'
```

5. 通过带认证的代理测试：

```sh
curl -x http://<PROXY_USER>:<PROXY_PASS>@127.0.0.1:7893 \
  --max-time 8 -s -o /dev/null -w '%{http_code}\n' https://www.baidu.com
```

> busybox 的 `/dev/tcp` 对 IPv6 通配监听可能误报 CLOSED，**验证代理端口一律用 curl，不要用 `/dev/tcp`**。

---

## 6. 阶段 3：故障复盘 A —— 订阅节点全挂导致全网断网

**症状**：配置订阅后，连百度都打不开，整个旁路由看起来「断网」。

### 6.1 因果链

```
订阅入口域名 / 端口被运营商封锁
  → fake-ip 模式对任何域名都返回 198.18.x.x
  → 所有策略组都去拨同一个死节点入口（dial tcp <ip>:<port> i/o timeout）
  → 即使是「本应直连」的国内网站也一起超时
  → 全网黑屏
```

### 6.2 三个识别特征

1. `nslookup baidu.com 127.0.0.1` 返回 `198.18.0.x` → Clash DNS 已劫持全部解析。
2. `/tmp/openclash.log` 充满 `dial tcp ... i/o timeout`。
3. **能 ping 通节点 IP，但 TCP 端口不通** → 是端口封锁，不是服务器宕机。切勿只凭 ping 判断节点存活。

### 6.3 恢复六步（停 OpenClash 本身不够！）

```sh
# 1. 停止 OpenClash
/etc/init.d/openclash stop

# 2. 关闭开机自启，防止重启后再次黑屏
uci set openclash.config.enabled='0' && uci commit openclash

# 3. 关键：把 AdGuard Home 上游从 Clash DNS 切回公共 DoH
#    否则 Clash 停了之后 AGH 全部 SERVFAIL，客户端仍无 DNS
cp /etc/AdGuardHome.yaml /etc/AdGuardHome.yaml.bak.$(date +%s)
# 将 upstream_dns 的 127.0.0.1:1745 改为：
#   https://223.5.5.5/dns-query
#   https://120.53.53.53/dns-query
#   119.29.29.29

# 4. 重启 AGH（同时清空 fake-ip 缓存）
/etc/init.d/adguardhome restart

# 5. 确认解析恢复真实 IP（不再是 198.18.x.x）
nslookup baidu.com 127.0.0.1

# 6. 端到端验证
curl -s -o /dev/null -w '%{http_code}\n' https://www.baidu.com
```

### 6.4 编辑 YAML 的坑

- **不要用 `sed '/a:/,/b:/c\...'` 多行替换 AdGuard 配置**，会把整段压成一行导致解析静默失败；用单行 `sed` 保留缩进，改完立刻 `sed -n '24,35p'` 核对。
- 编辑前永远先备份。

### 6.5 节点有效性快速排查

```sh
# 用 Clash UA 拉取订阅（默认 curl UA 可能被拒）
curl -sL -A 'clash-verge/v2.4.5' '<SUB_URL>' > /tmp/sub.yaml

# 查策略组当前节点与整组延迟
curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/proxies
curl -s -H 'Authorization: Bearer <API_SECRET>' \
  'http://127.0.0.1:9090/group/<URLENCODED_GROUP>/delay?url=http%3A%2F%2Fwww.gstatic.com&timeout=3000'

# 直接探节点入口端口（-p 是端口，不是位置参数）
tcping -c 2 -t 5 -p <PORT> <AIRPORT_ENTRY_IP>
```

> 如果所有节点都共用 1–2 个入口域名且入口端口全被封锁，换 `节点选择` 里的节点没有意义，只能更换订阅/服务商。**同一个 token 重复刷新不会改变入口 IP**。

---

## 7. 阶段 4：故障复盘 B —— 客户端绕过 AdGuard Home

**症状**：AGH 本机查询广告域名能返回 `0.0.0.0`，但查询日志里看不到任何客户端 IP，广告依旧。

### 7.1 五步定位法（先查流量方向，别先动防火墙）

```sh
# 1. AGH 在不在？监听对不对？
ps w | grep AdGuard
netstat -lntp | grep -E ':53|:3000'

# 2. 本机直查拦截是否生效？
nslookup ad.doubleclick.net 127.0.0.1

# 3. 查 querylog.json 里的客户端 IP —— 决定性证据
#    /var/lib/adguardhome/data/querylog.json
#    若全是 127.0.0.1 / ::1，说明没有任何 LAN 客户端指向它

# 4. 谁在发 DHCP？
netstat -lnup | grep ':67'
cat /tmp/dhcp.leases
uci show dhcp | grep -E 'dhcpoption|server'

# 5. 结论：主路由 <MAIN_GW> 发 DHCP 并把自身当 DNS，客户端根本没问过旁路由
```

### 7.2 修复方式（二选一）

- **推荐（全屋生效）**：在主路由 DHCP 选项中把 DNS 改为 `<ROUTER_IP>`。
- **按需（单设备）**：只在指定设备的网络设置里把网关/DNS 指向 `<ROUTER_IP>`；其他设备保持 `<MAIN_GW>`。

> 旁路由 DHCP 保持关闭，避免全网双 DHCP 冲突。防火墙 `lan` 区通常是 ACCEPT/ACCEPT，不要在本场景里去改防火墙规则。

---

## 8. 阶段 5：中间方案试错与回退经验

期间曾短暂尝试把 OpenClash 换成 PassWall/xray，最终**回退到 OpenClash + Mihomo Meta**。这段经历沉淀出几条通用经验，供后来者避坑：

1. **软件源可达性**：本网络环境下 GitHub / raw.githubusercontent 不通，gitee / sourceforge / downloads.openwrt.org 可达。第三方 ipk 需要从镜像手动下载。
2. **SourceForge `/download` 返回 gzip 压缩内容**：`opkg install ./X.ipk` 会报 Malformed package，需先 `gunzip -c`。大文件可能静默截断，安装前用 `tar tzf file.ipk >/dev/null && echo OK` 校验。
3. **卸载 OpenClash 必须清理残留**：nftables jump chain（会导致全屋断网）、`/etc/nftables.d/`、`/var/etc/openclash.include`、LuCI Lua 控制器/模型残留。
4. **OpenWrt 24.10+ 是 ucode-LuCI**：卸载 Lua 组件后若 `/etc/config/uhttpd` 仍留 `lua_prefix` 指向已删除的 `sgi/uhttpd.lua`，LuCI 会 500；删除该行、保留 `ucode_prefix`。
5. **LuCI 登录全 403**：检查 `/etc/config/rpcd` 的 password 是否为损坏的 `$p$root` 占位符，从 `/etc/shadow` 重新拷贝 root 哈希。
6. **chinadns-ng 死循环**：若 `china-dns` 指回 `127.0.0.1#53` 且 nft 又重定向 `:53`，DNS 会全部超时；且「域名直连规则」必须排在「IP 直连规则」之前，否则被污染的境外 IP 命中 `geoip:cn` 会静默直连。
7. **xray 需要独立 `dns` 块**：不配置就会走系统 DNS 链，`lookup <node>: i/o timeout` 看起来像节点挂了，实则是 DNS 挂了。

> **结论**：对「旁路由 + 大量国内域名精细分流 + 自动更新域名库」这个需求，OpenClash/Mihomo Meta 的 `RULE-SET` + `GEOSITE` 体系明显比手工维护 PassWall/xray 规则更省心、更抗订阅更新。

---

## 9. 阶段 6：国内域名分流从「手工补漏」到「一劳永逸」

这是本篇最核心的经验，也是从「能用」到「免维护」的关键跨越。

### 9.1 起因

某天发现国内 IP 访问明显变慢。排查发现：

- 一批常用国内域名没有显式直连规则，只靠 `GEOIP,CN,DIRECT` 兜底；
- B 站部分 CDN 域名（视频/图片分发）被误判走代理，成为慢速主因；
- `v2ex.com` 被显式归到代理组，而另一轮「扩大修复」又把它改成 DIRECT —— 但 v2ex 实际解析到海外 Cloudflare IP，直连反而超时。

### 9.2 第一次修复与它的隐藏缺陷

扩容了 49 条国内域名 DIRECT 规则，插在订阅源文件 `/etc/openclash/config/<SUB_PROFILE>.yaml` 的 `GEOIP,CN` 之前，验证全部生效。

**但存在两个问题**：

1. **不抗订阅更新**：订阅刷新会覆盖整个 `config/` 源文件，49 条规则会一夜归零。
2. **手工列表永远追不上 CDN**：新域名、新 CDN 后缀不断出现，只能被动一个个补。

### 9.3 关键发现：OpenClash 的双自定义规则文件

阅读 `/usr/share/openclash/yml_rules_change.sh` 发现：

| 文件 | 插入位置 | 适合放什么 |
|---|---|---|
| `/etc/openclash/custom/openclash_custom_rules.list` | **所有订阅规则之前**（top） | 必须最高优先的代理例外、远程控制保底、精选国内 CDN 后缀 |
| `/etc/openclash/custom/openclash_custom_rules_2.list` | `GEOIP,CN` 之后、`MATCH` 之前（bottom） | 大批量自动更新域名库（`RULE-SET` / `GEOSITE` / 后缀兜底） |

两者都**独立于订阅文件之外**，重启与订阅更新均不丢失。

### 9.4 正确分层（最终方案）

**第一层：top 文件（精确例外，约 287 条）**

- 代理防误伤：`v2ex.com → <NODE_GROUP>`，`gstatic.com` / `googleapis.com` / `googleusercontent.com → 谷歌服务组`，`ytimg.com → 流媒体组`。
  > 必须有这一层：本地 `GeoSite.dat` 的 `CN` 标签含少量 Google/Apple/Microsoft 的 CDN 域名（如 `dl.google.com`、`www.gstatic.com`），若把 `GEOSITE,cn` 放最前面会抢先于订阅的代理规则。
- 远程控制 / NAS 保底：`<REMOTE_DOMAIN>` 相关后缀、`synology.com`、`quickconnect.to`、`zerotier.com` 等显式 `DIRECT`。
- 从社区 `ChinaDomain.list` / acl4ssr / Loyalsoldier 整理的 200+ 国内 CDN 与常用站后缀（阿里/百度/腾讯/字节/B站/斗鱼/快手/网易/电商/生活/金融/政务/运营商等）。

**第二层：订阅自带规则（原样保留）**

Google、YouTube、GitHub、OpenAI 等代理规则位于中间层，天然优先于 bottom 的 CN 域名库。

**第三层：bottom 文件（自动更新 CN 域名库）**

```yaml
rule-providers:
  china-direct:
    type: http
    behavior: domain
    format: yaml
    url: "https://testingcf.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt"
    path: ./ruleset/china-direct.yaml
    interval: 86400        # 每日自动更新

rules:
- RULE-SET,china-direct,DIRECT
- GEOSITE,cn,DIRECT
- GEOSITE,geolocation-cn,DIRECT
- DOMAIN-SUFFIX,cn,DIRECT
```

### 9.5 实际覆盖量（部署实测）

| 来源 | 条目数 | 更新频率 |
|---|---|---|
| top 精确规则 | 287 | 手工维护（基本无需变动） |
| `china-direct`（Loyalsoldier `direct.txt`） | 108,202 | 每日经 jsDelivr CDN 自动更新 |
| `GeoSite.dat` → `CN` | 112,604 | 每周五由 OpenClash 自动更新 |
| `GeoSite.dat` → `GEOLOCATION-CN` | 4,736 | 同上 |
| `DOMAIN-SUFFIX,cn` + `GEOIP,CN` | 全 `.cn` + 国内 IP 段 | 内置 |

**合并去重后有效 CN 域名覆盖 22 万条以上**，且新站点会自动进入每日/每周更新的数据库，真正实现「配一次，免维护」。

> 注意：OpenClash 会把 `path: ./ruleset/...` 规范化到 `./rule_provider/...`，属正常行为；启用后运行配置里会多出 `rule-providers:` 段。

---

## 10. 最终最佳部署配置（脱敏）

### 10.1 关键 UCI 设置

```sh
# 网络
network.lan.proto='static'
network.lan.ipaddr='<ROUTER_IP>'
network.lan.netmask='255.255.255.0'
network.lan.gateway='<MAIN_GW>'
network.lan.dns='<MAIN_GW> 223.5.5.5'

# dnsmasq（纯转发，不提供 DHCP，不占 :53）
dhcp.@dnsmasq[0].server='127.0.0.1#7874'
dhcp.@dnsmasq[0].noresolv='1'
dhcp.@dnsmasq[0].port='1745'

# OpenClash
openclash.config.enabled='1'
openclash.config.proxy_mode='rule'
openclash.config.en_mode='fake-ip'
openclash.config.enable_custom_clash_rules='1'
openclash.config.enable_redirect_dns='1'
openclash.config.geo_auto_update='1'
openclash.config.geosite_auto_update='1'
openclash.config.http_port='7890'
openclash.config.socks_port='7891'
openclash.config.redir_port='7892'
openclash.config.mixed_port='7893'
openclash.config.tproxy_port='7895'
openclash.config.dns_port='7874'
openclash.config.cn_port='9090'
```

### 10.2 定时更新任务（OpenClash 自动写入）

```cron
0 4 * * 5 /usr/share/openclash/openclash_geo.sh ipdb
0 4 * * 5 /usr/share/openclash/openclash_geo.sh geosite
0 4 * * 5 /usr/share/openclash/openclash_geo.sh geoip
```

`china-direct` 规则集由 Mihomo 内核按 `interval: 86400` 自行刷新。

### 10.3 客户端接入策略（推荐实践）

| 设备类型 | 网关 | DNS | 理由 |
|---|---|---|---|
| 主力电脑（需要完整分流） | `<ROUTER_IP>` | 保持公共 DNS 或指向旁路由 | 网关走旁路由即可接管流量；DNS 保持公共地址可在旁路由异常时保底 |
| 其他设备（按需） | `<MAIN_GW>` | `<MAIN_GW>` | 完全不受旁路由影响 |
| 远程控制所在管理机 | 任意 | **不要指向旁路由** | 确保远程控制服务始终用真实 IP 直连，不受 fake-ip / 订阅故障影响 |

### 10.4 远程控制保底原则（强烈建议）

无论怎么折腾代理，务必同时做到三点：

1. 远程控制相关域名在 **top 自定义规则** 中显式 `DIRECT`；
2. 管理电脑的 DNS **不指向旁路由**（如保留 `114.114.114.114` / `223.5.5.5`）；
3. 不修改管理电脑的防火墙与网卡配置。

这样即使旁路由彻底宕机，仍可通过远程控制登录电脑修复。

### 10.5 部署后完整验证清单

```sh
# 1. 组件在跑、端口正确
ps w | grep -E 'AdGuard|dnsmasq|clash' | grep -v grep
netstat -lntp | grep -E ':53|:1745|:7874|:789[0-9]|:9090|:3000'

# 2. DNS 与广告拦截
nslookup baidu.com <ROUTER_IP>
nslookup ad.doubleclick.net <ROUTER_IP>    # 期望 0.0.0.0

# 3. Geo 数据库与规则集加载成功
grep -i 'Finished initial GeoSite rule' /tmp/openclash.log | tail -5
curl -s -H 'Authorization: Bearer <API_SECRET>' \
  http://127.0.0.1:9090/providers/rules | python3 -m json.tool

# 4. 规则总数与顺序（top 在前，RULE-SET/GEOSITE 在 GEOIP 之后、MATCH 之前）
curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/rules \
  | python3 -c 'import sys,json;print(len(json.load(sys.stdin)["rules"]))'
grep -nE 'GEOIP,CN|RULE-SET|GEOSITE|MATCH,' /etc/openclash/<SUB_PROFILE>.yaml | tail -8

# 5. 实测分流方向（不能只 grep 日志：warning 级别只记录失败连接）
#    用 Clash RESTful API /connections，配合 --limit-rate 1k 保持连接存活再抓取
curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/connections
```

分项期望：

| 目标 | 期望 `rule` / `chains` |
|---|---|
| 国内常用站与 CDN | `DomainSuffix` / `GeoSite` / `RuleSet` / `GeoIP` → `DIRECT` |
| Google / YouTube / GitHub / OpenAI | 对应订阅规则 → 代理节点组 |
| `v2ex.com` | `DomainSuffix` → 代理节点组 |
| 远程控制服务 | `DomainSuffix` 或 `GeoIP` → `DIRECT` |

---

## 11. 运维与排障速查表

| 症状 | 优先检查 | 处理 |
|---|---|---|
| 国内站点变慢 | `/connections` 命中规则 | 是否走代理；把域名加进 top 自定义规则 |
| 海外站点打不开 | `/connections` 命中规则、组延迟测试 | 是否被 CN 库误判；在 top 加代理例外；检查节点 |
| 订阅更新后自定义规则消失 | `enable_custom_clash_rules` 与自定义文件路径 | 改到 `custom/` 下的两个文件，不要改 `config/` |
| 全网断网且解析都是 `198.18.x.x` | fake-ip + 节点全挂 | 按第 6 节六步恢复，务必同时回退 AGH 上游 |
| AGH 日志无客户端 IP | DHCP 归属、客户端 DNS | 把客户端 DNS/网关指向旁路由（第 7 节） |
| dnsmasq 无监听 | `:53` 被 AGH 占用 | dnsmasq 保持在 `1745` |
| 改完脚本报语法错 | CRLF 行尾 | 去 `\r`，用 base64 推送 |
| 代理 localhost 报 407 | 未带 `authentication` | `-x http://<PROXY_USER>:<PROXY_PASS>@127.0.0.1:7893` |
| Clash API 401 | 缺 `Bearer ` 前缀 | `-H 'Authorization: Bearer <API_SECRET>'` |

### 常用命令速记

```sh
# 重启各组件
/etc/init.d/openclash restart
/etc/init.d/adguardhome restart
/etc/init.d/dnsmasq restart

# 查看规则集加载状态
curl -s -H 'Authorization: Bearer <API_SECRET>' http://127.0.0.1:9090/providers/rules

# 查策略组当前节点
curl -s -H 'Authorization: Bearer <API_SECRET>' \
  "http://127.0.0.1:9090/proxies/<URLENCODED_GROUP>"

# 备份关键配置
mkdir -p /tmp/backup_$(date +%Y%m%d)
cp -p /etc/AdGuardHome.yaml /etc/config/openclash /etc/config/dhcp /etc/config/network \
      /etc/openclash/custom/*.list /tmp/backup_$(date +%Y%m%d)/
```

---

## 12. 隐私处理说明

本文档公开前已做如下脱敏，可按此清单自查：

- [x] 所有局域网 IP（旁路由、主路由、NAS、管理终端）→ `<..._IP>` 占位符，示例取值使用不同网段
- [x] 所有口令、API Secret、代理认证凭据、SSH 私钥 → 完全移除或占位
- [x] 订阅链接、token、订阅配置文件名、机场/服务商名称 → `<SUB_URL>` / `<SUB_PROFILE>` / `<AIRPORT_ENTRY>`
- [x] 具体节点名称与入口域名、被封锁端口的数字组合 → `<NODE_NAME>` / `<AIRPORT_ENTRY>`
- [x] 远程控制软件的服务域名与真实连接 IP → `<REMOTE_DOMAIN>` / `<REMOTE_APP>`
- [x] 本机用户名、工作目录、NAS 型号、卷路径、镜像文件名中的私有字段 → `<USER>` / `<WORKDIR>` / `<NAS_VENDOR>`
- [x] 自建或订阅附带的私有 DoH 域名 → 仅保留阿里/腾讯公开 DoH 示例
- [x] 历史故障日志中的真实外网 IP 与设备标识 → 全部移除

> 为保持教程可复现，文中保留了**公开厂商/软件域名与通用命令**（如 `synopkg`、`synology.com`、`quickconnect.to`、`zerotier.com`、向日葵/Oray 等），以及 `192.168.1.x` 这类示例网段和公共 DNS 地址；这些均为公开信息，不涉及具体设备型号、序列号、账号、口令或私有路径。

> 如果你要在自己的环境中复用本文档，请把所有 `<占位符>` 替换为自己的值，并**重新生成** Clash API secret 与 root 密码，不要复用任何示例凭据。

---

*文档基于真实排障与部署过程整理，覆盖 OpenWrt x86_64 旁路由 + AdGuard Home + OpenClash/Mihomo Meta 的完整实践。*
