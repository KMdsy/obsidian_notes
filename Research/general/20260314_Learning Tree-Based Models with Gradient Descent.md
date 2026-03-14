---
title: "Learning Tree-Based Models with Gradient Descent"
score: 1
domain: "general"
type: "Base"
---
# 📄 Learning Tree-Based Models with Gradient Descent

- **来源**: arXiv cs.LG | [链接](https://arxiv.org/abs/2603.11117)
- **得分**: 1 (The paper focuses on optimization techniques for axis-aligned decision trees using gradient descent, targeting tabular data, multimodal learning, and reinforcement learning. It does not overlap with the specified topics of LLM data selection, speculative decoding, or LLM reasoning (CoT/Tree-of-Thoughts).)

---
## 中文摘要
I will read `scripts/fetch_and_process.py` to understand the preferred translation style and format used in this project.
**标题：基于梯度下降的树模型学习**

**摘要：**
树模型因其可解释性而广受认可，并已在各种应用领域（特别是高风险领域）被证明是有效的。然而，由于决策树（DTs）具有组合复杂性以及离散、不可微的特性，学习决策树面临着重大挑战。因此，依赖于贪婪搜索过程的传统方法（如 CART）仍然是应用最广泛的方法。这些方法在每个节点做出局部最优决策，限制了搜索空间，往往导致次优的树结构。此外，它们对自定义训练方法的需求阻碍了其与现代机器学习（ML）方法的无缝集成。

在本论文中，我们提出了一种通过梯度下降学习硬、轴对齐决策树的新方法。我们的方法在稠密决策树表示上利用带有直通算子（straight-through operator）的反向传播，实现了所有树参数的联合优化，从而解决了传统决策树算法的两个主要局限。首先，基于梯度的训练不受局部最优划分顺序选择的限制，而是联合优化所有树参数。其次，通过利用梯度下降进行优化，我们的方法可以无缝集成到现有的机器学习方法中，例如固有的依赖梯度下降的多模态学习和强化学习任务。

这些进展使我们能够在多个领域取得最先进（SOTA）的结果，包括针对小型表格数据集的可解释决策树、针对复杂表格数据的高级模型、多模态学习以及无信息损失的可解释强化学习。通过弥合决策树与基于梯度的优化之间的差距，我们的方法显著增强了树模型在各种机器学习领域的性能和适用性。

*(原始摘要: arXiv:2603.11117v1 Announce Type: new 
Abstract: Tree-based models are widely recognized for their interpretability and have proven effective in various application domains, particularly in high-stakes domains. However, learning decision trees (DTs) poses a significant challenge due to their combinatorial complexity and discrete, non-differentiable nature. As a result, traditional methods such as CART, which rely on greedy search procedures, remain the most widely used approaches. These methods make locally optimal decisions at each node, constraining the search space and often leading to suboptimal tree structures. Additionally, their demand for custom training methods precludes a seamless integration into modern machine learning (ML) approaches.
  In this thesis, we propose a novel method for learning hard, axis-aligned DTs through gradient descent. Our approach utilizes backpropagation with a straight-through operator on a dense DT representation, enabling the joint optimization of all tree parameters, thereby addressing the two primary limitations of traditional DT algorithms. First, gradient-based training is not constrained by the sequential selection of locally optimal splits but, instead, jointly optimizes all tree parameters. Second, by leveraging gradient descent for optimization, our approach seamlessly integrates into existing ML approaches e.g., for multimodal and reinforcement learning tasks, which inherently rely on gradient descent.
  These advancements allow us to achieve state-of-the-art results across multiple domains, including interpretable DTs rees for small tabular datasets, advanced models for complex tabular data, multimodal learning, and interpretable reinforcement learning without information loss. By bridging the gap between DTs and gradient-based optimization, our method significantly enhances the performance and applicability of tree-based models across various ML domains.)*
