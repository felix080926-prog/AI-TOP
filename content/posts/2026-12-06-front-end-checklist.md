---
title: "AI 审查前端代码：386 条规则一键跑完"
date: 2026-12-06
draft: false
categories: ["AI 编程"]
tags: ["AI 编程"]
cover:
    image: "covers/2026-12-06.webp"
    hiddenInList: false
---

AI 编码工具现在几乎人手一个，但让它审前端代码，一直有个说不清的尴尬：同一个组件，换个模型、换次会话，给出的建议可能完全不一样。哪些问题必须优先修，哪些其实可以忽略，AI 讲不出理由——它的前端知识来自训练数据里的碎片，缺一份能被验证的权威标准。

Front-End Checklist 想补的就是这块。它 2017 年从一份 Markdown 清单起步，如今重构为 v2.0：把前端最佳实践整理成 386 条结构化规则，覆盖 11 个类别，人类可以在网页上逐条勾选，AI 智能体则能通过 MCP 直接调用同一套规则库。换句话说，人和机器审的是同一份标准。

> 🔗 **项目地址：https://github.com/thedaviddias/Front-End-Checklist**

![Front-End Checklist 规则页：单条规则的优先级、说明与验证步骤](https://raw.githubusercontent.com/thedaviddias/Front-End-Checklist/main/docs/audits/2026-10-04-mcp-validation/assets/rule-hydration-desktop.png)

## 每条规则都带着依据，而不是一句「建议优化」

这份清单覆盖 HTML、CSS、JavaScript、性能、无障碍、SEO、安全、图片、测试、隐私、国际化 11 个类别。真正让它区别于普通 checklist 的，是每条规则的粒度：除了标题，还有 Critical / High / Medium / Low 的优先级、为什么要这么做、怎么验证、修复示例，以及规范来源。

优先级这一层尤其关键。安全头配置、图片 alt 文本这类属于 Critical，是上线前必须清掉的；一些情境性的改进则标为 Low。AI 拿到这份规则后，不再是把一堆建议平铺给开发者，而是能按严重程度排序。

![清单展开视图：规则可逐条勾选，带类别与优先级标签](https://raw.githubusercontent.com/thedaviddias/Front-End-Checklist/main/docs/audits/2026-10-04-mcp-validation/assets/checklist-expanded.png)

## 接进 MCP，让 agent 用同一套口径

v2.0 最实用的部分，是把规则库做成了托管 MCP 服务，暴露 11 个工具：`review_code` 用来审代码，`audit_url` 用来审线上页面，`search_rules` 做规则检索，`get_rule` 取单条规则的完整说明，`get_workflow` 则直接给出一套完整审查流程，比如上线前检查、Core Web Vitals 专项。

这个服务不需要注册，也没有 API key，规则本身是公开的。一个使用上的细节：部分客户端是懒加载 MCP 工具的，所以在提示词里明确点名这个 server，命中率会高不少。

![MCP 接入页：按客户端分标签给出配置方式](https://raw.githubusercontent.com/thedaviddias/Front-End-Checklist/main/docs/audits/2026-10-04-mcp-validation/assets/mcp-tabs-verified.png)

## 装起来就一行命令

接入 MCP 最快的方式是官方给的一行命令，要求 Node.js 18+，跑完重启编辑器即可：

```bash
pnpm dlx add-mcp https://mcp.frontendchecklist.io
```

如果用的工具支持 skills，也可以把审查流程装成可复用技能：

```bash
npx skills add frontendchecklist/skills
npx skills add frontendchecklist/skills --skill https
```

之后在对话里点名调用就行，官方给的示例提示词是这样的：

```text
Use the Front-End Checklist MCP to review this React component and report the highest-confidence findings first.
```

## 为什么值得关注

从 2017 年那张清单到现在，这个项目已经攒到 74,938 Star，今天一天又涨了 791，README 被翻译成 20 多种语言。

它解决的其实是一个很具体的问题：AI 写代码越来越快，但 review 环节的标准是散的。前端代码合入之前，到底该检查什么、哪些问题更严重、结论有没有依据——这份清单把这些从「靠人的经验」变成了可执行、可复核的流程。适合已经在用 AI 写前端、但 review 还靠人肉兜底的团队；如果只是个人小项目，它更像一份上线前的自查表。
