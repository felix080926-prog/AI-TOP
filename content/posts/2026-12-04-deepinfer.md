---
title: "DeepSeek 开源昇腾大模型推理代码"
date: 2026-12-04
draft: false
categories: ["本地部署 & 省钱"]
tags: ["本地部署 & 省钱"]
cover:
    image: "covers/2026-12-04.webp"
    hiddenInList: false
---

12 月 1 日晚，DeepSeek 在官方公众号发了一则公告：正式开源 DeepInfer 在华为昇腾平台上的生产级推理代码。

公告本身不长，但里面有两句话值得单独拎出来。一句是"本次开源版本系统性地优化了核心算子、通信与内存管理、推理流程与任务调度"；另一句是，基于这些优化，DeepInfer 在华为昇腾平台上实现了全球第一梯队的低延迟和经济性，并在生产环境中承接了 DeepSeek V4.1 Flash 的大规模用户流量。

后半句的分量在"生产环境"这四个字上——不是实验室跑分，也不是样机演示，是真实用户流量。

## 数据摊开看，差距和进步都很明显

DeepSeek 这次罕见地把线上运行数据一起放了出来。观测时间段是北京时间 12 月 1 日 16:00 到 18:00，机型为昇腾 950DT-PC16 UBL128，平均输入长度 98.44K tokens，平均输入缓存命中率 97.20%。

| 指标 | 昇腾 950DT | 某竞品 |
| --- | --- | --- |
| prefill 每卡满载吞吐（不含缓存命中） | 26.03K tps | 77.74K tps |
| prefill 每卡满载吞吐（含缓存命中） | 929.6K tps | 2.776M tps |
| 首字时延 TTFT P50 | 277 ms | 205 ms |
| 首字时延 TTFT P90 | 459 ms | 380 ms |
| decode 每卡吞吐 | 7.409K tps | 17.84K tps |
| 单流输出速度 | 137.9 tps | 238.9 tps |
| 每卡每小时收入（按闲时价） | $17.6 / ¥117.9 | $47.5 / ¥318.1 |

![昇腾 950 上的 prefill 性能曲线：吞吐与时延](https://raw.githubusercontent.com/deepseek-ai/DeepInfer/HEAD/doc/images/prefill_pareto_ascend.png)

差距是明摆着的：单卡吞吐大致是竞品的三分之一上下，首字时延慢 70 毫秒左右。但另一面同样明摆着——这套系统已经在昇腾上跑真实业务，而且给出了能换算成收入的商业口径。

这就是这则公告被反复讨论的原因。过去两年国产算力上的进展，大多停在"能跑通"这一步；而这次是真实流量跑在昇腾上，账也算得出来。有技术社区的答主把它概括成三个阶段：能跑、跑满、大规模商用，这次算是把第三步走完了。

再往深一层看，模型给的是能力，引擎给的是单位成本。同一张卡、同一份权重，调度写得好坏能差出一倍吞吐。厂商开源模型权重是常事，但把自己线上服务在用的那套推理系统交出来，在头部大模型公司里这是头一回。这份代码就是 DeepInfer。

> 🔗 **项目地址：https://github.com/deepseek-ai/DeepInfer**

## 交出来的是一套生产内核

DeepInfer 是支撑 DeepSeek 大规模线上服务的推理框架，本次开源放出的部分是离线推理内核，也就是大规模服务真正需要的那部分核心能力。GitHub 上这个仓库已经攒了 2.7 万 Star，今天还涨了 80。

已注册的模型只有一个：DeepSeek-V4.1-Flash。硬件上，英伟达 SM100 GPU 和华为昇腾 950 NPU（需要 aarch64 主机）是两个平级的构建目标，靠一个环境变量 `DEEPINFER_ACCELERATOR` 切换。许可证是 Apache 2.0，可以商用、可以改、可以再分发。

放出来的东西相当具体：

- 算子栈：FlashMLA、DeepGEMM、DeepEP、TileKernels、DeepSelect，外加一批自研的 TileLang 算子
- 并行策略：Attention DP / balanced CP，MoE 走专家并行加 EPLB，也就是动态重排专家，避免热门专家全挤在一张卡上
- 解码加速：DSpark 配合置信度调度的验证
- 异步调度：CPU 侧的批次调度和设备执行重叠，默认开启
- 一致性能力：batch-invariant 推理（不同批次组成下结果保持一致）、确定性采样、结构化输出（用正则、JSON Schema 或 EBNF 语法约束生成）

![昇腾 950 上的 decode 性能曲线：吞吐与单用户速度](https://raw.githubusercontent.com/deepseek-ai/DeepInfer/HEAD/doc/images/decode_pareto_ascend.png)

值得注意的是，README 把"没给什么"写得同样清楚。一套完整的在线推理服务还需要 KV cache 系统、VE/Prefill/Decode 分离编排、以及跨数据并行副本的负载均衡，这三块本次没有包含。另外，所有性能数字都是官方口径，目前没有第三方复现——看趋势和量级可以，直接当 SLA 写进合同就不合适。

![SM100 GPU 上的 prefill 性能曲线](https://raw.githubusercontent.com/deepseek-ai/DeepInfer/HEAD/doc/images/prefill_pareto.png)

## 装起来只要两条命令

前置条件写得明确：Linux、GCC 13.0 以上、Python 3.12；英伟达侧需要 CUDA 13.2 以上，昇腾侧需要 CANN 9.3。先建一个干净的 Python 3.12 环境，然后构建：

```bash
# 昇腾平台把 nvidia 换成 ascend
export DEEPINFER_ACCELERATOR=nvidia
./build.sh
```

构建完成后，跑一条命令就能验证：

```bash
python examples/offline_inference.py
```

默认权重 `deepseek-ai/DeepSeek-V4.1-Flash-1017` 会在首次运行时下载到 Hugging Face 缓存，也可以设置 `DEEPINFER_HF_MODEL_DIR` 指向本地副本。

## 为什么值得关注

英伟达真正的护城河从来不只是芯片，还有 CUDA 那套开发者生态。过去从英伟达迁到昇腾，往往要重写算子和调度；现在有了一份经过大流量验证的参考实现，迁移的起点不一样了。

对做推理部署的团队来说，能直接研究一套扛过真实流量的引擎实现，比自己从算子开始一个个试错要省事得多。对用昇腾集群的企业来说，基于这套代码部署 DeepSeek，不再只是"保供背景下的备选"，而是一个能承接流量、账也算得过来的选项。

也要承认它的边界：目前只服务一个模型，完整在线服务还缺三块组件，性能数字也等着第三方验证。但"能跑起来、能扛住流量、能算得过账"这三步，这次算是往前走了不小的一截。
