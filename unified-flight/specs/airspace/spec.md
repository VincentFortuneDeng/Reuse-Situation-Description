# Spec: Airspace（空域管理）

## Context

空域管理覆盖空域资源的创建/编辑/启停、审批流与参数配置，并与场景绘制联动。本前端已实现相关菜单；与管控端能力有重叠，深度审批体验可能仍以管控端为准。

## Actors / User Stories

- 作为空域管理员，我希望维护空域几何与属性并提交审批。
- 作为审批人，我希望批准、驳回或转办空域申请。
- 作为管理员，我希望配置空域相关参数并查看历史。

## Functional Requirements

- **FR-001**：二级菜单 SHALL 支持「空域管理」「空域审批」「参数配置」等子视图切换。
- **FR-002**：系统 SHALL 提供空域列表、详情、创建、更新、删除。
- **FR-003**：用户 SHALL 能提交空域审批、启用/禁用及批量启停。
- **FR-004**：审批模块 SHALL 提供统计、列表、详情、批准、驳回、转办。
- **FR-005**：参数配置 SHALL 支持列表/详情/创建/更新/启停/删除/历史。
- **FR-006**：新增/编辑空域时，系统 SHALL 可进入场景绘制以采集几何，并用全局空域编辑状态标志协调 UI。
- **FR-007**：空域类型/状态展示 SHALL 使用统一字典标签（airspaceDict）。

## Acceptance Criteria（EARS）

- When 用户打开「空域管理」子菜单，the system shall 加载空域列表。
- When 用户提交审批成功，the system shall 在审批列表可查到对应记录。
- When 审批人批准成功，the system shall 更新审批与空域状态展示。
- When 用户进入绘制，the system shall 进入等待场景操作或等效绘制态，完成后写回几何。
- If 删除受阻（已被引用），the system shall 展示后端错误。

## Edge Cases & Error Behaviors

- 绘制时区域在 UE 侧不可见：属联调问题，前端须保留重试/提示。
- 无权限审批：API 失败提示。

## Non-Functional

- **NFR-001**：几何数据传输须保持精度，避免无关坐标简化导致合规偏差。
- **NFR-002**：编辑态标志须在取消/完成后复位，防止菜单残留「编辑中」。

## Examples

1. 新建禁飞区 → 场景多边形绘制 → 保存 → 列表可见 → 提交审批。
2. 审批列表批准 → 空域可用。
3. 参数配置启用一条规则 → 历史可查。

## Out of Scope

- 国家空域法规解释。
- 仅存在于管控端的差异化大屏能力。

## Known Gaps

- README 仍描述空域为 region 作业区；代码已有 `components/airspace` 与审批——以本 Spec 与代码为准。
- 地图作业区绘制与 UE 联调问题见仓库业务 Todo。
- 静态 JSON 区域数据（resource 静态禁飞区等）与后端 airspace 资源可能双轨并存。

## Traceability

- 菜单：`空域管理` + submenu
- 组件：`airspace/*`、`scene/SceneDraw.vue`、`Submenu.vue`
- 配置：`config/airspaceDict.ts`
- 状态：`airspaceCreateStatus`、`airspaceEditStatus`、`airspaceSelectData`
- API：`api/airspace.ts`
