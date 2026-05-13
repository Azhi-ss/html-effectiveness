# Style Baseline — 通用 CSS 基线

把这个 baseline 粘贴到每个 HTML 模板的 `<style>` 顶部，就能立即获得"看着像专业产品而不是 1995 年的 Geocities"的视觉基础。

提取自 thariqs.github.io/html-effectiveness 系列的共同 design tokens。配色偏暖（clay/ivory），中性灰带轻微暖调，4 种语义色。

## 完整 baseline（直接复制）

```css
/* ====== reset ====== */
*, *::before, *::after { box-sizing: border-box; }
html { -webkit-text-size-adjust: 100%; }
body { margin: 0; }
img, svg, video { display: block; max-width: 100%; }
button, input, select, textarea { font: inherit; color: inherit; }

/* ====== tokens ====== */
:root {
  /* color · primary */
  --clay:   #D97757;
  --slate:  #141413;
  --ivory:  #FAF9F5;
  --oat:    #E3DACC;

  /* color · neutral */
  --white:    #FFFFFF;
  --gray-100: #F0EEE6;
  --gray-300: #D1CFC5;
  --gray-500: #87867F;
  --gray-700: #3D3D3A;

  /* color · semantic */
  --success: #788C5D;
  --warning: #C78E3F;
  --danger:  #B04A4A;
  --info:    #5C7CA3;

  /* type */
  --font-sans: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  --font-mono: ui-monospace, "SF Mono", Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  --font-serif: ui-serif, Georgia, Cambria, "Times New Roman", serif;

  /* spacing */
  --sp-1: 4px;
  --sp-2: 8px;
  --sp-3: 12px;
  --sp-4: 16px;
  --sp-5: 24px;
  --sp-6: 32px;
  --sp-7: 48px;
  --sp-8: 64px;

  /* radius */
  --r-xs: 4px;
  --r-sm: 8px;
  --r-md: 12px;
  --r-lg: 20px;

  /* elevation */
  --shadow-sm: 0 1px 2px rgba(20, 20, 19, 0.06);
  --shadow-md: 0 4px 10px rgba(20, 20, 19, 0.08);
  --shadow-lg: 0 12px 28px rgba(20, 20, 19, 0.12);

  /* layout */
  --content-max: 1100px;
}

/* ====== body ====== */
body {
  font-family: var(--font-sans);
  font-size: 16px;
  line-height: 1.55;
  color: var(--slate);
  background: var(--ivory);
  -webkit-font-smoothing: antialiased;
}

/* ====== type scale ====== */
h1 { font-size: 32px; line-height: 1.2; font-weight: 500; letter-spacing: -0.01em;
     margin: 0 0 var(--sp-4); }
h2 { font-size: 24px; line-height: 1.3; font-weight: 500; letter-spacing: -0.005em;
     margin: 0 0 var(--sp-3); }
h3 { font-size: 18px; line-height: 1.4; font-weight: 500;
     margin: 0 0 var(--sp-2); }
p  { margin: 0 0 var(--sp-3); }
small { font-size: 13px; color: var(--gray-700); }
code { font-family: var(--font-mono); font-size: 0.9em;
       background: var(--gray-100); padding: 2px 6px; border-radius: var(--r-xs); }
pre { font-family: var(--font-mono); font-size: 13px; line-height: 1.55;
      margin: 0; padding: var(--sp-4); background: var(--gray-100);
      border-radius: var(--r-sm); overflow: auto; }
pre code { background: none; padding: 0; }

a { color: var(--info); text-decoration: none; border-bottom: 1px solid currentColor; }
a:hover { color: var(--clay); }

/* ====== layout container ====== */
.container { max-width: var(--content-max); margin: 0 auto;
             padding: var(--sp-7) var(--sp-5); }

/* ====== buttons ====== */
.btn {
  display: inline-flex; align-items: center; gap: var(--sp-2);
  padding: var(--sp-2) var(--sp-4);
  background: var(--slate); color: var(--white);
  border: none; border-radius: var(--r-sm);
  cursor: pointer; font-weight: 500;
  transition: background 0.15s, transform 0.05s;
}
.btn:hover { background: #2c2c29; }
.btn:active { transform: translateY(1px); }
.btn.ghost { background: transparent; color: var(--slate);
             border: 1px solid var(--gray-300); }
.btn.ghost:hover { background: var(--gray-100); }
.btn.primary { background: var(--clay); }
.btn.primary:hover { background: #c46748; }

/* ====== badges ====== */
.badge {
  display: inline-flex; align-items: center; gap: 4px;
  padding: 2px 8px; border-radius: var(--r-xs);
  font-size: 12px; font-weight: 500;
  background: var(--gray-100); color: var(--gray-700);
}
.badge.success { background: rgba(120, 140, 93, 0.15); color: var(--success); }
.badge.warning { background: rgba(199, 142, 63, 0.15); color: var(--warning); }
.badge.danger  { background: rgba(176, 74, 74, 0.12);  color: var(--danger);  }
.badge.info    { background: rgba(92, 124, 163, 0.12); color: var(--info);    }

/* ====== cards ====== */
.card {
  background: var(--white);
  border: 1px solid var(--gray-300);
  border-radius: var(--r-md);
  padding: var(--sp-5);
}
.card.elevated { box-shadow: var(--shadow-md); border-color: transparent; }

/* ====== tables ====== */
table { width: 100%; border-collapse: collapse; }
th, td { text-align: left; padding: var(--sp-3) var(--sp-4);
         border-bottom: 1px solid var(--gray-300); }
th { font-weight: 500; color: var(--gray-700); font-size: 13px;
     text-transform: uppercase; letter-spacing: 0.04em; }
tr:last-child td { border-bottom: none; }

/* ====== utility ====== */
.row { display: flex; gap: var(--sp-4); align-items: center; }
.col { display: flex; flex-direction: column; gap: var(--sp-3); }
.muted { color: var(--gray-500); }
.kbd { font-family: var(--font-mono); font-size: 12px;
       padding: 2px 6px; border-radius: var(--r-xs);
       border: 1px solid var(--gray-300); background: var(--white);
       box-shadow: 0 1px 0 var(--gray-300); }

/* ====== focus ring (accessibility) ====== */
:focus-visible { outline: 2px solid var(--clay); outline-offset: 2px; }
```

## Dark mode 覆盖（按需启用）

如果模板要支持 dark mode，把上面 `:root` 里 5 个核心色加 `data-theme="dark"` 覆盖：

```css
:root[data-theme="dark"] {
  --slate:    #FAF9F5;
  --ivory:    #141413;
  --white:    #1c1c1a;
  --gray-100: #2a2a27;
  --gray-300: #3D3D3A;
  --gray-500: #87867F;
  --gray-700: #BDBBB1;
}
```

切换：`document.documentElement.dataset.theme = 'dark'`。

## 字体备选

如果用户允许网络字体，加在 baseline 之前：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

```css
:root {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, Menlo, monospace;
}
```

但**默认坚持 system font 栈**——首屏 0ms、永远可用、和操作系统的其他文字感觉一致。只在用户特意要更精致排印时才换。

## 颜色挑选指南

如果场景需要换调（医疗/金融/教育/儿童），保留**结构**但换"primary 5 色"：

| 场景 | 替换思路 |
|------|--------|
| 默认（warm + 写作感） | clay #D97757 + ivory #FAF9F5（baseline 默认） |
| 科技/SaaS | clay → indigo `#5654FF`；ivory → 冷白 `#F8F9FB`；oat → `#E5E7EE` |
| 医疗 | clay → green `#2E8B57`；ivory → 纯白；保留克制 |
| 金融 | clay → navy `#0E2F4F`；ivory → 米白；强调字重 |
| 儿童/教育 | clay → coral `#FF7F6E`；增加饱和；圆角全部 +4px |

**永远保留 4 种语义色**（success/warning/danger/info）以便对比表/状态徽章一致。

## 距离感受

- **行间距**：正文 1.55-1.6（不要 1.4，太挤）
- **段距**：var(--sp-3) ~ var(--sp-4)
- **卡片之间**：var(--sp-5) ~ var(--sp-6)
- **section 之间**：var(--sp-7)
- **页面边距**：var(--sp-7) 上下，var(--sp-5) 左右
- **触达区**：所有可点击元素 ≥ 36px 高（避免移动端误触）
