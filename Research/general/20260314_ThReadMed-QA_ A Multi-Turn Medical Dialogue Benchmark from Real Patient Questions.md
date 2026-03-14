---
title: "ThReadMed-QA: A Multi-Turn Medical Dialogue Benchmark from Real Patient Questions"
score: 1
domain: "general"
type: "Base"
---
# 📄 ThReadMed-QA: A Multi-Turn Medical Dialogue Benchmark from Real Patient Questions

- **来源**: arXiv cs.CL | [链接](https://arxiv.org/abs/2603.11281)
- **得分**: 1 (D-Score: 0, Pref: False)

---
## 中文摘要
**标题：ThReadMed-QA：源自真实患者提问的多轮医疗对话基准**

**摘要：** 现有的医疗问答基准主要侧重于评估单轮交互，未能有效捕捉真实患者咨询中不断迭代、寻求澄清的本质。我们推出了 ThReadMed-QA，这是一个包含 2,437 条完整回答的医患对话串的基准数据集。该数据集提取自 r/AskDocs 社区，包含 8,204 个问答对，对话轮数最高可达 9 轮。不同于以往依赖模拟对话、对抗性提示或考试类问题的研究，ThReadMed-QA 捕捉了真实的患者追问以及经核实的医生回答，真实反映了患者在互联网上寻求医疗信息的自然方式。

我们选取了 238 个对话（共 948 个问答对）作为分层测试集，并利用基于医生金标准（ground truth）校准的“大语言模型裁判”（LLM-as-a-judge）评分标准，评估了五种最先进的大语言模型——GPT-5、GPT-4o、Claude Haiku、Gemini 2.5 Flash 和 Llama 3.3 70B。实验结果显示，即便是表现最强的 GPT-5，其完全正确率也仅为 41.2%。所有五种模型在从第 0 轮到第 2 轮的演进中表现均显著下降（p < 0.001），到第三轮时错误率大约翻了三倍。

我们发现了模型在单轮能力与多轮可靠性之间存在一种根本性的矛盾：初始表现最强的模型（GPT-5 得分 75.2；Claude Haiku 得分 72.3，满分 100）在第 2 轮时下滑最为剧烈（分别下降 16.2 和 25.0 分），而表现较弱的模型则趋于平稳或略有提升。为此，我们引入了两个指标来量化多轮失效模式：对话一致性得分（CCS）和错误传播率（EPR）。CCS 显示，在 Claude Haiku 的对话中，近三分之一的对话会在同一对话串内于“完全正确”和“完全错误”的回答之间大幅摆动。EPR 则表明，在所有模型中，单次回答错误会使后续轮次出错的概率增加 1.9 至 6.1 倍。

*(原始摘要: arXiv:2603.11281v1 Announce Type: new 
Abstract: Medical question-answering benchmarks predominantly evaluate single-turn exchanges, failing to capture the iterative, clarification-seeking nature of real patient consultations. We introduce ThReadMed-QA, a benchmark of 2,437 fully-answered patient-physician conversation threads extracted from r/AskDocs, comprising 8,204 question-answer pairs across up to 9 turns. Unlike prior work relying on simulated dialogues, adversarial prompts, or exam-style questions, ThReadMed-QA captures authentic patient follow-up questions and verified physician responses, reflecting how patients naturally seek medical information online. We evaluate five state-of-the-art LLMs -- GPT-5, GPT-4o, Claude Haiku, Gemini 2.5 Flash, and Llama 3.3 70B -- on a stratified test split of 238 conversations (948 QA pairs) using a calibrated LLM-as-a-judge rubric grounded in physician ground truth. Even the strongest model, GPT-5, achieves only 41.2% fully-correct responses. All five models degrade significantly from turn 0 to turn 2 (p < 0.001), with wrong-answer rates roughly tripling by the third turn. We identify a fundamental tension between single-turn capability and multi-turn reliability: models with the strongest initial performance (GPT-5: 75.2; Claude Haiku: 72.3 out of 100) exhibit the steepest declines by turn 2 (dropping 16.2 and 25.0 points respectively), while weaker models plateau or marginally improve. We introduce two metrics to quantify multi-turn failure modes: Conversational Consistency Score (CCS) and Error Propagation Rate (EPR). CCS reveals that nearly one in three Claude Haiku conversations swings between a fully correct and a completely wrong response within the same thread. EPR shows that a single wrong turn raises the probability of a subsequent wrong turn by 1.9-6.1x across all models.)*
