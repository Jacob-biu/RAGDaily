# 📚 RAGDaily

> **每日 RAG 论文自动发现** · 由 [clawBot](https://github.com/Jacob-biu/clawBot) 驱动

自动从 [arxiv](https://arxiv.org/) 筛选来自**顶级 AI 机构**的最新 RAG 相关论文，  
每天北京时间 **08:00**（UTC 00:00）自动更新，包含结构化摘要概括与作者信息。

| 特性 | 说明 |
|------|------|
| 📡 数据来源 | arxiv API（cs.AI / cs.LG） |
| 🏛️ 机构筛选 | 70+ 顶级 AI 机构（MIT、Stanford、CMU、清华、OpenAI 等） |
| 🔍 关键词 | RAG, GraphRAG, Graph RAG, Agentic RAG, AgenticRAG |
| 📄 每日上限 | 最多 20 篇 |
| ⏰ 更新时间 | 每天 UTC 00:05（北京时间 08:05） |
| 📬 通知方式 | GitHub Issue @Jacob-biu |

---

## 📅 今日论文 — 2026-12-01　　[→ 查看完整报告](daily/2026-12-01.md)

> 共筛选出 **4** 篇论文 | 更新于 2026-12-01 10:23 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [Conflict-Aware Retrieval-Augmented Generation: Knowledge Con…](http://arxiv.org/abs/2611.41367v1) | 检索增强生成（RAG）系统仅根据语义相似性检索文档块，没有机制来检测检索到的块之间是否存在矛盾。我们在两个管道阶段对传统的基于 PDF 的 RAG 系统进行了扩展，增加了冲突检测功能：在摄取阶段，由 … | — | Alaa Zahweh |
| 2 | [Conversation-as-Data RAG: Comparing Graph-Based Retrieval Ar…](http://arxiv.org/abs/2611.41208v1) | 现代项目型组织会记录发生了什么，但很少记录“为什么”：当相关人员离职时，决策背后的理由往往会丢失。这种“情境盲点”促使人们需要建立检索系统，以便在多个相关对话中保留决策依据，而现有 RAG 评估很少测… | — | Fernando Perez Tapia |
| 3 | [Reranker Helps, but Not Enough: Towards Strong Poisoning Att…](http://arxiv.org/abs/2611.41116v1) | 检索增强生成（RAG）通过外部知识增强大型语言模型，这反过来又使它们的检索语料库面临数据投毒风险。然而，对于配备了重排器以提高检索质量的 RAG，现有的投毒攻击效果有限。值得注意的是，这种防御能力不需… | — | Xiaokun Yang |
| 4 | [Enhancing sLLM Translation for the Construction Domain via F…](http://arxiv.org/abs/2611.40458v1) | 工地经理与日益增多的外籍劳动力之间存在沟通障碍，这是建筑工地面临的严重安全风险。通用翻译应用程序会误读建筑领域的专用术语，包括源自日语的工地俚语，此类错误可能成为导致严重事故的潜在原因。我们提出了一种… | — | Min-Young Yu |

### 论文详情

<details>
<summary><b>1. Conflict-Aware Retrieval-Augmented Generation: Knowledge Conflict Detection, Reranking, and Adaptive Context Selection</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Alaa Zahweh、Hadi Hasan、Ali Chehab |
| **所属机构** | （详见原文） |
| **发布时间** | 2026-11-30T15:11:14Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2611.41367v1](http://arxiv.org/abs/2611.41367v1) |

**📝 摘要概括：**

> 检索增强生成（RAG）系统仅根据语义相似性检索文档块，没有机制来检测检索到的块之间是否存在矛盾。我们在两个管道阶段对传统的基于 PDF 的 RAG 系统进行了扩展，增加了冲突检测功能：在摄取阶段，由 LLM-as-a-judge 将新分块与相似的现有分块进行比较，并在分块被采纳之前由用户解决检测到的冲突，以及……

</details>

<details>
<summary><b>2. Conversation-as-Data RAG: Comparing Graph-Based Retrieval Architectures for Cross-Meeting Question Answering</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Fernando Perez Tapia、Hongyi Liu、Xue Jin |
| **所属机构** | （详见原文） |
| **发布时间** | 2026-11-30T13:50:25Z |
| **关键词** | `GraphRAG` · `RAG` |
| **原文链接** | [http://arxiv.org/abs/2611.41208v1](http://arxiv.org/abs/2611.41208v1) |

**📝 摘要概括：**

> 现代项目型组织会记录发生了什么，但很少记录“为什么”：当相关人员离职时，决策背后的理由往往会丢失。这种“情境盲点”促使人们需要建立检索系统，以便在多个相关对话中保留决策依据，而现有 RAG 评估很少测试这种情况。本报告介绍了 CAD-RAG，这是一个基于上下文知识图谱的 RAG 管道，用于跨会议……

</details>

<details>
<summary><b>3. Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Xiaokun Yang、Jian Liang、Yesheng Liu、Xin Xiong、Ran He 等（共 6 人） |
| **所属机构** | （详见原文） |
| **发布时间** | 2026-11-30T12:59:39Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2611.41116v1](http://arxiv.org/abs/2611.41116v1) |

**📝 摘要概括：**

> 检索增强生成（RAG）通过外部知识增强大型语言模型，这反过来又使它们的检索语料库面临数据投毒风险。然而，对于配备了重排器以提高检索质量的 RAG，现有的投毒攻击效果有限。值得注意的是，这种防御能力不需要对抗性训练：仅在良性、域内语料库上进行微调的重排器就能有效过滤……

</details>

<details>
<summary><b>4. Enhancing sLLM Translation for the Construction Domain via Fine-tuning and Retrieval-Augmented Generation</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Min-Young Yu、Hanul Kim |
| **所属机构** | （详见原文） |
| **发布时间** | 2026-11-30T05:12:48Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2611.40458v1](http://arxiv.org/abs/2611.40458v1) |

**📝 摘要概括：**

> 工地经理与日益增多的外籍劳动力之间存在沟通障碍，这是建筑工地面临的严重安全风险。通用翻译应用程序会误读建筑领域的专用术语，包括源自日语的工地俚语，此类错误可能成为导致严重事故的潜在原因。我们提出了一种实时、面向特定领域的翻译系统，该系统将小规模语言模型 (sLLM) 与检索增强生成相结合……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
| 2026-12-01 | 4 篇 | [2026-12-01.md](daily/2026-12-01.md) |
| 2026-11-30 | 0 篇 | [2026-11-30.md](daily/2026-11-30.md) |
| 2026-11-29 | 0 篇 | [2026-11-29.md](daily/2026-11-29.md) |
| 2026-11-28 | 0 篇 | [2026-11-28.md](daily/2026-11-28.md) |
| 2026-11-27 | 0 篇 | [2026-11-27.md](daily/2026-11-27.md) |
| 2026-11-26 | 1 篇 | [2026-11-26.md](daily/2026-11-26.md) |
| 2026-11-25 | 3 篇 | [2026-11-25.md](daily/2026-11-25.md) |
| 2026-11-24 | 0 篇 | [2026-11-24.md](daily/2026-11-24.md) |
| 2026-11-23 | 0 篇 | [2026-11-23.md](daily/2026-11-23.md) |
| 2026-11-22 | 0 篇 | [2026-11-22.md](daily/2026-11-22.md) |
| 2026-11-21 | 0 篇 | [2026-11-21.md](daily/2026-11-21.md) |
| 2026-11-20 | 1 篇 | [2026-11-20.md](daily/2026-11-20.md) |
| 2026-11-05 | 0 篇 | [2026-11-05.md](daily/2026-11-05.md) |
| 2026-11-04 | 0 篇 | [2026-11-04.md](daily/2026-11-04.md) |
| 2026-11-03 | 0 篇 | [2026-11-03.md](daily/2026-11-03.md) |
| 2026-11-02 | 0 篇 | [2026-11-02.md](daily/2026-11-02.md) |
| 2026-11-01 | 0 篇 | [2026-11-01.md](daily/2026-11-01.md) |
| 2026-10-31 | 0 篇 | [2026-10-31.md](daily/2026-10-31.md) |
| 2026-10-30 | 0 篇 | [2026-10-30.md](daily/2026-10-30.md) |
| 2026-10-29 | 1 篇 | [2026-10-29.md](daily/2026-10-29.md) |
| 2026-10-28 | 0 篇 | [2026-10-28.md](daily/2026-10-28.md) |
| 2026-10-27 | 0 篇 | [2026-10-27.md](daily/2026-10-27.md) |
| 2026-10-25 | 0 篇 | [2026-10-25.md](daily/2026-10-25.md) |
| 2026-10-24 | 0 篇 | [2026-10-24.md](daily/2026-10-24.md) |
| 2026-10-23 | 2 篇 | [2026-10-23.md](daily/2026-10-23.md) |
| 2026-10-22 | 1 篇 | [2026-10-22.md](daily/2026-10-22.md) |
| 2026-10-21 | 0 篇 | [2026-10-21.md](daily/2026-10-21.md) |
| 2026-10-20 | 0 篇 | [2026-10-20.md](daily/2026-10-20.md) |
| 2026-10-18 | 0 篇 | [2026-10-18.md](daily/2026-10-18.md) |
| 2026-10-17 | 0 篇 | [2026-10-17.md](daily/2026-10-17.md) |

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot RAGDaily](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-01 10:23 UTC*
