---
title: "DeReason: A Difficulty-Aware Curriculum Improves Decoupled SFT-then-RL Training for General Reasoning"
score: 1
domain: "general"
type: "Base"
---
# 📄 DeReason: A Difficulty-Aware Curriculum Improves Decoupled SFT-then-RL Training for General Reasoning

- **来源**: arXiv cs.CL | [链接](https://arxiv.org/abs/2603.11193)
- **得分**: 1 (D-Score: 0, Pref: False)

---
## 中文摘要
**DeReason：一种难度感知的课程学习方法，改进了通用推理的解耦 SFT 后 RL 训练**

**摘要：**
具有可验证奖励的强化学习（RLVR）已成为激发大语言模型推理能力（特别是在数学和编程领域）的一种强大范式。虽然最近的研究已将这一范式扩展到更广泛的通用科学（STEM）领域，但在这些背景下监督微调（SFT）与强化学习（RL）之间复杂的相互作用仍有待探索。在本文中，我们通过受控实验揭示了一个关键挑战：对于通用 STEM 领域，直接在基础模型上应用 RL 的样本效率极低，其表现始终不如在适度质量响应上进行的监督微调（SFT）。然而，先进行 SFT 再进行 RL 的顺序训练可以进一步提升性能，这表明这两个阶段发挥着互补作用，且训练数据在两者之间的分配方式至关重要。

因此，我们提出了 DeReason，一种针对通用推理的基于难度的数据解耦策略。DeReason 通过大模型评分评估推理强度，将训练数据划分为推理密集型和非推理密集型子集。它将覆盖广泛的非推理密集型问题分配给 SFT，以建立基础的领域知识，并为 RL 保留一部分具有挑战性的难题，以培养复杂的推理能力。我们证明，这种有原则的解耦比随机划分数据进行顺序 SFT 和 RL 具有更好的性能。在通用 STEM 和数学基准测试上的广泛实验表明，我们的解耦课程训练显著优于仅 SFT、仅 RL 以及随机划分的基线方法。我们的工作系统地研究了通用推理中 SFT 与 RL 的相互作用，提供了一种高效且通用的后训练（post-training）方案。

*(原始摘要: arXiv:2603.11193v1 Announce Type: new 
Abstract: Reinforcement learning with Verifiable Rewards (RLVR) has emerged as a powerful paradigm for eliciting reasoning capabilities in large language models, particularly in mathematics and coding. While recent efforts have extended this paradigm to broader general scientific (STEM) domains, the complex interplay between supervised fine-tuning (SFT) and RL in these contexts remains underexplored. In this paper, we conduct controlled experiments revealing a critical challenge: for general STEM domains, RL applied directly to base models is highly sample-inefficient and is consistently surpassed by supervised fine-tuning (SFT) on moderate-quality responses. Yet sequential SFT followed by RL can further improve performance, suggesting that the two stages play complementary roles, and that how training data is allocated between them matters. Therefore, we propose DeReason, a difficulty-based data decoupling strategy for general reasoning. DeReason partitions training data by reasoning intensity estimated via LLM-based scoring into reasoning-intensive and non-reasoning-intensive subsets. It allocates broad-coverage, non-reasoning-intensive problems to SFT to establish foundational domain knowledge, and reserves a focused subset of difficult problems for RL to cultivate complex reasoning. We demonstrate that this principled decoupling yields better performance than randomly splitting the data for sequential SFT and RL. Extensive experiments on general STEM and mathematical benchmarks demonstrate that our decoupled curriculum training significantly outperforms SFT-only, RL-only, and random-split baselines. Our work provides a systematic study of the interplay between SFT and RL for general reasoning, offering a highly effective and generalized post-training recipe.)*
