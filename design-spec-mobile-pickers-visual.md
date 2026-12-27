# 移动端 Picker 视觉校准规范（design-spec-mobile-pickers-visual）

- 项目：worktime-calculator（SOFT GLOWWORK V3，单文件 vanilla）
- 范围：移动端（<720px，`nxIsMobile()` 判据 = `window.innerWidth < 720`，index.html:2104）底部动作面板（date/time picker）
- 作者：visual（Phase 1）；落地由前端 Phase 3 执行。本文档不改 index.html。
- 断点基线：CSS 断点 `@media (max-width:719px)`（:808），JS 判据 720，二者一致，规范沿用 **719/720** 为唯一移动分界。
- 全文颜色/曲线**只用既有 CSS 变量**（--picker-*、--primary-rgb、--surface-line、--text-*、--ease-spring/--ease-pop），禁止新增硬编码主题色。

---

## V1 · Sheet 水平定位修复（P0 严重 bug，已核实）

**现状**：`@media (max-width:719px)` 中 `.nx-popover{left:50%!important;right:auto!important;…transform:none}`（:809-810）。
- `left:50%` **无任何水平补偿**（无 `translateX(-50%)`、无 `margin-left`、无 `right` 反约束）。实测结果：390px 屏上 sheet 左缘落在 195px，右半 195px 完全出屏——底部面板整体偏右、只露一半。
- `transform:none`（:810）被 JS `nxSheetAnim` 的 inline `transform:translateY(…)`（:2292-2295）覆盖，且 `nxSheetChrome` 下拉手势实时写 inline `transform:translateY(dy)`（:2321）——**transform 已被动画/手势独占，绝不能用于定位**。

**规范值**：移动端 sheet 定位改为左右双向锁死 + margin 居中，不碰 transform：
```css
@media (max-width:719px){
  .nx-popover{left:0!important;right:0!important;top:auto!important;bottom:0!important;
    margin:0 auto;width:100%;max-width:480px;}
  /* 删除 transform:none 声明（该属性归 JS 动画所有） */
}
```

**验收**：
1. 360/390/480/600 宽（竖屏）打开日期与时间 picker，sheet 均水平居中、左右零溢出；
2. 上滑入场、下拉手势、下滑关闭全程无水平位移；
3. `document.documentElement.scrollWidth === window.innerWidth`，无横向滚动条。

---

## V2 · Sheet 宽度分层（≤480 / 481-719 / 超窄）

**现状**：`width:100%;max-width:480px`（:810）一刀切。
**问题**：480-719px（如大屏手机竖屏、手机横竖混合窗口）sheet 居中悬浮、两侧露出页面，与"底部面板贴边"的视觉语义冲突；≤360px 无降级规则。

**规范值**：

| 区间 | width | max-width | 形态 |
|---|---|---|---|
| ≤360px | 100% | — | 通栏贴边，见 V12 |
| 361-480px | 100% | — | 通栏贴边（现状语义） |
| 481-719px | 100% | 480px | 居中悬浮 sheet，保留 28px 顶圆角 + 底部贴屏（bottom:0 不变） |

```css
@media (max-width:719px){
  .nx-popover{width:100%;max-width:480px;}          /* 481-719 居中悬浮由 margin:0 auto 实现 */
}
@media (max-width:480px){
  .nx-popover{max-width:none;}                       /* 通栏，消灭两侧露缝 */
}
```

**验收**：481-719 区间 sheet 宽 = min(480px, vw)，居中，两侧透出遮罩；≤480 通栏无露缝。

---

## V3 · 内边距与 safe-area（含 viewport-fit=cover 前置条件）

**现状**：`padding:0 16px calc(14px + env(safe-area-inset-bottom))`（:812），但 `<meta viewport>` 无 `viewport-fit=cover`（:5）——**默认 viewport-fit=auto 下 env(safe-area-inset-*) 恒为 0**，现有 safe-area 声明实际从未生效。横屏刘海遮挡左右内容无任何处理。

**规范值**：
1. Phase 3 需给 viewport meta 追加 `viewport-fit=cover`（视觉条款的前置依赖）；
2. 移动端 sheet padding 改为：
```css
padding:0 calc(16px + env(safe-area-inset-right)) calc(14px + env(safe-area-inset-bottom, 0px))
        calc(16px + env(safe-area-inset-left));
```
3. 抓手条负边距同步：`margin:0 calc(-16px - env(safe-area-inset-right)) 0 calc(-16px - env(safe-area-inset-left))`（保持通栏拉伸）；
4. 日历底行/时间 actions 行与底部 padding 之间保持 ≥14px 净空，不得因安全区压缩内容。

**验收**：带刘海机型横屏（刘海在左/右）打开 sheet，左右侧内容不进入刘海区；竖屏底部"完成/确定"距 home indicator ≥10px。

---

## V4 · 圆角、切角与描边

**现状**：移动端 `border-radius:28px 28px 0 0; clip-path:none; border:0; border-top:1px solid var(--picker-border)`（:810-811）；桌面 popover 为 20px 左上切角（:630）。
**问题**：无。切角→顶圆角的形态切换是移动端的正确转译，予以确认并固化。

**规范值**（固化现状，禁止改动）：
- 顶圆角 `28px 28px 0 0`；两底角 0；
- 顶部描边 `1px solid var(--picker-border)`；左右底三边无描边；
- 背景 `var(--picker-bg)` + `backdrop-filter:blur(10px)` 延续桌面（:628）；
- 桌面 20px 切角仅在 ≥720px 生效，移动端 clip-path 必须 none（避免切角与圆角叠加露背景）。

**验收**：切换 6 套主题（violet/mint/sunset/ocean/rose/indigo），顶描边颜色随 --primary 变化，圆角/描边几何不变。

---

## V5 · 背景遮罩（dim 层级）

**现状**：`.nx-pop-mask{background:rgba(36,31,56,.45);backdrop-filter:blur(2px);z-index:54}`（:813-814），颜色硬编码，与 F8 modal-backdrop 相同值。
**问题**：遮罩色未走变量，多主题下永远深紫；且无入场过渡钩子（CSS 有 `transition:opacity .2s`，JS 关闭时手动置 0，:2234）。

**规范值**：
1. 新增变量（派生自 ink 色系，与 modal 一致）：`--picker-mask:rgba(36,31,56,.45)`，遮罩引用之；六主题**不覆写**该值（遮罩统一深墨紫是刻意的品牌层，保持跨主题一致）；
2. dim 层级维持 `.45` + `blur(2px)`：保证 sheet 内容（`--picker-bg` 92% 白玻璃）前景对比不受遮罩明度干扰；
3. 遮罩淡入 200ms / 淡出 220ms（现状 JS 时序 :2235），曲线 `var(--ease-out)`。

**验收**：遮罩下背景正文可辨识但明显退后（对比度主观档"能看见读不了字"）；关闭时遮罩与 sheet 下滑同步消失（sheet 200ms 先行，遮罩 220ms 兜底）。

---

## V6 · 抓手条与"完成"钮

**现状**：handle 高 44px、`i` 条 32×4px 圆角 2px、背景 `var(--surface-line)`（:815-817）；完成钮右浮 `right:8px`，44px 高，`--primary` 文字（:818-819）。
**问题**：抓手条为整行可拖拽（好），但视觉重心 32px 偏窄；完成钮与抓手条同行，视觉层级弱于底部 104×48 确定钮，易误触。

**规范值**：
- 抓手条 `i`：`width:40px;height:5px;border-radius:2.5px;background:var(--picker-dim-2)`（:596，比 surface-line 更明确的可抓暗示），行高 44px 不变；
- 完成钮：`min-width:48px;height:44px;font-size:13px;letter-spacing:.12em;color:var(--primary);font-weight:600`，热区含 padding ≥48×44；hover/active 背景反馈 `var(--picker-dim)`（移动端以 active 态替代 hover）；
- 层级原则：**底部 nx-btn-ok（V10）是唯一主按钮**，完成钮为次级文字钮，不加底色/描边；
- 完成钮与 `i` 条最小间距 ≥24px，避免拖拽手势误触完成。

**验收**：单手拇指（右利手）可触达完成钮；拖拽 `i` 条下拉关闭正常；完成钮 active 时出现 `--picker-dim` 底色。

---

## V7 · 日历网格密度与字号（≤360 降级并入 V12）

**现状**：格 44px 高（:821），7 列 `1fr`，字号 14px mono；周头 10px；翻月钮 48×48（:822）；头部行 `nx-pop-head` 高 48px（:638）。
**问题**：≤360px 上头部一行 = 48+48(双翻月钮)+「今天」(~96px)+「2026年12月」label(13px mono ~90px)，在 320px 内容宽 288px 下挤压；6 行×44px 网格 + 头部使日期 sheet 总高 ~470px，矮屏紧张（溢出条款见 V9）。

**规范值**：
- 格子：`height:44px` 保持（拇指命中下限）；字号 14px 保持；选中态底 `var(--picker-sel)` 白字不动；
- 周头：`font-size:10px;letter-spacing:.1em` 保持，`padding:2px 0 6px`；
- **≤360px**：`.nx-cal-today{padding:0 8px;font-size:10px}`、`.nx-cal-label{font-size:12px}`、`.nx-cal-nav{width:44px;height:44px}`（48 降 44，仍超 44px 拇指下限），确保头部单行不换行；
- 翻月触发动画 200ms `--ease-blade`（:2467-2469 现状）在移动端保持，不做降档。

**验收**：320px 宽下头部一行完整显示「‹ 2026年12月 › 今天」无换行无省略号；42 格全部可见不溢出。

---

## V8 · 钟面直径与读数层次

**现状**：移动端钟面 220×220（:823），桌面 176×176（:686）；readout 32px display 字重 700（:824）；模式徽标 10px mono（:670）；seg 命中区 56×44（:675）。
**问题**：钟面 220px 在 360px 屏占内容宽 67%，两侧仅余 ~54px，单手热区（顶部读数、底部按钮）与钟面拖拽区切换时手指行程大；≤360px 更紧。

**规范值**：
- 基准（361-719px）：钟面 `220px`、readout `32px`、徽标/标题维持现状——读数（32px display）→ 钟面（220px）→ actions（V10）构成三级视觉塔，行距 readout-钟面 4px、钟面-actions 10px；
- **≤360px**：`.nx-dial-face{width:200px;height:200px}`（SVG viewBox 176 坐标系缩放无碍，`.nx-dial-g` transform-origin 用 viewBox 坐标 :695，双端通用），readout 降 28px；
- 秒刻度 `rgba(125,118,153,.4)`（:688）改为 `color-mix(in srgb, var(--text-3) 40%, transparent)` 或补变量 `--picker-tick`，消除唯一硬编码灰；
- 拖拽中指针 `stroke-width:3.4`、knob 白底 `--accent-2` 描边维持（:696-697），拖拽态 `cursor:grabbing` 仅为桌面语义，移动端不依赖。

**验收**：360px 屏上钟面左右各留 ≥60px；拖拽转针 60fps 无跳变；小时/分钟模式切换时刻度透明度对调（:691-694）在移动端同样生效。

---

## V9 · 横屏矮视口：max-height + 内部滚动

**现状**：sheet 无 max-height、无内部滚动。时间 sheet 全高 ≈ 44(handle)+24(title)+16(badge)+64(readout)+220(dial)+52(actions)+24(paddings) ≈ **444px**；日期 sheet ≈ **470px**。横屏手机 vh 常 320-390px——**内容必然溢出且底部按钮被裁掉**。

**规范值**：
```css
@media (max-width:719px){
  .nx-popover{max-height:calc(100dvh - 0px);overflow-y:auto;overscroll-behavior:contain;}
}
@media (max-width:719px) and (max-height:560px){
  .nx-dial-face{width:176px;height:176px;}     /* 回落桌面尺寸 */
  .nx-dial-readout{height:48px;font-size:26px;}
  .nx-cal-cell{height:40px;}
  .nx-pop-actions{height:48px;margin-top:6px;}
}
@media (max-width:719px) and (orientation:landscape){
  padding 增加 env(safe-area-inset-left/right)（V3 已覆盖）
}
```
- 滚动条视觉：`scrollbar-width:none`（内容随拖即可，避免出现显式滚动条破坏玻璃质感）；
- 降档后仍不足时允许内部滚动兜底，actions 行随内容滚动（不做 sticky，保持结构简单）。

**验收**：844×390（iPhone 横屏）打开时间 picker：完整可见确定钮，无外层页面滚动；360×640 日期 sheet 完整显示 6 行网格。

---

## V10 · 底部动作行（现在 / 确定）

**现状**：`.nx-pop-actions` 高 52px（:700）；确定钮移动端 104×48（:825）、底色 `--picker-sel` 白字 12px mono；现在钮 44px 高透明底 `--primary` 文字 11px（:701-703）。
**问题**：两钮基线对齐良好，但移动端"现在"钮无 active 底色反馈（hover 规则移动端不触发）。

**规范值**：
- 确定：`104×48`、`font-size:13px;letter-spacing:.16em`、底 `var(--picker-sel)`；active 时 `::before` 扫入 `var(--primary)`（:709-711 机制沿用，移动端由 :active 触发）；执行期 `busy` 态 opacity .5 + pointer-events none（:706）不变；
- 现在：`min-height:44px`，移动端补 `background:transparent` + `:active{background:var(--picker-dim)}`；
- 两钮最小间距 16px，行内垂直居中；不做通栏大按钮（保持与桌面 popover 的视觉连续性）。

**验收**：点击确定有扫入+flash 白环反馈（:714）；"现在"按下有 dim 底色；拖动钟面后 60ms 内点确定互斥逻辑（:2707）视觉无闪烁。

---

## V11 · 主题变量纪律（6 套色板兼容）

**现状**：--picker-* 定义于 :root（:592-597），六主题只覆写 --primary/--primary-rgb/--primary-dim 等（:355-393），**不覆写 --picker-sel**——mint/sunset 等主题下选中格与确定钮仍是深靛 `#2f2766`。
**问题**：确认钮/选中格与主题主色脱钩，6 套主题观感不一致；但 #2f2766 白字对比 ≈11:1，是刻意的设计锚点。

**规范值**（二选一，Phase 3 定夺，视觉倾向 A）：
- **A（推荐，保守）**：--picker-sel 保持跨主题常量深靛，视为"选中态品牌锚点色"；但从主题推导提升一致性：`--picker-sel:color-mix(in srgb, var(--primary) 38%, #1a1430)`，六主题自动得到同明度域的主色暗版，白字对比仍 ≥7:1（mint #0ca678 混出 ≈#144f3f，对比 8.2:1）；
- B：保持现状常量，文档明示这是有意行为。
- 硬编码清理清单：`.nx-dial-knob{fill:#fff}`（:697）改 `var(--surface-1)`；`.nx-cal-cell.sel{color:#fff}` 保留（选中态语义白）；遮罩见 V5。
- **禁止**在 picker 相关 CSS 新增任何未走变量的颜色字面量。

**验收**：切 6 主题逐一截图对比：确定钮/选中格颜色随主题变化且白字对比 ≥7:1；knob 与玻璃底同色系。

---

## V12 · 超窄屏降级（≤360px，含 ≤320px）

**现状**：无 ≤360 专属规则；361-719 用基准值。
**问题**：320px（iPhone SE 1st/老 Android）内容宽 288px：钟面 220px 可容但四周边距 34px；日历头部拥挤（V7 已覆盖）；readout 32px 与徽标堆叠偏高。

**规范值**：
```css
@media (max-width:719px) and (max-width:360px){
  .nx-popover{padding-left:14px;padding-right:14px;}
  .nx-dial-face{width:200px;height:200px;}
  .nx-dial-readout{font-size:28px;height:56px;}
  .nx-cal-today{padding:0 8px;font-size:10px;}
  .nx-cal-label{font-size:12px;}
  .nx-btn-ok{width:96px;height:46px;}
}
```
- ≤320px 不再单独降档（200px 钟面 < 288px 内容宽仍安全）；若 V9 矮视口与 V12 同时命中，取更小值（层叠顺序：矮视口块写在最后）。

**验收**：320×568 全流程可操作（选日期→选时间→确定），无横向滚动、无文本截断。

---

## V13 · 动效连续性（弹簧语言跨端一致）

**现状**：sheet 上滑 280ms `--ease-pop`（:2294，即 --ease-spring 同值）、下滑 200ms ease-out、抓手回弹 240ms spring（:2329）、遮罩 200ms；桌面弹出 260ms spring + tilt。
**问题**：无结构性问题；但 `transform:none`（:810）声明与 JS inline transform 的"暗覆盖"关系应显式断开（V1），避免未来 CSS 改动踩雷。

**规范值**（固化）：
- 入场：sheet `translateY(100%)→0` 280ms `--ease-pop`；遮罩同步淡入 200ms；
- 退场：sheet `→translateY(100%)` 200ms ease-out 先行，遮罩 220ms 兜底；
- 下拉手势：跟手无缓动；释放回弹 240ms `--ease-pop`；阈值 >120px 或 >0.5px/ms（:2327）不变；
- `prefers-reduced-motion`：全部动画由 JS REDUCED 短路（:2290），CSS 侧 `.nx-popover{transform:none!important}`（:837）保持——**注意该 !important 只应存在于 RM 块内**。

**验收**：RM 开启时打开/关闭无位移、无过渡；正常模式下三段动效节奏与桌面 popover 弹簧一致。

---

## V14 · 暗色/未来皮肤预留

**现状**：全站仅浅色皮肤；--picker-bg 硬为 92% 白。
**规范值**：
- picker 全部颜色已（或按本规范 V5/V8/V11 后）收敛为变量：--picker-bg/border/shadow/dim/dim-2/sel/mask/tick；
- 未来暗色主题只需在 `body[data-theme="dark"]` 覆写该组变量，picker 组件零改动；
- 明确避免：组件 CSS 内出现 `#fff`（保留选中态白字例外）以外的颜色字面量。

**验收**：代码审查 —— `grep -n '#[0-9a-fA-F]\{3,6\}'` 在 picker 区段仅剩 V11 白名单项。

---

## 附：优先级与依赖

| 条款 | 级别 | 依赖 |
|---|---|---|
| V1 定位修复 | P0 bug | 无 |
| V9 矮视口溢出 | P0 | V1（同块 CSS） |
| V3 safe-area | P1 | viewport-fit=cover（HTML 改动，需 Phase 3 批准） |
| V2 宽度分层 | P1 | V1 |
| V7/V8/V12 密度降级 | P1 | 无 |
| V10/V13 | P2 | 无 |
| V5/V11/V14 变量治理 | P2 | color-mix 兼容性确认（目标浏览器基线） |

行号引用均基于当前 index.html（3219 行版本）。
