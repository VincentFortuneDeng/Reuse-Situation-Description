# Spec: Flight Task（任务管理）

## Context

飞行任务是计划落地后的执行单元。操作员在任务列表查看状态、详情、轨迹/媒体/分析，并进入远程控制。活跃设备上下文多由此入口写入。

## Actors / User Stories

- 作为调度员，我希望查看与筛选飞行任务列表。
- 作为飞手，我希望从任务一键进入对应机场的远程控制。
- 作为分析员，我希望查看任务轨迹、媒体与 AI 分析状态。

## Functional Requirements

- **FR-001**：系统 SHALL 提供本地飞行任务列表（分页/筛选参数以后端为准）与统计（若 UI 展示）。
- **FR-002**：用户 SHALL 能创建、删除本地任务，并上传任务到云平台。
- **FR-003**：用户 SHALL 能对任务执行 prepare/start/pause/cancel（带 brand 查询参数，默认 GDU）。
- **FR-004**：用户 SHALL 能打开任务详情，查看绑定设备、航线、状态等字段；空字段展示为「—」或「未绑定」，禁止用误导性占位工业假名作为生产展示默认（见 Gaps）。
- **FR-005**：用户触发「远程控制」时，系统 SHALL：用任务中的 gateway SN 匹配本地设备列表；匹配成功则写入完整活跃设备上下文（含 camera_list）并进入「无人机控制」；匹配失败 SHALL 提示用户先同步/录入设备，不得静默进入无 payload 的远控。
- **FR-006**：系统 SHALL 能按任务 ID 拉取轨迹、媒体、分析信息。
- **FR-007**：仅当 URL 显式 `demo=1` 时，允许演示生命周期自动跳转；生产入口不得依赖该模式。

## Acceptance Criteria（EARS）

- When 打开「任务管理」，the system shall 请求任务列表；成功则展示真实数据。
- When 列表 API 失败或业务 code 非成功，the system shall 展示空列表与错误提示，**不得**展示含 `执飞飞机名称xxxxxxx` 的假任务（目标行为；现状见 Gaps）。
- When 远程控制且本地设备匹配成功且含 camera_list，the system shall 进入远控且可生成直播 URL。
- When 远程控制且无法匹配设备，the system shall 阻断或明确警告，不写入无效 SN 作为可操作会话而不提示。
- When 用户查看分析，the system shall 展示后端返回的分析状态/报告链接或空态。

## Edge Cases & Error Behaviors

- 任务有 gateway_sn 但设备列表离线/未同步：提示同步。
- brand 缺失：不得默认假定导致错误厂商控制（与 device Spec 一致）。
- 并发点击远程控制：以最后一次写入上下文为准，按钮须防抖。

## Non-Functional

- **NFR-001**：任务列表为远控设备上下文的关键入口，错误数据会导致直播与云台全面失败，故错误处理优先级 P0。
- **NFR-002**：大列表须分页，避免一次渲染过量 DOM。

## Examples

1. API 返回 2 条真实任务 → 列表显示 2 行 → 点远程控制匹配到 GDU 机场 → 进入远控且 WebRTC 有地址。
2. API 失败 → 空表 + Toast 错误（目标）；不得出现假任务。
3. `?demo=1` → 允许演示自动切页；无该参数则不自动跳转。

## Out of Scope

- 厂商云端任务编排内部算法。
- 大疆与 GDU 任务模型完全统一（经后端适配）。

## Known Gaps

- **P0**：`FlightTaskList` 在 API 失败时回退 `getMockTaskList()`，含占位 SN，会导致错误远控（`待修改问题.md` §2.1）。
- **P0**：远程控制未匹配设备时仍可能只写 gatewaySn 无 camera_list（§2.2）。
- 详情占位文案 `执飞飞机名称xxxxxxx`（§4.3）。
- `flightTaskDemoLifecycle` 仅 demo 模式 — 保持，但须保证生产入口无 `demo=1`。

## Traceability

- 菜单：`任务管理`
- 组件：`FlightTaskList.vue`、`CreateFlightTaskDialog.vue`、`FlightTaskDetailDialog.vue`、`FlightTaskAnalyze.vue`
- 服务：`services/flightTaskDemoLifecycle.ts`
- API：`plan.ts` 中 `/resource/v0.1/flight-task/*`、`/api/v1/flight-task/*`
