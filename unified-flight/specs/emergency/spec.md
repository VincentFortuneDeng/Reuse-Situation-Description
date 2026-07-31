# Spec: Emergency（应急处置）

## Context

应急处置用于管理应急相关区域（复用区域资源能力），供值班人员在应急情况下快速查看与维护区域。

## Actors / User Stories

- 作为应急值班员，我希望查看应急区域列表。
- 作为应急值班员，我希望维护区域几何与属性（增删改）。

## Functional Requirements

- **FR-001**：当菜单为「应急处置」时，系统 SHALL 展示区域列表（region），数据来自后端 region API。
- **FR-002**：用户 SHALL 能新增、更新、删除、批量删除区域（若 UI 开放）。
- **FR-003**：用户 SHALL 能下载区域几何（若提供下载入口）。
- **FR-004**：区域类型筛选须支持应急相关类型（以后端 regionType 为准）。

## Acceptance Criteria（EARS）

- When 打开「应急处置」，the system shall 加载区域列表或空态。
- When 用户删除区域成功，the system shall 刷新列表。
- When API 失败，the system shall 提示错误。

## Edge Cases & Error Behaviors

- 与空域 airspace 资源混淆：本域使用 `region` API，不得误调 airspace CRUD。
- 无几何区域：列表仍可显示属性。

## Non-Functional

- **NFR-001**：危险删除须确认。

## Examples

1. 打开应急处置 → 见区域列表 → 编辑名称保存。
2. 批量删除两条 → 确认 → 消失。

## Out of Scope

- 应急预案流程引擎、短信通知等。
- 管控端独立应急大屏。

## Known Gaps

- 与「空域管理」区域绘制能力边界需在操作手册中写清，避免用户走错菜单。
- README 对应急能力描述较简，以本 Spec 为准。

## Traceability

- 菜单：`应急处置`
- 组件：`region/RegionList.vue`
- API：`api/resource.ts`（`/resource/v0.1/region/*`）
