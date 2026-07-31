# Styles Mirror — unified-flight-web/src/styles

本目录为前端样式源码快照，供外部工具 / AI **直接引用**，与 [design.md](../design.md) 像素级契约配套。

| 文件 | 说明 |
|------|------|
| `element/blue.scss` | 默认蓝色主题 CSS 变量 + `.buttonA` + 输入框/滚动条 |
| `element/dark.scss` | dark 主题 SCSS 转发（非默认） |
| `element/index.scss` | Element Plus 命名空间 `ep` |
| `cardCommon.scss` | 统计卡 mixin |
| `widget.scss` | 小组件 mixin |
| `table.scss` | `.common-table` mixin |
| `index.scss` | body 字体、autofill、引入 blue |

**维护**：当 `unified-flight-web/src/styles` 变更时，重新拷贝到本目录，并同步更新 `design.md` 精确 CSS 章节。

**资源**：切图与字体不在本目录，从 `unified-flight-web/public/img`、`public/font` 按 `design.md` §14 Asset Manifest 拷贝。
