---
title: "H2LooP Spark Preview: Continual Pretraining of Large Language Models for Low-Level Embedded Systems Code"
score: 3
domain: "general"
type: "Quick Read"
---
# ⚡ 快读卡：H2LooP Spark Preview: Continual Pretraining of Large Language Models for Low-Level Embedded Systems Code

- **核心贡献**: Introduced H2LooP Spark Preview, a continual pretraining (CPT) pipeline and a curated 23.5B token dataset that enables the 7B OLMo-3 model to outperform frontier models (Claude Opus 4.6, Qwen3-Coder-30B) in specialized low-level embedded systems code generation.
- **应用价值评分**: 9/10

- **来源**: arXiv cs.LG | [链接](https://arxiv.org/abs/2603.11139)
- **得分**: 3 (The paper is relevant to the 'LLM training: data selection' category, specifically focusing on 'data curation' and 'data quality' through its 'hierarchical datasheet-to-code mapping approach' (SpecMap) and curated 23.5B token dataset. While the primary application is specialized (low-level embedded systems), the methodology for adapting models via targeted continual pretraining aligns with your interests in data curation techniques. It does not address Speculative Decoding or Reasoning/CoT.)

---
## 中文摘要
标题：H2LooP Spark Preview：面向底层嵌入式系统代码的大语言模型持续预训练

摘要：大语言模型 (LLM) 在通用编程语言中展现出强大的代码生成能力，但在底层嵌入式系统编程等专业领域仍表现有限。该领域涉及硬件寄存器操作、厂商特定 SDK、实时操作系统 API 以及硬件抽象层，而这些内容在标准预训练语料库中代表性不足。我们推出了 H2LooP Spark Preview，这是一个持续预训练 (CPT) 流水线，它使用 BF16 LoRA 并在 8 台 NVIDIA H100 GPU 上进行秩稳定缩放，使 OLMo-3-7B（一种完全开放的语言模型）适配嵌入式系统领域。我们的训练语料库构建自涵盖 117 家制造商、1000 亿 token 原始嵌入式系统数据的“仓库-数据手册”对，并使用 SpecMap (Nipane et al., 2026) 中提出的分层数据手册到代码映射方法进行处理。最终得到的精选数据集包含 13 个嵌入式领域的 235 亿 token。使用高秩 LoRA (r=512) 进行持续预训练取得了显著收益，使域内困惑度降低了 70.4%，留存仓库困惑度降低了 66.1%。在涵盖 13 个嵌入式领域的生成式代码补全基准测试中，我们的 7B 模型在 8 个类别的 token 准确率上超过了 Claude Opus 4.6 和 Qwen3-Coder-30B，这表明针对性的持续预训练能使较小的开源权重模型在专业技术任务上与前沿系统相媲美。我们将生产训练检查点作为开源成果发布在 Huggingface 上。
