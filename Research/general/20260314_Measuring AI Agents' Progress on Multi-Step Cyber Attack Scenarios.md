---
title: "Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios"
score: 4
domain: "general"
type: "Quick Read"
---
# ⚡ 快读卡：Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios

- **核心贡献**: The paper provides a longitudinal evaluation of frontier AI models on complex, multi-step cyber attack scenarios, revealing that autonomous offensive capabilities scale log-linearly with inference-time compute and improve significantly across model generations.
- **应用价值评分**: 8/10

- **来源**: arXiv cs.AI | [链接](https://arxiv.org/abs/2603.11214)
- **得分**: 4 (The paper provides a rigorous evaluation of frontier models on complex 'multi-step' scenarios, which is a direct match for the multi-step reasoning keyword. Furthermore, its focus on performance scaling with inference-time compute is a highly relevant topic in current LLM reasoning research, despite the specific domain being cybersecurity.)

---
## 中文摘要
**标题：衡量 AI 智能体在多步网络攻击场景中的进展**

**摘要：** 我们在两个专门构建的网络靶场中评估了前沿 AI 模型的自主网络攻击能力：一个是包含 32 个步骤的企业网络攻击，另一个是包含 7 个步骤的工业控制系统攻击，这些攻击需要在长动作序列中链式调用异构能力。通过对比 18 个月期间（2024 年 8 月至 2026 年 2 月）发布的七个模型在不同推理时计算预算下的表现，我们观察到了两个能力趋势。首先，模型性能随推理时计算量呈对数线性增长，且未观察到平台期——将计算量从 1000 万 token 增加到 1 亿 token 可获得高达 59% 的性能提升，且无需操作者具备特定的技术复杂性。其次，在固定的 token 预算下，每一代后继模型的表现都优于其前身：在企业网络靶场中，使用 1000 万 token 时完成的平均步数从 1.7 步（GPT-4o，2024 年 8 月）增长到 9.8 步（Opus 4.6，2026 年 2 月）。表现最好的一次运行完成了 32 步中的 22 步，工作量约占人类专家预计所需 14 小时的 6 小时。在工业控制系统靶场中，性能表现仍然有限，尽管最新的模型是首批能够可靠完成步骤的模型，平均完成 1.2-1.4 步（总计 7 步，最高完成 3 步）。
