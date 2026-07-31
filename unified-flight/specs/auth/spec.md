# Spec: Auth（登录鉴权）

## Context

用户访问一网统飞前端时，须通过若依体系认证获得 Token 后方可进入业务菜单。鉴权是所有业务域的前置门禁。

## Actors / User Stories

- 作为操作员，我希望使用账号密码登录，以便进入飞行监控。
- 作为操作员，我希望登出后清除本地凭证，以便防止他人误用会话。

## Functional Requirements

- **FR-001**：系统 SHALL 在本地不存在有效 Token 时展示登录界面，且不展示业务菜单内容。
- **FR-002**：用户提交用户名与密码后，系统 SHALL 调用若依登录接口；成功时持久化 `access_token` 到 `TOKEN_KEY`，并将菜单切换到「飞行监控」。
- **FR-003**：当 `CAPTCHA_ENABLED` 为真时，系统 SHALL 要求验证码（code + uuid）一并提交；为假时 SHALL 不强制验证码。
- **FR-004**：登录请求在 `ENCRYPT_ENABLED` 为真时 SHALL 按若依客户端加密规则发送密码相关字段。
- **FR-005**：用户触发登出时，系统 SHALL 调用登出接口（失败可忽略）、清除 Token 与 Copilot 用户标识，并回到登录菜单。
- **FR-006**：页面加载时系统 SHALL 根据 localStorage Token 恢复登录态；有 Token 则进入「飞行监控」。

## Acceptance Criteria（EARS）

- When 用户打开应用且 localStorage 无 Token，the system shall 仅显示登录页。
- When 用户输入正确凭证且登录 API 成功，the system shall 在 1 秒内进入「飞行监控」且后续业务请求携带 Bearer Token。
- When 登录 API 返回失败，the system shall 显示错误提示且不写入有效业务会话。
- When 用户登出，the system shall 清除 Token 并显示登录页。
- If `CAPTCHA_ENABLED` 为真且用户未填验证码，the system shall 阻止提交或提示补全。

## Edge Cases & Error Behaviors

- 登出 API 网络失败：仍清除本地 Token。
- Token 存在但已过期：由业务 API 401 处理（前端应回到登录；具体拦截以实现为准，须避免空白页无提示）。
- 空用户名/密码：前端校验拦截。

## Non-Functional

- **NFR-001**：禁止在控制台或 UI 回显明文密码。
- **NFR-002**：登录接口请求不得携带已有业务 Token 头（`isToken: false`）。

## Examples

1. **成功登录**：用户 `admin` / 正确密码 → API 返回 `access_token` → `Admin-Token` 写入 → `selectedMenu=飞行监控`。
2. **失败登录**：错误密码 → 提示失败 → 仍停留登录页，无 Token。
3. **刷新恢复**：已有 Token 刷新页面 → 直接进入飞行监控，不闪登录表单（或极短校验后进入）。

## Out of Scope

- 用户注册、找回密码、角色权限细粒度菜单裁剪（若后端有角色，前端当前未做完整 RBAC 菜单过滤则不在本 Spec 强制）。

## Known Gaps

- 验证码默认关闭（开发配置）；生产须与 Nacos/若依一致开启策略。
- 401 统一拦截与自动跳转行为依赖 `request`/`ruoyiRequest` 实现，须与运维约定一致。

## Traceability

- 菜单键：`登录`
- 组件：`LogIn.vue`；`composables/auth.ts`
- API：`api/auth.ts`（`/system/auth/code|login|logout`）
