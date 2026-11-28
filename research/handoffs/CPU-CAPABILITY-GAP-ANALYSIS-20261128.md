# CPU 调校功能全量差距分析与可行性预研（AMD + Intel）

> **基线**：产品 `Motu-Z/Zentwik` `feat/gui-protocol` @ `73ac3c16f5abb300db6ffb1accac3735f136073e`（本地静态源码基线 `100e9c0` 并已核对 `2d9351d` / `40c049a` / `74df31a` / `73ac3c1`）；研究 `Motu-Z/Zentwik-Next-Research` `main` @ `7ce1266`。  
> **目标机硬件**：AMD Ryzen 9 9955HX，Family `1Ah` Model `44`，Fire Range（**Zen 5，非 Zen 4**），SMU `0x04621A00`，16C / 32T。  
> **性质**：纯只读静态源码审计与可行性预研（替代作废的 Curve Shaper 单独预研），不改产品代码、不跑构建、不替用户裁决。所有结论区分 `observed` / `derived` / `unknown`，无证据写 `[未找到]`。

---

## 任务 A：全量差距清单（共 21 项：已实现 4 · 部分 8 · 缺 9）

### A.1 AMD 调校能力表（10 项）

| 功能 | 研究库依据（文件:行） | 当前代码状态（文件:行 或 `[未找到]`） | 状态 | 证据级别 | 关键约束（命令号、单位、范围、权限/平台） |
|---|---|---|---|---|---|
| **逐核 CO** | `amd-curve-optimizer.md:24-89,146-156`；`amd-smu.md:33-34,59-66` | `AmdSmuTuningProvider.cs:84-165,1139-1158` | **已实现** | `observed` | Zen 4/5 RSMU `0x06`(写) / `0xD5`(读)；无量纲 step（非 mV）；产品校验 `[-50, +30]`；`[31:28]CCD \| [23:20]Core \| [15:0]补码` |
| **全核 CO** | `amd-smu.md:52`；`implementation-references.md:97-101,146` | `[未找到]`（仅 `DefaultOffset` 展开逐核循环下发） | **缺** | `observed` | Zen 4/5 RSMU `0x07` / MP1 `0x36`（`Zen4Settings.cs` + `RyzenAdj` 交叉）；与逐核为不同命令，语义不同 |
| **Curve Shaper** | `amd-curve-optimizer.md:26-29,140,156`；`implementation-references.md:138-150` | `[未找到]` | **缺** | `observed` | Zen 5 特性，5 频段 × 3 温段 = 15 点；Zen 4/5 RSMU `Set=0xA6` / `Get=0x84`；工具钳制 `[-50, +30]`，官方范围未公开 |
| **FMax（绝对频率 vs Override 偏移）** | `amd-smu.md:33-50,76-90`（明确区分绝对 Boost 上限与 `-1000..+200 MHz` 偏移） | 绝对上限：`AmdSmuTuningProvider.cs:173-255` + `73ac3c1` `fmax probe`；Desktop 表单 & Override 偏移：`[未找到]` | **部分** | `observed` | 绝对上限 RSMU `0x6E`(读)/`0x70`(写)，`2d9351d` 钳制 `[1000,7000] MHz`（容差 `±10 MHz`）；Override 偏移无 RSMU 命令号 |
| **PPT / TDC / EDC** | `amd-power-limit.md:13-38,67-141` | `AmdSmuTuningProvider.cs:20-28,260-580,801` + `74df31a` `PowerLimitWire` | **部分** | `observed` | Zen 4/5 RSMU `0x56/0xCB`(W→mW)、`0x57/0x58`(A→mA)，熔断 `0xDC/0xDA/0xDB`；FAST/SLOW 可 PM 表回读，TDC/EDC 无回读仅 `Unknown`/影子基线 |
| **STAPM** | `amd-power-limit.md:17,29-38,61,134` | `TryReadCurrentPowerLimits` 读 PM 表 `[0]/[1]` 只读展示；写入 `[未找到]` | **部分** | `observed` | 写命令 `0x4F` 位于 MP1 邮箱；PawnIO `ioctl_send_smu_command` 仅发 RSMU，不可达 |
| **PBO Scalar** | `GLOSSARY.md:30`（仅列术语名）；`amd-curve-optimizer.md:20` | `[未找到]` | **缺** | `observed` | 无 RSMU/MP1 命令号与编码定义 `[未找到]` |
| **Preferred Core / CPPC** | `amd-curve-optimizer.md:92`（仅关联术语提及） | `[未找到]` | **缺** | `observed` | 无 SMU 命令号或 Win32 CPPC 排序读取实现 `[未找到]` |
| **APOB 核映射** | `amd-smu.md:62-65`；`implementation-references.md:59-93,162` | `AmdCoreMapResolver.cs:11-34`（优先 APOB，缺失回退 `CPUID 0x8000001E` + L3） | **部分** | `observed` | PawnIO 无物理内存读能力且未装 `inpoutx64`；本机 9955HX 实际走 `CPUID+L3` 回退 |
| **每核频率 / 功耗遥测** | `amd-power-limit.md:143-170` | `AmdSensorSource.cs:17-274`（封装功耗 `0xC001029B` + SMN 温度 + APERF/MPERF 逐核频）；每核功耗 `0xC001029A` `[未找到]` | **部分** | `observed` | 封装功耗与逐核频已通（CLI/TelemetryHub）；Desktop 仅显示摘要未画逐核与折线；每核功耗 MSR `0xC001029A` 未接 |

### A.2 Intel 调校能力表（7 项）

| 功能 | 研究库依据（文件:行） | 当前代码状态（文件:行 或 `[未找到]`） | 状态 | 证据级别 | 关键约束（命令号、单位、范围、权限/平台） |
|---|---|---|---|---|---|
| **Core / GT / Cache 三平面电压** | `intel-oc-mailbox.md:31-104,171` | `IntelMsrBits.cs:17-19` 定义三平面常量；`IntelMsrTuningProvider.cs:77-126` 仅接 `CorePlane` | **部分** | `observed` | `MSR 0x150`，cmd `0x10/0x11` + bit63 busy + 全局互斥；S11.0.10（`mV × 1.024`），回读容差 `±2 mV`；`GraphicsPlane`/`CachePlane` 未接线，且 Desktop 无入口 |
| **1C / 8C / 8 档睿频** | `intel-oc-mailbox.md:108`；旧版 `IntelTuning.cs:21,64-80,202-239` | `IntelMsrTuningProvider.cs:59-67` 仅只读 1C/8C；2C–7C 读与 8 档写入 `[未找到]` | **部分** | `observed` | `MSR 0x1AD`，每 8 位一档（bit[7:0]=1C … bit[63:56]=8C）；只读已通，写入与全 8 档缺 |
| **PL1 / PL2 / Tau** | `intel-oc-mailbox.md:108,145,168`；`implementation-references.md:156` | `[未找到]` | **缺** | `observed` | `MSR 0x610`（`MSR_PKG_POWER_LIMIT`）+ `0x606`（`MSR_RAPL_POWER_UNIT`）；研究库注曾实现后移除且原因未记录 |
| **ICCMax** | `UI_UX_DESIGN_SPEC.md:55`（仅 UI 展示提及） | `[未找到]` | **缺** | `observed` | 研究库与产品源码均无 MSR/邮箱命令号定义 `[未找到]` |
| **UVP 检测** | `intel-oc-mailbox.md:28,116-119,143-144,166` | `[未找到]`（仅回读不符提示文案内提及 `UVP/CFG Lock` `:116`） | **缺** | `observed` | 12 代+ 受 UVP + VBS/HVCI 约束；需探测锁定状态并区分「不可用」与「假阳性回读」 |
| **TM3 / TVB** | `[未找到]`（研究库无定义） | `[未找到]` | **缺** | `observed` | 无 MSR 地址与协议定义 `[未找到]` |
| **P-core / E-core 分组** | 旧版 `MixedCorePlan.cs:11-48`、`CpuTopologyProbe.cs:38,142` | `[未找到]` | **缺** | `observed` | 基于 `GetLogicalProcessorInformationEx(RelationProcessorCore)` 的 `EfficiencyClass` 拆分两组 |

### A.3 跨厂商通用能力表（4 项）

| 功能 | 研究库依据（文件:行） | 当前代码状态（文件:行 或 `[未找到]`） | 状态 | 证据级别 | 关键约束（命令号、单位、范围、权限/平台） |
|---|---|---|---|---|---|
| **能力探测与降级** | `amd-smu.md:102-104` | `Capability.cs:4-42`；`AmdSmuTuningProvider.cs:698-707`；`IntelMsrTuningProvider.cs` | **已实现** | `observed` | `HardwareAvailability` 6 态（`Available/NotSupported/DriverUnavailable/ModuleMissing/PrivilegeMissing/Rejected`），单项不可用不阻塞整体 |
| **模块状态机** | `ModuleCatalog` 规范 | `ModuleCatalog.cs:29-125`；`ModuleService.cs` | **已实现** | `observed` | 6 内置模块（含 `Optional: true` 功耗墙），支持 `AnyOf` / `All` 聚合与独立启停 |
| **读写回读容差** | `amd-smu.md:74`；`amd-power-limit.md:77`；`intel-oc-mailbox.md:103` | `FMaxAbstractions.cs:9`（`±10 MHz`）；`AmdSmuTuningProvider.cs`（`±2 W`）；`IntelMsrTuningProvider.cs:114`（`±2 mV`） | **已实现** | `observed` | TDC/EDC 因无回读通道记 `Unknown`，不伪造成功 |
| **方案共存与互斥** | `UI_UX_DESIGN_SPEC.md:50-55`（CO/CS 互斥、FMax/OC 互斥） | `CpuTuningPlan` 支持 CO + FMax + PowerLimits + IntelVoltage 共存；CS/OC 互斥 `[未找到]` | **部分** | `observed` | 当前因 Curve Shaper 与 Manual OC 均未实现，互斥规则尚未落地 |

---

## 任务 B：对「缺 / 部分」项的可行性分级（共 17 项：可落地 7 · 需先探测 6 · 不可落地/无依据 4）

| 分级 | 数量 | 包含项 | 分级理由 | 升级到「可落地」还缺什么证据 |
|---|---:|---|---|---|
| **可落地** | **7** | 1. AMD FMax（Desktop 表单补齐；*注：FMax Override 偏移子项属无依据*）<br>2. AMD 全核 CO (`0x07`/`0x36`)<br>3. Intel GT/Cache 三平面电压<br>4. Intel 8 档睿频写入 (`0x1AD`)<br>5. Intel PL1/PL2/Tau (`0x610`/`0x606`)<br>6. Intel P-core/E-core 分组<br>7. 跨厂商方案共存与互斥 | 命令号/MSR 或纯算法已由上游源码（`Zen4Settings`/`RyzenAdj`/Linux `msr-index.h`）或旧版 `IntelTuning.cs`/`MixedCorePlan.cs` 验证；验证判据明确 | 已达可落地级（其中 Intel 3/4/5 需 Intel 实机闭环验证，非本机 AMD 可测） |
| **需先探测** | **6** | 1. AMD Curve Shaper (`0xA6`/`0x84`)<br>2. AMD PPT/TDC/EDC（TDC/EDC 回读缺口）<br>3. AMD STAPM 写入 (`0x4F` MP1)<br>4. AMD APOB 原生读取<br>5. AMD 每核功耗遥测 (`0xC001029A`)<br>6. Intel UVP 检测 | 命令/接口存在，但 Zen 5 `9955HX` 固件接受性、PawnIO 通道可达性（MP1/物理内存）、MSR 白名单或 12+ 代 Intel 锁定回读行为未实证 | 1. 9955HX 管理员实测 `0x84`/`0xA6` 读写回读<br>2. TDC/EDC 间接观测可行性验证（当前已定影子基线）<br>3. 确认 PawnIO 是否有 MP1/物理内存通道<br>4. 9955HX 实测 `0xC001029A`<br>5. 12–14 代 Intel 实机测 UVP/VBS 回读 |
| **不可落地 / 无依据** | **4** | 1. AMD PBO Scalar<br>2. AMD Preferred Core / CPPC<br>3. Intel ICCMax<br>4. Intel TM3 / TVB | 研究库与上游参考均无命令号、MSR 地址或位域编码（`[未找到]`）；且如 FMax Override 偏移同样缺乏 RSMU 写命令依据 | 需先从公开内核驱动或经多源交叉核验的维护者源码补齐确切命令号/MSR 地址与单位编码 |

---

## 任务 C：优先实施建议（只列排序依据，不替用户排期）

按 **用户价值 × 实现确定性 × 风险** 排序（不替用户拍板顺序）：

1. **高确定性 / 缺口修复（非新功能）**：
   - **AMD FMax Desktop 表单补齐**：后端与 `73ac3c1` 探针已全通，仅缺 WinForms 输入框，零新硬件风险（属缺口修复）。
   - **Intel GT/Cache 平面与 `0x1AD` 写入、P/E 分组**：旧版已实现且 `IntelMsrBits.cs` 常量已就位，属旧有能力补齐；**但本机为 AMD 9955HX，无法实测任何 Intel 项**，只能做到编译 + Fake 单测。
2. **高确定性 / 新功能（需真机批准）**：
   - **AMD 全核 CO (`0x07` / `0x36`)**：命令号与编码确定（`Zen4Settings.cs` + `RyzenAdj`），与逐核 CO 互为补充；**触碰 SMU 硬件写入，需在本机 9955HX 单独批准实机探测**。
3. **探测前置 / 新功能（需真机批准）**：
   - **AMD Curve Shaper (`0xA6` / `0x84`)**：虽为 Zen 5（9955HX）原生特性且有上游源码编码，但固件是否通过 RSMU 接受、步进范围与 `0x06` CO 的交互均属未知，必须先做只读 `0x84` 探测再决定是否开放写入。
   - **AMD 每核功耗 (`0xC001029A`)**：只读遥测风险低，可先验证 PawnIO `AMDMSR` 白名单是否放行。
4. **暂不具备条件（不建议投入）**：
   - **PBO Scalar / Preferred Core / ICCMax / TM3-TVB / FMax Override 偏移**：无命令号依据，强行猜命令号会触发 `0xFE/0xFD` 或不可预测硬件行为。

---

## Deepseek 若实施需特别注意的 5 条

1. **单位换算与类型隔离必须先给出处，严禁混用**：AMD CO 是无量纲 step（禁标 mV），FMax 是绝对 MHz（非 Override 偏移），RSMU FAST/SLOW 吃 mW（`×1000`）、TDC/EDC 吃 mA（`×1000`，`74df31a` 教训），Intel `0x150` 是 S11.0.10 伏特（`×1.024`）。任何新编码必须附研究库或上游源码出处。
2. **所有新写入能力的真机验证必须「越过阈值」**：不能只写 `0` 或与当前值相同的数就判通过（如 `amd-power-limit.md:82` 教训）；必须写一个明显不同于基线的值并回读比对容差，再写回基线确认复原。
3. **无回读通道不得标记「已生效」**：若某命令像 TDC/EDC 一样无对称 Get 读通道，只能记 `Accepted` / `Unknown` 并禁止伪造 `Applied`；回读值与请求不符时必须如实记 `Diverged` 或 `Failed`。
4. **UI 一律保持 WinForms 原生毛坯**：任何新开放的调校项（FMax、Intel 三平面、未来 Curve Shaper）在 `MainForm` 只能使用原生 `Label`/`TextBox`/`ComboBox`/`CheckBox` 与三语资源文件，不做 WPF 风格柱状图/手风琴/自绘。
5. **写入用户真机的测试必须单独批准，且 Intel 项不在本机跑真机**：本机是 AMD Zen 5（9955HX，非 Zen 4）；任何向 9955HX SMU 发新写命令（如 `0x07` 全核 CO、`0xA6` Curve Shaper）的探测必须先获用户明确批准；所有 Intel 项在本机仅可运行 Fake 单测，严禁声称真机通过。

---

## 计数闭合核对

| 核对维度 | 计数 | 明细 |
|---|---:|---|
| **任务 A 总项数** | **21 项** | AMD **10 项** + Intel **7 项** + 跨厂商 **4 项** |
| **按状态分布** | **21 项** | 已实现 **4 项** + 部分 **8 项** + 缺 **9 项** |
| **任务 B 可行性分级（「缺/部分」共 17 项）** | **17 项** | 可落地 **7 项** + 需先探测 **6 项** + 不可落地/无依据 **4 项** |
| **未找到项标注** | **11 处 `[未找到]`** | 覆盖产品端缺口与研究库无命令号项（PBO Scalar、CPPC、ICCMax、TM3/TVB 等） |
