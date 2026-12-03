---
name: aliyun-cdt-node-onboarding
description: 配置单台阿里云香港 CDT ECS 服务器，使用 Alpine ISO/VNC 或官方 cloud-init 磁盘镜像，安装并验证 Xray 代理服务，处理相关云资源的费用与可选清理。适用于新建或补完单台 CDT 服务器。
---

# 阿里云 CDT 单节点服务器配置

目标：按用户授权配置一台阿里云 CDT ECS，使 Alpine 与 Xray 服务可用，并完成服务器级检查。此技能只涵盖云资源准备、系统安装、代理配置、节点验证和用户明确授权的资源清理；不涵盖流量保护、ECS 定时/流量触发启停、轮值、节点注册表或控制器接入。服务器内的 Xray 开机自启与日志轮转属于节点部署。

## 范围与授权

只要求梳理、报价或制作 skill 时不操作云资源。配置已有节点时先检查实际状态，不重建 ECS、不重装可用系统。创建收费资源、重装/格式化磁盘、删除 OSS 对象/镜像/快照均须有相应授权；教程和历史记录不构成授权。没有授权时提供步骤或标记未执行，不代替用户操作。

执行前确认账号、profile、地域、目标实例、架构、网络路径与费用边界。历史资源记录不是当前状态；不要混淆不同管理机或复用其他节点的 UUID、密钥、EIP 和配置实值。

同一项目可能同时有中国站和国际站账号。先用 STS 确认账号，再用 BSS 接入点确认站点：中国站 `business.aliyuncs.com`，国际站 `business.ap-southeast-1.aliyuncs.com`。站点决定账单和免费额度口径，不能把国际站 FAQ 套到中国站账号，反之亦然。共享带宽、EIP、镜像、快照和 OSS bucket 均按账号与地域隔离，不能跨账号复用。共享带宽的 `PayByTraffic`/`PayByDominantTraffic` 计费口径和 CDT 归属以官方文档及 CDT 流量接口为准，不能仅凭“都是 CDT 服务器”推断。

同账号已有服务器时，先区分新旧 ECS、EIP、镜像、快照和共享带宽；只操作本次目标。用户要求暂缓共享带宽时，新节点先用独立 EIP 完成部署，记录带宽接入待办，不迁移旧 EIP、不释放旧机。沿用会话中已有授权，不因教程、技能中的通用提醒重复索取确认。

## 执行路线

1. 读取 [云资源与凭据](references/cloud-and-credentials.md)，确认账号身份、CDT/ECS/EIP/网络和计费条件；秘密仅保存在受限凭据文件中，不写入代码、聊天、日志或普通文档。镜像导入还需要 ECS 服务角色 `AliyunECSImageImportDefaultRole` 及最小 OSS 读取权限；首次导入前核验，缺角色时不要反复重试。
2. 根据用户选择的安装方式读取 [社区教程 VNC 流程](references/community-iso-workflow.md) 或 [Alpine 与 Xray](references/alpine-and-xray.md)。使用 ISO/VNC 时，逐提示遵守教程记录；任何实际界面与教程不符或擦盘目标不明确时停止并核实，不猜测替代输入。采用官方 cloud-init 磁盘镜像时，核验镜像内 `AliYun` 数据源、默认管理用户、sshd 与 cloud-init 启动项，并用 KeyPairName + cloud-config 公钥验证登录；不要假定 ISO 一定可由 API 导入。
3. 安装 Alpine 后配置 SSH 管理、Xray 的 VLESS + XHTTP + REALITY 服务，并根据 [Clash Verge / Mihomo 兼容基线](references/alpine-and-xray.md#clash-verge-mihomo-版本兼容)选择经过验证的版本组合。每节点使用独立密钥与参数。
4. 按 [分层验收](references/alpine-and-xray.md#分层验收) 验证配置、服务进程、监听、重启恢复及 Clash Verge 端到端代理请求。逐项标记通过、失败或未执行；不把端口开放或配置可解析说成代理验收通过。验收结果有时效性：若账号已被现有守护或轮换器纳入，节点可能在验收后被外部启停；用 ActionTrail（`ResourceName` 过滤）和只读状态文件确认当前状态，不把历史验收写成当前可用，也不修改控制器、定时器或阈值。
5. 完成 [部署后的可选清理](references/community-iso-workflow.md#部署后的可选清理) 的费用和依赖核查。清理前区分导入镜像快照（`SnapshotType=imported` 或 `SnapshotForImage`，是安装介质）、配置后系统盘快照（`SnapshotType=user`、`SourceDiskType=system`，可作恢复点）和仍被镜像引用的快照（`Usage=image`）。先确认账号站点和该地域的 5 GB 免费额度口径，汇总全部快照；新快照的 `FullSnapshotSizeInBytes` 可能暂未填充，不能把 0 当作免费。孤立导入快照（`Usage=none` 且无自定义镜像引用）可在授权后删除；镜像仍被实例引用时，删除镜像需 `Force=true`，会失去干净重建/重置能力，删除镜像后再单独删快照。清理仅限本次资源，并清除本次敏感 VNC 临时文件。

## 凭据与安全边界

- 不要求用户在聊天中粘贴 AccessKey、私钥或密码。使用本机受限配置文件和命名 profile；核对文件权限与账号映射，不打印秘密值。
- ECS 安全组只开放本次需要的端口，SSH 仅限可信管理来源。新建资源前复核地域、报价、库存、磁盘和网络费用；创建超时先查询资源状态再重试，避免重复创建。
- Xray 服务端 REALITY 私钥只存服务器受限配置中；客户端配置仅包含服务端公钥及必要连接参数。
- 不自动启停其他 ECS，不修改控制器、定时器、流量阈值或客户端现有生产配置。
- 不要把包含 `PrivateKeyBody` 等秘密的完整 API 响应直接打印到终端。解析失败时只输出字段名和长度；若私钥片段已输出，立即删除该密钥对并重新生成，记录事件但不记录密钥内容。

## 交付

简述节点标识和资源映射（不含秘密值）、Alpine/Xray/Mihomo 版本、分层验收结果、OSS/镜像/快照保留或清理状态及未完成事项。明确区分实际执行和建议步骤；历史验收、当前运行状态、资源所有权和清理结果分开写，共享带宽、EIP、快照的账号归属必须写清。

价格、库存、镜像支持、软件版本和云产品规则可能变化；执行前重新核验当前账号与官方信息。社区教程中的版本、报价和操作截图仅作为教程记录，不是当前服务承诺。
