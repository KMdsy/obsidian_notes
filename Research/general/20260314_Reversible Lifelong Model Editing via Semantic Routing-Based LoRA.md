---
title: "Reversible Lifelong Model Editing via Semantic Routing-Based LoRA"
score: 2
domain: "general"
type: "Base"
---
# 📄 Reversible Lifelong Model Editing via Semantic Routing-Based LoRA

- **来源**: arXiv cs.AI | [链接](https://arxiv.org/abs/2603.11239)
- **得分**: 2 (The paper presents a novel approach to lifelong model editing and reversible rollback using semantic routing and LoRA. While highly relevant to the broader field of LLM adaptation and maintenance, it does not directly overlap with the specific target domains of data selection for training, speculative decoding, or multi-step reasoning/CoT.)

---
## 中文摘要
**标题：通过基于语义路由的 LoRA 实现可逆的终身模型编辑**

**摘要：** 现实世界的动态演变要求对大语言模型进行模型编辑。虽然现有方法探索了模块化隔离或参数高效策略，但由于持续更新，它们仍然面临语义漂移或知识遗忘的问题。为了应对这些挑战，我们提出了 SoLA，一个用于终身模型编辑的基于语义路由的 LoRA 框架。在 SoLA 中，每个编辑都被封装为一个独立的 LoRA 模块，该模块在训练后被冻结，并通过语义路由映射到输入，从而通过语义匹配实现 LoRA 模块的动态激活。这种机制避免了由集群更新引起的语义漂移，并减轻了参数共享带来的灾难性遗忘。更重要的是，SoLA 支持通过从语义路由中移除键（key）来精确撤销特定编辑，从而恢复模型的原始行为。据我们所知，这种可逆的回滚编辑能力是现有文献中首次实现的。此外，SoLA 将决策过程集成到编辑层中，消除了对辅助路由网络的需求，并实现了端到端的决策过程。大量实验表明，SoLA 有效地学习并保留了编辑后的知识，实现了准确、高效且可逆的终身模型编辑。

*(原始摘要: arXiv:2603.11239v1 Announce Type: new 
Abstract: The dynamic evolution of real-world necessitates model editing within Large Language Models. While existing methods explore modular isolation or parameter-efficient strategies, they still suffer from semantic drift or knowledge forgetting due to continual updating. To address these challenges, we propose SoLA, a Semantic routing-based LoRA framework for lifelong model editing. In SoLA, each edit is encapsulated as an independent LoRA module, which is frozen after training and mapped to input by semantic routing, allowing dynamic activation of LoRA modules via semantic matching. This mechanism avoids semantic drift caused by cluster updating and mitigates catastrophic forgetting from parameter sharing. More importantly, SoLA supports precise revocation of specific edits by removing key from semantic routing, which restores model's original behavior. To our knowledge, this reversible rollback editing capability is the first to be achieved in existing literature. Furthermore, SoLA integrates decision-making process into edited layer, eliminating the need for auxiliary routing networks and enabling end-to-end decision-making process. Extensive experiments demonstrate that SoLA effectively learns and retains edited knowledge, achieving accurate, efficient, and reversible lifelong model editing.)*
