# 移动端 Picker 体验规范（design-spec-mobile-pickers-ux）

- 项目：worktime-calculator（SOFT GLOWWORK V3，单文件 vanilla）
- 作者：ux（Phase 2）；落地由前端 Phase 3 执行。本文档只读 index.html，不改代码。
- 移动分界：`nxIsMobile()` = `window.innerWidth < 720`（:2104），CSS 断点 719px，与视觉规范一致。
- 行号引用基于当前 index.html（3219 行版本）。
- **与 V 条款分工**：几何/颜色/字号归 V 条款，本文档只写**交互行为、焦点、手势、生命周期**。同题条款用「⇄ V#」交叉引用，不重复给视觉值。
- **铁律**：所有条款仅限 `<720px` 分支生效；桌面 popover（无遮罩、外点关闭、Tab 移出关闭、tilt、260ms 弹簧）行为零改动。

---

## M1 · 背景滚动锁定（P1，用户已反馈"背景可滚动/橡皮筋抖动"）

**现状**：`nxLayerOpen` 只加 `body.nx-picker-open`（:2211），该 class 仅做环境降档/动画暂停（:791-793），**无任何滚动锁定**。移动端 sheet 是 `position:fixed` 挂 body（:2210），背景页面在遮罩下仍可滚动；iOS Safari 上 `overflow:hidden` 对 body 橡皮筋不完全生效。

**修正方案**（position:fixed + 滚动位置备忘，不引入 touchmove preventDefault）：
1. **禁止**在 document 上做 `touchmove` preventDefault——V9 已让 sheet 自身 `overflow-y:auto`，全局拦截会杀死日历/矮视口内部滚动；且钟面 `.nx-dial-face` 已有 `touch-action:none`（:686），无需额外处理。
2. 在 `nxLayerOpen` 移动分支（:2227 `if (nxIsMobile())` 内，创建 mask 之前）：
```js
// 伪代码（Phase 3 落地）
const y = window.scrollY;
document.body.style.top = (-y) + 'px';
document.body.classList.add('nx-scroll-lock');   // 新 class，不复用 nx-picker-open（后者双端共用）
```
3. CSS（只放移动媒体查询内，桌面零波及）：
```css
@media (max-width:719px){
  body.nx-scroll-lock{position:fixed;left:0;right:0;width:100%;overflow:hidden;}
}
```
4. 恢复时机：**不要**在 `nxLayerClose`（:2252）立即还原——此时 sheet 正在 200ms 下滑（:2259），背景若瞬移会在遮罩下跳动。在移动分支 cleanup 里仿照 mask 移除的 220ms 时序（:2235）：
```js
nxLayer.cleanup.push(() => {
  const y = -parseFloat(document.body.style.top || '0') || 0;
  setTimeout(() => {
    document.body.classList.remove('nx-scroll-lock');
    document.body.style.top = '';
    window.scrollTo(0, y);
  }, 220);
});
```
   注意 `nxLayerClose` 先清空 `rec.cleanup` 再执行（:2250-2251），push 进 cleanup 的恢复逻辑会照常运行；REDUCED 路径 `finish()` 立即移除 pop（:2258），220ms 延迟对 RM 用户可接受（无位移，仅延迟还原），或 RM 下改为 0ms——建议 `const D = REDUCED ? 0 : 220`。
5. `nx-picker-open` 保持双端共用不变（:2211/:2252 不动），滚动锁定走独立 class，避免桌面行为改变。

**验收**：
1. iOS Safari / Android Chrome 打开日期与时间 picker，拖动遮罩区背景页面零位移、无橡皮筋抖动；
2. 页面先滚到中部（如 history 区可见）再打开 picker，选完关闭后滚动位置精确还原（误差 0px）；
3. 矮视口（V9 内部滚动生效时）sheet 内部可正常滚动，滚动到边界不带动背景（`overscroll-behavior:contain` 由 V9 提供）；
4. ≥720px 桌面全程 body 无 `nx-scroll-lock`，滚动行为与改前逐帧一致。

---

## M2 · 触控命中区（P1）

**现状与修正**（视觉值 ⇄ V6/V7/V12，本文只定命中下限）：

| 目标 | 现状行号 | 现状 | 判定 | 修正 |
|---|---|---|---|---|
| `.nx-step-btn` | :718 | 宽 40px | **不达标**（<44px） | `@media (max-width:719px){.nx-step-btn{min-width:44px;}}`；stepper 总高 52px（:717）不变，加宽不破版 |
| `.nx-cal-cell` | :653-654, :821 | 宽 100%（7×1fr）×高 44px | 320px 屏约 41px 宽，略低于 44 | **接受并固化**：格间无 gap 是刻意密排，误触后果可逆（重选即可，Nielsen 可逆性）；44px 高 + `:active{scale(.95)}` 反馈（:659）兜底。**禁止加 gap**（会破坏 V7 网格与 V12 降级算式） |
| `.nx-pop-handle` | :815-816 | 整行高 44px + `touch-action:none` | 达标 | 固化；可点区 = 整行宽度（不只 `i` 条），已满足 |
| `.nx-pop-mask` | :2232 | 全屏 pointerdown 关闭 | 达标 | 固化 |
| `.nx-cal-today` | :645-646 | min-height 40px | **不达标** | `@media (max-width:719px){.nx-cal-today{min-height:44px;}}`（宽 ~96px 已足够，只补高度） |
| `.nx-cal-nav` | :822 | 48×48（≤360 降 44，⇄V7） | 达标 | 固化 |
| `.nx-dial-seg` | :675 | min 56×44 | 达标 | 固化 |
| `.nx-pop-done` | :818 | min-width 44×44 | ⇄V6 提升为 ≥48×44 | 按 V6 执行 |
| `.nx-btn-now` / `.nx-btn-ok` | :701/:825 | 44 / 104×48 | 达标（⇄V10/V12） | 固化 |

**验收**：DevKit 触控模拟下逐元素量热区 ≥44×44（nx-cal-cell 例外豁免，记录 320px 实测值）；拖拽把手从 `i` 条左右 ±80px 范围内起手均能触发下拉。

---

## M3 · 下拉关闭手势与遮罩联动（P1）

**现状**：handle pointermove 只写 sheet 的 inline `transform:translateY(dy)`（:2318-2322），遮罩 opacity 恒 .45（只在关闭 cleanup 置 0，:2234）——拖动全程遮罩纹丝不动，释放关闭时遮罩从 .45 直接淡出，与 sheet 位移脱节。

**修正方案**：
1. **遮罩跟手淡出**：在 pointermove（:2318）内同步：
```js
const mask = document.querySelector('.nx-pop-mask');
if (mask) mask.style.opacity = String(Math.max(0, 0.45 * (1 - dy / 240)));
```
   （240px ≈ 全程位移标尺，与关闭阈值同量级；⇄V5 遮罩基准 .45。）
2. **未达阈值回弹时恢复遮罩**：在 `up()` 的 else 分支（:2328-2332）将 `mask.style.opacity = ''`——CSS 已有 `transition:opacity .2s`（:814），置空即平滑回 .45，无需手写动画。
3. **pointerup 可靠性**：`setPointerCapture`（:2315）已保证 pointerup/pointercapture 在 handle 外释放也能送达，pointerup+pointercancel 已挂（:2334-2335）。**补一个缺口**：handle 缺 `lostpointercapture` 兜底（stepper 有，:2860），补：
```js
handle.addEventListener('lostpointercapture', up);
```
   防浏览器中途回收 capture 导致 `dragging` 卡 true、sheet 停在半途。
4. **关闭阈值维持** `dy>120px || v>0.5px/ms`（:2327）不变：矮视口横屏 sheet 高 ~390px 时 120px ≈ 31% 屏高，仍在直觉区间；⇄V13 动效时序。不做相对阈值（避免为边际机型引入新参数）。

**验收**：拖 sheet 下拉 120px 全程，遮罩透明度随位移线性变浅至 ≈0.22；松手回弹，遮罩 200ms 平滑回 .45；拖到一半松手在 handle 区域外（如屏幕中上部），关闭/回弹行为与松手在 handle 上完全一致；连续 20 次快速拖动无一次卡死。

---

## M4 · 钟面"点按 vs 误触"区分（P1）

**现状**：`dialWrap` pointerdown 立即 `handleAngle(angOf(e))`（:2697-2702），且 **pointerdown 命中的是拨盘正方形边界**——`.nx-dial-wrap` 无内边距约束，220px 方盒四角在圆外，点角落会算出对角角度、指针瞬间甩 180°。

**修正方案**：
1. **圆外 dead-zone**：pointerdown 先做半径判定，圆外不启动拖拽/跳角：
```js
dialWrap.addEventListener('pointerdown', e => {
  if (nowLock) return;
  const r = svg.getBoundingClientRect();
  const dx = e.clientX - (r.left + r.width / 2);
  const dy2 = e.clientY - (r.top + r.height / 2);
  if (Math.hypot(dx, dy2) > r.width / 2 * 1.08) return;   // 圆外 ~8% 容差，忽略
  try { dialWrap.setPointerCapture(e.pointerId); } catch(_) {}
  dragging = true;
  handleAngle(angOf(e));
});
```
2. **点按即设值保留**：轻点刻度跳转到该时刻是钟面 picker 的通用心智（iOS 时钟同款），**不做** 200ms 抬手确认——会引入延迟感。误触风险由 (1) 的圆外判定 + `touch-action:none`（:686，拨盘上起手的页面滚动本就不会发生）双重收敛。
3. **stepper 连点**：现状正确，固化——pointerdown 单步 bump（:2853-2855），touch 产生的 click `e.detail===1` 被 `if (e.detail !== 0) return`（:2861）挡住不重复计步；按住 400ms 连发 + 抬手 stop（:2855-2859）双端一致。Phase 3 **不得**给 stepper 加 touch 专属延迟。
4. 拖拽结束后 `confirmReadyAt = +60ms` 互斥（:2707，⇄V10）防止松手惯性误触确定，固化。

**验收**：点按钟面四角（圆外），指针零反应；点按圆内任意刻度即时跳转（含 11→12、12→1 边界）；1 秒内连点 stepper 同一按钮 5 次，数值步进恰 5；拖动中手指滑出圆外，指针继续跟手（capture 生效，不中断）。

---

## M5 · 关闭路径与焦点还原完整性（P0）

**现状**：三条关闭路径（①遮罩点按 :2232、②handle 下拉 :2327、③完成钮 :2311）都汇入 `nxLayerClose` ✓。但**选中/确定路径之外的所有关闭都没有焦点还原**：`nxLayerClose` 只复位 `aria-expanded`（:2254-2256），不 focus trigger——经遮罩/下拉/完成钮关闭后焦点落在被移除元素上，SR 用户与键盘用户丢失位置。日期 `pick()`（:2489）与时间 `confirmDial()`（:2783）各自显式 `trigger.focus()` ✓，但其余路径全缺口。Esc 路径双端保留（移动端蓝牙键盘可用；`stopPropagation` :2414/:2633 防误关 modal，:2060 全局 Esc 已避让）。

**修正方案**：在 `nxLayerClose`（:2256 之后、`finish` 定义之前）插入，**仅移动分支**：
```js
if (nxIsMobile() && trigger &&
    (!document.activeElement || pop.contains(document.activeElement))) {
  trigger.focus({ preventScroll: true });
}
```
- 条件保证不会覆盖 pick()/confirmDial() 的显式 focus（它们在 `nxLayerClose()` **之后**才调用 focus，此时 activeElement 已不在 pop 内）；`preventScroll:true` 防止 M1 的 position:fixed 备忘被滚动破坏。
- 桌面不加（外点关闭/Tab 移出关闭的焦点本就在外部，改动会破坏桌面行为）。

**验收**：
1. 移动端三路径（遮罩/下拉/完成钮）关闭后，`document.activeElement === 对应 trigger`，VoiceOver/TalkBack 朗读点回到触发器；
2. 选日期（pick 路径）关闭后焦点仍在 date trigger（不被本条款双重覆盖，播报不重复）；
3. 桌面 Tab 移出弹层自动关闭后焦点行为与改前一致（回归测试）；
4. `nxTriggerCooldown`（:2204/:2487/:2781）在触发器 click 处确有检查（若 Phase 3 发现缺失，按 140ms 防连点补上，属缺陷修复非行为变更）。

---

## M6 · 旋转 / 跨断点 / dvh 兼容（P0）

**现状**：popover 定位只在打开时算一次（`nxPlacePop` :2239），无任何 resize/orientationchange 监听（全文件仅 canvas 重绘监听 :1845/:2998）。两类事故：
- **跨断点翻转**：竖屏（<720）开着 sheet → 横屏（≥720），同一 DOM 瞬间落入桌面 CSS 分支（切角 popover、遮罩 display:none 但 DOM 还在），出现"切角+抓手条+无遮罩"的杂交态；
- **桌面旋转/缩放窗口**：popover 锚定坐标过期，浮层飘到与触发器无关的位置。

**修正方案**：
1. **打开时记录形态**：`nxLayerOpen` 里 `nxLayer.openedAsMobile = nxIsMobile();`
2. **resize 监听**（全局一次，挂 `nxLayer.cleanup` 惰性绑定或常驻，常驻更简单）：
```js
window.addEventListener('resize', () => {
  if (!nxLayer.pop) return;
  if (nxLayer.openedAsMobile !== nxIsMobile()) { nxLayerClose(); return; }   // 跨断点：直接关，不动画迁移
  if (!nxLayer.openedAsMobile && !REDUCED) nxPlacePop(nxLayer.pop, nxLayer.trigger);  // 桌面重锚
});
```
   - 移动 sheet 不需要重锚（V1 定位全靠 left/right/bottom 锁定，视口变化自动跟随）；跨断点关闭是唯一确定性行为，不做"sheet 平滑变形"这种过度工程。
   - 桌面 resize 重锚 = 现 `nxPlacePop` 原样重跑，行为与"关了重开"等价，属于缺陷修复而非桌面行为变更（旋转/缩放窗口本就无解，现全靠运气）。
3. **dvh 兼容**（⇄V9 前置）：
```css
@media (max-width:719px){ .nx-popover{max-height:100vh;} }
@supports (height:100dvh){
  @media (max-width:719px){ .nx-popover{max-height:100dvh;} }
}
```
   兜底：iOS 15.4 以下无 dvh 时 100vh 在地址栏收缩态会溢出，配合本块 JS：visualViewport resize 时若 `pop.offsetHeight > window.innerHeight` 则临时 `pop.style.maxHeight = innerHeight + 'px'`（关闭时清空，push 进 cleanup）。
4. 打开 picker 期间旋转到横屏（仍在 <720，如 640×360）：V9 内部滚动生效，无 JS 介入；验收确认即可。

**验收**：
1. 竖屏打开时间 picker → 旋转横屏（>720 设备/模拟器）：弹层立即关闭、无杂交态、`nx-pop-mask` DOM 已移除；
2. 桌面打开日期 popover → 缩放窗口/旋转：popover 始终锚在 trigger 下方 10px，右溢翻转正常；
3. iPhone 横屏（844×390）打开时间 picker：确定钮完整可见（⇄V9 验收）；旧 iOS（<15.4 UA 模拟）无溢出。

---

## M7 · reduced-motion 下的手势反馈（P1）

**现状**：RM 下 `nxSheetAnim` 直接短路（:2290），但 handle 拖拽的 pointermove **仍然写 inline transform**（:2321）——RM 块里 `.nx-popover{transform:none!important}`（:837）会覆盖它，结果：RM 用户拖把手，sheet 纹丝不动，突然过阈值直接消失。关闭本身可靠，但拖动中**零反馈**违反"状态可见"启发式。

**修正方案**：
1. pointermove 写 transform 前判 RM：`if (!REDUCED) nxLayer.pop.style.transform = ...`（跳过无效写入）；
2. RM 下用**遮罩透明度跟手**作为替代反馈（M3 第 1 条的 mask opacity 逻辑保留，opacity 渐变不在 RM 禁用范围）：即 RM 拖动时 sheet 不动、遮罩变浅，过阈值瞬时关闭（`nxLayerClose` → REDUCED `finish()` 立即移除，:2258）；
3. `up()` 的回弹分支（:2328-2332）同样包 `if (!REDUCED)`，RM 下低于阈值直接复位 mask opacity（M3 第 2 条）；
4. RM 块的 `transform:none!important`（:837）**维持现状**，不得为手势开特例（⇄V13 亦强调该 !important 只在 RM 块内）。

**验收**：系统开启"减弱动态效果"：拖把手 sheet 静止、遮罩随位移变浅；>120px 松手立即关闭（无 200ms 下滑）；<120px 松手遮罩即刻恢复；打开/关闭无任何位移动画。

---

## M8 · 对话框语义与初始焦点（P2，审计确认条款）

**现状核实（修正任务前提）**：两个 picker 创建时**均已带** `role="dialog"` + `aria-modal="true"` + `aria-label`（date :2393-2395，time :2600-2602），移动端 `nx-pop-mask` 有 `aria-hidden="true"`（:2230），初始焦点显式落网格/slider（:2535/:2790），Tab 循环由 `nxTrap` 兜住（:2354-2366）。**底部 sheet 形态下 dialog 语义已完整，不缺**。

**残余缺口与固化要求**：
1. **初始焦点目标在移动端的适配**：`grid.focus()`（:2535）在移动端把焦点圈画在日历网格（`.kb` 键盘框 :664）——触屏设备上出现键盘框会与首次触摸混淆。修正：初始 focus 仅在**非纯触屏或存在键盘焦点可能性时**画 `.kb` 圈；最简落地：移动端初始焦点改为落到 **handle 的完成钮**（可 Tab 进入、语义明确、位置在拇指区）：
```js
if (nxIsMobile()) setTimeout(() => pop.querySelector('.nx-pop-done').focus(), 0);
else setTimeout(() => grid.focus(), 0);
```
   时间 picker 同理：移动端焦点落 `.nx-pop-done`，桌面维持 `dialWrap.focus()`（:2790）。时间 picker 的 slider 触屏操作不依赖焦点（pointer 事件直驱），无功能损失；TalkBack 用户仍可滑到 slider 正常调节（aria-valuetext 已同步 :2656-2658）。
2. `nxTrap` 的可聚焦元素过滤含 `offsetParent !== null`（:2358）——V9 给 `.nx-popover` 加 `overflow-y:auto` 后该判定仍成立（overflow 不产生 offsetParent 变化），确认无需改。
3. aria-modal=true 下背景内容读屏屏蔽由 SR 自行处理，**不**额外给 `#calc` 等加 aria-hidden（会破坏关闭后还原且收益为零）。

**验收**：VoiceOver 打开时间 picker，朗读点落"完成"钮；滑到 slider 调节后 aria-valuetext 实时播报；Tab 在弹层内循环不出界；关闭后朗读点回 trigger（⇄M5）。

---

## M9 · 双击缩放 / 输入聚焦缩放（P2，审计评估条款）

**现状评估**：
- **input 聚焦缩放（iOS <16px font-size 自动放大）**：无风险。弹层内没有任何 `<input>`；主表单的 `.nx-step-edit` 字号 22px（:729）≥16px；日期/时间原生 input 已隐藏（:603-604）。**无需处理，固化结论**。
- **双击缩放**：`<meta viewport>` 有 `width=device-width`（:5），现代浏览器已消除 300ms 点击延迟，但 **iOS Safari 的双击缩放仍然生效**于未声明 `touch-action` 的元素。高风险点：stepper 连点（M4-3 的合法高频操作会触发页面双击缩放！）、日历连续选两天、确定/现在钮快速二连。

**修正方案**：移动媒体查询内批量声明：
```css
@media (max-width:719px){
  .nx-trigger,.nx-step-btn,.nx-step-val,.nx-cal-cell,.nx-cal-nav,.nx-cal-today,
  .nx-dial-seg,.nx-btn-now,.nx-btn-ok,.nx-pop-done,.nx-pop-handle{touch-action:manipulation;}
}
```
- **不得**加到 `.nx-popover` 容器（V9 需要其内部 `pan-y` 滚动）；
- `.nx-dial-face` 维持 `touch-action:none`（:686，none 已涵盖 manipulation 的效果，且语义更强）；
- `.nx-pop-handle` 维持 none（:816）——上表给它加 manipulation 是给完成钮子元素兜底，none 在父级已阻断，Phase 3 二选一即可（推荐只保留 :816 的 none，完成钮继承无碍）；
- 桌面 pointer:fine 下 manipulation 无副作用，但为守住"桌面零改动"铁律仍收入移动媒体查询内。

**验收**：iOS Safari 1 秒内双击 stepper「+」5 组：数值步进 10、页面缩放比例恒 1；双击日历同一格不触发缩放；捏合缩放（pinch）不受影响（用户仍可整体缩放页面，manipulation 只禁双击）。

---

## 附 A · 优先级与依赖

| 条款 | 级别 | 类型 | 依赖 |
|---|---|---|---|
| M5 关闭焦点还原 | P0 | JS（nxLayerClose + 移动守卫） | 无 |
| M6 旋转/跨断点/dvh | P0 | JS resize + CSS @supports | V9（dvh 声明合并写入同一块） |
| M1 滚动锁定 | P1 | JS 备忘 + CSS 独立 class | 无（恢复时序对齐 V5 遮罩 220ms） |
| M2 命中区 | P1 | CSS（3 处 min 尺寸） | V6/V7（交叉值以 V 为准） |
| M3 拖拽-遮罩联动 | P1 | JS（pointermove/up） | V5（遮罩基准 .45） |
| M4 点按区分 | P1 | JS（dial pointerdown 守卫） | 无 |
| M7 RM 手势反馈 | P1 | JS（REDUCED 守卫） | V13（RM 块不动） |
| M8 焦点落点 | P2 | JS（初始 focus 分支） | 无 |
| M9 双击缩放 | P2 | CSS（touch-action 批量） | 无 |

## 附 B · 桌面零改动回归清单（Phase 3 提测必跑）

1. ≥720px 打开日期/时间 popover：260ms 弹簧、锚点涟漪、tilt（≥1024）、外点关闭、Tab 移出关闭、Esc 关闭，逐项与改前一致；
2. `nx-picker-open` class 在桌面打开时仍被添加/移除（:2211/:2252 未改），env 降档/动画暂停照旧；
3. `nxPlacePop` 仅桌面调用路径行为不变（M6 新增的 resize 重锚是新增触发时机，定位算法未动）；
4. `nxLayerClose` 的桌面分支（:2260-2262 关闭镜像 140ms）未插入任何移动守卫以外的代码；
5. RM 桌面：动画短路路径（:2258/:2290）不变。

## 附 C · 与 V 条款交叉索引

| 本条款 | 关联 V 条款 | 分工 |
|---|---|---|
| M1 | V9（overscroll-behavior/内部滚动） | V 管容器滚动几何，M 管背景锁定与还原 |
| M2 | V6/V7/V12 | V 管视觉尺寸降档，M 管命中下限与豁免判定 |
| M3 | V5（遮罩色/时序）、V13（手势阈值） | M 管遮罩跟手联动与 capture 兜底 |
| M4 | V8（钟面尺寸）、V10（60ms 互斥） | M 管 pointerdown 守卫与连点语义 |
| M5 | — | M 独有 |
| M6 | V1（定位）、V9（max-height） | M 管 JS 生命周期与 dvh 兜底 |
| M7 | V13（RM !important 归属） | M 管 RM 下手势替代反馈 |
| M8 | — | M 独有（确认 role/aria-modal 已达标） |
| M9 | V3（viewport-fit=cover 前置） | V 管安全区，M 管 touch-action |
