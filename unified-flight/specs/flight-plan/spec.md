# Spec: Flight Plan（飞行计划管理）

## Context

飞行计划是任务编排的上游：创建、提交审批、审核、挂起/恢复、生成任务、下发与执行、取消与返航。面向调度员在三维场景背景下管理计划库。

## Actors / User Stories

- 作为调度员，我希望创建并提交飞行计划以进入审批流。
- 作为审批人，我希望批准或驳回计划。
- 作为调度员，我希望从计划生成任务并下发/启动执行。

## Functional Requirements

- **FR-001**：系统 SHALL 提供飞行计划列表查询与详情查看。
- **FR-002**：用户 SHALL 能创建本地飞行计划。
- **FR-003**：用户 SHALL 能提交计划审批；审批人 SHALL 能审核（通过/驳回及备注）。
- **FR-004**：用户 SHALL 能挂起与恢复计划。
- **FR-005**：用户 SHALL 能删除计划（须符合后端状态约束；前端须处理拒绝原因）。
- **FR-006**：用户 SHALL 能将计划上传至云平台（大疆路径）、从计划生成任务、下发（prepare）、开始执行、取消关联任务、一键返航。
- **FR-007**：列表与详情 SHALL 展示计划关键标识（如 plan_uuid）、状态及与航线/设备相关的摘要字段（以后端返回为准）。

## Acceptance Criteria（EARS）

- When 用户打开「飞行计划管理」，the system shall 请求计划列表并展示行数据或空态。
- When 用户成功创建计划，the system shall 在列表中可见新计划或提示成功并刷新。
- When 用户提交审批成功，the system shall 更新计划状态展示。
- When 审核接口返回失败，the system shall 提示错误且不错误显示为已通过。
- When 用户触发下发/执行，the system shall 调用对应 API 并反馈成功/失败。

## Edge Cases & Error Behaviors

- 对不可删除/不可下发状态操作：展示后端错误信息。
- 网络超时：可重试，不重复提交无防抖时须提示用户勿连点（建议按钮 loading）。

## Non-Functional

- **NFR-001**：状态变更类按钮须有 loading/禁用，防止重复提交。
- **NFR-002**：计划 UUID 在 API 路径中须正确编码。

## Examples

1. 创建计划 → 列表出现草稿 → 提交 → 状态待审 → 审核通过。
2. 已通过计划 → 生成任务 → 任务管理中可见。
3. 执行中计划 → 一键返航 → API 成功提示。

## Out of Scope

- 审批工作流引擎配置（多级审批表单设计超出前端现状则以后端为准）。
- 厂商 MQTT 报文细节。

## Known Gaps

- 与任务、设备字段绑定时需防止占位 SN 流入下游（见 flight-task）。

## Traceability

- 菜单：`飞行计划管理`
- 组件：`plan/FlightPlanList.vue`、`CreateFlightPlanDialog.vue`、`FlightPlanDetail.vue`、`FlightPlanApproval.vue`
- API：`api/plan.ts`（`/api/v1/flight-plan/*`）
