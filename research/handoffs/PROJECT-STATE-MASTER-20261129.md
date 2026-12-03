# Zentwik 项目三向一致性总账 + 页面功能完善盘点（2026-11-29）

- **目标文件**：`research/handoffs/PROJECT-STATE-MASTER-20261129.md`
- **旧版基线**：`Motu-Z/Zentwik` `main` @ `727462601911609e6dacbe3cb8f144246829087a`（本地完整只读归档）
- **新版产品基线**：`Motu-Z/Zentwik` `feat/gui-protocol` @ `eae2b316a57cc3eb76162e2f4d5d34e13b518f8a`（本地归档 `100e9c0` + 远程 `list_commits`/`get_commit` 逐提交核验至 `eae2b31`）
- **研究库基线**：`Motu-Z/Zentwik-Next-Research` `main` @ `fc537c43a656817383b8bcdbada0d96dd0f0aa7e`
- **真机环境**：AMD Ryzen 9 9955HX，Family `1Ah` Model `44`（`0x2C`，Fire Range，Zen 5），SMU `0x04621A00`，16C/32T
- **审计纪律**：严格只读，不改产品代码、不跑构建、不替用户裁决；每条附 `文件:行` / commit SHA 或 `[未找到]` + `observed` / `derived` / `unknown`。

> **本文定性：历史快照。** 成稿于 2026-11-29 02:50，锚定 `feat/gui-protocol @ eae2b31`。产品线此后继续前进（`3430e1f`…`033f7a8`），并于 2026-12-03 收拢为单一主干 `next @ f30b8e9`（`LICENSE` 为 GPL-3.0，桌面端为 WinForms，227 例测试）。下文"当前状态""缺口"仅代表当时基线，**不得当作现行事实**；现行路线见根 `README.md` 的「当前路线」。

## 〇、截至整合前勘误（2026-12-03 补）

下列 6 项在本文成稿时被记为缺口、待核或口径偏差，现已闭合。原文保留不动，仅在此更正，避免接手者按旧缺口重复开工：

| # | 本文原结论 | 实际状态 | 证据（`next @ f30b8e9`） |
|---:|---|---|---|
| 1 | 电源页 `power.scheme.activate` "待核/缺" | 已实现：协议常量 + 桌面按钮 | `src/Zentwik.Contracts/Protocol.cs:58`、`src/Zentwik.Desktop/MainForm.cs:1300`（`6093d25`） |
| 2 | 场景页触发下拉漏 `ProcessExited` | 已补齐 | `src/Zentwik.Desktop/ViewModels/MainViewModel.cs:211`（`61d5e6e`） |
| 3 | 监控页缺封装温度/功耗显示 | 已显示实时温度与封装功耗，历史表含 temp/power 列 | `src/Zentwik.Desktop/MainForm.cs:61,1450-1451`（`3430e1f`） |
| 4 | 进程调度缺 `EcoQoS` | 已实现读取；`RealTime` 属"不拦截、不提供下拉"的既定取舍，不是缺口 | `src/Zentwik.Platform/Windows/AffinityScheduler.cs:146,426`、`ProcessPriorityTokens.cs:23` |
| 5 | 交接文档称"当前 160 例测试" | `next @ f30b8e9` 的 `README.md` 记 227 例；DS 1 于 2026-12-03 实测 **448 例**（报告称，未入库、未复核，待统一同步） | `README.md`（`next`）；本文第三部分的验证分级结论不受影响 |
| 6 | 交接文档称 `PlanCoordinator.cs` "约 1900 行" | 实际 3904 行（`eae2b31` 时为 3558 行） | `src/Zentwik.Core/Plans/PlanCoordinator.cs` |

> 仍未闭合、仍按下文处理：日志页缺级别过滤/导出、设置页未暴露采样间隔（`MainViewModel` 采样间隔硬编码 500 ms）、掩码库 CRUD 缺失。这三项在 `next @ f30b8e9` 上确实仍不存在。

---

## 一、架构不变量合规矩阵

对照 `project/PROJECT_BRIEF.md`、`project/ARCHITECTURE_CONSTRAINTS.md` 与 `project/AI_WORK_RULES.md` 全部核心不变量，逐条核对新版产品实现（截至 `eae2b31`）：

| # | 不变量与原文出处（`文件:行`） | 代码证据（`文件:行` / Commit） | 合规状态 | 证据分级 | 备注 |
|---:|---|---|---|---|---|
| 1 | **权限边界**：LocalSystem 服务独占硬件，中完整性 UI/CLI 不碰驱动，校验调用方 SID/IL/Session（`ARCHITECTURE_CONSTRAINTS.md:5`；`ADR-003:13-16`） | `PipeSecurityFactory.cs:21-37`；`PipeCaller.cs:18-84`（校验 `SessionId != 0` 与管理员/当前用户）；`Zentwik.Desktop` 不引用 `Zentwik.Platform` | **合规** | `observed` | 缺 `FirstPipeInstance` 与 `PIPE_REJECT_REMOTE_CLIENTS`（见第四部分） |
| 2 | **管道协议**：4B 长度前缀、接受循环断开必须 `continue`（禁 `break`）、客户端不用 `PipeOptions.CurrentUserOnly`（`AI_WORK_RULES.md:91`；`ADR-004:13-26`） | `AgentServer.cs:91,110,128,135`（全部使用 `continue`）；`AgentServer.cs:247,271`（拒绝前先回 `Unauthorized`）；`Protocol.cs:13` | **合规** | `observed` | 严格遵从 `dotnet/runtime#123903` 规避规则 |
| 3 | **写前读基线、写后回读**：写入前读当前值，写后按协议回读比对，不得盲写或无回读报成功（`ARCHITECTURE_CONSTRAINTS.md:7`；`AI_WORK_RULES.md:81,94`） | CO `0xD5`/`0x06` 与 FMax `0x6E`/`0x70`：`AmdSmuTuningProvider.cs:84-255`（`89d4f3e`）；全核 `0x07` 写后走 `0xD5` 逐核回读（`4984791`）；CS `0xA6` 写后 `0x84` 全量回读（`bc79917`）；Intel `0x150` ±2mV 容差统一于 `IntelVoltageTolerance.cs`（`eae2b31`） | **部分** | `observed` | TDC/EDC 写入无回读通道（仅报 `accepted`）；Intel 仅 Fake 验证 |
| 4 | **遥测分层与功耗预算**：SMN/RAPL/APERF 不走 PM 表做遥测，禁调 `timeBeginPeriod`，区分快/慢采样（`polling-budget.md:22,83`；`amd-power-limit.md:143-168`） | `AmdSensorSource.cs:12,180-275`（仅 SMN+MSR）；`ProcessorLoadReader.cs:37-93`；`TelemetryHub.cs:31-131`；全仓未调 `timeBeginPeriod` | **合规** | `observed` | `telemetry.history` 为 3600 帧内存环形缓冲 |
| 5 | **无订阅者不采样**：无人订阅遥测时不跑高频传感器/占用率采样（`polling-budget.md`；`TelemetryHub.cs` 设计） | `TelemetryHub.cs:67-112`（仅订阅循环触发 `SampleAsync`） | **合规** | `observed` | 空载实测 0.052% 单核（`KNOWN_LIMITS.md:62`） |
| 6 | **持久化原子替换**：写 `.tmp` 后原子替换目标文件，防半截损坏（`ADR-006:12-17`；`serialization-persistence.md`） | `StateStore.cs:22,102,115,127`（写 `_tempPath = _path + ".tmp"` 后 `File.Move(_tempPath, _path, overwrite: true)`） | **合规** | `observed` | 路径为单文件 `state.json`，与 ADR-006 分文件描述冲突（见第二部分） |
| 7 | **模块状态机与能力分级**：能力五态区分，跨厂商按任一适用聚合，可选模块开关原子落盘（`ARCHITECTURE_CONSTRAINTS.md`；`modules-capabilities.md:13-40`） | `ModuleCatalog.cs:26-37`；`ModuleService.cs:13-70`；`CapabilityService.cs`；`Capability.cs:4-13` | **合规** | `observed` | 可选模块目前仅 `power-limits`（默认关闭）；第三方插件隔离缺位 |
| 8 | **验证分级红线**：软件 Fake 与真机硬件闭环分账，不得以 Fake 宣称硬件已支持（`AI_WORK_RULES.md:100-113`；`PRODUCT_MIGRATION_AND_ROADMAP.md:680-684`） | `KNOWN_LIMITS.md:30-35`（Intel 标 `unavailable`）；`README.md:119-125`（`eae2b31` 明确区分真机闭环与仅单测/阻塞项） | **合规** | `observed` | `eae2b31` 已把 `README.md` 与 CS 本地化提示口径同步对齐 |
| 9 | **账本完整性与四层态势**：区分定义/期望/观测/实际；`Actual != Desired` 不写已应用；记录全字段；所有权释放后重应用取当前实际值（`AI_WORK_RULES.md:81-86`） | `PlanCoordinator.cs:21-23,44,67,140-255`；`StateLedger.cs`；`89d4f3e` 修 `ApplyAllCoreCo` 先逐核 `Acquire` 再写 `0x07` 及 `0xD5` 失败落 `Fail/Unknown`；`a1439ef` 清除进程绑定读回真实值再落账 | **部分** | `observed` | 功耗墙写入（`hardware.power.limit.apply`）仍未进 `StateLedger`，有回读无回退 |
| 10 | **用户接管不可自动恢复**：`Owner=User`、`Restorable=false` 不得被场景或自动恢复覆盖（`PROJECT_BRIEF.md:17`；`AI_WORK_RULES.md:83`） | `PlanCoordinator.cs:140`（`.Where(e => StateLedger.IsHeld(e) && e.Restorable)`）；`c420228` `ApplyProcessOnceAsync` 标 `Owner=User` 让 `PrepareEnforceField` 跳过；`eae2b31` `PlanCoordinator.cs:360-370` 为唤醒核对补 `IntelVoltageTolerance` 容差 | **合规** | `observed` | 休眠/唤醒后 `ReconcileAfterResumeAsync` 仍仅 Fake 验证 |
| 11 | **禁逐进程 `OpenProcess` 全表枚举 & 禁 WMI 高频监听**：进程名用 `CreateToolhelp32Snapshot` 一次快照，创建时间仅对账本/明细行单查（`AI_WORK_RULES.md:59-60`） | `NativeProcessList.cs:6,31,49,94`；`c420228` `StartTicks` 仅对明细行单查，不破坏全表零 `OpenProcess`；全仓无 WMI 高频监听 | **合规** | `observed` | 旧版 `WmiPrvSE` 高占用根因已彻底消除 |
| 12 | **调度红线（句柄权限 / PID 复用 / `RealTime` / 退避 / 互斥）**：读回另开 `PROCESS_QUERY_LIMITED_INFORMATION`、PID 复用按创建时间全量清理、D-02 互斥清理、D-15 退避（`AI_WORK_RULES.md:68-75`） | `AffinityScheduler.cs` 含读回句柄与 PID 创建时间比对；`bd11d1c` 已落地 `SchedulingRetryLedger`（2/4/8/16/32 封顶 60s 最多 5 次）与 D-02 切换前清本方旧限制（`c3a4bc5` 补集成测试） | **部分** | `observed` | `100e9c0` 基线缺 `EcoQoS` 与拦截 `RealTime`，需在工作区核对是否已补（[未找到相关提交]） |
| 13 | **服务非崩溃恢复前提**：退出码 `1066` 需配 `SERVICE_FAILURE_ACTIONS_FLAG.fFailureActionsOnNonCrashFailures = TRUE`（`AI_WORK_RULES.md:92`；`security-service.md:20-21,57`） | `c96bd18` 在 `ServiceInstaller` 新增 level=4 `ServiceFailureActionsFlag`（`[MarshalAs(UnmanagedType.Bool)]` 保证 4 字节）；`eb9de0a` 增加 `ServiceFailureActions=40` / `Flag=4` / `ScAction=8` 写入前尺寸自检 | **合规（代码已补，待重装+重启真机验证）** | `observed` | 提交说明明确标注「需重启 Windows 才对 SCM 生效，尚未重装服务与重启」 |

- **第一部分计数闭合**：共审计 **13** 条核心架构不变量——合规 **10** 条（含 #13 代码已补待重装重启验证）、部分 **3** 条（#3, #9, #12）、违反 **0** 条。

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
| D1-5 | `amd-smu.md:76-90`：FMax Override 偏移参数（`-1000..+200 MHz`） | `[未找到]`（`AmdSmuTuningProvider.cs:203` 仅写绝对频率上限，支持 `hardware.fmax.range` 探测 `c325523`） | 明确区分绝对 FMax 与 Override 偏移，代码暂未实现偏移参数 | `observed` |

### 2.2 类型 ②：代码已有，但文档未记或滞后

| 编号 | 代码现实（`文件:行` / Commit） | 文档出处（`文件:行`） | 以谁为准的建议（不裁决） | 证据分级 |
|---:|---|---|---|---|
| D2-1 | `MainForm.cs:32` 已实现 `NotifyIcon` 托盘图标与右键菜单 | `MIGRATION_MATRIX.md:32` 仍写「未实现 / 不适用」 | 以代码为准，更新 `MIGRATION_MATRIX.md` #12 | `observed` |
| D2-2 | `ShellBehavior.cs:60` 已实现用户级登录自启注册 | `MIGRATION_MATRIX.md:33` 仍写「无用户级登录自启 UI」 | 以代码为准，更新 `MIGRATION_MATRIX.md` #13 | `observed` |
| D2-3 | `licenses/LGPL-2.1.txt` 与 `THIRD-PARTY-NOTICES.md` 已随仓库补齐 | `ADR-008:39-43,76` 仍称「分发合规尚未落地」 | 以仓库现状为准，更新 `ADR-008` 状态为条款 4 已补齐 | `observed` |
| D2-4 | `4984791`（全核 CO `0x07`）、`bc79917`/`89d4f3e`（CS `0xA6/0x84`）、`c420228`（`process.apply`）、`bd11d1c`（D-02/D-15）、`c96bd18`（SCM `1066` Flag）均已合入 | `MIGRATION_MATRIX.md` 主表与 `LEGACY-VS-NEXT-AUDIT`（停在 `100e9c0`）仍记未实现或违反 | 以 `eae2b31` 代码与 `FIRERANGE-RUNTIME-OC-GATING` 为准刷新矩阵 | `observed` |
| D2-5 | `scripts/installer/zentwik.iss`（实际脚本路径） | `installer.md:3` 仍写 `zentwik-next.iss` | 以仓库实际路径为准修正 `installer.md` | `observed` |

### 2.3 类型 ③：文档之间互相矛盾

| 编号 | 文档 A（`文件:行`） | 文档 B（`文件:行`） | 以谁为准的建议（不裁决） | 证据分级 |
|---:|---|---|---|---|
| D3-1 | `ADR-002:13`（WPF）vs `AI_UI_DESIGN_GUIDANCE.md:4`（Flutter，Deprecated） | `docs/coordination/NEXT.md` / `MainForm.cs:14`（WinForms 裸控件） | 以最新 WinForms 裸控件口径为准，修订 `ADR-002` 状态为 Superseded | `observed` |
| D3-2 | `MIGRATION_MATRIX.md:35`（#15 单实例称「客户端无状态，无需单实例」） | `MainForm.cs:32`（托盘驻留）+ `NEXT-BATCH-BRIEF`（单实例互斥体） | 托盘驻留使客户端不再无状态，以单实例互斥体口径为准 | `observed` |
| D3-3 | `sensors/README.md`（写 `≥4Hz` 与 WPF `CompositionTarget.Rendering`） | `polling-budget.md` / `UserSettings.cs:33-44`（默认 1000 ms，下限 500 ms） | 以 `polling-budget.md` 与 `UserSettings.cs` 为准 | `observed` |
| D3-4 | `three-plans.md`（残留 `SceneAction.PlanRevision` 描述） | `KNOWN_LIMITS.md:69`（明确 `PlanRevision` 已删除） | 以 `KNOWN_LIMITS.md` 为准清理 `three-plans.md` 残留字段 | `observed` |

### 2.4 类型 ④：被后续实测推翻但仍残留在旧文档的结论

| 编号 | 过时文档结论（`文件:行`） | 推翻依据与新现实（`文件:行` / 实测） | 修复状态 | 证据分级 |
|---:|---|---|---|---|
| D4-1 | **Win32 `1359` 误标 `ERROR_ALREADY_EXISTS`**（`FIRERANGE-RUNTIME-OC-GATING-20261129.md` 第 4 节引用旧基线 `100e9c0` 的 `:1081`） | 产品 `89d4f3e` 在 `AmdSmuTuningProvider.cs:1315` 已修复为 `"0xFD 前置条件未满足；ERROR_INTERNAL_ERROR"`，`:1207` 注释也已正确；`eae2b31` `MainViewModel.cs:1153-1158` 进一步把桌面提示改走本地化 BIOS 口径，原文留给 CLI 诊断。 | **产品已修，旧研究简报口径过时**（本总账已纠偏） | `observed` |
| D4-2 | **`KNOWN_LIMITS.md:8-14` 声称「SMU 响应三态无法区分」** | `02-hardware-access.md:282` 与产品 `89d4f3e` 已证实 PawnIO 将 `0xFF/0xFE/0xFD` 分别映射为 Win32 `31/87/1359`，可清晰区分未知命令与前置门控。 | **代码已实现区分，旧文档待更新** | `observed` |
| D4-3 | **`amd-curve-optimizer.md:26-29` 标 Zen 5 Curve Shaper `0xA6/0x84` 为 `Inferred / Unverified`** | 本机 9955HX 实测：`SMU Debug Tool` 与 `Zentwik` 写 `0xA6` 均返回 `0xFD`，`README.md:124`（`eae2b31`）与 `FIRERANGE-RUNTIME-OC-GATING` 已定案为**本机 BIOS/APCB 运行时门控永久阻塞**。 | **实测已定案，待同步正本** | `observed` |
| D4-4 | **旧审计误判 FMax 表单/绝对频率与 `amd-smu.md` 冲突**（`A.md`/`I.md` 初版） | `amd-smu.md:75-90` 已明确区分绝对 FMax (`0x6E/0x70`) 与 Override 偏移；`2d9351d` 修钳制，`c325523`/`73ac3c1` 补 `hardware.fmax.range` 探测，9955HX 实测写 `5000` 钳回 `4450` MHz。 | **已澄清并补齐真机边界** | `observed` |
| D4-5 | **`amd-smu.md` 早期把 9955HX 当 Zen 4 或混淆 APOB 依赖** | 9955HX 为 Family `1Ah` Model `44`（Fire Range **Zen 5**，SMU `0x04621A00`）；APOB 核 0 读被拒，主路径已稳态切为 CPUID `0x8000001E` + L3 域（`KNOWN_LIMITS.md:49-53`）。 | **已纠偏，旧表残留需标注** | `observed` |
| D4-6 | **UI 设计稿（`UI_UX_DESIGN_SPEC.md` / `AI_UI_DESIGN_GUIDANCE.md` / `prototypes/*.html`）要求 WPF/Flutter 自绘与 Bento 卡片** | 现行路线明确为 WinForms 裸控件毛坯优先，上述设计稿已统一降格为 `Deprecated（仅以后演进参考）`（`A.md:7`）。 | **已降格口径** | `observed` |

- **第二部分计数闭合**：共列出 **20** 项差距（① 类 **5** 项、② 类 **5** 项、③ 类 **4** 项、④ 类 **6** 项；文档矛盾/滞后/推翻合计 **15** 项）。

---

## 三、能力实现与验证状态总表

严格执行软件状态与验证级别分账（Fake 绝不标「可用」，仅列有明确实测记录的真机闭环）：

| 能力域 | 代码位置（核心类 / 文件） | 实现状态 | 最高验证级别 | 证据（Commit / Handoff） | 未验证项 |
|---|---|---|---|---|---|
| **AMD CO 逐核 (`0x06`/`0xD5`)** | `AmdSmuTuningProvider.cs:84-165`、`71fcc44`（CCD 分组网格） | 已实现 | **真机写入闭环** | 9955HX 16/16 核读写回退通过（`eae2b31` `README.md:122`） | 重启后保持（`KNOWN_LIMITS:43`） |
| **AMD CO 全核 (`0x07`)** | `AmdSmuTuningProvider.cs`（`4984791`）、`PlanCoordinator.cs:1281` | 已实现 | **真机写入闭环** | `eae2b31` `README.md:122`：16 核 `0xD5` 回读一致并按前值逐核还原（路径判定为条件+回读一致） | 多 CCD 异构降级边界 |
| **AMD Curve Shaper (`0xA6`/`0x84`)** | `bc79917`、`1262668`、`89d4f3e`、`eae2b31` | 已实现（含降级） | **本机永久阻塞（固件门控 `0xFD`）** | SMU Debug Tool 与 Zentwik 均返 `0xFD`；Fake 单测 + 不支持降级真机已过（`eae2b31` `README.md:124`） | `0xA6` 实际写入（本机永久阻塞） |
| **AMD FMax 上限 (`0x6E`/`0x70`)** | `FMaxAbstractions.cs`、`AmdSmuTuningProvider.cs:173-255`、`c325523`/`73ac3c1` | 已实现（含 `fmax probe`） | **真机写入闭环（抬频钳回）** | 基线 `4450`→写 `5000` 固件钳回 `4450`；`fmax probe` 连测两次还原 `4450`（`73ac3c1`） | Override 偏移参数未实现 |
| **AMD OC 定频 (`0x5A/0x5C/0x5D`)** | 未实现（协议层放弃） | 刻意不做 | **本机永久阻塞（固件门控）** | `0x6F→0xE6`、`0x2C` 不存在（`LEGACY_POWER_CONTROL_INVESTIGATION:234-236`） | 无 |
| **AMD 功耗墙（FAST/SLOW/TDC/EDC）** | `AmdSmuTuningProvider.cs`、`PowerLimits.cs`、`ModuleService.cs` | 部分（有回读无账本回退） | **真机写入闭环（FAST/SLOW）** | 9955HX 管理员会话写 95/65→76/52、写 125/85 复原（`eae2b31` `README.md:122`） | TDC/EDC 写验证、0.8 折算成因、进 `StateLedger` |
| **Intel 调校（`0x150` 电压 / `0x1AD` 睿频）** | `IntelMsrTuningProvider.cs`、`IntelVoltageTolerance.cs`（`eae2b31`） | 部分（仅 Core 写 + `0x1AD` 只读） | **本机 AMD 不可测，仅编译+Fake** | `FakeIntelTuningProvider` 单测 + `eae2b31` 量化容差回归测试（`README.md:124`） | 12/13/14 代 Intel 真机验证 |
| **进程管理与调度** | `NativeProcessList.cs`、`AffinityScheduler.cs`、`c420228`（`process.apply`）、`bd11d1c`（D-02/D-15） | 部分（缺 `EcoQoS`、拦截 `RealTime`、掩码库） | **真机写入闭环（Affinity/CPU Sets/单次下发）** | 9955HX 上 `0xF:BelowNormal`、`cpusets 0-3` 及 `a1439ef` 单次清除读回真机通过 | >64 逻辑核多组、规则匹配大量同名进程开销 |
| **电源方案 CRUD 与备份还原** | `Win32PowerPolicyService.cs`、`PowerSchemeService.cs`、`PowerSchemeBackupStore.cs` | 部分（缺 8 项策略 UI；`power.scheme.activate` 待核 `61d5e6e..73ac3c1`） | **真机写入闭环（CRUD/隐藏方案）** | 真实系统 create/rename/delete 与隐藏方案读写复原（`MIGRATION_MATRIX:25`） | 隐藏派生分支（仅 Fake）、策略项全集错误语义 |
| **监控与遥测** | `Win32TelemetrySource.cs`、`AmdSensorSource.cs`、`TelemetryHub.cs` | 部分（缺 GPU/盘/网/每核功耗；UI 未画折线） | **真机只读验证** | 9955HX 正式服务 73°C/39W 空闲、82-84°C 负载、`history` 3600 帧（`MIGRATION_MATRIX:27`） | Intel 传感器、跨重启历史 |
| **场景自动化与账本** | `SceneEngine.cs`、`PlanCoordinator.cs`、`StateLedger.cs` | 部分（UI 缺全局总闸；`100e9c0` 漏 `ProcessExited`） | **真机写入闭环（`processExited`/仲裁）** | 9955HX 进程退出触发→保持→手动停用（`MIGRATION_MATRIX:28`）；休眠/重启仅 Fake | 真实合盖唤醒时序（`KNOWN_LIMITS:37`） |
| **服务 IPC 与恢复** | `AgentServer.cs`、`AgentSession.cs`、`ServiceInstaller.cs`（`c96bd18`/`eb9de0a`） | 部分（缺管道 `FirstPipeInstance` 等加固） | **真机服务态只读/功能验证** | `LocalSystem` 服务运行与 CLI/GUI 通信通过；`eb9de0a` 反射校验结构体尺寸 | SCM `1066` 重装+重启后的异常自恢复实测 |
| **日志诊断与 Doctor** | `DiagnosticLog.cs`、`DoctorService.cs` | 已实现（UI 缺过滤/搜索/导出） | **静态 / 管理员只读** | `MainForm.cs:605-656`、`MIGRATION_MATRIX:31` | 结构化操作 ID |
| **安装与升级** | `scripts/installer/zentwik.iss` | 部分（缺便携 zip、包未签名） | **真机静默升级验证** | 2026-11-27 静默重装后服务 RUNNING 且保留模块选择（`MIGRATION_MATRIX:34`） | 全新卸载清理与便携模式 |
| **本地化（i18n）** | `LocalizationCatalog.cs:15-32`、`strings.*.json` | 部分（三语资源表全通，`SupportedLanguages` 仅开 `zh-CN`） | **静态** | `2d9351d`、`1262668`、`71fcc44`、`eae2b31` 持续补齐三语键 | 运行时切换 `zh-TW`/`en-US` UI 验收 |
| **设置页与单实例** | `MainForm.cs:697-723`、`ShellBehavior.cs`、`UserSettings.cs` | 部分（`100e9c0` 缺采样间隔 UI） | **静态** | `ShellBehavior.cs:60`（自启）；`NEXT-BATCH-BRIEF` 含单实例方案 | 多开拉起已有窗口真机验证 |

- **第三部分计数闭合**：共盘点 **16** 个核心能力域——真机写入闭环 **6** 项、真机只读/服务验证 **3** 项、本机永久阻塞 **2** 项、仅编译+Fake（本机 AMD 不可测）**1** 项、静态/升级验证 **4** 项。

---

## 四、未闭合项清单

按 6 个类型分组汇总来源、状态、前置条件与优先级依据（不替用户排期）：

1. **真机未验证但可验（需用户批准窗口）**
   - **真实合盖休眠/唤醒核对**：来源 `KNOWN_LIMITS.md:37-41`；状态：仅 Fake 单测；前置条件：用户合盖休眠再唤醒并查日志 `系统恢复核对：…`；优先级依据：涉及唤醒后状态账本一致性。
   - **重启后保持核对**：来源 `KNOWN_LIMITS.md:43-47`；状态：`PersistsAcrossReboot` 未实机复核；前置条件：一次真实重启后跑 `tuning` 对比；优先级依据：避免界面误承诺跨重启生效。
   - **SCM `1066` 重装+重启恢复实测 & TDC/EDC 写入验证**：来源 `c96bd18`、`MIGRATION_MATRIX.md:23`；状态：代码已补未重装/未重启；前置条件：重装服务并重启 Windows + 管理员会话授权；优先级依据：验证服务非崩溃自愈与功耗墙最后一块闭环。
2. **本机永久阻塞（Fire Range 9955HX）**
   - **Curve Shaper `0xA6` 真机写入**：来源 `FIRERANGE-RUNTIME-OC-GATING-20261129.md §1`、`eae2b31` `README.md:124`；状态：SMU 返回 `0xFD`（BIOS/APCB 门控）；前置条件：除非 BIOS 开放或更换桌面端 Zen 5 平台，本机永久不排。
   - **OC 定频 `0x5A/0x5C/0x5D`**：来源 `LEGACY_POWER_CONTROL_INVESTIGATION.md:234-236`；状态：`0x6F→0xE6`、`0x2C` 不存在；前置条件：同上，永久放弃。
   - **AMD 每核功耗 `0xC001029A`**：来源 `MIGRATION_MATRIX.md:27`、`UI-IA-RECONCILIATION-20261128.md`；状态：9955HX 读不到可信值且用户已取消；前置条件：除非未来硬件支持，当前不纳入。
   - **Intel 全通道真机验证**：来源 `KNOWN_LIMITS.md:30-35`、`eae2b31` `README.md:124`；状态：本机 AMD 仅编译+Fake；前置条件：需 12/13/14 代 Intel 真机。
3. **已知取舍（搁置不修）**
   - **R-5（CO 写入前先回退 CS，若 CO 全失败不自动补回 CS）**：来源 `CS-CO-POSTIMPL-REVIEW-20261129`；状态：已知设计取舍；优先级依据：避免回滚嵌套引发二次异常。
   - **CO 效果层不观测（频率/功耗/温度）**：来源 `KNOWN_LIMITS.md:16-21`；状态：产品边界已定案；优先级依据：只对寄存器回读负责。
   - **APOB 核 0 读被拒不建第二通道 / >64 逻辑核多组明确拒绝**：来源 `KNOWN_LIMITS.md:49-59`；状态：CPUID+L3 主路径已稳定、本机单组。
4. **中低风险待清理（静态审查遗留）**
   - `AgentServer` / `AgentConnection` 管道加固（`FirstPipeInstance`、`PIPE_REJECT_REMOTE_CLIENTS`、`TokenImpersonationLevel.Identification`）；
   - 进程调度 `EcoQoS` 档位支持与拦截 `RealTime`（`D-12`）；
   - Desktop `MainForm.cs:14` 类注释仍写“九页”、监控页未订阅 `HistoryChanged` 展示温功、设置页未暴露 `MonitorIntervalMs`/`SensorIntervalMs`。
5. **新功能未排期**
   - 功耗墙接入 `StateLedger` 支持回退（`C-12..C-14`）；
   - Intel GT/Cache 平面电压与 `0x1AD` 睿频写入（`INTEL-IMPLEMENTATION-BRIEF`）；
   - 第三方插件独立进程隔离宿主（`PROJECT_BRIEF.md:23`）；
   - GPU / 磁盘 / 网络遥测、跨重启历史持久化、便携 zip 包与安装包代码签名。
6. **文档口径待修**
   - 更新 `KNOWN_LIMITS.md:8-14`（删去“SMU 三态无法区分”过时结论）；
   - 更新 `ADR-001`（NativeAOT 暂关）、`ADR-002`（WinForms 取代 WPF）、`ADR-006`（单文件 `state.json`）、`ADR-008`（合规文件已补）、`MIGRATION_MATRIX.md`（同步 `0x07`/CS/`process.apply`/D-02/D-15/SCM `1066`/托盘/自启）；
   - 同步 `knowledge/INDEX.md` 与 `knowledge/GLOSSARY.md`（纳入 `FIRERANGE-RUNTIME-OC-GATING-20261129.md` 与本总账）。

- **第四部分计数闭合**：共归类 **6** 组 **18** 项未闭合事项（可验未验 3、永久阻塞 4、已知取舍 3、待清理 3、新功能未排期 4、文档口径待修 1 组合并项/覆盖多份文档）。

---

## 五、交接索引（接手者按顺序读什么）

1. **必读（权威正本，共 5 组 6 份，按此顺序阅读）**
   1. `project/AI_WORK_RULES.md` — 性能红线、领域不变量、验证分级与已发生错误禁区。
   2. `knowledge/INDEX.md` — 数值语义、硬件命令、Windows 系统与架构规范检索总入口。
   3. `project/PROJECT_BRIEF.md` & `project/ARCHITECTURE_CONSTRAINTS.md` — 三方案独立性、状态所有权与架构底线。
   4. `research/handoffs/FIRERANGE-RUNTIME-OC-GATING-20261129.md` — 9955HX 运行时门控（`0xFD` vs `0xFE`）与不可测硬件定案（**注意：第 4 节 Win32 1359 文案描述已被 `89d4f3e` 与 `eae2b31` 修复覆盖，以本总账第二部分为准**）。
   5. `research/handoffs/PROJECT-STATE-MASTER-20261129.md`（本总账）— 全局三向一致性与七页功能状态基准。
2. **参考（设计稿 / 历史决策，标注仅参考，不作为当前施工红线）**
   - `decisions/ADR-001..008`（架构背景与权衡，其中 `ADR-001/002/006/008` 部分条款已被新现实或 WinForms 口径覆盖，仅作决策脉络参考）。
   - `research/UI-IA-RECONCILIATION-20261128.md` & `project/UI_UX_DESIGN_SPEC.md` & `prototypes/*.html`（WPF/Bento/两级选择器/折线图交互设计，**仅作 UI 演进参考，过渡期不得强套**）。
   - `research/handoffs/LEGACY-NONSCENE-DESIGN-ANALYSIS-20261128.md` & `research/handoffs/d50e39e` 场景设计分析（旧版设计亮点参考）。
3. **已作废 / 被覆盖（路径 + 作废原因）**
   - `project/AI_UI_DESIGN_GUIDANCE.md` — ~~已作废~~ **恢复有效（2026-12-03）**：Flutter 是当前 UI 目标方向，本条原判定随 WinForms 口径一并失效。
   - `project/UI_UX_DESIGN_SPEC.md`（作为当前施工规范的约束效力） — **已作废（降格为参考）**：原定 WPF 视觉基线，`Zentwik.UI` 已退出主干；现行目标为 FlClash 式 Flutter 客户端。
   - `research/handoffs/LEGACY-VS-NEXT-AUDIT-20261128.md`（局部初版判定） — **部分被覆盖**：FMax 偏移误判、100e9c0 硬编码计数、1359 文案以及 `process.apply`/`0x07`/CS/D-02/D-15/SCM `1066` 均已在后续提交（`2d9351d`..`eae2b31`）修复或补齐，以本总账为准。

- **第五部分计数闭合**：必读 **5** 组（6 个文件）、参考 **3** 组、已作废/被覆盖 **3** 项。

---

## 六、各页面功能完善盘点（WinForms 七页逐页对照）

对照旧版 ViewModel（`7274626`）、新版 WinForms 实际（`MainForm.cs` 至 `eae2b31`）与文档要求（`UI-IA-RECONCILIATION-20261128.md` / `gui-contract.md` / `A.md`）：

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

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs` .. `eae2b31`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| CO 逐核网格 + 全核 `0x07` | `TuningViewModel` 逐核/CCD/全核滑块 | **有**：`71fcc44` 已改为按 CCD 分组的逐核 `NumericUpDown` 网格（核数不写死）+ `全部 -1 / +1 / 归零`；`4984791` 已落全核 `0x07` | `amd-curve-optimizer.md` | 否（核心闭环已通） |
| FMax 表单与探测 | `TuningViewModel` FMax 滑块 | **有**：`c325523` 静默取 `hardware.fmax.range` 写入 `PlaceholderText`（本机 `4450–5650 MHz`），`73ac3c1` 含 `fmax probe` | `amd-smu.md`、`B-13` | 否（注：Override 偏移未实现） |
| Curve Shaper 网格与置灰 | 无 | **有**：`1262668` 落地 CO/CS 单选 + 5×3 原生数字框；`eae2b31` 将不支持提示改为本地化 BIOS 口径并置灰 | `FIRERANGE-RUNTIME-OC-GATING` | **是（C1 目视待确认布局与置灰观感）** |
| Intel 三平面电压 / `0x1AD` 睿频 | `TuningViewModel.Intel.cs`（全支持） | **部分**：后端仅 Core 平面写 + `0x1AD` 只读；`eae2b31` 统一 ±2mV 容差；UI 仅 `_intelSummaryLabel` 只读与单表单 | `intel-oc-mailbox.md` | **是（新功能/补齐缺口，本机仅 Fake）** |
| 方案 CRUD 与账本显示 | `ProfileBar` + `ProfileOverlay` | **有**：`_plansBox`（应用/回退/删除/新建）+ `_ledgerGrid`（含释放所有权按钮 `:448`） | `ADR-005`、`A-06` | 否（毛坯完备，仅缺行内重命名） |

- **调校页功能完善建议清单**：① **[缺口修复]** 完成 C1 目视检查（确认 CCD 分组网格、CS 5×3 置灰观感与本地化 BIOS 提示在 Windows 高 DPI 下无遮挡）；② **[新功能]** 补齐 Intel GT/Cache 平面与 `0x1AD` 写入（需 Intel 真机窗口）；③ **[设计稿以后参考]** 逐核可视化滑块与方案行内重命名。

### 3. 进程页（`_processPage`，`MainForm.cs:660-696`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs` .. `c420228`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 进程实时枚举 + CPU% + 路径 | `ProcessViewModel.cs` + `ProcessRefresher`（Toolhelp + CPU% 滑窗 + 路径） | **部分**：`c420228` 已补 `process list`（含 `StartTicks` 单查），CPU% 与完整路径展示仍待核对 | `NEXT-BATCH-2-BRIEF` | **是（缺口修复，核对 CPU%/路径列）** |
| 进程页「单次下发」op | `ProcessViewModel` 行内下拉 + 批量下发 | **有**：`c420228` 已落地 `process.apply`（掩码/优先级/CPU Sets 输入 + 应用/清除按钮 + `Owner=User` 接管） | `NEXT-BATCH-2-BRIEF §A` | 否（主链路已通） |
| 掩码库与掩码编辑（核拓扑勾选） | `MaskManagerViewModel` + `MaskManagerOverlay` | **缺**：`_maskGrid` 占位（`:672`），无独立掩码库 CRUD 与可视化核拓扑勾选 | `A-08`、`D-16` | **是（新功能/后置增强）** |
| 规则保存 / `EcoQoS` / 退避 | `ApplyRuleCommand` + `EcoQoS` + `ScheduleRetryLedger` | **部分**：`bd11d1c` 已补 D-15 退避与 D-02 互斥清理；仍缺 `EcoQoS` 与拦截 `RealTime` | `AI_WORK_RULES.md:73-74`、`D-12` | **是（缺口修复，P1）** |

- **进程页功能完善建议清单**：① **[缺口修复]** 补齐 `EcoQoS` 档位与拦截 `RealTime`（D-12），并核实进程列表 CPU% 滑窗与路径列显示；② **[新功能]** 增加从选中进程快捷保存为持久化调度规则的入口；③ **[设计稿以后参考]** 独立掩码库 CRUD 与核拓扑勾选弹窗。

### 4. 电源页（`_powerPage`，`MainForm.cs:519-604`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 方案 CRUD（派生/改名/删除） | `PowerViewModel.cs`（可见枚举） | **有**：`_powerSchemesGrid` + 创建/重命名/删除（`:526-529`） | `power-management.md` | 否 |
| 活动方案切换 | `SetActiveScheme` | **待核**：`100e9c0` 缺 `power.scheme.activate`，`NEXT-BATCH-BRIEF §A` 已出方案（`c325523..eae2b31` 提交列表未见对应 commit 标题，需确认是否在其他提交中） | `power.scheme.activate`（P0） | **是（缺口修复，若未合入）** |
| 隐藏模板克隆与注册表子键枚举 | 仅可见枚举 | **有（超旧版）**：后端支持注册表全枚举、`hidden` 标记与从「平衡」派生搬设置 | `power-management.md` | 否 |
| 备份与还原 | 无 | **有（超旧版）**：`_powerBackupsGrid` + 备份/还原按钮（`:528,530`） | `power-management.md:95-113` | 否 |
| AC/DC 8 项策略参数编辑 | `PowerViewModel.cs:56-136`（8 项滑块） | **缺**：UI 无 8 项策略编辑，仅通过通用 `PowerPlan` 文本配置 | `A-09`、`C-08` | **是（新功能/补齐旧版）** |
| 功耗墙读写 | 无（旧版已删） | **有（超旧版）**：`_powerLimitsBox`（FAST/SLOW/TDC/EDC 输入与读写 `:532-551`） | `MIGRATION_MATRIX:23` | 否（需配合账本回退演进） |

- **电源页功能完善建议清单**：① **[缺口修复]** 确认/补齐 `power.scheme.activate` 活动方案切换按钮与协议；② **[新功能]** 补齐 8 项常用电源策略（AC/DC）表单编辑与校验；③ **[设计稿以后参考]** 功耗墙与电源方案卡片化统一展示。

### 5. 场景页（`_scenesPage`，`MainForm.cs:397-442`）

| 功能点 | 旧版（`7274626`） | 新版（`MainForm.cs`） | 文档要求 | 是否需完善 |
|---|---|---|---|---|
| 触发类型（含 `processExited`） | `ScenariosViewModel.cs:131`（4 类全支持） | **部分**：后端 `SceneEngine` 支持 4 类，但 `100e9c0` `MainViewModel.TriggerKinds:162-167` 漏 `ProcessExited` | `MIGRATION_MATRIX:28` | **是（缺口修复）** |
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
| 语言设置与本地化口径 | 全硬编码中文 | **部分**：所有文案已走 `Zentwik.Localization`（`2d9351d`/`eae2b31` 持续补齐三语键）；`SupportedLanguages` 仅开 `zh-CN` | **界面先不处理切换 ≠ 只做简体中文；文案必须走 Localization** | **是（后续开放三语切换）** |
| 主题 / 强调色 / 缩放 / 托盘菜单 | `SettingsViewModel` + `BehaviorViewModel` | **刻意不做**：WinForms 毛坯不做主题/缩放；托盘仅「显示/退出」 | WinForms 毛坯口径（`A-01`、`A-14`） | **否（主题缩放以后参考；托盘方案菜单为后续增强）** |

- **设置页功能完善建议清单**：① **[缺口修复]** 在设置页补齐 `MonitorIntervalMs` / `SensorIntervalMs` 控件并打通 `PersistSettingsAsync` 全字段同步；② **[新功能]** 开放 `LocalizationCatalog` 三语（`zh-CN`/`zh-TW`/`en-US`）运行时切换；③ **[设计稿以后参考]** 主题/强调色/UI 缩放与托盘右键方案快速切换菜单。

- **第六部分计数闭合**：覆盖 WinForms 全部 **7** 个页面（监控、调校、进程、电源、场景、日志、设置），共识别页面级功能缺口 **11** 项、刻意不做/设计稿以后参考 **7** 项、净新增超旧版能力 **5** 项。

---

## 一页速览（当前状态总览）

1. **核心底座（`Core`/`Agent`/`Platform`/`Cli`）已成型**：LocalSystem 服务、4B IPC 管道、三方案独立模型、`StateLedger`、Toolhelp 无害采样与 16+ 命令 CLI 均已落地，`eae2b31` 已补齐 `process.apply`、D-02/D-15、SCM `1066` Flag 与 Intel ±2mV 容差对齐。
2. **AMD 9955HX（Zen 5）能力定案**：CO 逐核 `0x06` / 全核 `0x07`、FMax `0x6E/0x70`（抬频钳回 4450）、功耗墙 FAST/SLOW 已真机闭环；Curve Shaper `0xA6` 与 OC 定频受 BIOS/APCB 门控（`0xFD`/`0xE6`）**本机永久阻塞**。
3. **过时结论已纠偏**：`89d4f3e` 已修复 Win32 `1359` 错误码为 `0xFD 前置条件未满足`，`eae2b31` 已把 CS 提示改本地化 BIOS 口径；`KNOWN_LIMITS.md` 等旧文档口径待同步刷新。
4. **Intel 通道边界**：仅编译 + `FakeIntelTuningProvider` 验证，无真机，能力表维持 `unavailable`。
5. **WinForms 7 页现状**：调校页 CCD 网格/CS 置灰/FMax 探测与进程页单次下发已落地，仍存监控页缺温功、电源页 `power.scheme.activate` 待核、日志页缺过滤导出、设置页缺采样间隔、场景页漏 `ProcessExited`/总闸等缺口。
6. **高优验证收口**：重装服务并重启 Windows 实测 SCM `1066` 恢复、安排合盖唤醒与真实重启核对、完成调校页 C1 目视检查。
