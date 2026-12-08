# day47 · 负载均衡三算法 + HTTPS 证书链 + cron 五层漏斗 + 日志限流（2026-11-04 ~ 11-17 · 云 110.40.150.246）

> 对应手册 `openEuler命令解读与类比.md` **§五十六 ~ §六十一**。
> 这段时间两条主线：**Nginx 从"能反代"走到"能扛能加密能限流"**，和 **cron 那条"配了却不跑"的案子——从假前提查到真账本**。
> 环境迁移：本轮从本地 128 + 254 双机搬到**腾讯云轻量单机**（OpenCloudOS 9.6 / nginx 1.29.8），理由和代价见第一节。

---

## 一、负载均衡三算法与 worker 计数实证（§五十六）

### 1.1 结论总表

| # | 测什么 | 配置 | 实测 | 结论 |
|---|---|---|---|---|
| 1 | 基线轮询（80 次） | 默认 `round-robin`，2 worker | **40 : 40** | 大样本下精确对半 |
| 2 | 加权轮询（80 次） | `weight=3` / `weight=1` | **60 : 20** | 精确 3:1，**刚性分配不是概率** |
| 3 | 加权顺序（12 次） | 同上 | `A A B A` 循环三遍 | **平滑加权轮询** |
| 4 | 源地址哈希（10 次） | `ip_hash;` | **10 : 0** | 单源 IP 全钉一台 |
| 5 | worker 对照（20 次） | **2 worker** | **11:9 / 9:11** | 两本账各走各的 |
| 6 | worker 对照（20 次） | **1 worker** | **10:10 / 10:10** | ✅ per-worker 计数器 |

第 5、6 行是本节核心——同一台机器、同一份配置、只改 `worker_processes` 一个数，现象消失。

### 1.2 迁移丢了什么

```bash
hostname; grep PRETTY_NAME /etc/os-release; nproc
# VM-4-2-opencloudos
# PRETTY_NAME="OpenCloudOS 9.6"
# 2
```

| 能力 | 云上 | 说明 |
|---|---|---|
| 轮询 / 加权 / 哈希 / 反代 / 502 / 504 | ✅ 全都能做 | nginx 层行为跟机器无关 |
| **SELinux `http_port_t`** | ❌ 丢了 | 云镜像 `getenforce` = `Disabled` |
| **logrotate + cron 触发器链** | ⚠️ 结构不同 | OpenCloudOS 的 cron 布局跟 openEuler 不一样 |

> **一句话：Linux 层的坑（SELinux、cron）留本地；nginx 层的行为搬云上。换环境做实验，先问"哪一层的行为会跟着变"。**

**坑：`ping` 通 ≠ `ssh` 通。**

```bash
ssh -o ConnectTimeout=12 root@110.40.150.246 hostname
# port 22: Connection timed out
for p in 2222 822 2200 10022; do ... done
# port 10022 OPEN
```

ICMP 走另一条路，**端口关了 ping 照样回**。

### 1.3 最小后端：Python 而不是 Docker

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
class H(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"
    def do_GET(self):
        body = "backend=%s\nx-real-ip=%s\nxff=%s\n" % (
            NAME, self.headers.get("X-Real-IP",""), self.headers.get("X-Forwarded-For",""))
        ...
ThreadingHTTPServer(("127.0.0.1", PORT), H).serve_forever()
```

| 写法 | 不写会怎样 |
|---|---|
| `ThreadingHTTPServer` | 默认单线程，并发测试直接假死 |
| `protocol_version = "HTTP/1.1"` | 默认 1.0 每请求断连接，跟真实后端不符 |
| 第三个参数 `DELAY` | 传 `10` 就睡 10 秒不回，**比 `docker pause` 更方便模拟 504** |

```bash
nohup python3 /opt/be.py WEB1 8001 >/var/log/be1.log 2>&1 &
ss -lntp | grep -E ':8001|:8002'
# LISTEN 0 5 127.0.0.1:8001 ... users:(("python3",pid=248832,fd=3))
```

`LISTEN 0 5` 的 `5` 是 Python `socketserver` 默认 backlog，nginx 是 `511`——**只是个数字，但放一起能看出谁在听、谁在等**。

### 1.4 round-robin：80 次精确 40:40

```bash
for i in $(seq 80); do curl -s http://127.0.0.1:8010/ | head -1; done | sort | uniq -c
# 40 backend=WEB1
# 40 backend=WEB2
```

> ⚠️ 但 8 次 × 3 轮的"完美交替"是个陷阱，见 1.7。

### 1.5 weight：精确 3:1 与平滑轮询

```bash
sed -i 's#server 127.0.0.1:8001 max_fails#server 127.0.0.1:8001 weight=3 max_fails#' /etc/nginx/conf.d/proxy.conf
nginx -t && systemctl reload nginx
for i in $(seq 80); do curl -s http://127.0.0.1:8010/ | head -1; done | sort | uniq -c
# 60 backend=WEB1
# 20 backend=WEB2
```

**顺序是 `A A B A` 周期，不是 `A A A B`：**

```
WEB1 WEB1 WEB2 WEB1 | WEB1 WEB1 WEB2 WEB1 | ...
└──── 周期 A A B A ────┘  完全重复
```

手推算法：

```
每个请求：所有 peer 的 current_weight += 自己的 weight
选中 current_weight 最大的（平局选先出现的）
被选中的 current_weight -= 总权重（3+1=4）
```

| 请求 | A(3) | B(1) | 选中 | 后 A | 后 B |
|---|---|---|---|---|---|
| 1 | 3 | 1 | **A** | -1 | 1 |
| 2 | 2 | 2 | **A**（平局取前） | -2 | 2 |
| 3 | 1 | 3 | **B** | 1 | -1 |
| 4 | 4 | 0 | **A** | 0 | 0 |

第 4 步后都回 0 → 周期就是 4。

🎯 类比：**一次发 4 个饼，A 拿 3 个 B 拿 1 个。笨办法是先给 A 三个再给 B 一个（A 撑死、B 饿到第三轮）；平滑法是 A、A、B、A，让 B 早点拿到。** `current_weight` 就是"负债计数器"。

### 1.6 ip_hash：10 次全钉一台

```nginx
upstream backend_pool {
    ip_hash;
    server 127.0.0.1:8001 max_fails=2 fail_timeout=10s;
    server 127.0.0.1:8002 max_fails=2 fail_timeout=10s;
}
```

```
WEB1 WEB1 ... WEB1    → 10 backend=WEB1
```

⚠️ **`ip_hash` 和 `weight` 不能共存**（写了 weight 也被忽略）；`ip_hash` + `least_conn` 同时写会**启动失败**。

**哈希键默认只取 IP 前三段**（`a.b.c`）：

```
192.168.1.10 / .99 / .200  → 前三段都是 192.168.1 → 算同一客户端 → 全落同一台
```

> 生产上如果是 NAT 后面一整个办公室，`ip_hash` 等于把整个办公室钉在一台后端上。

### 1.7 【核心】per-worker 计数器：差点判反

| 阶段 | 样本 | 结果 | 判断 |
|---|---|---|---|
| 第一轮 | 8 次 × 3 轮 | 全 4:4、完美交替 | ❌ 宣布"假说被推翻" |
| 第二轮 | 20 次 | 11:9 / 9:11，合计 20:20 | 假说复活 |
| 第三轮 | **1 worker，20 次** | **10:10 / 10:10** | ✅ 成立 |

```bash
sed -i 's/^worker_processes.*/worker_processes 1;/' /etc/nginx/nginx.conf
nginx -t && systemctl reload nginx
ps -ef | grep 'nginx: worker' | grep -v grep | wc -l    # 1
for i in $(seq 20); do curl -s http://127.0.0.1:8010/ | head -1; done | sort | uniq -c
# 10 backend=WEB1 / 10 backend=WEB2（两次都是）
```

> ✅ **nginx 的 round-robin 游标是每个 worker 独立维护的。2 个 worker 就是两本账，请求被哪个 worker accept 是内核决定的，两本账一错位，合计就不齐。**

**为什么 8 次会"看起来完美"**：8 ÷ 2 worker = 每 worker 4 次，4 是偶数 → 各走回起点 → 偏差被摊平。

**还原必须用备份，不要 `sed` 改回去**（原值可能是 `auto` / `2` / `4`）：

```bash
cp /tmp/nginx.conf.bak /etc/nginx/nginx.conf
```

### 1.8 样本量决定现象能不能显形

```
8 次  → 三轮全 4:4 → 判定"假说被推翻"
20 次 → 11:9 / 9:11 → 假说又活了
```

**同一个实验，样本量不同，结论相反。**

| 陷阱 | 说明 |
|---|---|
| 样本落在"不敏感的尺度" | 8 能被 2 整除，每 worker 走偶数步 → 偏差自我抵消 |
| "看起来像铁证"的假象 | 三轮全 4:4，重复性好，其实只是同一机制在同一尺度反复 |
| 没有对照组 | 只有"2 worker 的 8 次"，没有"1 worker 的 8 次" |

🎯 类比：**用体重秤去称一根头发，永远读 0。不是头发没重量，是刻度不够细。**

### 1.9 least_conn（原理，未实测）

| 算法 | 依据 | 适合 | 不适合 |
|---|---|---|---|
| `round-robin` | 轮着来 | 后端一致、请求短 | 长连接严重不均 |
| `weight` | 按权重 | 机器配置不一样 | 请求耗时差异极大 |
| `ip_hash` | 源 IP 哈希 | 要 session 粘性 | 负载不均；NAT 后全钉一台 |
| **`least_conn`** | **当前连接数最少** | **长连接 / 大文件下载** | 请求极短时跟轮询差不多 |

```
round-robin 按"请求次数"分配：
  A 接了 1 个 WebSocket，挂 8 小时   ← 只算 1 次
  B 接了 1000 个短请求               ← 算 1000 次
  → 下次还给 B → B 更忙 → A 反而闲
```

---

## 二、HTTPS / TLS / HTTP2 与证书链（§五十七）

### 2.1 结论总表

| # | 验什么 | 实测 | 结论 |
|---|---|---|---|
| 1 | 自签证书 | `subject == issuer`，1318 字节 | 自己签自己，**SAN 必带** |
| 2 | 443 监听 | 三进程共享 `fd=14` | 与 80(`fd=6`)/8010(`fd=13`) 同规律 |
| 3 | HTTPS 反代 | `backend=WEB1` 经 443 拿到 | TLS 层与反代层可叠加 |
| 4 | **HTTP/2** | `version=2` vs `version=1.1` | ✅ 生效 |
| 5 | TLS 1.2 / 1.3 | 套件名长短差异明显 | 1.3 把密钥交换拆出套件 |
| 6 | 证书链 | 自签 1 层 / 正规 3 层 | verify **18 vs 0** |
| 7 | `curl -I` | **HTTP/2 501** | 后端不支持 HEAD，不是 nginx 的错 |
| 8 | **跨公网 X-Real-IP** | `113.143.x.x` | ★ 彻底排除 127.0.0.1 假阳性 |

### 2.2 自签证书：三个不能省的参数

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout self.key -out self.crt \
  -subj "/C=CN/ST=Shaanxi/L=Weinan/O=Lab/CN=lab.local" \
  -addext "subjectAltName=DNS:lab.local,IP:110.40.150.246"
```

| 参数 | 不能省的理由 |
|---|---|
| `-x509` | 不加就只生成证书请求，还得再签一次 |
| `-nodes` | 私钥加密了 nginx 启动要输密码，无法自启 |
| `-subj` | 不写会交互式提问，脚本跑不了 |
| **`-addext subjectAltName=...`** | **★ 现代浏览器只看 SAN，不看 CN** |

```
-rw-r--r-- 1318 self.crt
-rw------- 1704 self.key          ← 必须 600

subject = ... CN = lab.local
issuer  = ... CN = lab.local      ← 自己（自签的定义）
```

**不带 SAN 的证书约 1143 字节，带 SAN 的 1318 字节**——多出的 175 字节就是 SAN 扩展的代价，**不能省**：不写时 openssl 不报错、nginx 也不报错，但 Chrome 直接 `ERR_CERT_COMMON_NAME_INVALID`。

🎯 类比：**你自己写了张"我是好人"的证明，还自己盖了章。章是真的，但没人认这个章。**

### 2.3 ★ nginx 1.25.1 之后 HTTP2 写法变了

```nginx
# 老版本（< 1.25.1）
listen 443 ssl http2;

# 新版本（>= 1.25.1）
listen 443 ssl;
http2 on;
```

**写老写法只报 `warn` 不报 `error`**：

```
nginx: [warn] the "listen ... http2" directive is deprecated, use the "http2" directive instead
```

`nginx -t` 照样 successful、`reload` 照样成功，**但 HTTP2 可能不生效**。

**判据只能是实测**：

```bash
curl -k -o /dev/null -w 'version=%{http_version} code=%{http_code}\n' https://127.0.0.1/
# version=2   code=200
curl -k --http1.1 -o /dev/null -w 'version=%{http_version}\n' https://127.0.0.1/
# version=1.1
```

### 2.4 `HTTP/2 501`：把协议和业务码拆开看

```bash
curl -kI https://127.0.0.1/
# HTTP/2 501
```

```
HTTP/2   ← 协议版本：HTTP2 生效了 ✅
501      ← 业务码：Not Implemented
```

**根因：后端只写了 `do_GET`，没写 `do_HEAD`。** `curl -I` 发 HEAD，Python 不认识这个方法 → 501。**501 是后端回的，nginx 只是转发。**

🎯 类比：快递送到了、门也敲开了，屋里人说"我只收快递，不收挂号信"。501 是**收件人**说的。

**跟 §五十四 那条正好一对**：

| 场景 | 现象 | 误判 |
|---|---|---|
| §五十四 | `curl -I` 返回 **200**，GET 下载失败 | 以为站点正常 |
| 本节 | `curl -I` 返回 **501**，GET 正常 | 以为站点挂了 |

> **`-I` 只验"能不能响应 HEAD"，两个方向都能骗人。**

### 2.5 TLS 1.2 与 1.3 的套件名

```bash
openssl s_client -connect 127.0.0.1:443 -tls1_2 </dev/null 2>&1 | grep 'Cipher is'
# New, TLSv1.2, Cipher is ECDHE-RSA-AES256-GCM-SHA384
openssl s_client -connect 127.0.0.1:443 -tls1_3 </dev/null 2>&1 | grep 'Cipher is'
# New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
```

| TLS 1.2 段 | 含义 |
|---|---|
| `ECDHE` | 密钥交换（椭圆曲线临时密钥） |
| `RSA` | 身份认证（证书签名类型） |
| `AES256-GCM` | 对称加密 |
| `SHA384` | 完整性校验 |

**1.3 里密钥交换和认证不见了**——1.3 把密钥交换拆成独立协商且强制 ECDHE，认证由证书类型决定。

| | TLS 1.2 | TLS 1.3 |
|---|---|---|
| 套件数量 | 几十个（含不安全的） | **只剩 5 个 AEAD** |
| 密钥交换 | 在套件名里选 | **独立协商，强制 ECDHE** |
| 握手往返 | 2-RTT | **1-RTT** |
| 协商过程 | 明文 | **全部加密** |

🎯 类比：**1.2 是点套餐（一次选完，菜单很长）；1.3 是单点（主菜只有 5 种，配菜默认给最好的）。**

### 2.6 证书链：自签 1 层 vs 正规 3 层

```bash
openssl s_client -connect 127.0.0.1:443 -servername lab.local -showcerts </dev/null 2>/dev/null \
  | grep -E '^ *[0-9] s:|^ *i:'
```

**自签（1 层）**：

```
0 s:CN = lab.local
   i:CN = lab.local      ← 自己
```

**正规（3 层）**：

```
0 s:CN = xxx.com
   i:CN = GlobalSign RSA OV SSL CA 2018
1 s:CN = GlobalSign RSA OV SSL CA 2018
   i:CN = GlobalSign Root CA - R3
2 s:CN = GlobalSign Root CA - R3
   i:CN = GlobalSign Root CA
```

**每一层的 `i:` 都等于上一层的 `s:`**——这就是"链接上了"。

```
根证书（Root CA）          ← 内置信任库，私钥离线保管
  └─ 中间证书              ← 由根签发
       └─ 服务器证书        ← 你买的那张
```

**为什么要有中间层**：根私钥必须离线，不能天天拿来签。根一旦泄露，整个 PKI 体系就废了。

### 2.7 verify code 含义表

| 码 | 含义 | 场景 |
|---|---|---|
| **0** | 验证通过 | 正常 |
| 10 | 证书已过期 | 忘续签 |
| **18** | 自签名证书 | 测试环境 |
| 19 | 自签证书链 | 自建 CA |
| **20** | **无法获取本地签发者证书** | **★ 链不完整（最常见）** |
| 62 | 主机名不匹配 | SAN 没写对 |

> **第 20 条是生产上最常见的 SSL 事故**：只部署了服务器证书、忘了带中间证书。`curl -k` 一切正常，因为 `-k` 跳过了验证。**部署后一定要跑一次不带 `-k` 的验证。**

### 2.8 浏览器三种证书错误

| 错误码 | 根因 | 修法 |
|---|---|---|
| `ERR_CERT_AUTHORITY_INVALID` | 签发者不可信（自签/私有 CA） | 换正规 CA，或导入信任库 |
| `ERR_CERT_COMMON_NAME_INVALID` | SAN 里没有这个域名/IP | 重签补 SAN |
| `ERR_CERT_DATE_INVALID` | 过期 | 续签 |

**"能打开但报不安全" ≠ "没配 HTTPS"**：前者加密了但身份存疑，后者是的明文裸奔。

### 2.9 ★ 跨公网 X-Real-IP：这次是真的

```
backend=WEB2
x-real-ip=113.143.x.x     ← 家宽真实公网 IP
xff=113.143.x.x
```

| 场景 | x-real-ip | 判别力 |
|---|---|---|
| 128 打 128（§五十五） | `127.0.0.1` | ❌ 假阳性（客户端和代理同址） |
| 家宽打云上（本节） | `113.143.x.x` | ✅ 真阳性 |

> **验证"代理有没有传真实 IP"，必须让客户端和代理地址不同。**

⚠️ 公网 IP 属于敏感信息，发图/发帖前打码。

---

## 三、Let's Encrypt 签发与 Generation Y 层级（§五十八）

### 3.1 结论总表

| # | 验证点 | 实测 |
|---|---|---|
| 1 | `get.acme.sh` 境内 | **不可用**：302 到 raw.githubusercontent.com，100 B/s |
| 2 | jsdelivr 少 `@master` | **404**；加上立刻 200（9992 行） |
| 3 | 本机 `curl http://lhawy.cn/` | `200 / 0.015s` —— **假阳性**（NAT 回环） |
| 4 | HTTP-01 验证 | 第 3 次轮询 `Success` |
| 5 | **签发成功 = 备案通过** | 真凭据 |
| 6 | `--install-cert` | 复制到 `/etc/nginx/certs/`，`Reload successful` |
| 7 | 私钥体积 | **227 B（ECDSA P-256）** vs 自签 RSA 1704 B |
| 8 | 证书链层数 | **4 层** |
| 9 | 链结构 | `lhawy.cn ← YE1 ← Root YE ← ISRG Root X2 ← ISRG Root X1` |
| 10 | `-showcerts` | **发 4 张，验证只用 3 张** |
| 11 | verify code | **0 (ok)** |
| 12 | 浏览器 | **灰锁**（对比自签红屏） |
| 13 | 续期 | **ARI**：`Next renewal 2027-01-09` |

### 3.2 境内装 acme.sh：卡在 50 分钟

```bash
curl -sS https://get.acme.sh | sh -s email=admin@lhawy.cn
```

```
 13  297k   13 39609   0  0   884   0  0:05:44 ...
 13  297k   13 39609   0  0   231   0  0:21:57 ...
 13  297k   13 39609   0  0   100   0  0:50:43 ...
```

`Average Speed` 一路跳水 `884 → 231 → 169 → 100` B/s，`% Total` 死死钉在 13。`get.acme.sh` 302 跳转到 `raw.githubusercontent.com`。

**坑：`curl` 默认没有总超时。** `--connect-timeout` 只管"连不上"，连上但极慢会一直挂。

```bash
curl -fsSL --max-time 30 -o file URL      # 正确姿势
```

🎯 类比：叫外卖，对方说"转给另一个部门"就没人接了。你握着话筒等——因为没设挂断时限。`--connect-timeout` 是拨号等待，`-m` 才是通话限额。

### 3.3 多源回退 + jsdelivr 必须带 `@master`

```bash
for u in \
  "https://gitee.com/mirrors/acme.sh/raw/master/acme.sh" \
  "https://cdn.jsdelivr.net/gh/acmesh-official/acme.sh@master/acme.sh" \
  ...
do
  if curl -fsSL --max-time 25 -o /root/acme.sh "$u"; then
    n=$(wc -l < /root/acme.sh); echo "GOT_OK lines=$n"
    if [ "$n" -gt 5000 ]; then echo "PICK=$u"; break; fi
  fi
done
```

```
== gitee ... → 404 fail rc=22
== jsdelivr ...@master → GOT_OK lines=9992
PICK=https://cdn.jsdelivr.net/gh/acmesh-official/acme.sh@master/acme.sh
```

三个设计：

1. **`-f`**：404 时不写文件。没有它，404 的 HTML 会被存成 "acme.sh"，`chmod +x` 一跑就 syntax error。
2. **`-gt 5000` 卡门禁**：光"下载成功"不够，行数达到量级才算真货。
3. **`break` 短路**：成功后立刻退出，省掉后面三次 25 秒等待。

### 3.4 HTTP-01 + webroot：不停 nginx

```nginx
server {
    listen 80;
    server_name lhawy.cn www.lhawy.cn;
    location /.well-known/acme-challenge/ { root /var/www/acme; }
    location / { root /usr/share/nginx/html; index index.html; }
}
```

```bash
curl -sS http://lhawy.cn/.well-known/acme-challenge/probe
# acme-probe-ok
```

- `server_name` 精确匹配优先于 default_server
- **URI 会和 root 拼接**，不要重复写路径
- **webroot 相对 `--standalone` 的唯一优势**：后者要独占 80 端口必须停服

🎯 类比：`--standalone` = 关门专门接待验货的人；`webroot` = 门口贴公告板，店里照常营业。

### 3.5 ★ 真凭据 vs 假阳性

**假阳性**：

```bash
curl -sS -o /dev/null -w 'code=%{http_code} time=%{time_total}\n' http://lhawy.cn/
# code=200 time=0.015411
```

**1.5 毫秒**——请求根本没出网卡（NAT 回环）。只证明"DNS 解析对 + nginx 活着"，证明不了备案和公网可达。

**真凭据**：

```
Verifying: lhawy.cn
Pending. (1/30)
Pending. (2/30)
Success
```

> **签发成功 = DNS 解析对 + 80 端口公网可达 + 域名控制权在手 + 备案通过。** 一条回显顶十条本机 curl。

🎯 类比：假阳性 = 在自己家院子里喊自己名字，听见回声就以为嗓门能传遍小区；真凭据 = 快递员真的从小区外把包裹送到你手上。

### 3.6 ★ Generation Y：4 层链的来历

```
depth=3  ISRG Root X2
depth=2  Root YE
depth=1  YE1
depth=0  lhawy.cn
Verify return code: 0 (ok)
```

`Root YE` / `YE1` 是 LE 的 **Generation Y 层级**：

| 证书 | 身份 | 时间线 |
|---|---|---|
| `ISRG Root YE` | 新 ECDSA 根（P-384） | 2025-09-03 生成，**尚未被任何根程序收录** |
| `ISRG Root YR` | 新 RSA 根 | 同上 |
| `YE1/YE2/YE3` | 新 ECDSA 中间 | 2028-09 到期 |
| `E5~E9` / `R10~R14` | 旧中间（退役中） | 2027-03-12 到期 |

**为什么换根**：① 旧中间 2027-03 集体到期；② 后量子迁移预留（新命名按根分组编号）；③ 淘汰 `tlsClientAuth` EKU。

**为什么必须 4 层**：`Root YE` 太新，信任库都没收录。LE 把它**用 `ISRG Root X2` 交叉签了一遍**：

| 客户端 | 路径 | 结果 |
|---|---|---|
| 认识 X2 的 | 验到 X2 终止 | ✅ |
| 只认识 X1 的老设备 | 沿交叉证书爬到 X1 | ✅ |

**验证本地信任库到底有谁**：

```bash
openssl crl2pkcs7 -nocrl -certfile /etc/pki/tls/certs/ca-bundle.crt 2>/dev/null \
  | openssl pkcs7 -print_certs -noout 2>/dev/null | grep -E 'ISRG|Root Y'
# ISRG Root X1（自签）
# ISRG Root X2（自签）
# ← 没有 Root YE
```

因果闭合：`Root YE 不在信任库 → LE 必须交叉签到 X2 → 链变 4 层`。

🎯 类比：办了个新身份证，派出所系统还没更新，于是给你开一张"新证 ↔ 老证"的对照证明。**4 层链就是这张对照证明。**

### 3.7 ★ 发 4 张用 3 张：信任锚按 subject 匹配

```bash
openssl crl2pkcs7 -nocrl -certfile /etc/nginx/certs/lhawy.crt | openssl pkcs7 -print_certs -noout
# subject=CN = lhawy.cn          issuer=CN = YE1
# subject=CN = YE1               issuer=CN = Root YE
# subject=CN = Root YE           issuer=CN = ISRG Root X2
# subject=CN = ISRG Root X2      issuer=CN = ISRG Root X1   ← 交叉签名版
```

| | subject | issuer | 身份 |
|---|---|---|---|
| 服务器发的第 4 张 | `ISRG Root X2` | **`ISRG Root X1`** | 交叉签名证书 |
| 本地信任库 | `ISRG Root X2` | **`ISRG Root X2`** | 自签根 |

openssl 验到 `depth=3` 时**按 subject 匹配信任锚**，发现本地有一张同名自签根就当场认了，**服务器发的那张交叉版连 issuer 都没被用到**。

**但那张"冗余"的证书，是 2018 年前旧安卓唯一的活路。**

> **证书链是客户端"能走到哪"决定的，不是服务器单方面宣布的。层数是动态值，不是证书属性。**

🎯 类比：给客户寄文件附了三种语言译本。懂中文的只留中文版，但你不能因为自己只看得懂中文就只寄中文版。

### 3.8 verify 三态终版

| 场景 | 层数 | verify | 真正差别 |
|---|---|---|---|
| 自签 | 1 | **18** | 缺**信任锚** |
| LE / Gen Y | **4** | **0** | 根太新 → 交叉签名桥接老根 |
| 正规老 CA | 3 | **0** | 常规三层，根早被收录 |

> **能不能信跟层数完全无关。只看两件事：① 中间证书带没带（不带 = verify 20）；② 链顶那张根在不在本地信任库（不在 = verify 18）。**

🎯 类比：1 层=自己给自己开的证明；3 层=老牌公证处开的；4 层=新公证处开的但附了对照函。**认不认看的是"最终能不能摸到一个我认识的章"，不是"盖了几个章"。**

---

## 四、cron「有行不跑」五层漏斗（§五十九）

### 4.1 结论总表

| # | 观察 | 结论 |
|---|---|---|
| 1 | `crontab -l` 有那行 | 配置已写入，不代表 crond 加载 |
| 2 | 05:34 日志只有 stargate | crond 在干活，但没跑 acme |
| 3 | `acme.sh.log` 不存在 | **acme.sh 默认不写日志**（要 `--log`） |
| 4 | `cron.allow` 不存在、`cron.deny` 空 | 完全没访问控制 |
| 5 | `cat -A` 行尾是 `$` | 无隐藏字符 |
| 6 | 手动 `--cron` 3 秒跑完 | **脚本层正常** |
| 7 | spool 文件 600 root:root | 权限标准 |
| 8 | `CRONDARGS=` 空 | 启动参数默认，无 `-l` 限制 |
| 9 | 日志 00:00–03:00 全是 `/etc/cron.d/` | **root 用户表一行都没跑** |
| 10 | **restart crond 后 tick 准点出现** | ★ **根因：运行态缓存陈旧** |
| 11 | 重启前 12 分钟 0 条，重启后 12 分钟 12 条 | 因果确定 |

### 4.2 五层漏斗：标准取证顺序

按"便宜 → 贵"：

| 层 | 查什么 | 命令 | 通过标准 |
|---|---|---|---|
| **1 配置层** | 那行写对了吗 | `crontab -l \| cat -A` | 行尾 `$`，无 `^M`，字段数对 |
| **2 脚本层** | 命令本身能跑吗 | 手动执行 | 有正常输出/退出 |
| **3 权限层** | crond 允许加载吗 | `ls -l /var/spool/cron/<user>`、`cron.allow\|deny` | 文件 600 属主本人 |
| **4 进程层** | crond 怎么起的 | `ps -ef \| grep [c]rond`、`CRONDARGS` | 无 `-l 0` 之类 |
| **5 加载层** | 它读的是最新表吗 | 建 tick 探针 → restart → 等跨整分钟 | **tick 出现 = 恢复** |

**第 5 层是新增的**——以前只会想"配置写错""权限不对"，实际上**"进程活着但内存里是旧表"是独立一类故障，而且前四层全部正常**。

### 4.3 ★ 根因：crond 缓存停在 62 天前

| 时间 | 事件 |
|---|---|
| **Sep 10** | crond 启动（PID 918），当时 `/var/spool/cron/root` **可能还不存在** |
| 之后 62 天 | crond 一直跑，`/etc/cron.d/` 任务照常 |
| **Nov 11** | acme.sh 创建 root crontab |
| Nov 12 05:34 | 调度点到了，**没执行** |

**探针验证**：

```bash
(crontab -l; echo "* * * * * date >> /tmp/tick.log") | crontab -
systemctl restart crond
sleep 75
date; cat /tmp/tick.log
```

```
Thu Nov 12 11:38:01 ... 11:39:01 ... 11:49:01
（12 分钟 12 条，一条不缺）
```

> ★★ **根因：crond 在 Sep 10 启动那一刻，把"还没有 root crontab"这个状态记进了内存；之后文件出现了，它没有重新读。`systemctl restart crond` 让它重读一次，立刻恢复。**

### 4.4 为什么 `is-active` 查不出来

```
is-active crond      → active      ✅
ps -ef | grep crond  → 918 活着    ✅
/etc/cron.d/ 任务    → 每分钟跑    ✅
crontab -l           → 能列出      ✅
手动执行脚本         → 3 秒跑完    ✅
root 用户表          → ❌ 从来没跑
```

**前五个全绿，第六个全红。**

🎯 类比：车间主任天天打卡上班、也在派活——但他派的是**兜里那张 9 月 10 日拍的照片**上的活。公告栏后来贴了新纸条，他没去看。你问"你在上班吗"，他说"在啊"。**只有让他重新走到公告栏前看一眼（restart），新纸条才算数。**

---

## 五、cron 日志源选错：两天白查（§六十）

### 5.1 结论总表

| # | 现象 | 真相 |
|---|---|---|
| 1 | `journalctl -u crond \| grep acme` 永远空 | **root 用户 crontab 任务不写这里** |
| 2 | `/var/log/cron` 里有完整记录 | **真账本在这里** |
| 3 | 11/13 17:47、23:34、11/14 05:34 全有 | **acme 从装好那天一直是跑的** |
| 4 | `> /dev/null` 被怀疑导致不执行 | 10:16 那条带了 `/dev/null`，跑了 |
| 5 | `5,11,17,23` 被怀疑有 bug | 17:47 那次就是它，跑了 |
| 6 | 拆成两行才"修复" | 拆不拆都行，本来正常 |
| 7 | `four.log` 没生成 | 测试加晚了，下一个匹配点是 23:52 |
| 8 | 两个日志源格式不同 | journald `Nov 13 18:34:01` vs rsyslog `2026-11-13T18:34:01.317876+08:00` |

### 5.2 真账本

```bash
grep acme /var/log/cron | tail -6
# 2026-11-13T17:47:01.317876+08:00 ... CMD ("/root/.acme.sh"/acme.sh --cron ... > /dev/null)
# 2026-11-13T17:47:03.771052+08:00 ... CMDEND
# 2026-11-13T23:34:01.588343+08:00 ... CMD
# ...
```

| | `journalctl -u crond` | `/var/log/cron` |
|---|---|---|
| 时间格式 | `Nov 13 18:34:01` | `2026-11-13T18:34:01.317876+08:00` |
| 谁写的 | systemd-journald | **rsyslog** |
| 精度 | 秒 | **微秒** |
| root 用户表任务 | **可能缺失** | **完整** |
| `/etc/cron.d/` | 有 | 有 |

> **看时间格式就能判断查的是哪个源**：带 `T`、带微秒、带 `+08:00` 的是 rsyslog。

🎯 类比：公司考勤有两个记录处——**门禁系统**（journald）和**部门签到本**（rsyslog）。门禁只记刷卡的；你天天查门禁说"他没来"，人家天天在部门签到本上签字。

### 5.3 三条铁律

**① 取证前先验证"证据源是完整的"**

```bash
* * * * * echo probe >> /tmp/probe.log
```

`probe.log` 有内容、你查的日志里没有对应记录 → **日志不全，立刻换源**。

> §五十九 里做过 tick 探针，但只看了输出文件、**没回头核对日志里记没记**——这一步漏了，代价两天。

**② 同一件事至少两个独立证据交叉**

| 证据 | 能证明什么 |
|---|---|
| 输出文件存在且有内容 | 命令真的执行了（最硬） |
| `/var/log/cron` 有 CMD/CMDEND | 调度器派发了 |
| `journalctl -u crond` | **只是可能不完整的视角** |

**只有"文件 + 日志"都对上才能下结论。**

**③ "查不到"先问三个问题**

```
1. 我在查哪个源？这个源完整吗？
2. 这个动作本身会不会产生记录？（Skipping 路径不写文件）
3. 观测窗口够不够？（跨整分钟、跨调度点）
```

---

## 六、日志格式与 limit_req 限流（§六十一）

### 6.1 结论总表

| # | 结论 | 关键值 |
|---|---|---|
| 1 | `log_format` 定义完**不生效**，必须挂 `access_log` | 两级配合 |
| 2 | `rt` 与 `urt` 的差值 = nginx 自身开销 | 0.001 vs 0.001 |
| 3 | `ua` / `us` 区分"请求到没到后端" | 429 行里是 `-` |
| 4 | **`limit_req_status` 默认 503，不是 429** | 必须显式配 |
| 5 | ★★ **`burst` 是队列长度，不是突发配额** | 通过数恒为 `1 + burst` |
| 6 | `nodelay` **不增加通过数**，只把"排队"变"立刻" | 两种模式都是 6 个 200 |
| 7 | 不加 `nodelay` 时排队时间每 500ms 递增 | `rt` = 0.491/0.990/1.489/1.983/2.481 |
| 8 | `$binary_remote_addr` 省一半内存 | 10MB 存 16 万 vs 8 万 |
| 9 | 公网 80/443 正在被持续扫描 | `zgrab/0.x`、伪装 Google 的 PHP 后门探测 |
| 10 | `nginx -V` 不列 limit 模块 ≠ 没有 | 默认模块不出现在 configure args |

### 6.2 现场：这台机器正在挨打

```
139.162.110.42 ... "GET / HTTP/1.1" 400 255 "-" "Mozilla/5.0 zgrab/0.x"
220.196.160.53 ... "GET //assets/images/images/cache.php HTTP/1.1" 404 555 "www.google.com" "..."
```

| 特征 | 第一行 | 第二行 |
|---|---|---|
| 意图 | 网络空间测绘 | 批量试现成 WebShell |
| 手法 | 探活 | `//` 绕 WAF、双重 `images` 字典路径、`cache.php` 后门名、Referer 伪造 Google |

> **限流不是书本概念，是这台机器正在挨打时的第一道低成本防线。**

### 6.3 `log_format`：定义了不挂载，等于没写

```bash
cat > /etc/nginx/conf.d/logformat.conf <<'EOF'
log_format detail '$remote_addr [$time_local] "$request" $status $body_bytes_sent '
                  '"$http_user_agent" rt=$request_time urt=$upstream_response_time '
                  'ua=$upstream_addr us=$upstream_status host=$host';
EOF
nginx -t
# test is successful —— 但日志一点没变
```

**必须挂到 server/location**：

```bash
sed -i '/listen 8010;/a\    access_log /var/log/nginx/access-detail.log detail;' /etc/nginx/conf.d/proxy.conf
```

⚠️ 用**内容匹配**而不是行号（行号会被后续插入打乱）。

**`access_log` 的继承规则**：写在 `http` 块 = 所有 server 默认用；写在 `server` 块 = 只影响这个 server；写在 `location` = 只管这个 location。

🎯 类比：设计了一张新表格模板，但没人拿它去填报——表格躺着，记录还是老样子。

### 6.4 `rt` - `urt` = nginx 自己花的时间

```
... "GET / HTTP/1.1" 200 62 "curl/8.4.0" rt=0.001 urt=0.001 ua=127.0.0.1:8001 us=200 host=127.0.0.1
```

| 字段 | 含义 |
|---|---|
| `rt=$request_time` | 客户端视角总耗时 |
| `urt=$upstream_response_time` | 后端耗时 |
| `ua=$upstream_addr` | 命中哪台后端（轮询结果在日志里看得见） |
| `us=$upstream_status` | **后端**返回的状态码，区别于 `$status` |

**排障公式**：

```
nginx 自身开销 = $request_time - $upstream_response_time
```

- `rt` 大、`urt` 大 → **后端慢**
- `rt` 大、`urt` 小 → **nginx 这层慢**（限流排队、带宽、TLS）
- 都小但用户说慢 → **不是服务端问题**

**`us=-` 是"请求没到后端"的铁证**：

| `$status` | `$upstream_status` | 谁拒绝的 |
|---|---|---|
| 429 / 503 | **`-`** | **nginx 自己**（限流） |
| 502 | `-` | 连不上后端 |
| 502 | 502 | 后端自己返回了 502 |

### 6.5 `limit_req_zone`：三个参数

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=2r/s;
                     ↓                    ↓         ↓
                按什么限流          共享内存名+大小   速率
```

| 参数 | 为什么这么写 |
|---|---|
| `$binary_remote_addr` | **4 字节二进制**，10MB 存 16 万 IP；`$remote_addr` 只能存 8 万 |
| `zone=api:10m` | **多 worker 共享计数**。不共享的话 4 worker 实际速率就是 4 倍 |
| `rate=2r/s` | 内部换算成"每 500ms 一个" |

```nginx
limit_req zone=api burst=5 nodelay;
limit_req_status 429;
```

### 6.6 ★ 打脸 #95：默认是 503 不是 429

没配 `limit_req_status` 时：

```
200 200 200 200 200 503 503 ... 
200 = 6 / 429 = 0
```

**nginx 的 `limit_req` 模块比 RFC 6585（定义 429）出现得早，默认值一直是 503。**

| 状态码 | 客户端/监控的理解 |
|---|---|
| **503** | **服务故障**——摘节点、告警、盲目重试 |
| **429** | **你请求太快**——应该退避重试 |

> **最坑的不是客户端，是监控。** 503 会被当成"服务不可用"，半夜把你叫起来。

### 6.7 ★★ 打脸 #96：`burst` 是队列长度

**对照实验（去掉 `nodelay`）**：

```bash
sed -i 's/limit_req zone=api burst=5 nodelay;/limit_req zone=api burst=5;/' ...
time (seq 20 | xargs -P 10 -I{} curl -sS -o /dev/null -w "%{http_code} " http://127.0.0.1:8010/)
# real 0m2.515s
# 200 429 ... 429 200 200 200 200 200 200 200
```

我押"全部 200、耗时 7 秒"，实际 **14 个 429、2.5 秒**。

**日志里的排队时间**：

```
rt=0.491 / 0.990 / 1.489 / 1.983 / 2.481
```

**精确地每 500ms 递增**——`rate=2r/s` 就是每 500ms 放行一个。

| | 加 `nodelay` | 不加 `nodelay` |
|---|---|---|
| **通过数** | **6** | **6** |
| 那 5 个的处理 | **立刻返回** | **排队，每 500ms 一个** |
| 总耗时 | 0.0x 秒 | 最慢约 2.5 秒 |

> **通过数永远是 `1 + burst`，跟 `nodelay` 无关。`nodelay` 只决定那 5 个是"立刻处理"还是"慢慢排队"。**

### 6.8 生产上到底加不加 `nodelay`

| | 加 | 不加 |
|---|---|---|
| 用户 | 立刻拿到或立刻被拒 | 卡几秒但最终成功 |
| 风险 | 短时超发压到后端 | 排队积压，连接占着不放 |
| 适合 | 查询接口、静态资源 | **提交订单、支付** |

> **判断标准一句话："宁可慢不能错" → 不加；"宁可错不能慢" → 加。**

`burst` 不要设太大（它意味着允许积压多少连接）；`rate` 贴真实业务量算（正常用户峰值 × 2）。

---

## 七、坑位速查

| # | 现象 | 正解 |
|---|---|---|
| 1 | `ping` 通但 `ssh` 超时 | 端口没开或改了，ICMP 跟端口无关 |
| 2 | 8 次样本测出"完美交替"就下结论 | **8 能被 worker 数整除**，偏差被抵消 |
| 3 | 改 `worker_processes` 用 `sed` 改回 | **必须备份还原**，原值可能是 `auto` |
| 4 | `ip_hash` + `weight` 同时写 | weight 被**静默忽略** |
| 5 | `ip_hash` + `least_conn` 同时写 | **启动失败** |
| 6 | `ip_hash` 后负载严重不均 | 哈希键**只取 IP 前三段**，NAT 后全钉一台 |
| 7 | Chrome 报 `COMMON_NAME_INVALID` | **`-addext` 漏写 SAN** |
| 8 | `nginx -t` 通过但 HTTP2 没生效 | 1.25.1+ **必须 `http2 on;`** |
| 9 | `curl -I` 返回 501 | **后端不支持 HEAD**，用 GET 验站点 |
| 10 | `curl -I` 返回 200 但下载失败 | `-I` 只验 HEAD，**两个方向都能骗人** |
| 11 | 证书链 verify = 20 | **漏了中间证书**（生产最常见） |
| 12 | `get.acme.sh` 卡 13% | 302 到 GitHub，用镜像 + `-m 30` |
| 13 | jsdelivr 报 404 | **必须带 `@master`** |
| 14 | `openssl s_client` 没有 verify 行 | 用了 `2>/dev/null`，验证信息走 stderr → **用 `2>&1`** |
| 15 | `--install-cert` 找不到证书 | ECC 证书必须加 `--ecc` |
| 16 | `crontab -l` 有行但到点不动 | **先 `systemctl restart crond`**，别先改配置 |
| 17 | `is-active crond` = active 就以为没事 | active 只证明进程活着，**不证明读的是当前表** |
| 18 | `crontab -l` 有 acme 行就以为会续期 | **条目存在 ≠ 会执行** |
| 19 | `journalctl -u crond` 查不到就以为没跑 | **真账本在 `/var/log/cron`** |
| 20 | `cron.deny` 0 字节以为禁止所有人 | **空白 = 全放行** |
| 21 | 建了探针 26 秒就查 | cron 只在**整分钟**触发，等 70 秒以上 |
| 22 | 写完 `log_format` 日志没变 | **必须挂 `access_log ... detail;`** |
| 23 | 限流返回 503 被监控当故障 | **`limit_req_status 429;`** |
| 24 | 以为 `nodelay` 能放更多请求通过 | **通过数恒为 `1 + burst`** |
| 25 | 以为 `burst` 是"允许突发几个" | 它是**队列容量**，超了直接拒 |
| 26 | 网页终端里命令带 `\n` 报 `/span` 错 | 转义被渲染成 HTML，**用空格分隔 + `echo` 换行** |
| 27 | `sed -i` 用行号插入 | **用内容匹配**，行号会被后续插入打乱 |

---

## 八、打脸台账（#81 ~ #96）

| # | 错误判断 | 实测真相 | 错因类型 |
|---|---|---|---|
| **#81** | 8 次三轮全 4:4 → 宣布"per-worker 假说被推翻" | 20 次 11:9/9:11，1 worker 后 10:10 | **样本量不足，验证据的手段错** |
| **#82** | "`-showcerts` 看不到根证书，正规站只显 2 层" | 显示 **3 层**，根被服务器一起发了 | **拿"规范应该"当"实际一定"** |
| **#83** | 命令里加 `2>/dev/null` 看证书链 | `depth=`/`Verify return code` 走 stderr **全被删了** | **工具用错，跑成功但证据为空** |
| **#84** | 押 LE 发 **2 层** | 实际 **4 层** | **拿旧知识当当前事实** |
| **#85** | 把 `YE1` 看成 `E6` | 截图明写 `CN = YE1` | **观察被记忆污染** |
| **#86** | 让 `tail acme.sh.log` | 文件不存在，acme 默认不写日志 | **假设默认行为当事实** |
| **#87** | 押 `cron.allow` 存在但没 root | allow 不存在，deny 空 | **拿旧案发现场套新现场** |
| **#88** | 押"tick 不出现是 journald 丢日志" | 日志十分钟二十条一条不缺 | **用假说给假说打补丁** |
| **#89** | 押 spool 文件 644 或 `-l 0` 关了日志 | 600 root:root，`CRONDARGS=` 空 | **穷举常见原因的惯性猜测** |
| **#90** | crond 从不重读 spool | tick.log 不存在，说明重读正常 | 拿一个观察推一个机制 |
| **#91** | acme 目录 mtime 没变 = 没执行 | **正常执行也不写文件** | 把"没变化"当"没发生" |
| **#92** | `36,38 17` 能验"单分钟+小时列表" | 那是分钟列表+单小时，测偏了 | 实验设计错位 |
| **#93** | 那行有隐形字符 | 重写后照样"不跑" | 为异常找解释 |
| **#94** | `> /dev/null` 导致不执行 | 10:16 那条带了 `/dev/null`，跑了 | **拿残缺日志推因果** |
| **#95** | 预测超限返回 **429** | 实际 **503**（nginx 默认） | **拿 RFC 当工具实际** |
| **#96** | 去掉 nodelay 后"全部 200、7 秒" | 实际 14 个 429、2.5 秒 | **理解错参数语义** |

**串起来是一条线**：

| 偏差类型 | 打脸 |
|---|---|
| 拿"应该"当"实际" | #82 #83 #95 |
| 拿"记忆/旧知识"当"当前事实" | #84 #85 #87 #89 |
| 证据不足时先给解释，而不是先取证据 | #86 #88 #90~#94 |
| 样本量/实验设计不对 | #81 #92 |
| 理解错参数语义 | #96 |

> **共同的解药只有一条：先跑命令，再开口。** 证据不足时，宁可再取一个观测点，也不要发明一个机制去圆它。

---

## 九、一句话收尾

> 这半个月两条主线，其实都在回答同一个问题：**"我看到的，是不是真的？"**
>
> 负载均衡那组数字（40:40、60:20、10:0）看着漂亮，真正的收获是 **8 次样本把自己骗了一次**——8 刚好能被 2 个 worker 整除，偏差自我抵消，换成 20 次立刻现形，改成 1 个 worker 精确 10:10。**样本量决定现象能不能显形，跟体重秤称头发一个道理。**
>
> 证书那一路更典型：自签 `subject == issuer`、HTTP2 老写法只 warn 不 error、`HTTP/2 501` 是后端不支持 HEAD、LE 发 4 张只用 3 张、`Root YE` 不在信任库才要交叉签名——**层数跟可信度无关，只看中间证书带没带、根在不在库里。**
>
> cron 那条案子则是彻底的失败复盘：五个绿色指标（is-active、ps、cron.d、crontab -l、手动执行）对一个红色事实（root 表从来没跑），根因是 **crond 把 62 天前的状态记在内存里**；而后来"两天白查"更冤——**真账本在 `/var/log/cron`，不是 `journalctl`**。
>
> 最后是限流的两个打脸：**默认 503 不是 429**、**`burst` 是队列长度不是突发配额**（通过数恒为 `1 + burst`）。加上日志里 `rt=2.481` 配 `urt=0.001`——**那 2.5 秒全花在 nginx 排队，后端一直是快的**，这一组数字就是"用户说慢但其实后端不慢"的标准答案。
