---
title: "大模型推理提速，英伟达这个开源引擎"
date: 2026-12-05
draft: false
categories: ["本地部署 & 省钱"]
tags: ["本地部署 & 省钱"]
cover:
    image: "covers/2026-12-05.webp"
    hiddenInList: false
---

大模型落地到线上，最常被抱怨的不是效果，而是速度和成本。同一张显卡，有的服务能跑出几倍吞吐，有的连首字延迟都压不下来；同一份权重，换个推理引擎，能扛住的并发量可能差出一个数量级。模型能力已经被聊透了，真正决定「用不用得起」的那一层，是推理引擎。

英伟达把这个环节单独开源成了一个项目：TensorRT-LLM。定位很直白——为大语言模型和视觉生成模型做推理优化，给注意力、GEMM、MoE 这些常见算子写定制 kernel，配一套高效运行时，再用 Python 包起来，方便改也方便扩。

![TensorRT-LLM 架构总览](https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/docs/source/media/TRTLLM_Architecture_Overview.png)

> 🔗 **项目地址：https://github.com/NVIDIA/TensorRT-LLM**

## 优化做在了两层上

一层是 kernel。注意力、矩阵乘、MoE 这些推理里最耗时的算子，它准备的是专用实现，而不是拿通用算子硬算；KV Cache 的存储与压缩、长上下文的分块处理，也各有对应方案。

另一层是运行时。Prefill 和 Decode 两个阶段可以拆到不同机器上跑，专家并行能扩到很大规模，投机解码、CUDA Graph、前缀复用这些提速手段是内置的。它同时是 PyTorch 原生的，想改哪一层都能直接改，不用绕开框架另起一套。

![TensorRT-LLM 在 L4 上的推理性能表现](https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/docs/source/media/l4_launch_perf.png)

## 从单卡到多机，接口是同一套

它的 Python API 覆盖单卡、多卡、多机几种部署形态，张量并行、流水并行这些策略是配置项，不是另写一套代码。省掉的是最费时间的那段活：调参、换并行方式、重新适配。

如果不想写代码，`trtllm-serve` 能直接起一个 OpenAI 兼容的服务，现有的客户端和 Agent 框架把 base_url 指过来就能用，调用逻辑一行不用改。它也能和 Dynamo、Triton Inference Server 这些推理生态里的组件接上。

热度上不算虚：GitHub 上 15201 Star，今天一天涨了 796。项目跟着 1.4 这条版本线在迭代，12 月初刚发过一轮候选版，模型支持列表里 Kimi K3、GLM-5.3-Flash、Qwen3.8-Flash-Next 这些新模型都在往里加。

![MoE 并行示意](https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/docs/source/media/moe-parallelism.png)

## 装起来只要三条命令

官方测试环境是 Ubuntu 24.04 + CUDA 13.1，先把 CUDA 和 MPI 备好，然后：

```bash
pip3 install torch==2.10.0 torchvision --index-url https://download.pytorch.org/whl/cu130
sudo apt-get -y install libopenmpi-dev
pip3 install --ignore-installed pip setuptools wheel && pip3 install tensorrt_llm
```

装完跑个最小验证，几行 Python 就能出结果：

```python
from tensorrt_llm import LLM, SamplingParams

llm = LLM(model="TinyLlama/TinyLlama-1.1B-Chat-v1.0")
```

要起服务更省事，一条命令：

```bash
trtllm-serve TinyLlama/TinyLlama-1.1B-Chat-v1.0
```

默认在 8000 端口提供 OpenAI 兼容接口，`/v1/models`、`/v1/chat/completions` 都能直接调。想先看清性能再决定要不要上，还有 `trtllm-bench` 可以直接压吞吐和延迟，不用自己搭测试脚本。

这个项目更适合手里有 NVIDIA 卡、又真的要对外提供推理服务的人：模型怎么摆、并行怎么切、显存怎么省，它把答案都写好了，代价是要接受它偏重的环境依赖和 CUDA 版本要求。只想在本地跑个 demo、图个开箱即用的话，更轻的工具起步更快。倒是它代表的方向值得留意——当各家模型的能力差距被拉平之后，同样一张卡能跑出多少东西，才是真正拉开成本差距的地方。
