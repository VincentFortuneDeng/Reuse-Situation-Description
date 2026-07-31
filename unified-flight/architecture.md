# Architecture (As-is) — 一网统飞前端

## Overview

系统为单页应用：登录后进入常驻三维场景 + 顶栏菜单 + 按菜单条件挂载的业务浮层。导航状态机用中文菜单键，而非 URL 路由。

```mermaid
flowchart LR
  Login[LogIn] -->|token| Shell[App Shell]
  Shell --> Header[BaseHeader]
  Shell --> Scene[CloudScene]
  Shell --> Panels[Feature Panels]
  Header -->|setMenu| GS[globalState]
  GS --> Panels
  Panels --> API[src/api]
  Panels --> Ctx[useActiveDeviceContext]
  Ctx --> UAV[UavControl]
  Scene --> Render[BNCloud or Cloud33]
  API --> BE[Backend 9102]
  API --> Ruoyi[Ruoyi Auth]
```

## Layering

| 层 | 职责 |
|----|------|
| Shell | `App.vue`：鉴权门禁、菜单条件渲染、CopilotWidget |
| Scene | `CloudScene` / Cesium 辅助：相机、图层、绘制、搜索、天气 |
| Feature | `components/{domain}`：列表/表单/控制面板 |
| Composables | 可复用行为：auth、设备上下文、相机、AI overlay |
| API | Axios 封装；静态 JSON 统计；外部 Open-Meteo |
| Realtime | WS/MQTT utils；直播播放器组件 |

## Navigation & Mounting

- 未登录：`selectedMenu === '登录'`，仅登录组件。
- 已登录：默认 `飞行监控`；Header 切换一级菜单；部分流程 `setMenu('无人机控制')` 进入全屏远控。
- 空域/巡检使用 `currentSubmenu` 切换子视图。
- 场景绘制等临时态：`等待场景操作`，结束后回 `prevMenu`。

## Cross-Cutting: Active Device Context

设备管理或任务「远程控制」写入活跃设备（gateway SN、brand、camera_list、任务摘要）。远控页、GDU 控制、变焦、监控弹窗读取该上下文生成：

- `payload_index`
- RTMP 推流 / WebRTC 播放 URL（ZLM）
- 控制 API 路径中的 `gatewaySn`

**风险点**：任务 API 失败 Mock、未匹配设备仅写 gatewaySn、brand 默认 DJI — 见 device / flight-task Spec Known Gaps。

## Scene Integration

- `RenderType` 选择 BNCloud（WebSocket peer-stream）或 Cloud33（sceneID + server）。
- 业务图层经 `SceneLayerControl` 等与 UE/云渲染实体交互；部分映射仍绑演示航班号。
- 航线编辑：列表/工具条通过 eventBus 与场景预览联动。
- 远控：`UavControlScene` 同步飞机位置与相机跟随（当前可过滤固定航班号）。

## Data Flow Examples

### 计划 → 任务 → 远控

1. 飞行计划创建/审批/下发（`/api/v1/flight-plan/*`）
2. 任务列表（`/resource/v0.1/flight-task/list`）
3. 远程控制：匹配本地设备 → `setActiveDevice` → `setMenu('无人机控制')`
4. 远控页拉直播、发 GDU 控制指令

### 航线编辑

1. 航线列表 → 进入航点或巡逻编辑菜单
2. 编辑 `uavGlobalState` → 场景预览
3. 保存 → wayline API → 回列表

## External Systems

| 系统 | 作用 |
|------|------|
| 业务微服务（9102） | 资源、计划、GDU 代理、轨迹 WS |
| 若依认证 | Token 颁发 |
| 大疆司空 OpenAPI（经后端 `/openapi`） | 项目/设备/任务/航线 |
| ZLM | 直播流转发 |
| Cloud33 / BNCloud | 三维渲染
| Open-Meteo | 顶栏天气 |
| Copilot / BlinkOS | AI 助手（可选） |

## Non-Goals of This Document

不描述后端内部模块划分；后端契约以 `contracts/` 中从前端反推的内容为准。
