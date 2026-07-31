# API Overview — 一网统飞前端接口契约总览

> 由 `unified-flight-web/src/api` 与 realtime utils **反向推导**，描述前端依赖的外部契约，非后端源码权威。

## Clients

| 客户端 | Base URL 来源 | 默认 | 鉴权 |
|--------|---------------|------|------|
| `request.ts` | `globalConfig.BASE_API` | `{origin}/api` | Bearer `Admin-Token` |
| `ruoyiRequest.ts` | `globalConfig.RUOYI_API` | `{origin}/prod-api/admin` | 登录前无 Token；业务后 Bearer |
| 静态 fetch | 相对 `./data/...` 或 `/data/...` | 本地 public | 无 |
| Open-Meteo | 固定 HTTPS | `api.open-meteo.com` | 无 |

## Path Prefix 约定

| 前缀 | 含义 | 典型域 |
|------|------|--------|
| `/system/auth/*` | 若依认证（经 RUOYI_API） | auth |
| `/api/v1/flight-plan/*` | 飞行计划 | flight-plan |
| `/api/v1/flight-task/*` | 任务控制指令 | flight-task |
| `/resource/v0.1/flight-task/*` | 本地任务资源 | flight-task |
| `/resource/v0.1/wayline/*` | 航线 | wayline |
| `/resource/v0.1/device*` | 本地设备 | device |
| `/resource/v0.1/gdu-device/*` | GDU 控制代理 | device / uav-control |
| `/resource/v0.1/gdu-*` | GDU 状态/HMS/直播 | device |
| `/uav/gdu/*` | GDU 媒体/轨迹/AI | device / flight-task |
| `/openapi/v0.1/*` | 大疆司空代理 | device / dji |
| `/resource/v0.1/airspace*` | 空域/审批/配置 | airspace |
| `/resource/v0.1/region/*` | 区域 | emergency |
| `/resource/v0.1/poi/*` | POI | poi-data |
| `/resource/v0.1/gdu-hms/list` | HMS 事件列表 | event |
| `/gis/*` | GIS 图层统计 | scene-core |
| `/resource/v0.1/realtime-flight-detection/list` | 实时侦测 | flight-monitor |

开发代理：浏览器 `/api/...` → Vite → `localhost:9102/...`（去掉 `/api` 前缀）。故运行时路径仍写 `/api` 或 `/resource` 取决于 axios baseURL 是否已含 `/api`。

**注意**：`BASE_API` 已是 `/api` 时，模块内路径若再写 `/api/v1/...` 可能变成 `/api/api/v1/...` 或由后端兼容——以现场联调为准；契约记录前端源码中的 path 字符串。

## Realtime

| 通道 | URL | 用途 |
|------|-----|------|
| GDU Track WS | `ws(s)://{host}/api/ws/gdu-track` | 轨迹、任务进度、AI 状态 |
| GDU OSD WS | `ws(s)://{host}/api/ws/gdu-osd` | OSD |
| MQTT over WS | `ws(s)://{host}/mqtt-ws` 或 `GDU_MQTT_WS_URL` | services_reply、thing OSD |
| 模拟轨迹 | `globalConfig.uav_livedataUrl` | 演示态势 |
| ZLM WebRTC/FLV | `zlmediakit.*` + gatewaySn | 直播播放 |

MQTT 账号：配置项 `GDU_MQTT_USERNAME` / `GDU_MQTT_PASSWORD`（禁止写入业务 Spec 明文生产口令）。

## 响应约定（观察）

多数业务接口返回形如 `{ code, msg, data }`；`code === 0` 或与若依约定成功码视为成功。精确码表以后端为准；前端 Spec 要求失败走错误提示而非 Mock（生产路径）。

## 相关 Spec

各域 Traceability 指向本目录；端点明细见 [endpoints.md](./endpoints.md)。
