# Endpoints Catalog — 从前端反推

路径为 `src/api` 中字面量。`Client`：`R`=request，`Y`=ruoyi，`E`=external/static。  
请求/响应体未在类型中写死的标注 `TBD-from-runtime`。

---

## Auth（Y）

| 函数 | Method | Path | 域 | 要点 |
|------|--------|------|-----|------|
| getCaptcha | GET | `/system/auth/code` | auth | 返回 uuid/img |
| login | POST | `/system/auth/login` | auth | body: username, password, clientId, grantType, tenantId；可选 code,uuid；可加密 |
| logout | POST | `/system/auth/logout` | auth | — |

**示例 login body**：
```json
{
  "username": "admin",
  "password": "***",
  "clientId": "e5cd7e4891bf95d1d19206ce24a7b32e",
  "grantType": "password",
  "tenantId": "000000"
}
```
**示例成功 data**：`{ "access_token": "...", "expire_in": 7200 }`（字段名以实际为准）

---

## Flight Plan（R）

| 函数 | Method | Path |
|------|--------|------|
| createLocalFlightPlan | POST | `/api/v1/flight-plan` |
| getLocalFlightPlanList | GET | `/api/v1/flight-plan/list` |
| getFlightPlanInfo | GET | `/api/v1/flight-plan/{plan_uuid}` |
| submitFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/submit` |
| auditFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/audit` |
| suspendFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/suspend` |
| restoreFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/restore` |
| deleteLocalFlightPlan | DELETE | `/api/v1/flight-plan/{plan_uuid}` |
| uploadFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/upload` |
| generateTaskFromPlan | POST | `/api/v1/flight-plan/{plan_uuid}/generate-task` |
| dispatchFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/dispatch` |
| startFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/start` |
| cancelFlightPlanTask | POST | `/api/v1/flight-plan/{plan_uuid}/cancel-task` |
| returnHomeFlightPlan | POST | `/api/v1/flight-plan/{plan_uuid}/return-home` |

**audit body 要点**：`approved`, `remark?`, `audit_by?`

---

## Flight Task（R）

| 函数 | Method | Path | 说明 |
|------|--------|------|------|
| prepareFlightTask | POST | `/api/v1/flight-task/{task_uuid}/prepare` | query brand |
| startFlightTask | POST | `/api/v1/flight-task/{task_uuid}/start` | query brand |
| pauseFlightTask | POST | `/api/v1/flight-task/{task_uuid}/pause` | query brand |
| cancelFlightTask | POST | `/api/v1/flight-task/{task_uuid}/cancel` | query brand |
| createLocalFlightTask | POST | `/resource/v0.1/flight-task` | |
| getLocalFlightTaskList | GET | `/resource/v0.1/flight-task/list` | |
| getLocalFlightTaskStats | GET | `/resource/v0.1/flight-task/stats` | |
| uploadFlightTask | POST | `/resource/v0.1/flight-task/{task_uuid}/upload` | |
| deleteLocalFlightTask | DELETE | `/resource/v0.1/flight-task/{task_id}` | |
| getFlightTaskTrack | GET | `/resource/v0.1/flight-task/{task_id}/track` | |
| getFlightTaskMedia | GET | `/resource/v0.1/flight-task/{task_id}/media` | |
| getFlightTaskAnalysis | GET | `/resource/v0.1/flight-task/{task_id}/analysis` | |

---

## Wayline（R）

| 函数 | Method | Path |
|------|--------|------|
| createLocalWayline | POST | `/resource/v0.1/wayline` |
| getLocalWaylineList | GET | `/resource/v0.1/wayline/list` |
| getLocalWaylineDetail | GET | `/resource/v0.1/wayline/{waylineId}` |
| updateLocalWayline | PUT | `/resource/v0.1/wayline/{waylineId}` |
| deleteLocalWayline | DELETE | `/resource/v0.1/wayline/{waylineId}` |
| batchDeleteLocalWayline | DELETE | `/resource/v0.1/wayline/batch` |

**create 要点**：`name`, `template`, `template_type?`, `device_model_key?`, `payload_information?`, `distance?`, `wayline_point_nums?`, `size?`, `project_uuid?`  
**batch body**：`{ "ids": number[] }`

---

## Device（R）

| 函数 | Method | Path |
|------|--------|------|
| addLocalDevice | POST | `/resource/v0.1/device` |
| getLocalDeviceList | GET | `/resource/v0.1/device/list` |
| getLocalDeviceBySn | GET | `/resource/v0.1/device/{sn}` |
| updateLocalDevice | PUT | `/resource/v0.1/device` |
| deleteLocalDevice | DELETE | `/resource/v0.1/device` |
| getDeviceTypeEnumList | GET | `/resource/v0.1/device-type-enum/list` |
| refreshDeviceStatus | POST | `/resource/v0.1/device/refresh-status` |
| syncDevices | POST | `/resource/v0.1/device/sync` |

**update 要点**：`deviceType`, `originalSn` 必填；`sn`, `callsign`, `deviceModelName`  
**delete query**：`deviceType`, `sn`

---

## GDU Control / State / Live（R）

基路径：`/resource/v0.1/gdu-device/{gatewaySn}/...`

| 能力组 | 代表 Path 后缀 |
|--------|----------------|
| 返航 | `return-home`, `return-home-cancel` |
| 控制权 | `nest-authority-grab` |
| 航线 | `flighttask-pause`, `flighttask-recovery` |
| 飞行器/舱/充电/格式化 | `drone-open/close`, `cover-*`, `charge-*`, `*-format`, `device-reboot` |
| DRC | `drc-mode-enter/exit`, `drone-control`, `drone-emergency-stop`, `drc-heart-beat` |
| 相机 | `camera-focal-length-set`, `camera-frame-zoom`, `camera-mode-switch`, `camera-photo-*`, `camera-recording-*` |
| 飞行 | `takeoff-to-point`, `fly-to-point*`, `orbit-fly`, `set-orbit-*`, `allow-fly-battery`, `rapidly-takeoff-setting` |

直播：`/resource/v0.1/gdu-live/{gatewaySn}/list|active|start|stop|set-quality|set-lens|set-saving-mode|set-video-format`

状态：
- `/resource/v0.1/gdu-drone-state/...`
- `/resource/v0.1/gdu-dock-state/...`
- `/resource/v0.1/gdu-device-hms/...`

媒体/AI/轨迹：`/uav/gdu/flight-task/track/{taskUuid}`、`/uav/gdu/media/**`、`/uav/gdu/media/ai-result/**`

**相机变焦示例 body**：
```json
{
  "payload_index": "55-0-0",
  "camera_type": "zoom",
  "zoom_factor": 2.0
}
```
（`payload_index` 须来自活跃设备，禁止生产默认写死）

完整函数表见源码 `api/gdu.ts`（约 80 个导出）。

---

## DJI OpenAPI Proxy（R）

基路径：`/openapi/v0.1`（请求带 `X-Request-Id`）

| 分组 | 代表 Path |
|------|-----------|
| 系统/项目 | `/system_status`, `/project`, `/project/member`, `/project/sts-token` |
| 设备 | `/device`, `/project/device`, `/device/hms`, `/device/{sn}/state`, `/device/control`, `/device/{sn}/command` |
| 镜头/流 | `/device/change-lens`, `/device/change-camera`, `/device/stream/quality` |
| 直播 | `/live-stream/start|stop`, `/live-stream/converter` |
| 任务 | `/flight-task`, `/flight-task/list`, `/flight-task/{uuid}`, `.../status|track|media` |
| 航线 | `/wayline`, `/wayline/{id}`, `.../download`, `/wayline/finish-upload`, `/wayline/batch-delete` |
| 模型/地图 | `/model/**`, `/map/element` |

---

## Airspace（R）

| 资源 | Methods / Paths |
|------|-----------------|
| airspace | CRUD `/resource/v0.1/airspace`；`submit|enable|disable`；`batch-enable|batch-disable` |
| approval | `/resource/v0.1/airspace-approval/stats|list|{id}`；`approve|reject|transfer` |
| config | `/resource/v0.1/airspace-config` CRUD + `enable|disable|history` |

---

## Region / POI / Alerts（R）

| 函数 | Method | Path | 域 |
|------|--------|------|-----|
| getRegionList / add / update / delete / batchDelete / download | * | `/resource/v0.1/region/**` | emergency |
| getPoiList / add / update / delete / batchDelete | * | `/resource/v0.1/poi/**` | poi-data |
| getAirportList | GET | `/resource/v0.1/airport/list` | poi-data |
| getAlertInfoList | GET | `/resource/v0.1/alert-info/list` | monitor |
| getTrafficHeat | GET | `/resource/v0.1/realtime-flight-detection/list` | monitor |
| getCivilAirRouteList | GET | `/resource/v0.1/civil-air-route/list` | scene |
| getUavAirRouteByFlightNo | GET | `/resource/v0.1/uav-air-route/by-flight-no` | scene |

---

## Event（R）

| 函数 | Method | Path |
|------|--------|------|
| getGduHmsEventList | GET | `/resource/v0.1/gdu-hms/list` |

Query：`pageNum`, `pageSize`, `begin_time?`, `end_time?`, `level?`

---

## GIS（R）

| 函数 | Method | Path |
|------|--------|------|
| getClassTree | GET | `/gis/class/tree` |
| getLayerList | GET | `/gis/layer/list` |
| getLayerFields | GET | `/gis/layer/fields` |
| statistics | POST | `/gis/statistics` |

---

## Stats / Weather（E + R）

| 来源 | Path 模式 | 域 |
|------|-----------|-----|
| ufStats 静态 | `./data/ufStats/*.json` | flight-monitor |
| stats 静态 | `./data/stat_*.json` | flight-monitor |
| 实时侦测 | GET `/resource/v0.1/realtime-flight-detection/list` | flight-monitor |
| Open-Meteo | `https://api.open-meteo.com/v1/forecast` | header weather |
| resource 静态图层 | `./data/noFlyZone.json` 等 | scene（演示图层） |

---

## Patrol

当前无独立 `api/patrol.ts`；UI 以组件内 mock 为主。未来端点应在本文件增补并更新 `specs/patrol/spec.md`。

---

## Realtime（非 REST）

| 名称 | URL | 消息用途 |
|------|-----|----------|
| gdu-track | `/api/ws/gdu-track` | 轨迹、services_reply、分析进度 |
| gdu-osd | `/api/ws/gdu-osd` | OSD |
| mqtt-ws | `/mqtt-ws` | MQTT bridge |
| uav_livedataUrl | 配置项 | 模拟态势 |

载荷 schema：`TBD-from-runtime`（以 `gduTrackWs.ts` / `gduOsdWs.ts` 解析字段为准）。
