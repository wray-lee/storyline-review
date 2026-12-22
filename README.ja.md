<div align="center">

# 🧵 Storyline Review

### **論文ドラフトやスライド資料が「著者の伝えたいストーリーライン」を通せているかを読み取り専用で検証するスキル**

*トピックセンテンス連鎖 · 主張と図表の双方向照合 · 未確定結果の分岐 · 脇道の整理*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-blueviolet?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTEyIDJMMyA3djEwbDkgNSA5LTVWN2wtOS01eiIvPjwvc3ZnPg==)](https://docs.anthropic.com/en/docs/claude-code)
[![Multi-Harness](https://img.shields.io/badge/対応ツール-Claude_%7C_Codex_%7C_Agy_%7C_Agents-0ea5e9)]()
[![bunx でインストール](https://img.shields.io/badge/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-bunx_|_npx-success?logo=bun)](https://bun.sh)
[![Platform](https://img.shields.io/badge/Platform-Win%20%7C%20Mac%20%7C%20Linux-brightgreen)]()

<br/>

**[English](README.md)** | **[简体中文](README.zh-CN.md)** | **[日本語](README.ja.md)**

<br/>

<p align="center">
  <img src="assets/architecture.svg" alt="Storyline Review アーキテクチャ" width="100%" />
</p>

</div>

---

## 🌟 なぜ Storyline Review を使うのか？

実験も統計も文章表現も整っているのに、アウトラインにあったはずの主張が本文から抜け落ちていたり、正しい2つの結果の間に橋渡しがなく矛盾に見えてしまったりすることはよくあります。

**Storyline Review** は**議論の筋道だけ**を専門に点検します（文体や統計の検証は別担当）。**完全な読み取り専用**で原稿やスライドを一切編集せず、原文引用と影響度順の破綻リスト、そして最初に行うべき修正指針を返します。

---

## 🔄 4つのチェック項目

<p align="center">
  <img src="assets/workflow.svg" alt="Storyline Review フロー" width="100%" />
</p>

| チェック | 検証内容 | 検出するもの |
|:---|:---|:---|
| **1. トピックセンテンス連鎖** | 各段落の先頭文（スライドはメインタイトル）を著者の N 文ストーリーラインへ対応付け。 | 抜け落ち（**break**）、橋渡し欠如の隣接矛盾、手法・数値が先頭で主張が埋もれた文（**buried claim**）、ノートのみに書かれた主張。 |
| **2. 主張と図表の双方向照合** | 主張に根拠があり、全パネルが本文から引用されているか確認（LaTeX の `2C` / `2B and 2C` / `2B–D` / `\ref{}` を集計）。 | 根拠のない主張、未引用パネル、プレースホルダ、未描画パネル。 |
| **3. 未確定結果の分岐** | 結果待ちの実験・判定について、タイトル・抄録・結論などの指定箇所が各結末ごとに明確な答えを持っているか確認。 | どちらの結末にも読める曖昧な表現、および `[AUTHOR: title]` などの未記入箇所。 |
| **4. 脇道（Side branches）** | 後続の主張に必要な前提と不要な寄り道を分離。 | 主線に紐付かない段落・図、「同じ式の書き換え」に留まる拡張節、Results に混入した Methods 詳細。 |

[`paper-orchestra`](https://github.com/wray-lee/paper-orchestra) などの論文レビュー手順から1つの評価軸として呼び出し、表のみを返させることもできます。

---

## 🚀 クイックスタート

### 1. クリーンインストール（`bunx` または `npx`）

**`bunx` を使う場合（推奨）：**
```bash
bunx github:wray-lee/storyline-review
```

**`npx` を使う場合：**
```bash
npx github:wray-lee/storyline-review
```

<details>
<summary><b>マルチハーネス・カスタムパス指定</b></summary>

```bash
bunx github:wray-lee/storyline-review --harness codex
bunx github:wray-lee/storyline-review --harness agy
bunx github:wray-lee/storyline-review --harness agents
bunx github:wray-lee/storyline-review --harness all
bunx github:wray-lee/storyline-review --path /custom/path/to/skills/storyline-review
```
</details>

### 2. 使い方

```bash
# アウトライン主線に沿って LaTeX 原稿を検証
/storyline-review outline/main-line.md に対して paper/main.tex のストーリーラインを確認して

# 発表前にスライド資料を点検
/storyline-review slides/progress.pptx の流れは一貫していますか？
```

---

## 📁 リポジトリ構成

```
storyline-review/
├── SKILL.md              # 4項目の読み取り専用ストーリーライン検証手順
├── install.ts            # マルチハーネス対応インストーラ（TypeScript ソース）
├── install.js            # bunx / npx 用コンパイル済みエントリポイント
├── tsconfig.json         # TypeScript コンパイル設定
├── package.json          # CLI・ビルド設定
├── LICENSE               # MIT ライセンス
├── assets/
│   ├── architecture.svg
│   └── workflow.svg
├── README.md             # English documentation
├── README.zh-CN.md       # 简体中文文档
└── README.ja.md          # 日本語ドキュメント
```

---

## 📄 ライセンス

[MIT License](LICENSE) の下で公開されています。

<div align="center">
<sub><a href="https://docs.anthropic.com/en/docs/claude-code">Claude Code</a> · <a href="https://github.com/openai/codex">Codex</a> · <a href="https://geminicli.com">Antigravity / Gemini CLI</a> 対応 · 読み取り専用で筋道の抜けを逃さない 🧵</sub>
</div>
