# Spec: Device（设备管理）

## Context

本地设备注册表管理机场（gateway）与无人机，支持从大疆云同步、刷新状态，并按品牌进入 GDU 或 DJI 控制面板。设备是直播与远控的数据根源。

## Actors / User Stories

- 作为运维员，我希望录入/编辑/删除本地设备台账。
- 作为运维员，我希望同步云端设备并刷新在线状态。
- 作为运维员，我希望打开控制面板执行开舱、充电、直播等操作。

## Functional Requirements

- **FR-001**：系统 SHALL 提供本地设备列表；支持按 SN 查询详情。
- **FR-002**：用户 SHALL 能新增、更新、删除设备（区分 deviceType：gateway/drone 等）。
- **FR-003**：系统 SHALL 提供设备型号枚举（按 deviceType + brand）。
- **FR-004**：用户 SHALL 能刷新设备在线状态、从司空同步设备。
- **FR-005**：用户从列表进入控制时，系统 SHALL 写入活跃设备上下文，并按 brand 打开 GDU 或 DJI 控制界面。
- **FR-006**：brand 缺失或未知时，系统 SHALL 显示「未知」并禁止进入厂商控制，或强制用户补全 brand；**不得**默认当作 DJI 进入错误分支（目标行为）。
- **FR-007**：GDU 控制 SHALL 覆盖返航、舱门、充电、飞行器开关、航线暂停恢复、DRC、相机拍照/录像/变焦、直播启停与质量等（以后端代理能力为准）。
- **FR-008**：直播 URL SHALL 由 gatewaySn + payload + zlmediakit 配置动态生成；禁止依赖已删除的全局写死直播 URL。

## Acceptance Criteria（EARS）

- When 打开「设备管理」，the system shall 加载并展示设备列表。
- When 用户保存新设备成功，the system shall 在列表中可见。
- When 用户对含 camera_list 的 GDU 机场点控制，the system shall 打开 GDU 控制且可推导 WebRTC 播放地址。
- When brand 为空，the system shall 不打开错误厂商控制面板（目标）；现状见 Gaps。
- When 同步设备成功，the system shall 刷新列表反映云端变更。

## Edge Cases & Error Behaviors

- SN 含特殊字符：生成直播路径时须有编码策略（与 ZLM 约定）。
- 仅有 gateway 无 camera_list：控制页须提示无法直播/部分相机 API 不可用。
- DJI 设备：允许进入 DJI 控制；直播能力未对齐时须明示能力限制。

## Non-Functional

- **NFR-001**：控制指令须有确认或明显危险操作二次确认（如格式化、紧急停桨）。
- **NFR-002**：多环境 `global-config` 必须包含正确 `zlmediakit`，否则直播地址错误。

## Examples

1. 同步设备 → 列表出现机场 SN=xxx、brand=GDU、camera_list 非空 → 控制 → 直播起流成功。
2. 新增设备 brand 选 GDU → 保存 → 控制走 GduDeviceControl。
3. 刷新状态 → 在线/离线标识更新。

## Out of Scope

- 厂商固件升级包管理。
- 大疆直播与 `buildDeviceLiveUrls` 完全对齐（单独立项）。

## Known Gaps

- **P1**：多处 `brand || 'DJI'` 默认值，普宙可能走错分支（`待修改问题.md` §2.3）。
- **P1**：`global-config-ly.js` / `ulmq.js` 缺 zlmediakit（§2.5）。
- **P1**：流名规则与历史演示流不一致可致黑屏（§2.6）。
- **待定**：DJI 控制未接入活跃设备直播方案（§五）。
- OSD 变焦默认 `55-0-0`（§2.4）。

## Traceability

- 菜单：`设备管理`
- 组件：`DeviceManager.vue`、`Device*Dialog.vue`、`GduDeviceControl.vue`、`DjiDeviceControl.vue`、直播播放器组件
- Composable：`useActiveDeviceContext.ts`；`utils/deviceLiveUrls.ts`
- API：`device.ts`、`gdu.ts`、`dji.ts`
