# Spec: Scene Core（三维场景与共享工具）

## Context

三维云渲染场景是一网统飞的持久画布。几乎所有业务浮层叠在该场景之上；图层、搜索、绘制、天气、图例、监控弹窗等为跨域共享能力。

## Actors / User Stories

- 作为监控员，我希望打开系统即看到正确默认视角的三维场景。
- 作为规划员，我希望开关图层、搜索定位、使用场景工具完成作业。

## Functional Requirements

- **FR-001**：系统 SHALL 按 `globalConfig.RenderType` 初始化 BNCloud 或 Cloud33 云渲染连接。
- **FR-002**：当 `DefaultView.autoset` 为真时，系统 SHALL 在场景就绪后应用配置的默认相机位置与姿态。
- **FR-003**：系统 SHALL 提供图层控制，允许用户显示/隐藏业务图层（含无人机态势等配置图层）。
- **FR-004**：系统 SHALL 提供场景搜索、场景工具条、天气控制、图例等共享控件（在适用菜单下可见）。
- **FR-005**：当进入需地图绘制的流程时，系统 SHALL 可切换至「等待场景操作」并展示操作提示，完成后恢复上一菜单。
- **FR-006**：系统 SHALL 支持快捷键：Alt+Q 显隐浮层、Alt+W 调试、Esc 取消跟随（与 tech 一致）。
- **FR-007**：监控场景下 SHALL 支持多设备监控弹窗，直播地址基于活跃/列表设备动态生成，而非静态 JSON。

## Acceptance Criteria（EARS）

- When 配置为 BNCloud 且 WebSocket 可达，the system shall 在合理时间内呈现三维画面（以现场网络为准，失败须有可见错误/重试态）。
- When 用户切换图层开关，the system shall 反映图层可见性变化。
- When 用户按 Esc 且处于视角跟踪，the system shall 退出跟踪。
- When 用户在监控弹窗切换设备，the system shall 更新对应格子的播放地址与 SN 一致。
- If 云渲染服务不可用，the system shall 不静默假造成功渲染（须提示或占位）。

## Edge Cases & Error Behaviors

- 错误 sceneID / WS 地址：连接失败提示。
- `cameraLimit` 启用时限制俯仰/高度越界操作。
- 无设备时监控弹窗为空态。

## Non-Functional

- **NFR-001**：同一应用实例默认仅一个主云渲染宿主（远控联动场景除外且须隔离说明）。
- **NFR-002**：场景配置按部署环境切换，禁止把内网调试地址提交为唯一生产配置而不提供变体文件。

## Examples

1. 巴中部署加载 `global-config-bz.js` → BNCloud WS 连接 → 默认全市视角。
2. 用户打开图层「无人机」→ 态势点位按 `uav_livedataUrl` 或真实轨迹源更新。
3. 空域新增进入绘制 → 菜单变为「等待场景操作」→ 完成后回到空域管理。

## Out of Scope

- UE/云渲染服务端本身实现。
- Cesium 与云渲染的底层协议细节。

## Known Gaps

- `uav_livedataUrl` 可能指向模拟通道而非 `gdu-track`（演示/生产需产品确认）。
- 云渲染实体模型映射可能写死 BZXJ 编号，与真实 gatewaySn 未自动对应。
- 轨迹 JSON 兜底（如巴中演示航迹）在无任务航线时仍可能绘制。

## Traceability

- 组件：`scene/CloudScene.vue`、`SceneLayerControl`、`SceneSearch`、`SceneTools`、`SceneDraw`、`SceneWeatherControl`、`SceneMonitorModal`、`cesiumScene/*`
- 配置：`public/global-config*.js`
