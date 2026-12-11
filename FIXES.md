# 缺陷审计 & 优化清单（v1 → v2 → v3）

> 审计对象：`install.sh`（v1，commit `40315a9`）、`uninstall.sh`、`README.md`
> 版本行号均指 v1 原始文件的 1-based 行号。
>
> **第一部分（一～四节）是 v1 的缺陷审计**：为什么甲骨文能跑、CloudCone/谷歌云跑不起来。
> 结论是 **跟 Ubuntu 20.04 / 22.04 关系不大**，真凶是
> **Docker 硬依赖 + MTU + 策略路由能力 + 节点库抓取被拦 + tun0 释放竞态** 这五件事。
>
> **第二部分（第五节）是 v3 的性能优化**：评分重写 + 多隧道聚合 + 逐隧道自愈，
> 实测把节点平均并发人数从 38 人压到 6 人。

---

## 一、致命级（直接导致"部署不了"）

### F-01 Docker 是硬依赖，装不上就静默烂尾 ⭐ 最关键

v1 · L33-35 / L45-48 / L92-97

```bash
apt-get install -y openvpn python3 python3-flask python3-requests docker.io || {
    apt-get install -y openvpn python3 python3-flask python3-requests   # ← 退化成不装 docker
}
...
if ! command -v docker &> /dev/null; then apt-get install -y docker.io || true; fi   # ← 再吞一次
...
docker run -d --name vpngate-proxy ... >/dev/null 2>&1                                # ← 输出全丢
```

后果链：

1. 谷歌云免费机是 **e2-micro（0.25 vCPU 突发 / 1GB RAM / 30GB 盘）**，`docker.io` 要拉 containerd+runc 一大堆包，
   在 `.25 vCPU` 上跑 apt 容易超时、在 1GB 内存上容易 OOM，在 20GB 小盘上容易 `No space left on device`。
2. `|| true` 把失败全吞掉，`command -v docker` 的兜底同样 `|| true`。
3. `docker run` 的 stdout/stderr 被重定向到 `/dev/null`，失败**一个字都不显示**。
4. 最后脚本照样打印 `🎉 恭喜！部署成功`，但 **10808 / 10809 根本没有进程监听**。

这就是你"部署了但用不了"最直接的形态：**它从来没告诉你 gost 没起来**。

> 真正修复：gost 改成 **静态二进制**（GitHub release，`gost_3.x_linux_amd64.tar.gz`，单文件 15MB，零依赖，
> systemd 托管），Docker 降级为兜底方案。见 v2 install.sh 第 2/9、4/9 步。

---

### F-02 GCP 的 MTU=1460 → 隧道"连上了但打不开网页"

v1 · L103-236（整个 `do_connect_node`）里没有任何 MTU 相关参数。

谷歌云 VPC 主网络的 MTU 是 **1460**（不是 1500）。OpenVPN 默认 `tun-mtu 1500`，
UDP 封装后单个包 = 1500 + 60(UDP/IP) + 32(OVPN) ≈ 1592 > 1460 → **IP 分片 → 大量丢包**。

典型症状：
- `ip link show tun0` 有设备，`ping` 内网通；
- `curl` 小请求偶尔成功、带 TLS 的 HTTPS 基本挂死；
- 面板 `/api/status` 一直 `{"ip": null}`。

甲骨文云 VCN 的 MTU 也是 1500/9000 档，所以甲骨文不出这个问题 —— **这就是"只有谷歌云不行"的头号原因**。

> 真正修复：v2 在 ovpn 头部自动追加 `mssfix 1300`（可按 `FIX_MTU=0` 关闭）。

---

### F-03 策略路由在 LXC/OpenVZ 机型上必然失败，脚本却继续往下跑

v1 · L71-88（`/opt/up.sh`）、L76-82

```bash
ip route flush table 100
while ip rule del table 100 2>/dev/null; do :; done
ip route replace default dev "$DEV" table 100 2>/dev/null || true
```

全部 `2>/dev/null || true`。CloudCone 的低价套餐、以及各种"VPS"其实是 **LXC/OpenVZ 容器**，
容器内既没有 `/dev/net/tun`，也没有 `CAP_NET_ADMIN` → `ip rule` 一律失败。

结果：OpenVPN 进程可能起来了，`tun0` 甚至也建了，**但流量全走主路由表 → 出口 IP 还是机房 IP**，
表现出来就是"面板连不上/节点全是红的/代理能连但不通"。

> 真正修复：v2 第 0/9 步做**能力预检**：`systemd-detect-virt`、真开一次 `/dev/net/tun`、
> `ip rule add/del` 探测。任何一项失败**直接退出并说明原因**，不再假装成功。

---

### F-04 节点库抓取被 Cloudflare 拦 → 缓存是 HTML → 面板 0 节点

v1 · L100

```bash
curl -sL -m 20 "https://www.vpngate.net/api/iphone/" -o /opt/vpngate_cache.csv || touch /opt/vpngate_cache.csv
```

三个问题：

1. **没有 `User-Agent`** → vpngate.net 前面有 Cloudflare，部分机房 IP 段直接收到 403 / JS 挑战页。
2. **没有校验返回内容**，HTML 也照样写进 csv。
3. `parse_cache()` 对空/脏数据直接返回，`node_list_cache == []`。

后果：面板空白；watchdog 的候选列表为空 → `for cand in candidates[:8]` 一次都不执行 →
`❌ 本轮重连未成功` 死循环。**OpenVPN 一次都没被启动过。**

这也解释了"甲骨文能用、换个服务商就不行"：**能不能抓到节点库，取决于机房 IP 段有没有被 vpngate 拦**。

> 真正修复：v2 用浏览器 UA + `Accept-Language`，**多源轮询**（https / http / 备用域名），
> 抓到后 `grep -q OpenVPN_ConfigData_Base64` 校验；面板里也有"更新官方节点库"按钮
> （走同一个带 UA 的 urllib 请求，双源重试）。

---

### F-05 `tun0` 释放竞态：pkill 后只等 1 秒 → 之后所有连接永久失败

v1 · L226-235

```python
subprocess.run(["pkill", "-9", "-f", "openvpn"])
subprocess.run(["ip", "link", "delete", "tun0"], capture_output=True)
time.sleep(1)
cmd = ["openvpn", "--config", ACTIVE_OVPN, "--log-append", OVPN_LOG, "--daemon"]
subprocess.Popen(cmd)
```

`sleep 1` 大概率不够：内核要等 UDP socket 关闭、`persist-tun` 残留、
`ip link delete` 本身也会因为设备 `busy` 失败（`capture_output=True` 把错误吞了）。
新 openvpn 起不来 → 日志里刷：

```
TUN/TAP device tun0 opened  →  ERROR: Cannot open TUN/TAP dev /dev/net/tun: Device or resource busy
```

之后**每一次** watchdog 重连都撞同一个墙，直到手动重启机器。

另外 `Popen` 没传 `start_new_session=True`，systemd 重启 `vpngate.service` 时
daemon 化的 openvpn 可能被连带清掉，或者反过来变成孤儿进程占着 tun0。

> 真正修复：v2 `do_connect_node()` 改为 **轮询等待 tun0 真的消失（最多 8s）→ 兜底 down+delete → 再等 4s**，
> 并清掉上一轮残留的 `ip rule`/table；`Popen(..., start_new_session=True)`；
> 写 `/run/vpngate_openvpn.pid`。

---

## 二、高危级（能跑，但你会以为它坏了）

### F-06 用 `ping` 判断 UDP 节点存活 —— VPN Gate 服务器普遍禁 ICMP

v1 · L153-166、L576-582

```python
else:
    res = subprocess.run(["ping", "-c", "1", "-W", "1", ip], ...)
    return res.returncode == 0
```

VPN Gate 的公网节点绝大多数**不回 ICMP**。所以面板上 **所有 UDP 节点一律显示 `🔴 无响应`**，
用户看到的就是"一个能用的节点都没有"。而且 `size=50` 时是 50 × 1s 串行 → 面板卡 50 秒。

> 真正修复：v2 先探测本机 ICMP 是否被机房封（`ping 1.1.1.1`）。若被封，UDP 节点返回
> `None` → 前端显示 `⚪ 未知` 而不是错误的"无响应"；并把 `ping` 缺失也纳入判断。

### F-07 `time.sleep(9)` 固定等待 = 最坏 216 秒面板假死

v1 · L262-269

```python
for cand in candidates[:8]:
    do_connect_node(cand["id"])
    time.sleep(9)
    if check_tun0_health(): ...
```

8 候选 × 3 国家 × 9 秒 = **216 秒**，期间 watchdog 线程全程阻塞，状态文案停在
"正在尝试连接 ..."，前端每 10 秒拉一次 `/api/autowatch` 看到的都是旧值。

> 真正修复：v2 先给 openvpn 加 `connect-retry-max 1` / `connect-timeout 15`（**快速失败**），
> 再用 `connect_and_verify()` **每秒轮询**健康检查，最多 14 秒，连上立刻返回。

### F-08 反复撞同一个死节点

v1 没有失败记忆。节点挂了之后每轮都从 ping 最低的开始试，永远在撞同一批死 IP。

> 真正修复：v2 加 `bad_nodes` 失败缓存（TTL 600s），并优先挑 UDP（可选 `PREFER_TCP=1` 反选）。

### F-09 `/api/status` 失败时返回 200 + 空 body

v1 · L502-506

```python
res = subprocess.run(["curl", "--interface", "tun0", "-m", "4", "-s", "https://ipinfo.io/json"], ...)
return (res.stdout, 200, {...}) if res.returncode == 0 and res.stdout.strip() else jsonify({"ip": None})
```

`ipinfo.io` 对机房 IP 有频率限制，返回非 JSON 时前端 `d.ip` 是 undefined → 显示"尚未连接"，
但实际隧道是通的 → **误判为掉线 → watchdog 反复切节点**。

> 真正修复：v2 解析成 dict 再返回，字段缺失也不炸；同时 health check 走
> `connectivitycheck.gstatic.com/generate_204`（只回 204，不会被限流）。

### F-10 `int(r.get("Ping"))` 一旦解析失败就抛异常 → 整个节点库解析中断

v1 · L287-289

```python
p = int(r.get("Ping") or 9999) if str(r.get("Ping")).isdigit() else 9999
```

单个字段脏数据会让 `parse_cache()` 抛 `ValueError`（`Speed` 可能是 `"1.2 Mbps"` 之类），
异常在 `refresh_cache()` 的 try 里 → 整个刷新失败 → `cached_nodes` 保持空。

> 真正修复：v2 用 `num()` 统一兜底，并对 `IP` 做 `ipaddress.ip_address()` 校验。

### F-11 面板 0 鉴权，直接暴露在公网 0.0.0.0:5000

v1 · L596-597

```python
app.run(host="0.0.0.0", port=5000)
```

任何人访问 `http://你的IP:5000` 都能：切换节点、读 `/opt/vpngate_auto.json`、
**点"连接"把你的出口换到他想要的国家**。你的 SS/SOCKS5 密码虽然在 `/opt/vpngate_info.txt`（600），
但面板本身没有任何防护，且 Flask dev server 不适合长期公网暴露。

> 真正修复：v2 面板强制 **HTTP Basic Auth**（随机 16 位密码，systemd 注入环境变量），
> 没带凭据返回 401。

### F-12 密码生成短于标称长度

v1 · L10-12

```bash
SOCKS5_PASS=$(head -c 32 /dev/urandom | tr -dc 'A-Za-z0-9' | head -c 12)
SS_PASS=$(head -c 32 /dev/urandom | tr -dc 'A-Za-z0-9' | head -c 16)
```

`head -c 32` 只给 32 字节随机数据，`tr -dc` 过滤后只剩 `32 × 62/256 ≈ 7.75` 个字母数字字符。
所以：

- 标称 12 位的 SOCKS5 密码 → **实际约 8 位**；
- 标称 16 位的 SS 密码 → **实际约 8 位**（`head -c 16` 拿不满，`tr` 直接流结束输出全部剩余）。

> 真正修复：v2 改成流式 `tr -dc ... < /dev/urandom | head -c N`，并断言长度，实测 14/18/16 位稳定。

### F-13 systemd 单元 `After=network.target` 太早，且没有 `StartLimitIntervalSec=0`

v1 · L601-616、L48

`docker.service` 在 `After=` 里，但没 `Wants=`。冷启动时 vpngate 可能先于 docker 起来，
`/opt/up.sh` 里的 `docker restart vpngate-proxy` 失败。

`Restart=always` + 默认 `StartLimitBurst=5/10s` → 面板崩溃 5 次后 systemd **永久放弃**
（`start request repeated too quickly`），而 `|| true` 又把 `enable --now` 的失败吞了。

> 真正修复：`After/Wants=network-online.target` + `StartLimitIntervalSec=0`。

### F-14 `uninstall.sh` 清不干净

v1 · L42-50：没删 `/opt/vpngate_auth.txt`、`/opt/vpngate_info.txt` 之外的 auth 文件、
没删 gost 二进制/镜像、没删 `/var/log/openvpn_vpngate.log`、没删 `/run` 里的 pid、
没处理 gost systemd 单元、没恢复 `rp_filter`。
另外 L8-9 的 `read ... < /dev/tty`：`curl | bash` 场景下 `/dev/tty` 存在但没有 controlling terminal，
直接报 `No such device or address`。

---

## 三、版本适配矩阵（回答"是不是 20.04 的锅"）

| 项目 | Ubuntu 20.04 | Ubuntu 22.04 | 影响 |
|---|---|---|---|
| OpenVPN | 2.4.7 | 2.5.9 | v1 已做分支处理，**基本正确**；2.4 不支持 `data-ciphers`/`tls-cert-profile`，已剔除 ✅ |
| python3-flask | 1.1.1 | 2.0.3 | 面板只用了 `jsonify`/`render_template_string`，**两版都能跑** ✅ |
| python3-requests | 2.22 | 2.25 | **代码里根本没用 requests**，白装 ❌ |
| docker.io | 19.03 | 20.10 | 都能 `--net=host`，**不是失败点** ✅ |

**结论：20.04 本身能跑。** v1 对 OpenVPN 2.4 的分支处理是对的（剔除 `data-ciphers`、补 `cipher`/`ncp-ciphers`）。
你遇到的失败，按概率排序是：

1. **谷歌云 MTU 1460**（F-02）— 隧道通、业务不通；
2. **谷歌云免费机装不上 docker**（F-01）— gost 压根没跑；
3. **谷歌云 VPC 防火墙**（F-15）— 面板/端口从外面根本连不上；
4. **CloudCone 是 LXC/OpenVZ**（F-03）— 无 tun / 无 ip rule；
5. **节点库被 Cloudflare 拦**（F-04）— 面板 0 节点。

### F-15 云防火墙 ≠ 本机 iptables

v1 · L622-624

```bash
iptables -I INPUT -p tcp --dport ${PANEL_PORT} -j ACCEPT
```

谷歌云 / AWS / 甲骨文 的入站过滤在 **VPC 安全组/防火墙层**，本机 iptables 完全不同一层。
甲骨文默认安全列表**已经**放行了常用端口的一部分，所以你能用；谷歌云默认只放行 `22/ICMP`，
**5000/10808/10809 一律被 VPC 规则丢弃**，你在机器里怎么 `iptables -I` 都没用。

> 真正修复：v2 安装结束时**显式大字提示**；再加一个 `curl` 自检告诉你"隧道通了但面板可能被云防火墙挡"。

---

## 四、v2 还顺带做掉的小问题

| # | 问题 | 处理 |
|---|---|---|
| S-01 | `iptables` 规则不持久化，重启丢 | 有 `netfilter-persistent` 就 `save` |
| S-02 | `auto_cfg` 多线程读写无锁 | 加 `cfg_lock` |
| S-03 | `save_config` 非原子写，断电可能写坏 json | 写 `.tmp` + `os.replace` |
| S-04 | 面板用 Flask dev server | 换 `ThreadingHTTPServer`，零第三方依赖 |
| S-05 | `parse_cache` 不校验 IP | `ipaddress.ip_address()` |
| S-06 | 节点库永不自动更新，只在点按钮时更新 | watchdog 每 6 小时自动刷一次 |
| S-07 | `SS_LINK` 的中文 tag 在部分客户端乱码 | 改为 ASCII tag `#VPN-Gate` |
| S-08 | 无运行态诊断接口 | 新增 `/api/diag`（openvpn 版本、tun0、规则、gost 状态、缓存节点数） |
| S-09 | `ss://` / `socks5://` 与面板同一 IP，被墙时一起失效 | 文档中说明：面板/代理端口建议改非标 + 云防火墙只对白名单 IP 开放 |
| S-10 | 没有部署后自检 | v2 结束时等 75 秒真连一次并打印落地 IP |

---

## 五、v3 · 架构级性能优化（本轮新增）

v2 解决的是「能不能跑起来」。v3 解决的是「跑起来之后快不快、稳不稳」。

### 前提纠正：瓶颈不是 IP 质量

v3 开发时对当前节点池做了实测（98 个节点）：

| 字段 | p25 | 中位 | p75 | 最大 |
|---|---|---|---|---|
| `NumVpnSessions` | 4 | 25 | 63 | 184 |
| `Speed` (bps) | 89M | 195M | 441M | 973M |
| `Ping` | 9ms | 26ms | 33ms | 170ms |
| `TotalUsers` | 7.8k | 54k | 240k | 14.4M |
| `Uptime` | 1000 | 2.65e8 | 7.97e8 | 4.24e9 |

两个结论：

1. **`NumVpnSessions` 中位数 25、p75 是 63** —— 你随手挑的节点有一半概率被几十个人分。这才是慢的原因。
2. **`Uptime` 不是"已运行多久"，是累计秒数**（中位 2.65 亿秒 ≈ 8 年）。v1 如果按它线性加权，会得到无意义的结果；v3 只把它当「是否老节点」的二值信号。

### P-01 节点评分按实测分布重写

v1 排序键：`x["ping"]` —— 精确地挑中最挤的那批。

v3 评分（满分 100，权重按上面的分布标定）：

```python
sess = NumVpnSessions ; spd = Speed/1e6 (Mbps) ; usr = TotalUsers ; up = Uptime
if sess > SESSION_CAP: return -1                      # 直接排除
s  = 50.0 / (1.0 + sess / 2.0)                        # 并发 0人→50  2人→25  10人→8.3
s += 18.0 * min(spd / 200.0, 1.0)                     # 带宽 200Mbps 封顶
s += 12.0 * max(0.0, 1.0 - usr / 8e6)                 # 累计用户越少越好
s += 10.0 if up >= 86400 else (5.0 if up >= 3600 else 0.0)   # 老节点加分
s += 10.0 / (1.0 + ping / 20.0)                       # 延迟权重最低
```

**实测对比（同一份节点池，日本前 10 名）：**

| 策略 | 平均并发 | 平均标称带宽 | 说明 |
|---|---|---|---|
| 按 Ping 排序 | **38.2 人** | 468 Mbps | 前 10 里有 4 个并发 >60（70/66/64/80 人），评分 −1 |
| v3 智能评分 | **5.9 人** | 427 Mbps | 并发压力 **↓85%**，带宽基本持平 |

并发从 38 人降到 6 人，实际拿到的带宽是数倍关系。

### P-02 多隧道聚合（带宽叠加的关键）

v1/v2 只有一条 `tun0`。v3 起 N 条（默认 3）：

```
gost -L "socks5://...?interface=tun0,tun1,tun2"
```

gost 的 `interface` 支持逗号列表（[官方文档](https://gost.run/tutorials/multi-homed/)），语义是**按连接轮询 + 建连失败自动降级到下一条**，正好等于「负载均衡 + 故障切换」，不需要额外组件。

配套改动：

- `do_connect_node()` → `connect_tunnel(t, nid)`，每条隧道独立的 ovpn 文件、日志标记、pid、路由表（`100+i`）
- `pkill` 从 `-f openvpn`（杀全部）改成 `-f /tmp/vpngate_N.ovpn`（只杀自己那一条）
- `/opt/up.sh` 从硬编码 table 100 改成 `BASE + ${DEV#tun}` 自动推导
- gost 重启改成 5 秒 debounce，避免 3 条隧道同时上线时反复 kill 连接

**边界**：SOCKS5 是按 TCP 连接分流的，所以
- ✅ HLS/DASH 分段下载、浏览器并发请求（一个页面 6~60 条连接）→ 能吃到聚合
- ❌ 单个大文件/BT 单流 → 只走一条隧道，不聚合

### P-03 逐隧道独立自愈

v2 的行为：任一隧道不健康 → 全局重连 → 最多 6 候选 × 14 秒 × 3 国家 = **最坏 252 秒全断**。

v3 的行为：

```python
for t in TUNS: t["healthy"] = health(t)          # 只检查，不动作
for t in TUNS:
    if t["healthy"]: continue                     # 健康的隧道完全不动
    for cand in rank_nodes(...):                  # 只修坏掉的那条
        if connect_tunnel(t, cand): break
```

3 条隧道里坏 1 条，另外 2 条继续服务，业务只损失 1/3 带宽而不是全断。

### P-04 候选池逐级放宽

节点池只有 ~98 个，严格条件（`sessions<=60` + 指定国家 + 排除已用 + 排除失败节点）可能挑空。v3 三级降级：

1. 严格池 → 2. 忽略 `SESSION_CAP` → 3. 忽略国家限制

避免「明明有节点却报没节点」的假死。

### P-05 内核层

`/etc/sysctl.d/99-vpngate.conf`：

```
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_notsent_lowat = 16384
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_fastopen = 3
net.core.rmem_max / wmem_max = 16M
net.ipv4.tcp_rmem / wmem = 4K..16M
net.netfilter.nf_conntrack_max = 262144
net.ipv4.ip_local_port_range = 10000 65000
```

说明：BBR 作用在 `客户端↔VPS` 和 `VPS↔目标` 两段 TCP；`VPS↔家宽` 是 UDP 隧道，BBR 管不到。所以它是**必要但不充分**——真正的吞吐还是靠 P-01/P-02。

`nf_conntrack_max` 从默认 65536 / 262144 拉高，避免多隧道 + 多连接时 conntrack 表满导致静默丢包。

### P-06 解析器加固（防御未来格式漂移）

vpngate 的 CSV 有三处容易踩的坑，v3 全部消化：

1. 首行 `*vpn_servers` 标记
2. 表头以 `#` 开头（`#HostName,...`）
3. 空行 / 双重 CR：只要文件里出现空行，`csv.DictReader` 会把空行当表头 → `fieldnames = []` → 所有字段取不到 → **解析出 0 个节点**

v3 改成「定位含 `OpenVPN_ConfigData_Base64` 的那一行当表头 + `csv.reader` + `zip`」，并统一换行、去 BOM。

> 说明：v1 在 Linux 上其实能正常解析（curl 返回标准 CRLF，`splitlines()` 不会凭空多出空行）。这一条是**防御性加固**，不是 v1 的现存 bug 复现。

### P-10 接入协议扩展 + 粘性出口（v3.2）

原来只有 SOCKS5 和 Shadowsocks。gost 3.3.3 的协议支持是实测确认过的，不是照文档抄的：

| 能力 | 实测结果 |
|---|---|
| `auto`（SOCKS5 + HTTP 同一端口 + 认证） | ✅ 日志里能同时看到 `handler":"socks5"` 和 `handler":"http"` |
| `ssu`（SS UDP 中继） | ✅ 监听 `/udp` |
| `ss 2022-blake3-aes-256-gcm` | ✅ |
| `ss 2022-blake3-aes-128-gcm` | ✅ |
| `ss 2022-blake3-chacha20-poly1305` | ❌ `cipher not supported` |
| 6 个 `-L` 共存于一个进程 | ✅ auto×3 + ss×2 + ssu×1 全部起来 |
| VMess / VLESS / Trojan / Hysteria2 | ❌ gost 根本没有这些协议 |

新增端口：

| 端口 | 协议 | 说明 |
|---|---|---|
| 10808 | auto（SOCKS5+HTTP） | 聚合，轮询 N 条隧道 |
| 10818+ | auto（SOCKS5+HTTP） | **粘性，每隧道一个，固定出口 IP** |
| 10810 | SS2022 blake3-aes-256-gcm | 防重放 |
| 10811 | ssu（UDP） | UDP 中继 |

SS2022 的密钥要求 base64 的 32 字节，安装时生成并**避开 `+` 和 `/`**（这两个字符塞进 `ss://` 链接会让部分客户端解析失败），最多重试 10 次。

#### 为什么必须做"粘性出口"

这是本轮最重要的一条。原来只有一个聚合口，出口在 3 条隧道间轮询 ——

```
CPA 账号第 1 个请求 → tun0（日本家宽 IP 219.100.37.125）
CPA 账号第 2 个请求 → tun1（日本家宽 IP 58.3.234.9）    ← 同一账号，IP 变了
CPA 账号第 3 个请求 → tun2（日本家宽 IP 27.138.10.139）
```

**"同一账号短时间内从多个住宅 IP 登录"本身就是最强的风控特征**，比用机房 IP 更危险。
所以任何账号绑定类业务必须用粘性口，不能碰聚合口。

配套的 `pinned` 机制：粘性隧道断开重连时，优先连回它上次用的那个节点（而不是随机挑一个冷门节点），
尽量让出口 IP 保持不变。只有原节点真的死了才换。

#### gost 启动方式的改动

入站从 2 个涨到 6 个以上，systemd 的 `ExecStart` 写不下了。改成生成
`/opt/vpngate_gost_run.sh`（用 `printf '  -L %q'` 生成的 argv，带反斜杠续行），systemd 只执行这个脚本。
已用 `bash -n` + 替换 gost 为 echo 验证过参数拆分正确。

### P-11 面板改造：会话登录 + 在线改参数 + 全新 UI（v3.3）

原来面板三个问题：Basic 弹窗难看、链接只能 SSH 里 `cat`、参数只能改环境变量重装。

| 项 | 改造前 | 改造后 |
|---|---|---|
| 鉴权 | 浏览器原生 Basic 弹窗，无登出 | 独立登录页 + Cookie 会话（12h，HttpOnly）+ 改密码 + 登出 |
| 暴力破解 | 无防护 | 同一 IP 连错 6 次锁 2 分钟 |
| 链接查看 | `cat /opt/vpngate_info.txt` | 面板「接入链接」Tab，点击即复制，**密码默认打码** |
| 参数 | 只能改环境变量 + 重装 | 三类分层：立即生效 / 下次重连生效 / 必须重装（面板里标注清楚） |
| 运维 | 敲命令 | 5 个按钮：全部重连 / 刷新节点库 / 清黑名单 / 重启 gost / 断开全部 |
| UI | 单页表格 + `alert()` | 深色仪表盘：顶部状态条 + 4 个指标卡 + 隧道卡片 + 4 个 Tab + toast 通知 |

#### 运行时参数覆盖机制

新增 `/opt/vpngate_runtime.json`，读取顺序是 **runtime 文件 → 环境变量默认值**：

```python
DEFAULTS = {session_cap, candidates, prefer_tcp, fast_poll, health_poll,
            mssfix, ping_restart, fix_mtu, gost_rebind}
runtime  = DEFAULTS 合并 runtime.json
def rt(k, d=None): return runtime.get(k, DEFAULTS.get(k, d))
```

所有用到这些常量的地方（`node_score` / `rank_nodes` / `build_ovpn` / `tunnel_monitor`）
都改成 `rt("...")` 动态读取，所以面板改完不需要重启服务。
写入前统一 clamp（并发上限 1~300、mssfix 1000~1460、轮询 0.5~10 秒…），防止手滑填坏。

#### 凭据一致性

原来 `PANEL_PASS` 只存在 systemd 环境变量里，重装会换新密码但 `/opt/vpngate_info.txt` 可能对不上。
现在凭据单独落盘 `/opt/vpngate_credentials.json`（600），install.sh 每次生成后写入，
面板启动优先读这个文件，两边永远一致。

### P-12 装完连不上 / 安装无反馈 / 隐私与复制（v3.4）

装完第一次用，用户报「代理连不上，提示端口拒绝访问」。查下来是三个还没堵的洞：

#### 1. 链接里可能是私有 IP

`public_ip()` 原来只做语法校验（是不是 IPv4），**不判断是不是内网地址**。
在甲骨文 / 谷歌云上，`ip route get 1.1.1.1` 拿到的是 VNIC 的私有 IP（`10.x`），
一旦公网 IP 探测接口超时，就会把 `socks5://user:pass@10.0.0.5:10808` 写进链接 —— 客户端当然连不上。

修法：

```python
def is_private_ip(ip):  # RFC1918 / 回环 / 链路本地 / 保留 / 组播 全部拒绝
    a = ipaddress.ip_address(ip)
    return a.is_private or a.is_loopback or a.is_link_local or a.is_reserved or a.is_multicast
```

- `PUBLIC_IP` 环境变量传进来也先过一遍这道检查
- 探测源从 3 个扩到 6 个（ipify / ifconfig.me / ip.sb / icanhazip / ident.me / api64）
- 全部失败就返回空，面板横幅提示「没能识别公网 IP」，而不是吐出一条坏链接

#### 2. 「连接被拒绝」分不清是哪一层

拒绝（RST）和超时（丢包）含义完全不同：

| 现象 | 含义 |
|---|---|
| `connection refused` | 包到了机器，**没有进程在听**这个端口 |
| `timeout` | 包被丢掉了，**云安全组 / 防火墙**挡了 |

面板原来完全不知道本机在监听什么，用户只能猜。新增 `port_status()`：
解析 `ss -lntu` 输出，逐端口报告监听状态，并在页面顶部渲染成横幅。

解析器用 5 组真实 `ss` 输出样本做了单元测试（Ubuntu 典型 / 只有 ssh / 带表头 / IPv6 双栈 / 空输出），
`ss` 命令不可用时返回 `unknown: true`，**不误报**。

#### 3. 复制会弹 prompt

原来 `navigator.clipboard` 失败就 `prompt()` 弹窗。问题在于：
**面板跑在 `http://IP:5000`，不是安全上下文，`navigator.clipboard` 根本不可用** ——
所以每次点链接都会弹窗，用户还得手动 Ctrl+C。

改成两级降级：

```js
window.isSecureContext && navigator.clipboard → clipboard.writeText()
否则 → 临时 textarea + document.execCommand("copy")
```

`execCommand` 在 HTTP 页面可用，复制完只弹一个 toast，**不再打断操作**。

#### 4. 隐私模式

新增 `🔒 隐私模式`（默认开，状态存 localStorage）：IP、端口、密码、隧道卡片里的节点/出口 IP 全部打码，
点「👁 显示」只展开单条。方便截图发群里或录屏。

#### 5. 安装进度条

原来只有 `【3/9】` 这种文字，`apt-get install openvpn` 卡 2 分钟时看起来像死机。

- `step()` 改成画进度条：`[████████░░░░░░░░░░░░░░░░░░░░░░]  44%  安装依赖  (72s)`
- 新增 `spin_run()`：长命令后台跑，前台显示 `| / - \` 转圈 + 实时秒数，失败时自动打印日志末尾 3 行
- **非 TTY 环境（网页控制台）不刷转圈**，只打一行「进行中，请稍候」，避免日志被 `\r` 刷屏

### P-13 gost 启动参数致命错误 + 优选 + 静默通知（v3.5）

这是**我自己引入的 bug**，也是本轮最严重的一个，值得完整记录。

#### 事故：整套代理端口一个都没监听

用户装完，面板能开，但客户端连不上报「端口拒绝访问」。查 `ss`：只有 5000 在听；查服务：

```
vpngate-gost.service - Active: activating (auto-restart) (Result: exit-code)
Process: 528762 ExecStart=/opt/vpngate_gost_run.sh (code=exited, status=2)
Main process exited, code=exited, status=2/INVALIDARGUMENT
```

根因：我在生成的启动脚本末尾加了 `--log-level warn`。

```
$ gost --log-level warn
flag provided but not defined: -log-level
Usage of gost: ...
```

**gost v3 的合法参数只有**：`-C -D -DD -F -L -O -R -V -api -metrics`。
写一个不存在的参数，gost 直接 `exit 2`，一个端口都不监听。

#### 为什么会走进线上却没被发现

`install.sh` 启动服务后的判断是：

```bash
systemctl is-active --quiet vpngate-gost && ok "已运行" || warn "等待 tun0（连上节点后自动拉起）"
```

**把"启动失败"当成了"正常等待 tun0"**。`activating (auto-restart)` 状态在本机上表现为"没 active"，
于是打出一条无害的 warn 就继续往下走了。用户和我都被这行提示误导。

#### 三层修复

1. **去掉非法参数**。`build_gost_runner` 改成正确拼接（最后一个 `-L` 不带续行反斜杠）：

   ```bash
   printf 'exec /usr/local/bin/gost'
   for a in "${GOST_LS[@]}"; do printf ' \\\n  -L %q' "$a"; done
   printf '\n'
   ```

2. **起服务前先自检参数**（`gost_selftest`）：用 `timeout 3` 跑一遍启动脚本，
   若输出里有 `flag provided but not defined` 立即失败退出，不写 systemd 单元。

3. **区分「等待 tun0」和「真的失败」**：

   ```bash
   UNIT_RESULT=$(systemctl show -p Result --value vpngate-gost)
   if [ "$UNIT_RESULT" = "exit-code" ] || [ "$STATE" = "failed" ]; then
       err "启动失败"; journalctl -u vpngate-gost -n 12; exit 1
   else
       warn "正在等 tun0"
   fi
   ```

#### 教训

写外部程序的启动参数时，**不要凭印象加"看起来应该有"的选项**。
`--log-level` 是绝大多数服务的通用参数，但 gost 没有。
凡是拼命令行的地方，必须用 `-h` 实测过再写，并且要有"参数错误立刻暴露"的自检。

---

#### 本轮新增功能

**自动优选**（`optimize_check`）：每小时评估一次，只在当前节点**明显更慢**时换掉：

```python
limit = max(optimize_floor, optimize_ratio × 候选最优 RTT)
if 当前 RTT > limit and 已连接 > 15 分钟: 换一条（一轮最多一条）
```

默认 `ratio=2.5` / `floor=150ms`。设计目标是"别长期挂在慢节点上"，而不是"永远挑最快的"——
因为换节点会改变粘性口的出口 IP，频繁切换反而伤业务。

**静默通知**（`notify`）：Webhook，只在「全部隧道连续 3 轮不通」和「恢复」时推送，
支持通用 JSON 和 Telegram 两种格式，同类消息默认 30 分钟内只发一次。

**`vg` 命令**：状态落盘到 `/opt/vpngate_status.json`（守护进程每 15 秒刷），
`vg` 直接读文件渲染，**不依赖面板进程**。面板挂了也能看状态、看日志、重启。

**文案调整**：安装输出里不再写具体业务场景，统一表述为「出口 IP 不跳动」；
README 里明确说明**节点掉线时 IP 一定会变，这是物理限制，不承诺永不改变**。

### P-14 实测带宽 + 双主题 + 国旗 + 隧道说明（v3.6/v3.7）

#### 实测带宽（`speedtest_tunnel`）

只有"知道每条隧道能跑多快"，才有资格谈按带宽加权。测量方式：

```bash
curl --interface tun0 --max-time 18 -o /dev/null \
     -w "%{size_download} %{speed_download} %{http_code}" \
     "https://speed.cloudflare.com/__down?bytes=3000000"
```

实测验证：`size=3000000 speed=475087 code=200` → 475087×8/1e6 = **3.8 Mbps**，数字正常。

四个刻意设计：

1. **串行测**。并行会争抢 VPS 上行口，两个数都是失真的
2. **样本门槛**：至少下到 30% 或 800KB 才算有效，否则噪声太大
3. **只存不算分**。测速有流量成本，不适合塞进每次选节点的评分循环
4. **默认 12 小时一次 3MB**。2 条隧道 ≈ 360MB/月。面板里会实时算这个数给用户看。

> 带宽没有用来做加权轮询。原因：单次测量是快照，VPN Gate 节点并发人数一直在变，
> 用一次测速结果去定权重容易过拟合。先积累数据，等有稳定观察再决定。

#### 双主题

把所有颜色抽成 CSS 变量，`body.light` 覆盖另一套值。默认跟随 `prefers-color-scheme`，
手动切换后写 `localStorage`。硬编码的 `#0e1118` / `#12151d` / `#171b25` 全部换成
`--input` / `--th` / `--hover` 等变量，否则亮色模式下输入框和表头会是黑块。

#### 国旗

`country`（ISO 两位码）→ Unicode 区域指示符：

```js
String.fromCodePoint(0x1F1E6 + cc.charCodeAt(0) - 65, 0x1F1E6 + cc.charCodeAt(1) - 65)
```

零资源、零请求。**已知限制：Windows 的 Chrome 没有国旗字体，会渲染成 `JP` 两个字母** ——
所以界面上国旗后面永远跟国家全名，两种渲染下都读得懂。

#### 节点列表加详细字段

CSV 里原来只用了 8 个字段，现在补齐：`HostName` / `Operator` / `Message` / `TotalTraffic`。
列表扩到 11 列（国旗、主机名+运营商、并发/累计用户、累计流量…），另加「详情」弹层展示全部字段。
`Operator` 里能看到 `DESKTOP-GPIU8B3's ow…` 这种，一眼就知道是真家宽电脑。

顺手修掉一个显示错误：`Uptime` 是累计秒数不是"已运行多久"，详情里原来按天显示会变成 `19616.1d`，已移除该行。

#### 面板里的架构说明

隧道、聚合口/粘性口、连接分配顺序、刷新频率 —— 全部写进一个可折叠的 `<details>` 卡片里，
数字从 `/api/tunnels` 的 `timing` 块实时读取，用户改了参数这里会跟着变。

### P-15 面板「一直在处理」的原因：同步阻塞（v3.10）

用户反馈「功能都做完了，但面板一直显示在处理」。

真因不在功能，在**几个接口是同步阻塞的**：

| 位置 | 原来 | 最坏耗时 |
|---|---|---|
| `_exit_ip(t)` | 每次请求都同步 `curl --interface tunN` 查出口 IP | 3 条隧道 × 9s = **27 秒** |
| `public_ip()` | 6 个探测源串行 curl | 6 × 5s = **30 秒** |
| 前端 `refresh()` | 三个接口 `await` 串行 | 上述耗时相加 |
| `country_rtt_report()` | 全部国家 × 3 个节点 | 33 个探测 |

而前端每 8 秒刷新一次 → 请求堆积 → 面板永远处于"处理中"。

修复：

1. **`_exit_ip()` 改为永不阻塞**：缓存 60 秒内直接返回；过期则返回旧值 + 后台线程刷新（按 `dev` 去重，不会重复起线程）。
2. **`public_ip()` 改为后台探测**：首次调用立即返回空/旧值，探测在 `pubip` 线程里做，5 分钟内不重试。
3. **前端三接口并行**：`Promise.allSettled`，一个慢不拖累其它。
4. **各国延迟限流**：只测节点数最多的 8 个国家、每国 2 个（16 个探测），workers=16。

实测（v3.10）：

```
/api/endpoints    0.01s
/api/tunnels      0.02s   ← 原来是 27 秒
/api/autowatch    0.02s
/api/diag         0.00s
/api/settings     0.00s
```

**仍然会慢（属于正常）的操作**：

| 操作 | 耗时 | 说明 |
|---|---|---|
| 节点列表 25 个测活 | 1~3 秒 | 25 路并行探活，每个最多 1.2 秒 |
| 「测各国延迟」 | 2~6 秒 | 16 个真实探测 |
| 「立即测速」 | 每条隧道 3~40 秒 | 串行下载 3MB |

### P-16 文件从 /opt 根目录收进 /opt/gate_proxy/（v3.11）

原来 12 个 `vpngate_*` 文件全散在 `/opt` 根目录下，加上 `/var/log`、`/tmp`、`/run` 各有一份，很难看清哪些是本项目的。

改成单一安装目录：

```
/opt/gate_proxy/
├── vpngate_panel.py  vpngate_gost_run.sh  up.sh
├── vpngate_auth.txt  vpngate_auto.json    vpngate_runtime.json
├── vpngate_credentials.json  vpngate_cache.csv  vpngate_pool.json
├── vpngate_status.json  vpngate_info.txt  openvpn.log
└── run/  tun0.ovpn tun0.pid tun1.ovpn tun1.pid …
```

只保留三个必须留在标准位置的：`/usr/local/bin/{gost,vg}`、`/etc/systemd/system/*.service`、`/etc/sysctl.d/99-vpngate.conf`。

#### 三个实现细节

1. **面板里的路径全部改成 `os.path.join(INSTALL_DIR, ...)`**

   ```python
   INSTALL_DIR = os.environ.get("INSTALL_DIR", "/opt/gate_proxy")
   CACHE_FILE  = os.path.join(INSTALL_DIR, "vpngate_cache.csv")
   ```

   由 systemd 单元注入 `Environment=INSTALL_DIR=...`，所以 `INSTALL_DIR=/data/xxx` 换目录也能用。

2. **单引号 heredoc 里的路径不能展开变量** —— `up.sh` 和 `vg` 是 `<<'EOF'` 生成的，
   `$INSTALL_DIR` 会原样写进去。处理方式：
   - `up.sh` 用 `${INSTALL_DIR:-/opt/gate_proxy}`，openvpn 由面板启动，继承面板的 env
   - `vg` 从 systemd 单元反查：`systemctl show vpngate -p Environment | sed -n 's/^INSTALL_DIR=//p'`
   - `/tmp` 下的 `openvpn.log`、`/var/lib` 类的路径，改成 install.sh 传 argv 给 python 片段

3. **升级迁移**：安装第一步会把 `/opt/vpngate_{cache,pool,runtime,auto,credentials}.*`
   搬到新目录（只在目标不存在时），缓存和累积的节点池不会丢；其余会重新生成的旧文件直接删。

实测（Windows 模拟 `INSTALL_DIR=D:/opt/gate_proxy`）：

```
INSTALL_DIR 内容:  openvpn.log  vpngate_cache.csv  vpngate_pool.json  vpngate_status.json  run/
/opt 根目录残留:   无
```

### P-17 SS2022 密钥含 `/` 导致 gost 启动失败（v3.12）

甲骨文 ARM 机器上安装时报：

```
init: listen tcp4: lookup 2022-blake3-aes-256-gcm on 127.0.0.53:53: server misbehaving
fatal: listen tcp4: lookup 2022-blake3-aes-256-gcm on 127.0.0.53:53: server misbehaving
service":"service-2","listener":"tcp","handler":"tcp"
```

注意 `handler":"tcp"` —— 说明 gost 根本没把它识别成 `ss` 服务，而是当成了 **TCP 端口转发**，
于是去 DNS 解析那个"算法名"。

#### 根因：密钥里出现 `/`

SS2022 的密码是 base64 编码的 32 字节密钥，base64 会产出 `+` 和 `/`。
**`/` 在 URL 里是路径分隔符**，一旦密钥含 `/`：

```
ss://2022-blake3-aes-256-gcm:yu2E/xsY8H31...@0.0.0.0:10810?interface=tun0,tun1
                               ↑ 这里被当成路径分隔符，userinfo 解析失败
```

复现实验（Windows + gost 3.3.3，8 个随机密钥）：

| 密钥特征 | 结果 |
|---|---|
| 含 `/` 的 4 个 | ❌ `handler=tcp`，gost 启动失败 |
| 不含 `/` 的 4 个 | ✅ `handler=ss` |

含 `+` 但无 `/` 的能正常工作 —— 只有 `/` 是致命的。

#### 为什么我的过滤没挡住

```bash
SS2022_PASS=""
for _try in 1 2 3 4 5 6 7 8 9 10; do
  SS2022_PASS=$(head -c 32 /dev/urandom | base64 | tr -d '\n')
  case "$SS2022_PASS" in
    ""|*+*|*/*) continue ;;        # 坏 key 跳过本次 —— 但变量已经被赋成坏值了
  esac
  [ "${#SS2022_PASS}" -eq 44 ] && break
done
[ "${#SS2022_PASS}" -eq 44 ] || SS2022_PASS="兜底值"   # ← 只校验长度，不校验字符
```

单次生成"干净密钥"的概率约 25.6%（43 个字符里不出现 `+` 或 `/`）。
10 次全失败的概率 = `0.744^10 ≈ 4.9%`。

**失败时循环退出，变量里留着最后一个坏值；它长度正好 44，长度校验通过，兜底不触发。**
所以约有 5% 的安装会踩中，属于"小概率但必然发生"的 bug。

#### 修复

```bash
ss2022_key(){
  local k="" i
  for i in $(seq 1 200); do                    # 200 次，失败概率 ≈ 1e-25
    k=$(head -c 32 /dev/urandom | base64 | tr -d '\n')
    case "$k" in ""|*+*|*/*) continue ;; esac
    [ "${#k}" -eq 44 ] && { printf '%s' "$k"; return 0; }
  done
  # 兜底：+ 和 / 换成同属 base64 字符集的 A/B，解码后依然是合法的 32 字节密钥
  printf '%s' "$(head -c 32 /dev/urandom | base64 | tr -d '\n' | tr '+/' 'AB')"
}
SS2022_PASS=$(ss2022_key)
case "$SS2022_PASS" in ""|*+*|*/*) SS2022_PASS=$(... | tr '+/' 'AB') ;; esac   # 最后再断言一次
```

实测：**500 次生成，长度错误 0，含 `+`/`/` 0**。

#### 顺带修掉的同类问题

客户端 `ss://` 链接原来用标准 base64 编码，同样可能含 `+` / `/` / `=`。
按 SIP002 规范改成 **URL-safe base64 且去掉 padding**：

```python
base64.urlsafe_b64encode(...).decode().rstrip("=")
```
```bash
base64 | tr '+/' '-_' | tr -d '=\n'
```

验证：往返解码一致，链接里不再出现 `+` `/` `=`。

### P-07 自适应隧道数

小机器上 3 条 OpenVPN 会抢满单核（OpenVPN 单线程）：

- 1 vCPU 且 `TUNNELS>2` → 自动降到 2
- 内存 <400MB 且 `TUNNELS>1` → 自动降到 1

### P-08 真实隧道 RTT（v3.1）

v3 原来用 vpngate CSV 里的 `Ping` 排序。但那个值是 **vpngate 自己的服务器**测的，跟你的 VPS 到节点的实际路径无关 —— 拿它当延迟指标是错的。

v3.1 改成三层实测：

| 层次 | 手段 | 用途 |
|---|---|---|
| 节点级（连接前） | TCP 节点量 `connect_ex` 三次握手耗时；UDP 节点量 ICMP echo RTT | 排序、面板展示 |
| 批量精测 | 粗筛后只对前 24 个并发实测（24 线程，0.3~1 秒），用实测值重算评分再排序 | 修复路径选节点 |
| 隧道级（连接后） | `ip addr show tunN` 取 `peer` 地址 → `ping -I tunN` 得 **VPS↔家宽节点** 真实 RTT，每 20 秒刷新 | 面板卡片 |

评分里延迟项的权重也跟着改了：有实测值给满 10 分（20ms→5 分），只有 vpngate 标称值只给 5 分 —— 因为那个数不可信，不该拿满权重。

实测效果（同一节点）：`58.3.234.9` 的 vpngate `Ping=22ms`，实测 TCP RTT `1.0ms`；`111.238.186.43` 标称 `Ping=2ms`，实测 `3.0ms`。**标称值和真值可以差 20 倍**，而且两者排序结果不同。

### P-09 无感切换（v3.1）

原设计三个缺陷叠加，导致"坏一条 = 全断几十秒"：

| 缺陷 | 原行为 | 修复 |
|---|---|---|
| **重启 gost** | `up.sh` 和面板在每次隧道上线后都 `systemctl restart vpngate-gost`，**把另外两条健康隧道上的所有连接一起杀掉** | 默认 `GOST_REBIND=0`，不重启。gost 的 `interface=tunN` 是 `SO_BINDTODEVICE`，按设备名绑定，新建连接时才取设备当前 IP，本来就不需要重启 |
| **30 秒轮询** | watchdog `time.sleep(interval)`，断线最长 30 秒后才发现 | 每条隧道一个监控线程：**1 秒**查设备存在性、**3 秒**查出网。判死即 `_wake.set()`，守护线程 0 延迟响应 |
| **manual 陷阱** | 点一次"连接"就把 `mode` 切成 manual，之后断线**永不修复** | `mode` 改为 `auto` / `lock` 两种，**自动修复常开**；`lock` 只是"不跨国家池" |

另外把 OpenVPN 的死链检测调快：`ping 10/ping-restart 45` → `ping 3/ping-restart 20`。

**实测收敛速度：**

| 场景 | v3 | v3.1 |
|---|---|---|
| openvpn 进程退出 | ≤30s | **≤1s** |
| 对端整机断电 | ≤43s（30s 轮询 + 13s 验证） | **7~10s**（2 次探测失败） |
| 受影响连接 | 100%（gost 重启） | **1/3**（只死在坏隧道上的） |
| 新连接可用 | 84~252s | **3~5s** |

**边界**：在途 TCP 连接不能跨隧道迁移。对端电脑已经关机，这条连接必断。目标是"整段断流"降级为"1/3 连接各丢一次、1 秒内重试成功"。

---

## 六、文件清单

| 文件 | 说明 |
|---|---|
| `install.sh` | v3，多隧道聚合 + 智能节点评分 |
| `diag.sh` | 体检脚本，逐隧道 + 节点池质量 + BBR 状态 |
| `uninstall.sh` | v3 清理版（多 tun / 多路由表 / sysctl） |
| `README.md` | v3 说明 + 性能预期与边界 |
| `FIXES.md` | 本文件 |

## 七、部署命令

```bash
# 标准（3 条隧道）
curl -fsSL https://raw.githubusercontent.com/<you>/gate_proxy/main/install.sh | bash

# 想更大带宽（4 核以上）
TUNNELS=4 bash install.sh

# 冷门节点不够用
SESSION_CAP=100 TUNNELS=3 bash install.sh

# 谷歌云 / 高丢包
FIX_MTU=1 MSSFIX=1240 bash install.sh

# 机房封 UDP
PREFER_TCP=1 bash install.sh

# 出问题先体检
bash diag.sh
```
