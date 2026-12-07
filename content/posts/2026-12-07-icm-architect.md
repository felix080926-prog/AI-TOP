---
title: "一天涨2723星：AI 智能体的编排代码全省了"
date: 2026-12-07
draft: false
categories: ["AI Agent"]
tags: ["AI Agent"]
cover:
    image: "covers/2026-12-07.webp"
    hiddenInList: false
---

12 月 6 日到 7 日，GitHub 日榜第一的位置上坐着的不是新模型，也不是哪家大厂的框架，而是一份用文件夹写成的 Agent 技能——RinDig/icm-architect。它 24 小时涨了 2723 颗星，总星数来到 7360，直接拿下当日星标增量榜首。掘金、腾讯云开发者社区和几篇英文技术博客在同一个 24 小时窗口里先后写了它，英文博客 explainx.ai 给出的单日增量是 2810 颗。

![RinDig/icm-architect 的 GitHub 仓库页，4 个顶层文件夹，没有一行编排代码](https://kongchang.com/media/screenshots/source/64200_0.png)

一个几乎没有代码、只有 4 个顶层文件夹的技能，涨得比模型发布还快。这件事本身，比项目更值得琢磨。

## 多 Agent 框架的账，正在被重新算

CrewAI、LangChain、AutoGen 这一批框架把多步编排、记忆管理、工具调用、错误恢复都做完了，也确实能用。但它们带出一个新问题：编排代码本身成了新的复杂度来源。调试的时候，你往往要同时追踪两件事——代码逻辑走到哪了，Agent 状态停在哪了。两边一对不上，排查就得从头翻。

icm-architect 的赌注是：对「顺序执行、每一步都要人看一眼」的工作流来说，控制面可以简单得多。它把顺序写进文件夹编号，把上下文范围写进层级，把状态写进普通 markdown 文件。一个 Agent 在对的时刻读对的文件，就能做完原本需要多 Agent 框架才做得完的事；而人只要打开文件夹，就能看见系统现在走到哪一步——这是代码编排给不了的。

## 这个技能具体做什么

icm-architect 是 ICM（Interpretable Context Methodology）方法论的开源实践，遵循开放的 Agent Skills 格式，凡是会读 `SKILL.md` 的 Agent 都能挂上：Codex、Gemini CLI、Claude Code、Cursor、GitHub Copilot，Hermes Agent 也在列表里。

> 🔗 **项目地址：https://github.com/RinDig/icm-architect**

它有两种工作模式。Build 模式从你对自己工作的描述里提取出结构——有哪些阶段、哪里需要检查、什么是每次都变的、什么是固定的——然后搭出最小可用的工作区。Restructure 模式反过来：审计一个已经乱掉的文件夹，把每个文件分类成目录（catalog）、契约（contract）、工厂（factory）、产物（product）或死文件（dead），找出谁在引用谁，先给一份迁移方案等你批准，再动手迁移和校验。

所有工作区都由三个原语搭出来：一个**序列**（编号步骤，上一步的产物就是下一步的输入）、一个**书架**（一摞同形状的文件）、一个**目录**（一个只负责指路、不存内容的小文件）。在它们之上有五种成熟形态：Pipeline、Record library、Knowledge bundle、Context map、System map，而且可以互相嵌套。

![ICM 工作区的典型结构：AGENTS.md 入口 + 编号阶段 + 每阶段一份 CONTEXT.md 契约](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/nd5179uimbre62tsg8oe.png)

每个阶段结尾都停在一个 check 上——可以是人、一个脚本，或者一个小模型。这样走错一步，会在下一步放大它之前先被拦下来。它的验收标准叫 walk test：一个没有任何记忆的 Agent，只靠这些文件，能不能自己定位、动手、报告状态。

## 装起来只要两条命令

它不需要装依赖，本质就是往 Agent 的技能目录里放一个文件夹，文件夹名必须保持 `icm-architect`：

```bash
git clone https://github.com/RinDig/icm-architect.git

# Claude Code：全局放 ~/.claude/skills/，项目内放 .claude/skills/
cp -r icm-architect ~/.claude/skills/icm-architect

# Codex 和 Gemini CLI 可以共用一份，省得装两遍
cp -r icm-architect ~/.agents/skills/icm-architect
```

装完在对话里直接说 `ICM this`、`structure this for agents` 或者 `build me a workspace for X` 就会触发。工作区建好之后，仓库里的几个标准库 Python 脚本会被复制进工作区的 `_tools/`，可以自己跑：

```bash
python3 _tools/links.py    # 校验工作区里的链接和输入路径是否都能解析
python3 _tools/viz.py      # 把工作区画成一张可交互的图
python3 _tools/index.py    # 为书架目录生成一行一条的索引
```

一个 Pipeline 形态的工作区长这样，可以直接当模板对照：

```text
workspace/
├─ AGENTS.md              身份 + 路由表，控制在 60 行内
├─ CONTEXT.md             整条流水线一屏看完
├─ stages/
│  ├─ 01_research/        {CONTEXT.md, references/, output/}
│  ├─ 02_script/
│  └─ 03_production/
├─ _shared/               每次运行都要读的规则、语气、设计规范
├─ _tools/                各阶段调用的脚本
└─ setup/questionnaire.md 一次性配置
```

## 值得关注，但别急着当生产架构

![把文件夹结构当作 Agent 架构：层级承载上下文范围，编号承载顺序](https://aifrontierpost.com/articles/icm-architect-folder-structure-agent-workspace-tutorial/cover.webp)

这套方法的边界也很清楚。纯文件结构擅长表达线性流程和层级关系，遇到条件分支、循环、并行这些真正的动态逻辑就吃力，目前公开的案例也偏线性。状态放在 markdown 里、目录结构当架构，意味着多人同时编辑会有文件冲突和状态覆盖的风险，它更像中小规模、中低并发的知识与流程工作台，而不是带事务控制的生产系统。仓库目前没有发布过任何 release，最近一次提交还在 10 月下旬，热度是这两天刚起来的，工程成熟度需要时间验证。

它适合的场景其实挺具体：内容生产、研究分析、合规审查这类文档驱动、每一步都要人拍板的流程；也适合已经在用 Codex CLI 或 Gemini CLI 做自动化、想花二十分钟把现有 prompt 改造成可维护结构的团队。项目是 MIT 许可，方法论本身有论文支撑（arXiv:2603.16021，Van Clief 与 McDermott）。一天涨 2723 星未必说明它已经赢了，但它至少把一个被忽略的问题摆到了台面上：编排这件事，也许不该只用代码来写。
