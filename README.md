# html-effectiveness

让 AI agent 用单文件 HTML 替代 markdown 输出空间性、并行性、可比较或可交互的内容——方案对比、实现计划、PR 评审、状态报告、概念解释器、幻灯片、可拖拽编辑器等。

> A Cursor / Claude Code Agent Skill, distilled from [Thariq Shihipar's _The unreasonable effectiveness of HTML_](https://thariqs.github.io/html-effectiveness/) into a reusable decision framework + 7 production-ready templates.

## 这个 skill 解决什么问题

Markdown 把所有信息压成线性文字流。**diff 是空间的、对比是并排的、流程是图状的、交互是可感受的**——这些维度被 markdown 抹平后，人需要在脑中重建它们。

这个 skill 教 agent 在合适的时机改用单文件 HTML 输出，让用户**指着说"就是它"**而不是滚动三段文字反复对比。

## 何时触发

当用户请求或当输出内容含以下"形状"时，agent 自动走 HTML 路径：

| 答案的形状 | 用什么 |
|-----------|--------|
| 一段陈述、单一结论 | 直接说 |
| 几个步骤、单一代码片段 | markdown |
| **2+ 选项要并排比较** | **HTML** |
| **空间关系**（架构图、流程图、调用栈） | **HTML（含 SVG）** |
| **结构化文档**（PR 写作、状态报告、事故报告） | **HTML** |
| **可交互**（拖拽、滑块调参、键盘翻页、live preview） | **HTML** |
| **概念需要"看到"才能懂**（哈希环、状态机） | **HTML（含 SVG/canvas）** |

## 9 大类 20 个范式

源自 thariqs.github.io/html-effectiveness：

1. **探索与规划** · 三方案对比 / 视觉设计方向 / 实现计划
2. **代码评审与理解** · PR 评审 / PR 写作（作者侧）/ 模块图
3. **设计** · 设计系统参考 / 组件变体
4. **原型** · 动画沙盒 / 可点击流
5. **插画与图表** · SVG 插图集 / 流程图
6. **幻灯片** · 键盘控制 deck
7. **研究与学习** · 特性解释器 / 概念解释器
8. **报告** · 状态周报 / 事故报告
9. **自定义编辑界面** · 拖拽分类板 / 配置编辑器 / Prompt 调参器

## 仓库结构

```
.
├── SKILL.md                      入口：决策框架 + 9 大类速查 + 6 项产出约束
├── patterns.md                   20 个模式详解（场景 / HTML 骨架 / 关键代码）
├── style-baseline.md             通用 CSS baseline（tokens / 字体 / 配色 / 组件）
├── examples.md                   markdown vs HTML 决策案例集
└── templates/                    可直接打开的整页模板
    ├── visual-comparison.html    三方案并排对比
    ├── implementation-plan.html  实现计划（里程碑 + 数据流 + 风险）
    ├── pr-writeup.html           PR 写作（含 TL;DR / before-after / focus / rollout）
    ├── status-report.html        状态周报（KPI + 已发货表 + 速率柱图）
    ├── concept-explainer.html    概念解释器（含可工作的一致性哈希环）
    ├── slide-deck.html           键盘翻页幻灯片（←/→/f/.）
    └── prompt-tuner.html         编辑器（左模板 / 右 live preview / 复制 prompt）
```

## 安装

### Cursor

```bash
# 个人 skill（跨项目可用）
git clone https://github.com/Azhi-ss/html-effectiveness.git ~/.cursor/skills/html-effectiveness

# 或项目级 skill
cd your-project
git clone https://github.com/Azhi-ss/html-effectiveness.git .cursor/skills/html-effectiveness
```

### Claude Code

```bash
git clone https://github.com/Azhi-ss/html-effectiveness.git ~/.claude/skills/html-effectiveness
```

### 手动同步两个位置

```bash
git clone https://github.com/Azhi-ss/html-effectiveness.git ~/skills/html-effectiveness
ln -s ~/skills/html-effectiveness ~/.cursor/skills/html-effectiveness
ln -s ~/skills/html-effectiveness ~/.claude/skills/html-effectiveness
```

## 使用

安装后 agent 会**自动**在合适场景调用此 skill。也可以显式触发：

- "用 HTML 给我做一份这个 PR 的写作"
- "三种实现方式并排对比一下"
- "把这个概念做成交互式解释器"
- "给我做一份键盘翻页的幻灯片"

每个模板都是单文件、零依赖、`file://` 直接打开就能用。

## 试一下模板

直接在浏览器打开 `templates/` 下任意一个 HTML 文件即可预览。`concept-explainer.html` 和 `prompt-tuner.html` 含真正可工作的交互逻辑（一致性哈希环、live prompt preview）。

WSL 用户可以用：

```bash
wslview templates/concept-explainer.html
# 或
explorer.exe templates/concept-explainer.html
```

## 核心约束

每个 HTML 输出必须满足：

1. **单文件自包含** — HTML/CSS/JS/SVG 全内联，无 CDN 依赖
2. **`file://` 可运行** — 不需要 server，不需要 build
3. **现代但克制** — system font 栈、暖色调、克制动画
4. **真实内容** — 禁 `Lorem ipsum` / `User A`，用具体场景与姓名
5. **编辑器必带导出** — UI 状态能 → 可粘贴文本回到 agent
6. **桌面响应式** — 1280px 和 1920px 都看得舒服

## 灵感与归属

本仓库把 [Thariq Shihipar's _The unreasonable effectiveness of HTML_](https://thariqs.github.io/html-effectiveness/) 的 20 个范式系统化为 agent 可复用的：

- 决策框架（什么时候走 HTML，什么时候保持 markdown）
- 设计 token 基线（暖色调 + 4 种语义色 + 8 阶间距）
- 7 个可直接套用的整页模板
- 跨模式的共同实现技巧（SVG 框图、diff 高亮、复制按钮、light/dark 切换）

向原作致谢。

## License

MIT
