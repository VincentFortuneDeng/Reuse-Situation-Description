# Spec: Wayline（航线管理与编辑）

## Context

航线是飞行计划/任务的空间路径定义。支持本地航线库管理，以及航点航线、巡逻航线两类编辑，含 KMZ/KML 导入导出与场景预览。

## Actors / User Stories

- 作为航线规划员，我希望创建、查询、更新、删除航线。
- 作为航线规划员，我希望编辑航点与动作参数并在三维场景预览。
- 作为航线规划员，我希望导入 KMZ 或导出航线文件。

## Functional Requirements

- **FR-001**：系统 SHALL 提供航线列表（支持名称、设备型号、模板类型、分页筛选）。
- **FR-002**：用户 SHALL 能创建航线（名称、模板、可选 template_type、device_model_key、payload、距离、航点数等）。
- **FR-003**：用户 SHALL 能查看详情、更新、删除及批量删除航线。
- **FR-004**：用户从列表进入「航线编辑-航点航线」时，系统 SHALL 提供航点列表、动作编辑、工具条与场景预览联动。
- **FR-005**：用户进入「航线编辑-巡逻航线」时，系统 SHALL 提供巡逻参数设置界面。
- **FR-006**：系统 SHALL 支持 KMZ/KML 解析与生成（经 kmzParser），导入结果可进入编辑态。
- **FR-007**：保存/取消编辑 SHALL 通过约定事件通知相关面板与场景，保存成功后数据与后端一致可再读。

## Acceptance Criteria（EARS）

- When 打开「航线管理」，the system shall 显示航线列表或空态。
- When 用户保存航点航线成功，the system shall 持久化到后端且再次打开详情可见航点数据。
- When 用户导入合法 KMZ，the system shall 解析出航点/动作并进入可编辑状态。
- When 用户导入非法文件，the system shall 提示错误且不破坏原航线。
- When 用户取消编辑，the system shall 不提交未保存变更到后端（场景临时预览可清除）。

## Edge Cases & Error Behaviors

- 超大 KMZ：须有大小/航点数量上限提示（若未实现则记为 Gap）。
- 编辑中切换菜单：应提示未保存或自动取消预览（以实现为准，须避免脏写）。

## Non-Functional

- **NFR-001**：航线编辑状态集中在航线域状态模块，避免多处拷贝航点数组导致不一致。
- **NFR-002**：场景预览更新应节流，避免每个航点拖动都卡顿。

## Examples

1. 新建航线「巡检-东段」→ 进入航点编辑 → 添加 3 个航点与拍照动作 → 保存 → 列表可见。
2. 导入 DJI KMZ → 解析成功 → 场景显示航线 → 修改高度 → 保存。
3. 批量删除选中 2 条 → 确认 → 列表减少 2 条。

## Out of Scope

- 大疆云端航线与本地航线的全部字段双向同步策略细节（调用 openapi 的部分见 contracts）。
- 航路国家标准全文（参考 `doc/航路标准.md`，不在本 Spec 展开）。

## Known Gaps

- 多类型航线自定义、航点无人机视角/拍照预览等仍在业务 Todo 中。
- 与计划绑定字段校验依赖后端。

## Traceability

- 菜单：`航线管理`、`航线编辑-航点航线`、`航线编辑-巡逻航线`
- 组件：`WaylineList`、`WaylineCreateDialog`、`WaypointList`、`WaypointTools`、`WaypointActionEdit`、`PatrolWayLineSetting`、`kmzParser/*`
- 状态：`uavGlobalState.ts`
- API：`api/wayline.ts`
