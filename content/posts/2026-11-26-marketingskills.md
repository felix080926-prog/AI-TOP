---
title: "给 AI Agent 配上 53 个营销技能包"
date: 2026-11-26
draft: false
categories: ["AI Agent"]
tags: ["AI Agent"]
cover:
    image: "covers/2026-11-26.webp"
    hiddenInList: false
---

AI 编程助手写代码已经挺顺手，可一让它碰营销的活，输出就明显发虚：文案像套模板，SEO 建议空泛，问到转化率问题只会回一句“优化落地页”。

问题不在模型缺营销常识，而在它缺一套按专业流程拆开、能在具体场景里逐步执行的操作手册。营销恰恰是最吃流程和经验的领域。

GitHub 上有个项目专门补这块：coreyhaines31/marketingskills。它把营销工作拆成 53 个能被 AI agent 直接调用的技能，覆盖转化率优化、文案、SEO、数据分析、增长工程等方向。装进 Claude Code、Codex、Cursor 这类工具后，agent 遇到对应任务会自动加载合适的技能。

**项目地址：**https://github.com/coreyhaines31/marketingskills

![coreyhaines31/marketingskills 项目主图](https://opengraph.githubassets.com/1/coreyhaines31/marketingskills)

它和那种“丢一堆提示词模板”的合集不太一样。整个库用开放的 Agent Skills 格式组织，每个技能是一份 markdown 手册，写清了适用场景、操作步骤和判断标准。以 CRO 技能为例，它不是笼统地建议“提高转化”，而是带着 agent 逐项检查页面，再按预期收益给修改项排优先级。

一个关键设计是：product-marketing 这个技能被当成地基，其它技能执行前都会先读它，拿到产品定位、目标用户和品牌调性再动手。这样产出的内容是贴着产品本身写的，而不是放之四海皆准的套话。技能之间还能互相调用——一次 SEO 审计结束，可以顺着链路接上一次文案改写。

![Marketing Skills 官网首页](https://marketing-skills.com/opengraph-image?6e4253b89031208a)

从发布到现在，这个仓库已经攒了 6.2 万 Star，今天单日又涨了 577；最新版本 v2.14.28 在 11 月 23 日发布，迭代频率很高。它由营销人 Corey Haines 维护，MIT 协议开源。

## 装起来只要几步

最省事的方式是用 npx 直接装：

```
npx skills add coreyhaines31/marketingskills
```

命令会自动识别本机装了哪些 agent，并询问安装位置。只想装其中几个技能，可以指定名称：

```
npx skills add coreyhaines31/marketingskills --skill cro copywriting
```

用 Claude Code 的话，也可以走它内置的插件市场：

```
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

装完开个新会话，用大白话描述需求即可，agent 会自己匹配对应技能；想确认有没有加载，直接问它有哪些技能可用。

![Marketing Skills 讲解视频封面](https://i.ytimg.com/vi/4yn-mZmhV74/maxresdefault.jpg)

客观地说，这套技能更适合有动手能力的技术营销人和独立开发者——需要愿意在终端里跑命令、把技能接进自己的工作流。如果只是想要一个开箱即用的营销工具，它并不省事；但对那些已经在用 AI 编程助手、又希望它在营销任务上少说废话多干实事的人来说，这 53 份手册相当于给 agent 补了一套营销训练。
