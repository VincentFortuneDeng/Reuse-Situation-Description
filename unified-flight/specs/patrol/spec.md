# Spec: Patrol（巡检管理）

## Context

巡检管理面向巡检业务闭环：概览、记录、报告与采样库。当前实现含演示数据，规格区分「目标产品行为」与「现状演示」。

## Actors / User Stories

- 作为巡检业务员，我希望查看巡检概览与记录。
- 作为巡检业务员，我希望打开巡检报告与采样数据。

## Functional Requirements

- **FR-001**：二级菜单 SHALL 支持巡检图库/概览、巡检记录、巡检报告、原始采样库/辅助采样等子视图（以 Submenu 文案为准）。
- **FR-002**：巡检概览 SHALL 展示汇总信息（任务量、覆盖等——以后端或约定数据源为准）。
- **FR-003**：巡检记录 SHALL 展示历史巡检条目，支持进入详情。
- **FR-004**：巡检报告 SHALL 展示报告列表或详情（支持导出若 UI 提供）。
- **FR-005**：采样库 SHALL 展示采样数据列表。
- **FR-006**：（目标）列表数据 SHALL 来自真实 API；演示 Mock 仅允许在明确 Demo 标识下使用。

## Acceptance Criteria（EARS）

- When 用户打开「巡检管理」，the system shall 显示默认子视图内容。
- When 用户切换子菜单，the system shall 切换到对应面板。
- When 使用真实 API 且失败，the system shall 空态 + 错误（目标）。
- While 模块处于演示数据模式，the system shall 在界面或文档可见「演示」标识（目标）。

## Edge Cases & Error Behaviors

- 无报告：空态。
- 大图/媒体加载失败：占位图 + 重试。

## Non-Functional

- **NFR-001**：报告含媒体时懒加载，避免一次加载拖垮页面。

## Examples

1. 进入巡检记录 → 见历史列表 → 打开一条详情。
2. 进入巡检报告 → 查看报告内容。
3.（目标）接 API 后刷新与设备任务 ID 关联。

## Out of Scope

- 巡检算法与 AI 训练平台。
- PDF 报告版式的全部排版规范。

## Known Gaps

- **P3**：`PatrolReport.vue`、`PatrolRecords.vue` 使用本地 `mockList`（`待修改问题.md` §4.2），应接真实 API 或标注演示模块。

## Traceability

- 菜单：`巡检管理` + submenu
- 组件：`patrol/PatrolOverview.vue`、`PatrolRecords.vue`、`PatrolReport.vue`、`PatrolSampling.vue`
- API：待对接（现状以组件内 mock 为主）
