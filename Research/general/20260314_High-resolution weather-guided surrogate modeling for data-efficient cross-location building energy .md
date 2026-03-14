---
title: "High-resolution weather-guided surrogate modeling for data-efficient cross-location building energy prediction"
score: 1
domain: "general"
type: "Base"
---
# 📄 High-resolution weather-guided surrogate modeling for data-efficient cross-location building energy prediction

- **来源**: arXiv cs.LG | [链接](https://arxiv.org/abs/2603.11121)
- **得分**: 1 (parsing error fallback)

---
## 中文摘要
**标题：** 高分辨率天气引导的代理模型，用于数据高效的跨位置建筑能源预测。

**摘要：** 建筑设计优化通常依赖于基于物理的模拟工具（如 EnergyPlus），虽然这些工具很准确，但计算成本高且速度慢。代理模型提供了一种更快的替代方案，但大多数模型是针对特定位置的，即使是考虑天气的变体也需要来自多个地点的模拟才能泛化到未见过的位置。这种局限性是因为现有方法没有充分利用各地区共有的短期天气驱动的能源模式，从而限制了它们的可扩展性和可重用性。本研究引入了一种高分辨率（每周）的天气感知代理建模方法，增强了模型在不同位置的可重用性。通过捕捉多个地区共有的循环短期天气-能源需求模式，所提出的方法生成了一个通用的代理模型，其性能表现远超其训练位置。与以往的天气感知方法不同，它不需要来自多个地点的大量模拟即可实现强大的泛化能力。实验结果表明，当在单个位置进行训练时，该模型对同一气候区内的其他地点保持了极高的预测准确性，且没有明显的性能损失；即使应用于不同的气候区，也仅表现出极小的性能下降。这些发现证明了气候感知泛化在开发可扩展且可重用的代理模型方面的潜力，为更可持续和更优化的建筑设计实践提供了支持。

*(原始摘要: arXiv:2603.11121v1 Announce Type: new 
Abstract: Building design optimization often depends on physics-based simulation tools such as EnergyPlus, which, although accurate, are computationally expensive and slow. Surrogate models provide a faster alternative, yet most are location-specific, and even weather-informed variants require simulations from many sites to generalize to unseen locations. This limitation arises because existing methods do not fully exploit the short-term weather-driven energy patterns shared across regions, restricting their scalability and reusability. This study introduces a high-resolution (weekly) weather-informed surrogate modeling approach that enhances model reusability across locations. By capturing recurring short-term weather-energy demand patterns common to multiple regions, the proposed method produces a generalized surrogate that performs well beyond the training location. Unlike previous weather-informed approaches, it does not require extensive simulations from multiple sites to achieve strong generalization. Experimental results show that when trained on a single location, the model maintains high predictive accuracy for other sites within the same climate zone, with no noticeable performance loss, and exhibits only minimal degradation when applied across different climate zones. These findings demonstrate the potential of climate-informed generalization for developing scalable and reusable surrogate models, supporting more sustainable and optimized building design practices.)*
