# html-effectiveness

> Agent Skill that teaches **Cursor** & **Claude Code** to output single-file HTML when the answer's shape is spatial, parallel, comparable, or interactive — instead of flattening everything into markdown.
>
> **9 categories** · **20 patterns** · **9 ready-to-use templates** · **single-file, zero-dependency**.
>
> Inspired by Thariq Shihipar's [_The unreasonable effectiveness of HTML_](https://thariqs.github.io/html-effectiveness/).

## Why this exists

Markdown flattens everything into a linear text stream. **Diffs are spatial. Comparisons are side-by-side. Flows are graph-shaped. Interactions can only be felt.** When agents collapse those dimensions into prose, you have to rebuild them in your head.

This skill teaches the agent to switch to a single-file HTML page at the right moment — so you can _point at the thing_ instead of scrolling three walls of text.

## Quick install

```bash
# Install for both Cursor and Claude Code (recommended)
npx html-effectiveness --all

# Or pick one
npx html-effectiveness --cursor   # → ~/.cursor/skills/html-effectiveness/
npx html-effectiveness --claude   # → ~/.claude/skills/html-effectiveness/

# Or install into the current project
npx html-effectiveness --project .

# Interactive (no flags) → asks where to install
npx html-effectiveness

# Uninstall
npx html-effectiveness --uninstall
```

Restart your agent (Cursor / Claude Code) after install. The skill auto-activates when output should be spatial / parallel / interactive.

## What gets installed

The installer copies `skills/` and `templates/` into:

```
<target>/html-effectiveness/
├── SKILL.md                ← main router (decision framework)
├── shared/
│   ├── base.css            ← shared design tokens
│   └── components.html     ← reusable HTML snippets
├── 01-explore/SKILL.md     ← 9 sub-skills, one per category
├── 02-review/SKILL.md
├── …
├── 09-editor/SKILL.md
└── templates/              ← 9 production-ready templates
    ├── compare.html
    ├── plan.html
    ├── pr.html
    ├── diff.html
    ├── status.html
    ├── postmortem.html
    ├── concept.html
    ├── slides.html
    └── prompt.html
```

Where `<target>` is `~/.cursor/skills/`, `~/.claude/skills/`, or your project's `.cursor/skills/` & `.claude/skills/`.

## How it activates

When you ask the agent to:

- **Compare** approaches / designs / options → side-by-side `compare.html`
- **Plan** an implementation / RFC → `plan.html` with milestones, data flow SVG, risks
- **Review** a PR → annotated `diff.html` with risk map
- **Write** a PR description → `pr.html` with TL;DR, before/after, focus areas, rollout
- **Status report** for the week → `status.html` with KPIs, shipped table, carryover
- **Postmortem** for an incident → `postmortem.html` with minute-by-minute timeline, action items
- **Explain** a concept → `concept.html` with interactive visualization (e.g. consistent-hashing ring)
- **Make slides** → `slides.html` with keyboard navigation
- **Tune a prompt** → `prompt.html` with live preview across multiple sample inputs

…the agent reads the main `SKILL.md` (decision framework), routes to the matching sub-skill (e.g. `08-report/SKILL.md`), pulls the template, fills it with **real content** (not Lorem ipsum), and saves the file with a path you can open.

## When NOT to use it

The skill **stays out of the way** for tasks that genuinely fit markdown:

- Single-paragraph answers
- Quick step-by-step (e.g. shell commands)
- Simple bullet lists
- Casual conversation

It only triggers when the output's _shape_ is spatial, parallel, comparable, interactive, or structured.

## The 9 categories

| Sub-skill | Use case | Templates |
|---|---|---|
| [`01-explore`](skills/01-explore/SKILL.md) | Multi-approach comparison · visual design directions · implementation plans | `compare.html` `plan.html` |
| [`02-review`](skills/02-review/SKILL.md) | PR review (reviewer) · PR writeup (author) · module / call-stack maps | `pr.html` `diff.html` |
| [`03-design`](skills/03-design/SKILL.md) | Design system reference · component variant contact-sheets | — |
| [`04-proto`](skills/04-proto/SKILL.md) | Animation sandbox · clickable screen flow | — |
| [`05-diagram`](skills/05-diagram/SKILL.md) | Inline-SVG figure sheets · annotated flowcharts / state machines | — |
| [`06-slides`](skills/06-slides/SKILL.md) | Keyboard-driven slide deck (no Keynote) | `slides.html` |
| [`07-research`](skills/07-research/SKILL.md) | Feature explainer (TL;DR + tabs + FAQ) · interactive concept explainer | `concept.html` |
| [`08-report`](skills/08-report/SKILL.md) | Weekly status report · incident postmortem | `status.html` `postmortem.html` |
| [`09-editor`](skills/09-editor/SKILL.md) | Drag-to-triage board · feature-flag editor · prompt tuner — **always with a Copy/Export button** | `prompt.html` |

## The 6 production constraints

Every HTML output the agent produces must satisfy:

1. **Single-file self-contained** — HTML, CSS, JS, SVG all inline. No CDN, no `npm install`, no build.
2. **`file://` runnable** — saves to disk, double-click to open, no server.
3. **Modern but restrained** — system font stack, warm palette from `shared/base.css`, restrained motion.
4. **Real content** — no `Lorem ipsum`, no `User A`. Concrete scenarios, real names, real numbers.
5. **Editors must export** — every interactive page has a "Copy as markdown / Copy diff / Copy prompt" button so UI state can flow back to the agent.
6. **Desktop-responsive** — 1280px laptop and 1920px monitor both look right.

## Try the templates without installing

```bash
git clone https://github.com/Azhi-ss/html-effectiveness.git
cd html-effectiveness/templates

# Open any template in your default browser
xdg-open concept.html         # Linux
open concept.html             # macOS
wslview concept.html          # WSL
explorer.exe concept.html     # Windows from WSL
```

The templates marked with **interactive** (`concept.html`, `slides.html`, `prompt.html`, `diff.html`) work fully offline — `concept.html` has a live consistent-hashing ring you can add/remove nodes from; `prompt.html` has a working live-preview prompt editor with copy-to-clipboard.

## Manually installed via clone

If you'd rather skip `npx`:

```bash
# As a user-level skill
git clone https://github.com/Azhi-ss/html-effectiveness.git \
  ~/.cursor/skills/html-effectiveness

# Or symlink so both clients share one source of truth
git clone https://github.com/Azhi-ss/html-effectiveness.git ~/skills/html-effectiveness
ln -s ~/skills/html-effectiveness/skills    ~/.cursor/skills/html-effectiveness
ln -s ~/skills/html-effectiveness/skills    ~/.claude/skills/html-effectiveness
ln -s ~/skills/html-effectiveness/templates ~/.cursor/skills/html-effectiveness/templates
ln -s ~/skills/html-effectiveness/templates ~/.claude/skills/html-effectiveness/templates
```

> The Skill files live under `skills/`, templates under `templates/`. The installer ensures `templates/` ends up alongside `skills/SKILL.md` so the relative `../templates/*.html` references in sub-skills resolve correctly. If you symlink manually, mirror that layout.

## Repository layout

```
html-effectiveness/
├── package.json              ← name, bin → install.js, version
├── install.js                ← npx entry; copies to target dirs
├── README.md
├── LICENSE
│
├── skills/                   ← the actual Skill (what gets installed)
│   ├── SKILL.md              ← main router: decision framework + 9-category routing
│   ├── shared/
│   │   ├── base.css          ← design tokens + shared component CSS
│   │   └── components.html   ← reusable HTML snippet library
│   ├── 01-explore/SKILL.md   ← exploration & planning
│   ├── 02-review/SKILL.md    ← code review & understanding
│   ├── 03-design/SKILL.md    ← design system & components
│   ├── 04-proto/SKILL.md     ← animation & clickable flows
│   ├── 05-diagram/SKILL.md   ← SVG figures & flowcharts
│   ├── 06-slides/SKILL.md    ← keyboard slide decks
│   ├── 07-research/SKILL.md  ← feature & concept explainers
│   ├── 08-report/SKILL.md    ← status & postmortem
│   └── 09-editor/SKILL.md    ← drag/configure/prompt editors
│
└── templates/                ← 9 single-file ready-to-fork templates
    ├── compare.html          ← 3-column approach comparison
    ├── plan.html             ← implementation plan / RFC
    ├── pr.html               ← PR writeup (author side)
    ├── diff.html             ← PR review (reviewer side, annotated diff)
    ├── status.html           ← weekly engineering status
    ├── postmortem.html       ← incident report / RCA
    ├── concept.html          ← interactive concept explainer (working ring viz)
    ├── slides.html           ← 6-slide keyboard deck
    └── prompt.html           ← prompt tuner with live preview
```

## Versioning

Current: **v0.2.0** — first npm-distributable release with sub-skill routing.

- v0.1 (deprecated) — single-file SKILL.md monolith.
- v0.2 — npm package + 9 sub-skills + 9 templates + `shared/`.

Future versions will be backwards-compatible at the SKILL.md level so existing references keep working.

## Acknowledgements

This skill systematizes the 20 patterns from Thariq Shihipar's [The unreasonable effectiveness of HTML](https://thariqs.github.io/html-effectiveness/) into a reusable agent decision framework, shared design tokens, and forkable templates. Credit and thanks to the original.

## License

MIT — see [LICENSE](LICENSE).

## Issues & contributions

Bug reports and pattern suggestions: <https://github.com/Azhi-ss/html-effectiveness/issues>
