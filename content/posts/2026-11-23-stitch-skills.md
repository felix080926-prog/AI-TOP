---
title: "让 AI 编码助手直接出 UI 设计稿"
date: 2026-11-23
draft: false
categories: ["AI 编程"]
tags: ["AI 编程"]
cover:
    image: "covers/2026-11-23.webp"
    hiddenInList: false
---

用编码 Agent 写前端，最常见的尴尬不是代码写不出来，而是写出来的界面「能跑，但不好看」：间距靠猜，配色随手挑，组件样式东一块西一块。让 Agent 自己设计，它没有审美坐标；把团队的设计规范讲清楚，又常常比写代码还费劲。

Google Labs 把这件事拆成了一个标准件。`google-labs-code/stitch-skills` 是一套围绕 Stitch（Google 的 AI 界面生成工具）构建的 Agent Skills 库，遵循 Agent Skills 开放标准，让 Codex、Claude Code、Cursor、Gemini CLI、Antigravity 这类编码助手直接具备「设计」这一环。

**项目地址：** https://github.com/google-labs-code/stitch-skills

![用一句话在 Stitch 里生成的多屏界面稿](https://codelabs.developers.google.com/static/design-to-code-with-antigravity-stitch/img/ce283054cd30c7ab.png)

### 它把设计和代码接成了一件事

这套库按用途分成三组：一组管设计（生成界面、修改屏幕、提取设计系统），一组管构建（把设计稿转成 React、React Native、React + Vite 等代码），一组是配套的辅助工具。真正值得说的是它两个方向都能走——手里已有前端代码，可以把页面反向还原成 Stitch 设计稿；拿到设计稿，又能直接生成带设计 token 的组件。不是单向导出，而是一个 agent 循环里来回打通。

第二个亮点是「设计规范文件化」。库里的技能围绕一个 DESIGN.md 工作：颜色、字体、间距这些规则被抽成一个 Agent 读得懂的文件，谁读都一样，换项目、换工具都能搬。传统做法是设计稿丢给开发、靠人对着抄；这里变成了一份可版本化、可复用的资产。

![编码 Agent 通过 Stitch MCP 读取设计，生成 DESIGN.md](https://codelabs.developers.google.com/static/design-to-code-with-antigravity-stitch/img/c472fdc2cc466bbb.png)

### 装起来只要几步

前置条件只有一个：先把 Stitch MCP server 配好——在 Stitch 设置里生成 API key，再按官方 MCP setup 文档把远端 server 注册进你的 Agent 环境。之后按用的工具选一条命令：

```bash
# Claude Code（装进当前项目）
npx plugins add google-labs-code/stitch-skills --scope project --target claude-code

# Cursor（装进当前工作区）
npx plugins add google-labs-code/stitch-skills --scope workspace --target cursor
```

Codex 走它自己的插件市场：

```bash
codex plugin marketplace add google-labs-code/stitch-skills --ref main
```

只想装其中几个技能，用 `npx skills add google-labs-code/stitch-skills` 按需挑选即可。注意技能之间有依赖，挑着装时要把它依赖的一并带上。

### 谁适合用

它解决的是「设计意图怎么被 Agent 稳定读到」这个问题，所以更适合已经在用 Stitch、并且把编码 Agent 接进工作流的团队——设计到代码、代码回设计两条路都能省掉大量手工对齐。如果只是让 Agent 写几个函数、或者根本不用 Stitch，这套技能的价值就很有限：skills 只是编排层，Stitch MCP 不通，它一步都走不了。README 里也写得很清楚，这不是 Google 官方支持的产品，动手前建议先过一遍 setup 文档，确认依赖和权限。

从接近 1.2 万 Star 的体量看，这套「官方出品的设计技能库」最近又回到了 GitHub Trending 前列，今天单日涨了 494 星。设计到代码这一环，正在从提示词技巧变成有标准、有文件的工程件。

