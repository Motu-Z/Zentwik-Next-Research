# Research 索引

本目录保存**研究报告、实验数据、技术调查与阶段交接**——原始过程与证据。经过核验、可长期复用的结论已提炼到 [`knowledge/`](../knowledge/)，正式决策在 [`decisions/`](../decisions/)。

**状态列含义**：`现行` = 结论仍成立、可作依据；`部分` = 主体有效、局部结论已被后续提交或路线变更覆盖；`历史` = 过程记录，仅用于追溯，不要按其中的"缺口"重新开工。

## 全部报告（43 篇）

| 日期 | 报告 | 主题 | 一句话结论 | 状态 |
|---|---|---|---|---|
| 2026-11-25 | [01-legacy-inventory.md](01-legacy-inventory.md) | 旧版能力与实现盘点（基线 `bc3c59b` / 2.6.0-can16） | 旧版 46 命令、三方案与硬件通道的真实行为清单；旧 `main` 其后 10 个提交均为 CI，盘点实质未过期 | 现行 |
| 2026-11-25 | [02-hardware-access.md](02-hardware-access.md) | AMD SMU / Intel MSR / 电源 / 调度链路 + §11 真机实测 | CO 走 RSMU 邮箱；核掩码 `[23:20]` 是 4 位数值字段而非独热位，"bit23 被平台拒绝"归因已撤回为编码错误 | 现行（核心证据） |
| 2026-11-25 | [03-ui-ipc-deployment.md](03-ui-ipc-deployment.md) | 桌面 UI、进程模型、IPC、部署 | 服务宿主 + 长度前缀管道的结论仍有效；UI 框架建议已被 `ADR-002` 与后续路线取代 | 部分 |
| 2026-11-25 | [04-tech-stack-evaluation.md](04-tech-stack-evaluation.md) | 全栈技术评估（含 8 序列 × 600 点渲染实测） | 图表绘制成本不构成选型依据（10 Hz 下 WPF 0.254 ms / Avalonia 0.303 ms）；语言与运行时结论仍有效 | 现行 |
| 2026-11-26 | [LEGACY_POWER_CONTROL_INVESTIGATION.md](LEGACY_POWER_CONTROL_INVESTIGATION.md) | 旧版功耗控制实现及其删除原因 | 功耗墙曾实现后被移除且未留理由，不能据此推断"全平台不可行" | 现行 |
| 2026-11-28 | [UI-IA-RECONCILIATION-20261128.md](UI-IA-RECONCILIATION-20261128.md) | UI 信息架构审计与需求对齐 | 七页 IA 与旧版功能的对齐清单；视觉与控件方案部分已作废 | 部分 |
| — | [RESEARCH_EFFICIENCY.md](RESEARCH_EFFICIENCY.md) | 研究效率与任务消耗控制 | 任务拆分、证据分级与产出格式的工作方法 | 现行 |
| 2026-11-28 | [audit/20261128/A.md](audit/20261128/A.md) | 分片 A：UI 页签 / 导航 / 控件 / 交互 | 旧 8 页签 14 视图 vs 新 7 页；识别 11 项页面级缺口 | 历史 |
| 2026-11-28 | [audit/20261128/B.md](audit/20261128/B.md) | 分片 B：CPU 调校（CO / FMax / 电压 / 方案 CRUD） | 旧 57 个单元 vs 新 47 个单元；CO/CS 互斥与三平面差异 | 历史 |
| 2026-11-28 | [audit/20261128/C.md](audit/20261128/C.md) | 分片 C：电源（CRUD / 备份 / 隐藏模板 / 功耗墙） | 旧 75 方法 vs 新 11 op + 78 方法；缺 8 项策略编辑 UI | 历史 |
| 2026-11-28 | [audit/20261128/D.md](audit/20261128/D.md) | 分片 D：进程与调度 | 旧 170 方法 vs 新 54；`EcoQoS`、掩码库、`RealTime` 拦截为缺口（`EcoQoS` 后已补） | 历史 |
| 2026-11-28 | [audit/20261128/E.md](audit/20261128/E.md) | 分片 E：监控遥测 | 20 项对照：新有旧无 14、部分 2、缺 1 | 历史 |
| 2026-11-28 | [audit/20261128/F.md](audit/20261128/F.md) | 分片 F：场景自动化 | 23 项对照：一致 9、新有旧无 12、缺 1（全局总闸） | 历史 |
| 2026-11-28 | [audit/20261128/G.md](audit/20261128/G.md) | 分片 G：服务 / IPC / 权限 / 安装升级 / 诊断 | 权限与协议基本合规；缺 `FirstPipeInstance`、`PIPE_REJECT_REMOTE_CLIENTS` 等加固 | 历史 |
| 2026-11-28 | [audit/20261128/H.md](audit/20261128/H.md) | 分片 H：CLI / 设置 / i18n / 托盘 / 自启 / 单实例 | 设置页缺采样间隔控件；三语资源齐备但仅开 `zh-CN` | 历史（部分仍成立） |
| 2026-11-28 | [audit/20261128/I.md](audit/20261128/I.md) | 分片 I：`project/*` 与 `ADR-001..008` | 文档与代码冲突 5 处（AOT、持久化、UI 栈、插件隔离、便携部署） | 历史（ADR 状态已更新） |
| 2026-11-28 | [audit/20261128/J.md](audit/20261128/J.md) | 分片 J：`knowledge/*` 与 `research/*` 断言 | 39 篇 38 条可验证断言；列出 Deprecated 与冲突项 | 历史 |
| 2026-11-25 | [handoffs/M1-2026-11-25.md](handoffs/M1-2026-11-25.md) | M1 交接：骨架与纵向切片 | 7 工程 0 警告，39 测试 | 历史 |
| 2026-11-25 | [handoffs/M2-2026-11-25.md](handoffs/M2-2026-11-25.md) | M2 交接：CLI、服务化、硬件通道 | 应用层拆出 `Core`，CLI 成为正式入口 | 历史 |
| 2026-11-25 | [handoffs/M3-2026-11-25.md](handoffs/M3-2026-11-25.md) | M3 交接：IPC 拒绝、服务恢复、场景回退、可访问性 | 拒绝帧显式回 `Unauthorized`；列表虚拟化实测 | 历史 |
| 2026-11-26 | [handoffs/接手核验-20261126.md](handoffs/接手核验-20261126.md) | 接手核验：代码与知识库冲突清单 | 交接前的一次全量对账，列出文档与现实偏差 | 历史 |
| 2026-11-26 | [handoffs/A1-2026-11-26.md](handoffs/A1-2026-11-26.md) | A1：CO 核掩码与物理核映射对齐 | 改用 `(ccd<<28)\|(local<<20)` 后 16/16 核可读写回退 | 历史 |
| 2026-11-26 | [handoffs/M4-底层接手-20261126.md](handoffs/M4-底层接手-20261126.md) | M4 底层接手与修复 | 真机探测 + 逐提交读 diff，区分"已验证/文档声称/未验证" | 历史 |
| 2026-11-26 | [handoffs/Gemini-Hydrogen-接管交接-20261126.md](handoffs/Gemini-Hydrogen-接管交接-20261126.md) | Gemini Hydrogen 临时接管交接 | 无 SDK 环境下仅静态核验，未跑构建与真机 | 历史 |
| 2026-11-28 | [handoffs/LEGACY-VS-NEXT-AUDIT-20261128.md](handoffs/LEGACY-VS-NEXT-AUDIT-20261128.md) | 旧 ↔ 新 ↔ 文档 三向对照总报告 | 初版判定（基线 `100e9c0`）；FMax 偏移、1359 文案等已纠正 | 部分 |
| 2026-11-28 | [handoffs/LEGACY-SCENE-AUTOMATION-DESIGN-ANALYSIS-20261128.md](handoffs/LEGACY-SCENE-AUTOMATION-DESIGN-ANALYSIS-20261128.md) | 旧版场景自动化设计分析 | 触发、优先级、退出恢复的可借鉴点与旧版缺陷 | 现行（参考） |
| 2026-11-28 | [handoffs/LEGACY-NONSCENE-DESIGN-ANALYSIS-20261128.md](handoffs/LEGACY-NONSCENE-DESIGN-ANALYSIS-20261128.md) | 旧版非场景六领域设计分析 | 电源、调度、监控、方案、设置、诊断的设计参考 | 现行（参考） |
| 2026-11-28 | [handoffs/CPU-CAPABILITY-GAP-ANALYSIS-20261128.md](handoffs/CPU-CAPABILITY-GAP-ANALYSIS-20261128.md) | AMD + Intel 调校能力差距与可行性 | 五项"未实现/部分"清单，构成后续简报的输入 | 历史（已实施） |
| 2026-11-28 | [handoffs/IMPLEMENTATION-BRIEF-20261128.md](handoffs/IMPLEMENTATION-BRIEF-20261128.md) | 功耗墙并入 `CpuTuningPlan` + 进程页 CPU% | 功耗墙的领域归属与 CPU% 滑窗取数方案 | 历史 |
| 2026-11-28 | [handoffs/INTEL-IMPLEMENTATION-BRIEF-20261128.md](handoffs/INTEL-IMPLEMENTATION-BRIEF-20261128.md) | Intel 调校四项实施预研 | 仅编译 + Fake 可验证；GT/Cache 平面与 `0x1AD` 写入未落地 | 历史（部分未实施） |
| 2026-11-28 | [handoffs/AMD-IMPLEMENTATION-BRIEF-20261128.md](handoffs/AMD-IMPLEMENTATION-BRIEF-20261128.md) | AMD 调校 A–E 五项实施预研 | 全核 CO `0x07`、CS `0x84/0xA6`、逐核功率的实施路径 | 历史 |
| 2026-11-28 | [handoffs/NEXT-BATCH-BRIEF-20261128.md](handoffs/NEXT-BATCH-BRIEF-20261128.md) | 下一批 A/B/C：活动电源方案、FMax/Intel 表单、单实例 | 三项均已合入主干 | 历史 |
| 2026-11-28 | [handoffs/NEXT-BATCH-2-BRIEF-20261128.md](handoffs/NEXT-BATCH-2-BRIEF-20261128.md) | 第二批 A/B/C/D：`process.apply`、掩码库、D-15/D-02、SCM 1066 | 除掩码库外均已合入 | 历史 |
| 2026-11-28 | [handoffs/SMU-RESPONSE-AND-RAISE-GUARD-20261128.md](handoffs/SMU-RESPONSE-AND-RAISE-GUARD-20261128.md) | SMU 响应码通道确认 + TDC/EDC 拉高保护 | 响应码可区分是后续失败分类的依据；TDC/EDC 拉高需保护 | 现行 |
| 2026-11-28 | [handoffs/TDC-EDC-READBACK-INVESTIGATION-20261128.md](handoffs/TDC-EDC-READBACK-INVESTIGATION-20261128.md) | TDC/EDC 生效值回读通道穷举 | 无独立回读通道，只能记 `accepted`；影子基线方案 | 现行 |
| 2026-11-28 | [handoffs/IMPLEMENTATION-INVENTORY-20261128.md](handoffs/IMPLEMENTATION-INVENTORY-20261128.md) | 九项待修缺口"已有 vs 缺"清单 | 自述"未经用户确认，不构成需求" | 历史 |
| 2026-11-28 | [handoffs/IMPLEMENTATION-REVIEW-20261128.md](handoffs/IMPLEMENTATION-REVIEW-20261128.md) | 对九项清单的独立复核 | 纠正清单中的误判项 | 历史 |
| 2026-11-29 | [handoffs/AMD-NEXT-IMPLEMENTATION-BRIEF-20261129.md](handoffs/AMD-NEXT-IMPLEMENTATION-BRIEF-20261129.md) | AMD 纯读两项 + 全核 CO 合并 | `0x07` 仅在纯 `DefaultOffset` 时启用，不取代逐核 | 历史 |
| 2026-11-29 | [handoffs/CS-CO-POSTIMPL-REVIEW-20261129.md](handoffs/CS-CO-POSTIMPL-REVIEW-20261129.md) | Curve Shaper / 全核 CO / 逐核网格复核 | R-5（CO 全失败不自动补回 CS）仍是有效取舍 | 部分 |
| 2026-11-29 | [handoffs/PRODUCT-STATIC-AUDIT-20261129.md](handoffs/PRODUCT-STATIC-AUDIT-20261129.md) | 六维度静态审查 @ `89d4f3e` | 硬编码、协议一致性、账本分支覆盖、注释质量共 12 项发现 | 历史 |
| 2026-11-29 | [handoffs/FIRERANGE-RUNTIME-OC-GATING-20261129.md](handoffs/FIRERANGE-RUNTIME-OC-GATING-20261129.md) | 9955HX 运行时 OC / Curve Shaper 门控 | `0xA6` 与 OC 定频被 BIOS/APCB 门控（`0xFD`/`0xE6`），本机永久阻塞 | 现行 |
| 2026-11-29 | [handoffs/PROJECT-STATE-MASTER-20261129.md](handoffs/PROJECT-STATE-MASTER-20261129.md) | 三向一致性总账 + 七页功能盘点 | 历史快照（锚定 `eae2b31`）；顶部已加 6 项"截至整合前勘误" | 历史（带勘误） |
| 2026-11-29 | [handoffs/FULL-UI-REDESIGN-BRIEF-20261129.md](handoffs/FULL-UI-REDESIGN-BRIEF-20261129.md) | 七页 UI 重构预研（以 WinForms 为基线） | 逐页四块结构与后端 op 需求；UI 路线变更后仅作参考 | 历史 |

## 约定

- 报告使用 [`../templates/RESEARCH_REPORT.md`](../templates/RESEARCH_REPORT.md)；命名 `主题-YYYYMMDD.md`。
- 标注：`【码】` 源码事实、`【文档】` 官方/上游资料、`【推断】` 有依据未实测、`【建议】` 决策主张、`【未验证】` 需上机确认；正文内用 `observed` / `derived` / `unknown` 分级。
- 同一技术定义只在 `knowledge/` 维护一份，本目录引用而不复制；报告保留论证过程与原始数据，不删除历史成果。
- **本目录不含任何原始日志或数据文件**（无 CSV、无日志、无测量输出）。报告中的实测数字均为叙述性引用，多数自标"原始日志缺失、来源 Unknown"。需要复核时必须重新采集，不得把本目录的数字当作可复现实验数据。
