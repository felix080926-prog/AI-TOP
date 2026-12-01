---
title: "AI 编码总跑偏？先让它把需求问清楚"
date: 2026-11-30
draft: false
categories: ["AI 编程"]
tags: ["AI 编程"]
cover:
    image: "covers/2026-11-30.webp"
    hiddenInList: false
---

用 AI 编码助手的人大概都碰过这种情况：丢一句「做个任务管理 CLI」，它就开始自己猜数据模型、猜存储方式、猜 ID 规则。等你 review 到第三个文件，才发现方向从一开始就偏了。

问题往往不在模型能力，而在输入——需求还没被问清楚，代码已经写起来了。

GitHub 上的 Ouroboros 想补的就是这一环。它把自己定位成一个本地优先的「Agent OS」，位置很清楚：坐在你已经在用的 Claude Code、Codex CLI、Gemini CLI 这类编码工具前面，先把需求问清楚，再交给它们动手写。

**项目地址：**https://github.com/Q00/ouroboros

![Ouroboros 项目主视觉](https://raw.githubusercontent.com/Q00/ouroboros/main/docs/images/social-preview.png)

## 先把需求问成一份规约

它的流程是「访谈 → 定型 → 执行 → 评估 → 演化」。你说要做个什么，它先像苏格拉底一样追问：数据存哪、ID 怎么生成、边界在哪、失败怎么处理。把这些平时被默默假设掉的点一条条问出来，凝结成一份不可变的规约（它叫 Seed），才允许进入执行。规约没定型之前，不会动手写代码。

![Ouroboros 的访谈流程：先把需求追问成一份规约](https://raw.githubusercontent.com/Q00/ouroboros/main/docs/images/7-ooo-interview-framed.gif)

## 不让 agent 看见判分标准

更有意思的是验收。多数框架会把验证命令和预期结果直接贴进给模型的提示里，可一旦模型看得见断言，「糊弄断言」就永远比真正实现需求省力。Ouroboros 反着来：判分标准和预期结果不进交给执行 agent 的成功契约，连命令输出的末尾都过滤掉断言字符串，逼模型老老实实把功能做出来。

评估本身也分三阶段递进：先跑零成本的确定性检查，再上语义判断，最后才动用多模型共识。能靠便宜手段否掉的，绝不送去烧 LLM 判分的钱。跑挂了就进入一个有预算上限的演化循环，收敛、停滞或预算耗尽都会让它停下来，不会无限自我迭代。

![Ouroboros 控制台：在 Chat 里输入目标即可跑完访谈、规约、构建和验收](https://raw.githubusercontent.com/Q00/ouroboros/main/docs/images/console-tour-en.gif)

## 装起来只要一条命令

macOS / Linux / WSL 2 直接跑：

```
curl -fsSL https://raw.githubusercontent.com/Q00/ouroboros/main/scripts/install.sh | OUROBOROS_INSTALL_REF=readme bash
```

装完浏览器会自动打开一个控制台，帮你把本机已有的编码 agent 接上，之后在 Chat 里打一句目标、选 Interview（追问到清楚）或 Auto（自己补齐缺口）就能跑。不想用控制台，也可以走 pip（需要 Python 3.12 以上）：

```
pip install 'ouroboros-ai[mcp,tui]' && ouroboros setup --runtime claude-cli
```

它一共能接十几种运行时，Claude Code、Codex CLI、Copilot CLI、OpenCode、Gemini CLI、Kiro、Goose 这些都在名单里。

## 适合谁用

如果一个团队经常出现「做到一半发现需求理解错了、只能返工」，或者手里同时跑着好几个编码 agent、想要一层统一的规约和验收，它值得看一眼。目前项目还是 0.x 版本，命令面没完全稳定，接入正式流程前最好先拿一个小项目试跑。从开源到现在，它已经攒了 6.4k Star。
