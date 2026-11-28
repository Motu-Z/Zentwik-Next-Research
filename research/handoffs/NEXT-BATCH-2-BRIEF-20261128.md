# 下一批待办实施预研简报（第二批：A/B/C/D 四项）

> **基线**：产品 `Motu-Z/Zentwik` `feat/gui-protocol` @ `61d5e6e586cbc060d97bab34285e8dfda0cc86ff`（本地静态源码基线 `100e9c0`，并已核对 `40c049a` / `61d5e6e`）；旧项目 `Motu-Z/Zentwik` `main` @ `727462601911609e6dacbe3cb8f144246829087a`；研究正本 `Motu-Z/Zentwik-Next-Research` `main` @ `1abbf20`（`AI_WORK_RULES.md:73-74`、`research/audit/20261128/D.md`、`LEGACY-NONSCENE-DESIGN-ANALYSIS-20261128.md`）。  
> **性质**：只读静态源码预研，不改产品代码、不跑构建、不替用户裁决，不重复上批 A/B/C（`power.scheme.activate` / 表单 FMax+Intel / 单实例）。所有结论标 `observed` / `derived` / `unknown`，无证据标 `[未找到]`。

---

## 四项对照总表

| 编号 | 待办项 | 现状与断点 | 最小改动点数 | 核心坑点 | 验证级别 |
|---|---|---|---|---:|---|
| **A** | 进程页「单次下发」op | 已有 `process.list`（`Protocol.cs:64`）与 `AffinityScheduler`/`PlanCoordinator`；缺单次下发 op 与 UI 按钮 | **7 处**（`Contracts`/`AgentSession`/`Cli`/`Desktop`/`Localization`） | 单次下发属即时用户接管（`OwnerKind.User`），勿伪造临时 `SchedulingPlan`；PID 复用需带 `StartTicks` 校验 | 静态审计（可 fake 单测，Win32 写入需真机） |
| **B** | 掩码库（旧有新无） | 旧版有 `MaskStore`/`MaskManagerViewModel`/`SaveMaskPayload`；新版全仓无命中 | **7 处**（`Domain`/`Core`/`Contracts`/`AgentSession`/`Desktop`/`Localization`） | 新版「先功能后外观」下仅需存储+引用+WinForms 毛坯勾选框，勿做 WPF 复杂绘制；`>64` 逻辑核不得静默截断 | 静态审计（纯逻辑可 fake 单测，拓扑加载需真机） |
| **C** | D-15 失败重试退避 + D-02 互斥清理 | D-02 新版仅写 CPU Sets 前检外部窄亲和性，切换不自动清另一侧；D-15 无退避，每 2s 无限重试 | **4 处**（`PlanCoordinator`/`SchedulingWatcher`/`AffinityScheduler`/`Tests`） | `AI_WORK_RULES.md:73-74` 红线：切换类型先清另一侧；2s 起翻倍、5 次封顶 60s；回读不符记 `-2`、读不到不判失败 | 静态审计（退避与互斥逻辑可 100% fake 单测，受保护进程需真机） |
| **D** | 服务恢复 Flag（1066） | `ServiceInstaller.cs:24` 只有 `level=2`，`:533-551` 设 `5s/15s/60s`；`WindowsServiceHost.cs:125` 已报 `1066`，缺 `level=4` | **2 处**（`ServiceInstaller.cs` 常量结构 + `ApplyRecoveryActions`） | 文档明示**需重启系统才生效**；重装/刷新服务属破坏性本机变更，**施工前必须用户单独批准** | 静态源码审计 + 本机重启后 SCM 真机验证 |

---

## A. 进程页「单次下发」op（第二批）

### 1) 旧/新实现参照（`observed`）
- **旧版实现（两条路分离）**：
  - **即时单次下发**：`Zentwik.UI/ViewModels/ProcessViewModel.cs:1128-1167`（`ApplyProcessSnapshot` 复用进程行）、`:1275-1317`（`ApplyBatchToSelected` 修改选中项并触发 `AutoApply()`）。旧版通过 `save-scheduling-rule` 写入 `schedules.json` 并唤醒 `ProcessWatcher` 立即应用。
  - **存成规则/方案**：`Zentwik.UI/ViewModels/ProcessViewModel.cs:1465-1525`（`SaveRulesToPlanAsync` 把规则列表整份写入 `PlanService` 调度方案，不立即下发或按方案应用）。
  - **核心差异**：单次下发针对**具体运行中的 PID**（或进程名当前实例）即时生效，不污染用户的 `SchedulingPlan` 定义；存成规则则持久落盘并由后台守护持续维持。
- **新版现状**：
  - `Protocol.cs:64`（`40c049a` 新增）仅提供只读 `process.list`，无 `process.apply` / `process.set` / `process.clear`；`MainForm.cs:664-692` 进程页仅有 `_refreshProcessButton` 与 `_processGrid`。
  - 平台层 `AffinityScheduler.cs:158-330`（`IProcessScheduler` + `IProcessCpuSetScheduler`）已完整支持写 Affinity Mask、6 档优先级（含 `40c049a` 补齐的 `EcoQoS` 对称读写）与 CPU Sets；`StateLedger.cs:7,94-150` 已支持 `OwnerKind.User` 标记用户手动接管。

### 2) 最小改动点（共 7 处，逐跳链路）
1. **协议常量（`src/Zentwik.Contracts/Protocol.cs:64` 附近）**：新增 `Ops.ProcessApply = "process.apply"`（可选附带 `Clear` 标志用于解绑恢复系统默认）。
2. **DTO 与序列化（`src/Zentwik.Contracts/Dtos.cs`、`ZentwikJson.cs`）**：新增 `ProcessApplyRequest(int ProcessId, long ProcessStartTicks, string? CpuMask, string? Priority, string? CpuSets, bool Clear = false)` 与 `ProcessApplyResultDto(int ProcessId, string? ActualMask, string? ActualPriority, string? ActualCpuSets, bool Success, string? Error)`。
3. **客户端连接（`src/Zentwik.Contracts/AgentConnection.cs`）**：新增 `ApplyProcessAsync(ProcessApplyRequest request, CancellationToken ct = default)`。
4. **服务端分派与账本协调（`src/Zentwik.Agent/AgentSession.cs`、`src/Zentwik.Core/Plans/PlanCoordinator.cs`）**：
   - 建议**直接下发并记入 `StateLedger`（`OwnerKind.User`, `Restorable = false`）**，而不是构造临时 `SchedulingPlan`（避免污染 `StateDocument.Plans` 列表及触发 `SchedulingPlan` 生命周期）。
   - 写前校验 `ProcessStartTicks` 防 PID 复用；写后调用 `AffinityScheduler.TryRead` / `TryReadCpuSets` 回读；`OwnerKind.User` 确保后续后台 `SchedulingWatcher` 不会强行覆盖用户的手动单次调整（符合 `AI_WORK_RULES.md:83` 不变量 5）。
5. **CLI 子命令（`src/Zentwik.Cli/Commands.cs`）**：在 `process` 命令组增加 `set` / `apply` 子命令（`--pid`、`--mask`、`--priority`、`--cpusets`、`--clear`）。
6. **Desktop VM 与 UI（`src/Zentwik.Desktop/ViewModels/MainViewModel.cs`、`MainForm.cs:664-692`）**：在进程页底部 `buttons` 增加原生控件（优先级 `ComboBox`、掩码/CPU Sets `TextBox`、「应用到选中进程」`Button`、「清除绑定」`Button`），成功后刷新 `process.list`。
7. **三语键（`src/Zentwik.Localization/Resources/strings.*.json`）**：补充 `process.apply`、`process.clear`、`process.mask_input` 等键，禁止硬编码。

### 3) 坑（`observed` / `derived`）
- **不要建临时 `SchedulingPlan`**：临时方案会进入持久化 `state.json` 并参与方案列表展示与场景引用，违背「单次即时调整」语义，也与 `AI_WORK_RULES.md:83` 的「用户接管 (`OwnerKind.User`)」模型冲突。
- **PID 复用竞态**：UI 列表刷新后到用户点「应用」之间进程可能已退出或 PID 被复用，请求必须携带 `process.list` 返回的 `StartTicks` 并在 Agent 侧比对。
- **受保护进程权限边界**：Agent 运行在 `LocalSystem`（Session 0），对普通进程可写，但对反作弊/PPL 进程仍会返回 Win32 错误 5，需原样透传错误信息给 UI。

### 4) 验证级别
- **静态源码审计**；`AgentSession` / `PlanCoordinator`（`OwnerKind.User` 写入与不被场景覆盖）可 100% **fake 单测**；实际 `SetPriorityClass` / `SetProcessAffinityMask` / `SetProcessDefaultCpuSets` 需 **Windows 真机**验证。

### 5) 未找到项
- `[未找到]`：新版 `Protocol.cs` 与 `AgentSession.cs` 中当前不存在任何进程写入类 `op` 或 `ProcessApplyRequest` DTO。

---

## B. 掩码库（旧版有，新版无）

### 1) 旧/新实现参照（`observed`）
- **旧版实现**：
  - 数据与存储：`Zentwik.Core/Helpers/MaskStore.cs:23-120` 定义 `CustomMask(Id, Name, Mask: CoreMask 128 位, Type: MaskType CpuSets/AffinityMask, Preset: bool)`，持久化于 `masks.json`，限制用户自建上限 `MaxCount = 10`（不含硬件自动生成的预置核心组 `:116-118`）。
  - 边界转换：`Zentwik.Core/Services/MaskBinding.cs:12-23` 统一在转换点拒绝 `HasHighBits`（`>64` 逻辑处理器），禁止静默截断。
  - 协议与 UI：`Zentwik.Core/Ipc/SaveMaskPayload.cs:16-33` 约定空 `Id` 为新建、非空必须命中已有；`Zentwik.UI/ViewModels/MaskManagerViewModel.cs:13-220` 提供新建/编辑/删除/重命名、全选/仅物理核/反选/清空、按 CCD/Core/Thread 树状勾选。
- **新版现状**：
  - `StateDocument.cs`、`Plans.cs` 仅支持在 `SchedulingRule` 中直接手写十六进制 `CpuMask` 或范围串 `CpuSets`（`CpuSetSpec`），全仓搜索 `MaskLibrary` / `MaskManager` / `SavedMask` 均无命中。

### 2) 最小改动点（共 7 处）
- **是否属「先功能后外观」范围（判断依据，不裁决）**：
  - **支持纳入的依据**：掩码复用与拓扑勾选是进程调度（`SchedulingPlan` + 单次下发）的核心输入基础设施，解决「用户必须手算十六进制掩码（如 `0x5555`）才能绑物理核」的功能可用性障碍（`LEGACY-VS-NEXT-AUDIT` 列为 P2）；只要使用 WinForms 原生 `CheckedListBox` / `DataGridView` + `FlowLayoutPanel` 即可落地，不违背「毛坯 UI」红线。
  - **可延后的依据**：后端 `CpuSetSpec`（如 `"0-7"`）已具备可读性，若当前优先补齐 P0/P1 缺口，掩码库可作为增强项排在单次下发与 D-02/D-15 之后。
- **若实施的最小改动点（7 处）**：
  1. `src/Zentwik.Domain/Plans.cs`（或新建 `Masks.cs`）：新增 `SavedMask(Id, Name, CpuMask?, CpuSets?, BindType)`。
  2. `src/Zentwik.Domain/Persistence/StateDocument.cs`：新增 `List<SavedMask> Masks` 持久化字段。
  3. `src/Zentwik.Contracts/Protocol.cs` + `Dtos.cs` + `AgentConnection.cs`：新增 `mask.list` / `mask.save` / `mask.delete` 三个 op 与 `SavedMaskDto`。
  4. `src/Zentwik.Agent/AgentSession.cs`：实现掩码 CRUD（沿用旧版 `SaveMaskPayload` 语义：空 `Id` 新建，非空必须命中，删前检查是否被 `SchedulingPlan` 引用或提示）。
  5. `src/Zentwik.Cli/Commands.cs`：新增 `mask list/save/delete` 子命令（可选）。
  6. `src/Zentwik.Desktop/MainForm.cs` + `MainViewModel.cs`：在进程页或方案创建区提供已保存掩码下拉复用，并用 WinForms 原生 `CheckedListBox` / `CheckBox` 组做轻量逻辑核勾选弹窗（含「全选 / 仅物理核 / 清空」按钮）。
  7. `src/Zentwik.Localization/Resources/strings.*.json`：新增 `mask.*` 三语键。

### 3) 坑（`observed` / `derived`）
- **禁超 64 位静默截断（`AI_WORK_RULES.md:72`）**：`AffinityMask` 分支若掩码包含位 `>= 64` 或多处理器组，必须显式拒绝并报错（同 `MaskBinding.cs:14-22`），不得静默截断为低 64 位。
- **禁做复杂自绘拓扑图**：WinForms 端必须用原生 `CheckBox` / `CheckedListBox` / `DataGridView`，不可复刻旧版 WPF `CoreGridPanel` 自定义渲染。
- **删除已引用掩码**：若 `SchedulingPlan` 按 `MaskId` 引用，删掩码会断链；建议 `SchedulingPlan` 在保存/应用时保留展开后的 `CpuMask`/`CpuSets` 值（或删前拦截）。

### 4) 验证级别
- **静态源码审计**；`SavedMask` CRUD、上限校验、`>64` 位拒绝可 **fake 单测**；WinForms 勾选弹窗需 **Windows 桌面实测**。

### 5) 未找到项
- `[未找到]`：新版 `Motu-Z/Zentwik`（`61d5e6e`）全仓无 `MaskLibrary`、`MaskManager`、`SavedMask` 任何代码或协议定义。

---

## C. D-15 失败重试退避 + D-02 亲和性/CPU Sets 互斥清理

### 1) 旧/新实现参照（`observed`）
- **正本红线（`project/AI_WORK_RULES.md:73-74`）**：
  - `:73`：`CPU Sets 是软约束、亲和性是硬约束，二者叠加取交集；切换类型先清另一侧。`
  - `:74`：`失败重试：2 秒起翻倍、5 次为限、上限 60 秒；写后回读不一致记 -2，读不到不判失败。`
- **D-02 旧版实现 vs 新版现状**：
  - 旧版 `ProcessWatcher.cs:760-799`：`BindCpuSets` 写前检查 `_affinityPids` 并调用 `_cpuSets.ClearAffinityMask` 放回系统掩码；`BindAffinity` 写前调用 `_cpuSets.ClearDefaultCpuSets` 清掉默认 CPU Sets。`CpuSetScheduler.cs:743-749` 在写 CPU Sets 前还检查外部进程设置的窄硬亲和性，命中返回 `ErrorForeignAffinity (-3)`。
  - 新版 `AffinityScheduler.cs:297-313` **仅**在写 CPU Sets 前检查外部窄亲和性（`HasNarrowAffinity`）并跳过报错，但在同一进程从 `CpuMask` 切到 `CpuSets`（或反过来从 `CpuSets` 切到 `CpuMask`、以及共存规则）时，**不会主动清除另一侧已有的限制**；`PlanCoordinator.cs:630-720,1385-1488` 也未在写一侧前先清另一侧。
- **D-15 旧版实现 vs 新版现状**：
  - 旧版 `ScheduleRetryLedger.cs:19-105`：按 PID 记 `Attempts` 与 `DueTick`，`baseDelayMs = 2000`，`DelayOf(attempts) = min(2000 << min(attempts-1, 5), 60_000)`，上限 `maxAttempts = 5`（超过 5 次后 `Due()` 不再返回，直到进程退出或 PID 复用清理）。
  - 旧版 `CpuSetScheduler.cs:773-774` 与 `ProcessWatcher.cs:454-456`：写后回读不一致记 `ErrorReadbackMismatch (-2)`；回读时进程退出/权限不足读不到（`!Readable`）不判为漂移失败。
  - 新版 `SchedulingWatcher.cs:37,81-85` 每 2 秒调一次 `PlanCoordinator.EnforceSchedulingAsync`，而 `PlanCoordinator.cs:630-720` 对失败目标直接调用 `_ledger.Fail(...)`（`Status = Failed`），下一轮（2s 后）`PrepareEnforceField` 见其不是 `Applied` 便立即无退避无限重试，导致对受保护进程每 2 秒打一次错误日志。

### 2) 最小改动点（共 4 处，逐跳链路）
1. **新增调度失败退避账本（`src/Zentwik.Core/Plans/` 新增 `SchedulingRetryLedger.cs` 或内嵌于 `PlanCoordinator`）**：
   - 按 `(Target, ProcessStartTicks)`（或 `Pid` + 实例校验）记录 `Attempts` 与 `NextDueUtc`（注入 `TimeProvider` 便于单测）。
   - 退避公式严格对齐 `AI_WORK_RULES.md:74`：`2s → 4s → 8s → 16s → 32s`（封顶 `60s`），`MaxAttempts = 5`；达到 5 次后停止自动重试，直到规则变更（`NotifyConfigChanged`）/方案重应用/PID 退出或复用时清理。
2. **接入 `PlanCoordinator.EnforceSchedulingAsync`（`src/Zentwik.Core/Plans/PlanCoordinator.cs:620-722`）**：
   - 在执行 `TryApply` / `TryApplyCpuSets` 前查询退避账本：未到 `NextDueUtc` 或已达 5 次上限则跳过本轮下发。
   - 写入成功则从退避账本移除；写入失败则 `Bump` 计数并计算下次到期时间。
   - **修正回读不到语义**：核对 `:636,661,700` 与 `ApplyTarget`，确保「写后读不到」走 `MarkUnknown`（不判失败、不触发惩罚性退避或按红线不判失败），仅「写入报错」或「回读值 ≠ 期望值（`-2`）」计入失败退避。
3. **补齐 D-02 互斥清理（`src/Zentwik.Core/Plans/PlanCoordinator.cs:630-720,1385-1488` + `src/Zentwik.Platform/Windows/AffinityScheduler.cs`）**：
   - `IProcessCpuSetScheduler` / `AffinityScheduler` 补齐显式清除方法（`TryClearAffinityMask(pid)` 写回系统掩码、`TryApplyCpuSets(pid, null/empty)` 清空默认 CPU Sets——后者 `:315-316` 已支持传空数组清零）。
   - 在 `PlanCoordinator` 写 `CpuMask` 前先清该 PID 的 `CpuSets`（并更新/释放 `cpuSetsTarget` 账本）；写 `CpuSets` 前若当前存在本方写入的 `CpuMask`（或规则已切为仅 `CpuSets`），先清 `AffinityMask` 再写 `CpuSets`（若为外部程序设的窄亲和性且非本方所有，保留 `:303-306` 的跳过保护，不强行覆盖外部限制）。
4. **单测锁定（`tests/Zentwik.Core.Tests/`）**：
   - 使用 `FakeTimeProvider` + `FakeHardware` 测试 `2s/4s/8s/16s/32s` 与 `60s` 封顶、第 6 次不再重试、进程退出/规则变更清账本、以及 `CpuMask ↔ CpuSets` 切换先清另一侧。

### 3) 坑（`observed` / `derived`）
- **与 `SchedulingWatcher` 2s/20s 自适应循环的交互（`SchedulingWatcher.cs:16,37`）**：当存在未达上限的退避项时，`EnforceSchedulingAsync` 仍会随 `2s` 周期被触发，但跳过未到期的 PID；当所有失败 PID 都超过 5 次上限或仅有已稳定项时，不得阻碍 `SchedulingWatcher` 正常状态判断。
- **外部窄亲和性 vs 本方旧亲和性**：D-02 清理只能自动清除**本方曾写入或规则从 Affinity 切换为 CpuSets** 的旧亲和性；若进程是被第三方工具/反作弊设为窄亲和性，应维持 `HasNarrowAffinity` 跳过并明确报错。
- **切换规则同时写 Mask 与 CpuSets**：若一条 `SchedulingRule` 同时填了 `CpuMask` 与 `CpuSets`，必须按 `AI_WORK_RULES.md:73` 定义明确优先级（如以硬约束或最新选择为准，不可两侧互相反复擦除导致每 2s 震荡）。

### 4) 验证级别
- **静态源码审计**；退避序列（`2s..60s`、5 次上限）、`TimeProvider` 推进、切换类型先清另一侧调用顺序、`-2` vs `Unknown` 分类均可 **100% fake 单测**；受保护进程错误码 5 退避与真实 `SetProcessAffinityMask`/`SetProcessDefaultCpuSets` 互斥效果需 **Windows 真机**验证。

### 5) 未找到项
- `[未找到]`：新版 `Zentwik.Core` 与 `Zentwik.Platform` 中当前无任何退避重试账本类，也无在 `ApplyScheduling`/`EnforceSchedulingAsync` 中切换类型先清另一侧的调用。

---

## D. 服务恢复 Flag（`SERVICE_CONFIG_FAILURE_ACTIONS_FLAG` / 1066）

### 1) 旧/新实现参照（`observed`）
- **旧版参照**：旧版无 Windows Service（每用户提权 Worker），无 SCM 配置代码。
- **新版现状**：
  - `src/Zentwik.Agent/Service/WindowsServiceHost.cs:125`：当服务非正常/服务特定错误退出时调用 `ReportState(StateStopped, 0, exitCode: 1066)`（即 `ERROR_SERVICE_SPECIFIC_ERROR`，`ServiceSpecificExitCode` 非 0）。
  - `src/Zentwik.Agent/Service/ServiceInstaller.cs:24`：仅定义了 `private const uint ServiceConfigFailureActions = 2;`（`SERVICE_CONFIG_FAILURE_ACTIONS`），`:522-560` `ApplyRecoveryActions(nint service)` 通过 `ChangeServiceConfig2W(service, 2, buffer)` 设置了 3 次重启动作（`5s / 15s / 60s`，`ResetPeriod = 86400`），但**完全未调用 `level = 4`（`SERVICE_CONFIG_FAILURE_ACTIONS_FLAG`）**。
  - **Win32 平台约束（`observed` 自 `research/audit/20261128/LEGACY-VS-NEXT-AUDIT-20261128.md:53` 与 Win32 SCM 规范）**：SCM 默认仅在服务进程崩溃（非 0 退出且未向 SCM 报告 `SERVICE_STOPPED`）时触发 `FailureActions`；当服务主动调用 `ReportState(StateStopped, ..., exitCode: 1066)` 停机时，**必须**将 `SERVICE_CONFIG_FAILURE_ACTIONS_FLAG`（`dwInfoLevel = 4`）的 `fFailureActionsOnNonCrashFailures` 设为 `TRUE (1)`，SCM 才会在非崩溃错误退出（如 `1066`）时按 `5s/15s/60s` 自动拉起。

### 2) 最小改动点（共 2 处，均在 `src/Zentwik.Agent/Service/ServiceInstaller.cs`）
1. **常量与结构体（`src/Zentwik.Agent/Service/ServiceInstaller.cs:24,45` 附近）**：
   - 新增常量：`private const uint ServiceConfigFailureActionsFlag = 4;`。
   - 新增 P/Invoke 结构体：
     ```csharp
     [StructLayout(LayoutKind.Sequential)]
     internal struct ServiceFailureActionsFlag
     {
         [MarshalAs(UnmanagedType.Bool)]
         public bool FailureActionsOnNonCrashFailures;
     }
     ```
     （注意：`BOOL` 在 Win32 C ABI 中为 **4 字节 `int`**，`[MarshalAs(UnmanagedType.Bool)] bool` 或直接 `public int FailureActionsOnNonCrashFailures;` 设为 `1` 最稳妥，NativeAOT 下零歧义）。
2. **调用 `ChangeServiceConfig2W(..., 4, ...)`（`src/Zentwik.Agent/Service/ServiceInstaller.cs:551-560` 末尾）**：
   - 在 `ApplyRecoveryActions(nint service)` 成功设置 `ServiceConfigFailureActions (level=2)` 后，分配 4 字节非托管内存写入 `FailureActionsOnNonCrashFailures = 1`（`Marshal.SizeOf<ServiceFailureActionsFlag>()`），调用 `ChangeServiceConfig2W(service, ServiceConfigFailureActionsFlag, flagBuffer)`，失败时输出 `Marshal.GetLastWin32Error()` 错误日志（不静默吞错）。
   - **重要**：服务安装与刷新均经过 `ServiceInstaller.Install` / `ConfigureRecovery` 调用 `ApplyRecoveryActions`，**不需要**新增 IPC op 或 CLI 参数（除非现有 `install` 逻辑已覆盖）。

### 3) 坑（`observed` / `derived`）
- **⚠️ 重启系统才生效（文档明示）**：根据 Windows SCM 机制与项目文档记录，修改 `SERVICE_CONFIG_FAILURE_ACTIONS_FLAG` 后，**不会对当前正在运行或未重启系统的本机立即生效**，必须**重启 Windows 系统**后 SCM 才按新 Flag 执行非崩溃恢复。
- **⚠️ 重装/刷新服务必须用户单独批准**：在开发机或用户真机上执行 `Zentwik.Agent` 服务重装/卸载/刷新会中断后台守护进程并修改系统 SCM 注册表配置，**施工提示词与后续执行阶段必须明确要求用户单独批准后方可运行服务重装命令**。
- **结构体大小与 `SERVICE_ALL_ACCESS` 权限**：`ChangeServiceConfig2W(level=4)` 需要服务句柄具备 `SERVICE_CHANGE_CONFIG`（当前 `ServiceInstaller.cs:13` 使用 `ServiceAllAccess = 0xF01FF` 已包含）；结构体内 `BOOL` 必须占满 **4 字节**（切忌用 C# `byte` 1 字节的 `bool` 默认布局导致 `ERROR_INVALID_PARAMETER (87)`）。

### 4) 验证级别
- **静态源码审计**：当前仅可核对常量 `4`、`BOOL` 4 字节对齐与 `ChangeServiceConfig2W` 调用位置。
- **Windows 编译 + 管理员会话静态核验**：安装/刷新后可通过 `sc qfailureflag <ServiceName>` 静态查询确认 `FAILURE_ACTIONS_ON_NONCRASH_FAILURES: TRUE`。
- **真机闭环验证边界**：必须经过**管理员重装服务（需用户单独批准） + 系统重启**后，再让服务以 `1066` 退出，才能实测 SCM 自动重启是否生效；**重启前本机行为不会改变**。

### 5) 未找到项
- `[未找到]`：`ServiceInstaller.cs` 中当前无 `ServiceConfigFailureActionsFlag` 常量、无 `ServiceFailureActionsFlag` 结构体、也无 `level = 4` 的测试桩（`ServiceInstaller` 直接调 Win32 `advapi32.dll` P/Invoke，未抽象接口）。

---

## Deepseek 实施时需特别注意的 5 条

1. **项 A 单次下发走 `OwnerKind.User`，严禁塞进 `SchedulingPlan`**：单次下发是用户即时接管行为，应直接调 `AffinityScheduler` 写入并将 `(Target, StartTicks, Owner=User, Restorable=false)` 记入 `StateLedger`，从而天然阻止后台 `SchedulingWatcher` 反向覆盖；绝不要创建临时 `SchedulingPlan`。
2. **项 B 掩码库严守「WinForms 毛坯 + 禁截断」两条底线**：若本批纳入掩码库，UI 只能使用原生 `CheckBox` / `CheckedListBox` / `DataGridView` 控件与三语资源，且所有 `>64` 位掩码落到 `AffinityMask` 分支时必须显式拒绝报错（`AI_WORK_RULES.md:72`），不得静默截断。
3. **项 C 严格对齐 `AI_WORK_RULES.md:73-74` 的精确数值与状态语义**：退避序列必须是 `2s` 起翻倍、封顶 `60s`、`5` 次上限（超过不再自动重试直到规则/实例变化）；写后回读不一致记 `-2` 失败，读不到记 `Unknown` 不判失败；`CpuMask ↔ CpuSets` 切换时只清**本方切换前留下的另一侧**，外部程序设的窄亲和性仍走跳过报错。
4. **项 D 的 `SERVICE_CONFIG_FAILURE_ACTIONS_FLAG` 结构体必须是 4 字节 `BOOL`，且重装服务需用户单独批准**：P/Invoke 结构体须显式使用 `[MarshalAs(UnmanagedType.Bool)]` 或 `int`（`= 1`）；修改代码后必须向用户单独申请批准再执行服务刷新/重装，且向用户明确告知「需重启 Windows 后 `1066` 自动恢复才生效」。
5. **所有四项的纯逻辑分支均须补齐确定性单测**：`OwnerKind.User` 接管保护（项 A）、`SavedMask` CRUD 与 `>64` 位拒绝（项 B）、`FakeTimeProvider` 驱动的 `2s~60s` 5 次退避与 D-02 互斥清理顺序（项 C）均可完全离线单测，不得仅停留在代码编译通过。

---

## 计数闭合核对

| 统计项 | 数值 | 明细 |
|---|---:|---|
| 覆盖待办项 | **4 项** | A (进程单次下发 op)、B (掩码库)、C (D-15 退避 + D-02 互斥清理)、D (服务恢复 Flag 1066) |
| 最小改动点总计 | **20 处** | A：**7 处**；B：**7 处**；C：**4 处**；D：**2 处** |
| 未找到项标注 | **4 处 `[未找到]`** | A(无 `process.apply` op/DTO)、B(新版无 `MaskLibrary`/`MaskManager`/`SavedMask`)、C(新版无退避账本与切换清另一侧调用)、D(无 `level=4` Flag 结构/调用与测试桩) |
