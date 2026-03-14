---
title: "MDER-DR: Multi-Hop Question Answering with Entity-Centric Summaries"
score: 1
domain: "general"
type: "Base"
---
# 📄 MDER-DR: Multi-Hop Question Answering with Entity-Centric Summaries

- **来源**: arXiv cs.CL | [链接](https://arxiv.org/abs/2603.11223)
- **得分**: 1 (D-Score: 0, Pref: False)

---
## 中文摘要
**标题：MDER-DR：基于实体中心摘要的多跳问答**

**摘要：** 基于知识图谱（KG）的检索增强生成（RAG）面临一个挑战：当文本被简化为三元组时，索引方法可能会丢失重要的上下文细节，从而降低下游问答（QA）任务的性能。这在多跳问答中尤为明显，因为这类任务需要整合多个实体、事实或关系来构建答案。为此，我们提出了一种与领域无关、基于知识图谱的问答框架，涵盖了索引和检索/推理阶段。

我们引入了一种名为 **Map-Disambiguate-Enrich-Reduce (MDER)** 的新索引方法，该方法能够生成源自上下文的三元组描述，并将其与实体级摘要进行整合，从而在问答检索阶段无需显式遍历图中的边。与之相辅相成的是 **Decompose-Resolve (DR)** 检索机制，它将用户查询分解为可解析的三元组，并通过迭代推理将其映射到知识图谱中。MDER 与 DR 共同构成了一个由大语言模型（LLM）驱动的问答流水线，对稀疏、不完整和复杂的关联数据具有极强的鲁棒性。

实验表明，在标准和特定领域的基准测试中，MDER-DR 相比标准 RAG 基线实现了显著提升（最高达 66%），同时保持了出色的跨语言稳定性。我们的代码已开源：https://github.com/DataSciencePolimi/MDER-DR_RAG。

*(原始摘要: arXiv:2603.11223v1 Announce Type: new 
Abstract: Retrieval-Augmented Generation (RAG) over Knowledge Graphs (KGs) suffers from the fact that indexing approaches may lose important contextual nuance when text is reduced to triples, thereby degrading performance in downstream Question-Answering (QA) tasks, particularly for multi-hop QA, which requires composing answers from multiple entities, facts, or relations. We propose a domain-agnostic, KG-based QA framework that covers both the indexing and retrieval/inference phases. A new indexing approach called Map-Disambiguate-Enrich-Reduce (MDER) generates context-derived triple descriptions and subsequently integrates them with entity-level summaries, thus avoiding the need for explicit traversal of edges in the graph during the QA retrieval phase. Complementing this, we introduce Decompose-Resolve (DR), a retrieval mechanism that decomposes user queries into resolvable triples and grounds them in the KG via iterative reasoning. Together, MDER and DR form an LLM-driven QA pipeline that is robust to sparse, incomplete, and complex relational data. Experiments show that on standard and domain specific benchmarks, MDER-DR achieves substantial improvements over standard RAG baselines (up to 66%), while maintaining cross-lingual robustness. Our code is available at https://github.com/DataSciencePolimi/MDER-DR_RAG.)*
