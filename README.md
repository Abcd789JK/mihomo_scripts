# mihomo 一键安装与管理脚本

[![CI](https://github.com/Abcd789JK/mihomo_scripts/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Abcd789JK/mihomo_scripts/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Abcd789JK/mihomo_scripts?label=release)](https://github.com/Abcd789JK/mihomo_scripts/releases/latest)
[![License](https://img.shields.io/github/license/Abcd789JK/mihomo_scripts)](./LICENSE)

在 Linux 服务器、软路由或容器里装 mihomo（Clash.Meta）内核，装完用交互菜单管。默认配置开 TUN 透明代理、fake-ip DNS、mrs 规则集分流，带 zashboard 面板。填上机场订阅就能用。

root 执行，二选一：

直连安装（能直连 GitHub 时用）：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Abcd789JK/mihomo_scripts/main/install.sh)
```

CDN 加速安装（国内直连不通时用，jsDelivr）：

```bash
bash <(curl -fsSL https://cdn.jsdelivr.net/gh/Abcd789JK/mihomo_scripts@main/install.sh)
```

两条装的是同一来源的 `main` 分支脚本，只是下载地址不同；jsDelivr 有缓存，刚发新版时可能晚一点才更新。装的过程中脚本会自动选源：直连慢时内核和配套文件改走内置镜像（共 7 个，逐个测速挑快的），不用再手动换。

PVE / LXC 容器要先给容器直通 TUN，步骤和截图见 [pve-tun.md](./pve-tun.md)。

两件事先分清：脚本和配套文件固定从 `main` 分支取，没有脚本通道切换；内核有 `stable` / `alpha` 两条通道，跟脚本来源没关系。每次改了什么看 [CHANGELOG.md](./CHANGELOG.md)。

**目录**：[主要功能](#主要功能) · [系统要求](#系统要求) · [安装](#安装) · [覆盖安装与卸载](#覆盖安装与卸载) · [管理菜单](#管理菜单) · [配置](#配置) · [内核通道](#内核通道) · [系统配置](#系统配置) · [配套教程](#配套教程) · [常见问题](#常见问题) · [安全说明](#安全说明)

## 主要功能

- 一键安装：识别发行版和架构，补依赖，下内核，写 systemd / OpenRC 服务，生成配置和面板。
- 开箱可用：TUN + fake-ip DNS + mrs 规则集，国内域名和节点域名分别解析。
- 交互管理：`mihomo` 命令进菜单，重装、更新内核、卸载、启停、切通道、改配置都在里面。
- 内核双通道：`stable` 正式版、`alpha` 测试版。
- 国内网络受限时，脚本和内核改走镜像与备用地址。

仓库文件：`install.sh` 安装器、`mihomo.sh` 管理菜单、`config.yaml` 默认配置模板（不含订阅）、`mihomo.service` / `mihomo.openrc` 服务文件、`pve-tun.md` TUN 直通教程、`Tutorial/` 配套教程、`tests/smoke.sh` 自检、`CHANGELOG.md` 更新日志、`LICENSE` 协议、`.github/` 工作流与模板。CI 跑 smoke 和 ShellCheck，推送 main 且版本号升高时自动发 Release。

装完的运行时文件：

| 路径 | 内容 |
|---|---|
| `/root/mihomo/mihomo` | 内核二进制 |
| `/root/mihomo/config.yaml` | 运行配置，权限 `600`，面板密钥在里面 |
| `/root/mihomo/config.yaml.bak` | 最近一次修改前的备份，固定覆盖这一份 |
| `/root/mihomo/ui/` | zashboard 面板 |
| `/root/mihomo/version.txt` | 当前内核版本 |
| `/usr/bin/mihomo` | 菜单入口，更新前的旧版备份在 `/usr/bin/mihomo.bak` |

## 系统要求

需要 root。架构支持 x86_64 / i686 / aarch64 / armv7l / s390x。

发行版：Debian/Ubuntu 系（含 Mint、Kali、Armbian）、Fedora/RHEL/CentOS/Rocky/Alma/Amazon Linux、Arch/Manjaro/EndeavourOS、Alpine、openSUSE/SLES。Debian/Ubuntu 验证最充分，优先用。没识别出的发行版会跳过依赖安装，工具齐全照样能装。

三样东西安装器不会替你准备，缺一个都装不了：

| 前提 | 说明 |
|---|---|
| root 权限 | 要写 `/usr/bin`、系统服务和 `sysctl` |
| Bash 4.4+ | 脚本用了 `pipefail`、`[[ ]]` 和进程替换，`dash` / `sh` 跑不了，旧 bash 也会直接报错。Alpine 默认只有 busybox sh |
| `curl` 或 `wget` | 有一个就行；都没有、或只有 BusyBox 版 `wget` 时安装器自动装 `curl` |

Alpine 先补 Bash 和下载器：

```bash
apk add --no-cache bash curl
```

其余依赖安装器自己装：`unzip`、`gzip`、`jq`、`nftables`、`ca-certificates`，按需补 `tzdata`（openSUSE 叫 `timezone`）和 `iproute2`（自带 `ip` 不支持 `-o` 时才装）。Arch 例外：不自动装，缺必需工具时中止并提示手动 `pacman -Syu`，只缺可选依赖则警告后继续。包管理器没识别出来会跳过这步并提示，自己确认这几样都在。

OpenRC 系统（Alpine）靠 syslog 存内核日志，安装器会把 syslog 加入 boot 运行级别并启动。日志在 `/var/log/messages` 文件里，`grep -i mihomo /var/log/messages | tail -n 50` 查看；Alpine 默认 syslog 没开环形缓冲区，`logread` 会报找不到缓冲区，除非把 `/etc/conf.d/syslog` 的 `SYSLOGD_OPTS` 改为 `"-t -C128"` 后重启 syslog。systemd 由 journald 管，不用准备。

### TUN

默认开 TUN 透明代理（`stack: mixed`），需要 `/dev/net/tun`；`tun.auto-redirect` 还依赖 nftables，安装器会把缺失的 `nftables` 一并装上；装不上或内核不支持时给警告：

- 没有 `/dev/net/tun`：透明代理失效，`7890` 端口代理还能用。
- nftables 装不上或 `nft list ruleset` 失败：服务会因 `auto-redirect` 启动失败。手动装上 `nftables`，或把该项改 `false`。

IP 转发安装器写进 `/etc/sysctl.d/99-mihomo-forward.conf`（`net.ipv4.ip_forward`、`net.ipv6.conf.all.forwarding`，并设 `accept_ra=2`，免得靠 SLAAC 拿 IPv6 地址的机器重启后丢地址），不用手工开。

PVE / LXC 容器默认看不到 `/dev/net/tun`，必须先直通。8.2 以上用面板的「直通设备」，8.1 用 `pct set`，7.x 和 8.0 手动改容器配置文件。完整步骤见 [pve-tun.md](./pve-tun.md)，直通后在容器里 `ls -l /dev/net/tun` 确认。

## 安装

顶部两条管道命令二选一：能直连 GitHub 用直连安装，国内直连不通、还没有代理时用 CDN 加速安装。想先看源码再跑，用下面先下载再执行，同样分直连和 CDN：

<details>
<summary>先下载再执行（直连 / CDN 加速）</summary>

直连：

```bash
curl -fsSL -o install.sh https://raw.githubusercontent.com/Abcd789JK/mihomo_scripts/main/install.sh
bash install.sh
```

CDN 加速（jsDelivr）：

```bash
curl -fsSL -o install.sh https://cdn.jsdelivr.net/gh/Abcd789JK/mihomo_scripts@main/install.sh
bash install.sh
```

jsDelivr 也拉不动时，换 gh-proxy 加速（脚本内置的备用镜像之一）：

```bash
bash <(curl -fsSL https://gh-proxy.com/https://raw.githubusercontent.com/Abcd789JK/mihomo_scripts/main/install.sh)
```

</details>

参数只有三个：`-h` / `--help`、`-v` / `--version`、`--channel stable|alpha`（也支持 `--channel=alpha`）。其余参数一律报错退出（退出码 `2`），不接受位置参数。`--channel` 只决定内核版本。

安装顺序固定：检测环境 → 检测架构 → 装依赖 → 检测网络 → 检查 IP 转发 → 下载内核 → 装服务 → 装面板 → 装管理脚本 → 写配置。关键步骤失败就报错停下；面板下载失败只告警，不影响内核。

交互安装问三件事。管道或非交互安装取默认值，订阅那项默认 `n`：

| 询问 | 说明 |
|---|---|
| 内核通道 | 没给 `--channel` 时问。全新安装默认 `stable`，覆盖安装沿用当前通道 |
| 面板密钥 | 默认启用。首次安装本地生成随机密钥写进配置，覆盖安装沿用原密钥。关掉后面板无鉴权，只适合完全隔离的内网 |
| 是否添加订阅 | 选 `n` 只装默认配置，之后菜单 10 补。非交互安装没法输入，一律按 `n` |

装成功后落地的 `install.sh` 会被删掉。管道执行本来就没有文件；在仓库源码目录里跑（同目录有 `mihomo.sh`）不删；安装失败保留，方便重试。

装完的落点：配置 `/root/mihomo/config.yaml`，命令 `/usr/bin/mihomo`，服务 `/etc/systemd/system/mihomo.service` 或 `/etc/init.d/mihomo`，转发参数 `/etc/sysctl.d/99-mihomo-forward.conf`，面板 `http://<本机 IP>:9090/ui`（地址和密钥在安装结束的横幅里打印）。

装完执行 `mihomo`，进菜单 **10 订阅与配置 → 1 新增订阅** 填订阅链接。

## 覆盖安装与卸载

重跑安装命令、或菜单 **1 安装 mihomo** 重装，都是同一套安装器原地覆盖，订阅不用重新输入。

交互模式先问「继续将覆盖安装」和「是否保留现有订阅与密钥」：

- 选保留：`config.yaml` 先备份为 `config.yaml.bak`，**只保留订阅段**（`proxy-providers`）和面板密钥，其余恢复默认；订阅改过名（不是 `provider_01` 这类）或键写法不规范时会在改系统之前中止，不会静默覆盖。过程中仍问是否设置面板密钥，沿用原密钥，选不设置就移除。
- 选不保留：按全新安装直接覆盖，不生成备份。
- 自定义的端口、DNS、规则、代理组都不会保留。舍不得就另外存一份 `config.yaml`。

卸载走菜单 **3**：停服务、取消自启，删服务单元、`/root/mihomo/`（含早期版本留下的 `/root/mihomo.old`）和转发参数文件，旧版本残留的脚本日志也清掉。旧版写过的 `/etc/sysctl.d/99-ip-forward.conf` 只删脚本写的那两行，其他内容保留，删空才删文件。

卸载前单独问是否保留订阅配置，选保留复制到 `/root/mihomo-config.yaml.bak`，重装后能取回订阅链接。`/usr/bin/mihomo` 不随卸载删除，结束时会打印删除命令。

### 更新管理脚本（菜单 12）

菜单 12 换的是 `/usr/bin/mihomo` 菜单程序，菜单 2 / 9 换的是内核二进制，别搞混。升级脚本不重启服务，不动配置和订阅。

1. root 执行 `mihomo`，输入 `12`。
2. 脚本尽量锁定 `main` 的具体提交（直连或镜像能查到就锁定；都查不到时改用分支地址下载并明确提示），把候选脚本下到临时目录，做语法校验和版本比对。
3. 出现「发现新版本」后问 `是否更新管理脚本？[y/N]`，默认 `N`，输 `y` 继续。
4. 原脚本备份为 `/usr/bin/mihomo.bak`，替换后复核版本号。
5. 替换成功后立即用新版本重新进菜单，不用退出重开。

已是最新版就不替换正式脚本（候选脚本只下到临时目录，检查完自动清理）。远端版本比本地低会拒绝降级，防镜像缓存或远端回退把脚本换成旧版。下载或校验失败就中止，原脚本保持原样。替换后复核失败回滚到 `mihomo.bak` 并打印手动恢复命令；新版菜单跑不起来时手动回滚：`cp -f /usr/bin/mihomo.bak /usr/bin/mihomo`。写 `/usr/bin` 必须 root。网络不通先看[系统配置](#系统配置)换源或用镜像，也可以直接重跑安装命令。

## 管理菜单

执行 `mihomo` 进菜单。**没有命令行子命令**，带任何参数运行都报错退出。

| 菜单项 | 功能 |
|---|---|
| 1 | 安装 mihomo（原地重装，可选保留订阅与面板密钥） |
| 2 | 更新 mihomo（内核更新到当前通道最新版） |
| 3 | 卸载 mihomo（可选把订阅配置留到 `/root/mihomo-config.yaml.bak`） |
| 4 / 5 / 6 | 启动 / 停止 / 重启 |
| 7 / 8 | 启用 / 禁用开机自启 |
| 9 | 切换内核通道（`stable` ↔ `alpha`） |
| 10 | 订阅与配置 |
| 12 | 更新管理脚本 |
| 0 或 q | 退出 |

菜单 11 原来是「查看日志」，2.6.10 移除了，其余编号不变。看日志的方法在下面。

菜单 10 的二级选项：**1** 新增订阅、**2** 修改订阅、**3** 删除订阅、**4** 重置配置文件、**5** 面板密钥（设置 / 移除 / 更换）。

页头显示脚本名和版本，版本号只出现这一次。状态区分三组：系统运行（安装状态、运行状态、开机自启、当前系统）、版本（内核版本与通道、脚本日期）、网络访问（本机 IPv4、IPv6、面板地址、面板密钥状态）。

- 内核版本取自 `/root/mihomo/version.txt`，通道据此判定：正式版绿色、测试版黄色、未安装或未知灰色。
- 脚本日期取自 `/usr/bin/mihomo` 文件头的 `# date`（不显示秒），跟内核版本和当前时间都无关。
- 运行状态只有 systemd 明确报 `failed`、OpenRC 报 `crashed`（崩溃限次放弃）才显示红色「异常」，正常停止是灰色「已停止」。
- 面板地址亮青色，未安装灰色；面板密钥只显示已设置 / 未设置，不显示值。IPv4 取不到显示灰色「无」，IPv6 没有就不显示这一行。

面板在浏览器打开 `http://<本机 IP>:9090/ui`，用安装时打印的密钥登录。里面能切代理组、看连接和规则命中、刷订阅、测速。

### 服务与日志

脚本自适应 init：只认正在运行的 systemd（`/run/systemd/system` 存在，容器里装了 systemd 包不算），否则有 `rc-service` + `rc-update` 走 OpenRC，都没有判定不支持。菜单 4–9 两种 init 都能用，底层命令不同：

| 操作 | systemd | OpenRC（Alpine） |
|---|---|---|
| 启动 / 停止 / 重启 | `systemctl start\|stop\|restart mihomo` | `rc-service mihomo start\|stop\|restart` |
| 开机自启 | `systemctl enable\|disable mihomo` | `rc-update add mihomo default` / `rc-update del -a mihomo` |
| 查看状态 | `systemctl status mihomo` | `rc-service mihomo status` |

日志来源不一样：systemd 由 journald 收集；OpenRC 靠 `mihomo.openrc` 的 `output_logger` / `error_logger` 把子进程 stdout / stderr 转发到 syslog 按 `mihomo` 标签过滤，`supervise-daemon` 支持这种 logger 转发，不配就直接丢弃、一条日志都没有。

```bash
journalctl -u mihomo -o cat -f            # systemd 实时跟踪
journalctl -u mihomo -n 50                # systemd 最近 50 行，排查启动失败
tail -f /var/log/messages | grep -i mihomo          # OpenRC 实时跟踪
grep -i mihomo /var/log/messages | tail -n 50       # OpenRC 最近 50 行
```

OpenRC 的前提是 syslog 在运行，安装器已自动加入 boot 并启动，`rc-service syslog status` 可确认。syslog 没跑，日志就无处保存。

OpenRC 下 mihomo 崩溃 5 秒后自动拉起，60 秒内崩满 5 次 supervisor 放弃、状态变 `crashed`，菜单状态区显示「异常」；这时菜单 4 启动会先 `zap` 清掉 crashed 状态再启动，手动处理是 `rc-service mihomo zap && rc-service mihomo start`。先看日志修好配置再启动，否则还会崩满 5 次。

管理脚本自己不写日志文件，操作结果直接打在屏幕上。排障看的是内核日志。从旧版升上来的 OpenRC 环境，`/etc/init.d/mihomo` 还是旧文件没有转发配置，重跑安装命令或菜单 1 覆盖安装后才有日志。

## 配置

配置文件 `/root/mihomo/config.yaml`，权限 `600`。默认值：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `mixed-port` | `7890` | HTTP / SOCKS5 混合端口，不鉴权，建议只在内网开放 |
| `allow-lan` | `true` | 允许局域网设备通过本机代理 |
| `external-controller` | `0.0.0.0:9090` | 面板与 API 监听，密钥由安装器生成注入 |
| `external-ui` | `ui` | 面板目录，对应 `/root/mihomo/ui` |
| `tun.enable` | `true` | TUN 透明代理，`stack: mixed` |
| `tun.auto-route` / `auto-redirect` | `true` | 自动接管路由 / 自动写 nftables 重定向规则 |
| `dns.enhanced-mode` | `fake-ip` | fake-ip 模式，`ipv6: false` |
| `dns.listen` | 未设置 | 默认只听本机 `127.0.0.1:1053`，不对局域网提供 DNS |
| `rule-providers` | mrs | 规则集取自 meta-rules-dat。经「默认」组下载，国内直连 GitHub 失败时可借节点获取 |

默认配置不是网关配置：没有 `dns.listen`、没有 `route-exclude-address` / `route-exclude-address-set`。拿它当局域网网关（其他设备网关和 DNS 都指向本机）时，要自己加 `dns.listen: 0.0.0.0:53`，并与 `tun.route-exclude-address` 排除局域网网段成对设置，只加一边会导致其他设备 DNS 超时或流量绕错路；国内流量想绕过 TUN 走内核转发，再加 `route-exclude-address-set` 并确认 IP 转发已开启。

只启用 TUN，不提供 TProxy 切换。真需要 TProxy 自己写 nftables 规则改配置，不在本项目支持范围内。

IPv6 默认关（`ipv6: false`）：局域网设备如果从路由器拿到 IPv6 地址和 DNS，IPv6 流量可能绕过 TUN 和分流规则。要么在路由器上关 IPv6 下发，要么自己改配置开启 IPv6 并确认规则覆盖。

### 机场订阅

订阅通过菜单写进 `proxy-providers`，编号 `provider_01` 往后排，每条带 `url`、`type: http`、`interval: 86400`、`health-check`，节点名加机场名前缀：

```yaml
proxy-providers:
  provider_01:
    url: "https://example.com/subscribe?token=xxx"
    type: http
    interval: 86400
    health-check: {enable: true, url: "https://www.gstatic.com/generate_204", interval: 300}
    override:
      additional-prefix: "[机场1]"
```

订阅至少保留一个，不能全删。链接必须是 Clash / mihomo 兼容的 YAML，`base64` 通用订阅不能直接用。

### 修改与生效

所有写操作（增删改订阅、重置配置、换密钥）校验通过后、替换之前备份 `config.yaml.bak`，写入后重启，失败回滚到备份；中途取消不覆盖上一份备份。服务原本停止时改配置只写文件，不会把它拉起来。

重置配置文件（菜单 10 → 4）用仓库默认配置覆盖当前配置，订阅要重新添加；重置时会问是否设置面板密钥，选设置就生成新密钥，原配置留在 `config.yaml.bak`。

手改 `config.yaml` 后先校验再重启，别把语法错误带进运行态：

```bash
/root/mihomo/mihomo -d /root/mihomo -t -f /root/mihomo/config.yaml   # 校验，-d 指定工作目录，避免在 ~/.config 下留缓存
systemctl restart mihomo                                             # 或菜单 6
```

### 面板密钥

密钥是与 `external-controller` 同级的顶层 `secret` 字段，安装结束时打印一次，不写日志。之后在菜单 **10 → 5** 查看、生成或移除，改完要重新登录面板。禁用时脚本会提示监听范围。`mixed-port` 7890 始终不受密钥保护。

## 内核通道

| 通道 | 含义 |
|---|---|
| `stable` | 正式版内核，默认 |
| `alpha` | 测试版内核，版本号形如 `alpha-<哈希>`，可能不稳定 |

```bash
bash install.sh --channel stable   # 正式版（默认）
bash install.sh --channel alpha    # 测试版
```

没指定 `--channel` 时交互安装会问，非交互取默认值：全新安装 `stable`，覆盖安装沿用当前通道，当前是 alpha 就继续 alpha，不会悄悄换回正式版。

更新到当前通道最新版用菜单 2，切换通道用菜单 9。都只换内核二进制并重启服务，不动配置。已经在目标通道会提示不用重复操作。

脚本版本是三段式 SemVer，菜单页头显示带 `v` 前缀，以页头为准，本文不维护具体数字。内核版本单独记在 `/root/mihomo/version.txt`。

## 系统配置

IP 转发写在 `/etc/sysctl.d/99-mihomo-forward.conf`，卸载时一并删除，想保留的卸载后自己恢复。旧版的 `/etc/sysctl.d/99-ip-forward.conf` 卸载时只删脚本写的那两行。

下面两组是可选的系统准备。脚本会补依赖并自带镜像回退，只有系统源不可用或拉脚本超时才需要先做。

<details>
<summary>各发行版换源、更新与基础工具</summary>

**Debian 12 / 13（清华源，装 13 把四行里的 `bookworm` 全换成 `trixie`）**

```bash
cat > /etc/apt/sources.list <<'EOF'
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-updates main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-backports main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian-security bookworm-security main contrib non-free non-free-firmware
EOF
apt update && apt full-upgrade -y
apt install -y curl git wget nano
```

**Ubuntu 24.04（清华源，deb822 格式）**

```bash
cat > /etc/apt/sources.list.d/ubuntu.sources <<'EOF'
Types: deb
URIs: https://mirrors.tuna.tsinghua.edu.cn/ubuntu/
Suites: noble noble-updates noble-backports
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg

Types: deb
URIs: https://mirrors.tuna.tsinghua.edu.cn/ubuntu/
Suites: noble-security
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
EOF
apt update && apt full-upgrade -y
apt install -y curl git wget nano
```

24.04 之前仍写 `/etc/apt/sources.list`：把 `noble` 换成 `jammy`，格式还原为 `deb <镜像地址> jammy main restricted universe multiverse`。

**Fedora**

```bash
sed -e 's|^metalink=|#metalink=|g' \
    -e 's|^#baseurl=http://download.example/pub/fedora/linux|baseurl=https://mirrors.tuna.tsinghua.edu.cn/fedora|g' \
    -i.bak /etc/yum.repos.d/fedora.repo /etc/yum.repos.d/fedora-updates.repo
dnf upgrade --refresh -y
dnf install -y curl git wget nano bash
```

**Alpine**

```bash
sed -i -E 's|dl-cdn.alpinelinux.org|mirrors.tuna.tsinghua.edu.cn|g; s|/v3\.[0-9]+/|/v3.25/|g' /etc/apk/repositories && apk update && apk upgrade --available
apk update && apk upgrade
apk add curl git wget nano bash
```

升级到哪个版本就改成哪个版本名，比如 Alpine 从 3.25 升到 3.26

**Arch**

```bash
pacman -S --noconfirm reflector && \
  reflector --country China --age 6 --protocol https --sort rate --save /etc/pacman.d/mirrorlist && \
  pacman -Syyu --noconfirm
pacman -S --noconfirm curl git wget nano bash
```

Arch 报 PGP 签名错误，依次执行 `pacman-key --init`、`pacman-key --populate archlinux`、`pacman -Syu --noconfirm`。

</details>

<details>
<summary>各发行版开启 root 密码登录（PVE 容器默认关闭）</summary>

**Debian / Ubuntu**

```bash
apt install -y openssh-server && \
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
systemctl enable --now ssh
```

**Fedora / RHEL 系**

```bash
dnf install -y openssh-server && \
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
systemctl enable --now sshd
```

**Alpine**

```bash
apk add --no-cache openssh && \
mkdir -p /etc/ssh && ssh-keygen -A && \
sed -i 's/^#\?PermitRootLogin .*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
sed -i 's/^#\?PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
rc-update add sshd default && \
rc-service sshd restart
```

**Arch**

```bash
pacman -Sy --noconfirm openssh && \
ssh-keygen -A && \
sed -i 's/^#\?PermitRootLogin .*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
sed -i 's/^#\?PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
systemctl enable --now sshd
```

</details>

改的是 `sshd_config` 全局登录策略。只在受控内网开，用完建议改回密钥登录（`PermitRootLogin prohibit-password`）。

## 配套教程

装 mihomo 前后常一起用到的几篇，放在 `Tutorial/`：

- [Linux 系统安装 AdGuardHome](Tutorial/Linux%20%E7%B3%BB%E7%BB%9F%E5%AE%89%E8%A3%85%20AdGuardHome%20%E6%95%99%E7%A8%8B.md)
- [Linux 系统安装 SNMP](Tutorial/Linux%20%E7%B3%BB%E7%BB%9F%E5%AE%89%E8%A3%85%20SNMP%20%E6%95%99%E7%A8%8B.md)
- [Proxmox VE 系统换源](Tutorial/Proxmox%20VE%20%E7%B3%BB%E7%BB%9F%E6%8D%A2%E6%BA%90%E6%95%99%E7%A8%8B.md)
- [Proxmox VE 系统直通硬件](Tutorial/Proxmox%20VE%20%E7%B3%BB%E7%BB%9F%E7%9B%B4%E9%80%9A%E7%A1%AC%E4%BB%B6%E6%95%99%E7%A8%8B.md)

PVE / LXC 给容器直通 TUN 的步骤在 [pve-tun.md](./pve-tun.md)。

## 常见问题

**服务启动失败，日志提到 nftables 或 `auto-redirect`**

2.6.27 起安装器会自动装 `nftables`，老安装重跑安装命令即可补上；也可以手动装（`apt install -y nftables` / `apk add nftables`），或把 `tun.auto-redirect` 改 `false` 后重启。TUN 靠 `auto-route` 还能工作，只是少了自动重定向。

**容器里没有 `/dev/net/tun`**

按 [pve-tun.md](./pve-tun.md) 给 LXC 直通。直通不了 TUN 就失效，但 `mixed-port` 7890 还能用，把这台机器当 HTTP/SOCKS5 代理。

**面板打不开**

地址要以 `/ui` 结尾。确认防火墙或云安全组放行 9090。提示要密钥的，密钥在安装横幅里，或菜单 10 → 5 查看更换。只想本机访问就把 `external-controller` 改成 `127.0.0.1:9090`。

**7890 被外部扫到**

`mixed-port` 没鉴权，只能靠防火墙限来源。不需要局域网代理就关掉 `allow-lan`。

**安装命令 404 或 raw 拉不下来**

换 jsDelivr 镜像，或在原地址前加 `https://gh-proxy.com/`、`https://fastgit.cc/` 等前缀，这些也是脚本内置的备用镜像。脚本地址固定 `main` 分支，不接受位置参数。

**执行完 `install.sh` 不见了**

装成功后脚本删自己，正常。管道执行、在仓库源码目录运行、安装失败时都会保留。

**覆盖安装后自定义端口和规则没了**

覆盖安装只保留订阅段和面板密钥，其余恢复默认。自定义项先备份 `config.yaml`，装完合回去。

**添加订阅后没有节点**

订阅必须是 Clash / mihomo 兼容 YAML，`base64` 通用订阅不行。先在浏览器打开链接确认能下到内容，再看面板里对应 `provider` 刷新成功没有。

**日志时间对不上本地时间**

先补时区数据，再按服务器所在地设时区。先查自己的时区：

```bash
timedatectl list-timezones
```

```bash
# Debian / Ubuntu，下面用 Asia/Shanghai 举例
apt install -y tzdata && timedatectl set-timezone Asia/Shanghai
```

Alpine 没有 `timedatectl`，用软链接：

```bash
apk add --no-cache tzdata && \
  ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

**Alpine 上没有 `systemctl`**

Alpine 用 OpenRC：`rc-service mihomo start|stop|restart`，自启 `rc-update add mihomo default`，日志 `grep -i mihomo /var/log/messages | tail -n 50`（syslog 得在运行，安装器已自动启用）。

## 安全说明

仓库里没有任何订阅地址、节点信息或凭据。根目录 `config.yaml` 是不含订阅的默认模板，被 `.gitignore` 显式例外放行，必须随脚本分发。

`.gitignore` 挡住：`.env` 类、各类 `config*.yaml/yml/json`（根目录模板和 `*.example.*` 除外）、订阅与节点文件（`*.sub`、`subscription*`、`subscribe*`、`nodes.*`）、证书私钥（`*.pem`、`*.key`、`*.crt`、`*.p12`、`id_rsa*` 等）、日志备份和编辑器产物。忽略规则只对还没被 Git 跟踪的文件有效，已经 `git add` 过的不会自动移出，提交前自己确认。

目标机上 `config.yaml` 里的订阅链接和面板密钥不在本仓库范围内，自己保管。分享配置或截图前先脱敏。

运行风险：

- 脚本会改系统服务和 `sysctl` 参数，执行前请读源码，尤其是 `install.sh` 装依赖和写服务的部分。
- 面板默认监听 `0.0.0.0:9090`，保留密钥鉴权或用防火墙限来源。`mixed-port` 7890 不鉴权，同样不要直接暴露公网。
- 卸载会删 `/root/mihomo/` 下的配置和订阅，操作前确认要不要保留订阅配置。
- 本项目仅用于学习与自建网络环境，遵守所在地区法律法规。

[MIT](./LICENSE) 协议开源，© `Abcd789JK`。
