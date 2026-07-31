# 一网统飞（unified-flight）SDD 基准规格包

> Spec-Anchored 棕地规格：从 `unified-flight-web` 代码现状反向生成，作为人与 AI 的**系统行为真相源**。  
> 方法论依据：`spedoc/SDD规范驱动开发完全研究指南.md` §5、OpenSpec 棕地结构。

**源码仓库**：`unified-flight-web`（Vue3 前端）  
**规格版本**：v0.1.0（与前端包版本对齐）  
**生成日期**：2026-07-17

---

## 阅读顺序

1. [constitution.md](./constitution.md) — 不可违反的工程原则
2. [product.md](./product.md) — 产品愿景与能力地图
3. [tech.md](./tech.md) — 技术栈与约定
4. [architecture.md](./architecture.md) — As-is 架构
5. [design.md](./design.md) — **UI 像素级复现契约**（驱动 AI / 外部工具生成等效界面）
6. [styles/](./styles/) — `src/styles` 源码镜像（与 design.md 配套直接引用）
7. [specs/](./specs/) — 按业务域的基准 Spec
8. [contracts/](./contracts/) — 接口与实时通道契约

后续变更请在 [changes/](./changes/) 下用 OpenSpec delta 流程（proposal → design → tasks → sync）。

---

## 菜单 ↔ Spec 域映射

| 一级菜单键 | Spec 域 | 说明 |
|-----------|---------|------|
| （登录门禁） | [auth](./specs/auth/spec.md) | 未登录强制登录页 |
| 飞行监控 | [flight-monitor](./specs/flight-monitor/spec.md) | 大屏统计 / AI / 工单 |
| 空域管理 | [airspace](./specs/airspace/spec.md) | 空域 CRUD / 审批 / 参数 |
| 飞行计划管理 | [flight-plan](./specs/flight-plan/spec.md) | 计划生命周期 |
| 任务管理 | [flight-task](./specs/flight-task/spec.md) | 任务列表与远控入口 |
| 航线管理 / 航线编辑 | [wayline](./specs/wayline/spec.md) | 航线与航点/巡逻编辑 |
| 设备管理 | [device](./specs/device/spec.md) | 本地设备与厂商控制 |
| 无人机控制 | [uav-control](./specs/uav-control/spec.md) | 单机远控页 |
| 事件管理 | [event](./specs/event/spec.md) | GDU HMS 事件 |
| 应急处置 | [emergency](./specs/emergency/spec.md) | 应急区域 |
| 数据管理 | [poi-data](./specs/poi-data/spec.md) | POI |
| 巡检管理 | [patrol](./specs/patrol/spec.md) | 巡检概览/记录/报告 |
| 飞行状态查看 | [flight-monitor](./specs/flight-monitor/spec.md) | 二级看板（同监控域） |
| （共享）三维场景 | [scene-core](./specs/scene-core/spec.md) | CloudScene / 图层 / 工具 |

---

## 改功能时改哪份 Spec？

| 变更类型 | 更新文件 |
|---------|----------|
| 菜单能力增减、验收变更 | 对应 `specs/<domain>/spec.md` |
| 技术栈/编码铁律 | `constitution.md`、`tech.md` |
| 跨模块交互、场景挂载 | `architecture.md` |
| **界面布局 / 视觉 / 组件模式** | **`design.md`**（令牌、布局原型、分屏 Brief） |
| 新增/变更 HTTP 或 WS | `contracts/api-overview.md`、`contracts/endpoints.md` |
| 一次性改造实现 | `changes/<name>/`（proposal + delta spec） |

---

## 与代码的关系

- **真相源优先级**：基准 Spec > 代码注释 > README 口述。若代码与 Spec 冲突，先判定是 Spec 过时还是实现漂移，再同步。
- **Known Gaps**：各 Spec 的「Known Gaps」节对齐 `unified-flight-web/待修改问题.md`，描述现状偏差，不假装已修复。
- **文件路径**：仅出现在 Traceability / architecture，不进入功能需求正文。

---

## 交叉校验清单（生成时已核对）

| 检查项 | 结果 |
|--------|------|
| Header 一级菜单 10 项均有 Spec 域 | 通过（见上表） |
| 程序内菜单：登录/远控/航线编辑/飞行状态/等待场景 | 覆盖在 auth、uav-control、wayline、flight-monitor、scene-core |
| 各 Spec 含 CARE + EARS + ≥2 Examples + Known Gaps + Traceability | 通过 |
| `spec.md` 正文不写死实现文件路径 | 通过（路径仅 Traceability） |
| P0 Gaps（任务 Mock、远控 camera_list）写入 flight-task | 通过 |
| 接口前缀与 `src/api` 一致 | 见 contracts/ |
| 原研究报告未改动 | `spedoc/*.md` 两份研究文档保持不动 |

---

## Known Gaps 索引（优先修复）

| 优先级 | 摘要 | Spec |
|--------|------|------|
| P0 | 任务列表 API 失败回退 Mock | [flight-task](./specs/flight-task/spec.md) |
| P0 | 远程控制无 camera_list 仍进入 | [flight-task](./specs/flight-task/spec.md) |
| P1 | brand 默认 DJI | [device](./specs/device/spec.md) |
| P1 | 多环境缺 zlmediakit | [device](./specs/device/spec.md) |
| P2 | 轨迹过滤写死航班号 | [uav-control](./specs/uav-control/spec.md) |
| P3 | 巡检 Mock | [patrol](./specs/patrol/spec.md) |

完整条目：`unified-flight-web/待修改问题.md`。

---

## AI 会话加载建议

```
1. spedoc/unified-flight/constitution.md
2. spedoc/unified-flight/architecture.md
3. 当前任务相关 specs/<domain>/spec.md
4. 若改接口：contracts/api-overview.md + endpoints.md
```

### 做界面设计 / 改 UI 时（像素级复现）

```
1. spedoc/unified-flight/design.md          # 必读：精确 CSS + Asset Manifest + 保真铁律
2. spedoc/unified-flight/styles/**          # 直接引用 blue.scss / cardCommon 等镜像
3. unified-flight-web/public/img + font     # 切图与字体必须拷贝，禁止用纯色代替
4. specs/<domain>/spec.md                  # 行为验收
```

勿仅用 design.md 的「原则描述」自由发挥；以 §2 起的精确 CSS 与 styles 镜像为准。
