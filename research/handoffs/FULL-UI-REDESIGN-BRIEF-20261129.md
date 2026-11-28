# Zentwik 全页面 UI 重构预研简报（WinForms 7 页全改，以旧版为基准）

- **目标文件**：`research/handoffs/FULL-UI-REDESIGN-BRIEF-20261129.md`
- **旧版基准**：`Motu-Z/Zentwik` `main` @ `727462601911609e6dacbe3cb8f144246829087a`
- **新版现状**：`Motu-Z/Zentwik` `feat/gui-protocol` @ `eae2b31`（含 `61d5e6e` `ProcessExited`、`6093d25` `power.scheme.activate`、`8f6fff3` FMax/Intel 表单、`46e78dd` 单实例、`c420228` `process.apply`、`bd11d1c` D-02/D-15、`c96bd18` SCM Flag、`89d4f3e` CS/0x07 全链、`eae2b31` ±2mV 容差与本地化 BIOS 提示）
- **研究基准**：`Motu-Z/Zentwik-Next-Research` `main` @ `4283615`
- **定位与红线**：只读施工前设计输入；**不改代码、不跑构建、不替用户裁决、不排期**；WinForms 裸控件毛坯（无主题/强调色/缩放/自绘/动画/第三方包），文案走 `Zentwik.Localization` 三语（界面先不开放切换 ≠ 只做简体中文，严禁硬编码）；`UI_UX_DESIGN_SPEC` / `AI_UI_DESIGN_GUIDANCE` / `prototypes/` 仅作以后参考。

---

## 一、已拍板的设计原则（前置锚点）

1. **电源方案与 Windows 电源计划解耦**：旧版 `PlanService.cs:59-84` 明确 `PowerPlan = PowerSchemeGuid（可选切换哪份 Windows 计划）+ PowerPolicy（AC/DC 子策略快照，null=只引用不改参数）`；`PowerViewModel.cs:496,504-508,556` 明确「方案不能空白新建、应用方案会切走系统计划、本页必须重读」。新版在领域层 `Plans.cs:58-66` 已保留 `BaseSchemeGuid? + Settings`，但 UI 层把 Windows 计划放在电源页 `_powerSchemesGrid`、把 `PowerPlan` 塞在调校页 `_plansGrid`，属**结构性断裂**。
2. **当前值是当前值、方案是方案**：调校页左侧 `_coresGrid` 显示硬件当前值却只读，用户改一个偏移必须走「新建方案→填网格→保存→应用→账本」五步，流程倒置。重构要求：**左侧直接读写硬件，方案管理另放且不互相挤占**。
3. **7 页全改**：以旧版为基准逐页分清「① 旧版有新版没做（缺口修复）」「② 新版新增超旧版」「③ 设计错位」「④ 刻意不做（毛坯/已取消/永久阻塞）」。

---

## 二、7 页逐页重构预研（每页固定四块）

### 页 1：监控页（`_monitorPage`）

- **旧版能力清单（`7274626`）**：
  - 无独立监控页（`01-legacy-inventory.md:23` 明确旧版仅在调度页有 3s 进程维度采样，无系统温度/功耗/逐核频/历史缓冲）。
- **新版现状（`eae2b31`）**：
  - **已实现**：`MainForm.cs:308-357` 含 4 项基础指标标签 + `_capsGrid`（能力表）+ `_historyGrid`（3600 帧环形缓冲）+ `刷新`/`刷新历史` 按钮；后端 `AmdSensorSource.cs:12,180-275` 已采集封装温度（SMN）、封装功耗（RAPL）与逐核频率（APERF/MPERF）。
  - **缺**：实时摘要未展示已采样的封装温度、封装功耗与逐核频率。
- **差距判定**：
  - ① 旧版有新版没做：**0 项**；
  - ② 新版新增超旧版：**3 项**（独立监控页、`TelemetryRingBuffer` 历史表、能力矩阵 `_capsGrid`）；
  - ③ 设计错位：**1 项**（后端 `AmdSensorSource` 已采样温/功/逐核频，`MainViewModel` 已有数据流但监控页未上屏展示）；
  - ④ 刻意不做：**2 项**（每核功耗 `0xC001029A` 用户已取消；实时折线图属 WinForms 毛坯禁止自绘，仅留 `HistoryChanged` 钩子作以后参考）。
- **重构方案（不改代码）**：
  - **控件重排**：保留顶部摘要 + 中部分栏（左 `_capsGrid`、右 `_historyGrid`）+ 底部按钮；在顶部摘要区（`MainForm.cs:312-324`）从 4 行扩为紧凑 2 列多行指标卡：CPU 总占用、内存、封装温度（°C）、封装功耗（W）、最高/平均有效核频（MHz），并在右半区或折叠区增加「逐核频率与负载」精简 `DataGridView`（只读 3 列：逻辑核/CCD、频率 MHz、占用 %）。
  - **后端 op 需求**：**无需新增 op**（复用现有 `telemetry.subscribe` / `telemetry.sample` 与 `TelemetrySampleDto`）。

---

### 页 2：调校页（`_tuningPage` — 最优先，用户点名）

- **旧版能力清单（`7274626`）**：
  - `TuningViewModel.cs:17-160`：支持全核 / 按 CCD / 逐核 CO 滑块直接读写硬件；`FMax` 绝对频率滑块与复位；`TuningViewModel.Intel.cs:96-241` 支持 Intel Core/GT/Cache 三平面电压偏移 + 8 档睿频倍频（`0x1AD`）读写；顶部 `ProfileBar` + 浮层 `ProfileOverlay` 管理方案 CRUD，当前硬件值与方案编辑互不阻塞。
- **新版现状（`eae2b31`）**：
  - **已实现**：`71fcc44` 已将 CO 方案输入改为按 CCD 分组的逐核 `NumericUpDown` + `全部 -1 / +1 / 归零`；`4984791` 已落全核 `0x07`；`c325523`/`73ac3c1` 已落 `hardware.fmax.range` 探测与 `fmax probe`；`1262668`/`89d4f3e`/`eae2b31` 已落 CS 5×3 网格与 `0xFD` 置灰本地化提示。
  - **设计错位**：`MainForm.cs:443-495` 左侧 `_coresGrid` 仅只读展示硬件当前 CO；右下 `_plansBox` 三行堆叠（列表+按钮+`_planForm`），展开 `_planForm` 会把列表挤没；CO/CS/FMax/Intel 输入全绑在「新建方案」里，直接改一个硬件参数必须走 5 步；且 `_plansGrid` 还混入了 `PowerPlan` 与 `SchedulingPlan`。
  - **缺**：无直接写硬件的 `cpu.co.write` / `cpu.fmax.write` / `cpu.intel.write` op；Intel 缺 GT/Cache 平面与 `0x1AD` 写入。
- **差距判定**：
  - ① 旧版有新版没做：**4 项**（左侧直接读写硬件 CO/FMax 入口、Intel GT/Cache 平面电压写入、Intel `0x1AD` 8 档睿频写入、一键恢复出厂基线）；
  - ② 新版新增超旧版：**4 项**（按 CCD 拓扑分组、`0x07` 全核快速路径、Curve Shaper 5×3 表单与 `0xFD` 置灰、`StateLedger` 实时账本表 `_ledgerGrid`）；
  - ③ 设计错位：**3 项**（`_coresGrid` 只读导致读写流程倒置、`_planForm` 展开挤掉 `_plansGrid`、非调校类的 `PowerPlan`/`SchedulingPlan` 混在调校页 `_plansBox`）；
  - ④ 刻意不做：**1 项**（Curve Shaper `0xA6` 在本机 9955HX 受 BIOS/APCB 门控 `0xFD` 永久阻塞，保留 Fake 单测 + 置灰提示；不画自绘滑块，继续用原生 `NumericUpDown`）。
- **重构方案（不改代码）**：
  1. **控件重排**：
     - **左区（直接读写当前硬件）**：`_coresGrid` 改为**可编辑**（或内嵌每核 `NumericUpDown` + 顶部「全部 -1 / +1 / 归零 / 应用到硬件 / 刷新回读」工具条），初值直接填 `0xD5` 回读到的硬件当前值；上方直接放 FMax 当前值输入框（带 `PlaceholderText` 探测窗口）+「应用 FMax」；若为 Intel 平台则显示 Core/GT/Cache 三平面 + 8 档睿频输入框与「应用 Intel」；Curve Shaper 5×3 网格保留置灰门控提示。
     - **右区（调校方案与账本）**：仅保留 `CpuTuningPlan` 列表（或按跨页方案定案）常驻可见，与 `_ledgerGrid` 上下分栏；**`_planForm` 改为按需模态对话框/独立浮层**（复用 `_togglePlanFormButton` 触发，绝不挤压方案列表空间），支持「从当前硬件值另存为方案」。
  2. **两条路径的账本 / 所有权共存语义（核心红线）**：
     - **路径 A「直接写硬件」（新增 `cpu.co.write` / `cpu.fmax.write` / `cpu.intel.write`）**：参照 `process.apply`（`c420228`）模式——写前读当前值作 `Previous`，写后走 `0xD5` / `0x6E` / `0x150` 回读校验，成功后在 `StateLedger` 记为 `Owner = OwnerKind.User`、`Restorable = false`、`Source = "ui:direct"`。场景自动切换或唤醒核对遇到 `Owner=User` 时**跳过不覆盖**，直到用户显式点「释放所有权（`ledger.release`）」或再次主动应用某方案。
     - **路径 B「存成并应用方案」（`plans.save` + `plans.apply`）**：走既有 `PlanCoordinator.ApplyAsync`，记 `Owner = OwnerKind.Plan`（或 `Scene`）、`Restorable = true`；退出场景或点「回退（`plans.revert`）」时按 `Previous` 恢复。两条路径通过 `StateLedger` 的 `Owner` 字段天然隔离，互不打架。
  3. **后端 op 需求**：新增 `cpu.co.write`（支持单核/多核/全核 `0x07` 快速路径）、`cpu.fmax.write`、`cpu.intel.write`（三平面 + `0x1AD`）。

---

### 页 3：进程页（`_processPage`）

- **旧版能力清单（`7274626`）**：
  - `ProcessViewModel.cs`（2236 行，9 个命令）：`ApplyProcessSnapshot`（`:1128` 原地复用行对象）、`ApplyBatchToSelected`（`:1275` 批量改选并同步同名进程）、`SaveRulesToPlanAsync`（`:1465` 保存规则不碰硬件）；`ProcessRefresher.cs`（661 行）：Toolhelp 快照 + 30 秒退避路径缓存（`:526-553`）+ 30 秒/64 点 CPU% 滑窗（`:178-188,488-505`）；`MaskManagerViewModel.cs`（896 行）：独立掩码库 CRUD（最多 32 个）+ 核拓扑勾选器（全选/仅物理核/反选/清空）。
- **新版现状（`eae2b31`）**：
  - **已实现**：`c420228` 已落地 `process.list`（含 `StartTicks` 单查）与 `process.apply`（掩码/优先级/CPU Sets 单次下发 + 清除交还 + `Owner=User` 接管）；`bd11d1c` 已落地 D-02 互斥清理与 D-15 指数退避（**不再重复报**）。
  - **缺**：`_maskGrid`（`MainForm.cs:672`）仍为空占位；CPU% 30s 滑窗与进程完整路径显示待对齐；缺 `EcoQoS` 与拦截 `RealTime`；缺从进程列表直接「保存为调度规则 / 保存到调度方案」的快捷入口。
- **差距判定**：
  - ① 旧版有新版没做：**4 项**（`ProcessRefresher` 路径缓存+30s/64点 CPU% 滑窗展示、`EcoQoS` 档位与 `RealTime` 拦截、从选中进程快捷保存规则至 `SchedulingPlan`、独立掩码库 CRUD 与拓扑勾选器）；
  - ② 新版新增超旧版：**2 项**（`StartTicks` 防 PID 复用单次下发账本化、D-02 双向互斥自动清理）；
  - ③ 设计错位：**1 项**（`SchedulingPlan` 列表与编辑表单目前混在调校页 `_plansBox`，而进程页只有空 `_maskGrid`）；
  - ④ 刻意不做：**0 项**（注：掩码库此前口头后置，但本次全页面重构给出完整设计与判断依据——可用轻量弹出勾选框替代复杂浮层）。
- **重构方案（不改代码）**：
  - **控件重排**：左/上部为进程实时表（列：PID、映像名、CPU%、优先级、当前亲和性/CPU Sets、路径、状态），带过滤搜索框与「应用单次调整 / 清除接管 / 加入规则」按钮；右下区放置 `SchedulingPlan` 规则表（或调度方案列表）+ 轻量掩码库区（`_maskGrid` 接通掩码 CRUD + 弹窗式原生 `CheckBox` 核拓扑勾选器，含全选/仅物理核/反选/清空）。
  - **掩码库判断依据**：旧版 `MaskManagerViewModel` 让用户在多条规则间复用「0-7 物理核」「CCD1 游戏核」等命名掩码，避免手写十六进制/范围串出错；毛坯期可用 1 个轻量模态 `Form` 放 `FlowLayoutPanel` + `CheckBox` 实现，成本低且直接消除手写 `CpuSetSpec` 门槛。
  - **后端 op 需求**：补齐 `process.list` 返回 `CpuPercent`（服务端维护 `ProcessRefresher` 同款 30s/64 点滑窗）与 `ImagePath`（30s 退避缓存）；新增 `masks.list / masks.save / masks.delete`（或随 `StateDocument` 持久化）；`AffinityScheduler` 补 `EcoQoS` 与拦截 `RealTime`。

---

### 页 4：电源页（`_powerPage` — 用户重点纠正）

- **旧版能力清单（`7274626`）**：
  - `PowerViewModel.cs`：Windows 电源计划枚举、切换活动计划、派生新建、改名、删除（内置保护）；AC/DC 各 8 项策略（EPP、Boost 模式、最大/最小处理器状态、系统散热方式、核心停泊最小核心数、空闲禁用、PCIe ASPM）逐项写入、逐项报错后触发 `RefreshActiveScheme`；`PlanService.cs:59-84` 定义 `PowerPlan = PowerSchemeGuid（可选切换）+ PowerPolicy（可选策略快照）`，`PowerViewModel.cs:504-508,556` 在应用 `PowerPlan` 后重读整页。
- **新版现状（`eae2b31`）**：
  - **已实现**：`MainForm.cs:519-604` 含 `_powerLimitsBox`（功耗墙读写）、`_powerSchemesGrid`（Windows 计划 CRUD + `6093d25` `power.scheme.activate` 设为活动）、`_powerBackupsGrid`（JSON+`.pow` 双轨备份还原）；领域层 `Plans.cs:58-66` 已正确建出 `PowerPlan(BaseSchemeGuid?, Settings)`。
  - **设计错位**：① UI 把「Windows 电源计划（`_powerSchemesGrid`）」放电源页，却把「Zentwik 电源方案（`PowerPlan`）」塞在调校页 `_plansGrid`，且应用 `PowerPlan` 后电源页不会自动重读；② `_powerLimitsBox`（AMD 功耗墙）目前是孤立直写框，未进 `StateLedger` 也未归属任何 `Plan`；③ 缺 AC/DC 8 项策略表单。
- **差距判定**：
  - ① 旧版有新版没做：**2 项**（AC/DC 8 项策略参数编辑与逐项 `supported/error` 状态展示、`PowerPlan` 应用后电源页自动重读联动）；
  - ② 新版新增超旧版：**3 项**（注册表全枚举+隐藏模板标识、双轨备份还原 `_powerBackupsGrid`、AMD 功耗墙读写 `_powerLimitsBox`）；
  - ③ 设计错位：**2 项**（`PowerPlan` 与 `_powerSchemesGrid` 拆在两页导致概念断裂；功耗墙直写未进 `StateLedger` 且归属边界模糊）；
  - ④ 刻意不做：**1 项**（9955HX 功耗墙只保留 FAST/SLOW 已验证项与 TDC/EDC，不强行加入不可读的 STAPM 写入）。
- **重构方案（不改代码）**：
  1. **`PowerPlan` 在 UI 的正确表达与两表关系**：
     - **不合并成一张表，而是在电源页并置或上下联动**：左/上为「Windows 系统电源计划（`_powerSchemesGrid`）」（管系统级 GUID：设为活动、派生、改名、删除、备份还原）；右/下为「Zentwik 电源方案（`PowerPlan`）」与「AC/DC 8 项策略编辑区」。
     - **编辑语义**：新建/编辑 `PowerPlan` 时，下拉选择 `BaseSchemeGuid`（可选「不切换，仅改当前活动计划参数」或指定某份 Windows 计划），下方为 AC/DC 8 项 `NumericUpDown`/`ComboBox`（每项带启用勾选框，未勾选=不改/null），应用 `PowerPlan` 成功后自动触发电源页重读（对齐 `PowerViewModel.cs:504-508`）。
  2. **AC/DC 8 项策略逐项 `supported/error` 三元组展示**：在 8 项策略表格/表单每行附带状态列（`支持 / 不支持 / 写入失败原因`），逐项读取/写入返回 `(Guid, Supported, Error?)`，不因单项不支持整份失败。
  3. **功耗墙归属判断**：当前 `CpuTuningPlan`（`Plans.cs:26-45`）**并未包含**功耗墙字段，功耗墙仅在 `_powerLimitsBox` 直写且无账本记录。鉴于功耗墙（FAST/SLOW/TDC/EDC）属硬件 SMU 域且需回退保护，建议后续将其纳入 `StateLedger`（作为 `cpu.power.limit.*`）并明确：**硬件功耗墙留在电源页（或调校页电源子组），不与 Windows `powercfg` 策略混在同一个 `PowerPlan` 里**。
  4. **后端 op 需求**：新增 `power.policy.read`（返回当前活动或指定方案的 8 项 AC/DC 值与 `supported` 状态）与 `power.policy.apply`（逐项写入 + 返回每项结果 + 内部 `RefreshActiveScheme`）。

---

### 页 5：场景页（`_scenesPage`）

- **旧版能力清单（`7274626`）**：
  - `ScenariosViewModel.cs:26,123-192,608`：4 种触发器（进程运行/进程退出/电池/交流）；两级选择器（大类「进程/电源」→ 具体状态）；进程名自动补全候选；优先级数值排序与上移/下移；全局总闸（Master Switch）；`DetachPlan` 脱离策略。
- **新版现状（`eae2b31`）**：
  - **已实现**：`MainForm.cs:397-439` 含 `_scenesGrid`、激活/停用/启用切换/删除/新建折叠表单；`61d5e6e` 已补齐 `ProcessExited` 触发器并走本地化。
  - **缺**：缺全局自动化总闸（只能逐条禁用场景）；缺进程名下拉候选；触发器仍为单级 4 项平铺下拉；缺 `DetachPlan`。
- **差距判定**：
  - ① 旧版有新版没做：**3 项**（全局自动化总闸、触发进程名候选下拉、两级触发选择器或等效清晰分组）；
  - ② 新版新增超旧版：**3 项**（`StateLedger` 退出自动回退、`Owner=User` 不可覆盖、三层确定性仲裁）；
  - ③ 设计错位：**1 项**（无总闸时用户想临时暂停自动化必须逐条关场景）；
  - ④ 刻意不做：**1 项**（条件组合/持续时间属 P2；复杂拖拽排序卡片属设计稿以后参考，毛坯用上移/下移或直接改 `Priority` 数字即可）。
- **重构方案（不改代码）**：
  - **判断依据**：全局总闸与进程候选是**功能缺口**（直接影响可用性与防误输），两级选择器用 2 个联动 `ComboBox`（大类→状态）即可在 WinForms 毛坯实现，不涉及设计稿自绘。
  - **控件重排**：顶部增加「自动化总闸 `CheckBox`（暂停/恢复全部自动触发，状态持久或挂起 `SceneEngine`）」；表单触发器改为「大类（手动/进程/电源）+ 状态（运行/退出 或 交流/电池）」两级 `ComboBox`，进程输入框改为可编辑 `ComboBox`（数据源复用 `process.list` 去重进程名）；保留 `Priority` 数字框与 `RestoreOnExit`。
  - **后端 op 需求**：新增 `scenes.master.get` / `scenes.master.set`（暂停时 `SceneEngine` 停止自动评估，可选是否回退当前自动激活的场景）。

---

### 页 6：日志 / 自检页（`_logPage`）

- **旧版能力清单（`7274626`）**：
  - `LogsViewModel.cs:13-86,165-180`：日志级别过滤（All/Info/Warn/Error）、关键词搜索、日志文件夹体积显示（`LogFolderSizeText`）、打开日志目录、清空日志、复制诊断信息（`BuildDiagnostics`）；`AdvancedViewModel.cs:85-87`：运行自检与导出日志。
- **新版现状（`eae2b31`）**：
  - **已实现**：`MainForm.cs:605-659` 左 `_logGrid` + 右 `_doctorBox`（健康摘要 + 最近错误表）+ `刷新日志`/`刷新自检` 按钮。
  - **缺**：无级别过滤、无关键词搜索、无打开目录/清空/导出诊断包按钮。
- **差距判定**：
  - ① 旧版有新版没做：**5 项**（级别过滤、关键词搜索、打开日志目录、清空日志、复制/导出诊断报告）；
  - ② 新版新增超旧版：**1 项**（结构化 `DoctorService` 健康摘要与最近错误表）；
  - ③ 设计错位：**0 项**；
  - ④ 刻意不做：**0 项**。
- **重构方案（不改代码）**：
  - **控件重排**：`_logBox` 顶部增加工具条：`ComboBox`（级别过滤：全部/Info/Warn/Error）+ 搜索 `TextBox` + 日志目录体积 `Label`；底部按钮区增加「打开日志目录」（本地 `Process.Start(explorer.exe, logDir)`）、「清空日志」（二次确认）、「导出诊断包」（在客户端聚合 `diagnostics.doctor` + `capabilities.list` + `ledger.list` + `diagnostics.log` 存为单份脱敏 `.txt`/`.json`）。
  - **后端 op 需求**：新增 `diagnostics.log.clear`（清空当前内存缓冲与可选旧日志）。

---

### 页 7：设置页（`_settingsPage`）

- **旧版能力清单（`7274626`）**：
  - 拆为通用（主题/强调色/缩放）、行为（开机自启 4 形态、关闭行为、托盘）、高级（防砖、休眠感知、恢复安全默认、清空全部）3 页；托盘菜单可快速切换三类方案。
- **新版现状（`eae2b31`）**：
  - **已实现**：`MainForm.cs:697-770` 保留设置页且有内容（语言下拉、开机自启、关闭进托盘、启动提示 + 内嵌 `_modulesBox` 可选模块启停）；`46e78dd` 已落单实例。
  - **缺**：`UserSettings.cs:14-17` 已定义 `MonitorIntervalMs`/`SensorIntervalMs` 但 UI 未暴露且 `PersistSettingsAsync` 未传；托盘右键仅「显示/退出」，无方案快速切换。
- **差距判定**：
  - ① 旧版有新版没做：**2 项**（采样间隔配置未接、托盘菜单缺方案切换）；
  - ② 新版新增超旧版：**1 项**（内嵌 `_modulesBox` 模块运行时启停）；
  - ③ 设计错位：**0 项**（设置页已正确保留且合并）；
  - ④ 刻意不做：**2 项**（主题/强调色/UI 缩放按 WinForms 毛坯不做；语言下拉当前暂不开放运行时切换 `zh-TW`/`en-US`，但保留控件与三语资源键留缝）。
- **重构方案（不改代码）**：
  - **控件重排**：在 `_settingsBox` 表单中增加「监控刷新间隔（ms，500–5000）」与「传感器采样间隔（ms，500–30000）」两个 `NumericUpDown`，绑定 `MainViewModel` 并在 `PersistSettingsAsync` 全字段传入；语言 `ComboBox` 保持禁用或仅显示 `zh-CN` 并在注释/提示中标注「三语键已就绪，切换逻辑留待后续开放」；托盘方案快捷菜单作为增强项，归属 `ShellBehavior` / `NotifyIcon`（见下节）。
  - **后端 op 需求**：**无需新增 op**（`settings.set` 与 `UserSettingsRules` 已全字段支持）。

---

## 三、跨页架构判断：方案 CRUD 归属（只给依据，不替用户裁决）

`PROJECT_BRIEF.md:13-14` 规定「CPU 调校、电源、调度三种方案保持独立领域对象和生命周期」。当前全量塞在调校页 `_plansBox` 显然不合理。以下给出两种可行方案的正反依据：

| 方案 | 做法 | 正方依据 | 反方依据 | 推荐度（供用户裁决） |
|---|---|---|---|---|
| **方案 A：保持 7 页，按领域拆分方案列表常驻各对应页** | 调校页右侧放 `CpuTuningPlan`；电源页放 `PowerPlan` + `_powerSchemesGrid`；进程页放 `SchedulingPlan` + 规则/掩码；编辑表单全部改为按需弹窗/浮层 | 1. 符合用户「哪页调什么就在哪页存方案」的心智（如改完进程规则直接点「保存到调度方案」）；<br>2. 不增加顶层 Tab 数量，7 页信息密度均衡；<br>3. 完美解决调校页与电源页的方案断裂。 | 跨三类方案的全局对比需要切页查看（但场景页的下拉仍可统一引用三类方案）。 | **推荐作为 WinForms 毛坯期首选** |
| **方案 B：新增第 8 页「方案中心」** | 专门设一页统一管理三类方案的 CRUD 与对比，各业务页只做即时硬件操作 | 1. 形式上最贴合「三方案独立且与即时操作解耦」；<br>2. 各业务页（调校/进程/电源）界面极度纯粹。 | 1. 割裂操作闭环：在进程页配好 5 条规则后还要切到第 8 页才能保存；<br>2. 破坏既有 7 页布局预期。 | 备选 |

---

## 四、后端 op / DTO 需求汇总

为支撑上述 7 页全改，盘点后端新增 vs 复用需求：

| 状态 | op / DTO 名称 | 归属页面 | 核心语义与校验要求 |
|---|---|---|---|
| **新增** | `hardware.co.write`（或 `cpu.co.write`） | 页 2 调校 | 支持全核/多核/单核 offset 写；写前读基线，写后 `0xD5` 回读校验，写入 `StateLedger` 标 **`Owner=User, Restorable=false`** |
| **新增** | `hardware.fmax.write`（或 `cpu.fmax.write`） | 页 2 调校 | 正整数直接下发 `0x70`，`0x6E` 回读裁决，账本记 `Owner=User` |
| **新增** | `hardware.intel.write`（或 `cpu.intel.write`） | 页 2 调校 | 支持 Core/GT/Cache 三平面电压（±2mV 容差）与 `0x1AD` 8 档倍频写入（仅编译+Fake 测） |
| **新增** | `power.policy.read` / `power.policy.apply` | 页 4 电源 | 读写 AC/DC 8 项策略，返回逐项 `(Guid, Supported, Error?)`；写后自动执行 `RefreshActiveScheme` |
| **新增** | `masks.list` / `masks.save` / `masks.delete` | 页 3 进程 | 独立命名掩码库持久化（`StateDocument`），供规则与单次下发复用 |
| **新增** | `scenes.master.get` / `scenes.master.set` | 页 5 场景 | 全局自动化总闸开关，持久化于 `StateDocument` |
| **新增** | `diagnostics.log.clear` | 页 6 日志 | 清空内存环形缓冲（可选清理旧日志） |
| **扩展** | `process.list`（扩展 `ProcessEntryDto`） | 页 3 进程 | 补 `CpuPercent`（30s/64 点滑窗）与 `ImagePath`（30s 退避缓存） |
| **已就绪** | `process.apply`（`c420228`）、`power.scheme.activate`（`6093d25`）、`hardware.fmax.range`（`c325523`）、`settings.set`、`telemetry.*`、`ledger.release` | 跨页复用 | 无需重复发明，直接接入新 UI 控件 |

---

## 五、验证边界与「Deepseek 需注意 8 条」

### 5.1 验证边界分级
- **可 Fake / 单测全覆盖**：全部 WinForms 控件状态切换、CO/CS/FMax/Process/PowerPlan 表单构建、`cpu.co.write` 的 `Owner=User` 账本隔离、D-02/D-15、Intel 三平面与 `0x1AD` 编码/±2mV 容差、`scenes.master`、日志过滤与诊断包导出。
- **必须真机验证（9955HX 管理员/服务态）**：`cpu.co.write` 写后 `0xD5` 回读与 `Owner=User` 防覆盖、`cpu.fmax.write` 钳回 `4450`、`power.policy.apply` 8 项策略逐项 `Supported/Error` 与二次激活、`process.list` CPU% 滑窗与路径权限、`c96bd18` SCM `1066` 重装+重启恢复、合盖唤醒核对。
- **本机永久阻塞（不安排真机写入）**：Curve Shaper `0xA6`（SMU 返回 `0xFD` BIOS/APCB 门控，保留 Fake + 置灰）、OC 定频（`0x6F→0xE6`）、AMD 每核功耗 `0xC001029A`、Intel 全通道真机写入（本机为 AMD）。

### 5.2 Deepseek 需注意 8 条（防踩坑清单）
1. **严格守住「直接写」与「方案写」的所有权隔离**：左侧直接硬件写入必须落 `Owner=User, Restorable=false`（参照 `c420228` `ApplyProcessOnceAsync`），否则后台场景/漂移巡检会在 2 秒内把用户手调值覆盖回去。
2. **绝不把 `_planForm` 塞回列表容器挤占空间**：方案列表必须常驻可见，新建/编辑表单一律走按需浮层或独立小窗（复用 `_togglePlanFormButton`）。
3. **电源页应用 `PowerPlan` 后必须重读系统状态**：对齐旧版 `PowerViewModel.cs:504-508`，应用含 `BaseSchemeGuid` 或策略快照的 `PowerPlan` 后，必须重新拉取活动方案与 8 项策略值刷新电源页。
4. **8 项电源策略禁止「单项失败全盘回滚/吞错」**：必须逐项写、逐项收集 `(Supported, Error)`，全部写完后按需触发一次 `RefreshActiveScheme`。
5. **严禁对 `process.list` 全表调用 `OpenProcess`**：CPU% 滑窗与路径查询（`QueryImagePath`）必须严格复用旧版 `ProcessRefresher.cs:422-641` 的「单次 `CreateToolhelp32Snapshot` + 30 秒失败退避缓存」模式，不得破坏零全表句柄红线。
6. **严禁硬编码任何中文提示或错误文案**：新增按钮、表头、校验错误（含 `0xFD` BIOS 提示）必须同步写入 `strings.zh-CN.json` / `strings.zh-TW.json` / `strings.en-US.json` 三语资源表并走 `_catalog`。
7. **不得引入自绘控件、第三方 UI 库或动画**：WinForms 毛坯只用原生 `TableLayoutPanel` / `SplitContainer` / `DataGridView` / `NumericUpDown` / `ComboBox` / `CheckBox`，折线图与 Bento 卡片只留设计参考。
8. **区分 `1359` / `0xFD` 与 `0xFE` 口径**：不要沿用旧研究文档里过时的「1359 误标 `ERROR_ALREADY_EXISTS`」说法，产品 `89d4f3e` 与 `eae2b31` 已将其修正为 `0xFD` BIOS/APCB 门控本地化提示。

---

## 六、计数闭合汇总

- **覆盖页面数**：**7 页**（监控、调校、进程、电源、场景、日志/自检、设置）。
- **7 页各自缺口数（① 类「旧版有新版没做」+ ③ 类「设计错位」）**：
  - 页 1 监控：缺口 0 + 错位 1 = **1** 项；
  - 页 2 调校：缺口 4 + 错位 3 = **7** 项；
  - 页 3 进程：缺口 4 + 错位 1 = **5** 项；
  - 页 4 电源：缺口 2 + 错位 2 = **4** 项；
  - 页 5 场景：缺口 3 + 错位 1 = **4** 项；
  - 页 6 日志/自检：缺口 5 + 错位 0 = **5** 项；
  - 页 7 设置：缺口 2 + 错位 0 = **2** 项；
  - **合计**：旧版有新版没做 **20** 项 + 设计错位 **8** 项 = **28** 项待重构项（另含新版新增超旧版 **15** 项、刻意不做 **7** 项）。
- **跨页设计错位数**：**4** 项核心跨页错位（① 调校页只读迫使走 5 步方案；② `PowerPlan` 与 `_powerSchemesGrid` 跨两页断裂；③ 三类方案混挤调校页 `_plansBox`；④ 功耗墙直写孤立于 `StateLedger`）。
- **新增后端 op 数**：**9** 个新增 op（`cpu.co.write`、`cpu.fmax.write`、`cpu.intel.write`、`power.policy.read`、`power.policy.apply`、`masks.list/save/delete` 3 个、`scenes.master.get/set` 2 个算作 1 组开关共 2 个、`diagnostics.log.clear`——按独立 op 名计共 **11** 个新 op + **1** 个扩展 DTO `process.list`）。
