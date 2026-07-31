# Tech Steering — 一网统飞前端

## Stack Versions

- Vue 3.5、TypeScript 5.9、Vite 7、Element Plus 2.10、Cesium 1.136、ECharts 5.4、Axios、MQTT、mpegts.js、@turf/turf
- 本地包：`@agent-copilot/vue`、`@agent-copilot/shared`（`../copilot/packages`）

## Repository Layout（约定）

```
unified-flight-web/
├── public/global-config*.js   # 运行时配置（按场景切换）
├── src/api/                   # HTTP 封装（按域）
├── src/components/            # 业务 UI（按域子目录）
├── src/composables/           # auth、设备上下文、相机等
├── src/config/                # 菜单布局、空域字典、copilot
├── src/utils/                 # eventBus、GDU WS/MQTT、直播 URL
├── src/globalState.ts         # 菜单与跨模块轻量状态
├── src/App.vue                # 根布局：条件挂载全部面板
└── src/main.ts                # ViteSSG 入口
```

无 `src/pages/` 业务路由；`unplugin-vue-router` 的 RouteNamedMap 为空。

## Navigation Model

| 状态 | 含义 |
|------|------|
| `selectedMenu` | 一级模块键（中文），如 `飞行监控`、`设备管理` |
| `currentSubmenu` | 二级模块（空域、巡检等） |
| `prevMenu` | 进入「等待场景操作」或登录前的回退 |
| `setMenu(menu)` | 切换菜单的唯一推荐入口 |

Header 菜单源：`BaseHeader.vue` →  
`['飞行监控','空域管理','事件管理','飞行计划管理','航线管理','设备管理','应急处置','数据管理','任务管理','巡检管理']`

另有程序内菜单：`登录`、`无人机控制`、`飞行状态查看`、`航线编辑-航点航线`、`航线编辑-巡逻航线`、`等待场景操作`。

## HTTP Clients

| 客户端 | Base | 用途 |
|--------|------|------|
| `request.ts` | `globalConfig.BASE_API`（默认 `/api`） | 业务资源、计划、设备、GDU、DJI OpenAPI 代理 |
| `ruoyiRequest.ts` | `globalConfig.RUOYI_API`（默认 `/prod-api/admin`） | 登录/登出/验证码 |

开发代理（vite）：`/api` → `localhost:9102`（剥离 `/api` 前缀）；`/openapi` → 同后端；`/prod-api/admin` → 若依；`/mqtt-ws`、`/copilot-api`、`/blinkos-ws` 见 vite 配置。

## Runtime Config（`window.globalConfig`）

关键键：`BASE_API`、`RUOYI_API`、`TOKEN_KEY`、`CLIENT_ID`、`TENANT_ID`、`ENCRYPT_ENABLED`、`CAPTCHA_ENABLED`、`RSA_PUBLIC_KEY`、`RenderType`（`BNCloud`|`Cloud33`）、场景连接、`DefaultView`、`cameraLimit`、`zlmediakit`、`uav_livedataUrl`、`aiSimulations*`、`puddleDetection` 等。

场景变体文件：`global-config.js`、`global-config-bz.js`、`global-config-ly.js`、`global-config-ulmq.js`。部署时须保证 `zlmediakit` 结构齐全。

## State Modules

| 模块 | 职责 |
|------|------|
| `globalState.ts` | 菜单、图表类型、当前计划/任务、空域编辑标志、视角等级 |
| `uavGlobalState.ts` | 航线编辑选中态、航点与动作 |
| `composables/auth.ts` | `isLoggedIn`、login/logout 副作用 |
| `useActiveDeviceContext` | 活跃 gateway/drone、payload、直播 URL |
| `eventBus` | 航线保存/取消、面板折叠等 |

Pinia：仅 Copilot 插件使用。

## Realtime Channels

| 通道 | 路径/配置 | 用途 |
|------|-----------|------|
| GDU Track WS | `/api/ws/gdu-track` | 轨迹、任务进度、AI 分析状态 |
| GDU OSD WS | `/api/ws/gdu-osd` | OSD |
| MQTT over WS | `/mqtt-ws` 或 `GDU_MQTT_WS_URL` | services_reply、OSD topic |
| 模拟轨迹 | `uav_livedataUrl` | 云渲染/演示通道 |
| 直播 | ZLM WebRTC/FLV（`deviceLiveUrls`） | 设备画面 |

## Build & Deploy

- `npm run build`：根路径
- `npm run build:subpath`：`/unified-flight/`（`VITE_BASE_PATH`）
- Cesium 静态资源：`public/cesium` 须与依赖版本同步

## Shortcuts

- `Alt+Q`：显隐 UI 浮层
- `Alt+W`：场景 API 调试
- `Alt+T`：主题切换
- `Esc`：取消场景跟随

## Event Bus 登记（已知）

航线保存/取消、面板折叠等（以 `utils/eventBus.ts` 与航线编辑组件为准）；新增事件名须避免魔法字符串散落，优先集中常量。

## Coding Entry Rules

- 新增菜单：改 `BaseHeader` + `App.vue` 挂载 + 本 SDD 域 Spec
- 航线编辑：复用 `kmzParser` 与既有 eventBus 约定
- 直播/相机：走 `useActiveDeviceContext` + `deviceLiveUrls`，禁止复制粘贴拼 URL
