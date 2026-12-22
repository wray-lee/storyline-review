<div align="center">

# 🧵 Storyline Review

### **只读检查论文草稿或幻灯片是否真正讲通了你的主线逻辑**

*主题句链 · 论断与图表双向核对 · 待定结果分支 · 跑题支线排查*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-blueviolet?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTEyIDJMMyA3djEwbDkgNSA5LTVWN2wtOS01eiIvPjwvc3ZnPg==)](https://docs.anthropic.com/en/docs/claude-code)
[![Multi-Harness](https://img.shields.io/badge/支持工具-Claude_%7C_Codex_%7C_Agy_%7C_Agents-0ea5e9)]()
[![通过 bunx 安装](https://img.shields.io/badge/%E5%AE%89%E8%A3%85%E6%96%B9%E5%BC%8F-bunx_|_npx-success?logo=bun)](https://bun.sh)
[![Platform](https://img.shields.io/badge/Platform-Win%20%7C%20Mac%20%7C%20Linux-brightgreen)]()

<br/>

**[English](README.md)** | **[简体中文](README.zh-CN.md)** | **[日本語](README.ja.md)**

<br/>

<p align="center">
  <img src="assets/architecture.svg" alt="Storyline Review 架构图" width="100%" />
</p>

</div>

---

## 🌟 为什么需要 Storyline Review？

一篇稿子哪怕实验扎实、统计过关、语法流畅，也经常会在交付前出现“主线断了”的情况：大纲里明明有一句关键论断，正文里却没写出来；或者前后两个都对的结果之间少了过渡，让读者一眼看过去像自相矛盾。

**Storyline Review** 只管**论证主线**这一件事（不管文风润色或代码统计）。它严格**只读**：绝不修改你的稿件或 PPT，所有问题都引用原文，绝不编造数字（缺项标注 `[AUTHOR: ...]`），最后给出一张按影响力排序的断点清单和第一步修改建议。

---

## 🔄 四项核心检查

<p align="center">
  <img src="assets/workflow.svg" alt="Storyline Review 流程" width="100%" />
</p>

| 检查项 | 核查内容 | 抓出什么问题 |
|:---|:---|:---|
| **1. 主题句链（Topic-sentence chain）** | 提取每个论证段首句（PPT 取主页面标题），逐条映射回作者的 N 句主线。 | 漏掉的主线句（**break**）、缺少桥梁的相邻“假矛盾”、拿方法/数字当首句藏住结论（**buried claim**），以及只写在演讲者备注里的论断。 |
| **2. 论断与图表双向核对** | 每条论断有证据支撑；每个图面板在正文至少引用一次（LaTeX 自动统计 `2C`、`2B and 2C`、`2B–D`、`\ref{}`）。 | 缺证据的论断、零引用图面板、遗留占位符、未绘制的面板。 |
| **3. 待定结果分支（Pending branches）** | 对尚未出结果的数据/实验/裁决，核对标题、摘要与结论等指定位置是否为每种结果（阳性/阴性或预注册列表）写出了明确答案。 | 两头讨好的含糊措辞（对正反结果都能读通，其实谁也没回答）以及 `[AUTHOR: title]` 这类空占位。 |
| **4. 跑题支线（Side branches）** | 区分后续论断依赖的必要铺垫与无关支线。 | 没服务任何主线句的段落/图、“同一公式重写一遍”的扩展节、埋在 Results 里的 Methods 细节。 |

也可以作为独立评审维度嵌入论文评审流水线（例如 [`paper-orchestra`](https://github.com/wray-lee/paper-orchestra)），直接返回断点表格。

---

## 🚀 快速上手

### 1. 一行命令洁净安装（`bunx` 或 `npx`）

**使用 `bunx`（推荐）：**
```bash
bunx github:wray-lee/storyline-review
```

**或者用 `npx`：**
```bash
npx github:wray-lee/storyline-review
```

<details>
<summary><b>多工具与自定义路径安装参数</b></summary>

```bash
bunx github:wray-lee/storyline-review --harness codex
bunx github:wray-lee/storyline-review --harness agy
bunx github:wray-lee/storyline-review --harness agents
bunx github:wray-lee/storyline-review --harness all
bunx github:wray-lee/storyline-review --path /custom/path/to/skills/storyline-review
```
</details>

### 2. 日常使用

```bash
# 按大纲主线检查 LaTeX 稿件
/storyline-review 对照 outline/main-line.md 检查 paper/main.tex 的主线连贯性

# 组会前检查 PPT 幻灯片
/storyline-review slides/progress.pptx 的主线讲通了吗？
```

---

## 📁 仓库结构

```
storyline-review/
├── SKILL.md              # 4 项只读主线核查协议
├── install.ts            # 多工具安装脚本源码（TypeScript）
├── install.js            # 编译后的 bunx / npx 入口文件
├── tsconfig.json         # TypeScript 编译配置
├── package.json          # CLI 与构建配置
├── LICENSE               # MIT 开源协议
├── assets/
│   ├── architecture.svg
│   └── workflow.svg
├── README.md             # English documentation
├── README.zh-CN.md       # 简体中文文档
└── README.ja.md          # 日本語ドキュメント
```

---

## 📄 开源协议

基于 [MIT License](LICENSE) 开源。

<div align="center">
<sub>适用于 <a href="https://docs.anthropic.com/en/docs/claude-code">Claude Code</a>、<a href="https://github.com/openai/codex">Codex</a> 与 <a href="https://geminicli.com">Antigravity / Gemini CLI</a> · 只读精准排查主线断点 🧵</sub>
</div>
