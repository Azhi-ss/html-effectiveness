# 9 大类模式详解

本文档对应 SKILL.md 中"9 大类模式速查"。每条都按这个顺序展开：

1. **何时用** — 场景识别
2. **空间形状** — 这种内容为什么不适合 markdown
3. **HTML 骨架** — 关键 DOM 结构
4. **关键代码** — 不平凡的 CSS/JS 片段（可直接粘贴）

通用 CSS baseline 见 [style-baseline.md](style-baseline.md)，下面所有片段假设 baseline 已注入。

---

## 01 探索与规划（Exploration & Planning）

### 01.1 三方案对比（code approaches）

**何时用**：用户问"这事怎么做？"且有 2-4 种合理实现路径，每种各有取舍。**典型触发词**："compare implementations / which approach / 怎么实现 / 几种方案"。

**空间形状**：每个方案 = 一个完整代码块 + 一张 Pro/Con 表 + 一行指标（bundle/可测试性/SSR/复用）。三个方案要**并排**才能比较，markdown 只能上下堆。

**HTML 骨架**：

```html
<div class="approaches">
  <article class="approach">
    <header><span class="tag">Approach 1</span><h2>Inline useEffect</h2></header>
    <pre><code>...实际可运行的最小代码...</code></pre>
    <table class="proscons">
      <thead><tr><th>Pro</th><th>Con</th></tr></thead>
      <tbody>
        <tr><td>Zero new abstractions</td><td>Logic duplicated</td></tr>
      </tbody>
    </table>
    <footer class="metrics">
      <span>Bundle <b>+0 kb</b></span>
      <span>Test <b>medium</b></span>
      <span>Reuse <b>low</b></span>
      <span>SSR <b>yes</b></span>
    </footer>
  </article>
  <!-- 重复 2-3 次 -->
</div>
```

**关键 CSS**：

```css
.approaches { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.approach { display: flex; flex-direction: column; gap: 16px;
            padding: 20px; border: 1px solid var(--gray-300);
            border-radius: 12px; background: var(--white); }
.approach pre { flex: 1; max-height: 360px; overflow: auto; }
.proscons td:first-child { color: var(--success); }
.proscons td:last-child  { color: var(--danger); }
.metrics { display: flex; gap: 16px; flex-wrap: wrap;
           font-size: 13px; color: var(--gray-700); }
.metrics b { color: var(--slate); }
```

> 完整模板见 [templates/visual-comparison.html](templates/visual-comparison.html)。

---

### 01.2 视觉设计方向（visual design directions）

**何时用**：用户要 UI 但只能描述感觉（"我想要简洁但有点温度"）。给 4 种风格让他指。

**空间形状**：4 个真实渲染的卡片（不是描述！）+ 每张一行风格说明 + 顶栏 light/dark 切换。

**HTML 骨架**：

```html
<header class="bar">
  <span>设计方向探索</span>
  <div class="theme-toggle">
    <button data-theme="light" class="active">Light</button>
    <button data-theme="dark">Dark</button>
  </div>
</header>
<div class="directions" data-theme="light">
  <figure>
    <span class="badge">A — Minimal</span>
    <div class="render"><!-- 真实渲染的空状态 --></div>
    <figcaption>Pure typography, single quiet action.</figcaption>
  </figure>
  <!-- B / C / D -->
</div>
```

**关键 JS**（light/dark 切换）：

```js
document.querySelectorAll('.theme-toggle button').forEach(b => {
  b.onclick = () => {
    document.querySelectorAll('.theme-toggle button').forEach(x => x.classList.remove('active'));
    b.classList.add('active');
    document.querySelector('.directions').dataset.theme = b.dataset.theme;
  };
});
```

```css
.directions[data-theme="dark"] { background: #141413; color: #FAF9F5; }
.directions { display: grid; grid-template-columns: repeat(2, 1fr); gap: 32px; }
.render { aspect-ratio: 4/3; padding: 32px; border-radius: 12px;
          background: var(--ivory); display: flex; align-items: center;
          justify-content: center; flex-direction: column; }
```

---

### 01.3 实现计划（implementation plan）

**何时用**：方案选定后要落地的"工程版 RFC"——多周工作、跨多包、有数据流变化、要交给评审。

**空间形状**：六块固定区域：
1. **元信息条**：effort / 涉及包数 / 新表 / feature flag
2. **里程碑**：4 段时间线，每段一段说明
3. **数据流**：SVG 框图（实线=请求/响应，虚线=fan-out）
4. **Mockups**：内联渲染的 UI 草图（不要图片，用 HTML 画）
5. **关键代码**：1-2 段最容易做错的代码（migration、optimistic mutation）
6. **风险表**：Risk / Severity / Mitigation 三列
7. **开放问题**：每个问题写出"和谁、何时决定"

**HTML 骨架**：

```html
<header class="meta">
  <h1>Implementation plan — Comment threads on task cards</h1>
  <dl class="meta-grid">
    <div><dt>Effort</dt><dd>~2 weeks</dd></div>
    <div><dt>Surfaces touched</dt><dd>3 packages</dd></div>
    <div><dt>New tables</dt><dd>2</dd></div>
    <div><dt>Feature flag</dt><dd><code>task_comments_v1</code></dd></div>
  </dl>
</header>

<section class="step"><span class="step-no">01</span>
  <h2>Milestones</h2>
  <ol class="timeline">
    <li><time>Week 1 · Mon–Tue</time><h3>Schema & API contract</h3><p>...</p></li>
    <!-- 4 段 -->
  </ol>
</section>

<section class="step"><span class="step-no">02</span>
  <h2>Data flow</h2>
  <svg viewBox="0 0 800 320">
    <!-- 节点用 <rect>+<text>，箭头用 <path stroke-dasharray="4 4"> -->
  </svg>
</section>

<section class="step"><span class="step-no">03</span>
  <h2>Mockups</h2>
  <div class="mockups"><!-- 用 HTML 直接画 UI --></div>
</section>

<section class="step"><span class="step-no">04</span>
  <h2>Key code</h2>
  <details open><summary>migrations/0042_comments.sql</summary>
    <pre><code>create table comments (...)</code></pre>
  </details>
</section>

<section class="step"><span class="step-no">05</span>
  <h2>Risks &amp; mitigations</h2>
  <table class="risks">
    <thead><tr><th>Risk</th><th>Sev</th><th>Mitigation</th></tr></thead>
    <tbody>
      <tr><td>...</td><td><span class="sev high">HIGH</span></td><td>...</td></tr>
    </tbody>
  </table>
</section>

<section class="step"><span class="step-no">06</span>
  <h2>Open questions</h2>
  <article class="oq">
    <h3>Do we allow editing, or only delete-and-repost?</h3>
    <p>...</p>
    <p class="decide">Decide with · design, before slice 2</p>
  </article>
</section>
```

> 完整模板见 [templates/implementation-plan.html](templates/implementation-plan.html)。

---

## 02 代码评审与理解（Code Review & Understanding）

### 02.1 PR 评审（reviewer 视角）

**何时用**：agent 看完一个 PR，要给评审者**指出问题、定位风险、决定细看哪些文件**。比 GitHub PR 页更紧凑，把 LLM 的判断（safe / worth-a-look / needs-attention）融进 UI。

**空间形状**：
- 顶部：一句话总结 + 文件风险地图（每文件一个圆点，颜色=风险）
- 文件列表：每文件折叠为一个区块；标题有 risk badge + diff 行数；展开看带行号 diff
- 行号 diff 必须在浏览器里**等宽对齐**

**关键 CSS**（diff 行号）：

```css
.diff { font-family: var(--font-mono); font-size: 12.5px; line-height: 1.55; }
.diff .line { display: grid; grid-template-columns: 56px 1fr; gap: 0; }
.diff .ln { color: var(--gray-500); padding: 0 12px; text-align: right;
            background: var(--gray-100); user-select: none; }
.diff .added   { background: rgba(120, 140, 93, 0.12); }
.diff .removed { background: rgba(176, 74, 74, 0.10); }
.risk-dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; }
.risk-dot.safe       { background: var(--success); }
.risk-dot.worth      { background: var(--warning); }
.risk-dot.needs-attn { background: var(--danger); }
```

**风险地图布局**：把每个文件画成一个**圆点**，根据风险给颜色 + 大小可选体现 LOC：

```html
<svg class="risk-map" viewBox="0 0 600 120">
  <g><circle cx="60"  cy="60" r="14" class="needs-attn" />
     <text x="60" y="95" text-anchor="middle">useOptimisticTasks.ts</text></g>
  <g><circle cx="160" cy="60" r="20" class="worth" />
     <text x="160" y="95" text-anchor="middle">TaskList.tsx</text></g>
  <!-- ... -->
</svg>
```

---

### 02.2 PR 写作（author 视角）

**何时用**：agent 帮作者**给评审者写 PR 描述**——动机、Before/After、文件分组、focus areas、test plan、rollout。和 02.1 不同：这是作者的解释，不是评审的判断。

**空间形状**：
1. **TL;DR 块**：1-2 段
2. **Why**：上下文、为什么之前的做法不行
3. **Before / After 双列**：4 条 vs 4 条
4. **File-by-file**：按"建议的阅读顺序"排（不是字母序）
5. **Where to focus**：编号 1/2/3，每条说"看这里因为什么"
6. **Test plan**：unit / integration / staging load / manual 四组
7. **Rollout**：Day 0 / Day 2 / Day 4 阶梯

**HTML 骨架**：

```html
<aside class="tldr">
  <strong>TL;DR</strong>
  <p>Notification sends were inline... moved to pg-boss queue, p99 1.4s → 180ms.</p>
</aside>

<section class="before-after">
  <div><h3>Before</h3>
    <ul><li>Sends run inline in mutation handler</li>...</ul></div>
  <div><h3>After</h3>
    <ul><li>Handler enqueues, returns</li>...</ul></div>
</section>

<section class="files">
  <details open>
    <summary><code>packages/notify/src/worker.ts</code>
      <span class="badge new">new +126</span></summary>
    <p>The heart of the PR...</p>
    <pre><code>...</code></pre>
  </details>
  <!-- ordered for reading -->
</section>

<section class="focus">
  <h2>Where to focus your review</h2>
  <ol>
    <li><strong>The retry / dead-letter boundary</strong>
      <p><code>worker.ts:31–44</code>. If this logic is wrong we either retry forever or drop messages.</p></li>
  </ol>
</section>

<section class="rollout">
  <ol class="ramp">
    <li><b>Day 0</b><span class="pct">internal</span>Acme team only.</li>
    <li><b>Day 2</b><span class="pct">10%</span>Random sample.</li>
    <li><b>Day 4</b><span class="pct">100%</span>Ramp fully.</li>
  </ol>
</section>
```

> 完整模板见 [templates/pr-writeup.html](templates/pr-writeup.html)。

---

### 02.3 模块图（module map / code understanding）

**何时用**：用户问"X 怎么工作？"或"这个包做什么？"。要把"调用栈+源码片段+模块依赖"组合成一个可阅读的图。

**空间形状**：
- 顶部：请求路径 SVG（盒子+箭头），高亮 hot path
- 下方：编号 1/2/3/4/5 的 callstack，每步：
  - 文件名 + 行号
  - 一段中文/英文说明这步在做什么
  - `<details>` 折叠"显示源码"

**关键 CSS**：

```css
.callstack li { display: grid; grid-template-columns: 32px 1fr; gap: 16px;
                margin-bottom: 24px; }
.callstack .num { width: 32px; height: 32px; border-radius: 50%;
                  background: var(--clay); color: white; display: grid;
                  place-items: center; font-weight: 600; }
.callstack .file { font-family: var(--font-mono); font-size: 13px;
                   color: var(--gray-700); }
```

---

## 03 设计（Design）

### 03.1 设计系统参考（design system）

**何时用**：从 repo 提取 token 后给团队展示 / 重构 token 时决定保留哪些。

**空间形状**：四区域（颜色 / 字号 / 间距 / 圆角阴影）+ 底部"核心组件"展示行。每个 token 都要**可见**——颜色显示色块，字号显示真实文字渲染，间距显示真实间隔。

**关键 HTML**：

```html
<section class="tokens-color">
  <h2>Color</h2>
  <div class="palette">
    <div class="swatch" style="background:#D97757">
      <span class="hex">#D97757</span><span class="var">--clay</span>
    </div>
    <!-- ... -->
  </div>
</section>

<section class="tokens-type">
  <h2>Typography</h2>
  <div class="scale">
    <div><p style="font-size:48px;line-height:1.1;font-weight:500">Plan the week ahead</p>
         <small>Display 48 / 1.1 / 500</small></div>
    <!-- Heading 1, Heading 2, Body, Small, Caption -->
  </div>
</section>

<section class="tokens-space">
  <h2>Spacing</h2>
  <div class="space-scale">
    <div><span class="bar" style="width:4px"></span>4 <code>--sp-1</code></div>
    <div><span class="bar" style="width:8px"></span>8 <code>--sp-2</code></div>
    <!-- 12, 16, 24, 32, 48, 64 -->
  </div>
</section>
```

---

### 03.2 组件变体（component variants）

**何时用**：一个组件的所有 size / state / intent 在一张表上"contact sheet"，用于 review 时决定保留哪些 variant。

**空间形状**：3×N 网格，每格一个变体，标签 A/B/C/D 在卡片左上，"best for: ..." 在卡片底部。可加 prop slider（padding / radius / shadow）让 reviewer 实时调。

**关键 JS**（slider 影响所有变体）：

```js
const padSlider = document.querySelector('#pad-slider');
const padOut = document.querySelector('#pad-value');
padSlider.oninput = () => {
  document.documentElement.style.setProperty('--card-pad', padSlider.value + 'px');
  padOut.textContent = padSlider.value + 'px';
};
```

```css
.card { padding: var(--card-pad, 20px); }
```

---

## 04 原型（Prototyping）

### 04.1 动画沙盒（animation sandbox）

**何时用**：用户要确定一个 transition 的 duration/easing。文字描述无效——必须感受。

**HTML 骨架**：

```html
<div class="stage"><div class="ball"></div></div>
<div class="controls">
  <label>Duration <input type="range" id="dur" min="100" max="2000" value="600"><output>600ms</output></label>
  <label>Easing
    <select id="ease">
      <option>cubic-bezier(.4,0,.2,1)</option>
      <option>cubic-bezier(.34,1.56,.64,1)</option>
      <option>linear</option>
    </select>
  </label>
  <button id="play">Play</button>
</div>
```

```js
document.querySelector('#play').onclick = () => {
  const ball = document.querySelector('.ball');
  ball.style.transition = `transform ${dur.value}ms ${ease.value}`;
  ball.style.transform = ball.style.transform === 'translateX(400px)' ? 'translateX(0)' : 'translateX(400px)';
};
```

### 04.2 可点击流（interactive prototype）

**何时用**：4-6 屏的关键路径，用户要"走一遍"才能判断是否顺。

**空间形状**：每屏一个 `<section>`，按钮 `onclick` 跳到下一个 section（用 `:target` + `<a href="#screen-2">`）。

```html
<section id="screen-1" class="screen">
  <h1>Welcome</h1><a href="#screen-2" class="next">Get started →</a>
</section>
<section id="screen-2" class="screen">...</section>
```

```css
.screen { display: none; }
.screen:target { display: flex; }
#screen-1 { display: flex; } /* 默认 */
.screen:target ~ #screen-1 { display: none; }
```

---

## 05 插画与图表（Illustrations & Diagrams）

### 05.1 SVG 插图集（svg figure sheet）

**何时用**：博客 / 文档要的所有图一次画完。每个 `<svg>` 单独一块，方便读者**右键-检查-复制 outerHTML**。

**HTML 骨架**：

```html
<article class="figure">
  <h3>Figure 1 · Token bucket</h3>
  <svg viewBox="0 0 240 160" width="240" height="160">
    <!-- 用基本图元：circle, rect, path, text。坐标手算/AI 生成 -->
  </svg>
  <p class="caption">A bucket holds at most <code>burst</code> tokens; refills at <code>rate</code>/sec.</p>
</article>
```

### 05.2 流程图（annotated flowchart）

**何时用**：deploy pipeline、状态机、决策树。要**节点能点击**展开"这步运行什么 / 时长 / 失败路径"。

**关键技巧**：流程图节点是 `<g class="node" tabindex="0">`，点击切换 `aria-expanded`，弹出 `<aside>` 显示详情。失败路径用 `stroke-dasharray="4 4"` 区分。

```html
<svg viewBox="0 0 800 400">
  <g class="node process" data-detail="ci-detail">
    <rect x="20" y="40" width="140" height="60" rx="8" />
    <text x="90" y="75" text-anchor="middle">CI · lint+typecheck</text>
  </g>
  <path d="M 160 70 L 220 70" class="edge success" />
  <path d="M 160 70 L 220 200" class="edge fail" stroke-dasharray="6 4" />
  <!-- ... -->
</svg>
<aside id="ci-detail" hidden>
  <h4>CI · lint + typecheck</h4>
  <p>~2 min · <code>.github/workflows/ci.yml</code>. Runs eslint + tsc.</p>
</aside>
```

---

## 06 幻灯片（Decks）

### 06.1 键盘控制 deck

**何时用**：开会 / 分享要"上去就能讲"，不想开 Keynote。

**空间形状**：每张 slide 一个 `<section>`，正中显示当前一张，左/右键切换。底部页码 `n / total`。

**关键 JS**：

```js
const slides = document.querySelectorAll('.slide');
let i = 0;
const show = (n) => {
  i = Math.max(0, Math.min(slides.length - 1, n));
  slides.forEach((s, k) => s.classList.toggle('active', k === i));
  document.querySelector('.pager').textContent = `${i+1} / ${slides.length}`;
};
window.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight' || e.key === ' ') show(i + 1);
  if (e.key === 'ArrowLeft')  show(i - 1);
});
show(0);
```

```css
.slide { display: none; min-height: 100vh; padding: 60px 80px; }
.slide.active { display: flex; flex-direction: column; justify-content: center; }
.pager { position: fixed; bottom: 16px; right: 24px; color: var(--gray-500); }
```

> 完整模板见 [templates/slide-deck.html](templates/slide-deck.html)。

---

## 07 研究与学习（Research & Learning）

### 07.1 特性解释器（feature explainer）

**何时用**：用户问"X 在这个 repo 里怎么工作？"——要给一个**自己能消化**的页面，而不是一段长解释。

**空间形状**：
- 顶部 TL;DR 框（一段话）
- "请求路径"编号步骤，每步可折叠看代码
- 配置示例用 tab 切换（limits.yaml / route.ts / response）
- 底部 FAQ：每条用 `<details>`

**Tab 切换关键 CSS/JS**：

```html
<div class="tabs" role="tablist">
  <button role="tab" data-tab="yaml" class="active">limits.yaml</button>
  <button role="tab" data-tab="route">route.ts</button>
  <button role="tab" data-tab="resp">response</button>
</div>
<div class="tab-panels">
  <pre data-panel="yaml" class="active"><code>...</code></pre>
  <pre data-panel="route" hidden><code>...</code></pre>
  <pre data-panel="resp" hidden><code>...</code></pre>
</div>
```

```js
document.querySelectorAll('.tabs button').forEach(b => b.onclick = () => {
  document.querySelectorAll('.tabs button').forEach(x => x.classList.remove('active'));
  b.classList.add('active');
  document.querySelectorAll('[data-panel]').forEach(p => {
    p.hidden = p.dataset.panel !== b.dataset.tab;
  });
});
```

### 07.2 概念解释器（concept explainer）

**何时用**：抽象概念（一致性哈希、Raft、CRDT、token bucket、Bloom filter）——要让用户**通过操作**理解。

**空间形状**：
- 顶部 hero 段（一段散文，建立直觉）
- 中间**交互可视化**（SVG/canvas，可加节点 / 删节点 / 看 key 移动）
- 对比表（naive 方法 vs 这个方法）
- "Where you'll meet it"（实战场景）

例：一致性哈希环——一个 SVG `<circle>` 上画节点和 key，按钮"add node / remove node / reset"，每次操作显示"X keys moved"。

```html
<div class="ring-viz">
  <svg viewBox="-150 -150 300 300">
    <circle r="120" fill="none" stroke="var(--gray-300)" />
    <g id="nodes"><!-- 动态注入 --></g>
    <g id="keys"><!-- 动态注入 --></g>
  </svg>
  <div class="ring-controls">
    <span>nodes <output id="n">4</output></span>
    <span>keys <output id="k">32</output></span>
    <button id="rm">remove a node</button>
    <button id="add">add a node</button>
    <button id="reset">reset</button>
  </div>
  <p class="moved-msg"><span id="moved">—</span> keys moved on last change</p>
</div>
```

> 完整模板见 [templates/concept-explainer.html](templates/concept-explainer.html)。

---

## 08 报告（Reports）

### 08.1 状态周报（weekly status）

**何时用**：周一上午要发的"上周做了什么 / 这周做什么"。让人**3 秒扫到关键数字**，再决定是否细看。

**空间形状**：
1. 顶部 4 大数字 KPI（PRs / Deploys / Incidents / Flaky 修了几个）
2. Highlights：3 个 bullet
3. Shipped：表格（PR / Title / Author / Risk）
4. Velocity：小柱状图（SVG 或纯 div+height）
5. Carryover：三段（In review / Blocked / Slipped），每段用不同 border-left 颜色

**关键 CSS**（KPI 卡片）：

```css
.kpis { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
.kpi { padding: 20px; border-radius: 12px; background: var(--white);
       border: 1px solid var(--gray-300); }
.kpi .num { font-size: 36px; font-weight: 500; color: var(--slate); }
.kpi .label { color: var(--gray-700); font-size: 13px; }
.kpi .delta { font-size: 12px; color: var(--success); margin-top: 4px; }

.carryover .item { border-left: 3px solid; padding: 12px 16px; }
.carryover .in-review { border-color: var(--info); }
.carryover .blocked   { border-color: var(--warning); }
.carryover .slipped   { border-color: var(--gray-500); }
```

> 完整模板见 [templates/status-report.html](templates/status-report.html)。

### 08.2 事故报告（incident postmortem）

**何时用**：incident 后写 RCA。

**空间形状**：
1. TL;DR
2. **时间线**：每行 timestamp + 事件描述（用 `<ol>` + `<time>`）
3. **根因**：散文 + config diff 高亮
4. 影响表（请求失败数 / 错误率峰值 / 用户数 / 数据丢失 / SLA）
5. **行动项**：每条 owner + 描述 + 到期日

**关键 CSS**（时间线）：

```css
.timeline { list-style: none; padding-left: 16px;
            border-left: 2px solid var(--gray-300); }
.timeline li { position: relative; padding: 8px 0 8px 24px; }
.timeline li::before { content: ''; position: absolute; left: -25px; top: 14px;
                        width: 12px; height: 12px; border-radius: 50%;
                        background: var(--clay); }
.timeline time { font-family: var(--font-mono); font-size: 13px;
                 color: var(--gray-700); display: inline-block;
                 width: 60px; }
```

---

## 09 自定义编辑界面（Custom Editing Interfaces）

> **共同约束**：每个编辑器**必须**有"复制结果"出口。原则：用户在 UI 里的所有操作能 → 一段可粘贴的文本 → 回到 agent。

### 09.1 拖拽分类板（triage board）

**何时用**：20-50 条 issue/ticket 要排优先级。让用户**拖**比让用户**写排序号**容易。

**空间形状**：四列 Now / Next / Later / Cut，每列一个 `<ul>`，卡片用 HTML5 drag-and-drop。

**关键 JS**：

```js
let dragged = null;
document.querySelectorAll('.card').forEach(c => {
  c.draggable = true;
  c.addEventListener('dragstart', () => { dragged = c; c.classList.add('dragging'); });
  c.addEventListener('dragend',   () => c.classList.remove('dragging'));
});
document.querySelectorAll('.column ul').forEach(col => {
  col.addEventListener('dragover', e => { e.preventDefault();
    const after = [...col.querySelectorAll('.card:not(.dragging)')]
      .find(c => e.clientY < c.getBoundingClientRect().top + c.offsetHeight / 2);
    after ? col.insertBefore(dragged, after) : col.appendChild(dragged);
  });
});
document.querySelector('#copy-md').onclick = async () => {
  const md = [...document.querySelectorAll('.column')].map(col => {
    const title = col.querySelector('h2').textContent;
    const items = [...col.querySelectorAll('.card')].map(c => `- ${c.textContent.trim()}`).join('\n');
    return `## ${title}\n${items}`;
  }).join('\n\n');
  await navigator.clipboard.writeText(md);
  document.querySelector('#copy-md').textContent = 'Copied ✓';
};
```

### 09.2 Feature flag 编辑器

**何时用**：要切一组 flag 但有依赖（A 必须 B 也开）。给个 UI，关 B 时 A 出警告。

**空间形状**：分组 fieldset，每个 flag 是 toggle。`change` 事件检查依赖。"Copy diff" 输出仅变化的 keys。

```js
const initial = readState();
document.querySelector('#copy-diff').onclick = async () => {
  const now = readState();
  const diff = Object.fromEntries(
    Object.entries(now).filter(([k, v]) => initial[k] !== v)
  );
  await navigator.clipboard.writeText(JSON.stringify(diff, null, 2));
};
```

### 09.3 Prompt 调参器（prompt tuner）

**何时用**：用户在调一个 system prompt，要看变量代入后**对几个真实输入分别长什么样**。

**空间形状**：左 `<textarea>`（模板，含 `{{slot}}`）+ 右上 3 张样例输入卡 + 右下 3 张实时填充结果。键入立即重渲染。"Copy prompt" 输出当前模板。

```js
const tpl = document.querySelector('#tpl');
const samples = JSON.parse(document.querySelector('#samples').textContent); // 内嵌 JSON
const fill = (s) => tpl.value.replace(/\{\{(\w+)\}\}/g, (_, k) => s[k] ?? `{{${k}}}`);
const render = () => {
  document.querySelectorAll('.preview').forEach((p, i) => p.textContent = fill(samples[i]));
};
tpl.addEventListener('input', render);
document.querySelector('#copy-tpl').onclick = async () => {
  await navigator.clipboard.writeText(tpl.value);
};
render();
```

> 完整模板见 [templates/prompt-tuner.html](templates/prompt-tuner.html)。

---

## 跨模式的共同技巧

### A. SVG 框图坐标手算法

不要为简单框图引 mermaid / d3。直接：
- viewBox 用 `0 0 800 400` 之类的好整除值
- 节点 `<rect>` 宽高对齐 20px 网格
- 文本居中：`text-anchor="middle" dominant-baseline="middle"`
- 箭头：定义一次 `<marker>` 复用

```html
<defs>
  <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5"
          markerWidth="6" markerHeight="6" orient="auto-start-reverse">
    <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor" />
  </marker>
</defs>
<path d="M 100 50 L 220 50" stroke="currentColor" marker-end="url(#arrow)" />
```

### B. Diff 行号高亮的最简实现

不要引 highlight.js / shiki，自己写：

```html
<pre class="diff"><code><div class="line"><span class="ln">12</span><span> async function updateTask(patch) {</span></div>
<div class="line removed"><span class="ln">13</span><span>-  return http.patch(...)</span></div>
<div class="line added"><span class="ln">14</span><span>+  return http.patch(..., { headers })</span></div></code></pre>
```

### C. 复制按钮的标准实现

```js
async function copy(text, btn) {
  await navigator.clipboard.writeText(text);
  const old = btn.textContent;
  btn.textContent = 'Copied ✓';
  setTimeout(() => { btn.textContent = old; }, 1500);
}
```

### D. light/dark 双主题

用 CSS 变量分组：

```css
:root { --bg: #FAF9F5; --fg: #141413; }
[data-theme="dark"] { --bg: #141413; --fg: #FAF9F5; }
body { background: var(--bg); color: var(--fg); }
```

切换时只改 `document.documentElement.dataset.theme`。
