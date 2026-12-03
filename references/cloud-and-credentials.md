# 云资源与凭据

## 身份与秘密

查看现有配置中的名称与元数据，不打印完整配置。使用用户指定的 Aliyun 命名 profile 核对 STS 身份，并将用户标签、真实账号、地域和目标实例 ID 对应起来；不凭邮箱前缀判断账号相同。配置新资源前确认目标 ECS 与架构，不从实例列表顺序猜选目标。

| 用途 | 保存方式 | 边界 |
|---|---|---|
| 账号管理 | 本机 `~/.aliyun/config.json` 中的独立命名 profile，权限 `0600` | 不覆盖已有 profile、不改变默认账号、不放到业务 ECS |
| 节点 SSH | 指定管理机 `~/.ssh/<独立私钥>`，权限 `0600` | SSH 别名、用户和跳板须匹配目标实例，不跨账号混用 |
| Xray REALITY | 节点 `/etc/xray/config.json` 等受限配置 | 私钥不进入客户端配置、skill、聊天或普通文档 |

不要要求用户把 AccessKey 粘贴到聊天。避免 cat 含秘密的文件、把秘密拼进命令行、启用 shell tracing 或打印签名 URL。使用受限临时文件传递敏感内容；清理本次临时副本，不擅自删除用户原始附件或正式凭据。

profile 可能保存在管理跳板而非本机，操作前确认实际配置路径和命令执行主机。只查看 profile 名和字段名，指定命名 profile 调用 STS；不要打印完整 JSON。Aliyun CLI 的 `region_id` 与 ossutil 配置的 `region` 字段不同，两者的 profile 文件不能直接互换。遇到 OSS 区域或凭据为空，先定位实际 ossutil 可执行文件及其配置格式，不覆盖正式 Aliyun profile。确需转换时，用结构化解析器读取指定 profile，创建 `0600` 临时 OSS 配置，在 `finally` 中删除；不将 AK/SK 作为命令行参数传递。ossutil v2 的默认节是 `[default]`，使用 `accessKeyID`、`accessKeySecret`、`region` 和适用的 `endpoint`。

账单 API 接入点取决于账号站点，不等同于 ECS 所在地域。先在两个接入点分别调用 `QueryAccountBalance` 确认站点：中国站使用 `business.aliyuncs.com`（余额通常为 CNY），国际站使用 `business.ap-southeast-1.aliyuncs.com`（通常为 USD）。只有成功的那个接入点才是该账号的账单入口；遇到 `NotApplicable` 先核对站点和接入点，不据此认定无费用或增加权限。`QueryInstanceBill` 的 `BillingCycle` 格式是 `YYYY-MM`，不是 `YYYYMM`。新资源的账单可能延迟或返回 0 条记录，不能据此认定免费；余额为 `0.00` 也不阻止 DryRun 通过，但意味着欠费风险。参见 [官方 QueryInstanceBill 说明](https://www.alibabacloud.com/help/en/user-center/developer-reference/api-bssopenapi-2017-12-14-queryinstancebill)。

本技能仅需完成服务器配置，不要求为自动守护或轮值创建 RAM 凭据，也不要求授予 CDT 查询、ECS 启动或停止权限。若部署工具确需云 API 权限，按本次任务最小化授权，并在操作前说明用途。

## 云资源顺序

1. **CDT 与费用**：确认正确账号、地域、CDT 服务状态及适用计费方式；核对同账号资源可能共享的流量和当前产品规则。控制台显示已启用不代表实际账单已抵扣。计费口径和 CDT 归属以当前官方文档及 CDT 流量接口为准，不凭产品名或“都是 CDT 服务器”推断。
2. **磁盘与镜像**：确认镜像来源、架构、校验值、声明磁盘容量及实例系统盘要求。教程中的 1 GiB 是其示例设置，不代表当前镜像或规格都支持；以目标控制台/API 实际校验为准。
3. **抢占策略**：按用户选择配置抢占策略、中断行为和价格上限。重新核验报价与库存，不写死历史价格或假定持续有容量。创建前后核对 ECS 状态和磁盘清单。
4. **网络**：核对 VPC、交换机、安全组的账号、地域和可用区；按需求分配 EIP。共享带宽按账号+地域隔离，不能把本账号 EIP 加入其他账号的包；新账号如需 1000 Mbps，需在本账号新建共享带宽包，计费口径按项目选择 `PayByTraffic` 或 `PayByDominantTraffic`，两者都可能由 CDT 结算，不能仅凭计费口径名称判断 CDT 资格。只有明确需要且核验费用与 CDT 条件后才创建。创建后用 `AddCommonBandwidthPackageIp` 绑定 EIP（`IpInstanceId` 为 EIP 的 AllocationId，`IpType=EIP`），再核对 EIP 的 `Bandwidth` 与 `BandwidthPackageId`。1000 Mbps 是峰值上限，不增加 CDT 月额度。
5. **安全组**：仅开放所需代理端口；SSH 22 限可信管理来源 `/32`。先验证当前跳板/出口和管理路径，不沿用过期来源地址。
6. **失败处理**：创建超时后先按标签、名称、ID、ClientToken 查询是否成功，再决定是否重试，避免重复收费。记录脱敏错误码和 RequestId；遇到账户限制时停止该创建链路，不无限重试或换账号绕过。

同账号新旧机并存时，保存两套资源映射。可以绑定新 EIP 而暂不加入旧机的共享带宽；先核实独立 EIP 的流量费和适用抵扣，不把“未加入共享带宽”称为零网络费用。旧机释放和新 EIP 加入共享带宽是后续独立操作，未获授权不执行。

StopCharging 不代表所有账单归零；系统盘、EIP、共享带宽及 OSS/镜像/快照是否继续收费，按实际计费配置核验，不用历史报价承诺月费。

### 共享带宽计费口径与 CDT 归属

- `PayByTraffic`：每个计费周期只计出方向流量，入方向不计费。
- `PayByDominantTraffic`：每个计费周期取入方向和出方向中流量较大者为“主流量”计费；入方向可能被计入。
- 两者都可能由 CDT 结算，但归属取决于创建时间和升级状态。官方文档：2024-12-17 后首次创建按主流量计费实例，账号下共享带宽流量费由 CDT 结算；此前创建过的实例仍按共享带宽规则收费，除非主动升级。按流量计费实例也有类似的 CDT 切换公告。不要因为“都是 CDT 服务器”就认为所有包都已 CDT 计费。
- 核验顺序：`DescribeCommonBandwidthPackages` 查 `InternetChargeType`、`CreationTime` 和绑定 EIP；`ListCdtInternetTraffic` 查该地域是否以 `cbwp` 产品返回流量；BSS 账单可能同时出现 `cbwp` 和 `cdt` 行且金额为 0（免费额度内），金额本身不能反推计费主体。
- 计费口径差异是流量计算方式差异，不是功能或 CDT 资格差异；是否改成 `PayByTraffic` 是独立决策，变更方式（原地变配或新建包迁移 EIP）以当前 API/控制台支持为准，属于单独授权的变更。
- 依据：[按主流量计费](https://help.aliyun.com/zh/internet-shared-bandwidth/product-overview/pay-by-dominant-data-transfer)、[按流量计费](https://www.alibabacloud.com/help/zh/internet-shared-bandwidth/product-overview/pay-by-data-transfer)、[共享带宽切换 CDT 计费公告](https://help.aliyun.com/zh/internet-shared-bandwidth/product-overview/announcement-on-switching-shared-bandwidth-to-cdt-billing-mode-by-traffic)。

### 镜像导入的 API 前提

- `ImportImage` 的 `Format` 支持 RAW、VHD、QCOW2、VMDK；ISO 不在 API 的格式列表中，不能假定 API 可直接导入 ISO。社区教程的 ISO 路线若依赖控制台特殊能力，应以实际 API/控制台返回为准。
- 首次导入前创建 ECS 服务角色 `AliyunECSImageImportDefaultRole`，信任 `ecs.aliyuncs.com`，附加最小 OSS 读取权限（`oss:GetObject`、`oss:GetBucketLocation`、`oss:GetBucketInfo`）；缺角色会返回 `NoSetRoletoECSServiceAccount`，不要反复重试。
- `OSSBucket`、`OSSObject`、`Format`、`DiskImageSize` 是 `DiskDeviceMapping.N.*` 的子参数；放在顶层会返回 `MissingParameter`。导入后核对镜像 `Available`、声明容量、架构和启动模式。

### 外部控制器与当前状态

- 现有守护/轮换器可能在验收后启停新节点。`DescribeInstanceHistoryEvents` 对部分抢占式中断不返回事件；用 ActionTrail `LookupEvents` 按 `ResourceName`（不是 `ResourceId`）和时间范围查询 `StopInstance`/`StartInstance` 的调用者、来源 IP 和 `StoppedMode`。
- 只读查看 `nodes.json`、`/var/lib/cdt-guard/*-status.json` 和轮换状态；不修改控制器、定时器、阈值或凭据。把历史验收与当前状态分开记录。
- Aliyun CLI 可能没有 `cdt` 产品子命令；需要 CDT 状态或流量时，用签名 RPC 调用 `cdt.aliyuncs.com`（版本 `2021-08-13`）或项目现有 helper，不把 AK 拼进命令行或打印响应中的秘密。

## 项目资料

如用户明确要求结合现有节点，可按需查看对应项目 runbook 和账号记录；历史中的 Running 状态、IP、密钥、UUID、费用或待办须重新核验。不要把节点服务器配置扩展为控制器或轮值系统修改。
