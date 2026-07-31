# Changes — 后续变更目录

本目录用于 OpenSpec **增量变更**（棕地演进），初始为空。

## 流程

1. 新建 `changes/<change-name>/`
2. 编写 `proposal.md`（为什么改、影响域）
3. 编写 `design.md`（怎么改）
4. 编写 `tasks.md`（原子任务）
5. 编写 `specs/<domain>/spec.md`（相对基准 Spec 的 delta）
6. 实现并验证后：sync 进 `../specs/`，将 change 归档

## 命名建议

- `fix-task-list-mock-fallback`
- `align-active-device-on-remote-control`
- `add-zlmediakit-to-ly-ulmq-configs`

详见上级 [README.md](../README.md) 与 `spedoc/SDD规范驱动开发完全研究指南.md` §4.2 / §5。
