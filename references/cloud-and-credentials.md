# 云资源与凭据

## 身份、站点与凭据

查看现有配置时只看名称与元数据，不打印完整配置。用命名 profile 调用 STS 核对真实账号，并将用户标签、账号 ID、地域和目标实例 ID 一一对应；不凭邮箱前缀判断账号相同，不从实例列表顺序猜选目标。

| 用途 | 保存方式 | 边界 |
|---|---|---|
| 账号管理 | `~/.aliyun/config.json` 独立命名 profile（`0600`） | 不覆盖已有 profile、不改默认账号、不放到业务 ECS |
| 节点 SSH | 指定管理机 `~/.ssh/<独立私钥>`（`0600`） | 别名、用户与跳板匹配目标实例，不跨账号混用 |
| Xray REALITY | 节点 `/etc/xray/config.json` 等受限配置 | 私钥不进入客户端配置、skill、聊天或普通文档 |

- **秘密处理**：不要求在聊天中粘贴 AccessKey；不 `cat` 含秘密文件、不把秘密拼进命令行、不启用 shell tracing、不打印签名 URL。临时敏感文件设 `0600` 并在使用后删除，不删用户原始附件或正式凭据。
- **CLI 与 ossutil 转换**：profile 可能位于管理跳板而非本机，操作前先确认执行主机与配置路径。Aliyun CLI 的 `region_id` 与 ossutil v2 的 `region` 字段不可互换；确需转换时用结构化解析器读取指定 profile，生成 `0600` 临时配置（`[default]` 节含 `accessKeyID`、`accessKeySecret`、`region`、`endpoint`），在 `finally` 中删除，不覆写正式 profile。
- **站点与账单接入点**：账单接入点由账号站点决定，不等同于 ECS 地域。先在两个接入点分别调用 `QueryAccountBalance` 确认站点：
  - 中国站：`business.aliyuncs.com`（余额通常为 CNY）
  - 国际站：`business.ap-southeast-1.aliyuncs.com`（余额通常为 USD）
  只有成功的接入点是该账号的账单入口；遇 `NotApplicable` 先核对站点与接入点，不据此认定免费或扩权。`QueryInstanceBill` 的 `BillingCycle` 格式为 `YYYY-MM`（不是 `YYYYMM`）。新资源账单可能延迟或返回 0 条，余额 `0.00` 也不阻止 DryRun 通过，但存在欠费风险。参考：[QueryInstanceBill 文档](https://www.alibabacloud.com/help/en/user-center/developer-reference/api-bssopenapi-2017-12-14-queryinstancebill)。
- **最小 RAM 范围**：本技能不要求为自动守护或轮值创建 RAM 凭据，也不要求授予 CDT 查询或 ECS 启停权限；部署工具确需云 API 权限时按本次操作最小化授权并事先说明。

## 云资源开通顺序

1. **CDT 与费用**：确认账号、站点、地域、CDT 状态及同账号共享额度。控制台显示已启用不代表账单已抵扣；计费口径和 CDT 归属以官方文档与 CDT 流量接口为准。
2. **磁盘与镜像**：确认镜像来源、架构、校验值、声明磁盘容量及实例系统盘要求。教程中的 1 GiB 仅作示例，以目标 API/控制台实际校验为准。
3. **抢占策略**：按授权配置 Spot 策略、中断行为与价格上限；实时核验报价与库存，创建前后核对 ECS 状态与磁盘清单。
4. **网络与带宽**：核对 VPC、交换机、安全组的账号、地域和可用区；优先先建实例再单独分配/绑定 EIP。共享带宽按账号+地域隔离，不能跨账号加入；新账号如需 1000 Mbps，在本账号核验费用与 CDT 条件后新建共享带宽包（计费口径按项目选 `PayByTraffic` 或 `PayByDominantTraffic`），用 `AddCommonBandwidthPackageIp` 绑定 EIP（`IpInstanceId` 为 AllocationId，`IpType=EIP`），并复核 EIP 的 `Bandwidth` 与 `BandwidthPackageId`。1000 Mbps 是峰值上限，不增加 CDT 月额度。
5. **安全组**：只开放必需代理端口；SSH 22 限可信管理来源 `/32`，先核实当前跳板出口，不沿用过期地址。
6. **超时与失败处理**：创建超时先按 `ClientToken`、标签、名称、ID 查询是否已成功，避免重复创建。记录脱敏错误码与 `RequestId`；遇账户限制停止该链路，不无限重试或换账号绕过。

同账号新旧机并存时保存两套资源映射；暂不加入旧机共享带宽时先核实独立 EIP 流量费与抵扣，不把“未加入共享带宽”说成零网络费用。`StopCharging` 不代表所有账单归零，系统盘、EIP、共享带宽及 OSS/镜像/快照是否继续计费须按实际配置核验。

## 共享带宽计费口径与 CDT 归属

- `PayByTraffic`：每个计费周期只计出方向流量，入方向不计费。
- `PayByDominantTraffic`：每个计费周期取入方向与出方向中流量较大者（主流量）计费，入方向可能被计入。
- **CDT 归属条件**：两种口径都可能由 CDT 结算，但取决于创建时间和升级状态。官方文档说明：2024-12-17 后首次创建按主流量计费实例，账号下共享带宽流量费由 CDT 结算；此前创建过的实例仍按共享带宽规则收费，除非主动升级。按流量计费实例亦有对应切换公告。不能因“都是 CDT 服务器”推定所有包计费口径相同或均由 CDT 结算。
- **核验顺序**：
  1. `DescribeCommonBandwidthPackages` 查 `InternetChargeType`、`CreationTime` 与绑定 EIP。
  2. `ListCdtInternetTraffic` 查该地域是否以 `cbwp` 产品返回流量。
  3. BSS 账单在免费额度内可能同时出现金额为 0 的 `cbwp` 和 `cdt` 行，金额为 0 不能反推计费主体。
- **变更边界**：口径差异是流量计算方式差异，不是功能或 CDT 资格差异；是否改口径及变更方式（原地变配或新建包迁移 EIP）以当前 API/控制台支持为准，须单独授权。
- **官方依据**：[按主流量计费](https://help.aliyun.com/zh/internet-shared-bandwidth/product-overview/pay-by-dominant-data-transfer)、[按流量计费](https://www.alibabacloud.com/help/zh/internet-shared-bandwidth/product-overview/pay-by-data-transfer)、[共享带宽切换 CDT 计费公告](https://help.aliyun.com/zh/internet-shared-bandwidth/product-overview/announcement-on-switching-shared-bandwidth-to-cdt-billing-mode-by-traffic)。

## 镜像导入的 API 前提

- `ImportImage` 的 `Format` 支持 `RAW`、`VHD`、`QCOW2`、`VMDK`；ISO 不在 API 格式列表中，不能假定 API 可直接导入 ISO。
- 首次导入前须存在 ECS 服务角色 `AliyunECSImageImportDefaultRole`（信任 `ecs.aliyuncs.com`），并附加最小 OSS 读取权限（`oss:GetObject`、`oss:GetBucketLocation`、`oss:GetBucketInfo`）；缺角色会返回 `NoSetRoletoECSServiceAccount`，不要反复重试。
- `OSSBucket`、`OSSObject`、`Format`、`DiskImageSize` 属于 `DiskDeviceMapping.N.*` 子参数，放在顶层会返回 `MissingParameter`。导入后核对 `Available` 状态、声明容量、架构与启动模式。

## 外部控制器与当前状态核验

- 若账号已纳入现有守护或轮换器，新节点可能在验收后被外部启停。`DescribeInstanceHistoryEvents` 对部分抢占式中断不返回事件；用 ActionTrail `LookupEvents` 按 `ResourceName`（不是 `ResourceId`）和时间范围查 `StopInstance`/`StartInstance` 的调用者、来源 IP 和 `StoppedMode`。
- 仅只读查看已有控制器状态文件（如 `nodes.json`、`/var/lib/cdt-guard/*-status.json` 等）与轮换状态；不修改控制器、定时器、阈值或凭据，并将历史验收与当前状态分开记录。
- Aliyun CLI 可能缺少 `cdt` 子命令；查 CDT 状态或流量时用签名 RPC 调用 `cdt.aliyuncs.com`（版本 `2021-08-13`）或项目现有 helper，不把 AK 拼进命令行或打印含秘密响应。

## 项目资料

仅在用户明确要求结合现有节点时查看项目 runbook 与账号记录；历史文档中的 Running 状态、IP、密钥、UUID、费用和待办须重新核验，不将单节点配置扩展为控制器或轮值系统改造。
