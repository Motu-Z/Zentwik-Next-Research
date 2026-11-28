# Curve Shaper / 全核 CO / CO 逐核网格 独立复核报告

> **基线**：产品 `Motu-Z/Zentwik` `feat/gui-protocol` @ `89ff27069c64d75d9f8795f6c6b48f1f2793948`（含 `bc79917`、`1262668`、`4984791`、`71fcc44`、`89ff270`）；研究 `Motu-Z/Zentwik-Next-Research` `main` @ `59045f1`。  
> **性质**：纯只读静态源码复核，不改产品代码、不跑构建、不替用户裁决，不重复已修复/已判定项（CO→CS 反向释放 `89ff270`、CS 网格无 Reset/回填、回退先于写入的已知取舍）。所有结论区分 `observed` / `derived` / `unknown`，缺项写 `[未找到]`。

---

## 五项复核结论总表

| 序号 | 复核项 | 结论 | 严重度 | 核心发现摘要（文件:行） |
|---|---|---|---|---|
| **1** | **CS 账本三链路对称性** | **遗漏 + 需修正** | **高** | `IsResumeTarget`/`ReapplyTarget`/`RestoreTarget` 已接 `cs.tier.*`；但 **`ReadTarget` 完全漏掉 `cs.tier.*`**（`bc79917` 未改 `ReadTarget`），且 `ApplyCurveShaper` `previous==desired` 分支未判 `AcquireOutcome` 直接 `Commit` |
| **2** | **CS 解包 / 编码一手核对** | **需修正（严重编码错）** | **高** | `0x84` 解包（`AmdSmuTuningProvider.cs:406-412`）与 `SMUDebugTool/SettingsForm.cs:502-503` 一致；但 **`0xA6` 写入（`:442`）传 `[tier, low, medium, high]` 4 个参数是错的**——`ZenStates-Core` `SetCurveShaperMargin.cs:15-20` 实为将 4 值**位打包进单个 `args[0]`** 且带 `(1u<<7)` 使能位 |
| **3** | **`0x07` 快速路径边界** | **需修正** | **中** | 4 条件（`4984791` `PlanCoordinator.cs:1315-1320`）成立，但 `ApplyAllCoreCo`（`:2144-2206`）**未检查 `AcquireOutcome`**（可越权覆盖 `OwnerKind.User`/高优先级场景），且 `0x07` 后 `0xD5` 读不到时只记 `cpu.co.all` 不落 `cpu.co.<core>` 账本导致无法回退 |
| **4** | **CO 逐核网格** | **需修正（小边界）** | **低** | 按 `ICpuCcdTopologyProvider` 动态分组、不写死核数、`DefaultOffset` vs `Cores` 拆分均成立；仅 `BuildPlanFromForm` 在 `!_planCoreTouched` 且 FMax/Intel 全空时不再拦截空 `CpuTuningPlan`（`71fcc44` `MainViewModel.cs:1770-1785`） |
| **5** | **验证级别与三语键** | **需修正（注释不实）** | **中** | 测试与提交均诚实标 `Fake`/模拟，三语 14 键全对称；但 `AmdSmuTuningProvider.cs:440-441` 注释误把错误的 `[tier, low, medium, high]` 写成「按 ZenStates 约定」且未标「未确认」 |

---

## 逐项复核证据（`observed` / `derived` / `unknown`）

### 1. CS 账本三链路对称性
- **已接分支（`observed`）**：
  - `IsResumeTarget`（`bc79917` `PlanCoordinator.cs:359`）：已包含 `target.StartsWith("cs.tier.", StringComparison.Ordinal)`。
  - `ReapplyTarget`（`:390-401`）：调用 `TryParseCurveShaperTarget` → `csProvider.TryWriteCurveShaperTier(...)`，成功返回 `(desired, null)`。
  - `RestoreTarget`（`:2578-2593`）：解析 `entry.PreviousValue` 三元组 → `csProvider.TryWriteCurveShaperTier`，因 `TryWriteCurveShaperTier` 内部已做 `0x84` 回读比对，返回 `(entry.PreviousValue, null)`。
  - `HasHeldEntries` / `ReleaseTargets`（`:2200-2223`）：走 `StateLedger.IsHeld(entry)`（仅 `OwnerKind.Scene or OwnerKind.Plan` 且 `Applied or Unknown`），`OwnerKind.User` 不会被误回退。
  - `MarkReverted` vs `MarkRevertedUnverified`：`ReleaseTargets`（`:2213-2220`）用 `MarkReverted`（合理，因为 `RestoreTarget` 内部已做 `0x84` 回读校验，并非 TDC/EDC 无回读）。
- **漏掉的分支与越权漏洞（`observed`，严重度：高）**：
  1. **`ReadTarget` 遗漏 `cs.tier.*`**：核对 `bc79917` 对 `PlanCoordinator.cs` 的全部改动，`ReadTarget`（`100e9c0` `:1719-1760`）**未添加 `cs.tier.*` 读取分支**。后果：`RecoverAsync`（`:255`）与 `ReconcileAfterResumeAsync`（`:412`）调用 `ReadTarget` 会直接返回 `null`，无法在重启/唤醒后核对当前 Curve Shaper 实际值。
  2. **`ApplyCurveShaper` 跳过 `AcquireOutcome` 判定的 `Commit`**：`bc79917` `PlanCoordinator.cs:2168-2174` 当 `previous == desired` 时直接调 `_ledger.Acquire(...)` 后紧跟 `_ledger.Commit(target, desired)`，**未检查 `AcquireOutcome`**。若该 `cs.tier.<n>` 已被 `OwnerKind.User` 接管或被高优先级场景持有，会直接覆盖账本所有权。

### 2. CS 解包 / 编码一手核对（`0x84` & `0xA6`）
- **`0x84` 解包核对（`observed`：一致）**：
  - 产品 `AmdSmuTuningProvider.cs:406-412`（`bc79917`）：发 `0x84` 传 5 个 `0`，对 `result[tier]` 按 `(byte)((result[tier] >> (8 * (band + 1))) & 0xFF)` → `unchecked((sbyte)raw)` 解出 `low [15:8]` / `med [23:16]` / `high [31:24]`。
  - 一手上游 `SMUDebugTool/SettingsForm.cs:502-503`：`int shift = 8 * (band + 1); ConvertMarginToInt(csValues[tier] >> shift & 0xFF)`。**逐行一致**。
- **`0xA6` 编码核对（`observed`：存在严重编码错误，严重度：高）**：
  - 产品 `AmdSmuTuningProvider.cs:442`（`bc79917`）：`TrySend(_commands.SetCurveShaper, [tier, low, medium, high], new long[MaxArgs], out error)`，将 4 个整数分别放入 `args[0..3]`。
  - 一手上游 `ZenStates-Core-AOT` `SetCurveShaperMargin.cs:15-20,28-36` & `Zen4Settings.cs:41`：
    ```csharp
    result.args[0] =
        ((uint)EncodeMargin(marginHigh) << 24) |
        ((uint)EncodeMargin(marginMedium) << 16) |
        ((uint)EncodeMargin(marginLow) << 8) |
        (1u << 7) |
        ((uint)frequencyTier & 0x7Fu);
    ```
    其中 `EncodeMargin` 钳制到 `[-50, +30]` 并转为 `(byte)(sbyte)margin`。
  - **独立证据级别判断**：`0xA6` 的位打包格式已由 `ZenStates-Core` 与 `SMUDebugTool` 两处上游源码逐行实证（作为工具源码事实为 `Verified`，作为 AMD 硬件协议为 `Inferred`）。当前产品把 4 个值拆成 `args[0..3]` **不是「未确认」，而是已确定与上游源码不符**：在真机上会把 `args[0]` 写成 `tier`（缺少 `1<<7` 标志位且低/中/高温全 0），必然被固件拒绝或写错全 0 导致回读失败。

### 3. `0x07` 快速路径边界（`4984791`）
- **4 条件覆盖（`observed`：成立）**：`PlanCoordinator.cs:1315-1320` 检查 `plan.DefaultOffset is { } def && plan.CcdOffsets is not { Count: > 0 } && plan.Cores.Count == 0 && resolved.All(item => item.Source != CoValueSource.AutoOverride)`，对应 `AllCoreCoTests.cs` 5 例覆盖充分。
- **边界缺陷（`observed`，严重度：中）**：
  1. **`ApplyAllCoreCo` 无视 `AcquireOutcome` 越权写硬件**：`PlanCoordinator.cs:2154,2189-2191` 先对全核硬件下发 `0x07(offset)`，再逐核调 `_ledger.Acquire(...)` 且**不判 `DeniedUserOwned` / `DeniedLowerPriority`** 就直接 `Commit`/`Fail`。若任意核正被 `OwnerKind.User` 接管或被更高优先级场景持有，快速路径会强行覆盖该核硬件与账本（而逐核 `0x06` 路径的 `ApplyTarget` 会先 `Acquire` 再写入，拒绝对 `User` 核下发）。
  2. **`0x07` 后 `0xD5` 全核读失败时账本无记录**：`PlanCoordinator.cs:2166-2177` 当 `TryReadOffsets` 失败时，仅返回一条 `TargetOutcome("cpu.co.all", ..., LedgerStatus.Unknown)`，**未为各 `cpu.co.<core>` 写入 `Unknown` 账本条目**。一旦 `0x07` 已改写硬件而后续 `0xD5` 失败，`HasHeldEntries` 为 `false`，`plans.revert` 无法回退。
  3. **缺少 L2 边界防线**：`ApplyAllCoreCo` 未像逐核分支（`:1050`）那样再次校验 `CurveOptimizerBounds.IsWithinL2(offset)`（依赖 `ValidatePlan` 拦截，手改 `state.json` 时无兜底）。

### 4. CO 逐核网格（`71fcc44`）
- **核心设计正确性（`observed`：成立）**：
  - `AgentSession.cs:818-830` 通过 `ICpuCcdTopologyProvider.TryGetCoreCcd` 填充 `CoreOffsetDto.Ccd`；`MainForm.cs:1410-1452` 按 `row.Ccd ?? -1` 动态分组生成 `NumericUpDown`，不写死核数，核号缺口与 CCD 重排（`OrderBy(group.Key)` / `OrderBy(r.Core)`）均安全。
  - `MainViewModel.cs:1794-1804` 全核一致记 `DefaultOffset`（触发 `0x07`），有差异逐核列 `Cores`（触发 `0x06`），未动过网格（`!_planCoreTouched`）不携带 CO。
- **轻微边界问题（`observed`，严重度：低）**：
  - `MainViewModel.cs:1770-1785` 当 `!_planCoreTouched` 且 `NewPlanFMax` / `NewPlanIntelVoltage` 均为空时，`BuildPlanFromForm` **不再抛校验异常**，会构造一个全部字段为空的 `CpuTuningPlan` 发往服务端（`AgentSession.ValidatePlan` 是否拦截 `[未找到]`；`71fcc44` 已将原 `error.plan.co_required` 删掉改为 `error.plan.no_cores`）。

### 5. 验证级别表述与三语键核查
- **验证级别（`observed`：合规）**：`CurveShaperApplyTests.cs`（6 例）、`AllCoreCoTests.cs`（5 例）、`PlanFormTests.cs`（14 例）均基于 `FakeCpuTuningProvider`，明确标注模拟；未将未执行的真机测试写成已验证。
- **三语键（`observed`：齐全）**：`1262668` 的 10 个 CS 键与 `71fcc44` 的 4 个 CO 键在 `strings.zh-CN.json`、`strings.zh-TW.json`、`strings.en-US.json` 中 100% 对称。
- **`"0xA6 参数序未确认"` 标注（`observed`：不实，严重度：中）**：`AmdSmuTuningProvider.cs:440-441` 注释直接断言「`参数序按 ZenStates 的 SetCurveShaperMargin(tier, low, medium, high) 约定`」且未标注未确认；而实际 `ZenStates-Core` 源码为单参数位打包，该注释具有误导性。

---

## 风险清单（含已知取舍严重度评估）

| 编号 | 风险描述 | 严重度 | 类别 |
|---|---|---|---|
| **R-1** | `AmdSmuTuningProvider.TryWriteCurveShaperTier`（`bc79917` `:442`）将 `0xA6` 拆成 4 个独立参数 `[tier, low, medium, high]`，与 `ZenStates-Core` 单 `uint` 位打包源码不符，真机写入必失败或写错 | **高** | 实现错误（项 2） |
| **R-2** | `PlanCoordinator.ReadTarget` 遗漏 `cs.tier.*` 分支，导致 `RecoverAsync` / `ReconcileAfterResumeAsync` 无法在重启/唤醒后读回 Curve Shaper 实际值 | **高** | 链路遗漏（项 1） |
| **R-3** | `ApplyAllCoreCo`（`4984791` `:2154,2189`）与 `ApplyCurveShaper`（`bc79917` `:2168`）未检查 `AcquireOutcome`，可越权覆盖 `OwnerKind.User` 接管或高优先级场景持有的目标 | **中** | 账本所有权漏洞（项 1/3） |
| **R-4** | `ApplyAllCoreCo` 写 `0x07` 后若 `0xD5` 回读失败（`:2166-2177`），仅报 `cpu.co.all` 而不写入 `cpu.co.<core>` `Unknown` 账本，导致 `plans.revert` 无法回退已写入的硬件状态 | **中** | 状态丢失风险（项 3） |
| **R-5** | **已知取舍（不当 bug 修复）**：CO/CS 互斥回退发生在写入前，若新侧全部写入失败不会自动补回刚才释放的对侧配置（`89ff270` / `bc79917`） | **中** | 已知取舍（用户已确认） |
| **R-6** | `AmdSmuTuningProvider.cs:440-441` 错误注释声称 `0xA6` 传 4 参为 ZenStates 约定且未标「未确认」 | **中** | 文档/注释误导（项 5） |
| **R-7** | `MainViewModel.BuildPlanFromForm`（`71fcc44` `:1770-1785`）在未动 CO 网格且 FMax/Intel 全空时可构造空 `CpuTuningPlan` | **低** | 表单空守卫缺失（项 4） |

---

## 计数闭合核对

| 核对维度 | 计数 | 明细 |
|---|---:|---|
| **复核范围覆盖** | **5 / 5 项** | 1(CS 账本三链路对称性)、2(CS 解包/编码一手核对)、3(`0x07` 快速路径边界)、4(CO 逐核网格)、5(验证级别与三语键) |
| **五项结论分布** | **5 项** | 遗漏+需修正 **1**（高）、需修正 **3**（高 1 / 中 1 / 低 1）、需修正注释 **1**（中） |
| **高风险条目数** | **2 项** | **R-1**（`0xA6` 4 参 vs 单 `uint` 位打包）、**R-2**（`ReadTarget` 遗漏 `cs.tier.*`） |
| **总风险条目数** | **7 项** | 高 **2 项** + 中 **4 项**（含已知取舍 R-5）+ 低 **1 项** |
| **未找到项标注** | **1 处 `[未找到]`** | `AgentSession.ValidatePlan` 对全空 `CpuTuningPlan` 是否有兜底拒绝未在 `bc79917`/`71fcc44` 补丁中见及（`[未找到]`） |
