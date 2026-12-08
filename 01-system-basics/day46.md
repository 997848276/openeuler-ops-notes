# day46 · 调优双写 + 自启验收 + Nginx 01/02（2026-10-26 ~ 11-04 · 128 oe-base ↔ 254 oe-docker）

> 对应手册 `openEuler命令解读与类比.md` **§五十三 / §五十四 / §五十五**。
> 这段时间两块主线：**128 上的服务真相（谁在跑、谁自启、谁在偷偷改内核）**，和 **Nginx 从静态站点走到反向代理**。

---

## 一、调优服务双写：atuned 和 tuned 在同一条路上抢方向盘

### 1.1 先问"谁最胖"

```bash
ps -eo pid,ppid,rss,etime,args --sort=-rss | head -6
```

```
  PID  PPID   RSS     ELAPSED  COMMAND
 1218     1 148364    01:12:33 /usr/bin/python3 /usr/libexec/atuned/analysis/app_engine.py
 1152     1  41208    01:12:33 /usr/sbin/atuned
  987     1  38916    01:12:33 /usr/sbin/tuned -l -P
```

| 项 | 读法 |
|---|---|
| **`RSS` 单位是 KiB** | `148364` KiB ÷ 1024 = **144.8 MiB**，不是 148 MB |
| **`PPID=1`** | 被 init 收养 → **常驻守护进程**，不是一次性脚本 |
| `etime` | 运行时长，和系统启动时间对齐 = 开机就起来了 |

`atune-engine` 是 openEuler 自研 A-Tune 的分析引擎，**正常组件，别杀**。

### 1.2 atuned 套错了档

```bash
sudo atune-adm list
sudo atune-adm info web-nginx-http-long-connection
```

```
- Active Profile: web-nginx-http-long-connection
```

```bash
sudo grep -vE '^\s*#|^\s*$' /etc/atuned/atuned.cnf
```

```
[system]
disk = sda
```

**两处错位**：

| 维度 | 配的是什么 | 实际情况 |
|---|---|---|
| **业务模型** | `web-nginx-http-long-connection` | **128 根本不跑 nginx**（当时） |
| **磁盘对象** | `disk = sda` | **业务盘在 sdb + sdc**（`data_lv` 25G） |

> **数据与模型双错位**：档位按"长连接 web 服务"调，盘按系统盘调，两样都对不上这台机器。

### 1.3 tuned 也在跑，两边重叠

```bash
tuned-adm active
```

```
Current active profile: virtual-guest
```

**atuned 和 tuned 都 active，都会写 `net.*` / `vm.*` 这些内核参数。**

```bash
sysctl net.core.somaxconn vm.swappiness
```

**谁后写谁生效，账面看不出来**——两个服务各自认为自己是权威。

⚠️ **坑位**：**别同时开两个调优服务。** 排查"参数为什么和我设的不一样"时，`sysctl` 只能看到结果，看不到是谁写的。要么 `atuned`，要么 `tuned`，留一个。

### 1.4 `atune-adm` 为什么必须 sudo

```bash
$ atune-adm list
bash: /usr/bin/atune-adm: Permission denied
$ echo $?
126
$ ls -l /usr/bin/atune-adm
-r-xr-x---. 1 root root 12634112 /usr/bin/atune-adm
```

| 观察 | 含义 |
|---|---|
| `-r-xr-x---` | 属主**连 w 都没有**，属组是 **root 不是 atune** |
| **`rc=126`** | **能找到文件但没有执行权**（`127` 才是"没这个命令"） |
| 12.6 MB | Go 静态编译，单文件不依赖动态库 |

**正解：只加 sudo，不要改权限位。** 放开 `o+x` 等于把"调内核参数"的权力发给本地所有用户。

⚠️ **坑位**：`126` = 不能执行 / `127` = 命令不存在 / `1` = 跑了但失败。**三个码三个意思。**

---

## 二、开机自愈验收：四个判据缺一不可

### 2.1 先对单元名，别信记忆

```bash
systemctl list-unit-files | grep -iE 'isula|node-exporter|zabbix'
```

```
isula-node-exporter.service   enabled
isula-zbx-agent2.service      enabled
node-exporter-autostart.service enabled
```

```bash
sudo systemctl is-enabled isula-guard.service
```

```
Failed to get unit file state for isula-guard.service: No such file or directory
```

> **`not-found` 只证明"没这个名字"，不证明"你没做过这件事"。**

### 2.2 三个"看起来好了"的假象

| 命令 | 回显 | 为什么是假象 |
|---|---|---|
| `systemctl status xxx` | `active (exited)` | **打卡记录**，不是在职证明（`RemainAfterExit=yes` 记历史） |
| `isula inspect <id> \| grep -A5 RestartPolicy` | `"Name": "no"` | **字段存在 ≠ 功能生效**，iSula 真没有自启策略 |
| `isulad` 的 `Restart=on-failure` | — | 那是**守护进程**的，跟容器无关 |

**容器死活只有一个判据**：

```bash
sudo isula ps
```

### 2.3 两个同名单元，强的那个才算数

```bash
systemctl cat node-exporter-autostart.service
```

```
ExecStart=/usr/bin/isula start node-exporter
```

> `isula start` 只能"启动已存在的容器"，**容器被删了就救不回来**。
> 真正的自启单元用的是 `Type=oneshot` + `RemainAfterExit=yes` + `Requires=isulad` + **幂等 ensure 脚本**。

**多出来的 `node-exporter-autostart` 是弱版重复，删。**

### 2.4 `du ... && ...` 的沉默

```bash
du -sh /tmp/day-backup-1025 2>/dev/null && ls /tmp/day-backup-1025 | wc -l
rm -rf /tmp/day-backup-1025
```

**两条命令、两行空白。** 原因不是"删成功了"，是：

1. 目录在**重启时就没了**（`/tmp` 重启即清）
2. `du` 报错 → 被 `2>/dev/null` 吞 → 返回非 0 → **`&&` 后面的 `ls` 根本没跑**
3. `rm -rf` 对不存在的目录**一声不响**

> **`2>/dev/null` 把错误藏起来的同时，也把证据藏了。**

**验收姿势**：

```bash
if [ -d /tmp/day-backup-1025 ]; then du -sh /tmp/day-backup-1025; else echo "目录不存在"; fi
rm -rf /tmp/day-backup-1025; echo "rc=$?"
```

---

## 三、Nginx 01：静态站点、配置漂移、日志切割

### 3.1 三个进程共享一个 socket

```bash
ps -ef | grep nginx | grep -v grep
```

```
root  2197  1     nginx: master process /usr/sbin/nginx
nginx 2198 2197   nginx: worker process
nginx 2199 2197   nginx: worker process
```

```bash
sudo ss -lntp | grep ':80 '
```

```
LISTEN 0 511      0.0.0.0:80   0.0.0.0:*  users:(("nginx",pid=2199,fd=9),("nginx",pid=2198,fd=9),("nginx",pid=2197,fd=9))
LISTEN 0 511         [::]:80      [::]:*  users:(("nginx",pid=2199,fd=10),("nginx",pid=2198,fd=10),("nginx",pid=2197,fd=10))
```

| 观察 | 结论 |
|---|---|
| 两条 LISTEN | **IPv4 一条、IPv6 一条**，不是重复监听 |
| 同一行三个 pid **同 fd** | **共享**同一个 socket（master bind+listen，fork 后 worker 继承） |
| `fd=9 / 10` | 端口专用；**`fd=6` 是日志文件**，别当成 socket |

**推论**：

- 杀 worker **不释放端口**（端口是 master 的）
- `reload` 只换 worker，**master PID 不变**，所以不中断连接
- master 是 `root`（拿特权端口），worker 是 `nginx`（降权干活）

### 3.2 `-v` 和 `-V` 差一整份模块账

```bash
nginx -v     # nginx version: nginx/1.24.0
nginx -V     # 版本 + 编译器 + OpenSSL + configure arguments（全部编译参数）
```

**从一个 `-V` 里能读出三件事**：

| 参数 | 含义 |
|---|---|
| `--with-http_stub_status_module` | 能开状态页 |
| `--with-stream` | 支持四层 TCP/UDP 反代 |
| `-fstack-protector-strong` / `_FORTIFY_SOURCE=2` / `-Wl,-z,relro -Wl,-z,now` | **发行版安全加固标配** |

**静态 vs 动态只看一个词**：

| 写法 | 结果 | 用法 |
|---|---|---|
| `--with-xxx_module` | 编进二进制 | 开箱即用，写 `load_module` 会报 already built in |
| **`--with-xxx_module=dynamic`** | 独立 `.so` | **必须** `load_module` 才生效 |

`--with-compat` 不在时，第三方模块报 `not binary compatible`——**不是模块坏了，是编译参数没对齐。**

### 3.3 `tr ' ' '\n'` 会把参数拆坏

```bash
nginx -V 2>&1 | tr ' ' '\n' | grep 'with-cc-opt'
```

```
--with-cc-opt='-O2          ← 断了
```

因为值本身含空格：`--with-cc-opt='-O2 -g -pipe -Wall ...'`。

**`tr` 是字符级替换，不认识引号。** 正解按"参数开始标记"切：

```bash
nginx -V 2>&1 | sed 's/ --/\n--/g' | grep -E '^--with' | wc -l
# 或只抓参数名，不碰值
nginx -V 2>&1 | grep -oE '\--with-[a-z0-9_]+(=dynamic)?' | sort
```

### 3.4 配置漂移：`nginx -t` 通过但 404

```bash
$ curl -I http://192.168.252.128:8008/
HTTP/1.1 404 Not Found
$ sudo nginx -t
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

`conf.d/ansible-lab.conf` 里 `root /usr/share/nginx/html/lab;`，而：

```bash
ls -ld /usr/share/nginx/html/lab
# ls: cannot access ...: No such file or directory
```

**`nginx -t` 检什么、不检什么**：

| 检查项 | `-t` |
|---|---|
| 括号配对、分号、指令拼写 | ✅ |
| `include` 的文件存在 | ✅ |
| `ssl_certificate` 指向的文件 | ✅ |
| **`root` 目录是否存在** | ❌ |
| **`index` 文件是否存在** | ❌ |
| **后端 upstream 活不活** | ❌ |
| **防火墙放没放行** | ❌ |

**建目录后即 200，而且不用 reload**——`root` / `index` 是**每请求实时读**的。

**返回码语义**：`404` 文件不存在（root 指错也走这条）｜`403` 权限不够或没 index｜`502` 后端拒连｜`504` 后端超时。

### 3.5 ETag 是账本，不是装饰

```
Content-Length: 16
ETag: "6a6c451-10"
```

格式：`"<mtime 十六进制>-<size 十六进制>"`

```bash
stat -c '%Y %s' index.html
printf '%x %x\n' 111745105 16
# 6a6c451 10
```

**`0x10 = 16` 正好等于 `Content-Length`。** 一个头同时藏了修改时间和文件大小，可三方对齐。

用途：判断 CDN 有没有改内容、缓存有没有命中、404 是不是同一个兜底页。

### 3.6 firewalld：`--permanent` 到底多重要

```bash
sudo firewall-cmd --permanent --add-port=8008/tcp && sudo firewall-cmd --reload
```

**同一台机器上的 A/B 对照（11/1 加 8008 时没带 `--permanent`，11/4 看）**：

```bash
sudo firewall-cmd --list-ports
# 2222/tcp 8010/tcp 9100/tcp 10050/tcp     ← 8008 没了
```

| 端口 | 怎么加的 | 重启后 |
|---|---|---|
| 8008 | `--add-port`（运行时） | ❌ **消失** |
| 2222 / 9100 / 10050 | `--permanent` | ✅ 活着 |

⚠️ **`80` 之所以天生通，是因为 `http` 这个 service 预置了 `80/tcp`**，不是因为它"常用"。

### 3.7 `sudo` 不展开通配符

```bash
$ sudo ls -l /var/log/nginx/*.gz
ls: cannot access '/var/log/nginx/*.gz': No such file or directory
```

**命令行的展开顺序是：shell 先展开通配符，再执行命令。** 这里的 shell 是普通用户，对 `/var/log/nginx/` 没读权限 → `*.gz` 原样传给 `ls`。

```bash
sudo sh -c 'ls -l /var/log/nginx/*.gz'      # 让 root 的 shell 展开
sudo find /var/log/nginx -name '*.gz' -ls   # 不依赖 shell 展开
```

同一个病：`sudo echo x > /root/f` 失败（重定向是当前 shell 做的），要用 `| sudo tee`。

---

## 四、Nginx 01 续：logrotate 六步与触发器链

### 4.1 本机实际配置

```bash
sudo cat /etc/logrotate.d/nginx
```

```nginx
/var/log/nginx/*.log {
    create 0664 nginx root
    daily
    rotate 10
    missingok
    notifempty
    compress
    sharedscripts
    postrotate
        /bin/kill -USR1 `cat /run/nginx.pid 2>/dev/null` 2>/dev/null || true
    endscript
}
```

| 指令 | 含义 |
|---|---|
| `create 0664 nginx root` | 切完新建，权限 664、属主 `nginx`、**属组 root** |
| `notifempty` | **空文件不切** |
| `compress` | 切完 gzip；**没有 `delaycompress`** |
| `sharedscripts` | 多个日志只跑一次 `postrotate` |

**三方对账**：`stat -c '%U:%G %a' access.log` → `nginx:root 664`，和 `create` 严丝合缝。

### 4.2 六步动作序列

```
① access.log.9.gz → .10.gz，一路往小号推（超 rotate 10 的删）
② access.log → access.log.1          （改名，不是复制）
③ create 新 access.log               （全新 inode，0644 nginx root，httpd_log_t）
④ postrotate: /bin/kill -USR1        （让 nginx 关旧 fd、按路径重开）
⑤ gzip access.log.1 → .1.gz          （没有 delaycompress，当场压）
⑥ 更新 /var/lib/logrotate/logrotate.status
```

**③④ 必须配合**：

> **只改名不通知，nginx 攥着旧 inode 的 fd 继续写，新 `access.log` 永远是 0 字节。**

```bash
sudo lsof /var/log/nginx/access.log
# 带 (deleted) 后缀 = 还在写被删的 inode = USR1 没生效
```

**顺带**：master 也持有日志 fd（打开后 fork，worker 继承），三个进程**同 inode** 反而证明是"同一家子"。

### 4.3 两种命名：`.1.gz` 和 `-YYYYMMDD.gz` 不是同一个入口

```bash
grep -n 'dateext' /etc/logrotate.conf
# 15:dateext
```

| 入口 | 读不读 `logrotate.conf` | 产物 |
|---|---|---|
| **cron**：`logrotate /etc/logrotate.conf` | ✅ | `access.log-20261104.gz` |
| **手动**：`logrotate -f /etc/logrotate.d/nginx` | ❌ | `access.log.1.gz` |

> **全局选项是"一刀切"**，对所有 `include` 进来的 drop-in 都生效。想让单个服务例外，在它的 drop-in 里写 `nodateext`。

**所以手动验配置必须走 `/etc/logrotate.conf`**，否则等于在裁剪过的环境里做实验。

### 4.4 `.gz` 的 mtime 是假线索

> **`gzip` 保留原文件 mtime**，所以 `.gz` 的时间是"**被压日志最后写入时刻**"，不是切割时刻。

拿它反推"跑了几次"必错。

### 4.5 `crond active` ≠ `cron.daily` 会跑

**症状**：日志从 10/25 12:23 起七天没转。

```bash
systemctl is-active crond     # active
grep run-parts /etc/crontab   # 空
```

**openEuler 24.03 的 `/etc/crontab` 里没有 `run-parts /etc/cron.hourly` 这一行**，于是：

```
crond（活着，但没人让它去翻抽屉）
  └─ /etc/cron.hourly/0anacron   ← 从不执行
       └─ anacron -s             ← 从不调度
            └─ /etc/cron.daily/  ← 从不跑
                 └─ logrotate    ← 从不切
```

**关键区别**：

| 目录 | crond 会不会自动处理 |
|---|---|
| `/etc/cron.d/` | ✅ **会自动读** |
| `/etc/cron.hourly/` | ❌ 只是个普通目录，**得靠 `run-parts` 去遍历** |

**修复（走最短链路，不碰 anacron）**：

```bash
sudo tee /etc/cron.d/cron-daily > /dev/null <<'EOF'
20 4 * * * root run-parts /etc/cron.daily
EOF
sudo chmod 644 /etc/cron.d/cron-daily
```

| 规则 | 说明 |
|---|---|
| 6 字段 | `分 时 日 月 周 用户 命令`，比 `crontab -e` 多一个用户 |
| 权限 **644** | **可执行会被 crond 忽略**，报 `bad file mode (must be 644)` |
| `/etc/cron.daily/` 里的脚本 | 必须带 `x`，且文件名只认 `[a-zA-Z0-9_-]` |

**为什么不装 `cronie-anacron`**：

```bash
rpm -qf /usr/sbin/anacron           # cronie-1.7-4.oe2403
dnf repoquery -l cronie-anacron     # 也要交付 /usr/sbin/anacron
# → 文件冲突，必装不上
```

**"装不上"三分法**：`conflicts with file from package` = 文件冲突｜`nothing provides` = 依赖缺失｜`No match for argument` = 包名错/仓库没开。

### 4.6 终审：看 status 的"小时"

```bash
sudo grep nginx /var/lib/logrotate/logrotate.status
```

```
"/var/log/nginx/error.log"  2026-11-4-4:20:1
"/var/log/nginx/access.log" 2026-11-4-3:39:2
```

| 判据 | 结论 |
|---|---|
| **小时 `4`、分钟 `20`** | ✅ **cron 干的**（手动跑会是你按回车的钟点） |
| 小时 `12` | 那是手跑的 |

**`status` 只在"真正切了"时更新，跳过的不更新**——`access.log` 停在 `3:39` 就是它在 04:20 被 `notifempty` 跳过的证据。

---

## 五、Nginx 02：反向代理与 upstream

### 5.1 链路

```
[客户端] ──► [128 nginx :8010] ──► [254 proxy-web1 :8001]
               反向代理             [254 proxy-web2 :8002]
```

### 5.2 后端要"会说话"

```nginx
server {
    listen 80;
    location / {
        default_type text/plain;
        return 200 "backend=WEB1\nx-real-ip=$http_x_real_ip\nxff=$http_x_forwarded_for\n";
    }
}
```

`$http_x_real_ip` = 读请求头 `X-Real-IP`（下划线对应连字符、全小写）。

**后端本机自测**：

```bash
curl -s http://127.0.0.1:8001/
# backend=WEB1
# x-real-ip=          ← 空是基线，不是故障
# xff=
```

### 5.3 前端配置

```nginx
upstream backend_pool {
    server 192.168.252.254:8001 max_fails=2 fail_timeout=10s;
    server 192.168.252.254:8002 max_fails=2 fail_timeout=10s;
}

server {
    listen 8010;
    server_name _;

    location / {
        proxy_pass http://backend_pool;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_connect_timeout 3s;
        proxy_read_timeout    5s;
    }
}
```

| 指令 | 不写会怎样 |
|---|---|
| `Host` | 后端收到 `backend_pool`，**虚拟主机匹配不上** |
| `X-Real-IP` | 后端只看到**代理的 IP** |
| `X-Forwarded-For` | `$proxy_add_x_forwarded_for` 是**追加**，不是覆盖 |
| `proxy_connect_timeout` | 默认 **60s** |
| `proxy_read_timeout` | 默认 **60s** |

### 5.4 轮询：默认 round-robin，而且有记忆

```bash
for i in 1 2 3 4 5 6; do curl -s http://127.0.0.1:8010/ | head -1; done
```

```
backend=WEB1
backend=WEB2
backend=WEB1
backend=WEB2
backend=WEB1
backend=WEB2
```

**严格交替，不随机。** 故障恢复后再测，从 `WEB2` 起——**游标是持久状态，恢复的机器接着排队，不插队首**。

### 5.5 真实 IP：必须跨机验

```bash
# 在 254 上执行
curl -s http://192.168.252.128:8010/
# backend=WEB1
# x-real-ip=192.168.252.254
# xff=192.168.252.254
```

| 视角 | 看到 |
|---|---|
| 后端 TCP 来源 | `192.168.252.128`（代理） |
| **`X-Real-IP`** | **`192.168.252.254`（真客户端）** |

⚠️ **本机打本机得到 `127.0.0.1` 是假阳性**——客户端和代理同 IP，无论配没配都一样。

**`X-Real-IP` 单个** vs **`X-Forwarded-For` 一串**（`客户端, 代理1, 代理2`）。**XFF 可被客户端伪造，IP 白名单必须用 `$remote_addr`。**

### 5.6 SELinux 两个独立开关

```bash
sudo tail -20 /var/log/nginx/error.log
```

```
[notice] signal 1 (SIGHUP) received from 75398, reconfiguring
[notice] reconfiguring
[emerg]  bind() to 0.0.0.0:8010 failed (13: Permission denied)
```

```bash
sudo semanage port -l | grep http_port_t
# http_port_t  tcp  80, 81, 443, 488, 8008, 8009, 8443, 9000
```

**8008 在名单上，8010 不在。**

| 开关 | 控制什么 | 报错形态 |
|---|---|---|
| `httpd_can_network_connect` | **能不能往外连** | `connect() ... (13)` |
| **`http_port_t` 端口标签** | **能不能 listen** | **`bind() ... (13)`** |

```bash
sudo semanage port -a -t http_port_t -p tcp 8010   # 已存在用 -m
sudo systemctl reload nginx
```

> **`reload` 返回 0 ≠ 生效**：它只把 SIGHUP 送到，master 绑端口失败后**保留旧配置继续跑**，而 `systemctl` 早就返回成功。**必须 `ss` 验端口。**

### 5.7 六个错误码

| 码 | 字样 | 谁的问题 |
|---|---|---|
| **13** | Permission denied | **SELinux**（看 `bind()` 还是 `connect()`） |
| **98** | Address already in use | 端口被占 |
| **110** | Connection timed out | 连上了但不回 |
| **111** | Connection refused | **放行但没进程**（RST） |
| **113** | **No route to host** | **规则/防火墙拒绝**（ICMP） |
| **502** | Bad Gateway | 上游全连不上（**快**） |
| **504** | Gateway Timeout | 上游全不回（**慢**） |

**113 为什么不是 111**：

```
容器停了 → docker 把 DNAT/ACCEPT 规则撤掉
        → 包落到 firewalld 默认 REJECT（icmp-host-prohibited）
        → EHOSTUNREACH (113)
```

> **回扣 §卅四 判据树：No route = 未放行。** 在有 firewalld 的机器上，**关掉的端口默认回 ICMP 拒绝，不是 RST**。

### 5.8 `max_fails` 的指纹

```
[error] *51 connect() failed (113: No route to host) ...
[error] *56 connect() failed (113: No route to host) ...
[warn]  *56 upstream server temporarily disabled while connecting to upstream
```

**两条不同连接各失败 1 次 → 凑够 `max_fails=2` → 标记下线 10s。**

**用户一次 502 都没看到**，因为 `proxy_next_upstream` 默认 `error timeout`，**自动换下一台**。

> **高可用的真相：不是不出错，是错了你看不见。** 代价是延迟涨、日志脏。

### 5.9 502 快、504 慢，而且慢是累加的

```bash
# 两台全停
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8010/    # 502
# 两台全 pause
time curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8010/
# 504
# real 0m10.020s
```

| 操作 | 端口状态 | nginx 收到 | 码 | 耗时 |
|---|---|---|---|---|
| `docker stop` | 规则撤了 | ICMP 拒绝，立即失败 | 502 | 毫秒 |
| **`docker pause`** | **socket 还在，进程冻结** | **连上但不回** | 504 | **timeout × 上游数** |

**10 秒 = 5s × 2 台**。`proxy_read_timeout` 是**每个上游各自计时**，不是全局总超时。

```nginx
proxy_next_upstream_tries 1;   # 限制重试，避免超时累加
```

> **生产含义：上游越多，最坏延迟越大。** 3 台 × 5s = 15 秒。**P99 突增有时不是后端慢，是重试在累加。**

---

## 六、坑位速查

| # | 现象 | 正解 |
|---|---|---|
| 1 | `ps -p <PID>` 空就以为服务没了 | **PID 会被回收复用**，按名字/端口找 |
| 2 | RSS 当 MB 读 | **单位 KiB**，÷1024 |
| 3 | `active (exited)` 当成服务健康 | 那是**执行记录**，容器死活看 `isula ps` |
| 4 | `is-enabled` 报 not-found 就下结论 | **先 `list-unit-files \| grep` 对账名字** |
| 5 | 见 `RestartPolicy` 字段就以为支持 | **看值**，`"no"` = 不支持 |
| 6 | `du ... 2>/dev/null && ...` 无输出 | **`&&` 短路**，后面的没跑 |
| 7 | `rm -rf` 无输出 = 删成功 | **不存在的目录也不报错** |
| 8 | `nginx -v` 看不到模块 | 用 **`-V`（大写）** |
| 9 | `tr ' ' '\n'` 拆出半截参数 | 值含空格，用 `sed 's/ --/\n--/g'` |
| 10 | `nginx -t` 通过但 404 | **它不检 `root` 目录**，`ls -ld` 去看 |
| 11 | 建完目录就 reload | `root`/`index` **每请求实时读**，不用 reload |
| 12 | `sudo ls /path/*.gz` 报不存在 | **shell 先展开**，用 `sudo sh -c` |
| 13 | 日志切了但新文件 0 字节 | **缺 `kill -USR1`**，还攥着旧 inode |
| 14 | `crond active` 就以为定时任务会跑 | **看 `/etc/crontab` 有没有 `run-parts`** |
| 15 | `/etc/cron.d/` 写了 5 字段 | **6 字段**，多一个用户 |
| 16 | `/etc/cron.d/` 文件设了 `chmod +x` | **必须 644**，否则 crond 忽略 |
| 17 | 拿 `.gz` 的 mtime 判断切割时刻 | **gzip 保留原文件 mtime** |
| 18 | 手动切的文件名和 cron 切的不一样 | **两个入口**：cron 走 `logrotate.conf`（带全局 `dateext`） |
| 19 | `docker run --name xxx` 报 Conflict | **容器名全局唯一**，新实验加前缀 |
| 20 | `curl -s` 什么都不输出 | **`-s` 把错误也吞了**，加 `-w '%{http_code}'` |
| 21 | `reload` 返回 0 就以为生效 | **只证明信号送到**，必须 `ss` 验端口 |
| 22 | `bind() failed (13)` 当成端口被占 | **13=SELinux，98=被占** |
| 23 | 新端口死活起不来 | **`http_port_t` 默认只放 80/81/443/488/8008/8009/8443/9000** |
| 24 | 开了 `httpd_can_network_connect` 还是 bind 失败 | **那是"出门"许可，不是"挂牌"许可** |
| 25 | 本机 curl 验真实 IP | **127.0.0.1 是假阳性**，必须跨机 |
| 26 | `docker stop` 后日志里找 111 | **是 113 No route**（规则撤了 → ICMP） |
| 27 | 504 等 10 秒以为配置错了 | **timeout × 上游数**，累加不是并行 |
| 28 | 用 `X-Forwarded-For` 做 IP 白名单 | **可伪造**，白名单用 `$remote_addr` |

---

## 七、打脸台账（#68–#80）

| # | 错误判断 | 实测真相 |
|---|---|---|
| 68 | `atune-adm` 属组是 `atune`、权限 `-rwxr-x---` | **`root:root` + `-r-xr-x---`** |
| 69 | `atune-adm info` 可直接跑 | **必须带 1 个 profile 参数** |
| 70 | 自启单元叫 `isula-guard.service` | **`isula-zbx-agent2` / `isula-node-exporter`** |
| 71 | "`/tmp` 备份重启后应该还在" | **20:02 重启就已清空**，瞎猜无证据 |
| 72 | "128 是干净环境，nginx 预期全空" | **已装 1.24.0，80 在听，还有 `ansible-lab.conf`** |
| 73 | "装 `cronie-anacron` 不会冲突" | **两个包都声明 `/usr/sbin/anacron`** |
| 74 | 监听 socket 是 `fd=6` | **`fd=9`(v4)/`fd=10`(v6)；`fd=6` 是日志文件** |
| 75 | logrotate 配置里有 `delaycompress` / `create 0644 nginx nginx` / `/usr/bin/kill` | **实机：无 `delaycompress`、`create 0664 nginx root`、`/bin/kill`** |
| 76 | 从两个 `.gz` 的 mtime 差 18 分钟推出"跑了三次 + notifempty + status 照样盖章" | **gzip 保留原文件 mtime**；且**跳过不更新 status** |
| 77 | `.1.gz` 与 `-20261015.gz` 并存 = 配置被改过、旧文件是孤儿 | **同一份 drop-in 两个入口**，cron 带全局 `dateext` |
| 78 | 停容器后日志里是 `111: Connection refused` | **`113: No route to host`**（规则撤了 → ICMP 拒绝） |
| 79 | 504 耗时 ≈ 5 秒（`read_timeout 5s`） | **`real 0m10.020s`**，timeout **每个上游各自计时** |
| 80 | `httpd_can_network_connect` 是 `off`，会是拦路虎 | **实际 `on`**；拦路的是**另一个机制** `http_port_t` |

**这十三次的共同点**：

- **68/70/71/72** 是"**拿记忆当事实**"——记错权限位、记错单元名、凭空断言文件还在
- **74/75/77** 是"**拿通用模板覆盖实机**"——配置内容逐字可查，却按"通常长这样"写
- **76/78/79/80** 是"**机制想当然**"——没先问"这个动作在系统层改了什么"（规则？进程？fd？）

> **三次的解法都只有一条：`cat` / `ss` / `stat` / `stat -c`，一秒钟的事。**

---

## 八、一句话收尾

> 这十天的两块主线，其实都在回答同一个问题：**"我看到的状态，是不是真的？"**
>
> 128 上三个"看起来好了"的假象——`active (exited)` 是打卡记录、`RestartPolicy` 字段存在但值是 `no`、`du && ...` 无输出是短路不是空——**每一个都长得像成功**。
>
> Nginx 这一路更典型：`nginx -t` 说语法对了（不查目录）、`reload` 返回 0（只证明信号送到）、`crond active`（不代表 `cron.daily` 会跑）、`logrotate.status` 时间变新（可能是跳过时盖的章，也可能真是 cron 干的，看**小时是不是 4**）。
>
> 最后把"到不了"拆成六种码：**13 找 SELinux、98 找占用、110 找卡死、111 找进程、113 找规则、502/504 找上游**——**中间隔了一层，每个报错都可能来自三个地方，能分开就算入门了。**
