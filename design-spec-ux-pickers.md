# Phase 2 · 体验与交互规范（定稿）· 挂工时 picker + 动效增强

> 本文档为 Phase 2 交付全文，是 Phase 1 视觉规范（design-spec-pickers-motion.md）的最终覆盖层。第六节 14 条修正优先于 Phase 1 冲突处；其余维持 Phase 1 参数。

---

## 一、可用性审查（Phase 1 两方案逐项）

### 1.1 隐藏 input 方案 · 移动端软键盘防线【必须修正】

风险：`#date/#time` 是 `type=date/time`，在 iOS/Android 上一旦获得焦点（含 JS `.focus()`、VoiceOver 顺序聚焦）会弹出原生日期滚轮或软键盘，与自定义 picker 叠加出现双 UI，是最严重的可用性事故。

修正（三条防线，全部采纳）：
1. **`readonly` 属性**：`#date/#time` 加 `readonly`。date/time input 的 readonly 可阻止值编辑与部分原生面板唤起，且保持可聚焦可读值（SR 仍能读出 value）。
2. **`tabindex="-1"` + 程序性 focus 重定向**：隐藏 input 不进 Tab 序（理由见 6.2）；任何代码路径（如 label 点击、fillRecord 回填后）触达它的 focus 时，立即把焦点转到对应 `.nx-trigger` 并打开 picker。
3. **`pointer-events:none` 已有 + `aria-hidden` 不可加**：隐藏 input 保持 1px 透明但**不加 aria-hidden**（focusable + aria-hidden 是 WCAG 违规；tabindex=-1 后它不可聚焦，才允许加 aria-hidden —— 定稿：加 `aria-hidden="true"`，因为 tabindex=-1 后无键盘路径）。

input 事件派发权归属（定稿，消除歧义）：**只有自定义控件层写 value + `dispatchEvent(new Event('input', {bubbles:true}))`**。三个写入点：日历选中、拨盘「确定」/「现在」、stepper ±/直输。`setNow()`（控制台「当前时间」钮）写 value 后补派发 input 事件（现源码 setNow 后手动调 settleNow，改为统一走 dispatch input → onFieldInput，行为等价且单一管线）。所有派发的值必须先过格式校验（`YYYY-MM-DD` / `HH:MM`），非法值不写入不派发——**防错原则：控件层不可能产出非法 input 值，formError 仅兜底**。

### 1.2 日历 Popover 触屏路径

- 打开：点触发器（≥44px 命中）。移动端（<720）改底部动作面板（A5），触发器点按即 `translateY(100%)→0` 上滑。
- 关闭路径（移动端四条，全部必做）：① 遮罩点按；② 抓手条/面板整体**下拉手势**：位移 >120px 或松手速度 >0.5px/ms 即关闭，否则回弹（satisfies 可逆性）；③ 选中日期后立即关闭（单选场景无「多选保持打开」需求，符合 3 秒理解）；④ Android 返回键/物理 Esc → 历史 API `pushState` 感知（可选，最低要求：面板打开期间监听 keydown Escape）。
- 桌面关闭四条：外点 / Escape / 选中 / Tab 移出弹层（focusout 判断 new relatedTarget 是否在弹层+触发器内）。
- **触发器二击 = toggle**：打开状态再点触发器为关闭（防误判）。

### 1.3 拨盘触屏路径

- 整个钟面是捕获区（Phase 1 已定）+ `touch-action:none`。**补充**：`setPointerCapture` 必须用，否则手指滑出钟面后 move 丢失、指针冻结在半路（拖拽中断最常见 bug）。
- 直读条 HH/MM 段切换模式在触屏上就是点按，无 hover 依赖 ✔。
- 关闭路径：确定 / 现在（自动确定）/ Escape / 外点。移动端同构底部面板 + 下拉关闭。
- **拖拽与滚动冲突**：底部面板内钟面 `touch-action:none` 已防页面滚动；但面板其余区域（直读条、操作行）应允许默认行为，不给面板整体加 touch-action。

### 1.4 3 秒理解测试（通过项与加固项）

- 日历：字段长得像输入框 + 日历图标 → 点开见整月网格 → 点数字即完成。**通过**。加固：桌面弹层头部左上角（切角下方）加一行 10px mono 小字「选择开始日期」（仅视觉装饰 + aria-label 同文案），消除「这是什么东西」的第一眼歧义——移动端 A5 已有标题，桌面原方案缺。
- 拨盘：字段显示 HH:MM + 时钟图标 → 弹层里看到小钟面 + 大数字 → 拖指针/点数字。**通过，但有一个理解断点**：单指针双模式（指刻度=分钟、指数字=小时）首次使用者会困惑「现在调的是哪个」。加固：弹层顶部直读条常显当前模式徽标文字「调小时 / 调分钟」（mono 10px，`--text-2`），模式切换时 160ms 交叉渐变同时刷新徽标文字；announce 同步播报。这是低成本高收益的防错设计，**采纳为定稿**。

---

## 二、交互状态完备性表

### 2.1 触发器（nx-date-trigger / nx-time-trigger 通用）

| 状态 | 视觉 | 触发条件 | 备注 |
|---|---|---|---|
| 默认 | field 底 + `--text-3` 图标 | — | 空值显示 `----` / `--:--` |
| 悬停 | 底部 2px 紫线 scaleX(0→1) | pointer:fine only | 触屏无此态，不缺失功能 |
| 按压 | 背景 `--picker-dim` + scale(.99) 100ms | pointerdown | 触屏等价态 |
| 聚焦 | `inset 0 0 0 2px var(--primary)`（F3 切角内规范） | Tab/程序聚焦 | 不显示呼吸点 |
| 打开 | 聚焦态 + 呼吸点 + 背景 `--picker-dim` + `aria-expanded=true` | 弹层 open | 呼吸点 RM 停用 |
| 禁用 | 无此态（字段永不禁用） | — | — |
| 回填刷新中 | 三段数字 stagger 140ms（A4） | 选中回填后 | 期间忽略再次打开请求 140ms（防连点竞态） |

### 2.2 日历元素

| 元素 | 状态集 |
|---|---|
| 翻月 ‹ › | 默认/hover(--picker-dim)/按压(scale .92)/聚焦(inset 紫环)/**首月无禁用**（允许任意日期，永不 disabled） |
| 「今天」钮 | 默认/hover/按压/聚焦；无可禁用态（今天永远存在） |
| 日期格 | 平日 / 周末淡染 / 非当月(--text-3+opacity .45) / hover(--picker-dim+紫短线) / 今日(紫框不填充) / 选中(紫底白字+外发光) / **键盘活动格**（aria-activedescendant 指向，视觉=hover 态叠加 2px 紫框）/ 按压(scale .95) |
| 星期头 | 纯展示 `role=presentation`，无交互 |

### 2.3 拨盘元素

| 元素 | 状态集 |
|---|---|
| 直读条 HH 段 | 默认 / hover(紫线预显 40% opacity) / 选中编辑(scale 1.06+紫线 scaleX(1)) / 非编辑 / 聚焦 |
| 直读条 MM 段 | 同构 |
| 钟面 | 小时模式（数字亮刻度淡 .4）/ 分钟模式（刻度亮数字淡）/ 拖拽中（指针 transition:none 实时跟随）/ 键盘步进中（90ms 棘轮）/ 「现在」弹簧旋转中（420ms，期间忽略新拖拽） |
| 指针把手 | 视觉元素非独立控件（整面捕获），无独立态；桌面 hover 钟面时把手放大至 10px |
| 「现在」钮 | 默认/hover/按压/聚焦/执行中(420ms 内 disabled 视觉 opacity .5，防连点重播弹簧) |
| 「确定」钮 | 默认/hover 扫入/按压/聚焦/确认闪白 120ms |

### 2.4 Stepper（hours/mins）

| 元素 | 状态集 |
|---|---|
| − 段 | 默认/hover/按压/聚焦/**到达下限(0)禁用视觉 opacity .3 + disabled**/按住连发中 |
| + 段 | 同构；上限 mins=59、hours=24（设上限防 MAX_WORK 溢出；超限走 formError） |
| 中段数值 | 展示态 / **编辑态**（见 6.5 直输修正）/ 数值刷新动画中(140ms) |

### 2.5 快速连续输入 / 拖拽竞态处理（定稿规则）

1. **输入竞态**：现有 150ms debounce preview + 950ms settle 已兜底；新增唯一风险是「picker 打开期间用户在键盘改 stepper」→ 预览变化但 picker 内显示值陈旧。规则：**picker 打开期间冻结后台值同步，picker 关闭回填那一刻一次性重读 input.value 渲染触发器**。picker 内永不监听外部 input 事件（单向：picker→input）。
2. **拖拽 + 确定竞态**：「确定」在 pointerup 后 60ms 才可点（拖拽未松手时确定钮点击忽略）——防 pointerdown 在钟面、pointerup 落在确定钮造成的误确认（钟面捕获区紧邻操作行）。
3. **连点翻月**：cancel-and-replay（A4 已定，`animation.cancel()` 从当前帧续走），且网格重算在同一帧内完成（renderGrid 为同步纯函数，无异步竞态）。
4. **「现在」长弧**：跨 0 点时角度累加（如 23:50→00:05 记录累计角 +345°而非 -235°），旋转期间 `pointerdown` 被忽略，420ms 后恢复。
5. **底部面板下拉 + 选中竞态**：拖动位移 >8px 即判定为手势，本次 touchend 不触发日期格 click（区分点按与滑动）。

---

## 三、键盘操作路径全定义

### 3.1 Tab 顺序插入（定稿焦点链）

`date 触发器 → [date 弹层内] → time 触发器 → [time 弹层内] → hours stepper(−/中段/+) → mins stepper → presets → formError(非焦点) → calc → now → copy → 历史区 → settings → foot`。弹层打开时焦点进弹层首元素，关闭还原触发器。**date 弹层与 time 弹层之间不直通**（Tab 必须先关闭当前弹层——Shift+Tab 移出/Tab 移出即关闭），避免两个弹层同时打开。

### 3.2 日历 Popover 键盘

| 键 | 行为 |
|---|---|
| Enter / Space（触发器上） | 打开弹层，焦点落**当前选中日期格**（无选中则落今日，再无则 1 日） |
| ← → ↑ ↓ | 移动 1 天 / 1 周（自动跨月滚动，视觉跟随） |
| Home / End | 本周首日 / 本周末日 |
| PageUp / PageDown | 上/下一月（保持日号，1月31日 PageDown→2月28日钳制） |
| Shift+PageUp/Down | 上/下一年 |
| Enter / Space（格上） | 选中该日 → 回填 → 关闭 → 焦点还原触发器 |
| Escape | 关闭不选中，焦点还原触发器 |
| Tab / Shift+Tab | 在弹层内循环（头按钮→网格→今天钮→头按钮），移出弹层边界即关闭（轻 trap） |

实现载体：`role=grid` + 网格容器 `tabindex=0` + `aria-activedescendant`（活动格 id 动态指），**不用 roving tabindex**（42 格逐个管 tabindex 成本高且易漏）。网格内格 `role=gridcell` + 选中格 `aria-selected=true`。

### 3.3 拨盘键盘（与拖拽完全等效，定稿映射）

拨盘语义化为单一 slider：`role=slider`，`aria-valuemin=0 aria-valuemax=1439`（当日分钟数），`aria-valuenow=分钟数`，`aria-valuetext="14时30分"`。

| 键 | 小时模式 | 分钟模式 |
|---|---|---|
| ← / → | ∓/±1 小时 | ∓/±1 分钟 |
| ↑ / ↓ | ±1 小时（与←→等价，向上=加） | ±5 分钟 |
| PageUp / PageDown | ±6 小时 | ±15 分钟 |
| Home / End | 00:00 / 23:00 | :00 / :55 |
| 0–9 直输 | 进入直读条编辑缓冲（2 位后自动落定，HH 上限 23 钳制；MM 首位 ≥6 直接视为个位） | 同 |
| Enter | 确定 | 确定 |
| Escape | 关闭 | 关闭 |

**棘轮等效性**：键盘每步指针 90ms `--ease-out` 旋转（B4 已定）+ **每次步进 announce 防刷屏**：Slider role 本身会让 SR 读 valuetext，无需额外 announce；但直读条编辑缓冲的落定需一次 announce「小时已设为 14」。拖拽与键盘共享同一 setter `setDial(minutes, source)`，source 决定是否有过渡动画（drag=无，key=90ms，now=420ms spring）。

### 3.4 Stepper 键盘

−/+ 为 button（Enter/Space 触发，支持按住 repeat：keydown 400ms 延迟后 90ms 连发，keyup 停）。中段编辑态内：数字键入、←→移动光标、Enter 落定、Escape 还原原值、失焦落定。落定即写隐藏 input + dispatch。

---

## 四、动效可用性参数表（最终参数）

### 4.1 逐条终审

| # | 动效 | 最终参数 | 中断行为 | 移动端取舍 |
|---|---|---|---|---|
| A4-1 | 弹层弹出 | 260ms `--ease-pop`，translateY(-6px)scale(.97)→none，origin top left + 锚点涟漪 400ms | 连点 toggle：cancel 直关 | <720 改底部面板 280ms 上滑（参数不同，各自生效） |
| A4-2 | 关闭 | 140ms `--ease-out` 镜像 | — | 下滑 200ms |
| A4-3 | 翻页 | 200ms `--ease-blade` 横移 ±24px + 头部文本 60ms 上滑替换 | cancel-and-replay | 保留（成本低） |
| A4-4 | 选中弹性 | 160ms 背景 + 180ms scale 1.14→1 spring；回填三段 140ms stagger(0/40/80) | 选中后立即关闭，动画自然终结 | 保留 |
| A4-5 | 今天脉冲 | 高亮今日格 300ms box-shadow 脉冲一次 → 关闭 | — | 保留 |
| B4-1 | 拖拽跟随 | transition:none 实时 + 松手直读条 150ms 位移刷新 | 拖拽中无动画可中断 | 保留（触摸主路径） |
| B4-2 | 键盘棘轮 | 90ms `--ease-out` | cancel-and-replay | — |
| B4-3 | 模式切换 | 160ms opacity 交叉 + 徽标文字同步 | cancel | 保留 |
| B4-4 | 「现在」弹簧 | 420ms `--ease-spring` 长弧 | 执行中锁输入 | 保留（picker 内最大时刻，触屏同样值得） |
| B4-5 | 确定闪白 | 120ms box-shadow → 关闭 | — | 保留 |
| D1.1 | 滚动视差 | rAF 合帧，scroll 监听 passive；odometer -0.06（≤48px 封顶）、clock-wrap -0.14（≤90px）；booted 动画结束（animationend of bootDigit 最后一位 or 1.6s 兜底）前禁写 | 侧边无中断概念 | 移动幅度减半（系数×0.5，封顶减半） |
| D1.2 | 贴纸散开 | IO threshold .3，两态 CSS transition 400ms `--ease-out`，只动 --rot/--dy 参与的 transform | 双态互斥无中断 | 桌面 only |
| D1.3 | 刻线渐显 | WAAPI stagger 12ms，≤24 元素 | renderTimeline 重渲即重建，cancel 由 GC 承担 | 保留 |
| D2.1 | 准星光晕 | lerp 0.08 rAF 常驻循环；800ms 无移动淡出至 .5 | — | 桌面 only（pointer:fine 且 ≥1024） |
| D2.2 | console tilt | ±1.2/±1.6deg，rAF，离开 300ms 回正；**bootSlide animationend 后才挂监听** | 离开容器即回正 | 桌面 only |
| D2.3 | 磁吸 | 5px 上限，dx*0.18，离开 240ms spring 弹回；与 D2.1/D2.2 共享单 rAF 循环 | 弹回动画 cancel-and-replay | 桌面 only |
| D2.4 | 弹层 tilt | ±0.8deg rAF；**弹层关闭即 cancel rAF 并解绑** | — | 桌面 only |
| D4.1 | 母钟拨针 | 命中半径 18px，实时跟随 transition:none，松手回落既有 1.1s；拖动中外环 opacity .18→.5 | — | 保留触摸（但 <720 时钟仅 140px，命中半径改 24px） |
| D4.2 | 游标流光 | 1.6s infinite，`body.nx-inview-tl` 门控，delay 0.8s 错峰 | CSS 循环无中断 | 保留 |
| D4.3 | 旗标呼吸 | 4s alternate 4→10px | — | 保留 |
| D5.1 | 通用涟漪 | 320ms，scale 0→2.4，插入即移除 | — | 保留 |
| D5.2 | 历史交错 | 240ms stagger 35ms，仅前 8 条，抽屉 transitionend 后播 | 渲染重跑时 cancel | 保留 |
| D5.4 | footer 打字 | 30ms/字，1.3s 后，仅首访 | — | **移动端停用**（<720 已 hide .foot::after，JS 需同步判 innerWidth<720 跳过） |
| D6.1 | 时分粒子 | 12 个，18–30s CSS 循环 | — | <1024 不建 DOM |
| D6.2 | 色彩流动 | 40s alternate | — | 保留 |
| C1/C2 | stepper 刷新 / preset 弹性 | 140ms / 220ms spring + 8px 光晕；涟漪统一 320ms | cancel-and-replay | 保留 |

### 4.2 rAF 合帧硬规则

必须 rAF 合帧（禁止事件回调直接写样式）：D1.1（scroll）、D2.1/D2.2/D2.3/D2.4（mousemove/pointermove）。统一约定：**页面共享一个 rAF 管家**，`visibilitychange` 时 cancel 全部挂起帧并停循环（补充现有 paused 机制——`body.paused *` 只停 CSS 动画，管不了 rAF）；picker 弹层的 rAF（D2.4）在弹层 remove 时强制停。scroll 监听一律 `{passive:true}`。

### 4.3 「一层抢戏」仲裁的可执行判定

1. **P0 独占窗**：celebrate() 起 1.2s 内，`.nx-env` 有 `nx-env-dim`（opacity .75, 300ms 过渡）；此窗口内 picker 弹出动画照常（P1 弹层 z-index 55 高于 env，视觉上不受 dim 影响——dim 只作用于环境层）。判定方法：DevTools 查 `nx-env-dim` 类存在时长 ≈1200ms。
2. **P1 弹层优先**：`body.nx-picker-open` 存在期间 `gridBreath` 与 `scanBeam` 必须 `animation-play-state:paused`；验证：弹层打开时网格 opacity 恒定。
3. **P2 幅度红线**：任何 hover/跟随类位移 ≤4px、tilt ≤1.6deg；磁吸 ≤5px。判定：代码审查常量。
4. 冲突兜底：picker 打开期间触发 celebrate（连续输入落定恰好发生）→ celebrate 正常播，env dim 与 picker 共存（z 分层）；**母钟拨针（D4.1）与拨盘「现在」弹簧（B4-4）不会同时发生**（弹层打开时 D4.1 命中区被弹层遮挡，天然互斥）。

### 4.4 prefers-reduced-motion 追加核对（必须补齐）

```css
@media (prefers-reduced-motion:reduce){
  .tl-cursor::before{display:none!important;}
  .tl-flag{animation:none!important;filter:none!important;}
  .stickers .stat{transition:none!important;}
  .nx-trigger .nx-anchor-dot{animation:none!important;}
  .nx-time-trigger .nx-colon{animation:none!important;}
  .preset,.btn-copy,.icon-btn{transition-duration:0s!important;}
}
```

JS 侧 REDUCED 分支核对：D2.3 磁吸（CSS 管不到按钮 transform，**必须 JS 短路**）、D5.4 打字（**必须 JS 短路**）、D1.3 刻线 WAAPI（**必须 JS 短路**）、D5.2 历史 WAAPI（同）、A4/B4 全部 WAAPI（Phase 1 已约定 ✔）、拨盘角度换算保留但瞬时到位 ✔。**功能完整性原则**：所有 RM 停用项均为装饰，无一项承载信息。

---

## 五、无障碍校验

### 5.1 弹层语义

- 两个弹层：`role="dialog"` + `aria-modal="true"` + `aria-label="选择开始日期"/"选择开始时间"`。
- 触发器：`aria-haspopup="dialog"` + `aria-expanded` + `aria-controls`（动态 id）。触发器自身 `aria-labelledby` 指向原 field label（「开始日期」）。
- 隐藏 input `tabindex=-1` + `aria-hidden="true"`，触发器是唯一 Tab 停靠点。

### 5.2 日历网格

`role=grid`（容器 tabindex=0）+ 行 `role=row` + 格 `role=gridcell`。选中格 `aria-selected="true"`；今日格 `aria-current="date"`。翻月后 activedescendant 立即重指向同日号（钳制月末），并 announce「2026年2月」。

### 5.3 拨盘

单 slider 语义（见 3.3）。直读条段用 `role=button` + `aria-label="编辑小时"`/`"编辑分钟"`；钟面 SVG `aria-hidden="true"`（视觉代理，语义全在 slider 上），slider 元素是钟面容器 div。

### 5.4 announce() 播报矩阵

| 时机 | 内容 | 通道 |
|---|---|---|
| 日历确认回填 | 「已选择开始日期 2026年1月8日，周三」 | announce() 立即 |
| 拨盘确定 | 「已选择开始时间 14时30分」 | announce() 立即 |
| 「现在」 | 「已设为当前时间 14时30分」 | announce() |
| 翻月 | 「2026年2月」 | announce()（500ms 内多次翻月只播最后一次） |
| 拖拨盘/键盘步进 | 依靠 slider aria-valuetext 自动播，不额外 announce | — |
| 直读段落落定 | 「小时已设为 14」 | announce() |
| 回填/记录既有播报 | 保持现有 armSettle 650ms 整句播报不动 | — |

### 5.5 对比度抽查

- `--text-1` #241f38 on 玻璃底 ≈14.4:1 ✔；`--text-2` #5f5978 on 白 6.35:1 ✔；`--text-3` #7d7699 on 白 4.55:1 ✔
- 白 on `--primary` #6c5ce7 实算 ≈4.2:1（Phase 1 声称 4.9:1 有误）→ **选中日格底色改 `#2f2766`（btn-primary 同款深紫），白字 ≈11:1 ✔**（见修正 3）
- `--accent-2` 白字 2.3:1 禁用 ✔；周末淡染/hover 底均为装饰底，无叠加失效风险 ✔

### 5.6 焦点可见性

- 日期格选中态（深紫底）上 focus 环改白描边（对齐 `.preset.active:focus-visible` 既有先例）。
- 控制台切角内（F3）inset box-shadow 机制对触发器生效 ✔。

---

## 六、修正清单（原方案 → 修正 → 理由）

1. **【P0 · 布局截断】popover 锚定在 .field 内（position:absolute）→ 改为 JS 定位 `position:fixed`（弹层挂 body，打开时按触发器 getBoundingClientRect 计算 top/left，右溢翻转，scroll/resize 时重算一次）**。理由：`.console` 有 `clip-path`（32px 切角），clip-path 会裁切所有后代溢出内容，popover 从 field 下缘弹出必然被裁掉下半截——桌面必现硬伤。fixed 定位同时解决 z-index 55 跨 stacking context 问题。
2. **【P0 · 焦点链】隐藏 input 保持 Tab 可聚焦 → 改为 `tabindex="-1"` + `aria-hidden`，触发器是唯一 Tab 停靠点**。理由：一个字段两个 Tab 停靠点违反可预测性启发式；trigger + label 关联后 SR 信息无损。
3. **【P0 · 对比度】选中日格白字 on `--primary`（声称 4.9:1）→ 选中底色改 `#2f2766`，白字 ≈11:1**。理由：实算 #6c5ce7 对白仅 ≈4.2:1，未达 AA 正文线。
4. **【P1 · 直输缺失】C1「允许直输」→ 中段数值做成可聚焦编辑区（编辑态显示真实 `<input inputmode="numeric" pattern="[0-9]*">` 覆盖原位）**，输入落定写隐藏 input 并 dispatch。理由：隐藏 input 视觉不可见，原规范此处是断头路。
5. **【P1 · 拨盘理解断点】直读条上方加常显模式徽标「调小时/调分钟」**。理由：单指针双模式首次使用歧义，文字防错成本最低。
6. **【P1 · 拖拽健壮性】拨盘补 `setPointerCapture` + 确定/拖拽 60ms 互斥 + 「现在」执行期锁输入**。理由：指针滑出丢失、误确认、弹簧重播三个高频触摸事故。
7. **【P1 · RM 缺口】D7 追加 6 条 CSS + 4 处 JS 短路**（见 4.4 清单）。理由：WAAPI 不受 CSS animation:none 管辖。
8. **【P2 · 键盘补全】拨盘 ←→ 小时模式 ±1 小时；PageUp/Down 小时 ±6h、分钟 ±15m；Home/End 见 3.3**。
9. **【P2 · 触摸目标】移动端翻月钮 48×48；直读条 HH/MM 段命中区补 padding 至 ≥44px 高**；桌面日历格 40×36 保留。
10. **【P2 · 语义增补】今日格 `aria-current="date"`；aria-activedescendant 而非 roving tabindex；翻月 announce 500ms 节流**。
11. **【P2 · Escape 冲突】现有全局 Escape 关 modal 监听（index.html L1446 附近）与 picker Escape 并存 → picker keydown 内 `stopPropagation()`，且全局监听先判 picker 是否打开**。
12. **【P2 · mobile 面板 trap】移动端底部面板同样 focus trap + 打开时焦点入面板 + 关闭还原触发器；面板内加可见「完成」关闭钮（抓手条右侧）**。
13. **【P3 · setNow 管线统一】控制台「当前时间」钮改为写 value 后 dispatch input 事件**，删除手动 settleNow 直调。
14. **【P3 · 后台冻结补丁】rAF 管家在 visibilitychange 时停表**。

---

## 七、Phase 3 验收补充

1. 桌面弹层不被 console clip-path 裁切（打开弹层滚到页底，弹层完整可见）。
2. 移动端全程无软键盘弹出（date/time/hours/mins 四字段逐一验收）。
3. Tab 链：date→time→hours→mins→presets→calc→now，单字段单停靠；弹层 open→Esc→焦点在触发器。
4. 日历键盘全路径（3.2 表）+ 拨盘全路径（3.3 表）逐键可用；RM 模式下行为完全一致（瞬时动画）。
5. RM 追加块生效（4.4 六条）+ WAAPI 四处 JS 短路生效。
6. 选中格白字对比 ≥7:1（#2f2766 底）。
7. 连点翻月/连拖拨盘/快速 stepper 连发各 10 次，无动画堆积、无值跳变、settle 庆祝只在停顿后触发一次。
8. 弹层关闭后 DOM 移除 + 其 rAF/WAAPI 全清理（开关 50 次无节点泄漏）。
9. iOS Safari：底部面板下拉关闭阈值生效；touch-action:none 仅钟面生效，面板可滚动页面不误触。

**规范完。第六节 14 条修正即 Phase 1 规范的最终覆盖层。可直接进 Phase 3。**
