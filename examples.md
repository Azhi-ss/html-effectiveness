# Examples — markdown vs HTML 的判断示例集合

每个例子展示**用户问什么** → **直觉决策（markdown 还是 HTML？）** → **理由**。

把这些例子内化后，"形状测试"就会变成本能。

---

## 触发 HTML 的场景

### 例 1 · 方案对比

**用户**："我要在 React 里做防抖搜索，给我看几种实现。"

**走 HTML**。理由：3 个方案要并排比较；每种都有 Pro/Con；指标（bundle 大小、可测试性、SSR）放一起才看得出差异。markdown 表格塞 3 个完整代码块会把行高撑得没法读。

→ 模式 01.1 三方案对比 → [templates/visual-comparison.html](templates/visual-comparison.html)

---

### 例 2 · 实现计划

**用户**："comments threads on task cards 这个功能，给我一份 2 周计划。"

**走 HTML**。理由：里程碑 = 时间线（空间序列）；数据流 = 框图（节点+箭头）；mockup = 真实渲染的 UI；风险 = 表格；开放问题 = 卡片。这 5 种内容的"形状"不一样，全压成 markdown 会失去层次。

→ 模式 01.3 实现计划 → [templates/implementation-plan.html](templates/implementation-plan.html)

---

### 例 3 · PR 写作

**用户**："帮我写 #312 的 PR 描述，主要把 notification 移到队列上。"

**走 HTML**。理由：TL;DR 框 + Before/After 双列对比 + 文件分组（按建议阅读顺序）+ "where to focus" 编号 + 测试计划 + rollout 阶梯——每段是不同的视觉单位，markdown 会让审阅者迷失。

特别是 **rollout 阶梯**（Day 0 internal / Day 2 10% / Day 4 100%）有空间感；markdown 的 `- Day 0...` 完全表达不出"这是逐步打开"的含义。

→ 模式 02.2 PR 写作 → [templates/pr-writeup.html](templates/pr-writeup.html)

---

### 例 4 · 状态周报

**用户**："给团队写本周 engineering status。"

**走 HTML**。理由：4 大数字 KPI 是看一眼就行的卡片（不该是 `- PRs merged: 14`）；速率柱状图本质是图；carryover 三段（in-review/blocked/slipped）用 border-left 颜色一眼区分。读者周一上午 30 秒扫完——这要靠**视觉密度**。

→ 模式 08.1 状态周报 → [templates/status-report.html](templates/status-report.html)

---

### 例 5 · 概念解释

**用户**："给我讲讲一致性哈希。"

**走 HTML**（如果用户想真正理解）。理由：环形是空间的；"删一个节点，多少 key 移动？"必须**操作**才能体会。一段散文 + 一张静态图就把"为什么 K/N 不是 K"的直觉抽走了。

→ 模式 07.2 概念解释器 → [templates/concept-explainer.html](templates/concept-explainer.html)

> 例外：如果用户只问"一致性哈希是什么意思"（一句话答疑），用 markdown 一段话就够。看用户的目标深度。

---

### 例 6 · Triage

**用户**："这是 Cycle 14 我们 25 个 ticket，帮我分到 Now/Next/Later/Cut。"

**走 HTML**。理由：拖拽 + 看着分组 + 一键导出回 markdown，比让 AI 单方面输出排序、然后用户在 markdown 里手动改顺序快 10 倍。**编辑器闭环**：UI 状态 → 复制按钮 → 粘回 agent。

→ 模式 09.1 拖拽分类板

---

### 例 7 · Prompt 调参

**用户**："我在调一个客服回复的 system prompt，给我 3 个测试输入实时预览。"

**走 HTML**。理由：左编辑右预览的实时反馈循环——每改一个字立刻看 3 个样例怎么变。Markdown 没有"输入即渲染"。

→ 模式 09.3 Prompt 调参器 → [templates/prompt-tuner.html](templates/prompt-tuner.html)

---

### 例 8 · 流程图 / 架构图

**用户**："画一下我们 deploy pipeline。"

**走 HTML（含 SVG）**。理由：节点 + 箭头 + 成功/失败路径有空间关系；ASCII art 画框图永远没真 SVG 清楚；用户还能点节点看每步运行的命令和时长。

→ 模式 05.2 流程图

---

### 例 9 · 代码理解

**用户**："auth 在这个项目里是怎么流转的？"

**走 HTML**。理由：要把"请求路径图"+"编号 callstack"+"每步可展开源码"组合在一起。markdown 只能给你 1-2-3-4-5 的源码堆叠，看完也不知道宏观图长什么样。

→ 模式 02.3 模块图

---

### 例 10 · 视觉风格探索

**用户**："这个空状态我想不好怎么画，给我几个方向。"

**走 HTML**。理由：4 个方向必须**真渲染**——minimal/illustrated/playful/instructional 每个看起来什么样要让用户**看见**才能选，不是用文字描述。

→ 模式 01.2 视觉设计方向

---

### 例 11 · 幻灯片

**用户**："周会要讲 3 件事，做几张 slide。"

**走 HTML（slide-deck）**。理由：用户要"上台就能讲"——左右键翻页，浏览器全屏，5 秒搞定。Keynote/PPT 太重；markdown 不能现场点。

→ 模式 06.1 键盘控制 deck → [templates/slide-deck.html](templates/slide-deck.html)

---

### 例 12 · 事故报告

**用户**："写一下昨天那个 SEV-2 的 postmortem。"

**走 HTML**。理由：时间线（minute-by-minute）+ 根因（含 config diff 高亮）+ 影响表 + 行动项含 owner——这是固定结构的文档，HTML 能让"时间戳轴"和"行动项 checklist"在视觉上**有温度**。

→ 模式 08.2 事故报告

---

## 应该用 markdown 的场景

### 例 A · 单一答案

**用户**："`useState` 和 `useReducer` 哪个更适合表单？"

**走 markdown**（甚至直接说话）。一段判断 + 1-2 个简短代码块就够。HTML 反而显得过度工程。

---

### 例 B · 简单步骤

**用户**："怎么把这个分支 rebase 到 main？"

**走 markdown**。三行命令足够：

```bash
git fetch origin
git rebase origin/main
git push --force-with-lease
```

加 HTML 是给一个不需要的画框。

---

### 例 C · 列表罗列

**用户**："列一下这周需要 review 的 PR。"

**走 markdown 列表**。除非要附 risk badge / author avatar / 按风险排序——那时再升级到 HTML 表格 + 状态颜色。判断标准：**用户接下来要拿这个列表做什么？**只是看一眼就走 markdown；要点击 / 排序 / 复制部分就走 HTML。

---

### 例 D · 一段解释

**用户**："为什么 useEffect 不能 async？"

**走 markdown**。两段散文 + 一个 5 行示例。HTML 在这里是 cosplay。

---

### 例 E · 单个数字结论

**用户**："这次优化前后 latency 差多少？"

**走 markdown 一句话**："p99 从 1.4s 降到 180ms（-87%）。"——加 HTML 的 KPI 卡片是炫技，不是表达。

---

## 模糊地带（按上下文判断）

### 例 F · "总结这次 incident"

- **快速 Slack 同步** → markdown 三 bullet
- **正式 postmortem 文档** → HTML 模板 08.2

判断信号：**它会被谁、读多久、需不需要 1 周后再翻**。短命同步走 markdown；要进文档库走 HTML。

---

### 例 G · "对比 Postgres 和 ClickHouse"

- **快速选型直觉** → markdown 表格 3 行
- **正式选型 RFC** → HTML 三栏对比模板，每栏含具体场景指标

判断信号：**会不会做完决定？**做不做得了决定取决于看不看得清——并排 + 指标行 + Pro/Con 才能让人指。

---

### 例 H · "解释一下我们的 rate limit"

- **答疑** → markdown 段落
- **写进新人 onboarding 文档** → HTML 特性解释器（TL;DR + 路径步骤 + tab 配置 + FAQ）

判断信号：**会不会被反复来读？**onboarding 用得上，markdown 只能用一次的对话。

---

## 判断决策树

```
用户的请求生成一份产物 → 
  用户接下来要拿它做什么？
  ├── 看一眼就走 → markdown
  ├── 比较 / 选 / 决定 → HTML（对比模板）
  ├── 操作 / 改 / 排序 → HTML（编辑器，必带 export）
  ├── 给别人看 / 进文档库 → HTML（结构化模板）
  ├── 在脑中重建空间关系 → HTML（含 SVG）
  └── 演示 / 翻页 / 现场讲 → HTML（slide-deck）
```

## 反模式：什么时候 HTML 是过度工程

- **答疑式对话**："这个函数是干嘛的？" → 不要给 HTML 模块图，给一段话
- **快速 unblock**："npm install 报错怎么办？" → 不要给 HTML 排错向导，给命令
- **草稿期 brainstorm**："想几个名字" → markdown bullet 就够
- **agent 内部思考**：你自己分析时不需要 HTML，只在产出给人时才用

**核心原则**：HTML 服从"用户要拿它做事"，不服从"agent 想炫技"。
