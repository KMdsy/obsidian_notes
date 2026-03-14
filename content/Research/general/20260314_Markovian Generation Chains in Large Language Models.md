---
title: "Markovian Generation Chains in Large Language Models"
score: 1
domain: "general"
type: "Base"
---
# 📄 Markovian Generation Chains in Large Language Models

- **来源**: arXiv cs.CL | [链接](https://arxiv.org/abs/2603.11228)
- **得分**: 1 (D-Score: 0, Pref: False)

---
## 中文摘要
### 论文标题
**大语言模型中的马尔可夫生成链 (Markovian Generation Chains in Large Language Models)**

### 摘要翻译
大语言模型（LLMs）的广泛普及引发了一个重要的问题：当文本经过 LLMs 的反复处理时，它们会如何演变？在本文中，我们将这种迭代推理过程定义为**马尔可夫生成链**。在该链条中，每一步推理都以特定的提示词模板和前一步的输出作为输入，而不包含任何先前的记忆。

通过迭代改写和往返翻译实验，我们发现输出结果要么收敛于一个较小的循环集合，要么在有限的步数内持续产生新的句子。通过句子级的马尔可夫链建模以及对模拟数据的分析，我们证明了迭代过程既可能增加也可能减少句子的多样性，具体取决于温度参数（temperature）和初始输入句子等因素。这些研究结果为迭代式 LLM 推理的动力学过程及其对多智能体 LLM 系统的影响提供了极具价值的见解。

*(原始摘要: arXiv:2603.11228v1 Announce Type: new 
Abstract: The widespread use of large language models (LLMs) raises an important question: how do texts evolve when they are repeatedly processed by LLMs? In this paper, we define this iterative inference process as Markovian generation chains, where each step takes a specific prompt template and the previous output as input, without including any prior memory. In iterative rephrasing and round-trip translation experiments, the output either converges to a small recurrent set or continues to produce novel sentences over a finite horizon. Through sentence-level Markov chain modeling and analysis of simulated data, we show that iterative process can either increase or reduce sentence diversity depending on factors such as the temperature parameter and the initial input sentence. These results offer valuable insights into the dynamics of iterative LLM inference and their implications for multi-agent LLM systems.)*
