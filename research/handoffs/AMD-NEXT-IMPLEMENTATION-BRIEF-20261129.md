# AMD 纯读两项 + 全核 CO 合并实施预研简报

> **基线**：产品 `Motu-Z/Zentwik` `feat/gui-protocol` @ `eb9de0a`（本地源码基线 `100e9c0` + `73ac3c1` + `eb9de0a` FMax 探测框架模式）；研究 `Motu-Z/Zentwik-Next-Research` `main` @ `9e32b4b`（`AMD-IMPLEMENTATION-BRIEF-20261128.md`、`CPU-CAPABILITY-GAP-ANALYSIS-20261128.md`、`AI_WORK_RULES.md`）。  
> **目标机**：AMD Ryzen 9 9955HX，Family `1Ah` Model `44`，Fire Range（**Zen 5，非 Zen 4**），SMU `0x04621A00`，16C / 32T。  
> **性质**：纯只读预研，不改产品代码、不跑构建、不替用户裁决。所有结论标 `observed` / `derived` / `unknown`，缺项写 `[未找到]`。

---

## 三项对照总表

| 序号 | 能力项 | 性质 / 风险 | 核心机制与复用基线 | 最小改动点数 | 权限与验证边界 |
|---|---|---|---|---:|---|
| **1** | **Curve Shaper `0x84` 只读探测** | **纯只读 / 零写入风险** | RSMU `0x84` 读 `5×uint` 解 15 个 `sbyte`（5 频段 × 3 温段）；复用 `eb9de0a` FMax 探测的缓存/CLI/桌面 `PlaceholderText` 模式 | **7 处** | **需管理员会话**（PawnIO SDDL 仅 SY/BA）；只读探测无硬件改动 |
| **2** | **`MSR 0xC001029A` 每核功耗** | **纯只读 / 零写入风险** | 直接嵌入 `AmdSensorSource.cs:180-227` 既有绑核循环，不改采样频率；沿用 `AmdSensorDecoder` `2^-ESU` 焦耳公式 | **5 处** | **需管理员/服务会话**；先验证 `AMDFamily17.bin` 白名单是否放行 `0xC001029A` |
| **3** | **全核 CO `0x07` 写入** | **硬件写入 / 需单独批准** | 高 16 位 `0` + 低 16 位补码（`0x07`）；先全核 `0x07` 再单核 `0x06` 微调，账本仍按 `cpu.co.<core>` 记并逐核 `0xD5` 回读 | **6 处** | **写入测试须用户单独批准**；须写 `-5` 越过基线阈值、回读 16 核再写 `0` 复原 |

---

## 1. Curve Shaper `0x84` 只读探测（AMD B 第一步）

### 1.1 探测方案核对与框架复用（`observed` / `derived`）
- **原方案仍完全适用**：`AMD-IMPLEMENTATION-BRIEF-20261128.md` §B 提出的 `ioctl_send_smu_command(0x84, [0..0])` 纯只读探测在 `eb9de0a` 上零冲突。
- **直接复用 `eb9de0a` FMax 探测模式，不重造**：
  - 缓存与状态：在 `AmdSmuTuningProvider` 内沿用 FMax 探测的会话内只读缓存结构，不将探测结果混入持久化调校方案。
  - CLI 模式：沿用 `73ac3c1` / `eb9de0a` 新增的 `zentwik fmax probe` 命令风格（`Cli/Commands.cs`、`Cli/Help.cs`），新增 `zentwik cs probe`（或 `curve-shaper probe`），unsupported 时打印原因而非静默成功。
  - 桌面模式：复用 `eb9de0a` 引入的 `PlaceholderText` 展示探针只读结果（WinForms 原生控件，不新增复杂矩阵表格）。
- **无官方阈值约束**：5 频段（`min, low, medium, high, max`）与 3 温段（`low, medium, high`）无官方 MHz / °C 阈值定义（`Inferred / Unverified`），探测输出仅展示档位名与有符号整数。

### 1.2 停止判据与 `5×uint` 解码校验（`observed`）
- **错误码停止判据**（对照 `AmdSmuTuningProvider.cs:1078-1085`）：
  - **Win32 `87`（`ERROR_INVALID_PARAMETER`，模块转述 SMU `0xFE UnknownCmd`）**：固件未实现 `0x84`，**立即停止**，标 `NotSupported`。
  - **Win32 `1359`（`ERROR_INTERNAL_ERROR` / 模块转述 SMU `0xFD Prereq`）**：前置条件不满足或邮箱不可达，**立即停止**，标 `Rejected / Prereq`。
  - **Win32 `31`（`ERROR_GEN_FAILURE`，模块转述 SMU `0xFF Failed`）**：命令执行失败，**立即停止**，标 `ProbeFailed`。
- **成功解码校验**（对照 `SMUDebugTool/SettingsForm.cs:484-507`、`Zen4Settings.cs:42`）：
  - 命令返回 `STATUS_SUCCESS` 且 `out[0..4]` 共 5 个 `uint`（对应 `frequencyTier` 0..4，第 6 个 `out[5]` 忽略）。
  - 对每个 `tier ∈ [0..4]`，分别解出 3 个温段 `band ∈ [0..2]`：`rawByte = (byte)((out[tier] >> (8 * (band + 1))) & 0xFF)` → `sbyte value = unchecked((sbyte)rawByte)`（即 `band=0(low T)` 在 `[15:8]`、`band=1(med T)` 在 `[23:16]`、`band=2(high T)` 在 `[31:24]`）。
  - **校验条件**：全部 15 个 `sbyte` 均落在 `[-50, +30]`（`SetCurveShaperMargin.cs:28-36` 工具钳制区间；出厂未调校通常全为 `0`），即判定只读通道可用。

### 1.3 最小改动点（共 7 处，逐跳链路）
1. **平台接口与驱动调用（`Abstractions.cs`、`AmdSmuTuningProvider.cs`）**：新增 `MessageGetCurveShaperMargin = 0x84`，仅对 Family `0x19/0x1A`（RSMU）开放 `TryProbeCurveShaper(out CurveShaperProbeResult result, out string? error)`（带会话缓存 + `Global\Access_PCI` 锁）。
2. **协议与 DTO（`Contracts/Protocol.cs`、`Dtos.cs`、`ZentwikJson.cs`、`AgentConnection.cs`）**：新增 `Ops.CurveShaperProbe`（只读 op）与 `CurveShaperProbeDto(bool Supported, string? Detail, int[]? Values15)`。
3. **服务端分派（`Agent/AgentSession.cs`）**：分派 `Ops.CurveShaperProbe`，只读返回探测结果，不写 `StateLedger`。
4. **CLI（`Cli/Commands.cs`、`Cli/Help.cs`）**：新增 `zentwik cs probe`，输出 5×3 矩阵或 unsupported 原因。
5. **Desktop（`MainViewModel.cs`、`MainForm.cs`）**：复用 `eb9de0a` `PlaceholderText` 模式展示探测结果摘要与「探测」按钮。
6. **三语键（`strings.*.json`）**：补充 `cs.probe`、`cs.unsupported` 等键。
7. **离线单测（`Zentwik.Platform.Tests`）**：锁定 `5×uint` → 15 `sbyte` 解包（含负补码如 `-15 = 0xF1`）、`[-50, +30]` 边界与 `87/1359/31` 三态停止映射。

### 1.4 管理员会话与风险边界
- **管理员会话必需**：PawnIO INF SDDL 为 `D:P(A;;GA;;;SY)(A;;GA;;;BA)`（`ENGINEERING_NOTES.md:45`），非提权进程打开设备被拒；必须在**管理员会话或 `LocalSystem` 服务**下探测。
- **零写入风险**：`0x84` 为纯 Get 命令，不改写任何寄存器或固件状态。

---

## 2. `MSR 0xC001029A` 每核功耗遥测（AMD C）

### 2.1 直接复用 `AmdSensorSource.cs:180-227` 绑核循环（`observed`）
- **无需改采样频率、无需新增线程切换**：`AmdSensorSource.cs:180-235` 的 `SampleClocks()` 已对 `_clockTargets`（按 `AmdCoreMap` 去重后的物理核，SMT 兄弟仅读主线程 `:150-174`）执行：
  1. 环外临时提升 `SetThreadPriority(Highest)`（`:195`）并在 `finally` 还原（`:230-233`）；
  2. 环内逐核 `SetThreadAffinityMask(thread, _clockTargets[index].Mask)`（`:203`）；
  3. 读 `MsrMperf` (`0xC00000E7`) 与 `MsrAperf` (`0xC00000E8`)（`:214`）。
- **直接加读方式**：在 `:214` 同一核亲和性窗口内顺带调用 `TryReadMsr(MsrCoreEnergyStat, out var coreEnergy, out _)`（`0xC001029A`）。若 `0xC001029A` 返回 Win32 `87`（不在 `AMDFamily17.bin` 白名单），仅置 `_corePowerUnsupported = true` 停用每核功耗，**绝不中断**既有的 APERF/MPERF 逐核频率采集。

### 2.2 单位链与微焦坑（`observed`）
- **单位链**：
  1. 初始化时从 `MSR 0xC0010299`（`MSR_PWR_UNIT`）读 `ESU = (powerUnit >> 8) & 0x1F`（`AmdSensorDecoder.cs:24`；9955HX 实测 `ESU = 16`，即 `2^-16 ≈ 15.2588 µJ/LSB`）。
  2. 两次采样求无符号 32 位回绕差：`delta = unchecked((uint)current - (uint)previous)`（`AmdSensorDecoder.cs:27`）。
  3. 换算功率：`watts = (delta * Math.Pow(0.5, exponent)) / elapsed.TotalSeconds`（`AmdSensorDecoder.cs:30-39`）。
- **⚠️ 微焦 `1e6` 坑（`amd-power-limit.md:192`、`AmdSensorDecoder.cs:29`）**：`2^-ESU` 得到的直接是**焦耳（J）**而非微焦（µJ）！历史上曾误按微焦再除以 `1e6` 或反向放大导致读数偏差 `10^6` 倍（`331 kW` 级），必须直接调用 `AmdSensorDecoder.EnergyToWatts`，禁止手写新公式。

### 2.3 最小改动点（共 5 处）
1. **传感器采集（`AmdSensorSource.cs:17-22,180-274,496`）**：新增 `MsrCoreEnergyStat = 0xC001029A`，扩展 `ClockCounter`（或独立 `uint?[]`）记录上拍每核能量并算 `Watts`；首帧无基线时不报伪值（同 `:100-103`）。
2. **领域与 DTO（`Abstractions.cs`、`Contracts/Dtos.cs`、`AgentSession.cs:684-688`）**：`CpuCoreClock` / `TelemetryCoreClockDto` 新增 `double? PowerWatts`（可空，白名单不支持时为 `null`）。
3. **CLI（`Cli/Commands.cs`）**：`zentwik monitor` 逐核输出追加 `W` 列（`null` 时显示 `-`）。
4. **Desktop 毛坯表格（`MainForm.cs`、`MainViewModel.cs`、`strings.*.json`）**：在监控页原生 `DataGridView` 增加每核功耗列（或摘要文本），三语加 `monitor.core_power` 键，不做折线/自绘。
5. **离线单测（`Zentwik.Platform.Tests`）**：复用 `AmdSensorDecoderTests` 验证 `0xC001029A` 32 位回绕差分与 `ESU=16` 下 `EnergyToWatts` 精度（及 `elapsed <= 0` 保护）。

### 2.4 验证级别
- **静态审计 + 离线单测**：解码与回绕公式。
- **管理员/服务只读探测**：9955HX 上确认 `AMDFamily17.bin` 是否放行 `0xC001029A`（零写入风险；未查到 `.p` 源码白名单前标 `unknown`）。

---

## 3. 全核 CO `0x07` 写入（AMD A，写入项）

### 3.1 编码与 `0xD5` 逐核回读（`observed`）
- **编码规则（`SetPsmMarginAllCores.cs:89-95`、`Zen4Settings.cs:37`）**：
  - RSMU 命令号：`0x07`（`SetAllDldoPsmMargin`，Zen 4/5 桌面与 Fire Range/Dragon Range 适用）。
  - 参数编码：`args[0] = unchecked((uint)offset) & 0xFFFFu`——**高 16 位必须为 `0`（不带核掩码），低 16 位为有符号 16 位补码**（例如 `-5` → `0x0000_FFFB`）。
- **回读判据**：RSMU **无**「全核读」命令，必须调用现有 `TryReadOffsets` 遍历全部物理核发 `0xD5` 回读，逐核确认 `actual == offset`（无容差，CO 为整数 step 必须精确相等）。

### 3.2 与 `DefaultOffset` 展开逐核的共存/互斥策略 & 账本语义（`observed` / `derived`）
- **现状（`PlanCoordinator.cs:1000-1075`）**：当前无论是否只有 `DefaultOffset`，`CurveOptimizerConfig.Resolve` 一律展开到所有物理核并循环下发 `0x06`，账本按 `cpu.co.<core>`（`core = 0..N-1`）逐核记入。
- **共存执行顺序（先全核再单核）**：
  1. 当 `plan.DefaultOffset is { } def` 且平台支持 `0x07`（RSMU 家族）时，**先发一次 `0x07(def)`** 设定全核基线；
  2. 若 `plan.CcdOffsets` 或 `plan.Cores` 存在非 `def` 的覆盖项（或 `AutoOverride` 需保留原值），再对这些差异核按既有 `0x06` 逐核覆盖写入（`AutoOverride` 核注意：若先写了 `0x07(def)` 会把原本期望保持的核改掉，因此**仅当无 `AutoOverride` 核时才走 `0x07` 快速路径**，或记录前值后跳过）。
  3. **账本不分裂**：仍统一按 `cpu.co.<core>` 记每个物理核的 `PreviousValue` / `DesiredValue` / `ActualValue`（由 `0xD5` 回读填实），使 `RevertPlanAsync` 与单核覆盖保持 100% 兼容，不引入新的 `cpu.co.all` 冲突目标。

### 3.3 最小改动点（共 6 处）
1. `AmdSmuTuningProvider.cs:1139-1158`：`CoCommands` 增加 `SetAllMargin`（`0x19` `0x61/0x74/0x78` 与 `0x1A` 填 `0x07`，其余 `0x00`）。
2. `Abstractions.cs`：`IAmdAllCoreCoProvider`（可选能力接口）提供 `TryWriteAllCoreOffset(int offset, out string? error)`。
3. `PlanCoordinator.cs:1000-1075`：无 `AutoOverride` 且有 `DefaultOffset` 时先走 `0x07`，再用 `0xD5` 逐核回读填 `cpu.co.<core>` 账本，若有 CCD/单核差异再补发 `0x06`。
4. `Cli/Commands.cs`：可选增加 `--all-core-co` 探针命令或沿用 `plans apply`。
5. `AgentSession.cs`：保持 `[-50, +30]` L2 校验不变。
6. `Zentwik.Platform.Tests` / `Core.Tests`：锁定 `0x07` 高 16 位为 0 编码、无 `AutoOverride` 才触发 `0x07` 路径、以及 `0xD5` 逐核回读比对。

### 3.4 真机验证步骤与批准边界（`AI_WORK_RULES.md:10,112,122`）
- **⚠️ 必须先获用户单独批准**：`0x07` 属于硬件写入，严禁未经批准直接向 9955HX 下发。
- **验证步骤（越过基线阈值原则）**：
  1. 写前先 `0xD5` 读取 16 核当前基线（假设全 `0`）。
  2. 发送 `0x07(-5)`（**越过基线阈值**，不可写与基线相同的 `0`）。
  3. 遍历 16 核发 `0xD5` 回读，必须全部返回 `-5`。
  4. 发送 `0x07(0)`（或写回步骤 1 读到的原始基线）并再次 `0xD5` 回读 16 核确认完全复原，确保不改变用户已调好的硬件状态。

---

## 4. 三项的共同坑

1. **单位与编码先给出处，严禁混用**：`0x84` 解出的是无量纲 `sbyte`（`[-50, +30]`，无 MHz/°C 阈值）；`0xC001029A` 经 `2^-ESU` 得到的是**焦耳**（不是微焦）；`0x07` 是无量纲 `step`（高 16 位清零，低 16 位补码，不是 mV）。
2. **无回读不得写「已生效」**：若 `0x84` 返回 `87/1359/31` 或 `0xC001029A` 被白名单拒绝，必须停在 `NotSupported` / `null`；`0x07` 写入后若任意核 `0xD5` 回读不等于期望值，必须标 `Failed`/`Diverged`，绝不能凭 `IOCTL` 成功写 `Applied`。
3. **UI 严格保持 WinForms 毛坯 + 三语同步**：仅使用原生控件与 `PlaceholderText`，所有新标签/列头同步更新 `strings.zh-CN.json` / `strings.zh-TW.json` / `strings.en-US.json`。
4. **写入用户机器必须单独批准**：`0x84` 与 `0xC001029A` 可在管理员会话先行只读探测；`0x07` 写入必须获用户单独批准并完整复原基线。

---

## Deepseek 需注意的 5 条

1. **先只读后写入，切勿把 `0x84` / `0xC001029A` 的探测失败当程序崩溃**：`87/1359/31`（SMU `0xFE/0xFD/0xFF`）和 `AMDFamily17.bin` 拒绝 `0xC001029A` 都是正常的平台能力边界，命中即优雅降级，不可影响 CO/FMax 或封装功耗主链路。
2. **直接复用 `eb9de0a` 的 FMax 探测架构与 `AmdSensorSource.cs:180-227` 绑核循环**：`0x84` 复用 FMax 探测的缓存/CLI/`PlaceholderText` 模式；`0xC001029A` 嵌入现有 APERF/MPERF 循环且不改 `SensorIntervalMs`。
3. **警惕 `AmdSensorDecoder` 焦耳单位与 `AutoOverride` 竞态**：每核功耗直接调 `AmdSensorDecoder.EnergyToWatts`；全核 `0x07` 仅在方案不含 `AutoOverride` 核时启用，防止把保留核刷成 `DefaultOffset`。
4. **`0x07` 写入编码高 16 位必须为 0，且回读仍靠 `0xD5` 逐核**：不要把掩码塞进 `0x07` 高位，也不要因为 `0x07` 返回 `SMU_OK` 就省掉 16 核 `0xD5` 回读。
5. **严禁未经批准跑 `0x07` 真机写入，且不碰老版 `D:\Program Files\Zentwik`**：严格遵守 `AI_WORK_RULES.md:10,122`，所有真机验证前读基线、越阈值写入、完成后写回原值复核。

---

## 计数闭合核对

| 核对维度 | 计数 | 明细 |
|---|---:|---|
| **覆盖能力项** | **3 项** | 1 (`0x84` 只读探测)、2 (`0xC001029A` 每核功耗)、3 (`0x07` 全核 CO 写入) |
| **最小改动点总计** | **18 处** | 项 1：**7 处**；项 2：**5 处**；项 3：**6 处** |
| **未找到项标注** | **3 处 `[未找到]`** | 1(CS 官方 MHz/°C 阈值)、2(`AMDFamily17.p` 白名单源码)、3(独立全核 CO 读取命令) |
