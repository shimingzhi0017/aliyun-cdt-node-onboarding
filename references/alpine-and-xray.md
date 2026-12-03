# Alpine 与 Xray 设置

## 安装路线

- **官方 cloud-init 磁盘镜像**：确认来源、架构、磁盘格式、校验和、导入状态及磁盘属性；从系统盘启动，验证管理用户和云 SSH 公钥注入。不要对已安装系统重新执行擦盘安装。核验镜像内 `/etc/cloud/cloud.cfg` 的 `datasource_list` 包含 `AliYun`，默认用户通常为 `alpine`，`sshd` 与 `cloud-init` 已在默认 runlevel。导入时 `BootMode` 按镜像实际启动方式设置（带 BIOS boot 分区的 x86_64 镜像用 BIOS）。用 KeyPairName 和 cloud-config `ssh_authorized_keys` 注入公钥，先验证密钥登录，再加固 SSH；若 cloud-init 未执行或公钥未注入，回退 VNC，不假设登录方式。
- **ISO/VNC**：仅在明确采用且云平台实际支持该启动路线时使用；不能把 ISO 当 cloud-init 磁盘镜像。ISO 文件大小与系统盘容量是两件事：例如约 61 MiB 的 Alpine ISO 可以导入为声明 1 GiB 系统盘的镜像，创建实例时仍须核对实际系统盘为 1 GiB、无额外数据盘。不同 Alpine/启动介质版本的 `setup-alpine` 提示可能不同；不得把 `Try boot media` 固定解释为“重新探测”或“安装到云盘”。按屏幕提示核实其候选设备确为唯一目标云盘、容量吻合，并确认安装模式为 `sys`；任何擦盘/格式化确认前再次检查设备名及容量。安装后必须重启、确认从硬盘启动，不在内存救援环境里配置完服务就认定持久化成功。

## 基础系统

核验系统版本/CPU、根分区余量、DHCP/默认路由、DNS、时间同步。EIP 是云侧映射，不一定出现在网卡地址中。DNS 搜索域字段不能写成 nameserver；APK 只使用与系统版本匹配的稳定版 main/community。注意：若用户要求逐字复现社区教程，VNC 输入应以 [社区教程逐步操作](community-iso-workflow.md#vnc-安装教程逐步操作) 为准；此处是本项目后续运维基线，不应混入或改写教程步骤。

SSH 管理方式与教程安装阶段分开处理：教程不创建普通用户时，不擅自声称已有管理员账号。可以在后续加固阶段使用 root 仅密钥登录（`PermitRootLogin prohibit-password`），或在用户选择后配置普通管理用户。先验证第二个密钥会话，再禁用密码和键盘交互认证；`sshd -t` 通过后重载/重启 sshd，重新验证跳板路径。Alpine 可能提供 `doas` 而没有 `sudo`，先检查实际身份/提权；文件先传到用户可写的受限临时位置再提权安装。当前机器的 SSH 别名不一定在跳板上存在；私钥只在本机时可用 ProxyJump，无需复制到跳板。

## 代理基线

本项目使用 **VLESS + XHTTP(auto) + REALITY，TCP 443**。

客户端生成配置前验证实际内核/版本支持 XHTTP 与 REALITY，以及对应字段；不把 XHTTP 擅自换成 WebSocket 来让 YAML 表面通过。节点专用客户端参数从该节点生成，包含地址、端口、UUID、network/path、SNI、REALITY 公钥、short ID 与指纹，不复制服务端私钥。

1. 官方发布源选择与目标架构匹配、客户端兼容的稳定 Xray 版本，验证校验和；历史不同节点用过不同版本，不写死“最新版”。升级前保留回滚二进制。
2. 每节点独立生成 UUID、REALITY 密钥对、short ID、XHTTP path。命令、输出字段和配置结构按该版本核验，曾有空私钥导致启动失败；不可通过打印私钥来排查。
3. 从节点测试 target/SNI 的 DNS、TLS 和连通性，与客户端保持一致；历史使用 www.debian.org 或 www.cloudflare.com，其中 Debian 站点曾在另一节点超时，不能统一照抄。
4. 独立无特权 xray 用户运行；配置 `0640 root:xray`，日志目录 xray 可写。二进制用 `cap_net_bind_service=ep` 监听 443；替换文件会丢失 capability，升级后检查 getcap。配置检查通过不证明实际监听权限正确。
5. 关闭不需要的访问日志，保留 warning 错误诊断；日志按 1 MiB 轮转、保留两份压缩副本，crond 每 15 分钟检查。这不是瞬时日志大小硬上限。

无特权运行需同时满足目录与文件权限：例如 `/etc/xray` 为 `0750 root:xray`，配置为 `0640 root:xray`；配置文件可读而父目录不可遍历仍会启动失败。日志父目录及已存在的日志文件均须允许 xray 用户写入，避免 root 运行过测试后留下 root 独占的日志文件。除 root 的配置检查外，还需以服务实际身份验证配置可读、日志可写及进程启动；不靠 `chmod 777`、公开私钥或改用 root 服务绕过错误。以重启后真实进程和监听为最终证据。

常见启动失败：`start_pre` 以 root 执行 `xray run -test` 会创建 root 独占的 `/var/log/xray/error.log`（如 `0600 root`），服务以 xray 用户启动时报 `permission denied`；`supervise-daemon` 仍显示 started，但子进程在重启循环。修复方式是在 `start_pre` 的配置检查后对已存在的日志文件执行 `chown xray:xray` 和 `chmod 0600`，或让检查以服务用户运行；验证时必须看实际子进程和监听，而不是只看 `rc-service status`。

### Clash Verge / Mihomo 版本兼容

针对本项目的 **VLESS + XHTTP + REALITY**，分别选择 Clash Verge 的 Mihomo 内核版本和服务器 Xray-core 版本。Mihomo 从 `v1.19.22` 起支持 XHTTP；截至 2026-11-12，官方稳定版为 `v1.19.34`，Clash Verge 要确认实际运行的内核版本，不只看应用版本。

**部署实测基线**：2026-11-13（北京时间）本次节点使用 Xray-core `v26.3.27` 与独立 Mihomo `v1.19.33`，通过 VLESS + XHTTP(auto) + REALITY 请求 Cloudflare 得到 HTTP/2 200，系统重启后 Xray 自动恢复；这是已经实测的组合。Mihomo `v1.19.22+` 是候选支持范围，不能据此宣称所有后续版本都已兼容验证。生成独立 Clash Verge 配置，并记录实际测试的内核版本；独立 Mihomo 测试不等于已在用户设备的 Clash Verge 中导入、启用或测试。

新节点默认沿用上述 Xray 版本并核验官方校验和，不自动安装最新版。截至 2026-11-12，Xray-core 最新稳定版虽为 `v26.11.9`，但 Mihomo 官方文档明确表示不考虑与 Xray `v26.7.11+` 的兼容；Xray `v26.7.11+` 的默认 REALITY 最低客户端版本也与 Mihomo 发送的 `1.8.2` 不符，Xray `v26.9.8+` 还增加了 ML-KEM 握手要求。以上为该日期的兼容记录，升级前需重新核验官方说明和端到端行为。

不要把问题报告中提及的 Xray `v26.6.27` 直接当作生产推荐：该 tag 是预发布版本；默认基线选择较早的稳定版 `v26.3.27`。

与默认组合配套，Mihomo 节点配置中不要启用 `support-x25519mlkem768`（省略或显式 `false`），以免客户端向旧 REALITY 服务端发送该扩展。若因其他明确需求采用 Xray `v26.7.11+`，必须另行协调两端：服务端设置 `minClientVer: "1.8.2"`；若采用 `v26.9.8+`，Mihomo 还需设置 `support-x25519mlkem768: true`，并使用支持该扩展的 `chrome` 指纹；之后做端到端实测，不能仅凭配置可解析认定兼容。此组合不属于默认支持矩阵。

服务端 `minClientVer` 字段位置示例（仅用于采用 Xray `v26.7.11+` 的升级方案，合并到已有 `realitySettings`）：

```json
"realitySettings": {
  "minClientVer": "1.8.2"
}
```

Clash Verge 的 VLESS 节点字段需与同一服务端配置匹配：`network: xhttp`、`xhttp-opts.path`、`xhttp-opts.host`、`xhttp-opts.mode` 对应 Xray 的 XHTTP 设置；`servername`、REALITY 公钥、short ID 和 fingerprint 对应 REALITY 入站。不要因 REALITY 握手失败就把 `xhttp` 擅自改成 `ws`。

每次新增/升级后按此顺序验收：

1. 在 Clash Verge 查看运行内核版本，确认 Mihomo 至少为 `v1.19.22`。
2. 在服务端确认 `xray version` 与批准的兼容组合一致；若版本为 `v26.7.11+`，检查实际生效的 `minClientVer`；若版本为 `v26.9.8+`，同时核对 Mihomo 的 ML-KEM 开关和 fingerprint。
3. 执行 `xray run -test -config /etc/xray/config.json`，成功后重启服务。
4. 在 Clash Verge 单独测试该节点，确认 REALITY 握手、XHTTP 传输及经代理发出的 HTTPS 请求均成功；只通过 YAML 解析或 TCP 端口探测不算完成。
5. 持续观察 Xray RSS、文件描述符和连接数。Xray `v26.3.27` 有高并发 XHTTP+REALITY 场景下连接/内存持续增长的报告；报告约 150 个并发用户，不代表所有负载必然复现。本项目低并发节点仍需在目标负载下观察，不将一次连通测试当作容量或长期稳定性验收。

版本兼容依据：[Xray-core `v26.3.27` 稳定发布](https://github.com/XTLS/Xray-core/releases/tag/v26.3.27)、[Xray-core `v26.11.9` 稳定发布](https://github.com/XTLS/Xray-core/releases/tag/v26.11.9)、[Mihomo `v1.19.34` 发布](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.34)、[Mihomo XHTTP 支持发布记录](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.22)、[Mihomo 对 Xray `v26.7.11+` 的兼容声明](https://wiki.metacubex.one/config/proxies/tls/#reality-opts)、[REALITY `minClientVer` 兼容问题](https://github.com/MetaCubeX/mihomo/issues/2967)、[Xray `v26.9.8+` ML-KEM 握手要求及 Mihomo 设置](https://github.com/MetaCubeX/mihomo/issues/3193)、[Xray `v26.3.27` 高并发资源增长报告](https://github.com/XTLS/Xray-core/issues/6684)。

OpenRC 使用 supervise-daemon，核验运行用户、退出恢复、日志及资源限制。OpenRC init 脚本应使用 `need networking`（旧模板曾写不存在的 `need net`，不能盲复制）；实际网络服务名称先在目标系统确认。

BBR/FQ 仅在内核支持、属于本次范围时配置；分别验证当前拥塞控制、网卡实际 qdisc、模块/sysctl 持久化，不能只写配置文件就称生效。

## 自启故障诊断

历史出现“SSH 正常、xray 已加入 default，开机却没有运行；手动启动成功”。新增具体症状：服务已 `rc-update add` 且 `/etc/runlevels/default/xray` 存在，但 `rc-status default` 不列出 xray、开机日志也没有启动记录；手动 `rc-service xray start` 正常。此时执行 `rc-update -u` 重建依赖缓存，并再做一次完整重启验收，不能只凭手动启动成功就结束。依次核验：

1. OpenRC 状态、实际进程/监听、配置检查、目录权限和低端口 capability。
2. default runlevel、网络依赖、开机日志是否执行过 xray。
3. 系统时间与配置未来时间戳、运行时/持久 OpenRC 依赖缓存是否包含 xray。部分节点曾因 loadkmap 配置时间戳超前导致依赖缓存持续陈旧，不能只做 rc-update add。
4. 备份后修正证实的时间问题，使用该版本支持的重建方式（如 `rc-update -u`），核验运行时及持久化结果，不盲删缓存。
5. 必要时增加 `/etc/local.d/xray.start`，内容调用 `rc-service xray start`，权限 `0755 root:root`，将 local 加入 default。手动执行 local 只验证钩子；local 未启用本身不能证明是原 xray 服务未启动的根因。

增加过 local 钩子且手动执行通过后，完整重启自启仍需单独验收，并将排障结果记录在受控的本地运维文档中。

## 分层验收

| 层级 | 内容 | 不代表 |
|---|---|---|
| 配置 | xray run -test -config /etc/xray/config.json | 服务已启动 |
| 进程/监听 | OpenRC、无特权用户、TCP 443；没有 ss 时用 netstat | 外网可达 |
| 外部端口 | 指定可信管理来源连接 TCP 443 | REALITY 握手/代理请求成功 |
| 完整代理 | 正确客户端和节点独立参数，通过代理访问 HTTPS | 重启自启正常 |
| 系统重启 | 无人工启动时自动恢复进程与外部连接 | ECS 节省停机/启动已验证 |
| ECS 停止/启动恢复 | 仅在明确授权对本节点执行停止/启动后，确认服务自动恢复 | 实际 CDT 费用抵扣；不验证其他实例 |
| 当前状态 | 验收后再次查询实例/服务状态，识别外部守护/轮换器的启停 | 历史验收仍有效 |

涉及中断连接或实例停止的测试前，确认获得授权并说明影响。此技能不切换流量到其他节点，也不协调轮值系统；未获启停授权时完成无扰动检查并明确列出缺项。

验收完成不等于持续可用。若节点被现有控制器接管，可能在验收后被停止；用 ActionTrail（`ResourceName` 过滤）和只读状态文件确认 `StopInstance`/`StartInstance` 的调用者，不修改控制器，也不把历史结果写成当前可用。

小磁盘维护用 apk cache clean、受控日志轮转和 df -h，不整目录删除 `/var/lib/apk`、`/etc`、密钥或 `/var/log`。OSS/镜像/快照等收费资源的清理须按用户授权，并保留可行恢复方案。配置完成后，如获授权创建系统盘快照作为恢复点，记录快照 ID、实际容量和状态；导入镜像/快照是安装介质，不是配置后备份，不能替代系统盘快照。
