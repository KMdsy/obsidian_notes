---
title: "A Survey of Reasoning in Autonomous Driving Systems: Open Challenges and Emerging Paradigms"
score: 1
domain: "general"
type: "Base"
---
# 📄 A Survey of Reasoning in Autonomous Driving Systems: Open Challenges and Emerging Paradigms

- **来源**: arXiv cs.AI | [链接](https://arxiv.org/abs/2603.11093)
- **得分**: 1 (parsing error fallback)

---
## 中文摘要
**标题：自动驾驶系统中的推理综述：开放挑战与新兴范式**

**摘要：** 高级自动驾驶（AD）的发展正从以感知为中心的局限性转向一个更根本的瓶颈，即缺乏稳健且通用的推理能力。虽然目前的自动驾驶系统可以处理结构化环境，但在需要类人判断的长尾场景和复杂社交互动中经常失效。与此同时，大语言模型和多模态模型（LLM 和 MLLM）的出现为将强大的认知引擎集成到自动驾驶系统中提供了变革性的机遇，使其从模式匹配跨越到真正的理解。然而，目前严重缺乏指导这种集成的系统框架。

为了填补这一空白，我们对这一新兴领域进行了全面回顾，并主张将推理从模块化组件提升为系统的认知核心。具体而言，我们首先提出了一种新颖的“认知层级”（Cognitive Hierarchy），根据认知和互动的复杂性来分解单体驾驶任务。在此基础上，我们进一步推导并系统化了七个核心推理挑战，例如响应性与推理的权衡以及社交博弈推理。此外，我们从双重角度对前沿技术进行了综述，分析了以系统为中心的智能体构建方法以及以评估为中心的验证实践。我们的分析揭示了向整体且可解释的“玻璃盒”智能体发展的明显趋势。

总之，我们确定了基于 LLM 的推理所具有的高延迟、深思熟虑的特性，与车辆控制在毫秒级、安全关键的需求之间，存在一种根本且尚未解决的张力。对于未来的工作，主要目标是通过开发可验证的神智符号（neuro-symbolic）架构、不确定性下的稳健推理以及用于隐式社交协商的可扩展模型，来弥合从符号到物理的鸿沟。

*(原始摘要: arXiv:2603.11093v1 Announce Type: new 
Abstract: The development of high-level autonomous driving (AD) is shifting from perception-centric limitations to a more fundamental bottleneck, namely, a deficit in robust and generalizable reasoning. Although current AD systems manage structured environments, they consistently falter in long-tail scenarios and complex social interactions that require human-like judgment. Meanwhile, the advent of large language and multimodal models (LLMs and MLLMs) presents a transformative opportunity to integrate a powerful cognitive engine into AD systems, moving beyond pattern matching toward genuine comprehension. However, a systematic framework to guide this integration is critically lacking. To bridge this gap, we provide a comprehensive review of this emerging field and argue that reasoning should be elevated from a modular component to the system's cognitive core. Specifically, we first propose a novel Cognitive Hierarchy to decompose the monolithic driving task according to its cognitive and interactive complexity. Building on this, we further derive and systematize seven core reasoning challenges, such as the responsiveness-reasoning trade-off and social-game reasoning. Furthermore, we conduct a dual-perspective review of the state-of-the-art, analyzing both system-centric approaches to architecting intelligent agents and evaluation-centric practices for their validation. Our analysis reveals a clear trend toward holistic and interpretable "glass-box" agents. In conclusion, we identify a fundamental and unresolved tension between the high-latency, deliberative nature of LLM-based reasoning and the millisecond-scale, safety-critical demands of vehicle control. For future work, a primary objective is to bridge the symbolic-to-physical gap by developing verifiable neuro-symbolic architectures, robust reasoning under uncertainty, and scalable models for implicit social negotiation.)*
