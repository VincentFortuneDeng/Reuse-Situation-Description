# Spec: Flight Monitor（飞行监控 / 飞行状态查看）

## Context

飞行监控是登录后的默认主场景：左右侧统计与 AI/工单卡片叠加三维场景，支撑值班监控。飞行状态查看提供进离场/任务/告警等信息看板。

## Actors / User Stories

- 作为监控员，我希望查看单位飞行任务统计与实时 AI 活动。
- 作为监控员，我希望切换 AI 警情与实时工单视图。
- 作为监控员，我希望在飞行状态查看中浏览进离场与告警摘要。

## Functional Requirements

- **FR-001**：当菜单为「飞行监控」时，系统 SHALL 展示左侧统计区、右侧警情/工单区及场景叠加控件。
- **FR-002**：用户 SHALL 能在「数据统计」与「实时 AI 飞行活动」之间切换左侧图表类型。
- **FR-003**：用户 SHALL 能在「AI 警情识别」与「实时工单」之间切换右侧内容。
- **FR-004**：统计数据 SHALL 按实现数据源加载（当前一网统飞统计多来自 `public/data/ufStats` 静态 JSON；部分侦测可走实时检测 API）。
- **FR-005**：当菜单为「飞行状态查看」时，系统 SHALL 展示进离场/飞行/任务/告警信息类面板及 UAV 场景工具。
- **FR-006**：顶栏天气 SHALL 可基于 Open-Meteo 与默认视角坐标展示（失败时不影响主业务）。

## Acceptance Criteria（EARS）

- When 用户进入「飞行监控」，the system shall 同时可见场景与至少一侧业务卡片容器。
- When 用户切换 `leftChartType` / `rightChartType`，the system shall 替换对应侧内容且不卸载整个场景。
- When 统计 JSON 加载失败，the system shall 显示空态或错误，而非伪造关键 KPI（静态演示数据本身须在 UI/文档标明来源若用于生产决策）。
- When 用户进入「飞行状态查看」，the system shall 展示状态信息面板集合。

## Edge Cases & Error Behaviors

- 静态统计文件缺失：卡片空态。
- 实时检测 API 大数据量分页：按现有 pageSize 上限拉取，注意性能。

## Non-Functional

- **NFR-001**：图表渲染不得阻塞场景主线程长时间（大数据需节流/聚合）。
- **NFR-002**：演示统计与真实 API 混用时，Spec/产品须标明哪些 KPI 为演示。

## Examples

1. 进入飞行监控 → 左侧「数据统计」展示单位任务统计（today/7days/30days 切换若 UI 提供）。
2. 切换右侧到「实时工单」→ 展示工单处理动态数据。
3. 进入飞行状态查看 → 看到进离场与告警信息组件。

## Out of Scope

- 工单后端流转引擎。
- 管控端全域侦测热力主大屏差异能力。

## Known Gaps

- 大量监控指标来自静态 `ufStats`，非实时后端。
- AI 模拟配置键 `aiSimulations_bc` 与代码读取 `aiSimulations` 可能不一致。

## Traceability

- 菜单：`飞行监控`、`飞行状态查看`
- 组件：`lyChart/*`、`FunctionSwitch.vue`、`scene/SceneUAVTools.vue`
- API：`statsUF.ts`、`stats.ts`、`weather.ts`
