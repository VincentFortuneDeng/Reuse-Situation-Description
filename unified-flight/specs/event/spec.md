# Spec: Event（事件管理）

## Context

事件管理面向普宙 HMS（Health Management System）告警事件的查询与详情查看，便于运维排查设备健康问题。

## Actors / User Stories

- 作为运维员，我希望按时间与级别筛选 HMS 事件。
- 作为运维员，我希望查看单条事件详情。

## Functional Requirements

- **FR-001**：当菜单为「事件管理」时，系统 SHALL 展示 HMS 事件分页列表。
- **FR-002**：用户 SHALL 能按时间范围、级别等条件筛选（UI 提供的筛选项须映射到 API 查询参数）。
- **FR-003**：用户 SHALL 能打开事件详情查看完整字段。
- **FR-004**：列表数据 SHALL 来自后端 `/resource/v0.1/gdu-hms/list`，不得用与设备无关的假事件冒充生产数据。

## Acceptance Criteria（EARS）

- When 打开「事件管理」，the system shall 请求第一页事件并展示。
- When 用户变更筛选并查询，the system shall 用新参数重新请求。
- When API 失败，the system shall 空态 + 错误提示。
- When 用户点击一行，the system shall 打开详情对话框展示该事件。

## Edge Cases & Error Behaviors

- 无事件：空列表文案。
- 级别枚举未知值：降级显示原始值。

## Non-Functional

- **NFR-001**：分页默认大小合理（如 10/20），避免一次拉取过大。

## Examples

1. 打开事件管理 → 见最近 HMS 列表 → 点开详情。
2. 筛选 level=严重 → 仅严重事件。

## Out of Scope

- 管控端其他类型「事件」业务（非 GDU HMS）。
- HMS 订阅推送 UI（后端有 subscribe API，前端列表页未必接入实时推送）。

## Known Gaps

- README 表格曾写本端「事件管理 —」，与 BaseHeader 已有菜单不一致；以 Header + 本 Spec 为准。
- 实时订阅/推送若未接，刷新依赖手动。

## Traceability

- 菜单：`事件管理`
- 组件：`event/EventList.vue`、`EventDetailDialog.vue`
- API：`api/event.ts`；设备侧 HMS 另见 `gdu.ts` hms 接口
