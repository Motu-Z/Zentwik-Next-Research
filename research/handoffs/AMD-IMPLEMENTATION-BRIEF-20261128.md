# AMD CPU 调校「未实现 / 部分」功能实施预研简报（A/B/C/D/E 五项）

> **基线**：产品 `Motu-Z/Zentwik` `feat/gui-protocol` @ `73ac3c16f5abb300db6ffb1accac3735f136073e`；研究 `Motu-Z/Zentwik-Next-Research` `main` @ `b4e5282`（`CPU-CAPABILITY-GAP-ANALYSIS-20261128.md`、`amd-curve-optimizer.md`、`amd-smu.md`、`amd-power-limit.md`、`implementation-references.md`、`ENGINEERING_NOTES.md`）。  
> **目标机硬件**：AMD Ryzen 9 9955HX，Family `1Ah` Model `44`，Fire Range（**Zen 5，非 Zen 4**），SMU `0x04621A00`，16C / 32T，PM 表 `0x00621202`。  
> **性质**：纯只读静态源码预研（Intel `1a0ed0c` 姊妹篇），不改产品代码、不跑构建、不替用户裁决。所有结论标 `observed` / `derived` / `unknown`，无证据写 `[未找到]`。

---

## 五项对照总表

| 编号 | 能力项 | 报告分级 | 现状与核心约束 | 新版最小改动点数 | 本机验证级别 |
|---|---|---|---|---:|---|
| **A** | **全核 CO（`0x07` / MP1 `0x36`）** | **可落地** | 上游 `SetAllDldoPsmMargin = 0x07`（RSMU）/ `0x36`（MP1）；当前产品用 `DefaultOffset` 展开逐核循环 `0x06` | **6 处** | 只读探测无独立读命令；写入 `0x07` + 逐核 `0xD5` 回读须**用户单独批准** |
| **B** | **Curve Shaper（`0xA6` / `0x84`）** | **需先探测** | Zen 5 `5×3=15` 点；`Zen4Settings.cs` 继承到 `Zen5Settings.cs`，`Set=0xA6` / `Get=0x84`（RSMU）；5 频段/3 温段无官方阈值 | **先只读 `0x84` 探测（1 处）**；若通过再扩 **6 处** | **先只读 `0x84` 探测**（需管理员会话）；`0xA6` 写入须**用户单独批准** |
| **C** | **每核功耗遥测（`0xC001029A`）** | **需先探测** | `AmdSensorSource.cs` 已用 `AMDFamily17.bin` 读封装功耗 `0xC001029B` 与 APERF/MPERF 逐核频；缺 `0xC001029A` 白名单验证 | **4 处**（若白名单放行） | **只读 MSR 探测**（管理员会话即可，零写入风险） |
| **D** | **APOB 原生读取** | **维持回退** | 当前 `AmdCoreMapResolver.cs:11-34` 走 `CPUID 0x8000001E + L3`；PawnIO 无物理内存读能力且未装 `inpoutx64` | **0 处（维持回退，不投入）** | 维持现状，不投入 |
| **E** | **STAPM 写入（`0x4F` MP1）** | **本机不可落地** | `RyzenSMU.p` `ioctl_send_smu_command` 硬编码只发 RSMU，**无 MP1 发送导出函数** | **0 处（本机不可落地）** | 不可达，不给假方案 |

---

## A. 全核 CO（RSMU `0x07` / MP1 `0x36`）—— 可落地

### 1) 开源实现参照（`observed`）
- **`irusanov/ZenStates-Core`（`Zen4Settings.cs:37,87`、`Zen5Settings.cs:3`、`SetPsmMarginAllCores.cs:5-95`）**：
  - `Zen5Settings` 继承 `Zen4Settings`，RSMU `SMU_MSG_SetAllDldoPsmMargin = 0x07`、MP1 `SMU_MSG_SetAllDldoPsmMargin = 0x36`（区别于逐核 `0x06` / `0x35`）。
  - `ExecutePsmMargin(margin)`（`SetPsmMarginAllCores.cs:89-95`）：`args[0] = Utils.MakePsmMarginArg(margin)`（仅低 16 位放补码，高 16 位掩码为 0）。
- **`FlyGoat/RyzenAdj`（`lib/api.c:1405-1460`）**：
  - `set_coall` 对 `FAM_FIRERANGE` / `FAM_DRAGONRANGE` 调 `_do_adjust_psmu(0x7)`（`:1424-1427`），而 `set_coper` 调 `_do_adjust_psmu(0x6)`（`:1453-1456`）；移动 APU（Phoenix/HawkPoint/StrixPoint）走 MP1 `0x4C` / `0x4B`（`:1417-1423`）。
  - `_do_adjust_psmu`（`:439-452`）根据 SMU 响应码做三态分类（`OK` / `UnknownCmd` / `Rejected`）。
- **`irusanov/SMUDebugTool`（`SettingsForm.cs:638-674,807-810`）**：CO 输入框为 `±999`（软件输入，非固件边界），提供 `All +` / `Zero all` 辅助按钮。
- **与当前产品 `DefaultOffset` 展开逐核循环的语义差异（`observed` / `derived`）**：
  - 当前 `CurveOptimizerConfig` 将 `DefaultOffset` 展开到全部物理核逐个发 `0x06`；上游 `0x07` 是一条全核命令直接作用所有核心。两者在「所有核设同一偏移且后续不混用单核覆盖」时最终硬件状态等价，但**命令路径不同、写入原子性/耗时不同**（1 次 SMU 调用 vs 16 次）；且若后续需要「先全核 `0x07` 设底、再单核 `0x06` 微调」，或某型号固件对 `0x07` 与 `0x06` 权限不同，二者不可完全替代。

### 2) 新版最小改动点（共 6 处，逐跳链路）
1. **平台接口与实现（`Abstractions.cs`、`AmdSmuTuningProvider.cs:1139-1158`）**：`CoCommands` 增加 `SetAllMargin`（Zen 4/5 RSMU = `0x07`，Zen 2/3 MP1 按需）；`IAmdTuningProvider`（或扩展接口）新增 `TryWriteAllCoreOffset(int offset, out string? error)`，发送 `0x07` + 低 16 位补码（高 16 位为 0）。
2. **回读判据（`AmdSmuTuningProvider.cs:84-120`）**：无独立的「全核 Get」命令，**仍须通过逐核 `0xD5` 回读全部物理核**，逐核比对是否均等于请求 `offset`。
3. **协调与账本互斥（`PlanCoordinator.cs`）**：当 `CpuTuningPlan` 仅有 `DefaultOffset`（无 `CcdOffsets` 且无 `Cores`）时，优先走 `0x07` 一次写入，但账本仍按 `cpu.co.<core>` 逐核记录实际回读值（或新增互斥策略：全核写后如存在单核覆盖需按「先全核再单核」顺序执行）。
4. **CLI（`Cli/Commands.cs`）**：已有 `--default-co`，可零改或增加显式 `--all-core-co` 标记。
5. **Desktop UI（`MainForm.cs`、`MainViewModel.cs`）**：`NewPlanSpec` 的 `default=-15` 已能触发，无需新增控件（若需「一键归零」可加原生按钮）。
6. **单测（`Zentwik.Platform.Tests` / `Core.Tests`）**：锁定 `0x07` 参数编码（高 16 位为 0，低 16 位补码）与逐核 `0xD5` 回读比对。

### 3) 坑（`observed` / `derived`）
- **移动 APU 走 MP1 `0x4C`/`0x55`**：PawnIO `ioctl_send_smu_command` 仅发 RSMU，故 `0x07` 仅适用于 RSMU 家族（含本机 Zen 5 `9955HX` Fire Range）。
- **没有「全核读」命令**：回读仍必须遍历全部物理核发 `0xD5`。

### 4) 验证级别
- **只读**：逐核 `0xD5` 基线读取（现有已通）。
- **写入（需用户单独批准）**：在本机 9955HX 管理员会话发 `0x07`（如 `-5`），逐核 `0xD5` 回读确认 16 核全部变为 `-5`，再写 `0`（或原值）回读复原。

### 5) 未找到项
- `[未找到]`：全仓无 `SetAllDldoPsmMargin` / `0x07` / `0x36` 常量与调用；无独立的「全核 CO 读取」SMU 命令。

---

## B. Curve Shaper（RSMU `0xA6` / `0x84`）—— 需先探测

### 1) 开源实现参照（`observed`）
- **`irusanov/ZenStates-Core`（`Zen4Settings.cs:41-42`、`SetCurveShaperMargin.cs:8-36`、`GetCurveShaperMargin.cs:3-15`）**：
  - 命令号：`SMU_MSG_SetCurveShaperMargin = 0xA6`（RSMU），`SMU_MSG_GetCurveShaperMargin = 0x84`（RSMU）。
  - 写入参数编码（`SetCurveShaperMargin.cs:15-20,28-36`）：
    ```csharp
    args[0] = ((uint)EncodeMargin(marginHigh) << 24) |
              ((uint)EncodeMargin(marginMedium) << 16) |
              ((uint)EncodeMargin(marginLow) << 8) |
              (1u << 7) |
              ((uint)frequencyTier & 0x7Fu);
    ```
    其中 `frequencyTier` 限 `0..4`；`EncodeMargin` 钳制到 **`[-50, +30]`** 并转为 `byte(sbyte)`。
  - 读取解码（`SMUDebugTool/SettingsForm.cs:352-356,484-507`）：
    - `CsTierNames = { "min", "low", "medium", "high", "max" }`（5 频段，对应 `args[0..4]`）；`CsBandNames = { "low", "medium", "high" }`（3 温段）。
    - `0x84` 返回的 `csValues[tier]` 中，`band=0(low T)` 在 `bits[15:8]`、`band=1(med T)` 在 `bits[23:16]`、`band=2(high T)` 在 `bits[31:24]`，均为有符号 8 位 `sbyte`。
- **5 频段 / 3 温段的实际物理阈值语义**：
  - 上游 `ZenStates-Core` 与 `SMUDebugTool` **均未定义**各频段对应的具体 MHz 区间与温段 °C 阈值；AMD 官方亦未公开固件协议定义。**明确标为 `Inferred / Unverified`（禁止替用户猜测或标注具体 MHz/°C 数字）**。

### 2) 先只读探测 `0x84` 的可执行方案（不写硬件）
1. **前置条件**：本机 9955HX（Family `1Ah` Model `44`），管理员会话，持 `Global\Access_PCI` 互斥锁，走现有 `PawnIoSession` (`RyzenSMU.bin`)。
2. **发送命令**：调用 `ioctl_send_smu_command(0x84, [0, 0, 0, 0, 0, 0])`（只读，不修改任何固件状态）。
3. **成功 / 停止判据**：
   - 若驱动返回 Win32 `87`（SMU `0xFE UnknownCmd`）或 `1359`（`0xFD Prereq`）或 `31`（`0xFF Failed`）→ **立即停止**，记录本机固件未开放 RSMU `0x84`，Curve Shaper 降级为「不支持」。
   - 若返回 `STATUS_SUCCESS` 且 `out[0..4]`（5 个 `uint`）可按 `sbyte` 解出 15 个落在 `[-50, +30]` 区间的值（出厂默认通常全 0）→ 判定「`0x84` 只读通道存在」，再由用户决定是否批准 `0xA6` 写入验证。

### 3) 若探测通过后的写入改动点（共 6 处，当前仅设计不施工）
1. `Domain/Plans.cs`：在 `CpuTuningPlan` 新增可选 `CurveShaperPoint[]? CurveShaper`（5×3 矩阵），并明确与 `CurveOptimizer` 的共存/互斥校验策略（参考 `UI_UX_DESIGN_SPEC.md:52`：UI 互斥切换，后端若并存需分别记 Target）。
2. `Platform/AmdSmuTuningProvider.cs`：新增 `TryReadCurveShaper` (`0x84`) 与 `TryWriteCurveShaper` (`0xA6`，逐频段写后立即 `0x84` 回读全 5×3 比对)。
3. `Core/Plans/PlanCoordinator.cs`：新增 `cpu.cs.<tier>.<band>`（或按 tier 5 个 Target）账本条目与 `Revert`。
4. `Contracts/Dtos.cs` & `AgentSession.cs`：新增字段与 `[-50, +30]` 校验。
5. `Cli/Commands.cs` & `Desktop`：CLI 参数与 WinForms 原生 `DataGridView`（5 行 × 3 列毛坯表格）。
6. `Tests`：位打包/解包与 `[-50, +30]` 边界单测。

### 4) 坑（`observed` / `derived`）
- **不要拿 CS 的 `[-50, +30]` 去解释 CO**（`amd-curve-optimizer.md:75` 已纠偏）。
- **无物理阈值定义**：UI 只显示 `min/low/medium/high/max` 与 `low/medium/high`（或本地化标签），禁止编造 MHz / °C 数值。

### 5) 验证级别 & 未找到项
- **验证级别**：`0x84` 属纯只读探测（需管理员权限）；`0xA6` 写入及与 `0x06` CO 的真机叠加效果必须**用户单独批准**后实测。
- `[未找到]`：5 频段/3 温段的官方 MHz/°C 阈值；9955HX 对 `0x84`/`0xA6` 的真实响应码。

---

## C. 每核功耗遥测（`MSR 0xC001029A`）—— 需先探测

### 1) 开源与研究库参照（`observed`）
- **`amd-power-limit.md:174,194,222,235-245`**：
  - `MSR 0xC001029A`（`CORE_ENERGY_STAT`）与 `0xC00000E7/E8`（MPERF/APERF）同为**核内 MSR**；不绑核时读数跨核乱跳（5 位数到 42 亿），必须像 `AmdSensorSource.cs:180-225` 那样按 `AmdCoreMap` 物理核去重绑核，且全核满载下需临时 `SetThreadPriority(Highest)` 避免调度等片（`:241`）。
  - 单位同封装功耗 `0xC0010299` 的 `ESU[12:8]`（`2^-ESU` **焦耳**，本机 `ESU=16 → 15.3 µJ`），按无符号 32 位差分 ÷ 经过秒数 = **瓦（W）**（`:185,192,210`）。
- **模块白名单**：产品当前使用 `AMDFamily17.bin`（来自 LHM，`amd-power-limit.md:174`）。本地未附带 `AMDFamily17.bin` 源码（`.p`），`0xC001029A` 是否在白名单内**需先在 9955HX 只读实测 `ioctl_read_msr(0xC001029A)` 确认**（若返回 Win32 `87` 即不在白名单、不可达）。

### 2) 新版最小改动点（若探测放行，共 4 处）
1. `AmdSensorSource.cs:17-22,180-274`：新增 `MsrCoreEnergyStat = 0xC001029A`，在已有 `SampleClocks()` 的绑核循环内顺带读取 `0xC001029A`（避免额外 16 次线程切换），利用现有 `EnergyUnit` 计算每核瓦特。
2. `AmdSensorDecoder.cs`：复用已有能量回绕差分公式解码每核功耗。
3. `Contracts/Dtos.cs`（`TelemetryDto` / `TelemetryCoreClockDto` 扩展 `PowerWatts`）与 `TelemetryHub`。
4. `Cli/Commands.cs` & `Desktop/MainForm.cs`：CLI 输出与 Desktop 原生表格列展示。

### 3) 坑（`observed` / `derived`）
- **单位是焦耳不是微焦**（`amd-power-limit.md:192` 踩坑记录：误当微焦会放大 100 万倍）。
- **必须复用已有绑核循环**：独立再绑 16 次核会翻倍采样开销；必须与 APERF/MPERF 同一次绑核读出。

### 4) 验证级别 & 未找到项
- **验证级别**：`ioctl_read_msr(0xC001029A)` 属**纯只读探测**（零写入风险），在 9955HX 管理员/服务会话即可验证白名单与跨负载数值。
- `[未找到]`：本地参考包中无 `AMDFamily17.p` 源码，无法静态确认 `0xC001029A` 是否在白名单内。

---

## D. APOB 原生读取 —— 维持回退，不投入

### 1) 开源与产品参照（`observed`）
- **上游做法（`ZenStates-Core-AOT-master/Hardware/Apob/ApobCoreMap.cs`、`implementation-references.md:60-93,162`）**：上游通过 `inpoutx64` / `WinIO` 扫描物理内存（`0xA200000` / `0x9F00000` / `0x4000000`）读取 ABL 留下的 APOB_CCX 表。
- **当前产品与环境（`AmdCoreMapResolver.cs:11-34`、`amd-smu.md:64-65`）**：
  - `AmdCoreMapResolver.Resolve` 已实现「优先外部 APOB 原始表，缺失则回退 `AmdWindowsTopology`（`CPUID 0x8000001E` + `GetLogicalProcessorInformationEx(RelationCache)` L3 缓存域）」。
  - `amd-smu.md:65` 已核实：**PawnIO 官方模块集无物理内存读取能力**，且本机未安装（也不宜引入带安全风险的）`inpoutx64` / `WinIO`。

### 2) 最小改动点与结论
- **0 处改动 — 明确「维持 `CPUID + L3` 回退，不投入」**。本机 9955HX 已实测 L3 域能准确给出 2 个 CCD（`0x0000FFFF` / `0xFFFF0000` 各 8C/16T）。仅当未来遇到「异构 CCX / 屏蔽核导致 CPUID 序号与物理位置不一致」且有合规签名物理内存驱动时，再重启接入外部 APOB 表。

### 3) 坑 & 4) 验证级别 & 5) 未找到项
- **坑**：切勿引入未签名或被反作弊/安全软件封禁的 `inpoutx64`/`WinIO`。
- **验证级别**：现状已在 9955HX 实测通过（`amd-smu.md:64`）。
- `[未找到]`：PawnIO 官方模块集中无任何物理内存读取导出函数。

---

## E. STAPM 写入（`0x4F` MP1）—— 本机不可落地

### 1) 开源与研究库参照（`observed`）
- **上游命令（`amd-power-limit.md:17,29-38`、`RyzenAdj/lib/api.c:462-499`）**：STAPM 写入命令 `0x4F`（Zen 4/5）或 `0x31`（部分移动 APU）位于 **MP1 邮箱**，单位为 **mW**。
- **PawnIO `RyzenSMU.p` 能力边界（`ENGINEERING_NOTES.md:70-71`、`amd-power-limit.md:35-38`）**：
  - `ioctl_send_smu_command` 硬编码向 `k_addrinfo` 的 **RSMU** 寄存器组发命令；**`RyzenSMU.p` 未导出 `ioctl_send_mp1_smu_command`**。
  - 若把 MP1 命令号（`0x4F`）经 `ioctl_send_smu_command` 发送，等于打错邮箱（实测曾报 `0xFD`）。
  - 虽然 `RyzenSMU.p` 导出 `ioctl_read_smu_register` / `ioctl_write_smu_register`，但通过寄存器读写手搓 MP1 邮箱轮询协议尚属 `Unverified` 且缺少安全握手依据。

### 2) 结论与改动点
- **0 处改动 — 明确「本机当前通道不可达 / 不可落地」**，不提供假方案；继续维持 `TryReadCurrentPowerLimits` 从 PM 表 `[0]/[1]` 只读展示 STAPM（`amd-power-limit.md:17,134`）。

### 3) 坑 & 4) 验证级别 & 5) 未找到项
- **坑**：严禁把 MP1 `0x4F` 发往 RSMU `ioctl_send_smu_command`。
- **验证级别**：源码核验已确认导出缺失（`ENGINEERING_NOTES.md:70`）。
- `[未找到]`：`RyzenSMU.p` 无任何 MP1 邮箱发送导出函数。

---

## Deepseek 若实施时需特别注意的 5 条

1. **本机是 Zen 5（9955HX, Family `1Ah` Model `44`），不可按 Zen 4 假设固件接受**：Curve Shaper 必须先走只读 `0x84` 探测，若返回 `0xFE/0xFD/0xFF` 立即降级为不支持；任何 `0x07` / `0xA6` 硬件写入探测须获**用户单独批准**。
2. **严禁把 Curve Shaper 阈值或 CO 档位编造为物理数字**：CS 的 `min/low/medium/high/max` 频段与 `low/medium/high` 温段无官方 MHz/°C 定义（`Inferred/Unverified`）；CO 是无量纲 step，不得写成 mV。
3. **只读探测（`0x84`、`0xC001029A`）与写入操作（`0x07`、`0xA6`）权限/审批严格分层**：`0x84` 与 `0xC001029A` 仅读不改状态，可在管理员会话安全探测；`0x07`/`0xA6` 改变硬件状态，必须越过基线阈值写入并回读复原。
4. **复用 `AmdSensorSource` 现有绑核循环与焦耳单位**：`0xC001029A` 必须和 APERF/MPERF 在同一次 `SetThreadAffinity` + `SetThreadPriority(Highest)` 内读取，且能量单位是焦耳（`2^-ESU`），切勿按微焦放大。
5. **不造假通道**：APOB 无物理内存驱动（维持 CPUID+L3 回退）、STAPM `0x4F` 在 MP1（`RyzenSMU.bin` 无 MP1 发送导出，维持只读展示），两项均不得绕道未验证接口硬写。

---

## 计数闭合核对

| 核对维度 | 计数 | 明细 |
|---|---:|---|
| **覆盖能力项** | **5 项** | A (全核 CO)、B (Curve Shaper)、C (每核功耗 `0xC001029A`)、D (APOB 原生读取)、E (STAPM MP1 写入) |
| **新版最小改动点** | **7 处（即刻可落/仅计当前可实施）；若含 B 写入则为 17 处** | A：**6 处**；B：**1 处**只读 `0x84` 探测（若通过再扩 **6 处**）；C：**4 处**（待白名单放行）；D：**0 处**（维持回退）；E：**0 处**（不可达） |
| **开源参照证据** | **4 组源码/文档** | `SMUDebugTool/SettingsForm.cs`；`RyzenAdj/lib/api.c`；`ZenStates-Core` (`Zen4Settings.cs`/`Zen5Settings.cs`/`SetCurveShaperMargin.cs`/`GetCurveShaperMargin.cs`/`SetPsmMarginAllCores.cs`)；研究库 `amd-curve-optimizer.md` + `amd-smu.md` + `amd-power-limit.md` + `ENGINEERING_NOTES.md` |
| **未找到项标注** | **5 处 `[未找到]`** | A(`0x07`/`0x36` 与全核读命令)、B(CS 官方 MHz/°C 阈值)、C(`AMDFamily17.p` 源码白名单)、D(PawnIO 物理内存读取)、E(`RyzenSMU.p` MP1 发送导出) |
