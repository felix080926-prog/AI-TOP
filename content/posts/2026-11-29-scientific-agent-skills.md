---
title: "177 个技能，把 AI 变成科研助手"
date: 2026-11-29
draft: false
categories: ["知识与工具"]
tags: ["知识与工具"]
cover:
    image: "covers/2026-11-29.webp"
    hiddenInList: false
---

让 AI 帮忙做研究，卡住的地方常常不是模型不够聪明，而是它不熟悉具体领域的工具：某个蛋白质数据库怎么分页、某个化学库的接口该传什么参数、算出来的结论要怎么留下可追溯的记录。这些「怎么用」的细节散在几百个数据库和 Python 包的文档里，每次都得重新教一遍。

K-Dense 开源的 Scientific Agent Skills 想解决的就是这件事——把领域工具的用法写成技能，装进 AI Agent。

**项目地址：**https://github.com/K-Dense-AI/scientific-agent-skills

![官方技能指南：文献综述的六步工作流，从检索、筛选到引文核验与产出 PDF](https://cdn.jsdelivr.net/gh/K-Dense-AI/scientific-agent-skills@main/docs/images/literature-review.png)

它是一套面向科研的 Agent 技能库，目前 177 个技能，覆盖生物、化学、医学、物理、地球科学、数据分析与科学写作。定位不是提示词合集，而是把某个工具怎么调、结果怎么验证，写成 Agent 能直接读的说明书：每个技能一个目录，带 SKILL.md、参考文档、脚本和模板，按开放的 Agent Skills 标准组织，Cursor、Claude Code、Codex、Google Antigravity 这类支持该标准的宿主都能装。项目原名 Claude Scientific Skills，后来改名并扩展到通用 Agent，设计思路写在 arXiv 的一篇论文里（arXiv:2609.00065）。

**技能库里有什么**

数据库这块最厚：100 多个科研与金融数据源，光 Database Lookup 一个技能下就按库分了 80 份接入说明，PubChem、ChEMBL、UniProt、COSMIC、ClinicalTrials.gov、FRED、USPTO 都在其中，写清了端点选择、分页和溯源要求。

![可复现查询：从检索契约到 PubChem、UniProt 查询，再到计数对账与溯源](https://cdn.jsdelivr.net/gh/K-Dense-AI/scientific-agent-skills@main/docs/images/database-lookup.png)

工具侧有 70 多个 Python 包的版本化用法，RDKit、Scanpy、scikit-learn、PyTorch Lightning、Qiskit、OpenMM、pymatgen、GeoPandas 都在里面；另有 9 个实验平台集成技能，覆盖 Benchling、DNAnexus、LatchBio、OMERO、Protocols.io、LabArchives，以及 Opentrons 这类自动化实验设备。

真正拉开差距的是每个技能里的检查项。文献综述技能除了检索模板，还带 search_databases.py、verify_citations.py（核对 DOI 元数据、判断来源是否真的支持该主张）和 generate_pdf.py，跑完能产出综述、引文验证报告和 PRISMA 流程图。假设生成技能则把「观察—竞争假设—证伪条件—预注册分析」写进结构化模板，并要求由人签字确认。

![提出可检验假设的流程：从观察到假设包，每一步都有校验脚本](https://cdn.jsdelivr.net/gh/K-Dense-AI/scientific-agent-skills@main/docs/images/hypothesis-generation.png)

**怎么装**

官方 README 给的最短路径是一条命令：

```bash
npx skills add K-Dense-AI/scientific-agent-skills
```

装了 GitHub CLI（v2.90.0 及以上）也可以用：

```bash
gh skill install K-Dense-AI/scientific-agent-skills
gh skill install K-Dense-AI/scientific-agent-skills --agent cursor
```

后者会自动装到对应宿主的目录并记录来源信息，需要锁定版本可以加 `--pin v2.71.0`。Cursor 用户还可以把仓库软链或复制到 `~/.cursor/plugins/local` 后重载。不想自己配环境的话，同团队还维护了一个开源桌面版 K-Dense BYOK，自带研究工作区、可选 40 多个模型，数据留在本机。

**适合谁**

项目目前 5.8 万 Star，说明「给 Agent 补专业用法」这件事在科研圈确实有需求。它适合要做计算分析的研究者和学生，尤其是已经在用 AI Agent、却总要反复教它同一个库怎么用的人。需要说清的是：技能提供的是用法和检查项，不保证结论正确；项目由 K-Dense 这个组织维护，靠 CI 测试和版本发布保证质量；另外 Anthropic 的 docx、pdf、pptx、xlsx 四个文档技能已不再随包分发，需要的话得单独安装。
