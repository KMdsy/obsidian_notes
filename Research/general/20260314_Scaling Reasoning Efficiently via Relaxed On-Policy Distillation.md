---
title: "Scaling Reasoning Efficiently via Relaxed On-Policy Distillation"
score: 5
domain: "general"
type: "Deep Dive"
---
# 🌟 精读卡：Scaling Reasoning Efficiently via Relaxed On-Policy Distillation

- **作者**: Jongwoo Ko, Sara Abdali, Young Jin Kim, Tianyi Chen, Pashmina Cameron
- **来源**: arXiv cs.LG | **日期**: Sat, 14 Mar 2026 00:00:00 -0400
- **链接**: [arXiv](https://arxiv.org/abs/2603.11137) | **代码**: False

## 💡 方法要点
- Interprets on-policy distillation as policy optimization where the teacher-student log-likelihood ratio serves as a token reward.
- Introduces REOPOLD (Relaxed On-Policy Distillation) to stabilize optimization by relaxing strict imitation constraints.
- Employs mixture-based reward clipping to temper teacher rewards.
- Utilizes entropy-based token-level dynamic sampling for selective learning.
- Implements a unified exploration-to-refinement training strategy.

## 📊 实验亮点
- Achieves 6.7x to 12x greater sample efficiency compared to recent Reinforcement Learning approaches.
- Enables a 7B student model to match the performance of a 32B teacher in visual reasoning tasks.
- Delivers a ~3.32x inference speedup through successful model compression.
- Demonstrates enhanced test-time scaling at inference across mathematical, visual, and agentic tool-use reasoning.
- Surpasses standard on-policy distillation baselines in training stability.

## ⚖️ 优缺点分析
- **优点**: - Significant improvement in sample efficiency, reducing the computational cost of distillation.
- Effective model compression (7B matching 32B) without sacrificing reasoning capabilities.
- Theoretical grounding by linking distillation to policy optimization.
- Versatility across multiple domains including math, vision, and tool-use.
- Addresses the common 'negative transfer' and instability issues in standard on-policy methods.
- **缺点**: - Complexity of hyperparameters (clipping thresholds, entropy sampling rates) may require careful tuning.
- Performance in extremely low-resource settings or even smaller models (e.g., <3B) is not detailed.
- Potential dependency on high-quality teacher log-likelihoods which might not always be available for closed-source models.

## 🛠️ 可复现性与移植性
Moderate. The abstract outlines specific components like reward clipping and dynamic sampling, but successful reproduction would depend on the specific mixture ratios and the implementation details of the 'exploration-to-refinement' strategy mentioned in the full paper.

## 📝 可实现任务清单
- Validate REOPOLD on non-reasoning tasks (e.g., creative writing or summarization) to test its generality.
- Compare the 'token reward' interpretation against standard KL-divergence minimization in distillation.
- Investigate the impact of different teacher architectures on the student's ability to scale via relaxed distillation.
- Develop an automated way to schedule the 'exploration-to-refinement' transition phases.

---
## 中文摘要
Title: 通过松弛同策略蒸馏实现高效推理扩展 (Scaling Reasoning Efficiently via Relaxed On-Policy Distillation)

Abstract: arXiv:2603.11137v1 公告类型: 新增

摘要：同策略蒸馏（On-policy distillation）是将推理能力迁移至受限容量模型的关键，但其仍面临不稳定性及负迁移的问题。我们通过理论与实证表明，同策略蒸馏可被解释为一种策略优化形式，其中教师与学生模型的对数似然比充当了词元级奖励（token reward）。基于这一洞察，我们提出了 REOPOLD（Relaxed On-Policy Distillation，松弛同策略蒸馏）框架，通过放宽标准同策略蒸馏中严格的模仿约束来稳定优化过程。具体而言，REOPOLD 通过基于混合的奖励裁剪（mixture-based reward clipping）、基于熵的词元级动态采样以及统一的“从探索到精炼”训练策略，适度且有选择地利用来自教师模型的奖励。实验结果显示，在数学、视觉及智能体工具使用推理任务中，REOPOLD 在训练期间展现了卓越的样本效率，并在推理阶段实现了增强的测试时扩展（test-time scaling），均优于基准模型。特别地，REOPOLD 的样本效率达到了近期强化学习（RL）方法的 6.7~12 倍，并使 7B 规模的学生模型在视觉推理任务中达到了 32B 教师模型的水平，且推理速度提升了约 3.32 倍。
