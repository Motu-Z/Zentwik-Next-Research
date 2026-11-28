# 产品 `feat/gui-protocol` @ `89d4f3e` 系统性静态审查报告

> **基线**：产品 `Motu-Z/Zentwik` `feat/gui-protocol` @ `89d4f3e98eba2dc7806af29c796564974816ec04`（结合本地基线 `100e9c0` 及 `2d9351d`..`89d4f3e` 全量补丁）；研究 `Motu-Z/Zentwik-Next-Research` `main` @ `e3a90d7`。  
> **性质**：纯只读静态源码审计（`CS-CO-POSTIMPL-REVIEW` 扩展），不改产品代码、不跑构建、不替用户裁决，不重复 R-1..R-6 及已搁置/已判定项。所有结论标 `observed` / `derived` / `unknown`，缺项写 `[未找到]`。

---

## 六维度审查总表

| 维度 | 发现数 | 最高严重度 | 核心结论摘要 |
|---|---:|---|---|
| **1. 硬编码与本地化** | **2** | **中** | 三语键（`en-US`/`zh-CN`/`zh-TW`）100% 对称，`PlaceholderText` 与 CO/CS 网格均走 `_catalog`；但服务端 `CoreException` / `error` 为硬编码简体中文且被 `ShowNotice` 直接展示到 UI |
| **2. 一手源码 / 协议一致性** | **1** | **低** | 所有 AMD SMU（`0x06/0x07/0x0A/0x6E/0x70/0x84/0xA6/0x56/0xCB/0x57/0x58`）与 Intel MSR（`0x150/0x1AD`）均与一手上游源码一致；`CurveShaperMargin.Encode`（`89d4f3e`）与 `0x84` 解包经验证严格互逆 |
| **3. 账本 / 生命周期分支覆盖** | **2** | **中** | `cs.tier.*` 在 `89d4f3e` 已补齐 `ReadTarget` 与 `ReapplyTarget` 顺序、`FormatCurveShaperTriple` 三处一致；但 `cpu.intel.voltage` `EquivalentFor` 缺 `±2 mV` 容差，`power.active` 仍为无 `Acquire` 死分支 |
| **4. 验证级别表述渗透** | **1** | **中** | `FakeHardware` 测试（CS/全核 CO/网格）表述诚实；但 `README.md:122` 笼统声明真机验证范围，未随新合入的 CS `0xA6` / 全核 CO `0x07` 显式区分「待真机验证」 |
| **5. `AI_WORK_RULES` 红线复查** | **1** | **低** | §4 进程枚举（`NtQuerySystemInformation(5)`）、§5 调度退避/D-02/PID 复用、写入单位均合规；`Registry` 仅用于只读枚举隐藏电源键、CPU 名与桌面 `Run` 自启 |
| **6. 注释审查（缺失 + 赘余）** | **7** | **中** | 建议**补 3 处**（单位/编码出处与已知取舍）、**删 2 处**（错位重复 XML 注释与过时构造列名）、**改写 2 处**（验证口径与冗余说明） |

---

## 1. 硬编码与本地化（2 项发现）

| 编号 | 发现与分类 | 证据（文件:行 + 级别） | 严重度 | 建议 |
|---|---|---|---|---|
| **L-1** | ① **后端错误文案硬编码简体中文透传至 UI**：`AgentSession.ValidatePlan:962-983`（`bc79917`）、`PlanCoordinator.cs:2185`（`89d4f3e`）等 `CoreException`/错误串为硬编码简体中文；Desktop `MainViewModel.cs` 调 `ShowNotice(ex.DetailOrMessage(), isError: true)` 直接向用户展示 | `AgentSession.cs:962-983`、`PlanCoordinator.cs:2185`、`MainViewModel.cs:1081`（`observed`） | **中** | 在错误码层返回稳定 `ErrorCode` + 结构化参数，由 Desktop 按 `_catalog` 映射三语提示 |
| **L-2** | ②/③ **三语对称与控件文本合规**：`strings.zh-CN/zh-TW/en-US.json` 键集 100% 对称（`100e9c0` 163 键至 `71fcc44` 累计增量均三语同步）；`CO/CS`、`CCD N`、`CN` 属通用缩写；`_planFMaxBox.PlaceholderText` 走 `_vm.FMaxRangeHint`（`MainForm.cs:1278`）；`MainForm` 构造 `NewGrid` 中文列头会被 `AddHeaders` 覆盖 | `1262668`、`71fcc44`、`MainForm.cs:946-956,1278`（`observed`） | **低** | 保持现状；可清理 `MainForm.cs:66-170` 构造器中已被 `AddHeaders` 覆盖的初始中文列头（见 C-5） |

---

## 2. 一手源码 / 协议一致性（1 项发现）

- **全量命令号与编码核对（`observed`）**：
  - `0x06`/`0xD5`（逐核 CO）：`(mask & 0xFFF0_0000u) | (unchecked((uint)offset) & 0xFFFFu)`（`AmdSmuTuningProvider.cs:148`），与 `ZenStates-Core` `Utils.cs:180-184` 一致。
  - `0x07`（全核 CO）：`unchecked((uint)offset) & 0xFFFFu`（高 16 位清零，`4984791` `:376`），与 `SetPsmMarginAllCores.cs:91` 一致。
  - `0x0A`/`0x7C`（Zen 2/3 CO）、`0x6E`/`0x70`（FMax Get/Set）：与 `amd-smu.md:31-48`、`Zen4Settings.cs` 一致。
  - `0x84`/`0xA6`（Curve Shaper）：`89d4f3e` 新增 `CurveShaperMargin.Encode`（`CurveShaperMargin.cs:12-35`）打包 `(EncodeBand(high)<<24) | (EncodeBand(medium)<<16) | (EncodeBand(low)<<8) | (1u<<7) | ((uint)tier & 0x7Fu)`，与 `SetCurveShaperMargin.cs:15-35` 逐位一致；且经 `CurveShaperMarginTests.Encoding_Is_Inverse_Of_0x84_Decoding`（`:55-68`）验证与 `0x84` 解包 `(byte)((result[tier] >> (8*(band+1))) & 0xFF) → sbyte` 严格互逆（含负补码 `-30/-7` 与 `tier & 0x7F`）。
  - `0x56/0xCB/0x57/0x58`（PPT/TDC/EDC）：`PowerLimitWire.FromUserValue`（`74df31a`）统一 `×1000`（W→mW、A→mA），与 `Zen4Settings.cs` 一致。
  - Intel `0x150`/`0x1AD`：`IntelMsrBits.cs:14-60` 编码与 `intel-undervolt` `undervolt.c:53-57`（`Inferred`）及 Intel SDM 小端布局一致。

| 编号 | 发现 | 证据（文件:行 + 级别） | 严重度 | 建议 |
|---|---|---|---|---|
| **P-1** | 依赖 `0x07` / `0xA6` 回读不代表硬件效果已核验（`0xA6` 在 `89d4f3e` 已修正编码，但至今仍仅通过 Fake 单测，尚未在 9955HX 管理员会话执行真机 `0x84`/`0xA6` 探测） | `CurveShaperApplyTests.cs`、`AllCoreCoTests.cs`（`observed`） | **低** | 按既定计划先在管理员会话只读探测 `0x84`，再由用户批准 `0x07`/`0xA6` 写入验证 |

---

## 3. 账本 / 生命周期分支覆盖矩阵（2 项发现）

| 账本目标 | `IsResumeTarget` | `ReadTarget` | `ReapplyTarget` | `RestoreTarget` | `EquivalentFor` | `ReleaseTargets` / `HasHeldEntries` | `AcquireOutcome` | `MarkReverted` |
|---|---|---|---|---|---|---|---|---|
| `cpu.co.*` | ✓ (`:307`) | ✓ (`:1735`) | ✓ (`:321`) | ✓ (`:1634`) | exact (`null`) | ✓ (`ApplyCurveShaper`) / ✓ | ✓ (`ApplyAllCoreCo` `89d4f3e` 已修) | `MarkReverted` |
| `cs.tier.*` | ✓ (`:359`) | ✓ (`89d4f3e` `:2873`) | ✓ (`89d4f3e` `:370`) | ✓ (`:2578`) | exact (`null`) | ✓ (`89ff270`) / ✓ | ✓ (`89d4f3e` `:2315` 已修) | `MarkReverted` |
| `cpu.fmax` | ✓ (`:308`) | ✓ (`:1728`) | ✓ (`:333`) | ✓ | `±10 MHz` (`:312`) | — / ✓ | ✓ | `MarkReverted` |
| `cpu.intel.voltage` | ✓ (`:309`) | ✓ (`:1721`) | ✓ (`:346`) | ✓ | **✗ (`null` 缺 `±2 mV`)** | — / ✓ | ✓ | `MarkReverted` |
| `cpu.power.limit.*` | ✓ (`40c049a`) | ✓ | ✓ | ✓ | exact / 0.8 逻辑 | — / ✓ | ✓ | `MarkRevertedUnverified` (TDC/EDC) |
| `power.active` | ✗ | ✓ (`:1747`) | ✗ | ✓ (`:1647`) | `null` | — / ✓ | **未接线（死分支）** | `MarkReverted` |
| `sched.*` | ✗ (`Watcher`) | ✗ | ✗ | ✓ (`:1676`) | `null` | — / ✓ | ✓ | `MarkReverted` |

- **`FormatCurveShaperTriple` 一致性（`observed`：已闭合）**：`89d4f3e` `PlanCoordinator.cs:2925` 定义 `FormatCurveShaperTriple`（`CultureInfo.InvariantCulture` `"{0},{1},{2}"`），在 `ApplyCurveShaper`（`:2310,2343`）与 `ReadTarget`（`:2878`）三处统一调用，与 `TryParseCurveShaperTriple`（`Split(',')`）完全匹配；`ReapplyTarget`（`:370`）也已移至 `int.TryParse` 之前。

| 编号 | 发现 | 证据（文件:行 + 级别） | 严重度 | 建议 |
|---|---|---|---|---|
| **B-1** | **`cpu.intel.voltage` 缺少 `EquivalentFor` 容差**：`IntelMsrTuningProvider.cs:114` 写后校验允许 `±2 mV` 量化误差（`1/1024 V` 定点舍入），但 `PlanCoordinator.EquivalentFor`（`:311-312`）仅处理 `cpu.fmax`，导致 `Intel` 电压若产生 1 mV 量化差会在唤醒/漂移检测被误判 | `PlanCoordinator.cs:311-312`、`IntelMsrTuningProvider.cs:114`（`observed`） | **中** | 在 `EquivalentFor` 为 `cpu.intel.voltage` 补充 `±2 mV` 容差比对 |
| **B-2** | **`power.active` 死分支**：`ReadTarget`（`:1747`）与 `RestoreTarget`（`:1647`）已有实现，但无任何调用方 `Acquire("power.active", ...)`（上批 `power.scheme.activate` 预研已记录） | `PlanCoordinator.cs:1226-1228,1647,1747`（`observed`） | **低** | 待后续允许 `PowerPlan` 切换活动方案时再接入，用户主动切换不走 `Plan` 账本 |

---

## 4. 验证级别表述渗透（1 项发现）

| 编号 | 发现 | 证据（文件:行 + 级别） | 严重度 | 建议 |
|---|---|---|---|---|
| **V-1** | **`README.md:122` 真机验证清单未随新合入能力边界更新**：`README.md:122` 列出「已实现并真机验证」项，而新增的 Curve Shaper (`0xA6`)、全核 CO (`0x07`) 与 Intel 均仅通过 Fake/编解码单测，需确保文档不产生「全 CPU 调校均已真机闭环」的误解 | `README.md:117,122`（`100e9c0` `observed`；`89d4f3e` 未见修改 `README.md`） | **中** | 在 `README.md` 明确把 Curve Shaper `0xA6` 与全核 CO `0x07` 归入「仅模拟/编解码单测，待真机探测」 |

---

## 5. `AI_WORK_RULES` 红线复查（1 项发现）

- **§4 进程枚举（`observed`：合规）**：`40c049a` 新增 `NativeProcessSnapshot` / `WindowsProcessInventory` 使用 `NtQuerySystemInformation(SystemProcessInformation=5)` 一次快照，无全表 `OpenProcess`。
- **§5 调度红线（`observed`：合规）**：`c3a4bc5` 已补 `SchedulingEnforceTests` 退避集成测试；`bc79917` 上下文可见 `ClearOppositeSide`（D-02 互斥清理）；`PlanCoordinator.cs:1679` 校验 `ProcessStartTicks` 防 PID 复用。
- **写入单位（`observed`：合规）**：`PowerLimitWire.FromUserValue`（`×1000`）、`AmdSensorDecoder`（`2^-ESU` J）、`CurveShaperMargin`（`sbyte`）均符合规范。

| 编号 | 发现 | 证据（文件:行 + 级别） | 严重度 | 建议 |
|---|---|---|---|---|
| **R-01** | **注册表读取清单确认**：`Win32PowerPolicyService.cs:100` 读 `HKLM\...\PowerSchemes`（因 `powrprof` 无隐藏方案枚举接口，仍以注册表键存在性为准）；`ShellBehavior.cs:69-120` 读写 `HKCU\...\Run`；`WindowsSystemInfo.cs:82` 读 CPU 名称。均非服务安装/配置权威源冲突 | `Win32PowerPolicyService.cs:100`、`ShellBehavior.cs:69-120`、`WindowsSystemInfo.cs:82`（`observed`） | **低** | 保持现状（`Win32PowerPolicyService` 已在 `:88` 注释失败退回可见列表） |

---

## 6. 注释审查：缺失 + 赘余（共 7 项：补 3 · 删 2 · 改写 2）

| 编号 | 建议 | 位置（文件:行） | 问题描述与依据 | 严重度 |
|---|---|---|---|---|
| **C-1** | **补** | `AmdSmuTuningProvider.cs:148` | `0x06` CO 写入位打包 `(mask & 0xFFF0_0000u) \| (offset & 0xFFFFu)` 缺少一手源码出处注释（建议补注 `ZenStates-Core Utils.cs:180-184`） | **低** |
| **C-2** | **补** | `IntelMsrBits.cs:24,59-60` | `MillivoltsPerStep = 1000.0 / 1024.0`（`×1.024`）未注明属 `Inferred` 社区逆向口径（`intel-undervolt`）而非 Intel 官方文档 | **中** |
| **C-3** | **补** | `PlanCoordinator.cs:1282`（`89ff270`） | `ReleaseTargets(cs.tier.*)` 处建议补注「已知取舍：回退发生在写入前，CO 写入失败不补回已释放的 CS」 | **低** |
| **C-4** | **删** | `MainViewModel.cs:546-547`（`71fcc44`） | 出现双 `/// <summary>` 注释（前一条 `FMax 上限...` 悬空错位贴在 `NewPlanSpec` 上方，与下方 `NewPlanFMax` 重复），**直接误导阅读** | **中** |
| **C-5** | **删** | `MainForm.cs:66-170`（`100e9c0`） | 构造 `NewGrid(...)` 时传入的硬编码中文列头随后被 `AddHeaders(...)` 全部覆盖，属冗余死字面量 | **低** |
| **C-6** | **改写** | `README.md:117-122` | 改写为明确区分「已真机闭环（逐核 CO/FMax/FAST-SLOW）」与「仅 Fake/位域单测（Curve Shaper `0xA6`/全核 CO `0x07`/Intel）」 | **中** |
| **C-7** | **改写** | `PlanCoordinator.cs:1226-1228` | `ApplyPower` 中关于 `BaseSchemeGuid` 不隐含切换的 3 行现象复述可精简为单句约束说明（不重复 what） | **低** |

---

## 高风险条目清单

- **`[未找到]` 高风险条目**：经逐维核查，`89d4f3e` 已修复上一轮的 R-1（`0xA6` 编码）与 R-2（`ReadTarget` 遗漏 `cs.tier.*`），本轮新增发现最高严重度为 **中（6 项）**，**高风险条目数为 0 项**。

---

## 计数闭合核对

| 核对维度 | 计数 | 明细 |
|---|---:|---|
| **六维度发现总数** | **14 项** | 维度 1(**2**) + 维度 2(**1**) + 维度 3(**2**) + 维度 4(**1**) + 维度 5(**1**) + 维度 6(**7**) |
| **按严重度分布** | **14 项** | 高 **0 项** + 中 **6 项**（L-1, B-1, V-1, C-2, C-4, C-6） + 低 **8 项** |
| **注释项数明细** | **7 项** | 建议**补 3 项**（C-1, C-2, C-3） + 建议**删 2 项**（C-4, C-5） + 建议**改写 2 项**（C-6, C-7） |
| **未找到项标注** | **1 处 `[未找到]`** | 本轮未发现新增高风险功能阻断缺陷 |
