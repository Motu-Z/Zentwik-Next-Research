# Zentwik 项目三向一致性总账 + 页面功能完善盘点（2026-11-29）

- **目标文件**：`research/handoffs/PROJECT-STATE-MASTER-20261129.md`
- **旧版基线**：`Motu-Z/Zentwik` `main` @ `727462601911609e6dacbe3cb8f144246829087a`（本地完整只读归档）
- **新版产品基线**：声明目标 `Motu-Z/Zentwik` `feat/gui-protocol` @ `eae2b31`；本轮可逐行核验基线为本地归档 `100e9c0` + 会话已核验节点 `89d4f3e`（`eae2b31` 相对 `89d4f3e` 的增量变更因当前会话无 GitHub 远程访问权限，凡未在已核验节点确认的增量均显式标为 `[未找到：需在可访问 GitHub 的环境核对 eae2b31]`）
- **研究库基线**：`Motu-Z/Zentwik-Next-Research` `main` @ `fc537c4`（本地归档 `7680e51` + 本会话产出的 `AMD-NEXT-IMPLEMENTATION-BRIEF-20261129.md` 与 `FIRERANGE-RUNTIME-OC-GATING-20261129.md`）
- **真机环境**：AMD Ryzen 9 9955HX，Family `1Ah` Model `44`（`0x2C`，Fire Range，Zen 5），SMU `0x04621A00`，16C/32T
- **审计纪律**：严格只读，不改产品代码、不跑构建、不替用户裁决；每条附 `文件:行` 或 `[未找到]` + `observed` / `derived` / `unknown`。

---

## 一、架构不变量合规矩阵

对照 `project/PROJECT_BRIEF.md`、`project/ARCHITECTURE_CONSTRAINTS.md` 与 `project/AI_WORK_RULES.md` 全部核心不变量，逐条核对新版产品实现：

| # | 不变量与原文出处（`文件:行`） | 代码证据（`文件:行`） | 合规状态 | 证据分级 | 备注 |
|---:|---|---|---|---|---|
| 1 | **权限边界**：LocalSystem 服务独占硬件，中完整性 UI/CLI 不碰驱动，校验调用方 SID/IL/Session（`ARCHITECTURE_CONSTRAINTS.md:5`；`ADR-003:13-16`） | `PipeSecurityFactory.cs:21-37`；`PipeCaller.cs:18-84`（校验 `SessionId != 0` 与管理员/当前用户）；`Zentwik.Desktop` 不引用 `Zentwik.Platform` | **合规** | `observed` | 缺 `FirstPipeInstance` 与 `PIPE_REJECT_REMOTE_CLIENTS`（见第四部分） |
| 2 | **管道协议**：4B 长度前缀、接受循环断开必须 `continue`（禁 `break`）、客户端不用 `PipeOptions.CurrentUserOnly`（`AI_WORK_RULES.md:91`；`ADR-004:13-26`） | `AgentServer.cs:91,110,128,135`（全部使用 `continue`）；`AgentServer.cs:247,271`（拒绝前先回 `Unauthorized`）；`Protocol.cs:13` | **合规** | `observed` | 严格遵从 `dotnet/runtime#123903` 规避规则 |
| 3 | **写前读基线、写后回读**：写入前读当前值，写后按协议回读比对，不得盲写或无回读报成功（`ARCHITECTURE_CONSTRAINTS.md:7`；`AI_WORK_RULES.md:81,94`） | CO `0xD5`/`0x06` 与 FMax `0x6E`/`0x70`：`AmdSmuTuningProvider.cs:84-255`（`89d4f3e`）；Intel `0x150`：`IntelMsrTuningProvider.cs`（2 mV 容差）；功耗墙 PM 表回读 | **部分** | `observed` | TDC/EDC 写入无回读通道（仅报 `accepted`）；Intel 仅 Fake 验证 |
| 4 | **遥测分层与功耗预算**：SMN/RAPL/APERF 不走 PM 表做遥测，禁调 `timeBeginPeriod`，区分快/慢采样（`polling-budget.md:22,83`；`amd-power-limit.md:143-168`） | `AmdSensorSource.cs:12,180-275`（仅 SMN+MSR）；`ProcessorLoadReader.cs:37-93`；`TelemetryHub.cs:31-131`；全仓未调 `timeBeginPeriod` | **合规** | `observed` | `telemetry.history` 为 3600 帧内存环形缓冲 |
| 5 | **无订阅者不采样**：无人订阅遥测时不跑高频传感器/占用率采样（`polling-budget.md`；`TelemetryHub.cs` 设计） | `TelemetryHub.cs:67-112`（仅订阅循环触发 `SampleAsync`） | **合规** | `observed` | 空载实测 0.052% 单核（`KNOWN_LIMITS.md:62`） |
| 6 | **持久化原子替换**：写 `.tmp` 后原子替换目标文件，防半截损坏（`ADR-006:12-17`；`serialization-persistence.md`） | `StateStore.cs:22,102,115,127`（写 `_tempPath = _path + ".tmp"` 后 `File.Move(_tempPath, _path, overwrite: true)`） | **合规** | `observed` | 路径为单文件 `state.json`，与 ADR-006 分文件描述冲突（见第二部分） |
| 7 | **模块状态机与能力分级**：能力五态区分，跨厂商按任一适用聚合，可选模块开关原子落盘（`ARCHITECTURE_CONSTRAINTS.md`；`modules-capabilities.md:13-40`） | `ModuleCatalog.cs:26-37`；`ModuleService.cs:13-70`；`CapabilityService.cs`；`Capability.cs:4-13` | **合规** | `observed` | 可选模块目前仅 `power-limits`（默认关闭）；第三方插件隔离缺位 |
| 8 | **验证分级红线**：软件 Fake 与真机硬件闭环分账，不得以 Fake 宣称硬件已支持（`AI_WORK_RULES.md:100-113`；`PRODUCT_MIGRATION_AND_ROADMAP.md:680-684`） | `KNOWN_LIMITS.md:30-35`（Intel 标 `unavailable`）；`MIGRATION_MATRIX.md:14`（图例分账） | **合规** | `observed` | 需持续约束文档同步 |
| 9 | **账本完整性与四层态势**：区分定义/期望/观测/实际；`Actual != Desired` 不写已应用；记录 `Target/Prev/Desired/Actual/Source/Owner/Priority/Restorable/Failure`；所有权释放后重应用取当前实际值（`AI_WORK_RULES.md:81-86`） | `PlanCoordinator.cs:21-23,44,67,140-255`；`StateLedger.cs`；`89d4f3e` 修 `ApplyAllCoreCo` 先逐核 `Acquire` 再写 `0x07` 及 `0xD5` 失败落 `Fail/Unknown` | **部分** | `observed` | 功耗墙写入（`hardware.power.limit.apply`）未进 `StateLedger`，有回读无回退 |
| 10 | **用户接管不可自动恢复**：`Owner=User`、`Restorable=false` 不得被场景或自动恢复覆盖（`PROJECT_BRIEF.md:17`；`AI_WORK_RULES.md:83`） | `PlanCoordinator.cs:140`（`.Where(e => StateLedger.IsHeld(e) && e.Restorable)`）；`SceneEngine.cs` | **合规** | `observed` | 休眠/唤醒后 `ReconcileAfterResumeAsync` 先读实际值再判定，仅 Fake 测 |
| 11 | **禁逐进程 `OpenProcess` 全表枚举 & 禁 WMI 高频监听**：进程名用 `CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS)` 一次快照，创建时间仅对账本 PID 单查（`AI_WORK_RULES.md:59-60`） | `NativeProcessList.cs:6,31,49,94`（仅调 `CreateToolhelp32Snapshot` 取 PID 与映像名，注释明禁全表 `OpenProcess`）；全仓无 WMI 高频监听 | **合规** | `observed` | 旧版 `WmiPrvSE` 高占用根因已彻底消除 |
| 12 | **调度红线（句柄权限 / PID 复用 / `RealTime` / 退避 / 互斥）**：读回另开 `PROCESS_QUERY_LIMITED_INFORMATION`、PID 复用按创建时间全量清理（`AI_WORK_RULES.md:68-75`） | `AffinityScheduler.cs` 含读回句柄与 PID 创建时间比对 | **部分** | `observed` | `100e9c0` 基线缺 `EcoQoS`、未拦截 `RealTime`、缺失败指数退避、缺 CPU Sets/Affinity 互斥清理（`NEXT-BATCH-2-BRIEF` 已出方案，待核 `eae2b31` 是否已合入） |
| 13 | **服务非崩溃恢复前提**：退出码 `1066` 需配 `SERVICE_FAILURE_ACTIONS_FLAG.fFailureActionsOnNonCrashFailures = TRUE`（`AI_WORK_RULES.md:92`；`security-service.md:20-21,57`） | `ServiceInstaller.cs:510,551`（`100e9c0` 未设 `ChangeServiceConfig2W(..., 4, TRUE)`） | **违反（`100e9c0` 基线）** | `observed` | `NEXT-BATCH-2-BRIEF` 已定位；`eae2b31` 是否已合入 `[未找到]` |

- **第一部分计数闭合**：共审计 **13** 条核心架构不变量——合规 **9** 条、部分 **3** 条（#3, #9, #12）、违反 **1** 条（#13，基于 `100e9c0`）。

---

## 二、文档 vs 代码差距

盘点 `PROJECT_BRIEF.md`、`ARCHITECTURE_CONSTRAINTS.md`、`MIGRATION_MATRIX.md`、`RESEARCH_PLAN.md`、`PRODUCT_MIGRATION_AND_ROADMAP.md`、`KNOWN_LIMITS.md`、`INSTALLATION_DEPLOYMENT_MAINTENANCE.md`、`ADR-001..008`、`knowledge/INDEX.md` 及 `research/handoffs/*.md`（按时间推进，后结论覆盖前结论），分四类列出差距：

### 2.1 类型 ①：文档声称已实现/存在，但代码没有

| 编号 | 文档出处（`文件:行`） | 代码现实（`文件:行` 或 `[未找到]`） | 以谁为准的建议（不裁决） | 证据分级 |
|---:|---|---|---|---|
| D1-1 | `ADR-001:13`：特权服务使用 NativeAOT | `Zentwik.Agent.csproj:7` 为 `<PublishAot>false</PublishAot>` | 以代码为准，更新 `ADR-001` 说明当前暂关闭 AOT 及后续启用条件 | `observed` |
| D1-2 | `ADR-006:12-17`、`serialization-persistence.md:13`：设置/方案/场景/账本分文件持久化 | `StateStore.cs:21` 合并写入单文件 `state.json` | 若单文件原子替换已满足一致性，建议修订 `ADR-006` 口径 | `observed` |
| D1-3 | `PROJECT_BRIEF.md:23`、`modules-capabilities.md`：第三方插件独立进程隔离 | `[未找到]`（仅内置 `ModuleCatalog.cs:26-37`，无插件加载宿主） | 属长期演进项，建议在 `MIGRATION_MATRIX` 明确标为 P5 远期 | `observed` |
| D1-4 | `INSTALLATION_DEPLOYMENT_MAINTENANCE.md:14-38`：便携部署（Portable）与 Maintenance 独立入口 | `[未找到]`（仅 `scripts/installer/zentwik.iss` 标准安装脚本） | 建议标注当前仅标准安装落地，便携/Maintenance 留待 P3 | `observed` |
| D1-5 | `security-service.md:20-21,57`：非崩溃退出 `1066` 设 `fFailureActionsOnNonCrashFailures=TRUE` | `ServiceInstaller.cs:526-551`（`100e9c0` 未调用 `ChangeServiceConfig2W(..., 4, ...)`） | 以文档红线为准，代码侧补齐该 Flag（若 `eae2b31` 未修） | `observed` |
| D1-6 | `amd-smu.md:76-90`：FMax Override 偏移参数（`-1000..+200 MHz`） | `[未找到]`（`AmdSmuTuningProvider.cs:203` 仅写绝对频率上限） | 明确区分绝对 FMax 与 Override 偏移，代码暂未实现偏移参数 | `observed` |

### 2.2 类型 ②：代码已有，但文档未记或滞后

| 编号 | 代码现实（`文件:行`） | 文档出处（`文件:行`） | 以谁为准的建议（不裁决） | 证据分级 |
|---:|---|---|---|---|
| D2-1 | `MainForm.cs:32` 已实现 `NotifyIcon` 托盘图标与右键菜单 | `MIGRATION_MATRIX.md:32` 仍写「未实现 / 不适用」 | 以代码为准，更新 `MIGRATION_MATRIX.md` #12（并补充托盘缺方案切换子菜单） | `observed` |
| D2-2 | `ShellBehavior.cs:60` 已实现用户级登录自启注册 | `MIGRATION_MATRIX.md:33` 仍写「无用户级登录自启 UI」 | 以代码为准，更新 `MIGRATION_MATRIX.md` #13 | `observed` |
| D2-3 | `licenses/LGPL-2.1.txt` 与 `THIRD-PARTY-NOTICES.md` 已随仓库补齐 | `ADR-008:39-43,76` 仍称「分发合规尚未落地」 | 以仓库现状为准，更新 `ADR-008` 状态为条款 4 已补齐 | `observed` |
| D2-4 | `AmdSmuTuningProvider.cs` 已落地全核 CO `0x07`（`4984791`）与 Curve Shaper `0xA6/0x84`（`bc79917`/`89d4f3e`） | `MIGRATION_MATRIX.md` 主表与 `LEGACY-VS-NEXT-AUDIT`（`100e9c0` 时）仍记未实现 | 以 `89d4f3e` 代码与 `FIRERANGE-RUNTIME-OC-GATING` 为准更新矩阵 | `observed` |
| D2-5 | `scripts/installer/zentwik.iss`（实际脚本路径） | `installer.md:3` 仍写 `zentwik-next.iss` | 以仓库实际路径为准修正 `installer.md` | `observed` |

### 2.3 类型 ③：文档之间互相矛盾

| 编号 | 文档 A（`文件:行`） | 文档 B（`文件:行`） | 以谁为准的建议（不裁决） | 证据分级 |
|---:|---|---|---|---|
| D3-1 | `ADR-002:13`（WPF）vs `AI_UI_DESIGN_GUIDANCE.md:4`（Flutter，已标 Deprecated） | `docs/coordination/NEXT.md` / `MainForm.cs:14`（WinForms 裸控件） | 以最新 WinForms 裸控件口径为准，修订 `ADR-002` 状态为 Superseded | `observed` |
| D3-2 | `MIGRATION_MATRIX.md:35`（#15 单实例称「客户端无状态，无需单实例」） | `MainForm.cs:32`（托盘驻留）+ `NEXT-BATCH-BRIEF`（需补单实例互斥体） | 托盘驻留使客户端不再无状态，以补单实例互斥体为准 | `observed` |
| D3-3 | `sensors/README.md`（写 `≥4Hz` 与 WPF `CompositionTarget.Rendering`） | `polling-budget.md` / `UserSettings.cs:33-44`（默认 1000 ms，下限 500 ms） | 以 `polling-budget.md` 与 `UserSettings.cs` 为准 | `observed` |
| D3-4 | `three-plans.md`（残留 `SceneAction.PlanRevision` 描述） | `KNOWN_LIMITS.md:69`（明确 `PlanRevision` 已删除） | 以 `KNOWN_LIMITS.md` 为准清理 `three-plans.md` 残留字段 | `observed` |

### 2.4 类型 ④：被后续实测推翻但仍残留在旧文档的结论

| 编号 | 过时文档结论（`文件:行`） | 推翻依据与新现实（`文件:行` / 实测） | 修复状态 | 证据分级 |
|---:|---|---|---|---|
| D4-1 | **Win32 `1359` 误标 `ERROR_ALREADY_EXISTS`**（`FIRERANGE-RUNTIME-OC-GATING-20261129.md` 第 4 节引用旧基线 `100e9c0` 的 `:1081`） | 产品 `89d4f3e` 在 `AmdSmuTuningProvider.cs:1315` 已修复为 `"0xFD 前置条件未满足；ERROR_INTERNAL_ERROR"`，`:1207` 注释也已正确。 | **产品已修，旧研究简报口径过时**（本总账已纠偏） | `observed` |
| D4-2 | **`KNOWN_LIMITS.md:8-14` 声称「SMU 响应三态无法区分」** | `02-hardware-access.md:282` 与产品 `89d4f3e` 已证实 PawnIO 将 `0xFF/0xFE/0xFD` 分别映射为 Win32 `31/87/1359`，可清晰区分未知命令与前置门控。 | **代码已实现区分，旧文档待更新** | `observed` |
| D4-3 | **`amd-curve-optimizer.md:26-29` 标 Zen 5 Curve Shaper `0xA6/0x84` 为 `Inferred / Unverified`** | 本机 9955HX 实测：`SMU Debug Tool` 与 `Zentwik` 写 `0xA6` 均返回 `0xFD`，已定案为**本机 BIOS/APCB 运行时门控永久阻塞**，非代码缺陷。 | **实测已定案，待同步正本** | `observed` |
| D4-4 | **旧审计误判 FMax 表单/绝对频率与 `amd-smu.md` 冲突**（`A.md`/`I.md` 初版） | `amd-smu.md:75-90` 已明确区分绝对 FMax (`0x6E/0x70`) 与 Override 偏移；`2d9351d` 已修绝对频率钳制，9955HX 实测抬频写 `5000` 被固件钳回 `4450` MHz。 | **已澄清并补齐真机边界** | `observed` |
| D4-5 | **`amd-smu.md` 早期把 9955HX 当 Zen 4 或混淆 APOB 依赖** | 9955HX 为 Family `1Ah` Model `44`（Fire Range **Zen 5**，SMU `0x04621A00`）；APOB 核 0 读被拒，主路径已稳态切为 CPUID `0x8000001E` + L3 域（`KNOWN_LIMITS.md:49-53`）。 | **已纠偏，旧表残留需标注** | `observed` |
| D4-6 | **UI 设计稿（`UI_UX_DESIGN_SPEC.md` / `AI_UI_DESIGN_GUIDANCE.md` / `prototypes/*.html`）要求 WPF/Flutter 自绘与 Bento 卡片** | 现行路线明确为 WinForms 裸控件毛坯优先，上述设计稿已统一降格为 `Deprecated（仅以后演进参考）`（`A.md:7`）。 | **已降格口径** | `observed` |

- **第二部分计数闭合**：共列出 **21** 项差距（① 类 **6** 项、② 类 **5** 项、③ 类 **4** 项、④ 类 **6** 项；文档矛盾/滞后/推翻合计 **15** 项）。

---

## 三、能力实现与验证状态总表

严格执行软件状态与验证级别分账（Fake 绝不标「可用」，仅列有明确实测记录的真机闭环）：

| 能力域 | 代码位置（核心类 / 文件） | 实现状态 | 最高验证级别 | 证据（Commit / Handoff） | 未验证项 |
|---|---|---|---|---|---|
| **AMD CO 逐核 (`0x06`/`0xD5`)** | `AmdSmuTuningProvider.cs:84-165`、`PlanCoordinator.cs` | 已实现 | **真机写入闭环** | 9955HX 16/16 核读写回退通过（`MIGRATION_MATRIX:21`、`FIRERANGE-RUNTIME-OC-GATING`） | 重启后保持（`KNOWN_LIMITS:43`） |
| **AMD CO 全核 (`0x07`)** | `AmdSmuTuningProvider.cs`（`4984791`）、`PlanCoordinator.cs:1281` | 已实现 | **真机写入闭环** | `89d4f3e` + 用户/Deepseek 本机真机验证通过（`FIRERANGE-RUNTIME-OC-GATING §1`） | 多 CCD 异构降级边界 |
| **AMD Curve Shaper (`0xA6`/`0x84`)** | `AmdSmuTuningProvider.cs`、`CurveShaperMargin.cs:12-25` | 已实现（含降级） | **本机永久阻塞（固件门控 `0xFD`）** | SMU Debug Tool 与 Zentwik 均返 `0xFD`；Fake 单测 + 不支持降级真机已过（`notApplied`/跳过 1） | `0xA6` 实际写入（本机永久阻塞） |
| **AMD FMax 上限 (`0x6E`/`0x70`)** | `FMaxAbstractions.cs`、`AmdSmuTuningProvider.cs:173-255` | 已实现（含探测） | **真机写入闭环（抬频钳回）** | 基线 `4450`→写 `5000` 固件钳回 `4450`（`FIRERANGE-RUNTIME-OC-GATING §1`） | Override 偏移参数未实现 |
| **AMD OC 定频 (`0x5A/0x5C/0x5D`)** | 未实现（协议层放弃） | 刻意不做 | **本机永久阻塞（固件门控）** | `0x6F→0xE6`、`0x2C` 不存在（`LEGACY_POWER_CONTROL_INVESTIGATION:234-236`） | 无 |
| **AMD 功耗墙（FAST/SLOW/TDC/EDC）** | `AmdSmuTuningProvider.cs`、`PowerLimits.cs`、`ModuleService.cs` | 部分（有回读无账本回退） | **真机写入闭环（FAST/SLOW）** | 9955HX 管理员会话写 95/65→76/52、写 125/85 复原（`MIGRATION_MATRIX:23`） | TDC/EDC 写验证、0.8 折算成因、进 `StateLedger` |
| **Intel 调校（`0x150` 电压 / `0x1AD` 睿频）** | `IntelMsrTuningProvider.cs`、`IntelMsrBits.cs` | 部分（`100e9c0` 仅 Core 写 + `0x1AD` 只读） | **本机 AMD 不可测，仅编译+Fake** | `FakeIntelTuningProvider` 单测（`KNOWN_LIMITS:30-35`）；`INTEL-IMPLEMENTATION-BRIEF` 待合入核对 `[未找到: eae2b31]` | 12/13/14 代 Intel 真机验证 |
| **进程管理与调度** | `NativeProcessList.cs`、`AffinityScheduler.cs`、`SchedulingWatcher.cs` | 部分（缺 `process.list` 下发、`EcoQoS`、退避） | **真机写入闭环（Affinity/CPU Sets）** | 9955HX 上 `0xF:BelowNormal` 与 `cpusets 0-3` 实测并恢复（`MIGRATION_MATRIX:26`） | >64 逻辑核多组、规则匹配大量同名进程开销 |
| **电源方案 CRUD 与备份还原** | `Win32PowerPolicyService.cs`、`PowerSchemeService.cs`、`PowerSchemeBackupStore.cs` | 部分（缺 8 项策略 UI；`power.scheme.activate` 待核 `eae2b31`） | **真机写入闭环（CRUD/隐藏方案）** | 真实系统 create/rename/delete 与隐藏方案读写复原（`MIGRATION_MATRIX:25`） | 隐藏派生分支（仅 Fake）、策略项全集错误语义 |
| **监控与遥测** | `Win32TelemetrySource.cs`、`AmdSensorSource.cs`、`TelemetryHub.cs` | 部分（缺 GPU/盘/网/每核功耗；UI 未画折线） | **真机只读验证** | 9955HX 正式服务 73°C/39W 空闲、82-84°C 负载、`history` 3600 帧（`MIGRATION_MATRIX:27`） | Intel 传感器、跨重启历史 |
| **场景自动化与账本** | `SceneEngine.cs`、`PlanCoordinator.cs`、`StateLedger.cs` | 部分（`100e9c0` UI 漏 `ProcessExited`；缺总闸） | **真机写入闭环（`processExited`/仲裁）** | 9955HX 进程退出触发→保持→手动停用（`MIGRATION_MATRIX:28`）；休眠/重启仅 Fake | 真实合盖唤醒时序（`KNOWN_LIMITS:37`） |
| **服务 IPC 与恢复** | `AgentServer.cs`、`AgentSession.cs`、`ServiceInstaller.cs` | 部分（`100e9c0` 缺 `1066` Flag 与管道加固） | **真机服务态只读/功能验证** | `LocalSystem` 服务运行与 CLI/GUI 通信通过（`MIGRATION_MATRIX:33`） | SCM `1066` 异常自恢复实测 |
| **日志诊断与 Doctor** | `DiagnosticLog.cs`、`DoctorService.cs` | 已实现（UI 缺过滤/搜索/导出） | **静态 / 管理员只读** | `MainForm.cs:605-656`、`MIGRATION_MATRIX:31` | 结构化操作 ID |
| **安装与升级** | `scripts/installer/zentwik.iss` | 部分（缺便携 zip、包未签名） | **真机静默升级验证** | 2026-11-27 静默重装后服务 RUNNING 且保留模块选择（`MIGRATION_MATRIX:34`） | 全新卸载清理与便携模式 |
| **本地化（i18n）** | `LocalizationCatalog.cs:15-32` | 部分（三语资源表已建，UI 切换未开放） | **静态** | `MainForm.cs:848-957` 走 `_catalog`；`2d9351d` 补齐 39 键×三语 | 运行时切换 `zh-TW`/`en-US` UI 验收 |
| **设置页与单实例** | `MainForm.cs:697-723`、`ShellBehavior.cs`、`UserSettings.cs` | 部分（`100e9c0` 缺采样间隔 UI 与单实例互斥体） | **静态** | `ShellBehavior.cs:60`（自启）；`NEXT-BATCH-BRIEF` 含单实例方案 `[未找到: eae2b31]` | 多开拉起已有窗口真机验证 |

- **第三部分计数闭合**：共盘点 **16** 个核心能力域——真机写入闭环 **6** 项、真机只读/服务验证 **3** 项、本机永久阻塞 **2** 项、仅编译+Fake（本机 AMD 不可测）**1** 项、静态/升级验证 **4** 项。

---

## 四、未闭合项清单

按 6 个类型分组汇总来源、状态、前置条件与优先级依据（不替用户排期）：

1. **真机未验证但可验（需用户批准窗口）**
   - **真实合盖休眠/唤醒核对**：来源 `KNOWN_LIMITS.md:37-41`；状态：仅 Fake 单测；前置条件：用户合盖休眠再唤醒并查日志 `系统恢复核对：…`；优先级依据：涉及唤醒后状态账本一致性。
   - **重启后保持核对**：来源 `KNOWN_LIMITS.md:43-47`；状态：`PersistsAcrossReboot` 未实机复核；前置条件：一次真实重启后跑 `tuning` 对比；优先级依据：避免界面误承诺跨重启生效。
   - **TDC/EDC 功耗墙写入与 SCM `1066` 恢复实测**：来源 `MIGRATION_MATRIX.md:23`、`AI_WORK_RULES.md:92`；状态：未实测；前置条件：管理员会话授权 + 确认 `ServiceInstaller.cs` 已设非崩溃 Flag；优先级依据：补齐服务自愈与功耗墙最后一块验证。
2. **本机永久阻塞（Fire Range 9955HX）**
   - **Curve Shaper `0xA6` 真机写入**：来源 `FIRERANGE-RUNTIME-OC-GATING-20261129.md §1`；状态：SMU 返回 `0xFD`（BIOS/APCB 门控）；前置条件：除非 BIOS 开放或更换桌面端 Zen 5 平台，本机永久不排；优先级依据：已定案保留 Fake + 不支持降级。
   - **OC 定频 `0x5A/0x5C/0x5D`**：来源 `LEGACY_POWER_CONTROL_INVESTIGATION.md:234-236`；状态：`0x6F→0xE6`、`0x2C` 不存在；前置条件：同上，永久放弃。
   - **AMD 每核功耗 `0xC001029A`**：来源 `MIGRATION_MATRIX.md:27`、`UI-IA-RECONCILIATION-20261128.md`；状态：9955HX 读不到可信值且用户已取消；前置条件：除非未来硬件支持，当前不纳入。
   - **Intel 全通道真机验证**：来源 `KNOWN_LIMITS.md:30-35`；状态：本机 AMD 仅编译+Fake；前置条件：需 12/13/14 代 Intel 真机。
3. **已知取舍（搁置不修）**
   - **R-5（CO 写入前先回退 CS，若 CO 全失败不自动补回 CS）**：来源 `CS-CO-POSTIMPL-REVIEW-20261129`（已在任务基线确认）；状态：已知设计取舍；优先级依据：避免回滚嵌套引发二次异常，维持现状。
   - **CO 效果层不观测（频率/功耗/温度）**：来源 `KNOWN_LIMITS.md:16-21`；状态：产品边界已定案；优先级依据：只对寄存器回读负责。
   - **APOB 核 0 读被拒不建第二通道 / >64 逻辑核多组明确拒绝**：来源 `KNOWN_LIMITS.md:49-59`；状态：CPUID+L3 主路径已稳定、本机单组。
4. **中低风险待清理（静态审查遗留）**
   - `ServiceInstaller.cs` 非崩溃恢复 Flag（`100e9c0` 缺失，待核 `eae2b31`）；
   - `AgentServer` / `AgentConnection` 管道加固（`FirstPipeInstance`、`PIPE_REJECT_REMOTE_CLIENTS`、`TokenImpersonationLevel.Identification`）；
   - 调度写入失败指数退避（D-15）与 CPU Sets/Affinity 互斥清理（D-02）、`EcoQoS` 与拦截 `RealTime`（D-12）；
   - Desktop `MainForm` 类注释仍写“九页”（`MainForm.cs:14`）及局部未闭环细节（待核 `eae2b31` 是否含 `CS-CO-POSTIMPL-REVIEW` / `PRODUCT-STATIC-AUDIT` 中其余中低风险项 `[未找到: eae2b31]`）。
5. **新功能未排期**
   - 功耗墙接入 `StateLedger` 支持回退（`C-12..C-14`）；
   - 第三方插件独立进程隔离宿主（`PROJECT_BRIEF.md:23`）；
   - GPU / 磁盘 / 网络遥测与跨重启历史持久化（`MIGRATION_MATRIX.md:27`）；
   - 便携 zip 包与安装包代码签名（`INSTALLATION_DEPLOYMENT_MAINTENANCE.md:228`）。
6. **文档口径待修**
   - 更新 `KNOWN_LIMITS.md:8-14`（删去“SMU 三态无法区分”过时结论）；
   - 更新 `ADR-001`（NativeAOT 暂关）、`ADR-002`（WinForms 取代 WPF）、`ADR-006`（单文件 `state.json`）、`ADR-008`（合规文件已补）、`MIGRATION_MATRIX.md`（补托盘/自启/单实例/CS 与 0x07 状态）；
   - 同步 `knowledge/INDEX.md` 与 `knowledge/GLOSSARY.md`（纳入 `FIRERANGE-RUNTIME-OC-GATING-20261129.md` 边界）。

- **第四部分计数闭合**：共归类 **6** 组 **20** 项未闭合事项（可验未验 3、永久阻塞 4、已知取舍 3、待清理 4、新功能未排期 4、文档口径待修 2 类合并条目/实含多份文档）。

---

## 五、交接索引（接手者按顺序读什么）

1. **必读（权威正本，共 5 份，按此顺序阅读）**
   1. `project/AI_WORK_RULES.md` — 性能红线、领域不变量、验证分级与已发生错误禁区。
   2. `knowledge/INDEX.md` — 数值语义、硬件命令、Windows 系统与架构规范检索总入口。
   3. `project/PROJECT_BRIEF.md` & `project/ARCHITECTURE_CONSTRAINTS.md` — 三方案独立性、状态所有权与架构底线。
   4. `research/handoffs/FIRERANGE-RUNTIME-OC-GATING-20261129.md` — 9955HX 运行时门控（`0xFD` vs `0xFE`）与不可测硬件定案（**注意：第 4 节 Win32 1359 文案描述已被 `89d4f3e` 修复覆盖，以本总账第二部分为准**）。
   5. `research/handoffs/PROJECT-STATE-MASTER-20261129.md`（本总账）— 全局三向一致性与七页功能状态基准。
2. **参考（设计稿 / 历史决策，标注仅参考，不作为当前施工红线）**
   - `decisions/ADR-001..008`（架构背景与权衡，其中 `ADR-001/002/006/008` 部分条款已被新现实或 WinForms 口径覆盖，仅作决策脉络参考）。
   - `research/UI-IA-RECONCILIATION-20261128.md` & `project/UI_UX_DESIGN_SPEC.md` & `prototypes/*.html`（WPF/Bento/两级选择器/折线图交互设计，**仅作后续正式 UI 演进参考，当前 WinForms 毛坯阶段不得强套**）。
   - `research/handoffs/LEGACY-NONSCENE-DESIGN-ANALYSIS-20261128.md`（旧版非场景设计亮点参考）。
3. **已作废 / 被覆盖（路径 + 作废原因）**
   - `project/AI_UI_DESIGN_GUIDANCE.md` — **已作废**：Flutter 技术路线已彻底删除，当前为 WinForms。
   - `project/UI_UX_DESIGN_SPEC.md`（作为当前施工规范的约束效力） — **已作废（降格为参考）**：当前明确采用 WinForms 裸控件毛坯，不做主题/强调色/自绘/动画。
   - `research/handoffs/LEGACY-VS-NEXT-AUDIT-20261128.md`（局部初版判定） — **部分被覆盖**：FMax 偏移误判、100e9c0 硬编码计数与 1359 文案已在后续提交（`2d9351d`、`89d4f3e`）修正，以本总账为准。

- **第五部分计数闭合**：必读 **5** 组（6 个文件）、参考 **3** 组、已作废/被覆盖 **3** 项。

---

## 六、各页面功能完善盘点（WinForms 七页逐页对照）

对照旧版 ViewModel（`7274626`）、新版 WinForms 实际（`MainForm.cs` `100e9c0` + 已核验增量）与文档要求（`UI-IA-RECONCILIATION-20261128.md` / `gui-contract.md` / `A.md`）：

### 1. 监控页（`_monitorPage`，`MainForm.cs:308-357`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs` / `MainViewModel.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 实时温度 / 功耗 / 逐核频 / 利用率 | 无独立监控页（仅调度页 3s 进程采样） | **部分**：后端 `Win32TelemetrySource` + `AmdSensorSource` 全就绪；UI 仅 4 个基础指标（`:312-324`），未展示封装温功耗与逐核频 | `polling-budget.md:125`、`A-04` | **是（缺口修复）** |
| 历史列表（`telemetry.history`） | 无 | **有**：`_historyGrid` + `刷新历史` 按钮（`:327-330`），3600 帧环形缓冲 | `polling-budget.md` | 否（已满足毛坯） |
| 能力列表（`_capsGrid`） | 内部校验 | **有**：`_capsGrid` 展示各项硬件/系统能力状态（`:329`） | `modules-capabilities.md` | 否 |
| 每核功耗（`0xC001029A`） | 无 | **无**（9955HX 读不到可信值） | 用户已取消（`MIGRATION_MATRIX:27`） | **否（刻意不做）** |
| 实时折线图 | 无 | **无**（`MainViewModel.cs:1487` 发 `HistoryChanged`，`MainForm` 未画图） | WinForms 毛坯禁止复杂自绘图表（`A-01`） | **否（设计稿以后参考）** |

- **监控页功能完善建议清单**：① **[缺口修复]** 在实时摘要区补充显示封装温度、封装功耗与平均/最高核心频率（后端已采样）；② **[设计稿以后参考]** 实时折线图与多维 Bento 监控卡留待正式 UI 阶段。

### 2. 调校页（`_tuningPage`，`MainForm.cs:443-495` + `_plansBox` `:358-393`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs` / `89d4f3e`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| CO 逐核网格 + 全核 `0x07` | `TuningViewModel` 逐核/CCD/全核滑块 | **有**：`_coresGrid` 显示逐核基线/当前/目标；`89d4f3e` 已落 `0x07` 全核与 CO↔CS 互斥 | `amd-curve-optimizer.md` | 否（核心闭环已通） |
| FMax 表单与探测 | `TuningViewModel` FMax 滑块 | **部分**：`100e9c0` 表单缺 FMax 输入（`NEXT-BATCH-BRIEF` 已出方案，待核 `eae2b31` 合入 `[未找到]`）；`73ac3c1` 已含 `fmax probe` | `amd-smu.md`、`B-13` | **待核 `eae2b31`（若未合入属缺口修复）** |
| Curve Shaper 网格与置灰 | 无 | **有（受门控）**：后端 `0xA6/0x84` 已落地且有 Fake 测；本机返回 `0xFD` 降级不支持 | `FIRERANGE-RUNTIME-OC-GATING` | **是（C1 目视待确认置灰观感与布局）** |
| Intel 三平面电压 / `0x1AD` 睿频 | `TuningViewModel.Intel.cs`（全支持） | **部分**：后端仅 Core 平面写 + `0x1AD` 只读；UI 仅 `_intelSummaryLabel` 只读（待核 `eae2b31`） | `intel-oc-mailbox.md` | **是（新功能/补齐缺口，本机仅 Fake）** |
| 方案 CRUD 与账本显示 | `ProfileBar` + `ProfileOverlay` | **有**：`_plansBox`（应用/回退/删除/新建）+ `_ledgerGrid`（含释放所有权按钮 `:448`） | `ADR-005`、`A-06` | 否（毛坯完备，仅缺行内重命名） |

- **调校页功能完善建议清单**：① **[缺口修复]** 确认 `eae2b31` 是否已合入 FMax/Intel 表单输入及 `0xFD` 置灰提示，并做 Windows 实机 C1 目视布局与置灰观感确认；② **[新功能]** 补齐 Intel GT/Cache 平面与 `0x1AD` 写入（需 Intel 真机窗口）；③ **[设计稿以后参考]** 逐核可视化滑块与方案行内重命名。

### 3. 进程页（`_processPage`，`MainForm.cs:660-696`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 进程实时枚举 + CPU% + 路径 | `ProcessViewModel.cs` + `ProcessRefresher`（Toolhelp + CPU% 滑窗 + 路径） | **缺（`100e9c0` 空骨架）**：`_processNoteLabel` 提示缺 `process.*` op，`_refreshProcessButton.Enabled = false`（`:664`） | `NEXT-BATCH-2-BRIEF` 分批实施（第一批只读枚举，待核 `eae2b31`） | **是（缺口修复，P0）** |
| 进程页「单次下发」op | `ProcessViewModel` 行内下拉 + 批量下发 | **缺**：无 `process.apply` op，无法在进程页直接改亲和性/优先级/CPU Sets | `NEXT-BATCH-2-BRIEF §A` | **是（缺口修复，P0）** |
| 掩码库与掩码编辑（核拓扑勾选） | `MaskManagerViewModel` + `MaskManagerOverlay` | **缺**：`_maskGrid` 空占位（`:672`），目前仅在方案文本框手写 `进程=掩码:优先级` | `A-08`、`D-16` | **是（新功能/后置增强）** |
| 规则保存 / `EcoQoS` / 退避 | `ApplyRuleCommand` + `EcoQoS` + `ScheduleRetryLedger` | **部分**：规则走 `SchedulingPlan`；缺 `EcoQoS`、缺失败退避、缺互斥清理 | `AI_WORK_RULES.md:73-74` | **是（缺口修复，P1）** |

- **进程页功能完善建议清单**：① **[缺口修复]** 落地只读进程列表（PID/名称/CPU%/路径）与单次下发 `process.apply`（核对 `eae2b31` 进度）；② **[缺口修复]** 补 `EcoQoS`、拦截 `RealTime`、D-02 互斥清理与 D-15 退避；③ **[设计稿以后参考]** 独立掩码库 CRUD 与核拓扑勾选弹窗。

### 4. 电源页（`_powerPage`，`MainForm.cs:519-604`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 方案 CRUD（派生/改名/删除） | `PowerViewModel.cs`（可见枚举） | **有**：`_powerSchemesGrid` + 创建/重命名/删除（`:526-529`） | `power-management.md` | 否 |
| 活动方案切换 | `SetActiveScheme` | **待核（`100e9c0` 缺）**：`Win32PowerPolicyService.TrySetActiveScheme` 存在但未暴露 op（`NEXT-BATCH-BRIEF §A` 正在实施） | `power.scheme.activate`（P0） | **是（缺口修复，确认 `eae2b31`）** |
| 隐藏模板克隆与注册表子键枚举 | 仅可见枚举 | **有（超旧版）**：后端支持注册表全枚举、`hidden` 标记与从「平衡」派生搬设置 | `power-management.md` | 否 |
| 备份与还原 | 无 | **有（超旧版）**：`_powerBackupsGrid` + 备份/还原按钮（`:528,530`） | `power-management.md:95-113` | 否 |
| AC/DC 8 项策略参数编辑 | `PowerViewModel.cs:56-136`（8 项滑块） | **缺**：UI 无 8 项策略编辑，仅通过通用 `PowerPlan` 文本配置 | `A-09`、`C-08` | **是（新功能/补齐旧版）** |
| 功耗墙读写 | 无（旧版已删） | **有（超旧版）**：`_powerLimitsBox`（FAST/SLOW/TDC/EDC 输入与读写 `:532-551`） | `MIGRATION_MATRIX:23` | 否（需配合账本回退演进） |

- **电源页功能完善建议清单**：① **[缺口修复]** 确认 `power.scheme.activate` 按钮与逐跳链路已在 `eae2b31` 合入；② **[新功能]** 补齐 8 项常用电源策略（AC/DC）表单编辑与校验；③ **[设计稿以后参考]** 功耗墙与电源方案卡片化统一展示。

### 5. 场景页（`_scenesPage`，`MainForm.cs:397-442`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 触发类型（含 `processExited`） | `ScenariosViewModel.cs:131`（4 类全支持） | **部分**：后端 `SceneEngine` 支持 4 类，但 `100e9c0` `MainViewModel.TriggerKinds:162-167` 漏 `ProcessExited` | `MIGRATION_MATRIX:28` | **是（缺口修复，检查 `eae2b31`）** |
| 规则编辑 / 优先级 / 激活停用 | `ScenariosViewModel.cs:34-50,608` | **有**：`_scenesGrid` + 激活/停用/启用切换/删除/新建折叠表单（`:401-438`） | `scenes-arbitration.md` | 否 |
| 全局总闸（Master Switch） | `ScenariosViewModel` 总控开关 | **缺**：仅单场景启停，无一键暂停全部自动化的全局总闸 | `A-10` | **是（缺口修复）** |
| 两级选择器 / 进程候选 / `DetachPlan` | `ScenariosViewModel` 进程补全 | **缺**：表单为简单下拉与文本框，无进程候选自动补全与 `DetachPlan` | `UI-IA-RECONCILIATION-20261128.md` | **否（设计稿以后参考）** |

- **场景页功能完善建议清单**：① **[缺口修复]** 在 UI 触发器下拉补齐 `ProcessExited` 并增加全局自动化总闸开关；② **[设计稿以后参考]** 两级场景选择器、进程候选联想与 `DetachPlan` 脱离策略留待正式 UI 阶段。

### 6. 日志页 / 自检页（`_logPage`，`MainForm.cs:605-659`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 级别过滤与关键词搜索 | `LogsViewModel.cs` 级别过滤与搜索 | **缺**：仅 `_logGrid` 全量刷新（`:609-614`） | `A-11` | **是（缺口修复）** |
| 导出 / 复制诊断 / 打开目录 / 清空 | `LogsViewModel.cs:165-180`（全支持） | **缺**：无导出、复制诊断、打开日志目录或清空按钮 | `A-11` | **是（缺口修复）** |
| Doctor 自检（健康摘要 + 最近错误） | `AdvancedViewModel.cs:85` | **有（超旧版）**：内嵌 `_doctorBox`（`_doctorSummaryLabel` + `_doctorErrorsGrid` `:639-656`） | `DoctorService.cs` | 否 |

- **日志页功能完善建议清单**：① **[缺口修复]** 增加日志级别过滤、关键词搜索与「打开日志目录 / 复制诊断信息」按钮；② **[新功能]** 一键导出脱敏诊断包（日志 + `doctor` + `caps` + `ledger`）。

### 7. 设置页（`_settingsPage`，`MainForm.cs:697-770` + `_modulesBox` `:499-515`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 页面保留与内容承载 | 拆为通用/行为/高级 3 页 | **有**：已合并保留且有内容（语言、开机自启、关闭进托盘、启动提示 + 内嵌 `_modulesBox`） | `UI-IA-RECONCILIATION`：**必须保留且有内容** | 否（底座已立） |
| 采样间隔（`MonitorIntervalMs` / `SensorIntervalMs`） | N/A | **缺（`100e9c0`）**：`UserSettings.cs:14-17` 已定义且后端支持，UI 未暴露且 `PersistSettingsAsync` 未传（`H-15`） | `H-08`、`H-15` | **是（缺口修复）** |
| 语言设置与本地化口径 | 全硬编码中文 | **部分**：所有文案已走 `Zentwik.Localization`（`2d9351d` 补齐 39 键×三语）；`SupportedLanguages` 仅开 `zh-CN` | **界面先不处理切换 ≠ 只做简体中文；文案必须走 Localization** | **是（后续开放三语切换）** |
| 主题 / 强调色 / 缩放 / 托盘菜单 | `SettingsViewModel` + `BehaviorViewModel` | **刻意不做**：WinForms 毛坯不做主题/缩放；托盘仅「显示/退出」 | WinForms 毛坯口径（`A-01`、`A-14`） | **否（主题缩放以后参考；托盘方案菜单为后续增强）** |

- **设置页功能完善建议清单**：① **[缺口修复]** 在设置页补齐 `MonitorIntervalMs` / `SensorIntervalMs` 控件并打通 `PersistSettingsAsync` 全字段同步；② **[新功能]** 开放 `LocalizationCatalog` 三语（`zh-CN`/`zh-TW`/`en-US`）运行时切换；③ **[设计稿以后参考]** 主题/强调色/UI 缩放与托盘右键方案快速切换菜单。

- **第六部分计数闭合**：覆盖 WinForms 全部 **7** 个页面（监控、调校、进程、电源、场景、日志、设置），共识别页面级功能缺口（含待核 `eae2b31` 项）**13** 项、刻意不做/设计稿以后参考 **7** 项、净新增超旧版能力 **5** 项。

---

## 一页速览（当前状态总览）

1. **核心底座（`Core`/`Agent`/`Platform`/`Cli`）已成型**：LocalSystem 服务、4B IPC 管道、三方案独立模型、`StateLedger` 状态账本、Toolhelp 无害进程采样与 16 命令 CLI 均已落地。
2. **AMD 9955HX（Zen 5）能力定案**：CO 逐核 `0x06` / 全核 `0x07`、FMax `0x6E/0x70`（抬频钳回 4450）、功耗墙 FAST/SLOW 已真机闭环；Curve Shaper `0xA6` 与 OC 定频受 BIOS/APCB 门控（`0xFD`/`0xE6`）**本机永久阻塞**。
3. **过时结论已纠偏**：`89d4f3e` 已修复 Win32 `1359` 错误码为 `0xFD 前置条件未满足`；`2d9351d` 已清零硬编码中文与 FMax 钳制记录；`KNOWN_LIMITS.md` 等旧文档口径待同步刷新。
4. **Intel 通道边界**：仅编译 + `FakeIntelTuningProvider` 验证，无真机，能力表维持 `unavailable`。
5. **WinForms 7 页现状**：毛坯骨架完整（7 页 13 表格），但仍存在进程页空骨架、监控页缺温功展示、日志页缺过滤导出、设置页缺采样间隔、场景页漏总闸等具体功能缺口。
6. **高优待办收口**：核对 `eae2b31` 中 FMax/Intel 表单、`power.scheme.activate`、单实例及 `process.list` 落地情况，补齐 `1066` 服务恢复 Flag，并安排合盖唤醒与真实重启两次真机核验。
