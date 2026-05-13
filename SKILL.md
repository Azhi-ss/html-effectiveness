---
name: html-effectiveness
description: 让 agent 用单文件 HTML 替代 markdown 输出空间性、并行性、可比较或可交互的内容——方案对比、实现计划、PR 评审、状态报告、概念解释器、幻灯片、可拖拽编辑器等。基于 thariqs.github.io/html-effectiveness 的 9 大类 20 个范式。当用户请求"对比/计划/评审/报告/解释器/幻灯片/编辑器/可视化"或当输出含有并排选项、流程图、时间线、代码 diff、可交互元素、需要"指着某处说就是它"的场景时使用此 skill。
---

# HTML Effectiveness — Agent 用 HTML 输出的范式与模板

## 核心论点

Markdown 把所有信息压成线性文字流。**diff 是空间的、对比是并排的、流程是图状的、交互是可感受的**——这些维度被 markdown 抹平后，人需要在脑中重建它们。HTML 是 agent 真正的画布：它能把同一份内容用空间结构、颜色、SVG、可折叠区块、可拖拽元素呈现出来，让用户**指着说"就是它"**而不是滚动三段文字反复对比。

> 如果输出会让用户来回滚动以比较两件事、在脑中重建一张图、或者"如果能点一下就好了"——就用 HTML。

## 何时用 HTML（决策框架）

读完用户请求后，对答案做一次"形状测试"：

| 答案的形状 | 用什么 |
|-----------|--------|
| 一段陈述、一个数字、一句结论 | 直接说 |
| 几个步骤、要点列表、单一代码片段 | markdown |
| **2+ 选项要并排比较**（方案、设计、文案） | **HTML** |
| **空间关系**（架构图、流程图、依赖、调用栈） | **HTML（含 SVG）** |
| **结构化文档**（PR 写作、状态报告、事故报告、计划） | **HTML** |
| **可交互**（滑块调参、拖拽分组、键盘翻页、live preview） | **HTML** |
| **需要导出回 agent**（用户在 UI 里改完结果要复制回来） | **HTML（必带"复制"按钮）** |
| **代码 diff + 注释 + 风险标记同时存在** | **HTML** |
| **概念需要"看到"才能懂**（哈希环、token bucket、状态机） | **HTML（含 SVG/canvas）** |

如果命中任何一条 → 走 HTML 路径，按下面 9 类对应的模式产出。

## 9 大类模式速查

每类下列出"何时用 → 关键 HTML 结构"。详细使用场景与代码片段在 [patterns.md](patterns.md)，可直接复用的整页模板在 [templates/](templates/)。

### 01 探索与规划（Exploration & Planning）
- **三方案对比** · 用户还没决定怎么实现：三栏并排，每栏一种代码方案 + Pro/Con 表 + bundle/可测试性指标 → [templates/visual-comparison.html](templates/visual-comparison.html)
- **视觉设计方向** · 用户要 UI 风格但说不清：4 张设计卡片（Minimal/Illustrated/Playful/Instructional）+ light/dark 切换
- **实现计划** · 选定方案后要做的 RFC：里程碑时间线 + 数据流 SVG + 内联 mockup + 关键代码 + 风险表 + 开放问题 → [templates/implementation-plan.html](templates/implementation-plan.html)

### 02 代码评审与理解（Code Review & Understanding）
- **PR 评审（reviewer 视角）** · 风险地图（文件圆点 safe/worth-a-look/needs-attention）+ 行号 diff + 文件标签
- **PR 写作（author 视角）** · TL;DR + Before/After 双列 + 文件分组 + "Where to focus" 编号 + 测试计划 + Rollout 阶梯 → [templates/pr-writeup.html](templates/pr-writeup.html)
- **模块图** · 流程框图（SVG）+ 编号 callstack 步骤 + 每步可展开源码片段

### 03 设计（Design）
- **设计系统** · 颜色 swatches（hex + CSS 变量名）+ 字号 scale + 间距 scale + 圆角/阴影 + 核心组件展示
- **组件变体** · 网格陈列同一组件的所有 variant + prop slider + 每变体的 "best for" 注释

### 04 原型（Prototyping）
- **动画沙盒** · 真实动画在中央 + duration/easing slider，调到对了再写进代码
- **可点击流** · 4 屏 HTML 互相链接，足够让用户感受交互流畅度

### 05 插画与图表（Illustrations & Diagrams）
- **SVG 插图集** · 一个文档要的所有图都画在一页，每张能单独复制 SVG
- **流程图** · SVG 流程图（节点 + 箭头 + 成功/失败路径），节点可点击展开运行细节

### 06 幻灯片（Decks）
- **键盘控制 deck** · 单 HTML 文件，左右键翻页，每页一个 `<section>`，无 build → [templates/slide-deck.html](templates/slide-deck.html)

### 07 研究与学习（Research & Learning）
- **特性解释器** · "X 在这个 repo 里怎么工作" → TL;DR 块 + 可折叠步骤 + tab 切换代码示例 + FAQ
- **概念解释器** · 抽象概念（一致性哈希、Raft、token bucket）→ 交互式可视化 + 对比表 + hover 词汇表 → [templates/concept-explainer.html](templates/concept-explainer.html)

### 08 报告（Reports）
- **状态周报** · 4 大数字 KPI + Highlights + 已发货表 + 速率小柱图 + Carryover 三段（in-review/blocked/slipped） → [templates/status-report.html](templates/status-report.html)
- **事故报告** · TL;DR + 时间戳 timeline + 根因（含 config diff） + 影响表 + 行动项含责任人和到期日

### 09 自定义编辑界面（Custom Editing Interfaces）
- **拖拽分类板** · Now/Next/Later/Cut 四列，HTML5 drag-and-drop，"复制为 markdown" 出口
- **配置编辑器** · 分组开关 + 依赖警告 + "复制 diff"
- **Prompt 调参器** · 左编辑模板，右实时预览多个样例，"复制 prompt" → [templates/prompt-tuner.html](templates/prompt-tuner.html)

> **关键原则**：编辑器类**必须**有"复制/导出"按钮，让用户在 UI 里的操作能回到 agent。这是闭环的关键——你停在 UI 里就只是个玩具，能 export 出来就是真工具。

## 通用产出约束

每个 HTML 输出**必须**满足：

### 1. 单文件自包含
- HTML、CSS、JS、SVG 全部内联在一个 `.html` 文件里
- 不依赖外部 CDN、npm 包、build step
- 用户保存到本地、双击就能在浏览器打开
- 例外：用户明确允许引用外部资源时

### 2. 直接 `file://` 可运行
- 不依赖 server，不调外部 API（除非用户说可以）
- 不需要 `npm install` / `bun build`
- mock 数据直接写在 JS 里

### 3. 现代但克制
- 字体：`system-ui, -apple-system, "Segoe UI", sans-serif`，代码用 `ui-monospace, "SF Mono", Menlo, monospace`
- 配色：克制的中性灰阶 + 1-2 个强调色 + 4 个语义色
- 留白慷慨（24-48px），圆角温和（8-20px），阴影柔和
- 不用炫技动画；动画必须服务理解（如流程图高亮、拖拽反馈）
- 详细 token 见 [style-baseline.md](style-baseline.md)

### 4. 真实内容，不用占位符
- 永远不写 `Lorem ipsum`、`Foo Bar`、`TODO: fill in`
- 用具体场景：`comments.create p99 dropped from 1.4s → 180ms`，不写 `latency improved`
- 用真实姓名占位：`Mira Okafor`, `Devon Park`，不写 `User A`
- 边缘情况要写出来：`SMTP timeout`、`temp-id reconcile`、`pool exhausted`

### 5. 编辑器必带导出
- 任何让用户在 HTML 里"操作"的页面，**右上角**必须有：
  - "复制为 markdown" / "Copy diff" / "Copy prompt" / "Export JSON"
  - 让 agent 能从用户的操作里拿回结构化结果
- 实现：JS 把当前状态序列化 → `navigator.clipboard.writeText(text)` → 按钮显示 "Copied ✓"

### 6. 响应式底线
- 笔记本（1280px）和外接显示器（1920px）都看得舒服
- 不强求手机端，但不能在桌面破版
- 主体内容容器 `max-width: 1100-1200px; margin: 0 auto`

## 工作流：从用户请求到 HTML 产出

```
用户请求 → 形状测试（上面那张表）
         ↓ 命中
       选模式（9 大类速查）
         ↓
       读对应 templates/*.html（如有）
         ↓
       套真实内容（不要占位）
         ↓
       检查约束（1-6 都过）
         ↓
       写到 ~/Downloads 或工作区，给用户路径
         ↓
       建议在浏览器打开（如有 wsl-browser-open skill 可调）
```

## 输出位置约定

- **临时探索/对比**：放 `~/Downloads/agent-output-{slug}-{timestamp}.html`
- **可入库的报告/计划**：放工作区里如 `docs/`、`reports/`、`rfcs/` 之下
- **编辑器小工具**：放 `~/Downloads/`，使用一次即弃
- 总是告诉用户**完整路径**和**怎么打开**（双击 / `xdg-open` / `start` / `wslview`）

## 反模式（不要做）

| 错误做法 | 正确做法 |
|---------|---------|
| 用 markdown 表格放 4 列方案对比 | 三栏 HTML，每栏带 Pro/Con 区与指标行 |
| 用 ASCII art 画流程图 | 内联 SVG，节点 `<rect>` + 箭头 `<path>` |
| 引用 Tailwind / shadcn / Chart.js CDN | 内联 CSS，自己写 ~80 行就够 |
| 用 `Lorem ipsum` / `User A, User B` | 用具体真实占位（场景 + 姓名 + 数字） |
| 编辑器没有"复制结果"按钮 | 永远带导出按钮，把 UI 状态变成可粘贴的文本 |
| HTML 装得花哨但不解决形状问题 | 形状服从内容；少即是多 |
| 输出 HTML 后用户找不到文件 | 总是给绝对路径并演示打开方式 |

## 进一步阅读

- [patterns.md](patterns.md) — 9 大类 20 个模式的详细使用场景、HTML 结构骨架、关键代码片段
- [style-baseline.md](style-baseline.md) — 通用 CSS baseline，可直接粘贴到任何模板顶部
- [examples.md](examples.md) — markdown vs HTML 的边界判断示例集合
- [templates/](templates/) — 7 个核心可复用整页模板：
  - `implementation-plan.html` — 实现计划（里程碑 + 数据流 + 风险）
  - `visual-comparison.html` — 三方案并排对比（带 Pro/Con）
  - `pr-writeup.html` — PR 写作（含 TL;DR / before-after / focus areas）
  - `status-report.html` — 周报（KPI + 已发货表 + carryover）
  - `concept-explainer.html` — 概念解释器（含交互可视化骨架）
  - `slide-deck.html` — 键盘控制幻灯片
  - `prompt-tuner.html` — 编辑器（左模板 + 右 live preview + 复制）

## 灵感与归属

模式来自 Thariq Shihipar 的 [The unreasonable effectiveness of HTML](https://thariqs.github.io/html-effectiveness/)。本 skill 把那 20 个范式系统化为 agent 可复用的决策框架与模板。当用户问"这是哪来的"时，引用上面的链接。
