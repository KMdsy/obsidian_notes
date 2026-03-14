---
title: "Interventional Time Series Priors for Causal Foundation Models"
score: 1
domain: "general"
type: "Base"
---
# 📄 Interventional Time Series Priors for Causal Foundation Models

- **来源**: arXiv cs.LG | [链接](https://arxiv.org/abs/2603.11090)
- **得分**: 1 (The paper focuses on causal inference and synthetic data generation for time series foundation models. While it discusses foundation models and data priors, it does not address the specific interests of LLM training (data selection/curation for text), speculative decoding, or LLM-based reasoning/Chain-of-Thought.)

---
## 中文摘要
标题：用于因果基础模型的干预性时间序列先验

摘要：先验数据拟合网络（PFNs）已成为表格数据因果推理的强大基础模型，但由于缺乏提供干预目标的合成数据生成器，其在时间序列领域的扩展仍受到限制。现有的时间序列基准虽然能生成具有地面真值（ground-truth）因果图的观测数据，但缺乏训练因果基础模型所需的干预数据。为了解决这一问题，我们提出了 **CausalTimePrior**，这是一个用于生成带有成对观测和干预时间序列的合成时间结构因果模型（TSCMs）的原则性框架。我们的先验支持可配置的因果图结构、非线性自回归机制、机制切换（regime-switching）动力学以及多种干预类型（硬干预、软干预、时变干预）。我们证明了在 CausalTimePrior 上训练的 PFNs 能够对留出的 TSCMs 进行上下文因果效应估计，从而为时间序列因果推理的基础模型建立了一条路径。

*(原始摘要: arXiv:2603.11090v1 Announce Type: new 
Abstract: Prior-data fitted networks (PFNs) have emerged as powerful foundation models for tabular causal inference, yet their extension to time series remains limited by the absence of synthetic data generators that provide interventional targets. Existing time series benchmarks generate observational data with ground-truth causal graphs but lack the interventional data required for training causal foundation models. To address this, we propose \textbf{CausalTimePrior}, a principled framework for generating synthetic temporal structural causal models (TSCMs) with paired observational and interventional time series. Our prior supports configurable causal graph structures, nonlinear autoregressive mechanisms, regime-switching dynamics, and multiple intervention types (hard, soft, time-varying). We demonstrate that PFNs trained on CausalTimePrior can perform in-context causal effect estimation on held-out TSCMs, establishing a pathway toward foundation models for time series causal inference.)*
