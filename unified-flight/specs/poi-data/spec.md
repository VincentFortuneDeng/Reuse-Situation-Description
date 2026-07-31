# Spec: POI Data（数据管理）

## Context

数据管理维护地图兴趣点（POI），供场景标注与业务检索使用。

## Actors / User Stories

- 作为数据管理员，我希望增删改查 POI。
- 作为监控员，我希望在场景中看到已维护的 POI（若图层开启）。

## Functional Requirements

- **FR-001**：当菜单为「数据管理」时，系统 SHALL 展示 POI 列表，支持名称/类型筛选与分页。
- **FR-002**：用户 SHALL 能创建、更新、删除、批量删除 POI。
- **FR-003**：POI 关键字段（名称、类型、坐标等）须校验后再提交。
- **FR-004**：机场类 POI 可走机场列表接口（若 UI 区分）。

## Acceptance Criteria（EARS）

- When 打开「数据管理」，the system shall 请求 POI 列表并展示。
- When 用户创建合法 POI 成功，the system shall 在列表中可见。
- When 必填缺失，the system shall 阻止提交并提示。
- When 删除成功，the system shall 刷新列表。

## Edge Cases & Error Behaviors

- 坐标越界或非数字：前端校验。
- 批量删除部分失败：展示后端结果，不假装全部成功。

## Non-Functional

- **NFR-001**：POI 坐标精度满足地图标注需求（小数位以后端为准）。

## Examples

1. 新增 POI「东门起降点」→ 保存 → 列表可见。
2. 按类型筛选 → 仅该类 POI。

## Out of Scope

- 全量 GIS 图层管理（见 gis API / 场景图层）。
- 民航航路等只读资源的编辑。

## Known Gaps

- 无显著功能缺口记录；需确认场景图层是否自动刷新新建 POI。

## Traceability

- 菜单：`数据管理`
- 组件：`region/POIList.vue`、`PoiCreateDialog`、`PoiEditDialog`
- API：`resource.ts`（`/resource/v0.1/poi/*`、`airport/list`）
