# Intel CPU 调校功能实施预研简报（A/B/C/D 四项）

> **基线**：产品 `Motu-Z/Zentwik` `feat/gui-protocol` @ `73ac3c16f5abb300db6ffb1accac3735f136073e`；旧版 `Motu-Z/Zentwik` `main` @ `727462601911609e6dacbe3cb8f144246829087a`；研究 `Motu-Z/Zentwik-Next-Research` `main` @ `b4e5282`（`knowledge/hardware/cpu/intel-oc-mailbox.md`、`knowledge/data/units.md`、`research/02-hardware-access.md`、`research/LEGACY_POWER_CONTROL_INVESTIGATION.md`）。  
> **硬件限制声明**：用户本机为 AMD Ryzen 9 9955HX（Zen 5），**本机无 Intel 平台**；因此所有 Intel 项在本机**只能做到编译通过 + Fake/编解码单测**，严禁声称真机验证。  
> **性质**：纯只读静态源码预研，不改产品代码、不跑构建、不替用户裁决。所有结论区分 `observed` / `derived` / `unknown`，无证据写 `[未找到]`。

---

## 四项对照总表

| 编号 | 能力项 | 现状与断点 | 新版最小改动点数 | 核心参照与关键坑点 | 本机验证级别 |
|---|---|---|---|---:|---|
| **A** | **Core/GT/Cache 三平面电压** | `IntelMsrBits.cs:17-19` 已定义 `CorePlane/GraphicsPlane/CachePlane`，但 `IntelMsrTuningProvider.cs:77-126` 仅接 `CorePlane` | **6 处** | 旧版 `IntelTuning.cs` + `intel-undervolt` `undervolt.c:44-84`（含 busy 轮询+互斥+回读）一致；UXTU `Intel_Management.cs:145-163` 无 busy/互斥/回读且平面 3 掩码有差异 | 静态审计（本机仅 Fake + 编解码单测） |
| **B** | **8 档睿频写入（`0x1AD`）** | `IntelMsrTuningProvider.cs:59-67` 与 `IntelMsrBits.cs:49-56` 仅只读 1C/8C；缺 2C–7C 读与 8 档写 | **6 处** | 旧版 `IntelTuning.cs:21,64-80,202-239` 与 Intel SDM 一致（`bit[7:0]=1C … bit[63:56]=8C`）；UXTU `Intel_Management.cs:181-204` **字节序相反**（1C 放最高字节） | 静态审计（本机仅 Fake + 编解码单测） |
| **C** | **PL1 / PL2 / Tau（`0x610` + `0x606`）** | 旧版 `348712a` 删除后未恢复；新版全仓无 `0x610`/`0x606` 代码 | **6 处**（若实施） | `intel-undervolt` `undervolt.c:137-231` 动态读 `0x606` (`1/2^PU`) 并检 `bit63` 锁；UXTU `:234-235` 硬编码 `1/8 W` 且 `pl1-1` 有坑；PawnIO `IntelMSR.bin` 放行 `0x610` | 静态审计（**不可落地判据见下**，本机仅 Fake 单测） |
| **D** | **P/E 分组** | 旧版有 `MixedCorePlan.cs:11-48` + `CpuTopologyProbe.cs:38,142`；新版 `WindowsSystemInfo.cs:24-67` 与 `CpuSetsNative.cs` 均丢弃 `EfficiencyClass` | **3 处** | 纯 Win32 `GetLogicalProcessorInformationEx(RelationProcessorCore)` `EfficiencyClass` 算法，零硬件写入风险，多于两档时最高档归 P 其余归 E | 静态审计（**100% 可离线纯逻辑单测**） |

---

## A. Core / GT / Cache 三平面电压（当前只接 Core）

### 1) 开源与旧版实现参照（`observed`）
- **旧版实现（`Zentwik.Core/Services/IntelTuning.cs:18-60,164-200,243-294`）**：
  - 平面位定义（`:34-40`）：`Core = 0`、`Gpu = 1 << 8 (0x100)`、`Cache = 1 << 9 (0x200)`。
  - 命令字与编码（`:42-59`）：写 `0x8000_0011 | planeBit`、读 `0x8000_0010 | planeBit` 放高 32 位；低 32 位 `bit[31:21]` 放 11 位有符号定点码 `Math.Round(mV * 1.024)`。
  - 写入流程：逐平面写入 `MSR 0x150` → 读回同一平面 → `Math.Abs(readBack - milliVolts) > VoltageTolerance (2 mV)` 判失败（`:126,188`）；首次打开记录 `_baseline`，`RestoreBaseline` 时逐平面写回（`:243-260`）。
- **开源项目对照**：
  - **`kitsunyan/intel-undervolt`（`undervolt.c:44-84`、`config.h:11`）**：`MSR_ADDR_VOLTAGE = 0x150`，读命令 `(0x80000010UL << 32) | (index << 40)`（`index=0/1/2` 等价 `0/0x100/0x200`），写命令 `rdval | 0x100000000 | uvint`，编码 `(mask - absf(val) * 1.024f + 0.5f) << 21`（`:53-54`），写后立即回读并精确比对低 32 位（`:61-70`）——**与旧版逻辑一致**。
  - **`linux-intel-undervolt`（`README.md:6-8,48-58,75-88`）**：明确自述「**无官方 MSR 文档，全部靠逆向 ThrottleStop 系统调用与试错，仅在一台 i7-6700HQ 测过**」——因此 S11.0.10（`mV × 1.024`）编码证据等级为 **`Inferred`（多源逆向一致，非 Intel 官方规范）**。Plane 0/1/2 在 Haswell–10 代与 12 代+（`intel-oc-mailbox.md:35-68`）均一致对应 Core / GT / Cache。
  - **`Universal-x86-Tuning-Utility`（`Intel_Management.cs:139-168`）**：使用 `0 => 0x80000011`、`1 => 0x80000111`、`2 => 0x80000211`、`3 => 0x80000411`（`:145-152`），编码 `(int)Math.Round(value * 1.024) << 21`（`:157`）；**差异/缺陷**：UXTU **不轮询 bit63 busy 位、不持跨进程邮箱锁、不回读校验**，且 Plane 3 跳过 `0x300` 直接发 `0x400`（System Agent）。新版应沿用旧版 + `intel-undervolt` 的严谨时序，不抄 UXTU 的裸写。
- **新版现状（`src/Zentwik.Platform/Windows/`）**：
  - `IntelMsrBits.cs:17-19,38-45` 已定义 `CorePlane = 0`、`GraphicsPlane = 1 << 8`、`CachePlane = 1 << 9`，且 `BuildReadCommand(int planeBit)` / `BuildWriteCommand(int millivolts, int planeBit)` 参数已预留。
  - `IntelMsrTuningProvider.cs:40-126` 在 `TryRead`/`TryWriteVoltageOffset` 中均使用默认 `CorePlane`，未暴露 GT/Cache 平面。

### 2) 新版最小改动点（共 6 处，逐跳调用链）
1. **平台接口与状态（`src/Zentwik.Platform/Abstractions.cs`、`IntelMsrTuningProvider.cs:40-126`）**：`IntelTuningState` 扩展 `GpuVoltageOffsetMillivolts`、`CacheVoltageOffsetMillivolts`（`int?`）；`TryRead` 对 `Core/Graphics/Cache` 三平面分别执行「加锁→写读命令→等 busy→读低 32 位」；新增三平面写入（复用已有 `TryEnterMailbox` + `WaitMailboxIdle` + `±2 mV` 容差回读）。
2. **领域模型（`src/Zentwik.Domain/Plans.cs:43-44,109-118`）**：`CpuTuningPlan` 增加 `IntelGpuVoltageOffsetMillivolts` 与 `IntelCacheVoltageOffsetMillivolts`（`int?`），复用 `IntelVoltageOffsetBounds`（`[-150, +100] mV`）。
3. **协议与 DTO（`src/Zentwik.Contracts/Dtos.cs`、`ZentwikJson.cs`、`AgentSession.cs:719-740,836-839`）**：`IntelTuningSnapshotDto` 与 `ValidatePlan` 补齐 GT/Cache 平面。
4. **协调与账本（`src/Zentwik.Core/Plans/PlanCoordinator.cs`）**：将 `cpu.intel.voltage` 拆/扩为 `cpu.intel.voltage.core`、`cpu.intel.voltage.gt`、`cpu.intel.voltage.cache` 三个独立 Target（任一平面失败不阻断其余平面，各自回读与回退）。
5. **CLI（`src/Zentwik.Cli/Commands.cs:796-806`）**：新增 `--intel-gt-voltage`、`--intel-cache-voltage`。
6. **Desktop UI 与三语（`MainForm.cs`、`MainViewModel.cs`、`strings.*.json`）**：在新建方案表单以 WinForms 原生 `Label` + `TextBox` 暴露对应输入，不加自绘。

### 3) 坑（`observed` / `derived`）
- **证据级别 `Inferred`**：`S11.0.10`（`mV × 1.024`）无 Intel 官方文档，属多源逆向口径。
- **Core 与 Cache 共享平面限制**：`linux-intel-undervolt` `README.md:61` 明确指出部分笔记本型号 Core 与 Cache 共享电压轨（二者中较大电压生效），回读/压测表现可能联动。
- **UVP + VBS/HVCI 假阳性**：12 代+ 开启 UVP 时，`0x150` 写入可能被微码忽略（或回读仍是原值/写入值），必须标明「仅会话级、重启恢复、效果不作验收」。

### 4) 验证级别
- 本机 AMD：**仅静态源码审计 + `IntelMsrBitsTests` / `FakeIntelTuningProvider` / 编译验证**；真机读写需 Intel 实机。

### 5) 未找到项
- `[未找到]`：新版 `PlanCoordinator` 中当前无 `cpu.intel.voltage.gt` / `cpu.intel.voltage.cache` 账本目标与处理分支。

---

## B. 8 档睿频写入（`MSR 0x1AD`）

### 1) 开源与旧版实现参照（`observed`）
- **旧版实现（`Zentwik.Core/Services/IntelTuning.cs:21,64-80,202-239,263-267`）**：
  - `MsrTurboRatioLimit = 0x1AD`，`RatioSlots = 8`（`:21,32`）。
  - 小端字节布局（`:64-79`）：`ratios[i] = (int)((value >> (i * 8)) & 0xFF)`、`target |= ((ulong)ratios[i] & 0xFF) << (i * 8)`，即 **`bit[7:0]` = 1C、…、`bit[63:56]` = 8C**。
  - 写入校验（`:202-239`）：校验 `ratios.Count == 8` → 写 `0x1AD` → 立即回读 `0x1AD` → 逐档比对（任一档不等即列为失败）；`Restore(baseline)` 在 `baseline.Ratios.Length == 8` 时整条写回基线（`:263-267`）。
- **开源项目对照（⚠️ 字节序严重分歧）**：
  - **`Universal-x86-Tuning-Utility`（`Intel_Management.cs:170-212`）**：`changeClockRatioOffset` 循环 `value = (value << 8) | (byte)clockRatios[i]`（`:181-182`），`readClockRatios` 用 `(value >> ((7 - i) * 8)) & 0xFF`（`:204`）——**UXTU 把 `ratios[0]` (1C) 放在最高字节 `bit[63:56]`，与 Intel SDM / 旧版 `IntelTuning.cs` / 新版 `IntelMsrBits.cs:6,49-56` 完全相反！** 实施时严禁抄 UXTU 的位移方向。
- **新版现状（`IntelMsrBits.cs:6,48-56`、`IntelMsrTuningProvider.cs:59-67`）**：
  - `IntelMsrBits.DecodeTurboRatio(long msrValue, int coreCount)`（`:49-56`）已按 `(coreCount - 1) * 8` 实现小端解码（`bit[7:0]`=1C），但无 `EncodeTurboRatios`；`IntelMsrTuningProvider.TryRead` 仅解码了 `1` 和 `8` 两档（`:66-67`）。

### 2) 新版最小改动点（共 6 处，逐跳调用链）
1. **位域编解码（`src/Zentwik.Platform/Windows/IntelMsrBits.cs:48-56`）**：新增 `DecodeTurboRatios(long msrValue)`（返回 `int[8]`）与 `EncodeTurboRatios(IReadOnlyList<int> ratios)`（校验长度为 8，每档范围校验并按 `i * 8` 位编码）。
2. **平台读写（`src/Zentwik.Platform/Windows/IntelMsrTuningProvider.cs:59-75`）**：`IntelTuningState` 保留 1C/8C 兼容字段并新增 `int[] TurboRatios`；新增 `TryWriteTurboRatios(IReadOnlyList<int> ratios, out string? error)`（写 `0x1AD` 后立即回读逐档比对）。
3. **领域与校验（`src/Zentwik.Domain/Plans.cs`、`AgentSession.cs`）**：`CpuTuningPlan` 增加 `int[]? IntelTurboRatios`；`ValidatePlan` 校验非空时长度为 8 且倍频在合理区间（如 `> 0 && <= 255`）。
4. **账本与协调（`src/Zentwik.Core/Plans/PlanCoordinator.cs`）**：新增 `cpu.intel.turbo` 目标（读写 `8` 个整数逗号串，支持 `Revert` 回退前值）。
5. **CLI / DTO（`Contracts/Dtos.cs`、`Cli/Commands.cs`）**：`IntelTuningSnapshotDto` 返回完整 8 档；CLI 新增 `--intel-turbo 50,50,48,...`。
6. **Desktop UI（`MainForm.cs`、`MainViewModel.cs`、`strings.*.json`）**：在表单提供逗号分隔 8 档 `TextBox` 输入框。

### 3) 坑（`observed` / `derived`）
- **切勿照搬 UXTU 大端位移**：UXTU `Intel_Management.cs:182,204` 将索引 0 移至 `bit[63:56]`，与 Intel `MSR 0x1AD`（`bit[7:0]` 为 1C）及新版 `IntelMsrBits.cs:6` 冲突。
- **请求型接口与非 K 锁定**：`0x1AD` 在非 K / 锁定倍频 SKU 上可能只读或写入被固件忽略（回读原值或写入值），必须回读逐档比对。
- **10 代+/混合架构多寄存器**：部分高核数桌面/服务器或 12 代+ 平台存在 `0x1AE`（`TURBO_RATIO_LIMIT_CORES`）或次级倍频 MSR（`0x650`），当前 `0x1AD` 仅覆盖前 8 档激活核数比，超出部分未在本批范围内。

### 4) 验证级别
- 本机 AMD：**仅静态源码审计 + `IntelMsrBitsTests`（8 档编解码/大小端锁死）+ `FakeIntelTuningProvider` 单测 + 编译**。

### 5) 未找到项
- `[未找到]`：新版全仓无 `EncodeTurboRatios`、`TryWriteTurboRatios` 及 `CpuTuningPlan.IntelTurboRatios` 定义。

---

## C. PL1 / PL2 / Tau（`MSR 0x610` + `MSR 0x606`）

### 1) 开源与旧版实现参照（`observed`）
- **旧版历史与移除原因（`research/02-hardware-access.md:95-97`、`LEGACY_POWER_CONTROL_INVESTIGATION.md:142-157,376`）**：
  - 旧版提交 `84bb998` 曾实现 `0x610` 写入（`PL1[14:0]`、`PL2[46:32]`、`Tau[23:17]`，读 `0x614` bits[3:0]），随后在 `348712a`（2.6.0-can7）连同 AMD 功耗限制一并删除。
  - **移除原因已查明（`LEGACY_POWER_CONTROL_INVESTIGATION.md:376`）**：并非证明 Intel `0x610` 硬件不可行，而是「**Intel MSR `0x610` 从未真机验证（未验证即移除）**」。
- **开源项目对照**：
  - **Linux kernel / `knowledge/data/units.md:18-19,35-36`**：`MSR_RAPL_POWER_UNIT = 0x606`（`PU = bits[3:0]`，功率单位 **`1 / 2^PU` W**，缺省 `PU=3 → 1/8 W`；`TU = bits[19:16]`，时间单位 **`1 / 2^TU` s**，缺省 `TU=10 → 976 µs`）；`MSR_PKG_POWER_LIMIT = 0x610`（`PL1 = [14:0]`, `Enable1 = bit15`, `Clamp1 = bit16`, `Tau1 = [23:17]`; `PL2 = [46:32]`, `Enable2 = bit47`, `Clamp2 = bit48`, `Tau2 = [55:49]`; **`Lock = bit63`**）。
  - **`kitsunyan/intel-undervolt`（`undervolt.c:86-118,137-231`、`config.h:10,26`）**：动态读取 `MSR 0x606` 计算 `power_unit = 2^(units & 0xf)`（即每瓦特 LSB 数）与 `time_unit = 2^((units >> 16) & 0xf)`（`:163-164`）；写前读改写保留高位保留位；检查 `(msr_limit >> 63) & 0x1` 输出 `"power limit is locked"` 警告（`:213-215`）；Tau 按 `2^Z × (1 + Y/4)` 编码（`:86-118`）。
  - **`Universal-x86-Tuning-Utility`（`Intel_Management.cs:223-248`）**：**存在明显硬伤**——`:234-235` 直接硬编码 `pl2TDP * 8` 与 `(pl1TDP - 1) * 8`（假定 `PU=3` 且莫名减 1），完全不读 `0x606`、硬编码 Tau 为 `0x0043`/`0x00DD`、不检查 `bit63` 锁。新版**严禁**照抄 UXTU，必须采用 `intel-undervolt` + `units.md` 的动态 `0x606` 读取方案。

### 2) 新版最小改动点（若实施，共 6 处）
1. **PawnIO 白名单确认（`observed`）**：`research/02-hardware-access.md:78` 已记录 `IntelMSR.bin` 白名单放行 `0x610`（`PKG_POWER_LIMIT`）；但 **`0x606` 是否在 `IntelMSR.bin` 白名单中需实测确认**（`:78` 未列出 `0x606`，旧版曾读 `0x614` 或退回 `1/8 W`）。
2. **`IntelMsrBits.cs`**：新增 `0x606` / `0x610` 常量、RAPL 单位解码（`1/2^PU`、`1/2^TU`）、PL1/PL2/Tau 编解码与 `bit63` 锁判定。
3. **`IntelMsrTuningProvider.cs`**：读前先检 `0x606`（读不到时按需退回或报不可用），读取 `0x610`；若 `bit63 == 1`（locked）直接拒写并报「BIOS 已锁定 `0x610`」。
4. **Domain / Contracts / PlanCoordinator**：决定复用 `PowerLimitApplyRequest` 还是并入 `CpuTuningPlan`（写前读基线、读改写、写后回读校验）。
5. **CLI / Desktop**：扩展 `powerlimit` 或方案表单。
6. **单测**：锁定 `0x606`（`1/2^PU` 非 `2^PU`）与 Tau `2^Z × (1 + Y/4)` 编解码及 `bit63` 锁拦截。

### 3) 坑与「不可落地」判据（`observed` / `derived`）
- **⚠️ 「不可落地 / 必须中止或退回」判据**：
  1. 若实测 PawnIO `IntelMSR.bin` 拒绝读取 `0x606`（返回 Win32 `87` 不在白名单内），且无法确认平台 `PU` 单位，**禁止盲目硬编码 `1/8 W` 写入 `0x610`**（防止数量级写错事故，同 `units.md:36` 警示）。
  2. 若 `0x610` `bit63 == 1`（BIOS/OEM 已上锁），写入会被静默忽略且构成假阳性，**必须判为 `Rejected/Locked`**，不得写后宣称生效。
  3. 部分移动平台通过 EC / MMIO (`MCHBAR 0xFED159A0`) 覆盖 MSR `0x610`，仅写 MSR 不会突破 EC 墙。
- **回退条件**：若 `0x610` 写入后回读不符或触发平台异常，写回写前读取的原始 64 位 `0x610` 值（含原始 `Enable1`/`Enable2` bit15/47 与 Tau）。

### 4) 验证级别
- 本机 AMD：**仅静态源码审计 + `0x606`/`0x610` 编解码与 `bit63` 锁逻辑 Fake 单测**；`IntelMSR.bin` 对 `0x606` 的白名单放行与 `0x610` 真实功耗墙效果**只能 Intel 真机验证**。

### 5) 未找到项
- `[未找到]`：用户上传的开源包中未包含 `LibreHardwareMonitor` 源码；`0x606` 在 PawnIO `IntelMSR.bin` 白名单中是否放行在当前研究库与本地文本中 `[未找到]`。

---

## D. P / E 分组

### 1) 开源与旧版实现参照（`observed`）
- **旧版实现**：
  - `Zentwik.Core/Services/CpuTopologyProbe.cs:38,66-143`：调用 `GetLogicalProcessorInformationEx(RelationProcessorCore=0)` 读取每个物理核的 `GroupMask`（转为 `CoreMask`）与 `EfficiencyClass`（偏移 `EfficiencyClassOffset` 处的 `byte`）。
  - `Zentwik.Core/Services/MixedCorePlan.cs:11-48`：`TrySplit(CoreMask[] coreMasks, int[] classes, out CoreMask performance, out CoreMask efficiency)` 遍历效率类求 `[low, high]`；若 `low == high`（非混合架构）返回 `false`；否则将 `classes[i] == high` 归入 `performance`，**其余全部归入 `efficiency`**（兼容 P + E + LP-E 三档机器不留空档，`:9`）。
- **新版现状（`observed`）**：
  - `WindowsSystemInfo.cs:24-67` 仅用 `GetLogicalProcessorInformationEx(RelationProcessorCore)` 统计 `PhysicalCoreCount`，**丢弃了 `EfficiencyClass` 与掩码**；`CpuSetsNative.cs:86-154` 仅提取 `Id / Group / LogicalProcessorIndex`，同样丢弃了 `EfficiencyClass`。

### 2) 新版最小改动点（共 3 处）
1. **平台拓扑提取（`src/Zentwik.Platform/Windows/WindowsSystemInfo.cs` 或新建 `ProcessorEfficiencyProbe.cs`）**：在已有 `GetLogicalProcessorInformationEx(RelationProcessorCore)` 遍历中顺带读取每个物理核的逻辑掩码（或逻辑核索引列表）与 `EfficiencyClass` 字节（`SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX` 中 `ProcessorRelationship` 固定偏移，需留意 `Flags`/`EfficiencyClass` 字节偏移与 `CpuTopologyProbe.cs` 一致）。
2. **领域纯算法（`src/Zentwik.Domain/` 新增 `HybridCoreGrouping.cs`）**：迁移旧版 `MixedCorePlan.TrySplit` 纯逻辑，输出 `PerformanceCpuSets` / `EfficiencyCpuSets`（支持 `>64` 逻辑核的 `CpuSetSpec` 字符串，而非仅 64 位 `ulong`）。
3. **离线单测（`tests/Zentwik.Domain.Tests/`）**：覆盖全同构核（返回 `false`）、2 档 P/E（如 `8P+16E`）、3 档 P/E/LP-E（最高归 P，其余归 E）、跨 `>64` 逻辑核与空输入边界。

### 3) 坑（`observed` / `derived`）
- **Windows `EfficiencyClass` 数值方向**：在 `GetLogicalProcessorInformationEx` 中数值越大性能越高（P > E > LP-E），但仅在同一 CPU 内相对比较有效（不可硬编码 `EfficiencyClass == 1` 为 P 核）。
- **跨组 `>64` 逻辑核**：旧版 `CoreMask` 限 128 位、`MaskBinding` 限 64 位；新版直接产出 `CpuSetSpec`（如 `"0-15"` / `"16-31"`）可天然绕开 `AffinityMask` 64 位限制。

### 4) 验证级别
- **拆分算法本身 100% 可离线纯逻辑单测**（不依赖 Intel 真机）；仅 `GetLogicalProcessorInformationEx` 在 Intel 异构 CPU（如 Core Ultra / 12–14 代）上返回的真实 `EfficiencyClass` 值需 Intel 真机观测。

### 5) 未找到项
- `[未找到]`：新版全仓无 `EfficiencyClass` 读取或 P/E 拆分实现。

---

## Deepseek 若实施时需特别注意的 5 条

1. **严禁抄 UXTU 的 `0x1AD` 字节序与 `0x610` 硬编码**：UXTU `Intel_Management.cs:182,204` 把 `1C` 放在 `0x1AD` 最高字节（与 Intel SDM / 新版 `IntelMsrBits.cs:6` 相反），且 `:234-235` 硬编码 `1/8 W` 与 `pl1-1`、不查 `0x606` 与 `bit63` 锁；必须以旧版 `IntelTuning.cs`、`intel-undervolt` `undervolt.c` 及 `units.md` 为准。
2. **本机是 AMD 9955HX，所有 Intel 项严禁声称真机验证**：Intel 三平面、8 档睿频、`0x610` 在本机只能做到「编译通过 + Fake / 编解码单测」，任何状态报告必须如实标明「仅模拟/静态验证，待 Intel 真机闭环」。
3. **遵循 `0x150` 邮箱串行协议与 `±2 mV` 容差回读**：每次读/写 `0x150` 必须持全局互斥锁、等待 `bit63` 清零、并在写入后立即回读验证（`±2 mV`），不可像 UXTU 那样裸写后 `Sleep(100)` 了事。
4. **`0x610` 写入前必须先确认 `0x606` 可读且 `bit63 == 0`**：若 `IntelMSR.bin` 拒绝读 `0x606` 或 `0x610` `bit63` 已锁定，立即停在只读/不可用态，严禁盲猜 `1/8 W` 下发。
5. **Desktop 表单保持 WinForms 原生毛坯控件**：新增的 Intel GT/Cache 电压或 8 档睿频输入框只能使用原生 `Label` + `TextBox` 配合三语资源键，不加自定义绘图或复杂交互。

---

## 计数闭合核对

| 核对维度 | 计数 | 明细 |
|---|---:|---|
| **覆盖能力项** | **4 项** | A (Core/GT/Cache 三平面电压)、B (8 档睿频 `0x1AD`)、C (PL1/PL2/Tau `0x610`+`0x606`)、D (P/E 分组) |
| **新版最小改动点** | **21 处** | A：**6 处**；B：**6 处**；C：**6 处**；D：**3 处** |
| **开源/旧版参照证据** | **5 组源码/文档** | 旧版 `IntelTuning.cs` / `MixedCorePlan.cs` / `CpuTopologyProbe.cs`；UXTU `Intel_Management.cs`；`kitsunyan/intel-undervolt` `undervolt.c` + `config.h`；`linux-intel-undervolt` `README.md`；研究库 `intel-oc-mailbox.md` + `units.md` + `02-hardware-access.md` + `LEGACY_POWER_CONTROL_INVESTIGATION.md` |
| **未找到项标注** | **5 处 `[未找到]`** | A(GT/Cache 账本目标)、B(`EncodeTurboRatios`/`TryWriteTurboRatios`)、C(`LibreHardwareMonitor` 本地源码及 `0x606` 在 `IntelMSR.bin` 白名单实测记录)、D(`EfficiencyClass` 读取与 P/E 拆分) |
