# 社区 Alpine ISO/VNC 部署流程

仅在用户选择社区 ISO/VNC 路线时读取本文件。

参考文章：[使用阿里云CDT 享受每月200G/4元高速流量](https://bbs.biliup.rs/t/topic/46)（2025-08-21）。本技能仅采用文章中“OSS 上传 Alpine ISO → 导入自定义镜像 → 创建抢占式 ECS → 配置 EIP/共享带宽 → VNC 安装”的服务器部署部分；文章后续的“保活服务器”与自动启停脚本不在本技能范围内。文章中的 Alpine 3.20.2 x86_64（约 61 MiB）、“200G/4 元”、报价和截图仅作当时记录，执行时以当前账号与官方 API/控制台为准。

| 教程步骤 | 本项目执行要求 | 完成证据 |
|---|---|---|
| 香港 OSS bucket 上传 Alpine virt ISO | 确认目标架构、官方来源与校验值；bucket 私有，导入 URL/签名仅在受限临时位置使用 | ISO 版本、架构、校验结果；bucket/object 标识（不含签名 URL） |
| 导入自定义镜像 | 确认地域、架构、服务角色、镜像状态及声明系统盘容量；ISO 字节数不代表云盘大小 | 镜像 ID、`Available` 状态、磁盘属性与最小系统盘要求 |
| 创建抢占式 ECS（暂不分配 IP） | 实时报价并确认 Spot 策略、库存、网络、目标系统盘容量（教程示例为 1 GiB，以 API/控制台校验为准）与无多余数据盘；超时按 ClientToken/标签核对 | ECS ID、状态、规格、Spot 策略、VPC/交换机、安全组、磁盘清单 |
| 创建 EIP、绑定实例、加入共享带宽 | 分开核对 EIP 与共享带宽计费口径、峰值和 CDT 条件（见 [云资源与凭据](cloud-and-credentials.md#共享带宽计费口径与-cdt-归属)） | EIP 绑定关系、共享带宽成员关系、计费/CDT 核验时间 |
| VNC 首次启动并运行 `setup-alpine` | 按下文逐提示记录执行；未特别标注的提示保留默认并回车 | 按教程完成安装并 `reboot` |
| 手动配置 DNS、curl 和 APK 源 | 按教程 `setup-dns`、`apk add curl` 及可选源执行；edge 源保持可选 | 命令与结果记录 |

## VNC 安装：教程逐步操作

本节原样记录教程正文与截图中的提示和输入（`us`、`sosel`、`PRC`、`49`、`vda`、`sys`、`nameserver`、`223.5.5.5`）；实际界面若与记录不符，停止核实，不猜测替代项。

### 1. 登录并启动安装向导

1. 在 ECS 控制台打开该实例 VNC。
2. 用户名输入 `root`，密码留空，进入 `localhost:~#`。
3. 执行 `setup-alpine`。

### 2. 依次回答 `setup-alpine`

未标注项直接回车采用默认值；截图标注项如下：

| 顺序 | 安装器提示/项目 | 按教程输入 |
|---|---|---|
| 1 | `Select keyboard layout` | `us`，随后 variant 选 `us` |
| 2 | `Enter system hostname` | `sosel` |
| 3 | 初始化网络接口 | 默认 `eth0` → `dhcp` → 手动网络配置 `n` |
| 4 | `New password` / `Retype password` | 输入并确认 root 密码（截图红字“输入用户名”与实际提示不符，教程无独立建用户步骤） |
| 5 | `Which timezone are you in?` | `PRC` |
| 6 | `HTTP/FTP proxy URL` | 回车（`[none]`） |
| 7 | `Which NTP client to run?` | 回车（`[chrony]`） |
| 8 | APK mirror 选择 | `49`（`mirrors.aliyun.com`；以实际列表对应编号为准，不符则核实） |
| 9 | `Setup a user?` | 回车（`[no]`） |
| 10 | `Which SSH server?` | 回车（`[openssh]`） |
| 11 | `Allow root ssh login?` | `yes` |
| 12 | `Enter ssh key or URL for root` | 回车（`[none]`） |

VNC 自动输入时，每次先确认当前提示与焦点再发送对应输入，禁止把密码与后续答案整段排队。若密码误落入可见输入框，不复制该文本、不保留含密码截图作验收证据，确认状态后重设密码并清理截图。后续 SSH 密钥加固另行执行与记录，不冒充教程原步骤。

### 3. 安装到磁盘并重启

顺序：`y` → `vda` → `sys` → `y` → `reboot`。

1. `No disks available. Try boot media /media/vda? (y/n)` 输入 `y`。
2. 磁盘列表选 `vda`（教程截图为 `1.1 GB`）。
3. `How would you like to use it? ('sys', 'data', 'crypt', 'lvm')` 输入 `sys`。
4. 擦除 `vda` 确认输入 `y`。
5. 安装完成后执行 `reboot`。

### 4. 配置 DNS 并验证解析

1. 重启后重新通过 VNC 登录，执行 `setup-dns`。
2. `DNS domain name?` 按截图输入 `nameserver`（仅作教程截图原样记录；后续按 [Alpine 与 Xray](alpine-and-xray.md#基础系统与-ssh) 执行运维基线加固时再纠正搜索域，不在 VNC 阶段混改教程步骤）。
3. `DNS nameserver(s)?` 输入 `223.5.5.5`。
4. 执行 `ping baidu.com`，确认收到解析回包后 `Ctrl+C` 结束。

### 5. 安装 curl 与（可选）APK 源

1. 执行 `apk add curl`。
2. （可选）`/etc/apk/repositories` 取消注释 `community` 源；教程示例为 `v3.18`（实际运维基线应匹配系统版本）：
   - 普通源：`http://mirrors.aliyun.com/alpine/v3.18/main`、`http://mirrors.aliyun.com/alpine/v3.18/community`
   - 可选 edge 源：`http://mirrors.aliyun.com/alpine/edge/community`、`http://mirrors.aliyun.com/alpine/edge/testing`

## 不照搬的做法

- **不按 ISO 大小设系统盘**：ISO 是安装介质，系统盘按用户目标要求与 API/控制台实际校验设置（社区教程示例为 1 GiB），并在镜像属性与实例系统盘两处核对。
- **不盲猜安装器差异**：实际 VNC 界面若与 `y`、`vda`、`sys`、`y` 不符，记录差异并停止，不自行替换设备名或安装模式。
- **不公开对象或泄漏签名 URL**：导入授权 URL 含临时凭据，不打印、不入普通日志或公开文档，任务后撤销/过期。
- **不把 AccessKey 写入脚本或聊天**：云 API 操作仅用受限命名 profile。
- **不部署教程后续保活脚本**：自动启停、cron、timer 或轮值集成不在本技能范围。
- **不因教程文字自动删资源**：OSS/镜像/快照清理须核对依赖、费用并获授权。
- **不把“200G/4 元”“2G 带宽”当承诺**：额度、计费资格、带宽峰值与价格均按当前账号和官方规则实时核验。

## 后续步骤

- 基础系统加固、Xray 配置与分层验收见 [Alpine 与 Xray](alpine-and-xray.md)。
- 配置后系统盘快照、OSS/镜像/快照清理与部署记录模板见 [收尾、恢复点与清理](cleanup-and-recovery.md)。
