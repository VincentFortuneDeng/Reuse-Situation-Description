# Project Constitution — 一网统飞（unified-flight）

## Project Overview

一网统飞平台前端（`unified-flight-web`）面向「多任务、多航线、统一监控」场景，为低空运营人员提供飞行监控大屏、空域/区域管理、飞行计划与任务、航线编辑、设备与远控、巡检与数据管理等能力。

与同源工程 `airspace_control_web`（管控端）分工：本项目侧重监控大屏、航线编辑与设备远控；完整空域审批与部分事件能力在管控端更完整，但本项目已具备空域/事件菜单实现。

## Technology Stack（强制）

| 类别 | 选型 | 版本约束 |
|------|------|----------|
| 语言 | TypeScript | 5.9.x |
| 框架 | Vue 3 | 3.5.x |
| UI | Element Plus | 2.10.x |
| 构建 | Vite | 7.x |
| 包管理 | pnpm | 10.x |
| 三维 | Cesium + Cloud33/BNCloud 云渲染 | Cesium 1.136.x |
| 图表 | ECharts | 5.4.x |
| HTTP | Axios | 经 `request.ts` / `ruoyiRequest.ts` |
| 实时 | WebSocket、MQTT | 经 utils 封装 |

禁止未经 constitution 修订引入第二套 UI 框架或第二套状态库替代现有全局状态模式。

## Architecture Principles

1. **菜单即导航**：页面切换由 `selectedMenu` / `currentSubmenu` 驱动，不以 Vue Router 页面路由为主路径。新增业务模块必须同步 Header 菜单与根布局条件挂载。
2. **场景持久、面板浮层**：`CloudScene`（云渲染）作为常驻背景；业务模块以浮层面板叠加，不得各自重复创建独立三维引擎实例（远控场景联动除外且须文档化）。
3. **规格与实现分离**：行为契约写在 `spedoc/unified-flight/specs`；实现细节与文件路径写在 architecture / Traceability。
4. **跨切面设备上下文**：机场/无人机 SN、相机负载、直播地址通过统一活跃设备上下文传递；禁止在远控/监控中硬编码演示 SN 作为生产默认（演示须显式 demo 开关）。
5. **双 API 客户端**：业务走 `BASE_API`；登录/系统走 `RUOYI_API`。不得混用鉴权头规则。
6. **与管控端同源约定**：命名、主题、快捷键、代码标记（TODO/FIXME 等）保持可对照；能力差异须在 product/spec 中声明。

## Coding Standards

### Naming

- Vue 组件：PascalCase 文件名与组件名
- 函数 / 变量：camelCase
- 常量：UPPER_SNAKE_CASE 或业务枚举中文键（菜单键历史沿用中文，新增勿随意改字符串）
- API 模块：按域拆分 `src/api/<domain>.ts`

### Error Handling

- 异步请求须处理失败：用户可见提示或空态，禁止静默吞掉导致展示假数据（生产路径）
- API 失败回退 Mock 仅允许在显式 demo 模式；默认路径须空列表 + 错误提示

### Security Rules

- Token 存 `localStorage`（`TOKEN_KEY`），请求头按 `AUTH_HEADER_NAME` + `AUTH_TOKEN_PREFIX`
- 登录密码传输遵循若依加密开关（`ENCRYPT_ENABLED`）；禁止在前端日志打印明文密码
- 禁止将生产密钥、MQTT 默认口令硬编码进业务逻辑；配置项放 `global-config*.js` 并由部署注入
- 用户输入进场景/地图前须校验；KMZ/文件上传须校验类型与大小边界

## State & Events

- 业务主导状态：`globalState.ts`、域内 `uavGlobalState`、composables（auth、activeDevice）
- Pinia 仅用于 Copilot 插件，不作为业务 Store 默认方案
- 跨组件协作优先 `eventBus` 约定事件名；新增事件须在 tech.md 登记

## Testing Requirements

- 关键路径（登录、任务→远控、设备直播、航线保存）变更须有可复现验收步骤（见各 Spec 验收）
- Bug 修复优先补 Spec Known Gaps 关闭说明与回归场景
- 不强制单元测试覆盖率门槛（当前仓库未建立）；引入测试时优先契约与关键域

## Change Discipline（SDD）

1. 行为变更先更新或提交 delta Spec，再改代码
2. 一次性改造使用 `changes/<name>/`（proposal / design / tasks / delta specs）
3. 合并后 sync 进 `specs/<domain>/spec.md`，归档 change
4. AI 实现不得违反本宪法；歧义时停止并提问

## Out of Bounds（禁止）

- 用演示航班号 / 演示 SN 作为生产默认过滤条件
- 在生产路径 API 失败时注入假任务、假设备列表
- 无 brand 时静默假定为某一厂商并进入错误控制分支
- 绕过活跃设备上下文在多处复制直播 URL 拼装逻辑
