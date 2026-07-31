# Spec: UAV Control（无人机控制）

## Context

无人机控制是全屏（或主导）远控作业面：融合三维场景联动、直播、云台/飞行控制、AI 叠加。依赖活跃设备上下文；通常从任务或设备管理进入。

## Actors / User Stories

- 作为飞手，我希望看到当前机场直播并控制云台与飞行。
- 作为飞手，我希望一键返航与紧急停桨。
- 作为飞手，我希望场景相机跟随飞机位置。

## Functional Requirements

- **FR-001**：进入「无人机控制」时，系统 SHALL 读取活跃设备上下文；无有效 gateway 时 SHALL 提示用户先选择设备/任务。
- **FR-002**：系统 SHALL 展示直播画面（WebRTC/FLV 等，按可用地址）；无地址时明确空态原因（缺 payload / 未推流 / 配置错误）。
- **FR-003**：系统 SHALL 提供飞行与负载控制入口（返航、暂停/恢复航线、拍照录像、变焦、DRC 等），调用 GDU（或品牌对应）API，且 `payload_index` 来自上下文而非写死。
- **FR-004**：系统 SHALL 支持场景联动：根据轨迹源更新飞机位置；跟随目标须与当前作业设备/任务关联（目标行为）。
- **FR-005**：页面标题与任务名 SHALL 优先绑定活跃设备呼号与任务名称（目标行为）。
- **FR-006**：AI 叠加/积水检测等增强能力仅在配置启用时工作；不得在键名错误时静默失效却无日志。
- **FR-007**：用户离开远控返回原菜单时，须安全停止仅属于该页的轮询/心跳（DRC 心跳等），避免后台误发。

## Acceptance Criteria（EARS）

- When 活跃设备含 gatewaySn 与 defaultPayloadIndex，the system shall 生成可播放地址并尝试拉流。
- When 用户点击返航且 API 成功，the system shall 给予成功反馈。
- When 用户紧急停桨，the system shall 立即发送对应指令（网络允许范围内）。
- When 无活跃设备进入页面，the system shall 提示并禁用危险控制或引导回设备/任务。
- While DRC 模式开启，the system shall 按协议维持心跳直至退出。

## Edge Cases & Error Behaviors

- 直播黑屏：区分「URL 为空」「ZLM 无流」「编解码失败」。
- 轨迹 WS 断开：位置冻结并提示，不得继续用无关演示航班号冒充当前机（目标）。
- 品牌为 DJI：展示已实现的大疆能力，未实现直播则明示。

## Non-Functional

- **NFR-001**：控制类操作延迟反馈 < 用户可感知的卡住阈值（按钮 loading）。
- **NFR-002**：远控页性能优先保障视频与控制，AI 检测降级可关闭。

## Examples

1. 从任务远程控制进入 → 标题显示机场呼号与任务名 → WebRTC 出画 → 变焦生效。
2. 无 camera_list → 提示无法直播 → 仍可尝试部分不依赖 payload 的机场指令（若后端允许）。
3. 点击返航 → API 202/成功 → Toast。

## Out of Scope

- 手飞合规与空域授权法律流程。
- 多机同时远控。

## Known Gaps

- 轨迹过滤写死 `TARGET_FLIGHT_NO = 'BZXJ0013'`（`待修改问题.md` §3.1）。
- 标题写死「Docker2 / 道路巡检」（§3.2）。
- OSD 占位静态文案（§3.3）。
- 无航线时兜底巴中演示航迹 JSON（§3.6）。
- AI 配置键不一致（§4.1）。

## Traceability

- 菜单：`无人机控制`
- 组件：`UavControlPage.vue`、`UavControl.vue`、`UAVControlPanel.vue`、`UavControlScene.*`、`VideoZoomFactor.vue`
- Composable：`useUavCameraControl.ts`、`useAiOverlays.ts` 等
- API：`gdu.ts`（主）、设备直播工具
