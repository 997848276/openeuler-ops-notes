# day48 · DNS 诊断四件套 + proxy_cache 三态 + 综合实战排障（2026-11-17 ~ 11-30 · 128）

> 对应手册 `openEuler命令解读与类比.md` **§六十二 ~ §六十四**。
> 三节一条线：**先分清"谁在解析"（DNS），再让缓存"可被观察"（proxy_cache），最后把前面七天的零件串成一条会出故障的真实链路（综合实战）**。
> 环境：128 / openEuler 24.03 / nginx 1.24.0 / SELinux **Enforcing**；DNS 靶子 `lhawy.cn`（→ 110.40.150.246）。

---

## 一、DNS 诊断四件套：dig / host / nslookup / getent（§六十二）

### 1.1 结论总表（10 项）

| # | 结论 |
|---|---|
| 1 | **`dig` 只走 DNS，不读 hosts**；`getent` 走 NSS（files→myhostname→resolve→dns） |
| 2 | **「程序连不上但 dig 正常」必须用 getent 验**，因为程序走的就是 NSS 这条路 |
| 3 | `nslookup` 的 **`Non-authoritative answer`** = 答案来自递归缓存，不是权威直出 |
| 4 | **`NOERROR` + `ANSWER: 0` + `AUTHORITY: SOA`** = 域名在、但没这类记录；`NXDOMAIN` = 域名根本不存在 |
| 5 | **www 不一定是 CNAME**，可以直接配 A（本例就是） |
| 6 | 各级 TTL 各存各的：A **600** / NS **43200** / SOA **30** / 根 **1614**（原始 518400）/ .cn **172800** |
| 7 | `SERVER: 183.60.82.98` 说明该机**没跑 stub resolver**，直接用 DHCP 下发的内网 DNS |
| 8 | `+trace` 从**根 13 台**起步 → `.cn` → 权威，完整迭代链 |
| 9 | `.cn` 有 **DS + RRSIG**、`lhawy.cn` 有 **NSEC3 + RRSIG** → 都启用了 DNSSEC |
| 10 | `getent ahostsv4` 三行 **STREAM/DGRAM/RAW** = 三种 socket 类型，**不是三条记录** |

**这十条里只有第 1、2 条是"分水岭"，其余都是读输出的细节。** 记住第 1 条，后面五条才有地方挂。

### 1.2 dig 基础输出：四看

```bash
dig lhawy.cn
```

真实回显（节选）：

```
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 27567
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; ANSWER SECTION:
lhawy.cn.		600	IN	A	110.40.150.246
;; Query time: 10 msec
;; SERVER: 183.60.82.98#53(183.60.82.98) (UDP)
```

**四看**：

| 看哪 | 值 | 含义 |
|---|---|---|
| `status` | `NOERROR` | 查询成功（**不代表有记录**，见 1.3） |
| `flags` | `qr rd ra` | qr=响应 / rd=我要递归 / ra=服务器支持递归 |
| `ANSWER` | `600 IN A 110.40.150.246` | `600` 是**剩余 TTL**（缓存后的值，非权威原始值） |
| `SERVER` | `183.60.82.98` | 你实际问的那台。**不是 127.0.0.53**，说明没跑 stub resolver |

🎯 类比：dig 的输出像**快递面单**——`status` 是「签收成功/失败」，`ANSWER` 是「里面是什么、还保鲜多久（TTL）」，`SERVER` 是「哪个站点发的」。

### 1.3 MX 空答案：NOERROR ≠ 有记录

```bash
dig lhawy.cn MX
```

```
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1
;; AUTHORITY SECTION:
lhawy.cn.	30	IN	SOA	adelaide.dnspod.net. freednsadmin.dnspod.com. ...
```

`status` 是 `NOERROR`，但 `ANSWER: 0`。含义是「域名存在，但**没有 MX 这类记录**」，权威用 SOA 兜底回答（TTL 30）。

| 场景 | status | ANSWER | 含义 |
|---|---|---|---|
| 域名在、有记录 | NOERROR | ≥1 | 正常 |
| **域名在、无此类型** | **NOERROR** | **0 + SOA** | 没配这条记录 |
| **域名不存在** | **NXDOMAIN** | 0 | 名字本身没有 |

⚠️ 坑位：**看到 NOERROR 就以为「没问题」是错的**，必须同时看 ANSWER 数量。

🎯 类比：你去银行问"有没有保险箱业务"，柜员说"我们银行在，但没这项业务"——**银行在（NOERROR）≠ 业务在（ANSWER≥1）**。

### 1.4 常用姿势与 TTL 实证

```bash
dig lhawy.cn +short          # 只出 IP：110.40.150.246
dig lhawy.cn NS              # 看权威：late/adelaide.dnspod.net（TTL 43200）
dig www.lhawy.cn             # 本例返回 A 记录 600，不是 CNAME
dig @223.5.5.5 lhawy.cn +short   # 指定 DNS 查（对比用）
dig @8.8.8.8  lhawy.cn +short   # 两个结果一致 = 解析无异常
```

**`www` 那条值得记**：返回的是 `A 600 110.40.150.246`，**不是 `CNAME lhawy.cn`**。说明「www 一定是 CNAME」是错觉——DNSPod 里直接给它配了独立 A 记录，两条记录指向同一 IP，但**不是别名关系**。

TTL 实证表（同一份输出里五个 TTL 五个值，就是"各级缓存各存各的"最直接证据）：

| 记录 | TTL | 现实含义 |
|---|---|---|
| A | **600** | 改 IP 后约 10 分钟全球生效 |
| NS（主域） | **43200 / 86400** | 12–24 小时 |
| SOA | **30** | 负答案只保鲜 30 秒 |
| 根 NS | **1614**（原始 518400） | 缓存剩余值 |
| .cn NS | **172800** | 48 小时 |

🎯 类比：换手机号——告诉朋友（A 记录 600 秒）十分钟就传遍；改身份证绑定（NS 43200 秒）得等一天；而"这人没这个号"这种否定消息（SOA 30 秒），三十秒后就过期，别人会重新来问。

### 1.5 `+trace`：迭代眼见为实

```bash
dig +trace lhawy.cn
```

真实回显（节选，按层）：

```
.			1614	IN	NS	a.root-servers.net.   ... （a~m 共 13 台）
;; Received 228 bytes from 183.60.82.98#53 in 1 ms

cn.			172800	IN	NS	a.dns.cn. ... e.dns.cn. / ns.cernet.net.
cn.			86400	IN	DS	33094 8 2 CCCF13ED...
;; Received 719 bytes from 198.41.0.4#53(a.root-servers.net) in 28 ms

lhawy.cn.		86400	IN	NS	late.dnspod.net. / adelaide.dnspod.net.
lhawy.cn.		21600	IN	NSEC3	...
;; Received 656 bytes from 2001:dc7:1000::1#53(d.dns.cn) in 6 ms

lhawy.cn.		600	IN	A	110.40.150.246
;; Received 115 bytes from 1.12.0.1#53(late.dnspod.net) in 3 ms
```

**三层看清了**：

1. 根（`.`）给的是 13 台根服务器 → 每站只指路
2. `.cn` 给的是 `lhawy.cn` 的 NS（dnspod）→ 又指一层
3. 最后由 `late.dnspod.net (1.12.0.1)` 直出 A 记录

**顺带发现的两件事**：

- 根 NS 的 TTL 是 **1614**，不是原始的 518400 → 这是**缓存剩余值**，别拿它当权威配置
- `.cn` 带 `DS + RRSIG`、`lhawy.cn` 带 `NSEC3 + RRSIG` → 两级都启用了 DNSSEC

耗时：根 1ms → .cn 28ms → 权威 3ms。**这就是一次完整的迭代查询。**

🎯 类比：问路——先问路口交警（根）"这条街谁管"，他指你去街道办（.cn），街道办再指你去物业（权威），物业才告诉你门牌号。`+trace` 就是把这三段问路全程录像。

### 1.6 ★ 核心实验：getent 走 NSS，dig 只走 DNS

```bash
echo "127.0.0.1 test.lhawy.cn" >> /etc/hosts
getent hosts test.lhawy.cn      # 127.0.0.1  test.lhawy.cn   ← 命中 hosts
dig test.lhawy.cn +short        # （空）                    ← 完全没读 hosts
sed -i '/test.lhawy.cn/d' /etc/hosts   # 复位
```

**这是本节的分水岭结论**：

| 命令 | 走哪条路 | 能证明什么 |
|---|---|---|
| `getent` | **NSS**（`/etc/nsswitch.conf` 决定顺序，hosts 最优先） | **程序实际会拿到什么** |
| `dig` | 只走 **DNS**（直接读 `/etc/resolv.conf`） | DNS 服务器答得对不对 |

⚠️ 排查口诀：**「程序连不上但 dig 正常」→ 用 getent 验，不要用 dig 验**。因为 curl / ssh / nginx 调的是 glibc 的 `getaddrinfo`，走的就是 NSS。

🎯 类比：`dig` 像**直接打电话问 114**；`getent` 像**先翻自己通讯录再问 114**——你朋友实际找你的方式，是后者。通讯录里写了"张三=127.0.0.1"，114 当然不知道，可你朋友打的就是 127.0.0.1。

### 1.7 nsswitch 顺序（含 myhostname 坑）

```bash
grep hosts /etc/nsswitch.conf
```

```
hosts:      files myhostname resolve [!UNAVAIL=return] dns
```

| 段 | 含义 |
|---|---|
| `files` | `/etc/hosts`，**最优先** |
| `myhostname` | 本机主机名（§廿七 的坑：会往 getent 结果里灌 `fe80::`） |
| `resolve` | systemd-resolved |
| `[!UNAVAIL=return]` | resolve 只要不是「不可用」就直接返回，不再往下查 |
| `dns` | 最后兜底 |

比预期长——OpenCloudOS 9 / RHEL9 默认就带 `myhostname` + `resolve`，不是老式的 `files dns`。

⚠️ 所以要查 IPv4 用 `getent ahostsv4`，避开 `myhostname` 灌进来的 `fe80::` 链路本地地址。

---

## 二、Nginx 06：proxy_cache 缓存（§六十三）

> 拓扑：`8008 静态后端` ← `8012 带缓存反代`（原有 8008/8010 lab 完全不动，新建独立 conf 文件）

### 2.1 结论总表（8 项）

| # | 结论 | 判据 / 一句话 |
|---|---|---|
| 1 | 缓存目录必须**预先手建** | 且属主要给 worker 用户 `nginx` |
| 2 | ★**SELinux `http_port_t` 决定能不能 listen** | 不在名单 → `bind() 13: Permission denied` |
| 3 | **`MISS → HIT` 是及格线** | HIT 时 `Date` 变、`Last-Modified` 不变 |
| 4 | ★**`proxy_cache_valid` 的 TTL 在写入时固化** | 改配置 + reload **不改存量条目** |
| 5 | `EXPIRED` = 有缓存但过期 | 回源并重写，紧接着再打是 `HIT` |
| 6 | ★**`use_stale` = 后端挂了还吐旧页面** | `200 OK` + 旧 `Last-Modified` + `STALE` |
| 7 | 缓存文件 = **md5 + `levels=1:2`** | 倒数第 1 位 = 一级目录，倒数 2~3 位 = 二级 |
| 8 | 缓存里**没有原文件名** | 32 位 md5、无扩展名、`608` 字节 |

### 2.2 最小可用配置：先给对目录属主

缓存目录（**必须先建，且属主是 nginx**）：

```bash
sudo mkdir -p /var/cache/nginx/proxy_cache
sudo chown -R nginx:nginx /var/cache/nginx
```

`sudo mkdir` 建出来是 `root:root`，而 worker 以 `nginx` 用户跑 —— **谁写，就把目录给谁**。

配置（`/etc/nginx/conf.d/proxy_cache_lab.conf`）：

```nginx
proxy_cache_path /var/cache/nginx/proxy_cache
                 levels=1:2
                 keys_zone=lab_cache:10m
                 max_size=100m
                 inactive=60m
                 use_temp_path=off;

server {
    listen 8012;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8008;
        proxy_set_header Host $host;
        proxy_cache lab_cache;
        proxy_cache_key $scheme$request_method$host$request_uri;
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;
        proxy_cache_lock on;
        add_header X-Cache-Status $upstream_cache_status always;
    }
}
```

**`proxy_cache_path` 四个参数：**

| 参数 | 作用 | 容易理解错的地方 |
|---|---|---|
| `levels=1:2` | 目录分层（1 字符 + 2 字符） | 缓存文件不叫 `index.html`，叫 md5 串 |
| `keys_zone=lab_cache:10m` | 10MB **共享内存**，存 key 与元数据 | 1MB ≈ 8000 key，**这是索引不是内容** |
| `max_size=100m` | 磁盘上限 | 满了删最久未访问的（LRU） |
| `inactive=60m` | 60 分钟没被访问就删 | ⚠️ 不是"过期"！与 `proxy_cache_valid` 两本账 |

**`use_temp_path=off`**：临时文件直接写缓存目录，避免跨文件系统复制。

**五条核心指令：**

| 指令 | 作用 |
|---|---|
| `proxy_cache lab_cache` | 启用哪个缓存区 |
| `proxy_cache_key` | 取件码，默认 `$scheme$request_method$host$request_uri` |
| `proxy_cache_valid 200 302 10m` | 哪类状态码存多久 |
| `proxy_cache_lock on` | 同一 key 只放一个请求回源，防缓存穿透并发 |
| `add_header X-Cache-Status ... always` | 唯一的"眼睛"，**没有它就全靠猜** |

🎯 类比：`keys_zone` 是**驿站货架上的标签本**（写取件码→格子号），`max_size` 是**仓库总面积**，`inactive` 是**多久没人取的包裹就清走**，`proxy_cache_valid` 是**面包的保质期**。四件事互不相干，最容易混的是后两个。

### 2.3 ★ SELinux `http_port_t`：bind 13 的真凶

**现象：三个事实互相打架。**

```
nginx -t  → syntax is ok / test is successful
reload    → 无输出（systemctl 认为成功）
ss :8012  → 什么都没有
curl      → curl: (7) Failed to connect ... Couldn't connect to server
```

**诊断三连：**

```bash
sudo nginx -T 2>/dev/null | grep -n "listen 8012"        # 有输出 → 配置加载了
sudo systemctl status nginx --no-pager | head -15        # ExecReload=/bin/kill -s HUP $MAINPID
sudo tail -20 /var/log/nginx/error.log
```

**真凶在这里：**

```
2026/11/25 14:22:19 [emerg] 2183#0: bind() to 0.0.0.0:8012 failed (13: Permission denied)
```

**`13 = EACCES` 在这里是 SELinux，不是文件权限位**（对比 Ubuntu 上 `13` 多半是 Unix 权限）。

**为什么 8008 能听、8012 不能：**

```bash
sudo semanage port -l | grep http_port_t
```

```
http_port_t  tcp  80, 81, 443, 488, 8008, 8009, 8443, 9000
```

8012 **不在名单里** → `httpd_t` 域不允许 bind → 内核返回 EACCES。

**正解：**

```bash
sudo semanage port -a -t http_port_t -p tcp 8012
sudo systemctl reload nginx
sudo ss -lntp | grep ':8012 '
```

**为什么 `-t` 和 `reload` 都不报错？**

| 动作 | 只做了什么 | 所以 |
|---|---|---|
| `nginx -t` | 查语法与配置解析，**不实际 bind** | 能过 |
| `systemctl reload` | 把 HUP 发给 master，**不问后来成功没** | 显示 status=0 |
| master 收到 HUP | 尝试 bind 8012 → 被 SELinux 拒 → **保住旧配置继续跑** | 8012 静默消失 |

这就是「**reload 返回 0 ≠ 生效**」最干净的一例。

🎯 类比：小区门禁名单上没有你的车牌，你车开到闸机前系统不抬杆（`bind` 失败）；保安亭记录本上写着"已放行"（`reload` 返回 0），但闸机就是没动。**你只问保安，永远查不出为什么车没进去——得去看闸机日志。**

### 2.4 MISS → HIT：及格线

```bash
curl -I 127.0.0.1:8012
curl -I 127.0.0.1:8012
```

**真实回显（两次）：**

```
第一次：X-Cache-Status: MISS      Date: Wed, 25 Nov 2026 06:25:02 GMT
第二次：X-Cache-Status: HIT       Date: Wed, 25 Nov 2026 06:25:10 GMT
两次都：Last-Modified: Sun, 01 Nov 2026 04:47:13 GMT
```

**判读的关键不是只有状态码，还有两个时间戳：**

- `Date` **每次都新** —— nginx 生成这次响应的时间
- `Last-Modified` **纹丝不动** —— 后端文件的属性，早被一起存进缓存

第二次能吐出 11 月 1 日那个老时间戳，就是"**没回源**"的铁证。

🎯 类比：`Date` 是"今天几点给你打的包"，`Last-Modified` 是"这货哪天生产的"。HIT 的时候打包时间变了、生产日期没变——说明**没去工厂，是从仓库直接发的**。

### 2.5 EXPIRED 与 TTL 固化（今天唯一栽的一下）

把有效期改成 5 秒：

```bash
sudo sh -c "sed -i 's/302 10m/302 5s/' /etc/nginx/conf.d/proxy_cache_lab.conf"
sudo nginx -t && sudo systemctl reload nginx
sleep 10
curl -I 127.0.0.1:8012
```

**结果：还是 `HIT`，不是 `EXPIRED`。**

**根因：`proxy_cache_valid` 定的 TTL 在「内容写进缓存那一刻」就固化在缓存条目里**，不是每次请求现读配置。

| 改的是 | 影响的 |
|---|---|
| `proxy_cache_valid ... 5s` | **以后新写入**的条目 |
| 缓存里那条老条目 | 诞生时记的 `10m`，仍按 10 分钟算 |
| `reload` | 不会去改已有条目的 TTL |

**一句话：改配置管的是"未来的缓存"，不管"已经躺在里面的缓存"。**

**正解：清空缓存文件，让新规则从零生效。**

```bash
sudo find /var/cache/nginx/proxy_cache -type f -delete
curl -I 127.0.0.1:8012          # MISS（按新 5s 写入）
sleep 10
curl -I 127.0.0.1:8012          # EXPIRED
curl -I 127.0.0.1:8012          # HIT（新条目 5s 内）
```

**真实回显（循环连打三次）：**

```
X-Cache-Status: EXPIRED
X-Cache-Status: HIT
X-Cache-Status: HIT
```

⚠️ 一个细节：改成 5s 后**手敲两条命令必然撞上过期**——人手输入间隔常达 6 秒 > 5 秒。所以第一次手敲会看到连续两个 `EXPIRED`（`06:28:15` → `06:28:21`，正好 6 秒）。要看 `HIT`，必须用循环把间隔压到毫秒级：

```bash
sleep 6
for i in 1 2 3; do curl -sI 127.0.0.1:8012 | grep -i x-cache; done
```

🎯 类比：面包保质期是印在包装袋上的。你在店里改了"本店保质期 5 分钟"的牌子，货架上那袋还是按出厂印的日期算。

### 2.6 ★ STALE：后端挂了还能吐旧页面

做法：把上游指到一个**无监听端口 9999**，并开 `use_stale`：

```nginx
proxy_pass http://127.0.0.1:9999;
proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -I 127.0.0.1:8012
```

**真实回显：**

```
HTTP/1.1 200 OK
Date: Wed, 25 Nov 2026 06:30:02 GMT
Content-Length: 16
Last-Modified: Sun, 01 Nov 2026 04:47:13 GMT      ← 11 月 1 日的旧内容
X-Cache-Status: STALE
```

**上游 9999 连都连不上，nginx 还是给了 `200 OK`，吐的是 11 月 1 日那版旧内容。**

对比：**没配 `use_stale` 的话，这一发必然是 `502`**（§五十五：502 = 上游全连不上）。

| 场景 | 用户看到 |
|---|---|
| 无 use_stale | `502 Bad Gateway` |
| 有 use_stale | 旧内容的 `200 OK`（降级） |

**这是"降级"，不是"冗余"** —— 后端并没有被救活，只是用户看到旧页面而不是错误页。

🎯 类比：菜市场今天关门了，小卖部冰柜里还有昨天的货，先拿给你吃，总比让你饿着强。**但别对外说"菜市场没关"——它真关了。**

### 2.7 `levels=1:2` 的 md5 目录映射

```bash
sudo ls -lR /var/cache/nginx/proxy_cache
```

**真实回显：**

```
/var/cache/nginx/proxy_cache:
drwx------ 3 nginx nginx 4096 Nov 25 14:25 b

/var/cache/nginx/proxy_cache/b:
drwx------ 2 nginx nginx 4096 Nov 25 14:25 ce

/var/cache/nginx/proxy_cache/b/ce:
-rw------- 1 nginx nginx 608 Nov 25 14:25 4fa87b54b822567528e8974c5746aceb
```

**映射规则（看文件名后三位）：**

```
4fa87b54b822567528e8974c5746aceb
                              ↑↑↑
                          倒数3位 = ceb
```

- **倒数第 1 位 `b`** → 一级目录 `b`
- **倒数第 2~3 位 `ce`** → 二级目录 `ce`

所以文件落在 `b/ce/` 下。`levels=1:2` 最多产生 16 × 256 = 4096 个目录。

**缓存文件是 32 位 md5、无扩展名、608 字节** —— 里面找不到任何 `index.html`。缓存不是原文件的副本，而是带元数据的二进制序列化。

🎯 类比：快递驿站不按收件人名字摆包裹，而是按取件码末几位分货架——你要找的快件，名字在系统里（`keys_zone`），柜子在 md5 目录里。

---

## 三、Nginx 07 综合实战：把七天的零件串成一条会坏的链路（§六十四）

> 拓扑：`8008 静态后端` ← `8010 反代+限流+日志`、`8012 缓存反代`（三入口并联，全指 8008）

### 3.1 侦察：三个端口都在，8010 却在吐 502/504

```bash
ss -tnlp | grep -E ':(8008|8010|8012)'
```

```
LISTEN 0 511  0.0.0.0:8008
LISTEN 0 511  0.0.0.0:8010
LISTEN 0 511  0.0.0.0:8012
```

三个端口全在监听（`Send-Q 511` = 监听队列 backlog，不是积压），但压 8010 时：

```
Failed requests: 995（Length: 995）
Non-2xx responses: 1000
Requests per second: 82.93
```

**回显解读**：`Non-2xx = 1000` 说明 1000 个请求**一个 200 都没有**，全是错误页。`RPS 82.93` 看着还行，但 99.5% 失败率下这个数字**没有任何意义**。

🎯 类比：体检单上心率 82 是正常的，但旁边写着"1000 项指标 995 项异常"——只看心率等于自欺。

### 3.2 ★ 504 → 502 的定位：单次 curl vs for 连打

```bash
curl -i http://127.0.0.1:8010/
# HTTP/1.1 504 Gateway Time-out

for i in 1 2 3 4 5; do curl -o /dev/null -s -w '%{http_code} ' http://127.0.0.1:8010/; done; echo
# 504 502 502 502 502
```

**回显解读**：第一个 504（等超时），后面全 502（秒拒）。这两个码一起冒出来，就是七个码里最该记的一对：

| 码 | 含义 | 快慢 |
|---|---|---|
| 502 | 上游**连不上**（RST/拒连） | 秒回 |
| 504 | 上游连上了但**一直不回**（等超时） | 慢 |

**机制**：`upstream` 里两个 server 都带 `max_fails=2 fail_timeout=10s`（熔断开关）。第一个请求发过去没人应 → 等超时 → **504**；两个后端各失败 2 次后被标记"下线" 10 秒，这 10 秒内 nginx 发现"一个可用后端都没有" → 直接 **502**。

🎯 类比：打电话给一个没人接的号码——第一次你等满响铃（504），之后你干脆不打了直接挂断（502）。

### 3.3 根因：proxy_pass 指向了挂掉的 254

```bash
curl -i http://127.0.0.1:8008/
# HTTP/1.1 200 OK
# Content-Length: 16
# <h1>lab ok</h1>

sudo grep -nE 'proxy_pass|upstream|server ' /etc/nginx/conf.d/proxy-lab.conf
# 1:upstream backend_pool {
# 2:    server 192.168.252.254:8001 max_fails=2 fail_timeout=10s;
# 3:    server 192.168.252.254:8002 max_fails=2 fail_timeout=10s;
# 11:    proxy_pass http://backend_pool;
```

**回显解读**：8008 自己健健康康返回 `lab ok`（16 字节），但 8010 的 `proxy_pass` 指的根本不是 8008，而是 **254 的 8001/8002**——这是 11/4 双机权重实验留下的配置，254 现在关了机，所以 8010 只能吐 502/504。

**核心教训（显示≠事实）**：端口在听 ≠ 服务在应；本机后端好好的 ≠ 反代一定指向它。**昨天验过 ≠ 今天还在**——动手前先 `curl` 探现状，别假设。

🎯 类比：你家水管没坏、水厂也有水，可你家的水表接到的是**隔壁已经停水那栋楼**。查自家水龙头、查水厂，都查不出问题，只能去看**管子接去哪了**。

### 3.4 修复：备份 + sed + reload

```bash
sudo cp /etc/nginx/conf.d/proxy-lab.conf /etc/nginx/conf.d/proxy-lab.conf.bak
sudo sed -i 's#proxy_pass http://backend_pool;#proxy_pass http://127.0.0.1:8008;#' /etc/nginx/conf.d/proxy-lab.conf
sudo nginx -t
# nginx: configuration file ... test is successful
sudo systemctl reload nginx
curl -i http://127.0.0.1:8010/
# HTTP/1.1 200 OK ... <h1>lab ok</h1>
```

**回显解读**：三个动作对应三条规矩——

1. `cp ... .bak`：改配置前先留后路，权重实验随时能恢复。
2. `sudo nginx -t`：**128 红线**——非 root 跑 `nginx -t` 会报 `open() "/run/nginx.pid" failed (13: Permission denied)`，那是权限不是配置错。
3. `systemctl reload nginx` **无输出 = 正常**，但无输出 ≠ 生效，最后那行 `curl` 的 200 才是真验收。

⚠️ `sed` 里用 `#` 当分隔符，是为了不让路径里的 `/` 去转义——**换分隔符比堆反斜杠干净**。

### 3.5 加限流 + 日志（`<<'EOF'` 引号坑）

```nginx
limit_req_zone $binary_remote_addr zone=lab_limit:10m rate=1r/s;
log_format lab_log '$remote_addr [$time_local] "$request" $status $body_bytes_sent "$http_user_agent"';

server {
    listen 8010;
    access_log /var/log/nginx/lab8010.access.log lab_log;
    location / {
        limit_req zone=lab_limit burst=3 nodelay;
        proxy_pass http://127.0.0.1:8008;
        # proxy_set_header ... 原样保留
    }
}
```

用 `sudo tee ... <<'EOF'` 覆盖时，**`EOF` 必须带单引号**。文件里全是 `$host`、`$status`、`$remote_addr` 这类 nginx 变量，若写成 `<<EOF`（不带引号），shell 会把它们当自己的变量**展开成空**。

⚠️ 坑位：变量被展开成空不会报错，`nginx -t` 照样绿——**等你去看日志发现全是空字段，才知道配置在写文件那一刻就废了**。

### 3.6 限流验证：通过数恒 = 1 + burst

```bash
for i in $(seq 1 8); do curl -o /dev/null -s -w '%{http_code} ' http://127.0.0.1:8010/; done; echo
# 200 200 200 200 503 503 503 503
sudo tail -8 /var/log/nginx/lab8010.access.log
# "GET / HTTP/1.1" 200 16  "curl/8.4.0"    (×4)
# "GET / HTTP/1.1" 503 197 "curl/8.4.0"    (×4)
```

**回显解读**：`rate=1r/s burst=3 nodelay` → 通过数恒等于 **1 + burst = 4**，一个不多一个不少。日志里两组数字是钥匙：

- **200 的 `16`** = 后端 `lab ok` 的真实长度
- **503 的 `197`** = nginx 默认 503 错误页的长度

这两组长短不一的响应体，正好解释了 3.1 里 ab 的 `Length: 995 failed`——ab 拿第一个响应当"标准长度"，后面长度对不上就判 Length 失败。

🎯 类比：门口保安的规矩是"一次放 1 个 + 缓冲区站 3 个"，第 5 个人来直接说"满了"。**通过数永远是 4，跟来的总人数无关**——这就是 `burst` 是"队列长度"而不是"突发配额"的直接证据。

### 3.7 缓存三态 + 5s 手敲撞过期

```bash
curl -sI http://127.0.0.1:8012/ | grep -i 'x-cache-status'
# X-Cache-Status: MISS
curl -sI http://127.0.0.1:8012/ | grep -i 'x-cache-status'
# X-Cache-Status: EXPIRED
for i in 1 2 3; do curl -sI http://127.0.0.1:8012/ | grep -i 'x-cache-status'; done
# EXPIRED / HIT / HIT
```

**回显解读**：两次手敲 curl 之间隔了 >5 秒，TTL 到期 → `EXPIRED`（不是 `HIT`）。这**不是错**，是 §六十三「5s TTL 手敲必撞过期」的活复现。用 for 循环把间隔压到毫秒级，才看到 `HIT`。

### 3.8 ★ 压测：假数据 vs 真达标（RPS 涨 338 倍）

```bash
ab -n 1000 -c 10 http://127.0.0.1:8012/
```

```
Time taken for tests:   0.036 seconds
Failed requests:        0
Requests per second:    28018.27 [#/sec] (mean)
Document Length:        16 bytes
```

| 指标 | 早上（8010 指向坏后端） | 现在（8012 缓存命中） |
|---|---|---|
| 耗时 | 12.058 秒 | **0.036 秒** |
| Failed | 995 | **0** |
| RPS | 82.93 | **28018.27** |

**回显解读**：RPS 涨了 **338 倍**、失败从 995 降到 0，原因就一个字——**缓存**。早上每个请求都卡在"等 254 超时"上；现在 for 循环先预热了缓存，ab 的 1000 个请求全部命中缓存、压根不碰 8008，36ms 打完。

**压测的唯一正确姿势**：先看 `Failed requests = 0` 且 `Non-2xx = 0`，**再谈 RPS**。`Failed` 不为 0 时，RPS 再高也是假数据。

🎯 类比：食堂窗口前排队 1000 人，10 分钟全打完——不是厨师快，是**每人只发一个已经装好的盒饭**（缓存）。要问厨师到底多快，得让他现炒（MISS 打后端）。

---

## 四、坑位速查（17 条）

### 4.1 DNS（6 条）

| # | 现象 | 正解 |
|---|---|---|
| 1 | 看到 `NOERROR` 就以为没问题 | 必须同时看 `ANSWER` 数量，0 + SOA = 没这类记录 |
| 2 | 分不清"没记录"和"没域名" | `NOERROR + ANSWER 0` = 名字在无此类型；`NXDOMAIN` = 名字不存在 |
| 3 | `getent hosts` 结果里混进 `fe80::` | `myhostname` 段灌的 → 用 `getent ahostsv4` |
| 4 | 拿 `dig` 验"程序能不能解析" | `dig` 不读 hosts → 用 `getent` 验 |
| 5 | `+short` 无输出以为命令失败 | MX/NS 没配记录时就是返回空，不是报错 |
| 6 | `/etc/hosts` 实验没复位 | 必须 `sed -i '/xxx/d'` 删净，否则后患 |

### 4.2 proxy_cache（7 条）

| # | 现象 | 正解 |
|---|---|---|
| 7 | `bind() ... (13: Permission denied)` | SELinux `http_port_t` 不含该端口 → `semanage port -a -t http_port_t -p tcp 8012` |
| 8 | `nginx -t` 过了、`reload` 无输出、端口却不在 | `-t` 不 bind；`reload` 只发 HUP 不问结果 → **必查 `error.log` + `ss`** |
| 9 | 改了 `proxy_cache_valid`，行为没变 | **TTL 写入时固化**，老条目按老配置走 → 先清缓存文件 |
| 10 | 5s 有效期下连续两次 `EXPIRED` | 手敲间隔 > 5s，不是配置错 → 用 `for` 循环压到毫秒 |
| 11 | 缓存目录建了还报错 | `sudo mkdir` 出来是 `root:root` → `chown nginx:nginx` |
| 12 | `X-Cache-Status` 在 404/502 上看不到 | `add_header` 少了 `always` |
| 13 | 后端挂了只看到 502 | 没配 `proxy_cache_use_stale` |

### 4.3 综合实战（4 条）

| # | 现象 | 正解 |
|---|---|---|
| 14 | 压测 `Non-2xx = 1000`、`Length: 995 failed` | 反代上游坏了（502/504），先 `curl -i` 看真码，别信 RPS |
| 15 | `nginx -t` 报 `open() "/run/nginx.pid" failed (13)` | 非 root 跑 → 加 `sudo`（128 红线） |
| 16 | `reload` 无输出但没生效 | 无输出≠生效，`curl` 的 200 才是验收 |
| 17 | 手敲两次 curl 都是 `EXPIRED` | 间隔 >5s 撞 TTL，用 for 循环压到毫秒级 |

---

## 五、打脸台账

### 5.1 编号记录 #97（§六十二）

| 我说了什么 | 实际 | 错因 |
|---|---|---|
| 「www 若有 CNAME 会显示」 | **是 A 记录，不是 CNAME** | 拿「常见做法」当「必然配置」 |
| 「nsswitch 应该是 `files dns`」 | `files myhostname resolve [!UNAVAIL=return] dns` | 拿老发行版的默认值套新系统 |

**两次都是同一类错：把「记忆里的默认值」当「这台机器的实际值」，而不是先 `cat` 一眼。**

### 5.2 两处未编号的预期偏差

| 场景 | 我以为 | 实际 | 归类 |
|---|---|---|---|
| 改 `proxy_cache_valid` 为 5s 后 reload（§六十三） | 存量缓存条目立刻按 5s 过期 | 仍按写入时的 `10m` 走，两个 `HIT` | **理解错"配置生效范围"**：配置只管未来，不管存量 |
| 直接读 8010 的 RPS 82.93（§六十四） | 性能还行 | 1000 个请求 995 个失败，RPS 无意义 | **证据顺序错**：先看失败数，再看吞吐 |

> 这两处当时都按"实验现象"记了，没编号。**但错误性质跟 #97 一样：都是在证据到手之前先给了一个解释。**

---

## 六、一句话收尾

> 「这三天三节，表面上是一个 DNS 命令、一个缓存模块、一次排障，骨子里是同一件事：**搞清楚你手里的工具"走的是哪条路"，以及"你看到的绿是不是真的绿"。**
>
> DNS 那节的分水岭全在 `/etc/hosts` 那个实验里：同一台机器，`getent` 拿到 `127.0.0.1`、`dig` 拿到空——**一个信 hosts，一个不信**。所以线上遇到"程序连不上、dig 却正常"，第一反应不该是再 dig 一次，而是 `getent ahostsv4` 看一眼**程序眼里的世界**。
>
> proxy_cache 那节最值钱的是**两本账别混、两个动作别信**。两本账：`proxy_cache_valid` 管新鲜度、`inactive` 管生存期；两个动作：`nginx -t` 只查语法不 bind，`reload` 只发 HUP 不问结果——所以 `bind failed (13)` 那行只躺在 `error.log` 里，系统其它地方全绿。而 SELinux 这个 13，本质是**端口白名单**：`http_port_t` 里没有 8012，内核就不让 nginx 抬杆，8008 能听纯粹是"刚好在名单里"。`STALE` 则把"降级"和"冗余"分开了——上游连不上还给 200，吐的是 11 月 1 日的旧页，**后端没被救活，只是用户没看到错误页**。
>
> 综合实战练的不是新指令，是**排障的顺序**。端口在听、后端健康、配置 `-t` 通过——三样全绿，8010 照样吐 502/504，因为 `proxy_pass` 指向了另一台已经关机的机器。`ss` 说端口在、`curl` 说后端活、`nginx -t` 说语法对，但**没有一条告诉你"它指到了哪"**，只有 `grep proxy_pass` 加一次实测把真相抖出来。压测也一样：RPS 82.93 配 995 失败，和 RPS 28018 配 0 失败，中间差的不是性能，是**先让 `Failed=0` 再谈吞吐**这条纪律。」
