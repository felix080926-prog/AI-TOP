---
title: "100+ 数据集一次跑完：大模型评测省掉一周"
date: 2026-12-14
draft: false
categories: ["知识与工具"]
tags: ["知识与工具"]
cover:
    image: "covers/2026-12-14.webp"
    hiddenInList: false
---

大模型评测这件事，做过的人都知道痛点在哪：想对比几个模型在特定能力上的表现，先得把数据集一个个下下来，再把推理脚本、评测脚本、结果汇总各写一遍。等这套流程跑通，一周过去了，模型可能已经又发新版本了。

更麻烦的是可复现性。同一份数据、同一批题目，换个人跑出来的分数对不上，问题往往出在 prompt 模板、few-shot 设置或者推理后端的差异上，而这些细节散落在各个脚本里，没人记得住。

OpenCompass 想解决的就是这一段。它把「数据集准备 → 模型推理 → 指标评测 → 结果汇总」整条链路收进一个平台，目前支持 OpenAI、Anthropic、Gemini、Qwen、GLM、DeepSeek 等主流模型，覆盖知识、推理、代码、科学、语言、长上下文、安全等方向的一百多个数据集，同时集成了 VLMEvalKit，让纯文本和多模态数据集能在同一套工作流里评测。

> 🔗 **项目地址：https://github.com/open-compass/opencompass**

## 它把评测变成了配置问题

OpenCompass 的核心思路是：不要把评测写成脚本，要写成配置。

平台提供了一套完整的配置体系，模型、数据集、评测器、推理后端都是可替换的组件。想换模型，改一行配置；想加数据集，从 CompassHub 里找现成的；想换推理后端，HuggingFace、LMDeploy、vLLM 之间切换也只是配置项的事。任务分片、并发执行、分布式执行都做了支持，小到单卡跑一个数据集、大到几十个模型批量评测，用的是同一套接口。

评测方式上，zero-shot、few-shot、chain-of-thought、规则评测、LLM-as-judge 都覆盖了。对于需要代码执行的题目，也提供了对应的评测器。结果会统一汇总成 CSV 和 Markdown 格式，方便直接贴进报告。

![OpenCompass 项目](https://opengraph.githubassets.com/16e4efa907dd766dfc55f151bf5834cf1d7707aa74c46cdf6fa2f6268b4a85cc/open-compass/opencompass)

配套的 CompassHub 做基准导航，CompassRank 出模型评测榜单，想先看看某个能力维度上各家模型的位置，不用自己跑就能有个参照。

## 装起来只要几条命令

项目推荐用 conda 管理环境，官方支持 Python 3.12。

```bash
conda create --name opencompass python=3.12 -y
conda activate opencompass

# 支持大部分数据集和模型
pip install -U opencompass

# 需要更多数据集时用完整安装
# pip install "opencompass[full]"
```

如果需要本地跑开源模型，推理后端建议单独建环境，因为依赖之间容易冲突：

```bash
pip install "opencompass[vllm]"
# 或
pip install "opencompass[lmdeploy]"
```

想用最新特性就从源码装：

```bash
git clone https://github.com/open-compass/opencompass opencompass
cd opencompass
pip install -e .
```

## 跑第一次评测

官方文档给了一个不需要本地 GPU 的例子：用 API 模型跑 GSM8K 的 64 条演示样本。先建一个配置文件：

```python
# quick_start_eval.py
from mmengine.config import read_base

with read_base():
    from opencompass.configs.datasets.demo.demo_gsm8k_chat_gen import \
        gsm8k_datasets
    from opencompass.configs.models.openai.gpt_6_astra import \
        models as gpt6_astra_models

datasets = gsm8k_datasets
models = gpt6_astra_models
```

模型配置里的 API key 建议走环境变量，不要硬编码进文件：

```bash
export OPENCOMPASS_API_KEY="your-api-key"
```

先 dry-run 检查配置能不能解析、推理任务会怎么切分，这一步不会真正调用模型：

```bash
opencompass quick_start_eval.py --dry-run
```

确认没问题再跑完整流程：

```bash
opencompass quick_start_eval.py \
    --work-dir outputs/quick_start_config \
    --debug
```

不想写配置文件的话，命令行直接指定也可以：

```bash
opencompass \
    --models gpt_6_astra \
    --datasets demo_gsm8k_chat_gen \
    --work-dir outputs/quick_start_cli \
    --debug
```

每次运行会在 `--work-dir` 下建一个时间戳目录，里面 `predictions/` 存逐条模型输出，`results/` 存指标和明细，`summary/` 出最终的 CSV 和 Markdown 汇总。配置快照也会一起存下来，换台机器重跑能对齐。

![OpenCompass](https://user-images.githubusercontent.com/12782558/212848161-5e783dd6-11e8-4fe0-bbba-39ffb77730be.png)

## 适合谁用

从 2023 年 6 月开源到现在，这个项目攒了 7600 多 Star、900 多个 fork，Apache-2.0 协议，背后是上海人工智能实验室的团队在维护，节奏一直很稳定。

它更适合这几类场景：做模型选型、需要在多个候选之间做横向对比的团队；做微调或继续预训练、要验证能力有没有退化的研究者；以及写论文或技术报告、需要一套别人能复现的评测流程的人。如果只是想快速看某个模型的大致水平，官方榜单和 CompassHub 上的现成结果可能比本地跑一遍更省事。

评测这件事的价值不在于分数本身，而在于分数是怎么来的。把流程固化下来，让每次对比都建立在同一套标准上，这个项目解决的是这个层面的问题。
