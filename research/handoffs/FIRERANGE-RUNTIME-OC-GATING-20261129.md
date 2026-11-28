# Fire Range（Ryzen 9 9955HX）运行时 OC / Curve Shaper 固件门控结论

- **目标文档**：`research/handoffs/FIRERANGE-RUNTIME-OC-GATING-20261129.md`
- **产品基线**：`Motu-Z/Zentwik` `feat/gui-protocol` @ `89d4f3e98eba2dc7806af29c796564974816ec04`（本地只读归档参考 `100e9c0`）
- **研究基线**：`Motu-Z/Zentwik-Next-Research` `main` @ `83b8cd32af250dd8180a8999e762e710fc2127a4`
- **真机环境**：AMD Ryzen 9 9955HX，Family `1Ah`（26），Model `44`（`0x2C`，Fire Range，Zen 5），SMU `0x04621A00`，16C/32T（**Zen 5，非 Zen 4**）
- **定位与约束**：只读分析与研究结论沉淀；**不修改产品代码、不跑构建、不直接修改 `INDEX.md` / `GLOSSARY.md`、不替用户裁决**。

---

## 1. 核心结论与定案（Executive Summary）

1. **排除 Zentwik 实现错误（`observed`）**：用户与 Windows 侧 AI（Deepseek）在 Ryzen 9 9955HX（SMU `0x04621A00`）上进行的对照实测表明，**SMU Debug Tool 与 Zentwik 写入 Curve Shaper（`0xA6`）均失败**，且 SMU 统一返回 **`0xFD`（前置条件未满足）**而非 **`0xFE`（未知命令）**。这证明 SMU 固件认识 `0xA6` 消息号，但在当前运行时策略下拒绝执行。
2. **门控根因（`derived`）**：本机 Fire Range 的 OC / Curve Shaper 使能落在 **BIOS / APCB** 层，运行时 SMU 邮箱处于门控拦截状态——即**"BIOS 内可改、Windows 运行时工具不能改"**的同一根因。
3. **验证与测试定案（`observed`）**：
   - `0xA6` 真机写入验证在本机**永久阻塞**，后续不再安排真机写入用例；
   - Curve Shaper 在测试矩阵中保留 **Fake 单元测试** + **不支持降级真机验证**（已实测通过：`notApplied`、跳过 1、CO 账本未受影响）。
4. **其他已验证能力边界（`observed`）**：
   - **Curve Optimizer（CO）**：逐核 `0x06` 与全核 `0x07` 均已在真机完成写入验证；
   - **FMax**：`0x6E` / `0x70` 邮箱通道未被拒绝，但抬频写入会被固件钳回基准上限（基线 `4450` MHz，写 `5000` 后回读仍为 `4450` MHz）。

---

## 2. 与研究库既有结论的对齐与差异核对

下表将本次真机结论与研究库正本逐项核对，说明一致性、差异及证据链演进：

| 研究文档与位置 | 既有研究表述 | 本次真机实测结果 | 一致性判定与差异说明 |
| :--- | :--- | :--- | :--- |
| `knowledge/hardware/cpu/amd-curve-optimizer.md:26-29, 140, 156` | Curve Shaper 5×3=15 点（`0xA6` Set / `0x84` Get）在 Zen 5 固件上标注为 `Inferred / Unverified`（基于 `Zen4Settings.cs` 源码推断）。 | **实测（`observed`）**：`0xA6` 被识别（不返回 `0xFE`），但 SMU Debug Tool 与 Zentwik 均返回 `0xFD`（前置条件未满足）。 | **演进更新（补齐真机证据）**：命令号存在性得到间接印证，但在 Fire Range（SMU `0x04621A00`）默认 BIOS/APCB 配置下确认为**运行时门控不可写**，不再是"未知/未测"。 |
| `knowledge/hardware/cpu/amd-smu.md:75` | 明确区分 FMax 与 OC 定频命令族：定频 `0x5A/0x5C/0x5D` 在 9955HX 被关闭（`0x6F→0xE6`、`0x2C` 不存在），但 FMax `0x6E/0x70` 未被拒绝（注记：写入证据待复核）。 | **实测（`observed`）**：FMax `0x6E/0x70` 邮箱未拒绝，但抬频写 `5000` 回读仍被固件钳回 `4450` MHz 基线。 | **一致且补充细节**：印证了"FMax 不被邮箱拒绝"，同时补充了**运行时抬频存在固件钳位上限**的边界（只降不升或受限于熔断/BIOS 上限）。 |
| `research/LEGACY_POWER_CONTROL_INVESTIGATION.md:220-238, 283-285, 361-363` | 记录 9955HX 上 SMU 功耗写入返回 `0xFD`（`REP_MSG_CmdRejectedPrereq`），定频 `0x6F→0xE6` / `0x2C` 不存在；推断 BIOS/固件对运行时写通道存在前置门控。 | **实测（`observed`）**：Curve Shaper `0xA6` 同样返回 `0xFD`，与 SMU Debug Tool 行为一致。 | **高度一致（同源门控印证）**：与此前功耗写入 `0xFD`、OC 定频关闭共同指向 Fire Range 移动端/HX 平台在 BIOS/APCB 层面收紧了运行时 SMU 写入前置条件。 |
| `research/02-hardware-access.md:282` & 产品 `AmdSmuTuningProvider.cs:1081`（`100e9c0` 基线；`89d4f3e` 位于 `:1180+` 附近） | `02-hardware-access.md:282` 解析 PawnIO NTSTATUS 映射：`STATUS_UNSUCCESSFUL` (Win32 `31`)→`0xFF`，`STATUS_INVALID_INFO_CLASS` (Win32 `87`)→`0xFE`，`STATUS_INTERNAL_ERROR` (Win32 `1359`)→`0xFD`。而产品代码 `:1081` 将 Win32 `1359` 误标为 `ERROR_ALREADY_EXISTS`（"已有在途操作"）。 | **实测（`observed`）**：`0xA6` 失败正是触发 `0xFD` 前置条件门控，而非驱动"已有在途操作"并发冲突。 | **发现产品侧文案/归因偏差（`derived`）**：产品代码将 Win32 `1359` 统一解释为并发在途，导致 `0xFD`（前置条件未满足）无法被正确识别和提示。 |

---

## 3. Fire Range（SMU `0x04621A00`）三级命令状态表

按 **本机可用（3 项） / 本机运行时门控（2 组） / 未知或未测（1 类）** 分级汇总，全部附带 `file:line` 与证据分级：

### 3.1 本机可用（Available on Host — 3 项）

| 能力 / 命令 | RSMU 命令号 | 代码与研究库位置（`file:line`） | 本机实测状态 | 证据分级 |
| :--- | :--- | :--- | :--- | :--- |
| **1. CO 逐核读写** | 写 `0x06` / 读 `0xD5` | 研究：`amd-smu.md:34`、`amd-curve-optimizer.md:20`<br>产品：`AmdSmuTuningProvider.cs:84-165`（`89d4f3e`）、`:1152`（`100e9c0`） | **已真机验证可用**：逐核下发与回读正常闭环。 | `observed` |
| **2. CO 全核写入** | 写 `0x07` | 研究：`amd-smu.md:52`<br>产品：`AmdSmuTuningProvider.cs`（`4984791` 引入 `0x07` 路径） | **已真机验证可用**：全核写入与逐核 `0xD5` 回读正常闭环。 | `observed` |
| **3. FMax 频率上限** | 读 `0x6E` / 写全核 `0x70` | 研究：`amd-smu.md:34, 47-48, 75`<br>产品：`AmdSmuTuningProvider.cs:173-255, 1152`（含 `73ac3c1` 探针） | **邮箱可用但抬频受限**：命令不被固件拒绝，但写高于基准的值会被钳回（基线 `4450` MHz，写 `5000` 回读仍为 `4450` MHz）。 | `observed` |

### 3.2 本机运行时门控（Runtime-Gated on Host — 2 组）

| 能力 / 命令族 | RSMU 命令号 | 代码与研究库位置（`file:line`） | 本机实测状态与门控表现 | 证据分级 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Curve Shaper（5×3=15 点）** | 写 `0xA6` / 读 `0x84` | 研究：`amd-smu.md:52`、`amd-curve-optimizer.md:26-29`<br>产品：`AmdSmuTuningProvider.cs`（`bc79917`、`89d4f3e`）+ `CurveShaperMargin.cs:12-25` | **运行时门控拒绝（`0xFD`）**：SMU Debug Tool 与 Zentwik 均返回 `0xFD`（非 `0xFE`），BIOS/APCB 未开放运行时写入；`0x84` 探测/回读受同一前置门控约束。 | `observed`（`0xA6` 实测 `0xFD`）<br>`derived`（BIOS/APCB 门控归因） |
| **2. OC 定频命令族（含前置探测）** | `0x5A / 0x5C / 0x5D`（探测 `0x6F`、`0x2C`） | 研究：`amd-smu.md:75`、`LEGACY_POWER_CONTROL_INVESTIGATION.md:234-236, 283, 361` | **固件关闭 / 不可用**：`0x6F` 返回 `0xE6`（`IsOverclockable=0`），`0x2C` 返回 `0x80070057`（不存在），定频能力在固件层被禁用。 | `observed`（既有文档实测记录） |

### 3.3 未知 / 未测（Unknown / Untested — 1 类）

| 能力 / 命令族 | 涉及命令号 | 代码与研究库位置（`file:line`） | 当前状态 | 证据分级 |
| :--- | :--- | :--- | :--- | :--- |
| **其余 Zen 5 未探测命令** | 如 MP1 侧 `0x35/0x36`、OC 频率变体 `0x5F/0x60`（MP1 `0x26/0x27`）、SMU 功耗/电流限值写入等 | 研究：`amd-smu.md:49, 52`、`LEGACY_POWER_CONTROL_INVESTIGATION.md:220, 285` | 在 `89d4f3e` 产品基线中尚未针对本机 `0x04621A00` 进行独立运行时门控矩阵逐一实测；功耗写入在历史调查记录中曾报 `0xFD`（缺原始 `worker-*.log` 一手复现）。 | `unknown` |

---

## 4. `0xFD` vs `0xFE` 的诊断价值与 UI / 报错文案改进建议

### 4.1 协议层诊断区分（`observed` + `derived`）
根据 `research/02-hardware-access.md:282` 与 PawnIO `RyzenSMU` 映射规律：
- **`0xFE`（`SMU_UnknownCmd` → `STATUS_INVALID_INFO_CLASS` → Win32 `87`）**：表示当前 SMU 固件版本**根本不认识该命令号**（协议不支持、家族/SMU 版本不匹配或命令号映射错误）。
- **`0xFD`（`SMU_Prereq` / `REP_MSG_CmdRejectedPrereq` → `STATUS_INTERNAL_ERROR` → Win32 `1359`）**：表示 SMU **认识该命令号**，但**前置条件未满足**（例如 BIOS/APCB 未开启对应 OC/Curve Shaper 开关、处于平台安全锁态或特定功耗状态）。

### 4.2 当前产品代码的误判点与改进建议
- **现状问题（`observed`）**：`AmdSmuTuningProvider.cs:1081`（`100e9c0` 基线；`89d4f3e` 同段）将 Win32 `1359` 统一映射为 `"驱动报告已有在途操作（ERROR_ALREADY_EXISTS），稍后重试可恢复"`。虽然 `0x03`（PM 表）偶发 `1359` 确可通过重试恢复（见 `:712`），但对于 **`0xA6` / `0x84` / 写入类命令**持续返回 `1359`，实质是 **`0xFD` 固件前置门控拒绝**，重试无法恢复且会误导排查方向。
- **建议改进方向（仅建议，不修改产品代码）**：
  1. **区分上下文语义**：对只读高频轮询命令（如 `0x03`）偶发 `1359` 保留重试逻辑；对调校写入/能力探测命令连续返回 `1359`（`0xFD`）时，归类为**"固件前置条件未满足 / 运行时被 BIOS 门控"**，不要笼统提示"已有在途操作"。
  2. **UI 错误文案导向**：当检测到 `0xFD` 时，向用户明确提示**"当前平台固件（BIOS/APCB）未开放运行时写入权限，请在 BIOS 中启用对应超频/Curve Shaper 选项后重试，而非软件故障"**；当检测到 `0xFE` 时，提示**"当前 SMU 固件不支持该命令"**。

---

## 5. 对 `knowledge/INDEX.md` 与 `knowledge/GLOSSARY.md` 的更新建议（只建议不修改）

经核对两份索引正本的当前内容，建议在后续知识库维护窗口做如下增量补充：

1. **`knowledge/INDEX.md`**（核对行 `:22`、`:24`）：
   - **建议补充**：在 `amd-curve-optimizer.md`（`:22`）或 `amd-smu.md`（`:24`）的摘要中，补充一句**"含 Fire Range（9955HX / SMU `0x04621A00`）实测边界：CO `0x06/0x07` 可用、FMax `0x6E/0x70` 抬频被固件钳回、Curve Shaper `0xA6` 返回 `0xFD` 受 BIOS/APCB 门控"**，并新增本简报 `research/handoffs/FIRERANGE-RUNTIME-OC-GATING-20261129.md` 的索引条目，避免后续 AI 再次把 `0xA6` 失败误判为 Zentwik 编码错误。
2. **`knowledge/GLOSSARY.md`**（核对行 `:12`、`:41`）：
   - **建议补充 `Curve Shaper` 条目（`:12`）**：在现有说明后补充"在 Fire Range 等移动端/HX 固件上可能受 BIOS/APCB 运行时门控（SMU 返回 `0xFD`），需在 BIOS 侧开启或降级为不支持"。
   - **建议补充 `SMU` 条目（`:41`）**：增加 `0xFD`（前置条件未满足 / 固件门控）与 `0xFE`（未知命令）的返回码区分说明，作为硬件排障的统一术语口径。

---

## 6. 数量闭合校验

- **本机可用命令项**：`3` 项（CO 逐核 `0x06`/`0xD5`、CO 全核 `0x07`、FMax `0x6E`/`0x70` 含钳位边界）。
- **本机运行时门控命令组**：`2` 组（Curve Shaper `0xA6`/`0x84` 返回 `0xFD`；OC 定频 `0x5A/0x5C/0x5D` 伴随 `0x6F→0xE6` / `0x2C` 不存在）。
- **未知 / 未测命令类**：`1` 类（其余 Zen 5 未逐一实测命令；其中历史文档中功耗写入 `0xFD` 的原始 `worker-*.log` 仍标记 `[未找到]`）。
- **既有研究对齐核对项**：`4` 项（`amd-curve-optimizer.md`、`amd-smu.md`、`LEGACY_POWER_CONTROL_INVESTIGATION.md`、`02-hardware-access.md` + `AmdSmuTuningProvider.cs`）。
