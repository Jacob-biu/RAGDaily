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

## 📅 今日论文 — 2026-12-10　　[→ 查看完整报告](daily/2026-12-10.md)

> 共筛选出 **3** 篇论文 | 更新于 2026-12-10 10:10 UTC

### 论文目录与概要

| # | 论文标题 | 核心概要 | 来源机构 | 第一作者 |
|---|---------|---------|---------|--------|
| 1 | [ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Co…](http://arxiv.org/abs/2612.14550v1) | 法律检索增强生成（RAG）已成为回答基于领域的法律问题的有效范式。然而，现有的法律 RAG 系统在两个方面仍然存在局限性：(i) 推理遵循与查询无关的工作流程，导致推理深度不匹配，并降低了准确性与效率… | — | Shiyuan Liu |
| 2 | [GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framewo…](http://arxiv.org/abs/2612.14382v1) | 检索增强生成（RAG）已成为一种强大的范式，可用于提高大型语言模型（LLM）的事实准确性和可解释性。然而，现有的RAG框架主要侧重于单模态（仅文本）检索，未能充分利用多模态数据的隐性特征和关系特征。为… | — | Jie Wang |
| 3 | [RadXAI: Evidence-Grounded and Verifiable Reasoning for Medic…](http://arxiv.org/abs/2612.14150v1) | 视觉语言模型（VLM）具有广泛的临床应用，因此对医疗 VLM 的需求日益增加。尽管 VLM 取得了令人鼓舞的成果，但它们容易出现幻觉，这些幻觉在临床上具有危险性，并且难以通过文本生成指标来捕捉。检索增… | Indian Institute of Technology Hyderabad, India、Indian Institute of Science Education and Research Berhampur, India | Shahira K. C. |

### 论文详情

<details>
<summary><b>1. ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shiyuan Liu、Ao Sun、Beibei Hu、Xiaoyang Wang、Ying Zhang |
| **所属机构** | （详见原文） |
| **发布时间** | 2026-12-09T08:20:02Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.14550v1](http://arxiv.org/abs/2612.14550v1) |

**📝 摘要概括：**

> 法律检索增强生成（RAG）已成为回答基于领域的法律问题的有效范式。然而，现有的法律 RAG 系统在两个方面仍然存在局限性：(i) 推理遵循与查询无关的工作流程，导致推理深度不匹配，并降低了准确性与效率之间的权衡；(ii) 检索根据查询与段落的相关性选择前 k 个段落，而不强制执行集合层面的连贯性，因此……

</details>

<details>
<summary><b>2. GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Jie Wang、Honghua Huang、Xi Ge、Jianhui Su、Wen Liu 等（共 6 人） |
| **所属机构** | （详见原文） |
| **发布时间** | 2026-12-09T05:42:25Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.14382v1](http://arxiv.org/abs/2612.14382v1) |

**📝 摘要概括：**

> 检索增强生成（RAG）已成为一种强大的范式，可用于提高大型语言模型（LLM）的事实准确性和可解释性。然而，现有的RAG框架主要侧重于单模态（仅文本）检索，未能充分利用多模态数据的隐性特征和关系特征。为了解决这一局限性，我们提出了 GM-RAG，这是一个新颖的跨模态检索增强生成框架，具有知识……

</details>

<details>
<summary><b>3. RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data</b></summary>

| 字段 | 内容 |
|------|------|
| **作者** | Shahira K. C.、Abhimanyu Prajapati、Sai Jagarlamudi、Sagar Bisht、Koleti Yashwanth Chowdary 等（共 6 人） |
| **所属机构** | Indian Institute of Technology Hyderabad, India；Indian Institute of Science Education and Research Berhampur, India |
| **发布时间** | 2026-12-09T01:22:26Z |
| **关键词** | `RAG` |
| **原文链接** | [http://arxiv.org/abs/2612.14150v1](http://arxiv.org/abs/2612.14150v1) |

**📝 摘要概括：**

> 视觉语言模型（VLM）具有广泛的临床应用，因此对医疗 VLM 的需求日益增加。尽管 VLM 取得了令人鼓舞的成果，但它们容易出现幻觉，这些幻觉在临床上具有危险性，并且难以通过文本生成指标来捕捉。检索增强生成（RAG）通过在自回归生成过程中纳入相关外部知识，有助于减少幻觉。在这项工作中，我们……

</details>

## 🗄️ 历史归档

| 日期 | 论文数 | 报告链接 |
|------|--------|----------|
| 2026-12-10 | 3 篇 | [2026-12-10.md](daily/2026-12-10.md) |
| 2026-12-09 | 1 篇 | [2026-12-09.md](daily/2026-12-09.md) |
| 2026-12-08 | 1 篇 | [2026-12-08.md](daily/2026-12-08.md) |
| 2026-12-07 | 0 篇 | [2026-12-07.md](daily/2026-12-07.md) |
| 2026-12-06 | 0 篇 | [2026-12-06.md](daily/2026-12-06.md) |
| 2026-12-05 | 0 篇 | [2026-12-05.md](daily/2026-12-05.md) |
| 2026-12-04 | 1 篇 | [2026-12-04.md](daily/2026-12-04.md) |
| 2026-12-03 | 0 篇 | [2026-12-03.md](daily/2026-12-03.md) |
| 2026-12-02 | 2 篇 | [2026-12-02.md](daily/2026-12-02.md) |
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

## 🏛️ 顶级机构覆盖范围

覆盖超过 **70 个**顶级 AI 机构，包括：

- **科技公司：** Microsoft、Google DeepMind、OpenAI、Anthropic、Meta AI、NVIDIA、Baidu、Alibaba、ByteDance 等
- **北美顶级大学：** MIT、Stanford、CMU、UC Berkeley、Harvard、Princeton、Cornell、Caltech 等
- **中国顶级大学/机构：** 清华大学、北京大学、浙大、上交大、复旦、中科院、MSRA 等
- **欧洲/其他：** Oxford、Cambridge、ETH Zurich、Mila、NUS、KAIST 等

---

*由 [clawBot RAGDaily](https://github.com/Jacob-biu/clawBot) 自动维护 | 最后更新：2026-12-10 10:10 UTC*
