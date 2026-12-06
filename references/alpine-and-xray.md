# Alpine 与 Xray 设置

## 安装路线

- **官方 cloud-init 磁盘镜像**：确认来源、架构、磁盘格式、校验和、导入状态及磁盘属性；从系统盘启动，不重装已可用系统。核验镜像内 `/etc/cloud/cloud.cfg` 的 `datasource_list` 包含 `AliYun`、默认用户（通常为 `alpine`）、`sshd` 与 `cloud-init` 在默认 runlevel。导入时 `BootMode` 按镜像实际分区设置（带 BIOS boot 分区的 x86_64 镜像用 BIOS）。通过 `KeyPairName` 和 cloud-config `ssh_authorized_keys` 注入公钥，先验证密钥登录再加固 SSH；若 cloud-init 未执行或公钥未注入，回退 VNC，不假设登录方式。
- **ISO/VNC**：仅在明确采用且云平台实际支持时使用，不能把 ISO 当 cloud-init 磁盘镜像。ISO 文件大小与系统盘容量相互独立（例如约 61 MiB ISO 可导入为声明 1 GiB 系统盘的镜像，具体容量以用户目标与 API/控制台实际校验为准），创建实例时须核对系统盘与目标容量一致、无多余数据盘。不同版本 `setup-alpine` 提示可能不同，不把 `Try boot media` 固定解释为某种含义；擦盘前核实候选设备为唯一目标云盘、容量吻合、模式为 `sys`。安装后必须重启并确认从硬盘启动，不在内存救援环境内宣称持久化成功。社区教程逐提示输入见 [社区 ISO/VNC 流程](community-iso-workflow.md#vnc-安装教程逐步操作)。

## 基础系统与 SSH

核验系统版本/CPU、根分区余量、DHCP/默认路由、DNS 与时间同步。EIP 是云侧映射，不一定出现在网卡地址中；DNS 搜索域不写成 nameserver；APK 仅使用与系统版本匹配的稳定版 `main`/`community`（若逐字复现社区教程，VNC 阶段以教程记录为准，不在安装阶段混入运维基线）。

SSH 加固与安装阶段分开：教程不创建普通用户时不声称已有普通管理员。后续加固可采用 root 仅密钥登录（`PermitRootLogin prohibit-password`）或按用户选择建普通管理用户。先验证第二个密钥会话，再禁用密码与键盘交互认证；`sshd -t` 通过后重载/重启 sshd，重新验证跳板路径。Alpine 可能提供 `doas` 而无 `sudo`，先查实际提权工具；文件先传到用户可写的受限临时路径再提权安装。私钥仅在本机时可用 `ProxyJump`，无需复制到跳板。

## 代理基线

本项目使用 **VLESS + XHTTP(auto) + REALITY，TCP 443**。生成客户端配置前先确认客户端内核支持 XHTTP 与 REALITY 及对应字段，不擅自将 XHTTP 改为 WebSocket。客户端参数按节点独立生成（地址、端口、UUID、network/path、SNI、REALITY 公钥、short ID、fingerprint），不复制服务端私钥。

1. **版本与校验**：从官方发布源选择与架构匹配、客户端兼容的稳定 Xray 版本并验校验和；不写死“最新版”，升级前保留回滚二进制。
2. **独立参数**：每节点独立生成 UUID、REALITY 密钥对、short ID、XHTTP path；按当前版本核验命令输出字段，不通过打印私钥排查空私钥错误。
3. **target/SNI 实测**：从目标节点实测 target/SNI 的 DNS、TLS 与连通性并与客户端一致（历史用过 `www.debian.org` 或 `www.cloudflare.com`，部分节点曾出现 Debian 超时，不可盲抄）。
4. **无特权运行与权限**：独立无特权 `xray` 用户运行；`/etc/xray` `0750 root:xray`，配置 `0640 root:xray`，日志目录及已有日志文件对 `xray` 可写。二进制赋 `cap_net_bind_service=ep` 监听 443（替换二进制会丢失 capability，升级后用 `getcap` 复查）。除 root 配置检查外，以服务实际身份验证配置可读、日志可写与真实进程监听；不靠 `chmod 777`、公开私钥或改用 root 绕过。
5. **日志与小盘维护**：关闭不需要的访问日志，保留 `warning` 错误日志；按 1 MiB 轮转、留两份压缩副本，`crond` 每 15 分钟检查（非瞬时硬上限）。小盘维护用 `apk cache clean`、受控日志轮转和 `df -h`，不整目录删除 `/var/lib/apk`、`/etc`、密钥或 `/var/log`。

- **OpenRC 常见权限坑**：`start_pre` 若以 root 运行 `xray run -test`，会创建 root 独占的 `/var/log/xray/error.log`（如 `0600 root`），导致 `xray` 用户启动报 `permission denied`，`supervise-daemon` 显示 `started` 但子进程持续重启。修复：在 `start_pre` 检查后对已有日志文件执行 `chown xray:xray && chmod 0600`，或直接以服务用户执行检查；验收必查真实子进程和 443 监听，不能只看 `rc-service status`。
- **OpenRC 服务与网络**：init 脚本使用 `need networking`（旧模板曾写不存在的 `need net`，勿盲复制），先在目标系统确认网络服务名。BBR/FQ 仅在内核支持且属本次范围时配置，分别验证当前拥塞控制、网卡 qdisc 与持久化。

### Clash Verge / Mihomo 版本兼容

针对 **VLESS + XHTTP + REALITY**，分别核对 Clash Verge 实际运行的 Mihomo 内核版本（不只看应用版本）与服务端 Xray-core 版本：

- **实测基线（2026-11-13）**：Xray-core `v26.3.27` + 独立 Mihomo `v1.19.33`，经 VLESS + XHTTP(auto) + REALITY 访问 Cloudflare 返回 HTTP/2 200，系统重启后自启恢复。新节点默认沿用 `v26.3.27`（勿将预发布 `v26.6.27` 当生产推荐）。Mihomo `v1.19.22+` 为支持 XHTTP 的候选范围（截至 2026-11-12 稳定版 `v1.19.34`），但未实测版本不宣称已验证；独立 Mihomo 测试不等于用户设备 Clash Verge 已导入测试。
- **高版本 Xray 限制（截至 2026-11-12）**：Mihomo 文档声明不考虑与 Xray `v26.7.11+` 兼容；`v26.7.11+` 默认 REALITY `minClientVer` 与 Mihomo 发送的 `1.8.2` 不符，`v26.9.8+` 增加 ML-KEM 握手要求。默认组合中 Mihomo 不要启用 `support-x25519mlkem768`（省略或 `false`）。若因明确需求升级至 `v26.7.11+`，须在服务端 `realitySettings` 设 `"minClientVer": "1.8.2"`；若用 `v26.9.8+`，Mihomo 另设 `support-x25519mlkem768: true` 并使用 `chrome` 指纹，再做端到端实测（不在默认支持矩阵内）。
- **字段对应**：Mihomo 的 `network: xhttp`、`xhttp-opts.{path,host,mode}`、`servername`、公钥、short ID、fingerprint 须与服务端一致；握手失败时不擅自改为 `ws`。

每次新增或升级后按序验收：

1. 核对 Clash Verge 实际 Mihomo 内核版本 `>= v1.19.22`。
2. 核对服务端 `xray version` 与批准组合一致（高版本同时核对 `minClientVer` / ML-KEM / fingerprint）。
3. 执行 `xray run -test -config /etc/xray/config.json` 并重启服务。
4. 在 Clash Verge 单独测试该节点，确认 REALITY 握手、XHTTP 传输及经代理 HTTPS 请求成功。
5. 观察 RSS、FD 与连接数（`v26.3.27` 有高并发 ~150 用户场景内存/连接增长报告，低并发节点仍需在目标负载下观察）。

兼容依据：[Xray `v26.3.27`](https://github.com/XTLS/Xray-core/releases/tag/v26.3.27)、[Xray `v26.11.9`](https://github.com/XTLS/Xray-core/releases/tag/v26.11.9)、[Mihomo `v1.19.34`](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.34)、[Mihomo XHTTP `v1.19.22`](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.22)、[Mihomo REALITY 兼容声明](https://wiki.metacubex.one/config/proxies/tls/#reality-opts)、[minClientVer #2967](https://github.com/MetaCubeX/mihomo/issues/2967)、[ML-KEM #3193](https://github.com/MetaCubeX/mihomo/issues/3193)、[Xray `v26.3.27` 资源增长 #6684](https://github.com/XTLS/Xray-core/issues/6684)。

## 自启故障诊断

若出现“SSH 正常、`/etc/runlevels/default/xray` 已存在、手动 `rc-service xray start` 正常，但开机未自启（或 `rc-status default` 未列出 xray）”：

1. 查 OpenRC 状态、真实进程/监听、配置检查、目录与日志权限、低端口 capability。
2. 查 `default` runlevel、网络依赖与开机日志是否执行过 `xray`。
3. 查系统时间、配置文件未来时间戳（如 `loadkmap` 时间戳超前导致依赖缓存陈旧）及运行时/持久 OpenRC 依赖缓存。
4. 备份后修正证实的时间问题，执行 `rc-update -u` 重建依赖缓存并核验持久化结果，不盲删缓存。
5. 必要时增加 `/etc/local.d/xray.start`（调用 `rc-service xray start`，`0755 root:root`）并将 `local` 加入 `default`；手动执行仅验证钩子，不能替代完整重启验收。

所有排障与修复后都必须做一次完整重启验收，并将结果记入受控本地运维文档。

## 分层验收

| 层级 | 内容 | 不代表 |
|---|---|---|
| 配置 | `xray run -test -config /etc/xray/config.json` | 服务已启动 |
| 进程/监听 | OpenRC、无特权用户、TCP 443（无 `ss` 时用 `netstat`） | 外网可达 |
| 外部端口 | 可信管理来源探测 TCP 443 | REALITY 握手/代理请求成功 |
| 完整代理 | 正确客户端与节点独立参数经代理访问 HTTPS | 重启自启正常 |
| 系统重启 | 无人工干预下自动恢复进程与外部连接 | ECS 停机/启动已验证 |
| ECS 停止/启动恢复 | 仅在明确授权后执行本节点停机/启动并验恢复 | CDT 费用抵扣；不验证其他实例 |
| 当前状态 | 验收后再次核对实例与服务实时状态，识别外部守护/轮换器启停 | 历史验收仍持续有效 |

涉及中断或停机的测试前先确认授权并说明影响；未获启停授权时完成无扰动检查并列出缺项。外部控制器状态核验见 [外部控制器与当前状态核验](cloud-and-credentials.md#外部控制器与当前状态核验)；配置后快照与资源清理见 [收尾、恢复点与清理](cleanup-and-recovery.md)。
