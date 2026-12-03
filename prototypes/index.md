# 原型索引

本目录只保留 4 个**权威原型**，用于追溯 UI 演进到最终形态的路径。其余历史迭代已移入 [`archive/`](archive/)。

> **定性**：这些是 HTML 静态原型，不是产品实现，也**不是现行 UI 规范**。当前 UI 目标为 FlClash 式 Flutter 客户端，见根 [`README.md`](../README.md)「当前路线」。原型里的 WPF/Bento/自绘控件方案不构成施工要求；可复用的是信息架构与交互取舍。

## 权威原型（4 个）

| 文件 | 覆盖页面 | 核心取舍 |
|---|---|---|
| [zentwik-final-round7.html](zentwik-final-round7.html) | 主壳层 / 首页总览 / 方案库 / 能力诊断 / 系统设置 | 一屏双栏首页：4 格遥测条 + 左侧功能域与扩展槽位 + 右侧近期动态 |
| [zentwik-cpu-refined.html](zentwik-cpu-refined.html) | CPU 调校 | 互斥模式 + 24 核拓扑；去除全部原生 `select`/`range`/滚动条，统一暗色壳层 |
| [zentwik-scheduling-neo.html](zentwik-scheduling-neo.html) | 进程与调度 | 无边框进程流 + 悬浮批量岛 + 右侧规则/掩码库 Dock + 16/32T 核心掩码画布 |
| [zentwik-power-scenarios-round6.html](zentwik-power-scenarios-round6.html) | 电源 / 场景 | 系统电源方案参数树 + 场景触发器与按域独立仲裁 |

## 归档（archive/）

17 个历史 HTML 与 5 份迭代说明，仅用于追溯"为什么变成现在这样"，**不要作为实现蓝本**：

- 壳层与首页：`zentwik-shell-prototype`、`zentwik-home-round3`、`zentwik-home-refined`、`zentwik-home-rebuild-v1`~`v3.4`
- CPU 调校：`zentwik-co-alternatives`、`zentwik-co-eq-round4`、`zentwik-cpu-tuning-round4`、`zentwik-cpu-capability-driven`、`zentwik-cpu-exclusive-24c`
- 进程调度：`zentwik-scheduling-round5`、`zentwik-scheduling-polished`、`zentwik-scheduling-avantgarde`
- 首页重建说明：`README-home-rebuild-v2`~`v3.4`（v3 与 v3.2 正文基本相同）

## 新增原型的规则

每个原型必须带一段说明：要验证的问题、成功标准、非目标、环境依赖、已知限制。原型代码不直接进入产品实现。
