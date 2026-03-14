---
title: "Procedural Fairness via Group Counterfactual Explanation"
score: 1
domain: "general"
type: "Base"
---
# 📄 Procedural Fairness via Group Counterfactual Explanation

- **来源**: arXiv cs.LG | [链接](https://arxiv.org/abs/2603.11140)
- **得分**: 1 (The paper focuses on algorithmic fairness and model interpretability (XAI) using Group Counterfactual Integrated Gradients. It does not align with the specified research interests of LLM data selection, speculative decoding, or Chain-of-Thought reasoning.)

---
## 中文摘要
I will read `scripts/fetch_and_process.py` to see how it handles translations and ensure my output matches the project's style.

标题：通过群体反事实解释实现程序公平性
摘要：机器学习研究中的公平性主要集中在面向结果的公平性标准（如均等化赔率），而对面向程序的公平性关注相对较少，后者关注模型如何得出其预测。忽视程序公平性意味着模型可能为不同的受保护群体生成不同的解释，从而削弱信任。在这项工作中，我们引入了群体反事实综合梯度（GCIG），这是一种进程内正则化框架，它在以真实标签为条件的情况下强制执行跨群体的解释不变性。对于每个输入，GCIG 相对于多个群体条件基准计算解释，并在训练期间惩罚这些归因中的跨群体差异。GCIG 将程序公平性形式化为群体反事实解释的稳定性，并补充了仅约束预测的现有公平性目标。我们将 GCIG 与六种最先进的方法进行了实证比较，结果表明 GCIG 在保持竞争力的预测性能和准确性-公平性权衡的同时，显著减少了跨群体的解释差异。我们的结果还表明，跨群体对齐模型推理为超越结果均等、推进公平性提供了一条原则性且实用的途径。

*(原始摘要: arXiv:2603.11140v1 Announce Type: new 
Abstract: Fairness in machine learning research has largely focused on outcome-oriented fairness criteria such as Equalized Odds, while comparatively less attention has been given to procedural-oriented fairness, which addresses how a model arrives at its predictions. Neglecting procedural fairness means it is possible for a model to generate different explanations for different protected groups, thereby eroding trust. In this work, we introduce Group Counterfactual Integrated Gradients (GCIG), an in-processing regularization framework that enforces explanation invariance across groups, conditioned on the true label. For each input, GCIG computes explanations relative to multiple Group Conditional baselines and penalizes cross-group variation in these attributions during training. GCIG formalizes procedural fairness as Group Counterfactual explanation stability and complements existing fairness objectives that constrain predictions alone. We compared GCIG empirically against six state-of-the-art methods, and the results show that GCIG substantially reduces cross-group explanation disparity while maintaining competitive predictive performance and accuracy-fairness trade-offs. Our results also show that aligning model reasoning across groups offers a principled and practical avenue for advancing fairness beyond outcome parity.)*
