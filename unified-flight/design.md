# Design Spec — 一网统飞 UI（像素级复现契约）

> **目标**：其他软件 / AI 依据本文件生成的界面，须与 `unified-flight-web` **现网视觉等效**，而不是「同功能换皮」。  
> **原则**：本文件是**样式真相源快照**（从 `src/styles` + 关键组件 `<style>` 反向固化）。生成 UI 时 **复制数值与资源路径**，禁止 invent 新配色/新圆角/新字体体系。  
> **默认主题**：`blue`（`html`/`body` 带 class `blue`）  
> **Element Plus 命名空间**：`ep`（类名 `.ep-*`，不是 `.el-*`）  
> **版本**：v0.2.0（相对 v0.1 从「设计原则」升级为「可复现样式目录」）  
> **同步源**：`unified-flight-web/src/styles/**`、`App.vue`、`BaseHeader.vue`、`LogIn.vue`、列表/远控/统计卡组件  
> **源码镜像**：同目录 [`styles/`](./styles/) 为 `src/styles` 的完整拷贝，生成工程可直接引用，与本文 §2–§4 一致。

---

## 0. 保真铁律（生成前必读）

1. **禁止重设计**：不得使用紫渐变、白底 SaaS 卡片墙、Inter 主字体、大圆角胶囊、多层阴影体系替换现有工业蓝玻璃风。
2. **必须复用资源**：背景/卡头/菜单/登录框等必须使用下文 **Asset Manifest** 中的 `/img/...` 路径（从 `unified-flight-web/public/img` 拷贝），不得用 CSS 渐变「模拟」卡头图。
3. **必须挂主题**：根节点 `class="blue"`；CSS 变量以 `:root.blue` 为准。
4. **必须用 EP 命名空间 `ep`**。
5. **布局必须场景穿透**：`.ui-overlay` / `.center-panel` 默认 `pointer-events: none`；仅面板自身 `auto`。
6. **数值优先于描述**：若「原则描述」与下文「精确 CSS」冲突，以精确 CSS / 源码为准。
7. **生成后自检**：对照 §12 Checklist；色值、高度、资源路径任一不符即判不合格。

### AI / 外部工具固定 Prompt

```
你正在复现「一网统飞 unified-flight-web」现有 UI，不是重新设计。
唯一视觉规范：spedoc/unified-flight/design.md（v0.2+）
必须：
- 使用文档中的完整 CSS 变量、mixin 展开结果、组件类名与 /img 资源
- Element Plus namespace=ep，主题 class=blue
- 统计卡必须用 card_title_background.png 做 40px 高卡头
- 全幅业务页必须用 singlePageBackgroud.png
禁止：换配色、换字体体系、用纯 CSS 替代切图、改变 60px 顶栏高度、取消 pointer-events 穿透模型
输出：可运行的 HTML/CSS 或 Vue+SCSS，并附资源清单。
```

---

## 1. 技术栈约束（复现时）

| 项 | 值 |
|----|-----|
| 框架 | Vue 3 + Element Plus 2.x |
| EP namespace | `ep` |
| 主题 | 默认 `blue`；另有 `light` / `dark`（生产以 blue 为准） |
| 栅格 | Element `el-row` 24 列；菜单布局见 `tech.md` / `menuLayout.ts` |
| 字体（正文） | `Inter, system-ui, Avenir, 'Helvetica Neue', Helvetica, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', '微软雅黑', Arial, sans-serif` |
| 字体（菜单/二级） | `'庞门正道标题体', sans-serif`（`/font/PangMenZhengDaoBiaoTiTiMianFeiBan-2.ttf`） |
| 字体（卡标题） | `'MiSans', sans-serif` |
| 顶栏高度变量 | `--ep-menu-item-height: 60px` |

---

## 2. 全局 CSS 变量（完整拷贝自 `blue.scss`）

生成 UI 时原样注入：

```css
:root.blue {
  --ep-bg-color: #012f51;
  --ep-bg-color-page: #0a6dd5;
  --ep-bg-color-overlay: #0d448b;

  --ep-botton-bg-color: rgba(0, 38, 64, 0.7);
  --ep-botton-border-color: rgba(0, 196, 255, 0.6);
  --ep-botton-box-shadow: inset 0px 0px 4px rgba(40, 143, 212, 1);
  --ep-botton-hover-bg-color: rgba(0, 117, 135, 0.76);
  --ep-botton-selected-bg-color: rgba(0, 117, 135, 0.76);

  --ep-text-color-primary: #ffffff;
  --ep-text-color-hover: #9bc3ec;
  --ep-text-color-regular: #e0e0e0;
  --ep-text-color-secondary: #b0b0b0;
  --ep-text-color-placeholder: #808080;
  --ep-text-color-disabled: #606060;

  --ep-border-color: #aec0d2;
  --ep-border-color-light: #274c71;
  --ep-border-color-lighter: #0a1a2a;
  --ep-border-color-extra-light: #0a0f1a;
  --ep-border-color-dark: #3a4a5a;
  --ep-border-color-darker: #4a5a6a;

  --ep-fill-color: #1e6ef8;
  --ep-fill-color-light: rgba(48, 112, 192, 0.76);
  --ep-fill-color-lighter: rgba(47, 143, 241, 0.2);
  --ep-fill-color-extra-light: #96eab8;
  --ep-fill-color-dark: #0a9b71;
  --ep-fill-color-darker: #e1ca28;
  --ep-fill-color-blank: transparent;

  --ep-card-panel-bg: linear-gradient(180deg, rgba(0, 38, 64, 0.82) 0%, rgba(6, 49, 78, 0.37) 100%);
  --ep-widget-bg: rgba(0, 39, 64, 0.7);

  --ep-mask-color: rgba(0, 0, 0, 0.8);
  --ep-mask-color-extra-light: rgba(0, 0, 0, 0.3);

  --ep-color-primary: rgba(0, 196, 255, 1);
  --ep-color-primary-light-3: #66b1ff;
  --ep-color-primary-light-5: #85c1ff;
  --ep-color-primary-light-7: #a6d1ff;
  --ep-color-primary-light-8: #b3d8ff;
  --ep-color-primary-light-9: #c6e2ff;
  --ep-color-primary-dark-2: #337ecc;

  --ep-color-success: #67c23a;
  --ep-color-warning: #e6a23c;
  --ep-color-danger: #f56c6c;
  --ep-color-error: #f56c6c;
  --ep-color-info: #42b8dd;

  --ep-slider-runway-bg-color: #274c71;
  --dialog-bg: rgba(1, 40, 64, 0.9);
}

body.blue {
  background-color: #0a1929;
  color: #ffffff;
}
```

---

## 3. 全局组件覆写（完整拷贝自 `blue.scss` 蓝主题块）

```css
:root.blue .buttonA,
body.blue .buttonA {
  background: var(--ep-botton-bg-color);
  border: 1px solid var(--ep-botton-border-color);
  box-shadow: var(--ep-botton-box-shadow);
  padding: 0;
  width: 96px;
  height: 32px;
}
:root.blue .buttonA:hover,
body.blue .buttonA:hover {
  background: var(--ep-botton-hover-bg-color);
  color: #fff;
}
:root.blue .button-warn,
body.blue .button-warn {
  background: rgba(105, 7, 7, 0.7);
  border: 1px solid rgba(255, 255, 255, 0.6);
  box-shadow: inset 0px 0px 4px rgba(212, 40, 40, 1);
}
:root.blue .button-warn:hover,
body.blue .button-warn:hover {
  background: rgba(136, 11, 11, 0.7);
}

/* 输入框 / 下拉：青色渐变描边 + 深色玻璃底 */
:root.blue .ep-select__wrapper,
:root.blue .ep-input__wrapper,
body.blue .ep-select__wrapper,
body.blue .ep-input__wrapper {
  box-shadow: 0 0 0 0px rgba(69, 227, 247, 0.5) inset;
  border: 1px solid;
  box-sizing: border-box;
  border-image: linear-gradient(180deg, rgba(189, 235, 255, 0.8) 0%, rgba(69, 227, 247, 1) 100%) 1;
  background:
    linear-gradient(180deg, rgba(0, 81, 186, 0.16) 0%, rgba(33, 188, 255, 0.08) 49.3%, rgba(45, 115, 227, 0.16) 100%),
    rgba(0, 0, 0, 0.6);
}

/* 表单内控件：去掉渐变边，改用灰蓝实线 */
:root.blue .form_item.ep-input .ep-input__wrapper,
:root.blue .form_item.ep-input-number .ep-input__wrapper,
:root.blue .form_item.ep-select .ep-select__wrapper,
body.blue .form_item.ep-input .ep-input__wrapper,
body.blue .form_item.ep-input-number .ep-input__wrapper,
body.blue .form_item.ep-select .ep-select__wrapper {
  border: 1px solid rgba(74, 100, 125, 0.6);
  border-image: none;
}

:root.blue .ep-select-dropdown,
body.blue .ep-select-dropdown {
  background-color: rgba(0, 39, 64, 0.7);
}

:root.blue .ep-date-range-picker,
body.blue .ep-date-range-picker {
  background: rgba(0, 39, 64, 0.7);
}

:root.blue .ep-date-editor.ep-date-editor--daterange .ep-range-input,
body.blue .ep-date-editor.ep-date-editor--daterange .ep-range-input {
  background: rgba(0, 39, 64, 0);
  color: rgba(255, 255, 255, 0.9);
}

/* 滚动条 */
:root.blue *,
body.blue * {
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.35) rgba(255, 255, 255, 0.1);
}
:root.blue *::-webkit-scrollbar,
body.blue *::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
:root.blue *::-webkit-scrollbar-track,
body.blue *::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 3px;
}
:root.blue *::-webkit-scrollbar-thumb,
body.blue *::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.3);
  border-radius: 3px;
}
```

### body / autofill（`index.scss`）

```css
body {
  font-family: Inter, system-ui, Avenir, 'Helvetica Neue', Helvetica, 'PingFang SC',
    'Hiragino Sans GB', 'Microsoft YaHei', '微软雅黑', Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  margin: 0;
}

/* 自动填充：用主题底色盖掉浏览器白底 */
.ep-input__wrapper .ep-input__inner:-webkit-autofill {
  -webkit-box-shadow: 0 0 0 1000px var(--ep-bg-color, transparent) inset !important;
  -webkit-text-fill-color: var(--ep-text-color-primary, inherit) !important;
  caret-color: var(--ep-text-color-primary, inherit) !important;
}

/* 登录页：透明底 + 白字 */
.login-overlay .ep-input__inner:-webkit-autofill,
.login-container .ep-input__inner:-webkit-autofill,
.login-box .ep-input__inner:-webkit-autofill {
  -webkit-box-shadow: 0 0 0 1000px transparent inset !important;
  -webkit-text-fill-color: #ffffff !important;
  caret-color: #ffffff !important;
}
```

---

## 4. SCSS Mixins（展开后必须等效）

### 4.1 `cardCommon.scss` — 监控统计卡

```scss
@mixin card-base {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  margin-bottom: 8px;
  color: var(--ep-text-color-primary);
}
@mixin card-header {
  height: 40px;
  background-image: url('/img/card_title_background.png');
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-position: center;
  display: flex;
  align-items: center;
  padding: 0 30px;
}
@mixin card-title {
  color: white;
  font-family: 'MiSans', sans-serif;
  font-size: 18px;
}
@mixin card-body {
  padding: 8px 8px;
  background: var(--ep-card-panel-bg);
  width: 100%;
  height: calc(100% - 40px);
}
@mixin stat-card__unit {
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0px;
  line-height: 22px;
  color: rgba(255, 255, 255, 0.8);
}
```

**DOM 约定（lyChart）：**

```
.stat-card                 /* @include card-base */
├── .stat-card__header     /* @include card-header */
│   └── .stat-card__title  /* @include card-title */
└── .stat-card__body       /* @include card-body */
```

典型卡片外尺寸（现网）：宽约 **444px**；高度因卡而异（如 285 / 350 / 425 / 604）。

### 4.2 `widget.scss`

```scss
@mixin widget-base {
  display: flex;
  flex-direction: column;
  width: 100%;
  margin-bottom: 8px;
  color: var(--ep-text-color-primary);
}
@mixin widget-head {
  padding: 12px 16px 16px;
  background: var(--ep-card-panel-bg);
  border-radius: 0 0 4px 4px;
}
@mixin widget-body-background {
  background: rgba(0, 39, 64, 0.7);
}
```

### 4.3 `table.scss` — `.common-table`

```scss
@mixin common-table {
  background: transparent;
  font-size: 12px;
  font-weight: normal;
  color: rgba(255, 255, 255, 0.9);

  .ep-table__header tr th {
    background: rgba(18, 104, 179, 0.63);
    color: rgba(255, 255, 255, 0.9);
    border-bottom: 0;
    font-weight: bold;
    padding: 6px 6px;
  }
  .ep-table__body tr td {
    border-bottom: 0;
    color: rgba(255, 255, 255, 0.8);
    padding: 4px 6px;
  }
  .ep-table__empty-block {
    background: transparent;
    color: rgba(255, 255, 255, 0.6);
  }
  .ep-table__header .cell,
  .ep-table__body .cell {
    padding: 0;
  }
}
```

用于：航线列表、POI、区域等（`class="common-table"` + `@include`）。

---

## 5. App Shell（完整布局 CSS，来自 `App.vue`）

### DOM

```
#app
├── LogIn (.login-overlay z-index:200)
├── .scene-layout → CloudScene
└── .ui-overlay[.ui-overlay-form]
    ├── .ui-header → BaseHeader
    ├── .ui-main
    │   └── el-row.content-row
    │       ├── .submenu-panel
    │       ├── .left-panel
    │       ├── .center-panel   ← 穿透到场景
    │       └── .right-panel
    └── .ui-bottom
```

### CSS（必须原样）

```css
:root {
  --ep-menu-item-height: 60px;
}

#app {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  user-select: none;
}

.scene-layout {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  /* 场景层；背景图可与 overlay 相同资源 */
}

.ui-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  display: flex;
  flex-direction: column;
  pointer-events: none; /* 关键：点击穿透到三维场景 */
  background-image: url('/img/app_background.png');
  background-size: 100% 100%;
  background-repeat: no-repeat;
}

/* 全幅表单页模式（计划/任务/设备/事件/巡检/远控等） */
.ui-overlay-form {
  background-image: url('/img/singlePageBackgroud.png');
}

.ui-main {
  flex: 1;
  overflow: hidden;
  min-height: 0;
  padding: 0 10px;
  pointer-events: none;
}

.content-row {
  height: 100%;
  margin: 0 !important;
  pointer-events: none;
  align-items: stretch;
}

.submenu-panel {
  height: 100%;
  padding-top: 22px;
  pointer-events: auto;
  display: flex;
  flex-direction: column;
}

.left-panel {
  height: 100%;
  overflow: hidden;
  pointer-events: auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding-top: 22px;
}
.left-panel > * {
  flex: 1;
  min-height: 0;
  overflow: hidden;
}

.center-panel {
  position: relative;
  height: 100%;
  pointer-events: none; /* 空白穿透操作三维 */
}

.right-panel {
  height: 100%;
  overflow: hidden;
  pointer-events: auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
```

**栅格数值**（`menuLayout.ts`，不可凭感觉改）：

| 菜单 | L | C | R | 场景 |
|------|---|---|---|------|
| 飞行监控 | 6 | 12 | 6 | 显 |
| 航线管理 | 6 | 18 | 0 | 显 |
| 航线编辑-* | 6 | 12 | 6 | 显 |
| 数据管理/应急 | 6 | 18 | 0 | 显 |
| 计划/任务/事件/设备 | 0 | 24 | 0 | 隐 |
| 无人机控制 | 0 | 24 | 0 | 内嵌 |
| 空域（展开 submenu） | left6 + submenu2 + center10 + right… | | | 显 |

---

## 6. 顶栏 `BaseHeader`（精确样式）

```css
.header-container {
  background-image: url('/img/head_background1.png');
  background-size: 100% auto;
  background-position: 0 0;
  background-repeat: no-repeat;
}
.base-header {
  height: var(--ep-menu-item-height); /* 60px */
  display: flex;
  align-items: center;
  border-bottom: 0;
}
.header-title {
  position: absolute;
  width: 611px;
  height: 78px;
  background-image: url('/img/sys_title_bg.png');
  background-size: 100% 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  /* 内嵌标题图：/img/sys_title_text_sjywtf.png */
}
.header-menu {
  font-family: '庞门正道标题体', sans-serif;
  font-size: 16px;
  line-height: 16.96px;
  margin-top: 20px;
  z-index: 1;
}
.menu_right {
  padding: 0 20px;
  height: 32px;
  color: var(--ep-text-color-primary);
  background-image: url('/img/menu_right.png');
  background-size: 100% 100%;
  transition: color 0.3s;
}
.menu_right.active {
  background-image: url('/img/menu_right_active.png');
}
.menu_left {
  padding: 0 20px;
  height: 32px;
  background-image: url('/img/menu_left.png');
  background-size: 100% 100%;
}
.menu_left.active {
  background-image: url('/img/menu_left_active.png');
}
.header-tools {
  position: absolute;
  right: 10px;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--ep-text-color-primary);
}
.weather-icon { width: 24px; height: 24px; object-fit: contain; }
.separator {
  width: 1px;
  height: 24px;
  background: var(--ep-text-color-hover);
  opacity: 0.6;
}
.datetime-info { gap: 12px; font-size: 14px; font-variant-numeric: tabular-nums; }
```

左侧菜单占位：`.menu-space { width: 500px; }`（避开标题区）。

---

## 7. 登录页 `LogIn`（精确样式）

```css
.login-overlay {
  position: fixed;
  inset: 0;
  z-index: 200;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  background-image: url('/img/login_background.jpg');
  background-size: 100% 100%;
}
.login-name {
  width: 590px;
  height: 84px;
  margin-bottom: 70px;
  background-image: url('/img/login_name.png');
  background-size: 100% 100%;
}
.login-container {
  width: 786px;
  height: 512px;
  padding: 20px;
  background-image: url('/img/login_background2.png');
  background-size: 100% 100%;
}
.login-box {
  padding: 100px 40px 40px 40px;
  color: white;
}
.login-form .ep-form-item { margin-bottom: 20px; }
.login-button {
  width: 400px;
  height: 50px;
  margin-top: 10px;
  border-radius: 50px;
  background: linear-gradient(180deg, rgba(41, 128, 227, 1) 0%, rgba(12, 74, 145, 1) 100%);
  box-shadow: 3px 7px 19px rgba(0, 65, 168, 0.31);
  border: none;
  color: #fff;
}
.login-button span {
  font-size: 22px;
  font-weight: 500;
  letter-spacing: 4px;
  line-height: 31.86px;
}
```

---

## 8. 二级菜单 `Submenu`（精确样式）

```css
.submenu {
  z-index: 2;
  padding: 12px 0 12px 4px;
  position: relative;
}
.submenu__bg {
  position: absolute;
  background-image: url('/img/submenu_bg.png');
  background-size: auto 100%;
  height: 100%;
}
.submenu__body { margin-left: 15px; }
.submenu__list { display: flex; flex-direction: column; gap: 15px; }
.submenu__label {
  height: 40px;
  width: 80px;
  padding: 8px 10px;
  font-size: 16px;
  font-family: '庞门正道标题体', sans-serif;
  font-weight: 500;
  color: rgba(230, 248, 255, 0.95);
  background-image: url('/img/submenu_text_bg.png');
  background-size: 100% 100%;
}
.submenu__btn--active .submenu__label {
  background-image: url('/img/submenu_text_bg_selected.png');
}
.submenu__icon-box { width: 40px; height: 40px; }
.submenu__icon-box img { width: 26px; height: 26px; }
.toggle-container { height: 70px; }
```

展开/收起图标：`submunu-to-collapse.png` / `submunu-to-expand.png`（源码文件名如此拼写）。

---

## 9. 场景旁挂列表 `.panel`（空域等）

```css
.panel {
  background: var(--ep-widget-bg); /* rgba(0,39,64,0.7) */
  padding: 10px;
  height: 100%;
  overflow: hidden;
  pointer-events: auto;
  display: flex;
  flex-direction: column;
}
.toolbar { display: flex; gap: 4px; margin-bottom: 10px; }
.filter { display: flex; gap: 8px; margin-bottom: 10px; }
.airspace-card {
  border: 1px solid rgba(7, 172, 232, 0.6);
  box-shadow: inset 0 0 2px rgba(3, 196, 255, 1);
  background: rgba(0, 38, 64, 0.7);
}
.button1 { width: 96px; height: 32px; } /* 配合 .buttonA */
.button2 { width: 60px; height: 28px; }
```

---

## 10. 全幅业务页模板

### 10.A 简单 Card 列表（计划 / 设备）

```css
.flight-plan-list-card /* 或 .device-list-card */ {
  height: 100%;
  display: flex;
  flex-direction: column;
  margin-top: 20px;
  pointer-events: auto;
  background-image: url('/img/singlePageBackgroud.png');
  background-size: 100% 100%;
}
.card-title {
  font-size: 16px;
  font-weight: 600;
  gap: 8px;
}
.search-bar { margin-bottom: 20px; }
```

### 10.B 玻璃 Card（事件列表增强）

```css
.event-list-card {
  margin-top: 20px;
  background-image: url('/img/singlePageBackgroud.png');
  background-size: 100% 100%;
  border: 1px solid rgba(82, 168, 255, 0.2);
  background-color: rgba(4, 22, 48, 0.72);
  backdrop-filter: blur(10px);
}
.event-list-card :deep(.ep-card__body) {
  flex: 1;
  padding: 18px 18px 14px;
  min-height: 0;
}
```

### 10.C 任务页定制皮肤（`FlightTaskList` — 必须保留变量）

```css
.flight-task-page {
  --task-panel-bg: rgba(5, 31, 57, 0.82);
  --task-panel-border: rgba(24, 145, 218, 0.75);
  --task-blue: #16bfff;
  --task-text: rgba(230, 246, 255, 0.95);
  --task-muted: rgba(187, 219, 239, 0.72);
  --task-line: rgba(42, 151, 217, 0.28);

  height: calc(100% - 22px);
  margin-top: 22px;
  padding: 16px;
  gap: 16px;
  display: flex;
  flex-direction: column;
  background-image: url('/img/singlePageBackgroud.png');
  background-size: 100% 100%;
  border: 1px solid rgba(35, 148, 218, 0.65);
  box-shadow: inset 0 0 28px rgba(20, 134, 202, 0.18);
}
.metric-card {
  width: 270px;
  height: 132px;
  border-radius: 4px;
  background: rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(0, 194, 255, 0.2);
}
.metric-title {
  height: 34px;
  padding: 0 16px;
  font-size: 18px;
  color: #fff;
  background: linear-gradient(90deg, rgba(0, 194, 255, 0.15), transparent);
}
.metric-content-value {
  width: 188px;
  height: 64px;
  background: rgba(89, 217, 195, 0.06);
  font-size: 28px;
}
.status-tabs button {
  width: 88px;
  height: 28px;
  background: rgba(5, 33, 64, 0.82);
  border: 1px solid rgba(14, 76, 138, 1);
  backdrop-filter: blur(20px);
}
.status-tabs button.active {
  background: rgba(10, 55, 87, 1);
  border-color: rgba(64, 166, 255, 1);
}
.task-table .ep-table__header th {
  height: 36px;
  background: rgba(22, 90, 154, 0.82);
  color: #e8f7ff;
  font-size: 12px;
  font-weight: 700;
}
.task-table .ep-table__body td {
  height: 36px;
  border-bottom: 1px solid var(--task-line);
  color: rgba(226, 241, 249, 0.9);
}
.primary-button {
  height: 28px;
  --ep-button-bg-color: rgba(21, 126, 195, 0.92);
  --ep-button-border-color: #33bdf8;
}
```

---

## 11. 监控卡细节与切换条

### 图表切换条（`DataStatistics` / `AIWarnFind`）

```css
.chart-bg {
  width: 444px;
  height: 50px;
  background-image: url('/img/switchBar-bg.png');
  background-size: 100% 100%;
  padding: 0 12px;
  display: flex;
  align-items: center;
}
.switch-button {
  width: 200px;
  height: 40px;
  background-image: url('/img/unselectButton-bg.png');
  background-size: 100% 100%;
  font-size: 20px;
  font-weight: 700;
  color: white;
}
.switch-button.active {
  background-image: url('/img/selectButton-bg.png');
}
```

### 过滤 Tab（统计卡内）

```css
/* FlightDetectionStatistics */
.filter-tab {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.6);
  padding: 4px 10px;
  border-radius: 4px;
}
.filter-tab.active {
  color: #fff;
  background: rgba(77, 184, 255, 0.5);
}

/* FlightTaskStatistics active */
.filter-tab.active-gradient {
  border-radius: 6px;
  background: linear-gradient(
    179.41deg,
    rgba(54, 156, 229, 0.7) 15.52%,
    rgba(35, 133, 183, 0.9) 56.94%,
    rgba(25, 116, 204, 0.8) 100%
  );
}
```

### KPI 渐变字

```css
.metric-gradient-text {
  background: linear-gradient(to bottom, #ffffff, rgba(92, 187, 255, 1));
  -webkit-background-clip: text;
  color: transparent;
}
```

### 告警事件卡

```css
.event-card {
  border-radius: 6px;
  padding: 12px 14px 12px 18px;
  background-image: url('/img/stat_bg_1.png');
  background-size: 100% 100%;
}
.event-card:hover {
  border: 1px solid rgba(65, 123, 214, 1);
}
.event-card__accent {
  width: 3px;
  background: rgba(77, 184, 255, 0.5);
}
/* 状态色 */
.status-unprocessed { color: rgba(255, 165, 0, 0.9); }
.status-cancelled { color: rgba(107, 114, 128, 0.9); }
.status-processed { color: rgba(34, 197, 94, 0.9); }
```

---

## 12. 远控页 `UavControlPage` + `UavControl`

```css
.uav-control-page {
  margin-top: 20px;
  padding-bottom: 10px;
  width: 100%;
  height: 100%;
  background-image: url('/img/singlePageBackgroud.png');
  background-size: 100% 100%;
}
.main_body {
  padding: 10px;
  background: linear-gradient(180deg, rgba(6, 49, 78, 0.37) 0%, rgba(2, 32, 51, 0.78) 100%);
}
.main_body_head {
  padding: 10px;
  color: #fff;
  font-size: 14px;
  line-height: 20.27px;
}
.main_body_content {
  display: flex;
  gap: 20px;
}
.exit_button {
  width: 78px;
  height: 32px;
  padding: 8px 10px;
  border-radius: 4px;
  background: rgba(0, 38, 64, 0.7);
  border: 1px solid rgba(0, 196, 255, 0.6);
  box-shadow: inset 0 0 4px rgba(40, 143, 212, 1);
}

.uav-video-header {
  height: 32px;
  background: rgba(0, 0, 0, 0.6);
  font-size: 12px;
  color: #fff;
}
.uav-video-wrapper {
  background: #000;
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.6);
}
.video-tool-button {
  width: 60px;
  height: 32px;
  border-radius: 6px;
  background: rgba(0, 0, 0, 0.6);
}
.video-tool-button.active {
  border: 1px solid rgba(7, 232, 210, 0.8);
  background: rgba(0, 117, 135, 0.76);
}
.panel-section {
  background: rgba(10, 20, 40, 0.9);
  border-radius: 8px;
  padding: 10px 12px;
  border: 1px solid rgba(0, 180, 255, 0.3);
  box-shadow: 0 0 10px rgba(0, 180, 255, 0.1);
}
.section-title {
  font-size: 14px;
  font-weight: 600;
}
/* AI 强调色 */
.ai-accent-teal { color: #07e8d2; }
.ai-accent-cyan { color: rgba(0, 180, 255, 1); }
```

---

## 13. Z-Index 栈

| 层 | z-index |
|----|---------|
| 场景 / UI overlay | 1 |
| Submenu | 2 |
| Header tools | 2 |
| 登录 | 200 |
| 弹层 / Copilot / 图表 popup | 9999 |

---

## 14. Asset Manifest（复现必拷贝）

从 `unified-flight-web/public/` 复制到生成工程的同名路径：

### 壳层 / 登录 / 顶栏

| 路径 | 用途 |
|------|------|
| `/img/app_background.png` | 场景态 overlay |
| `/img/singlePageBackgroud.png` | 表单/全幅页（注意拼写 Backgroud） |
| `/img/head_background1.png` | 顶栏底 |
| `/img/sys_title_bg.png` | 标题底板 611×78 |
| `/img/sys_title_text_sjywtf.png` | 标题字图 |
| `/img/menu_right.png` / `menu_right_active.png` | 菜单项 |
| `/img/menu_left.png` / `menu_left_active.png` | 菜单项 |
| `/img/exit.svg` / `/img/back.svg` / `/img/save.svg` | 工具图标 |
| `/img/login_background.jpg` | 登录全屏底 |
| `/img/login_background2.png` | 登录框 786×512 |
| `/img/login_name.png` | 登录标题 590×84 |

### 统计卡 / 切换

| 路径 | 用途 |
|------|------|
| `/img/card_title_background.png` | 卡头 40px |
| `/img/switchBar-bg.png` | 切换条底 |
| `/img/unselectButton-bg.png` / `selectButton-bg.png` | 切换按钮 |
| `/img/stat_background2.png` / `stat_bg_1.png` | 统计装饰 |
| `/img/stat_icon1.png` 等 | 指标图标 |

### 二级菜单

| 路径 | 用途 |
|------|------|
| `/img/submenu_bg.png` | 侧栏底 |
| `/img/submenu_text_bg.png` / `submenu_text_bg_selected.png` | 文字 pill |
| `/img/submenu_icon_bg.png` / `submenu_icon_bg_selected.png` | 图标底 |
| `/img/submunu-to-collapse.png` / `submunu-to-expand.png` | 折叠 |

### 字体

| 路径 | 用途 |
|------|------|
| `/font/PangMenZhengDaoBiaoTiTiMianFeiBan-2.ttf` | 菜单/二级标题 |

其余业务 SVG（航线、云台、AI 等）见 `public/img/*.svg`，按页面引用拷贝。

---

## 15. 页面类型 → 模板映射（生成路由）

| 页面类型 | 使用模板章节 | Spec |
|----------|--------------|------|
| 登录 | §7 | auth |
| 飞行监控 | §5 + §4.1 + §11 | flight-monitor |
| 全幅简单列表 | §10.A | flight-plan / device |
| 任务工作台 | §10.C | flight-task |
| 事件玻璃列表 | §10.B | event |
| 场景旁挂列表 | §5 + §9 | airspace / wayline / poi / emergency |
| 航线编辑 | §5（6/12/6）+ 卡/panel | wayline |
| 远控 | §12 | uav-control |
| 巡检 | §10.A + Submenu §8 | patrol |

行为与验收仍以 `specs/<domain>/spec.md` 为准；**视觉只认本章精确 CSS**。

---

## 16. 交付自检 Checklist（像素级）

- [ ] `html/body` 含 `blue`；EP namespace=`ep`
- [ ] 已注入 §2 全部 CSS 变量
- [ ] 顶栏高度 60px；标题区 611×78；菜单字「庞门正道标题体」16px
- [ ] 统计卡：卡头图 + 高 40px + MiSans 18px + `--ep-card-panel-bg` 体
- [ ] 输入框：渐变 `border-image` 或 `.form_item` 实线灰蓝边
- [ ] 工具按钮：`.buttonA` 96×32 青描边内发光（除非任务页自有 primary-button）
- [ ] 全幅页：`singlePageBackgroud.png`；场景态：`app_background.png`
- [ ] overlay `pointer-events: none`；左右面板 `auto`；中栏穿透
- [ ] 未引入新主色（禁止替换 `#07e8d2` / `rgba(0,196,255,*)` 体系）
- [ ] Asset Manifest 资源齐全，无「纯色块代替切图」

---

## 17. 与源码同步维护

| 源文件 | 本文件章节 |
|--------|------------|
| `src/styles/element/blue.scss` | §2 §3 |
| `src/styles/index.scss` | §3 autofill / body font |
| `src/styles/cardCommon.scss` | §4.1 |
| `src/styles/widget.scss` | §4.2 |
| `src/styles/table.scss` | §4.3 |
| `src/App.vue` | §5 |
| `BaseHeader.vue` | §6 |
| `LogIn.vue` | §7 |
| `Submenu.vue` | §8 |
| `FlightTaskList.vue` 等 | §10–§12 |

**维护规则**：改现网样式后，必须回写本文件对应精确 CSS；禁止只改原则段落。重大视觉变更走 `changes/<name>/` 并升版本号。

---

## 18. Out of Scope

- 重新品牌化 / 换皮肤（须单独立项并全量替换 Asset + 变量）
- 云渲染/UE 内画面
- light/dark 主题的完整变量表（非默认；需要时从源码另抽）
