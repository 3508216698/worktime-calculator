# 设计规范 · 自定义日期/时间选择控件 + 动效增强系统
**项目**：挂工时 · 截止时间计算器（SOFT GLOWWORK V3）
**角色**：视觉设计架构师 · Phase 1
**目标文件**：`D:/.WorkBuddy/2026-12-26-22-55-08/worktime-calculator/index.html`
**下游**：Phase 2 可用性规范（ux-ui-designer）→ Phase 3 工程实现（frontend-engineer）

---

## 0. 全局总纲（先读）

### 0.1 工程架构约定（硬性）

1. **隐藏原生 input 为唯一数据源**。`#date`、`#time` 保留为 `<input type="date">` / `<input type="time">`，加 `class="nx-hidden-input"`：`position:absolute; width:1px; height:1px; opacity:0; pointer-events:none;`（不得 `display:none`、不得移出 DOM——破坏契约与可访问性）。自定义控件是纯表现层：读它的 `value`，写回 `value` 后手动 `dispatchEvent(new Event('input', {bubbles:true}))` 走现有 `onFieldInput()` 管线（150ms debounce → preview → 落定庆祝）。**不触碰 compute() / localStorage key / 任何既有 id**。
2. **键盘可达**：隐藏 input 仍可 Tab 聚焦；聚焦时在自定义控件上显示「合成焦点态」（同款 inset box-shadow），picker 可用方向键操作（见 A/B 各节），Enter 确认、Escape 关闭。当隐藏 input 获得焦点时自动打开对应 picker。
3. **现有动效全数保留**：入场编排、极光 blob、网格呼吸、扫描光束、秒针、里程表逐位滚动、跑马灯、涟漪、彗星+冲击环、warn/danger 徽章闪 2 次、抽屉 grid-rows、countPulse——本规范只做「加法」。
4. **「同一时刻只有一层抢戏」仲裁表**（新增动效全部受它约束）：

| 层级 | 动效 | 优先级 |
|---|---|---|
| P0 | 里程表滚动 / 冲击环+彗星（庆祝） | 独占，触发时其余环境层降透明度 |
| P1 | picker 弹出/翻页/拨盘拖动 | picker 打开期间暂停 `gridBreath` 与扫描光束（给 picker 容器加 `body.nx-picker-open` 控制） |
| P2 | hover/指针跟随微交互 | 永远可运行，幅度 ≤ 4px |
| P3 | 环境层（blob/粒子刻度/色彩流动） | 与 P0 冲突时 CSS 侧自动让位（P0 元素 z-index 更高 + env 层 `opacity:.6` 瞬时过渡） |

5. **性能红线**：所有新增动效只允许动 `transform` / `opacity` / `filter:blur()`；禁止触发布局的属性（left/top/width/height）参与动画（时间轴 seg 的 left/width 过渡为既有实现，保持不动）。新增 JS 动效统一用 WAAPI（`element.animate`）或 `requestAnimationFrame`，与现有里程表写法一致。常驻动画总数控制：新增环境层最多 **2 个** 常驻 keyframes（见 D6）。

### 0.2 新增 CSS 变量（追加进 `:root`，不引入新色系）

```css
/* 全部由现有色板推导：primary 电光紫、accent-2 冷紫蓝、surface 系 */
--picker-bg:rgba(255,255,255,.92);          /* 弹层底：玻璃拟态，与 c-face 同语言 */
--picker-border:rgba(108,92,231,.35);
--picker-shadow:0 24px 60px rgba(36,31,56,.16),0 0 0 1px rgba(108,92,231,.08);
--picker-dim:rgba(108,92,231,.12);          /* hover/隔行底 */
--picker-dim-2:rgba(108,92,231,.22);        /* 选中前摇底 */
--picker-sel:#2f2766;                       /* 选中态深紫底（btn-primary 同款）：白字 ≈11:1，AA 稳过 */
--ease-pop:cubic-bezier(.34,1.56,.64,1);    /* 弹簧弹出（复用 --ease-spring 亦可） */
--ease-blade:cubic-bezier(.65,0,.35,1);     /* 日历翻页（先急后缓收势） */
```

对比度核验（V2 修订，经 ux-designer Phase 2 复算）：弹层内正文一律 `--text-1`(#241f38) on 白底 ≈ 14.5:1；次级 `--text-2`(#5f5978) ≈ 6.2:1；弱化 `--text-3`(#7d7699) ≈ 4.6:1（仅用于 ≥12px 或装饰）。**选中态/弹层内主按钮一律白字 on `--picker-sel` #2f2766（≈11:1）**——不得用白字直接压 `--primary`#6c5ce7（实算 ≈4.2:1，14px 未达 AA，V1 此处有误）。`--primary` 只做描边、发光、hover 覆盖层（btn-primary 的 ::before 扫入模式）。**禁止**在 `--accent-2`#a29bfe 上放白字（仅 2.3:1）——accent-2 只做描边/指针/次选中。

---

## A. 自定义日期选择控件规范

### A1. 形态决策

**主推荐：切角日历 Popover（月历网格）**。理由：本工具「工时计算」场景需要跨月/跨年跳转与整月概览（用户常算「周五开始挂 8h」看跨没跨周末），滚轮对跨月定位效率低；且左舞台已有圆形时钟盘承载「时间」隐喻，日期用「网格/坐标」语言正好形成方圆互补。

**备选（移动端形态，见 A5）**：底部动作面板内嵌同一张月历，非滚轮——保持双端视觉语言统一。

### A2. 触发器（替换原生外观的「假输入」）

控制台 `.field` 内、隐藏 input 之上叠加一个触发按钮 `nx-date-trigger`：

- **形态**：继承现有 field 尺寸（高 52px、直角、`border-bottom:1px solid var(--surface-line)`、背景 `--surface-2`），内部布局 `display:flex; justify-content:space-between; align-items:center; padding:0 12px;`。
- **左侧文本**：`font-family:var(--font-mono); font-size:22px; font-weight:600; tabular-nums;` 显示 `2026-01-08` 格式。三个数字段（年/月/日）用 `border-right:1px dashed rgba(108,92,231,.25)` 分隔——与里程表「格间发丝线」呼应。空值显示 `----` 占位（`--text-3` 色）。
- **右侧图标**：14×14 日历 SVG，`--text-3` 色，hover 变 `--primary`。
- **交互态**：
  - hover：底部 2px 紫线 `scaleX(0→1)`（复用现有 `.field::after` 机制，transform-origin:center）；
  - 聚焦/打开：`box-shadow:inset 0 0 0 2px var(--primary)`（F3 切角内焦点规范）+ 触发器右上方出现一枚 6px 紫色呼吸点（`animation:glowBreath 2s` 复用）表示「弹层已锚定」；
  - 打开期间触发器背景 `--picker-dim`。
- **点击行为**：打开 popover（见 A3）。文本段整体是按钮，不做三段独立点击（降低实现复杂度，月历一次点选效率已高于分段编辑）。

### A3. Popover 弹层视觉

- **挂载与定位（V2 修订，P0 硬伤修复）**：弹层 DOM **挂在 `<body>` 下**，用 `position:fixed` 定位——打开时以触发器 `getBoundingClientRect()` 计算坐标（默认 `top = rect.bottom + 10px; left = rect.left`，右侧溢出视口则改对齐 `right = viewportW - rect.right`）。**不得用 `position:absolute` 挂在 `.field`/`.console` 内部**：`.console` 有 `clip-path`（32px 切角），绝对定位弹层下半截会被裁切。视觉样式（切角/玻璃底/阴影/z-index）不受挂载载体影响。滚动/resize 时不跟随（弹层为瞬时模态，外点即关）。
- **尺寸**：宽 **300px**；高约 344px（头 48 + 网格 7×40 + 尾部今日行 44）。z-index **55**（低于 toast 60 / modal 70）。
- **外观**：`background:var(--picker-bg); backdrop-filter:blur(10px); border:1px solid var(--picker-border); box-shadow:var(--picker-shadow);` **直角，不圆角**——保留切角/直角硬朗语言。左上角做一个 **20px 切角**（`clip-path:polygon(20px 0,100% 0,100% 100%,0 100%,0 20px)`），呼应控制台 32px 切角但按比例缩小，形成「父子容器」暗示。
- **内边距结构**：
  - **标题行（24px，V2 补齐桌面标题）**：`选择开始日期`，Noto Sans SC 700 11px `--text-2`，`letter-spacing:.06em`，与移动端面板标题统一。
  - 头部行（48px）：`‹` 上一月 | `YYYY年MM月`（mono 13px 600，text-1）| `›` 下一月，外加一个「今天」文字钮（mono 11px，primary，右对齐）。翻月按钮 40×40 命中区，直角，hover 背景 `--picker-dim`。
  - 星期头：一行 7 列，mono 10px，`letter-spacing:.1em`，`--text-3`，内容 `一二三四五六日`（周一开头）。
  - 日期网格：`grid-template-columns:repeat(7,1fr)`，单元格 40×36，mono 14px 500。
- **单元格状态**：
  - 平日：`--text-1`；周末（六/日列）：`--text-2` 且底色 `rgba(162,155,254,.06)` 整列淡染；
  - 非当月日期：`--text-3` + opacity .45，可选（工具允许任意日期，无禁用态）；
  - hover：背景 `--picker-dim`，数字下出现 2px 紫短线（`scaleX` 120ms）；
  - 今日：数字外加 `border:1px solid var(--primary)` 方框（呼应 L 角标语言），不填充；
  - **选中**：方格背景 `--picker-sel`（#2f2766，AA 修正），白字 600 字重，外发光 `box-shadow:0 0 14px var(--primary-dim)`；
  - 已在输入值中的日期同样标为选中。
- **遮罩策略**：桌面**不用遮罩**（popover 轻量，靠外点/Escape 关闭）；仅加 `body.nx-picker-open .nx-env{opacity:.85}` 微降环境层，让弹层有「浮起」感。
- **关闭**：外点（document click 判断 target 不在 popover/触发器内）、Escape（焦点还原触发器）、选中日期、Tab 移出。这些交互细节 Phase 2 定稿，视觉侧要求：关闭动画与打开镜像（见 A4）。

### A4. 动效

| 时机 | 规格 |
|---|---|
| 弹出 | 整层 WAAPI：`opacity:0→1; transform:translateY(-6px) scale(.97)→none`，260ms `--ease-pop`（弹簧），transform-origin:`top left`。同时在触发器锚点处发射一枚一次性 **锚点涟漪**（12px 紫环 scale 1→2.2，400ms ease-out，纯装饰） |
| 关闭 | 镜像：140ms `--ease-out`，opacity→0、translateY(-4px)，无弹簧（收势干脆） |
| 月份切换 | 网格内容整体 WAAPI：前翻 `translateX(24px)→0`，后翻 `translateX(-24px)→0`，配 opacity 0→1，200ms `--ease-blade`；同时头部月份文本做 60ms 上滑替换（老文本 translateY(-8px) out / 新文本 translateY(8px) in）。**打断不排队**：连点翻月时直接 cancel 上一动画从当前帧续走（参考里程表做法，`animation.cancel()` + 重新 animate） |
| 选中日期 | 方格背景色 `background 160ms ease` + 白字数字做一次 scale `1→1.14→1`（180ms `--ease-spring`）；随后弹层关闭，**回填动画**：触发器文本三个数字段依次（0/40/80ms delay）做 `translateY(6px)→0 + blur(3px)→0` 140ms 微刷新——与里程表逐位语言同源但量级更轻，不抢戏 |
| 「今天」按钮 | 点击后先在网格内高亮今日格 300ms（脉冲一次 box-shadow），再回填关闭——给用户「跳转发生了」的因果感 |

### A5. 移动端（<720px）

弹层改为 **底部动作面板**：`position:fixed; inset:auto 0 0 0;`，宽 100%，max-width 480px 居中，上方 28px 圆角顶边（移动端允许圆角，符合拇指操作惯例；桌面仍直角）。顶部 44px 抓手条（4×32px 圆条，`--surface-line` 色）+ 标题「选择开始日期」。背景加遮罩 `rgba(36,31,56,.45)`（复用 modal-backdrop 底）+ `backdrop-filter:blur(2px)`。进出场：`translateY(100%)→0` 280ms `--ease-pop` / 关闭 200ms ease-out 下滑。日期格放大到 46×44（拇指命中）。可从底部上滑手势关闭（Phase 2 定义阈值）。

### A6. 与切角风格的协调结论

- 桌面 popover：**直角 + 20px 左上小切角**，border 1px 紫系——是「控制台的孩子」。
- 不采用圆角卡片式日历（Material 风格），那会破坏 NEON CLOCKWORK 的工业直角语言；也不做切角更多角（3+ 切角会显得廉价赛博）。
- 阴影一律用现有 `0 24px 60px rgba(36,31,56,.16)` 大柔影 + 无 hard-offset——hard offset 只属于贴纸（stat）语言。

---

## B. 自定义时间选择控件规范

### B1. 形态决策

**主推荐：迷你钟面拨盘（DIAL）+ 数字直读条**。理由：左舞台已有 240px SVG 时钟盘，弹出一个小钟面形成「母子钟」叙事，主题一致性最强；拖拨盘选时间比滚轮更快（一拖即达任意时刻），且天然支持后续与主时钟盘的联动动效（D4）。钟面下方配一条等宽 `HH:MM` 数字直读条保证精确读数（钟面选粗、数字微调），解决纯钟面难选奇数分钟的缺陷。

**备选**：HH:MM 双列滚轮（iOS 风格）——实现简单但与主题无叙事关联，列为 fallback，不推荐。

### B2. 触发器

与 A2 完全同构（`nx-time-trigger`）：左侧 `HH:MM` mono 22px，冒号用 `--primary` 色 + 呼吸 opacity（复用 glowBreath，空态停止）；右侧 14×14 时钟 SVG。hover/焦点/打开态同 A2。

### B3. Popover 弹层视觉

- **挂载与定位**：同 A3（V2 修订）——DOM 挂 body，`position:fixed`，触发器 `getBoundingClientRect()` 锚定，`top = rect.bottom + 10px`，右侧溢出翻转；z-index 55。桌面**不用遮罩**，外点/Escape 关闭。
- **尺寸**：宽 **264px**；高约 340px。
- **结构**（自上而下）：
  0. **标题行（20px，V2 补齐）**：`选择开始时间`，Noto Sans SC 700 11px `--text-2`。
  1. **模式徽标（16px，V2 新增）**：常显 mono 10px `--text-2`，内容随模式切换为「调小时 / 调分钟」，切换时随 160ms 交叉渐变同步刷新（老文本淡出/新文本淡入，位移 4px）——解决单指针双模式的首用歧义。徽标居左，与直读条左缘对齐。
  1. **数字直读条**（64px 高）：`HH : MM`，Unbounded 700、28px，`--text-1`，发光 text-shadow 同里程表（`0 0 14px rgba(108,92,231,.4)`）。两段数字各自可点击/可聚焦（见 B4 微调模式），选中段下方 2px 紫线。冒号 `--primary`。
  2. **钟面拨盘**（176×176 SVG，居中）：
     - 外圈 60 根刻度：5 的倍数刻线长 8px / 其余 4px；整点刻线 `--text-2`，其余 `rgba(125,118,153,.4)`；
     - 12 个数字（12/1/2/…/11，mono 10px，`--text-3`）置于 r=68 处；
     - **指针**：一条 3.4px 圆头线（`--accent-2`，与主时钟时针同色同宽），端点带 8px 空心圆把手（border 2px `--accent-2`，内白底）供拖拽；中心 2.6px `--primary` 针帽（与主钟同款）；
     - **拖拽捕获区**：整个钟面（pointerdown 即进入拨盘模式）。
  3. **底部操作行**（52px）：左「现在」文字钮（mono 11px，primary，带 14px 时钟 SVG）；右「确定」直角小按钮（44px 高，**底色 `--picker-sel` #2f2766** 白字——btn-primary 同款深紫，hover 时 `--primary` ::before 自左向右 scaleX 扫入覆盖（btn-primary 同语言缩小版），白字不变）。*注（ux Phase 2 定稿）：hover 扫入覆盖期间白字对比短暂跌回 ≈4.2:1，但该状态为 ~300ms 运动过渡态、非静止文字，按 WCAG 不构成违规——扫入层保留 `--primary` 是刻意保留的 btn-primary 语言，无需处理。*
- **外观**：同 A3——白玻璃底、1px 紫边、大柔影、20px 左上切角、直角。

### B4. 交互视觉规格

- **拖拨盘**：pointerdown 后指针瞬时（80ms `--ease-out`）吸附指向处；拖动中指针 **实时跟随无过渡**（`transition:none`），松手后 `HH:MM` 直读条以 **150ms 滚动刷新**（上下 6px 位移替换，里程表微缩版）回显。分钟粒度 **拖拽=5 分钟步进**（30° 刻度对齐，触感清晰），**直读条点击=1 分钟微调**：
  - 点击直读条 HH 段：段下紫线亮起，此时钟面拨盘变为「小时模式」（12 数字高亮 `--primary`、刻度变淡 opacity .4）；再点击钟面数字选小时；
  - 点击 MM 段同理进入「分钟模式」（刻度高亮、数字变淡）；
  - 模式切换 160ms opacity 交叉渐变。默认打开时为「小时模式」。
- **键盘**：←→ 在当前模式 ±1 步（分钟模式 ±1 分钟），↑↓ ±5；Enter=确定；数字直输（0-9 键）进入直读条编辑。视觉要求：每次键盘步进指针做 90ms `--ease-out` 旋转到位（有「棘轮感」）。
- **选中段高亮**：直读条当前编辑段 scale 1.06 + 段下 2px 紫线 scaleX(1)。
- **「现在」按钮**：点击后钟面指针以 **420ms `--ease-spring` 旋转** 到当前时刻（若跨 0 点则顺时针长弧），直读条同步滚动刷新，随后自动确定关闭并回填——回填动画同 A4 数字段三段 stagger。这一下弹簧旋转是 picker 内最大动效，等于 picker 自己的「庆祝时刻」。
- **确定**：直读条数字闪一次白色 box-shadow（120ms）后弹层关闭回填。

### B5. 移动端（<720px）

与 A5 同构底部动作面板；钟面放大到 220×220，直读条 32px 字。拖拽用 pointer events 天然支持触摸；加 `touch-action:none` 防页面滚动。

### B6. 时钟盘叙事呼应清单（给 Phase 3 的实现锚点）

小拨盘指针颜色/宽度/针帽尺寸 = 主时钟 `#clockHour` 的 `.hand` 样式拷贝；选中时刻回填后，主时钟盘指针自然联动（现有 `renderClock` 逻辑已在 preview 管线里，**无需新代码**，视觉上即形成「拨盘校准母钟」的叙事闭环）。

---

## C. 其他输入组件设计统一

### C1. 工时输入 hours / mins → 分段步进器

**升级为统一 stepper 语言**，替换原生 number 输入外观（隐藏 input 方案同 0.1：`type=number` 保留隐藏，stepper 读写）：

- 结构：`[ − ]  8 h  [ + ]` 直角分段条，总高 52px，三段以 1px `--surface-line` 分隔：
  - −/+ 段：40px 宽，mono 16px `--text-2`，hover 背景 `--picker-dim` + 字变 `--primary`；**按住连发**（Phase 2 定节奏，视觉上每次步进数字做 120ms 上下 4px 位移刷新）；
  - 中段：mono 22px 600 tabular-nums，数字 + 单位后缀（`h` / `m`，12px `--text-3` 上标式）。
- **数值变化动效**：每次 ± 时中段数字做 WAAPI `translateY(±8px) blur(2px)→0` 140ms，同时整条 stepper 边框闪一次 `--primary`（box-shadow inset 0 0 0 1px，180ms 淡出）——「棘轮咔哒」的视觉等价物。
- mins 的 stepper 步进 5（但允许直输任意 0–59，隐藏 input 照常）。
- 长按上限/下限（0 / 59）：按住时该段按钮 60ms 内进入 `opacity:.3` 禁用视觉。

### C2. presets 快捷按钮微调

现有样式基本达标（直角、mono、active 紫底），只补三点：

1. **选中动效**：`.preset.active` 添加时做一次 220ms `--ease-spring` scale `0.94→1`（WAAPI），并有 8px 紫色光晕从中心扩散一圈（::after scale 0.8→1.3 opacity .5→0，一次性）——比现在瞬时反色更有「按下了」感。
2. **按压涟漪统一**：presets 与 stepper 的 −/+ 段共用一套小号涟漪（24px 紫圈，300ms），半径从点击点扩散（JS 设 `--rx/--ry`）。
3. hover 位移：hover 时 `translateY(-1px)`（120ms），active 时 `scale(.95)`（已有）——加这一像素级上浮让六个按钮有「活」感。

### C3. 午休设置控件微调

- `breakStart`（time 输入）**不升级为拨盘 picker**（设置项低频，避免控件嵌套弹层过载），仅把外观统一为 stepper 系：去浏览器默认壳，加 `border-bottom` 风格 + 聚焦紫线（复用 `.field::after` 机制），mono 字体对齐。`breakLen` 同理。
- `resetBreak` 点击后，两个字段各做一次 140ms 数字刷新动画（同 stepper），给「已恢复」的视觉因果。

---

## D. 动效大幅增强清单（重点）

> 原则重申：全部为**加法**；每条标注 [常驻/响应式]、[桌面/移动]、[RM 降级]。RM = `prefers-reduced-motion: reduce`。所有新增 JS 动效入口统一检查 `REDUCED`（现有常量）。新增常驻动画数量硬上限 2（D6），避免嘉年华。

### D1. 滚动驱动层

1.1 **大数字滚动视差** [响应式] [桌面+移动（移动幅度减半）] [RM：停用]
`window.scroll` rAF 节流（`requestAnimationFrame` 合帧，不做 scroll 事件内直接写样式）：`.odometer` 随滚动 `translateY(scrollY * -0.06px)`（最大偏移 48px 封顶），`.clock-wrap` `translateY(scrollY * -0.14px)`（最大 90px）——母钟沉得比数字快，产生「深度分层」。实现：CSS `will-change:transform` 已有基础，JS 只写 `transform`。注意与 `.booted` 入场动画冲突：入场期间（booted 动画未结束前 1.6s）禁用视差写入，结束后接管。

1.2 **贴纸散开/收拢** [响应式] [桌面] [RM：停用]
滚动进入 detail 区（`.detail` 进入视口，IntersectionObserver threshold .3）时，三张 stat 贴纸额外获得 `--rot` 增幅 ±0.8deg + 位移散开 6px（transition 400ms `--ease-out`，只动 CSS 变量参与的 transform）；离开视口回落。滚动向上回到顶部（scrollY < 80）时贴纸收拢回默认错位。实现为给 `.stickers` 加 `data-scrolled` 属性驱动两态 CSS。

1.3 **时间轴刻线渐显** [响应式] [RM：转常显]
`.tl-hour` 刻线与 `.tl-tick` 轴标签在 renderTimeline 插入时做 opacity 0→1 交错入场（stagger 12ms，WAAPI），使每次重算时间轴不是「瞬间糊脸」而是「刻度浮现」。性能：时间轴重算已有 150ms debounce 保护，粒子量少（≤24 根）。

### D2. 指针跟随层

2.1 **准星跟随光晕** [常驻-视口级] [桌面 only（pointer:fine 检测）] [RM：停用]
现有 `.nx-cross` 升级：一个 180×180 的径向紫光晕 div（`radial-gradient(closest-side, rgba(108,92,231,.07), transparent)`，z-index:-1 层内）以 `lerp 0.08` 系数 rAF 平滑跟随鼠标（跟随有迟滞感，非瞬移）。准星本体 `.nx-cross` 改为跟随鼠标右下偏移 (18px, 18px) 定位（原固定右下角位置保留为「静止锚点」样式，鼠标进入视口 800ms 无移动后光晕缓慢淡出至 opacity .5 停在原地）。性能：单一 rAF 循环 + 只写 transform。

2.2 **控制台 tilt** [响应式-hover] [桌面 only] [RM：停用]
`.console` hover 时随鼠标位置 3D 倾斜：`perspective:1200px; rotateX(±1.2deg) rotateY(±1.6deg)`（鼠标在容器内归一化位置映射），离开回正 300ms `--ease-out`。rAF 节流 + 只写 transform。**注意与 bootSlide 入场动画的冲突**：动画结束（animationend）后才启用 tilt 监听。移动端停用。

2.3 **磁吸按钮（magnetic button）** [响应式-hover] [桌面 only] [RM：停用]
应用于 `#calc`、`#copy`、presets：鼠标进入按钮 40px 引力半径内，按钮向鼠标偏移 `translate(dx*0.18, dy*0.18)`（最大 5px），离开弹回 240ms `--ease-spring`。实现：document mousemove 一次绑定 + 距离判断 + rAF 写 transform。与 2.2 共享同一个 rAF 循环。

2.4 **picker 弹层 3D 浮起** [响应式] [桌面] [RM：停用]
弹出的日历/拨盘 popover 在鼠标移动时做微 tilt（±0.8deg，比 console 更轻，因为弹层更小更近「脸」），transform-origin top left。加强「悬浮物件」感。

### D3. 选择控件专属动效

（A4/B4 已详细定义，此处汇总索引）

3.1 日历月翻页：200ms `--ease-blade` 横移 + 打断不排队 [响应式] [双端] [RM：瞬时切换]
3.2 拨盘拖动：拖拽实时跟随（无过渡）+ 松手/键盘步进 80–90ms 棘轮旋转 [响应式] [双端] [RM：瞬时]
3.3 picker 弹出弹簧：260ms `--ease-pop` + 锚点涟漪；关闭 140ms 镜像 [RM：无动画直开直关]
3.4 选中弹性：日期格 scale 1.14 弹回 / 直读条数字滚动刷新 / 回填三段 stagger [RM：直接回填]
3.5 「现在」弹簧长弧旋转 420ms `--ease-spring` [RM：瞬时]

### D4. 数字与时间流

4.1 **时钟盘指针拖拽联动** [响应式] [桌面+移动（触摸同样支持）] [RM：停用]
左舞台主时钟盘 `#result .clock` 开放拖拽：拖动时针/分针把手（命中半径 18px，指针附近即命中）时，对应隐藏时间输入被反写（拖分针 → `#time` 的分钟变化；拖时针 → 小时），走 `input` 事件管线实时预览。拖动中指针 `transition:none`、实时跟随；松手回弹现有 1.1s `cubic-bezier(.3,1.4,.45,1)` 过渡。**双向叙事**：B3 拨盘校准母钟 / 母钟也可反向拨针。视觉：拖动中钟面外圈虚线环（现有 `stroke-dasharray` 圈）opacity 0.18→0.5，松手回落——「进入校准模式」的状态暗示。指针把手 hover 时放大到 10px（现有 pin 基础上叠加 hit-area 圆）。
性能：mousemove 只做角度→分钟换算 + 写 `transform` + 写 input.value（debounce 150ms 已有管线兜底预览频率）。

4.2 **时间轴流动光效** [常驻-视口内] [桌面+移动] [RM：停用]
在「现在」游标 `.tl-cursor` 上叠加一条向右流动的短光线（`::before` 24px 渐变条，`translateX(0→40px) + opacity 0→1→0`，1.6s ease-in-out infinite，随 `body.nx-inview-tl` 门控——复用现有视口 IO）。语义：「时间从现在流向截止」。实现纯 CSS，与现有涟漪（::after）错峰 0.8s（animation-delay）。

4.3 **截止旗标呼吸投影** [常驻-视口内] [RM：停用]
未到达状态 `.tl-flag` 加缓慢 drop-shadow 呼吸（4s ease-in-out alternate，4px→10px 紫晕），使时间轴右侧有一个安静的心跳。已到达态维持现有 `flagPulse`（更高频更红），形成「待命/达成」两种呼吸节拍。

### D5. 微交互扩展

5.1 **涟漪统一化** [响应式] [双端] [RM：停用]
现有涟漪只在时间轴游标；新增通用点击涟漪 JS：给 `[data-ripple]` 元素（presets、stepper ±、preset/确定/现在、picker 内按钮）点击点插入 20px 紫圈，`scale 0→2.4 + opacity .6→0` 320ms ease-out 后移除。半径随元素尺寸（`max(w,h)*0.5`）。所有弹层内按钮自动获得。

5.2 **历史条目入场交错升级** [响应式] [双端] [RM：停用]
`renderHistory()` 渲染后，对可见前 8 条 `.hist-item` 做 WAAPI 入场：`translateX(-12px) opacity 0→1`，240ms，stagger 35ms（比现有无动画直出明显更「写日志」）。抽屉展开（grid-rows）结束后才播（监听 transitionend 或直接延后 240ms）。仅首屏 8 条做动画，滚动加载的后续条目不做（历史不分页，但限制动效预算）。

5.3 **Tab/视图切换**：本工具无多视图，跳过。若 Phase 2 决定加「上午/下午」分段（不建议，24h 制已够），沿用 preset 语言即可。

5.4 **footer 落款打字感** [一次性] [桌面] [RM：停用]
`.foot::after`「MAKE TIME COUNT.」在入场编排末尾（1.3s 后）做一次逐字符显现（JS 拆 span，每字 30ms，mono 光标块闪 2 次后消失）。仅首次访问（`nx-return` 不播）。这是全页最后一个落定的动效，给入场一个句号。

### D6. 环境层加密（低对比 · 常驻预算 2 个）

6.1 **漂浮时分刻度粒子** [常驻] [桌面 only（≥1024 且 pointer:fine）] [RM：停用]
`.nx-env` 内新增 `.nx-dust` 容器：12 个 mono 字符粒子（`08` `15` `30` `45` `:` 等时分片段，10px，`rgba(108,92,231,.10)`），随机分布，各自 18–30s 的 `translate + 轻微 rotate` 漂浮循环（CSS keyframes，每个粒子随机 duration/delay/方向）。构建时 JS 随机生成一次，静态 DOM。对比度刻意低于 bg-grid（.07），只是「有东西在」的氛围。移动端不渲染（<1024 直接不建 DOM，零成本）。

6.2 **渐变底缓慢色彩流动** [常驻] [双端] [RM：停用]
body 背景渐变升级为三层背景叠加：保留现有 `linear-gradient(165deg,…)`，叠加一层 200%×200% 的超大 radial 紫晕 div（`.nx-flow`，`rgba(162,155,254,.05)`），做 40s 的 `translate(-4%,2%)→(4%,-2%)` ease-in-out infinite alternate 循环——渐变底以极慢速度「呼吸变色」。移动端保留（它不耗输入，仅 GPU 合成一层）。注意 z-index 在 nx-grid 之下。

**环境层冲突仲裁落实**：庆祝触发（celebrate()）时给 `.nx-env` 加 `nx-env-dim` 类（opacity .75，transition 300ms），1.2s 后移除——P0 独占窗口。

### D7. 降级汇总表（并入现有 RM 清单）

```css
@media (prefers-reduced-motion:reduce){
  /* 新增追加（V2 补齐，与 ux 规范 4.4 清单对齐） */
  .nx-dust,.nx-flow,.nx-cross-glow,.nx-anchor-ripple{display:none!important;}
  .odometer,.clock-wrap{transform:none!important;}          /* 视差停用 */
  .console,.popover,.nx-picker{transform:none!important;}   /* tilt 停用 */
  .hist-item{opacity:1!important;transform:none!important;} /* 交错停用 */
  .tl-cursor::before,.tl-flag{animation:none!important;}    /* D4.2 流光 / D4.3 呼吸 */
  .stickers *{transition:none!important;}                   /* D1.2 贴纸散开过渡 */
  .nx-trigger .nx-dot{animation:none!important;}            /* A2 触发器呼吸点 */
  .nx-time-trigger .nx-colon{animation:none!important;}     /* B2 冒号呼吸 */
  .preset,.nx-stepper button{transition:none!important;}    /* C2/C1 hover 位移残余 */
  /* picker 弹层：开/关/翻页/拖动全部瞬时（JS 侧 REDUCED 分支） */
}
```
JS 侧约定：`REDUCED` 为真时，picker 直接显隐（无 WAAPI）、拨盘/拖拽换算保留但指针瞬时到位、celebrate() 已有短路。**功能不因 RM 缺失**：所有 RM 停用的都是装饰层。

---

## E. 约束与验收清单（Phase 3 逐条过）

1. **契约**：`#date/#time/#hours/#mins` 原生 input 保留隐藏可聚焦；所有既有 id 不动；`compute()`/`localStorage key`/`onFieldInput` 管线不动；自定义控件只经 `input` 事件接入。
2. **可达性**：
   - 每个弹层：`role="dialog"` + `aria-label`；Escape/外点关闭；关闭后焦点还原触发器；打开时焦点落弹层内首个可交互元素；focus trap 同 modal 规范。
   - 日历格 `role="gridcell"` + `aria-selected`；拨盘有 `aria-valuetext="14:30"`；所有状态变化经现有 `announce()` 播报（picker 确认后播「已选择开始日期 2026-01-08」）。
   - 触发器需 `aria-haspopup="dialog"` + `aria-expanded`。
3. **触摸**：所有新命中目标 ≥44×44；picker 移动端为底部面板；拨盘 `touch-action:none`；不做 hover-only 功能（hover 效果均有等价触达路径）。
4. **对比度**：0.2 节已核验；新增 rgba 均为现有色 alpha 变体，不引入新色相。
5. **性能**：新常驻动画 ≤2（D6）；pointer/scroll 监听 rAF 合帧；弹层关闭后其内部 WAAPI 全部清理；`body.paused` 后台冻结机制覆盖新动画（新 CSS 动画都在 `.nx-env`/body 作用域内，自动被 `paused *` 覆盖；JS rAF 循环需在 `visibilitychange` 时停表——沿用现有监听加一行判断）。
6. **单文件**：纯 HTML/CSS/JS + WAAPI；弹层 DOM 由 JS 动态创建（picker 不常驻 DOM，关闭即移除，控制内存与初始渲染成本）。
7. **移动端断点**：弹层形态切换在 720px；tilt/磁吸/准星/粒子在 <1024 或 coarse pointer 停用；D1.1 视差移动幅度减半。
8. **「一层抢戏」验收**：picker 打开时环境层微降（nx-picker-open）；庆祝时 env 降（nx-env-dim）；里程表滚动期间不触发 celebrate 竞争（现有 950ms 落定机制已保证）。

---

## 附：新增 DOM/类名速查（Phase 2/3 接口）

| 名称 | 说明 |
|---|---|
| `.nx-hidden-input` | 隐藏原生 input 通用类（date/time/hours/mins） |
| `.nx-trigger` / `#nx-date-trigger` / `#nx-time-trigger` | 触发器按钮；aria-haspopup=dialog |
| `.nx-popover` / `.nx-pop-date` / `.nx-pop-time` | 弹层容器（**挂 body，position:fixed 定位**；JS 动态创建，关闭即销毁） |
| `.nx-pop-title` | 弹层标题行（桌面「选择开始日期/时间」，V2） |
| `.nx-mode-badge` | 拨盘模式徽标「调小时/调分钟」（V2） |
| `.nx-cal-*` | 日历：`-head -grid -cell -cell.today -cell.sel -cell.dim -cell.wkend` |
| `.nx-dial-*` | 拨盘：`-face -hand -knob -readout -seg -mode-h -mode-m` |
| `.nx-stepper` | hours/mins 分段步进器（`-minus -val -plus`） |
| `.nx-ripple` | 通用点击涟漪节点 |
| `.nx-dust` / `.nx-flow` / `.nx-cross-glow` | 环境层新粒子/色流/光晕 |
| `body.nx-picker-open` | picker 打开态（env 降档） |
| `.nx-env.nx-env-dim` | 庆祝独占窗口 |
| `.stickers[data-scrolled]` | 贴纸散开态 |

**规范完。所有数值可直接进 Phase 2 可用性定稿与 Phase 3 实现。**
