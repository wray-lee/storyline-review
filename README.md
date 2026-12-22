<div align="center">

# 🧵 Storyline Review

### **Read-only structural check for whether a paper draft or slide deck actually carries the story you meant to tell**

*Topic-Sentence Chain · Claims & Figures · Pending Outcome Branches · Side Branches*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-blueviolet?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTEyIDJMMyA3djEwbDkgNSA5LTVWN2wtOS01eiIvPjwvc3ZnPg==)](https://docs.anthropic.com/en/docs/claude-code)
[![Multi-Harness](https://img.shields.io/badge/Works_with-Claude_%7C_Codex_%7C_Agy_%7C_Agents-0ea5e9)]()
[![Install with bunx](https://img.shields.io/badge/Install_with-bunx_|_npx-success?logo=bun)](https://bun.sh)
[![Platform](https://img.shields.io/badge/Platform-Win%20%7C%20Mac%20%7C%20Linux-brightgreen)]()

<br/>

**[English](README.md)** | **[简体中文](README.zh-CN.md)** | **[日本語](README.ja.md)**

<br/>

<p align="center">
  <img src="assets/architecture.svg" alt="Storyline Review Architecture" width="100%" />
</p>

</div>

---

## Why Storyline Review?

A manuscript can have solid experiments, clean statistics, and spotless prose—yet still confuse readers because a claim in the outline never made it into the argument, or two sound results read like a contradiction without the bridge between them.

**Storyline Review** checks **only the line of argument**—never sentence-level style or statistical validity. It is strictly **read-only**: it never edits your paper or deck, quotes exact lines, refuses to invent numbers (marking missing values `[AUTHOR: ...]`), and gives you one ordered break list with concrete repair shapes.

---

## The Four Checks

<p align="center">
  <img src="assets/workflow.svg" alt="Storyline Review Workflow" width="100%" />
</p>

| Check | What it verifies | What it flags |
|:---|:---|:---|
| **1. Topic-sentence chain** | Maps first sentence of every argument paragraph (or main slide title) to the author's N-sentence storyline. | Missing storyline sentences (**breaks**), contradictory adjacent claims without a bridge, method/number openers hiding the real claim (**buried claims**), and deck claims appearing only in speaker notes. |
| **2. Claims & figures (both directions)** | Every claim cites evidence; every figure panel is cited in the text. Builds a per-panel citation count table for LaTeX (`2C`, `2B and 2C`, `2B–D`, `\ref{}`). | Unsupported claims, uncited figure panels, stray result placeholders, and undrawn panels. |
| **3. Pending result branches** | Named conclusion places (title, abstract/summary, concluding sentence) give a crisp answer for each outcome (positive/null or preregistered list), using body + declared sidecar. | Wishy-washy sentences that read acceptably under both outcomes (answering neither), and placeholders like `[AUTHOR: title]`. |
| **4. Side branches** | Separates material that serves a storyline sentence (including necessary setup) from detours. | Unlinked paragraphs/figures, "same equation rewritten" extensions, and method details buried inside results paragraphs. |

Also works as a **review dimension** inside automated paper-review briefs (such as [`paper-orchestra`](https://github.com/wray-lee/paper-orchestra)), returning the ordered break table directly.

---

## Quick Start

### 1. Install (`bunx` or `npx`)

**With `bunx` (Recommended):**
```bash
bunx github:wray-lee/storyline-review
```

**Or with `npx`:**
```bash
npx github:wray-lee/storyline-review
```

<details>
<summary><b>Multi-harness & custom path options</b></summary>

```bash
bunx github:wray-lee/storyline-review --harness codex
bunx github:wray-lee/storyline-review --harness agy
bunx github:wray-lee/storyline-review --harness agents
bunx github:wray-lee/storyline-review --harness all
bunx github:wray-lee/storyline-review --path /custom/path/to/skills/storyline-review
```
</details>

### 2. Usage

```bash
# Review a LaTeX manuscript against an outline storyline
/storyline-review Review paper/main.tex against outline/main-line.md

# Review a slide deck before a group meeting or talk
/storyline-review Is the storyline coherent in slides/progress.pptx?
```

---

## Repository Structure

```
storyline-review/
├── SKILL.md              # 4-check read-only storyline audit protocol
├── install.ts            # Multi-harness installer source (TypeScript)
├── install.js            # Compiled CLI entrypoint for bunx / npx
├── tsconfig.json         # TypeScript compiler config
├── package.json          # CLI bin & build configuration
├── LICENSE               # MIT License
├── assets/
│   ├── architecture.svg
│   └── workflow.svg
├── README.md             # English documentation
├── README.zh-CN.md       # 简体中文文档
└── README.ja.md          # 日本語ドキュメント
```

---

## License

Distributed under the [MIT License](LICENSE).

<div align="center">
<sub>Built for <a href="https://docs.anthropic.com/en/docs/claude-code">Claude Code</a>, <a href="https://github.com/openai/codex">Codex</a>, and <a href="https://geminicli.com">Antigravity / Gemini CLI</a> · Read-only, sharp argument checks 🧵</sub>
</div>
