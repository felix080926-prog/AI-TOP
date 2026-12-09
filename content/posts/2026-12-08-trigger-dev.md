---
title: "AI 智能体工作流：断点续跑省 90% 重跑成本"
date: 2026-12-08
draft: false
categories: ["AI Agent"]
tags: ["AI Agent"]
cover:
    image: "covers/2026-12-08.webp"
    hiddenInList: false
---

让 AI 智能体跑一个长流程，最怕的不是它慢，是它跑到第八步挂了，然后从第一步重来。前面调过的模型、发过的请求、烧掉的 token，全部重付一遍。

这个痛点在 2026 年被反复提起。Martin Fowler 十一月那篇讲 long-horizon agents 的文章说得很直白：长时间运行的智能体本质上是个分布式系统，进程会崩、网络会断、消息会重复或延迟，而"进程活着这套循环就能跑"的假设，恰恰是最先失效的那一环。AWS re:Invent 2026 上，有工程师对比了同一套六步工作流用 AI 智能体和用 Step Functions 跑的成本，结论是前者贵出六倍——因为大家被迫用 LLM 去做它不该做的编排工作。

问题不在模型，在缺少一层"持久执行"（durable execution）：把每一步的状态记下来，进程崩了能接着从断点跑，已经完成的副作用不重做。

## 这个项目在做的事

Trigger.dev 就是把这一层做成开源的 TypeScript 框架。它的定位很直接——用普通异步函数写后台任务和 AI 工作流，部署后没有 serverless 的超时限制，任务可以跑几分钟、几小时甚至几天。

它的 Checkpoint-Resume System 是核心。任务在等待子任务或者遇到 `wait.for({ minutes: 5 })` 这类长暂停时，系统会用 CRIU（Checkpoint/Restore In Userspace）把任务整个状态打一个检查点——内存、CPU 寄存器、打开的文件描述符全都存下来，然后释放执行环境。等到该继续的时候，检查点被加载回一个新的执行环境，任务从离开的地方接着跑。

这件事的实际意义是：一个跑了八步的工作流在第九步崩溃，恢复时从第九步开始，前面八步的模型调用不会重做，token 不会重烧。

> 🔗 **项目地址：https://github.com/triggerdotdev/trigger.dev**

## 两个值得关注的点

**一是它把"等待"变成了不花钱的时间。** 长流程里最贵的往往不是计算，是等——等人工审批、等外部系统回调、等下一个时间窗口。Trigger.dev 在暂停期间释放资源，官方定价说明里写过，超过 5 秒的等待会被 checkpoint 且不计费。对需要 human-in-the-loop 的场景，它还提供 waitpoint token 作为人工审批的原语，流程停在关键决策点上等人拍板，而不是靠轮询空转。

**二是它不要求你学一套新的 DSL。** 任务就是普通的 TypeScript 异步函数，写在代码库里，跟着 git 走，本地能跑、能 review、能测试。这对已经在用 TypeScript 的团队意味着几乎没有迁移成本——不需要把业务逻辑翻译成另一种工作流描述语言。

项目从 2022 年底开源至今攒了 16912 个 Star，今天单日增长 766。Apache-2.0 协议，托管云和自托管两条路都通。

![Trigger.dev 项目主视觉](https://content.trigger.dev/github-header-banner.jpg)

## 装起来只要两条命令

在项目根目录跑 init，CLI 会引导你登录、选项目、装上 SDK 包，并生成一个 `/trigger` 目录和示例任务：

```bash
npx trigger.dev@latest init
```

然后启动本地开发服务，它会监听 `/trigger` 目录下的改动，把任务注册到平台并处理运行：

```bash
npx trigger.dev@latest dev
```

用 pnpm 或 yarn 的话，把 `npx trigger.dev@latest` 换成 `pnpm dlx trigger.dev@latest` 或 `yarn dlx trigger.dev@latest` 即可。

任务本身长这样，就是一个带 `id` 的异步函数，`run()` 里面可以写跑很久的代码，没有超时：

```ts
import { task } from "@trigger.dev/sdk";

const helloWorld = task({
  id: "hello-world",
  run: async (payload: { message: string }) => {
    console.log(payload.message);
  },
});
```

从后端代码里触发它，拿到的 handle 可以用来查状态、取消和重试：

```ts
import { helloWorld } from "./trigger/hello-world";

async function triggerHelloWorld() {
  const handle = await helloWorld.trigger({ message: "Hello world!" });
  console.log("Task is running with handle", handle.id);
}
```

上线时把环境切到生产：

```bash
npx trigger.dev@latest deploy --env prod
```

![Trigger.dev 运行追踪视图](https://content.trigger.dev/trace-view.png)

## 为什么值得关注

![终端里的运行完成状态](https://trigger.dev/docs/images/terminal-completed-run.png)

AI 智能体从 demo 走向生产，卡住的往往不是模型能力，而是工程层的可靠性——重试、断点、并发、可观测性，这些在传统后端里早有成熟解法，到了智能体这里却被重新发明了一遍，而且经常发明得不好。

Trigger.dev 的思路是：别重造了，把这层做成标准件。它用 Apache-2.0 开源、支持自托管，也提供托管云版本，让团队可以先用起来、再决定要不要自己运维。适合正在把智能体从原型推向生产的 TypeScript 团队，尤其是那些已经被长任务重试和超时折磨过一轮的人。

从热度看，这个方向正在被更多人认可。16912 个 Star 里，很大一部分是过去一段时间在真实生产环境里踩过坑之后补的。
