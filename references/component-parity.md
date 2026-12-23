# Component parity inventory — 57 types / 8 families

This is a **functional coverage checklist**, not a visual specification or copy deck. It defines *what* a complete ComiCafe-style manual has to explain and demonstrate. A new website built with this skill must use its own design direction, examples, screenshots, wording and API drafts from the user's evidence. The inventory names are generic UI vocabulary; do not copy MyKSM's private visual layer, previews, assets or exact documentation text.

Use the target list in the user's request. If they ask for the same full scope as the agreed manual, use the 57 rows below. Record one status per row: `complete (demo + evidence)` · `own build ready` · `public starter Empty slot` · `private/not public`. A complete claim requires every row in scope to have a real page and test evidence; a directory of empty slots is structural coverage only.

## Minimum page + proof for every component

- [ ] Large title with Chinese/explanatory name when the language calls for it; short purpose statement; badges/meta and honest scope label.
- [ ] Interactive preview with **Preview / Code** tabs and a working keyboard path; demonstrate the meaningful variants and states below.
- [ ] Usage guidance, accessibility notes grounded in real semantics, an API *draft* (clearly a proposal), related components and previous/next navigation.
- [ ] Light/dark and Chinese/English behaviour if those switches are in scope; no clipped text, horizontal overflow or console errors at 1440 and 390.
- [ ] The component's page design, sample copy, colours, type and illustrations belong to the new site's own design language.

## Inventory

### 01 / Layout — 3

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Divider | 分隔线 | horizontal/vertical; plain, labelled and strong/dashed intent; semantic separator orientation. |
| Resizable | 可调面板 | two or more regions; drag handle plus keyboard adjustment; min/max extents and reset. |
| Scaffold | 页面骨架 | header, content, optional sidebar/footer; collapsed state; landmark semantics. |

### 02 / Form — 18

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Autocomplete | 自动补全 | type-to-filter, highlighted option, keyboard select, empty result and selection feedback. |
| Button | 按钮 | primary/secondary/outline/ghost/danger, icon and size variants; hover/focus/pressed/loading/disabled. |
| Checkbox | 复选框 | checked/unchecked/indeterminate, group select-all, disabled and error. |
| Date Field | 日期输入 | date dialogue, selected/typed value, month navigation, invalid value. |
| Date Time Picker | 日期时间选择器 | date + time in one panel; selecting each updates a complete value; confirm/cancel and timezone note. |
| Label | 标签 | required/optional labels, hint, associated control, error and disabled states. |
| Multi Select | 多选菜单 | multi-check menu, selected chips or count collapse, search and max selections. |
| OTP Field | 验证码输入 | per-digit boxes, auto-advance, backspace/paste, completion and error/resend. |
| Picker | 滚轮选择器 | ordered options, centred selection, boundaries, mouse + keyboard selection. |
| Radio | 单选 | mutually exclusive choice, selected/disabled/error states, keyboard arrows within group. |
| Select Group | 选择组 | labelled fieldset; single or multiple modes; group selection state. |
| Select | 下拉选择 | trigger shows value; list opens/closes; search if useful; keyboard arrows/Enter/Escape and clear. |
| Slider | 滑杆 | continuous/step values with visible value and unit; drag plus keyboard; disabled. |
| Switch | 开关 | binary setting, on/off, loading/disabled, `role="switch"` semantics; immediate feedback. |
| Text Field | 文本输入 | placeholder/hint, leading or trailing icon, count/error/disabled; accessible labelling. |
| Text Form Field | 表单文本输入 | validation lifecycle, error copy, submit handling and success state. |
| Time Field | 时间输入 | 12h/24h display, time picker trigger, explicit value and error. |
| Time Picker | 时间选择器 | hour/minute columns or wheel, selected value, confirmation and valid ranges. |

### 03 / Data Presentation — 8

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Accordion | 折叠面板 | single/multiple expansion, open/closed indicators and `aria-expanded`. |
| Avatar | 头像 | image, initials fallback, group stack and status dot; loading/failed image. |
| Badge | 徽标 | numeric/dot/text/icon badges, maximum overflow, unread state and hidden state. |
| Calendar | 日历 | month navigation, selected/today/disabled dates, keyboard reachable cells and full date labels. |
| Card | 卡片 | whole-card action, cover + title + metadata, nested action that does not trigger the card. |
| Item Group | 列表项组 | grouped rows with dividers, optional group title, hover/selected states. |
| Item | 列表项 | title/subtitle/prefix/suffix; single-line and two-line; static versus pressable. |
| Line Calendar | 横向日历 | horizontal date strip, selected/today state, arrows or swipe and accessible date names. |

### 04 / Tile — 4

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Select Menu Tile | 选择菜单块 | current value on a tile, menu opens in place, selection updates value and returns focus. |
| Select Tile Group | 选择块组 | single/multi selectable tiles with check indicator; group semantics. |
| Tile Group | 磁贴组 | responsive tile layout, optional heading, disabled/selected states. |
| Tile | 磁贴 | title/subtitle/icon, whole-surface hit area, press/selected and disabled. |

### 05 / Navigation — 6

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Bottom Navigation Bar | 底部导航栏 | 3–5 destinations, active item, badges, 44dp hit areas and `aria-current`. |
| Breadcrumb | 面包屑 | trail with links, current page, overflow/collapse of middle items and landmark label. |
| Header | 页头 | back/leading action, title/subtitle, trailing actions, compact/large state. |
| Pagination | 分页 | current page, previous/next with boundaries, ellipsis and page change. |
| Sidebar | 侧栏 | grouped destinations, active item, collapsed/expanded and drawer state. |
| Tabs | 标签页 | tablist/tab/tabpanel, click + arrow/Home/End, disabled tabs and panel content change. |

### 06 / Feedback — 4

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Alert | 提示条 | info/success/warning/danger tones, dismissible and optional action; live-region semantics. |
| Circular Progress | 圆形进度 | determinate value, completion, indeterminate case and accessible progressbar values. |
| Determinate Progress | 确定进度 | visible ratio, label/value, update and completion/error state. |
| Progress | 不确定进度 | indeterminate animation, pause/complete state and reduced-motion behaviour. |

### 07 / Overlay — 8

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Context Menu | 右键菜单 | pointer-position menu, keyboard/context-menu-key path, grouped actions and outside/Escape close. |
| Dialog | 对话框 | modal barrier, focus entry/trap/return, safe/danger actions, loading/error. |
| Persistent Sheet | 常驻面板 | non-modal panel floating above content, collapses while the page beneath stays interactive. |
| Popover Menu | 弹出菜单 | anchored menu, arrow key navigation, submenu if needed, outside/Escape close. |
| Popover | 浮层 | rich anchored content, flip/align where needed, click-outside and focus return. |
| Sheet | 底部面板 | modal edge sheet, backdrop, drag or close button, internal scrolling and confirm. |
| Toast | 提示 | transient message, tone/action, polite live region, auto-dismiss with hover/focus pause. |
| Tooltip | 工具提示 | hover, focus and long-press/touch access; described-by relationship; no interactive content. |

### 08 / Foundation — 6

| Component | 中文 | Required functional coverage |
| --- | --- | --- |
| Collapsible | 可折叠容器 | controlled open/close transition, reduced-motion path; no built-in button semantics. |
| Focused Outline | 焦点轮廓 | focus-visible ring outside layout, contrasts ≥3:1, keyboard and programmatic focus evidence. |
| Overlay | 浮层容器 | overlays a child without shifting layout; positioning options and clipping/overflow handling. |
| Point Portal | 点锚浮层 | anchors content to a real local coordinate; edge clamping/flip and focus return. |
| Portal | 传送门 | anchors to a target edge; top/right/bottom/left states, visibility and focus order. |
| Tappable | 可点击层 | pointer + keyboard activation, pressed/bounce animation, disabled state and accessible name. |

## Independence acceptance checks

- [ ] **Name-swap test:** if the product name were replaced, the page would no longer read as a copy of the MyKSM manual — tokens, shapes, typography, motion and samples are the user's own direction.
- [ ] **No borrowed face:** do not reuse MyKSM's khaki theme, brand mark, layout, preview canvases or copy unless the user explicitly chose that visual theme.
- [ ] **Own examples:** every demo uses the user's content/semantics or clearly original sample content; no private screenshots or private starter code are copied.
- [ ] **Behaviour, not pixels:** the components may look entirely different but satisfy the coverage rows above, with working states and accessible interactions.
- [ ] **Typography record:** for every role state the source typeface evidence, chosen family and weight, file/CDN source, licence, whether it is exact or a substitute, and the verification evidence.

This inventory is a checklist for an original design-system site. It is not a license to republish the private MyKSM manual.
