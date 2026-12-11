# 自动演化的评测：以 CUA-SEE 为锚点的论文与文章整理

> 整理日期：2026-12-11（北京时间）
> 起点论文：**Self-Evolving Evaluation Environments for Computer-Use Agents**（CUA-SEE，arXiv 2611.30962，2026-11-23）
> 范围：重点是**自动演化的评测**，也就是题目、难度、覆盖面或 verifier（判分器）会自动更新的 benchmark / 评测环境；不限于 computer-use agent。论文之外，也收了几篇有实质内容的博客和技术文章。
> 用途：作为 eval 资源 GitHub 仓库的一部分。每条都记录了标题、作者、日期、规范链接、一句话说明和演化类型。

---

## 0. 先读这一段：什么叫“自动演化的评测”

**静态评测**：题目和判分规则定下来以后就不再变。agent 变强以后会出现三个问题：

1. **饱和**：大家都考到高分，分数拉不开差距。
2. **污染**：题目可能已经进了训练数据，分数被高估。
3. **诊断力不足**：只给一个总分，看不出 agent 到底卡在哪里。

**自动演化的评测**让评测本身也会“成长”。按“什么在变”和“靠什么信号来变”，可以分成下面几类（后文每条都标了类型代号）：

| 代号 | 子类型 | 什么在变 | 靠什么信号 |
|---|---|---|---|
| **T1** | 题目改写 / 难度升级 | 从旧题改写出新题或更难的题 | 预设的改写规则，或探索过程 |
| **T2** | 评测结果驱动的闭环演化 | 下一轮题目 | 上一轮 agent 的执行轨迹、失败模式、通过率 |
| **T3** | 诊断性 / 自适应探测 | 给某个模型出的下一道题 | 该模型当前的作答结果，目标是逼近它的能力边界 |
| **T4** | verifier / rubric 演化 | 判分器、检查点、评分细则 | 执行状态、对抗样本、人工审计 |
| **T5** | 自动生成“任务 + 可执行 verifier” | 一次性或批量造题（不一定多轮演化） | 环境状态、试跑结果 |
| **T6** | 环境演化 | 工具、schema、环境本身 | 图变换、环境漂移 |
| **T7** | 定期刷新（live benchmark） | 题库内容 | 时间：定期加入新发布的题 |
| **T8** | 从轨迹 / 真实使用记录造题 | 一次性构建题库 | 真实会话、录屏、部署轨迹 |
| **A** | 相邻：用于**训练**的自演化环境或数据 | 训练任务 | agent 的成败 |
| **B** | 相邻：评测“会自我演化的 agent” | 被测对象在演化，评测本身不一定演化 | — |

**一个容易混淆的点**：“自动生成评测”（T5）不等于“自动演化评测”。前者只是造一次题；后者会根据评测结果，一轮一轮地更新题目或判分器。CUA-SEE 属于后者。

---

## 1. 锚点：CUA-SEE

- **标题**：Self-Evolving Evaluation Environments for Computer-Use Agents
- **作者**：Wenhao Wang, Panrong Tong, Quyu Kong, Pengxiang Li, Haowen Yang, chenglin Cai, Siheng Chen, Yue Wang（arXiv 页面按此列出；单位包括 Alibaba Token Hub、浙江大学、上海交通大学）
- **日期**：2026-11-23（v1）
- **链接**：https://arxiv.org/abs/2611.30962 （HTML：https://arxiv.org/html/2611.30962）
- **一句话**：一个闭环评测环境，根据 agent 的执行轨迹（rollout）同时演化“评测题目”和“可执行 verifier”。
- **类型**：T2 + T3 + T4（三类同时做）

**它怎么做**（依据摘要和引言）：
- 指出静态 CUA 评测有三个问题：题目固定，难度有上限；人工造题覆盖的软件功能有限（论文审计 OSWorld 核心应用后称，现有任务只用到可用软件功能分类的不到 20%）；评测本身不会跟着能力边界移动。
- **Benchmark Task Evolution（扩大范围）**：汇总一组不同 agent 的轨迹，判断每道源题属于“已掌握 / 有区分度 / 不稳定 / 受干扰”中的哪一类；再生成“后代任务”，目标是同时推进难度前沿和功能覆盖。后代任务保留与源题的语义血缘。
- **Diagnostic Task Evolution（提高分辨率）**：针对单个 agent，在它“能过 / 不能过”的边界附近出探测题。成功就往上调难度，失败就往下调，结果含糊时先排除干扰因素。
- **Verifier Evolution（提高精度）**：把演化后的任务要求变成基于软件状态的检查点；由 verifier agent 和 pass agent 互相做对抗式审查。
- 论文报告的结果：经过 4 轮演化，5 个 agent 的宏平均分从 60.6 降到 47.5，轨迹长度从 27.4 步增加到 39.3 步，精确功能覆盖扩大 3.65 倍；演化后的检查点 verifier 与人工轨迹判断的一致率为 84.0%。（这些数字都来自论文，我没有独立复核。）

**它自己点名的相关工作**（第 2 节 Related Work）：
- 静态 CUA 基准：OSWorld、WindowsAgentArena。
- 自动造“可验证任务”：CUA-Gym、OpenComputer。论文说它们的主要目标是扩大可验证环境或训练数据，而不是根据某个 agent 的表现反复调整 benchmark。
- 评测演化：Benchmark Self-Evolving、AutoEvoEval、EvoCodeBench。
- **最接近的是 TRACE**。论文说 TRACE 只演化任务难度，用的是固定的精确匹配 verifier，没有处理 verifier 演化。

---

## 2. 最相关的核心论文（按子类型分组）

### 2.1 T2：用评测结果驱动下一轮出题（与 CUA-SEE 的闭环最像）

**EvoProbe: Evaluation-Driven Benchmark Evolution for LLM Agents**
- 作者：Qianhong Guo, Wei Xie, Xiaofang Cai, Shuoyoucheng Ma, Chengxin Hu, Baosheng Wang
- 日期：2026-10-14 ｜ 链接：https://arxiv.org/abs/2610.19433 ｜ 类型：T2 + T3
- 一句话：把“出题 → 诊断性评测 → 根据反馈再出题”串成闭环，用阶段级瓶颈、成功模式和失败模式作为诊断反馈，生成新的可执行任务。
- 与 CUA-SEE 的相似处：同样是闭环，同样把诊断结果反馈给出题环节。摘要报告，在网络安全任务上做了两轮，8 个模型在更新后的任务上 Outcome 平均相对下降 11.8%，Pass^3 平均相对下降 40.0%。
- 不同处：领域是网络安全；摘要没有提到 verifier 本身会演化；实验只有两轮。

**Evolving Self-tuning Benchmarks for Long-Horizon Tool Use（TURTLE）**
- 作者：Hyunji Alex Nam, Michael Dennis, Natasha Jaques, Minsuk Chang
- 日期：2026-10-19 ｜ 链接：https://arxiv.org/abs/2610.27307 ｜ 类型：T2
- 一句话：用无监督环境设计（UED）的思路，由 proposer、solver、feedback generator 三个 LLM agent 演化已有的工具使用任务；proposer 得到的奖励偏向“难但可解”的题。
- 相似处：题目根据 solver 的实际表现来调整难度，反馈生成器会总结 solver 的执行轨迹。论文称演化后的测试集是 “evolving, self-tuning”。
- 不同处：目标难度是 solver 的“学习前沿”，例如让题目落在 40–60% 完成率附近；没有 verifier 演化，也没有按单个 agent 做边界诊断。

**AutoSciBench: Autonomous Benchmark Generation for Evaluating Scientific Agents**
- 作者：Dongki Kim, Namkyeong Lee, Surag Nair, Carl Edwards, Xiner Li, Edward De Brouwer, Jenna Lynn Collier, Sung Ju Hwang, Gabriele Scalia, Ehsan Hajiramezanali
- 日期：2026-10-04 ｜ 链接：https://arxiv.org/abs/2610.05140 ｜ 类型：T2
- 一句话：研究科学 agent 的 benchmark 能否自动生成，并随 agent 能力的提升迭代调整。它用 solver 轨迹和 judge 反馈修改题目的“配方”或“概念”，堵住被发现的捷径。
- 相似处：根据 solver 的表现修订题目，并明确提出评测要“随 agent 能力演化”。
- 不同处：领域是计算生物、材料科学、临床影像；修订的是题目构造方式，摘要没有提到 verifier 演化。

**Towards Self-Evolving Benchmarks: Synthesizing Agent Trajectories via Test-Time Exploration under Validate-by-Reproduce Paradigm（TRACE）**
- 作者：Dadi Guo, Tianyi Zhou, Dongrui Liu, Chen Qian, Qihan Ren, Shuai Shao, Zhiyuan Fan, Yi R. Fung, Kun Wang, Linfeng Zhang, Jing Shao
- 日期：2025-10-01（arXiv v3 更新于 2026-03-24）；ICLR 2026 版本标题为 *Towards Self-Evolving Agent Benchmarks: Validatable Agent Trajectory via Test-Time Exploration*
- 链接：https://arxiv.org/abs/2510.00415 ｜ 类型：T1 + T2（从种子题出发，借 agent 探索来升级难度）
- 一句话：从现有 benchmark 的一道原题出发，让 agent 自由探索，把它演化成更难的新题，同时记录可验证、可复现的执行轨迹。
- 相似处：这是 CUA-SEE 明确说“最接近”的工作，同样针对 benchmark 很快被刷到顶的问题，同样产出轨迹。
- 不同处：CUA-SEE 指出 TRACE 只处理难度，verifier 是静态的精确匹配。实验对象是 GAIA 和 AIME-2024，不是桌面 CUA。

**AgenticEval: Toward Agentic and Self-Evolving Safety Evaluation of Large Language Models**
- 作者：Yixu Wang, Xin Wang, Yang Yao, Xinyuan Li, Xibang Yang, Yan Teng, Xingjun Ma, Yingchun Wang
- 日期：2025-09-30 ｜ 链接：https://arxiv.org/abs/2509.26100 ｜ 类型：T2
- 一句话：多智能体框架，从非结构化的政策文件出发自动生成安全 benchmark，再从评测结果中学习，构造逐步更复杂、更有针对性的测试用例。
- 相似处：有“自评演化循环”，根据上一轮结果出更难的题。摘要举例：GPT-5 在 EU AI Act 上的安全率经过多轮迭代从 72.50% 降到 36.36%。
- 不同处：领域是安全合规；被测对象是 LLM，不是交互式 agent。

### 2.2 T1：题目改写 / 难度升级（早期和通用方法）

**Benchmark Self-Evolving: A Multi-Agent Framework for Dynamic LLM Evaluation**
- 作者：Siyuan Wang, Zhuohan Long, Zhihao Fan, Zhongyu Wei, Xuanjing Huang
- 日期：2024-02-18（COLING 2025）｜ 链接：https://arxiv.org/abs/2402.11443 ｜ 类型：T1
- 一句话：用多智能体系统改写原题的上下文或问题，通过 6 种改写操作生成新题，用于可扩展、鲁棒、细粒度的评测。
- 相似处：CUA-SEE 在相关工作中把它列为评测演化的早期工作。
- 不同处：面向问答、推理等封闭式任务，按预设操作改写，不读取 agent 轨迹，也不涉及 verifier。

**AutoEvoEval: An Automated Framework for Evolving Close-Ended LLM Evaluation Data**
- 作者：JiaRu Wu, Mingwei Liu
- 日期：2025-06-30 ｜ 链接：https://arxiv.org/abs/2506.23735 ｜ 类型：T1
- 一句话：为选择题等封闭式任务定义 22 种可解释的原子演化操作，并支持多轮组合，生成多样、更难的测试样本。
- 相似处：CUA-SEE 相关工作中提到的“基于规则编辑”的演化方法。
- 不同处：重点是鲁棒性测试；不根据被测模型的表现来调整；不是 agent 任务。

**ArenaBencher: Automatic Benchmark Evolution via Multi-Model Competitive Evaluation**
- 作者：Qin Liu, Jacob Dineen, Yuxi Huang, Sheng Zhang, Hoifung Poon, Ben Zhou, Muhao Chen
- 日期：2025-10-09 ｜ 链接：https://arxiv.org/abs/2510.08569 ｜ 类型：T1/T2（多模型反馈驱动的更新）
- 一句话：推断每道测试题考查的核心能力，生成保持原目标的新题，汇总多个模型的反馈，挑出能暴露共同弱点的题，迭代更新 benchmark，同时保持可比性。
- 相似处：和 CUA-SEE 的“cohort（一组 agent）校准”思路相近，都看多个模型的共同表现，而不是迁就某一个模型。
- 不同处：面向数学、常识推理、安全等领域的问答；不涉及可执行 verifier。

**BenchEvolver: Frontier Task Synthesis via Solution-Centric Evolution**
- 作者：Yangzhen Wu, Aaron J. Li, Wenjie Ma, Li Cao, Ziheng Zhou, Mert Cemri, Shu Liu, Yuran Xiu, Chenxiao Yan, Haikun Zhao, Bin Yu, Ion Stoica, Dawn Song
- 日期：2026-05-31 ｜ 链接：https://arxiv.org/abs/2606.01286 ｜ 类型：T1
- 一句话：以“解法”为中心做演化，把现有编程题变成明显更难的版本，并依托可执行语义保证题目有效、参考解正确。
- 相似处：从种子题派生更难的后代题，用来恢复区分度。
- 不同处：领域是代码（LiveCodeBench、SciCode）；论文也把演化出的题用于训练，摘要没有按评测反馈做多轮闭环。

**A Matter of TASTE: Improving Coverage and Difficulty of Agent Benchmarks**
- 作者：Tomer Keren, Nitay Calderon, Asaf Yehudai, Yotam Perlitz, Michal Shmueli-Scheuer, Roi Reichart
- 日期：2026-05-27 ｜ 链接：https://arxiv.org/abs/2605.28556 ｜ 类型：T1（同时关注覆盖面）
- 一句话：反过来构造任务：先采样覆盖面广的工具调用序列，再实例化成完整任务，并通过迭代的难度演化加以改进，得到 τ^c-Bench。
- 相似处：和 CUA-SEE 一样同时追求难度和覆盖面。
- 不同处：摘要没有说演化是由被测 agent 的轨迹驱动的，也没有提到 verifier 演化。

**KBE-DME: Dynamic Multimodal Evaluation via Knowledge Enhanced Benchmark Evolution**
- 作者：Junzhe Zhang, Huixuan Zhang, Xiaojun Wan
- 日期：2025-10-24 ｜ 链接：https://arxiv.org/abs/2510.21182 ｜ 类型：T1
- 一句话：把静态多模态 VQA benchmark 转成可控的动态版本，可以重新选择图像中的视觉信息，也可以引入外部文本知识，并通过调节探索程度控制难度。
- 不同处：面向多模态问答，与 agent 和 verifier 无关。

**From Static Benchmarks to Dynamic Protocol: Agent-Centric Text Anomaly Detection for Evaluating LLM Reasoning**
- 作者：Seungdong Yoa, Sanghyu Yoon, Suhee Yoon, Dongmin Kim, Ye Seul Sim, Junhyun Lee, Woohyung Lim
- 日期：2026-02-27 ｜ 链接：https://arxiv.org/abs/2602.23729 ｜ 类型：T1/T3
- 一句话：teacher 出题，orchestrator 验证题目，student 作答；student 答对时，就让 teacher 生成更难的变体，难度随参与角色的能力自动上升。
- 相似处：难度跟着被测者的表现往上调。
- 不同处：任务形式是文本异常检测。

**One Battle After Another: Probing LLMs' Limits on Multi-Turn Instruction Following with a Benchmark Evolving Framework（EvolIF）**
- 作者：Qi Jia, Ye Shen, Xiujie Song, Kaiwei Zhang, Shibo Wang, Dun Pei, Xiangyang Zhu, Guangtao Zhai
- 日期：2025-11-05 ｜ 链接：https://arxiv.org/abs/2511.03508 ｜ 类型：T1/T3
- 一句话：用查询合成 agent 模拟用户连续提出要求，对话轮数不固定，直到“用户耐心耗尽”才结束评测，以此探测多轮指令遵循的极限。
- 不同处：演化体现在对话不断延长、约束不断增加，不是根据轨迹重写任务。

**Code2Math: Can Your Code Agent Evolve Math Problems Through Exploration?**
- 作者：Dadi Guo, Yuejin Xie, Qingyu Liu, Weixian Huang, Jiayu Liu, Zhiyuan Fan, Qihan Ren, Shuai Shao, Tianyi Zhou, Jianjie Feng, Wenze Su, Yujiu Yang, Dongrui Liu, Yi R. Fung
- 日期：2026-03-03 ｜ 链接：https://arxiv.org/abs/2603.03202 ｜ 类型：T1
- 一句话：TRACE 团队的后续工作，让代码 agent 通过探索把已有数学题演化成更复杂的变体，并验证新题可解、更难。
- 不同处：面向数学题的合成，可用于训练、评测和自演化。

**AutoBencher: Towards Declarative Benchmark Construction**
- 作者：Xiang Lisa Li, Farzaan Kaiyom, Evan Zheran Liu, Yifan Mai, Percy Liang, Tatsunori Hashimoto
- 日期：2024-07-11 ｜ 链接：https://arxiv.org/abs/2407.08351 ｜ 类型：T1（自动构建，按声明的目标优化）
- 一句话：把“题目要难、主题要显著”等要求写成优化目标，由 LLM 反复提出并改进数据集描述，再据此生成题目。
- 不同处：一次性优化出一套题，不构成持续闭环。

**DyVal: Dynamic Evaluation of Large Language Models for Reasoning Tasks**
- 作者：Kaijie Zhu, Jiaao Chen, Jindong Wang, Neil Zhenqiang Gong, Diyi Yang, Xing Xie
- 日期：2023-09-29 ｜ 链接：https://arxiv.org/abs/2309.17167 ｜ 类型：T1（程序化生成，难度可控）
- 一句话：用有向无环图动态生成复杂度可控的推理题，缓解数据污染和难度固定的问题。

**Dynamic Evaluation of Large Language Models by Meta Probing Agents（DyVal 2）**
- 作者：Kaijie Zhu, Jindong Wang, Qinlin Zhao, Ruochen Xu, Xing Xie
- 日期：2024-02-21 ｜ 链接：https://arxiv.org/abs/2402.14865 ｜ 类型：T1
- 一句话：由探测 agent 和判断 agent 按心理测量学的三个基本认知能力，把原题改写成新题，支持多面向分析。

### 2.3 T3：诊断性 / 自适应探测（逼近能力边界）

**ProbeAgent: Principled Diagnosis of Agent Failures in Verifiable Environments**
- 作者：Yue Huang, Yuchen Ma, Shuhang Lin, Yuyang Wu, Zixuan Weng, Zixiang Xu, Xiangqi Wang, Yuexing Hao, Yujun Zhou, Yue Zhao, Olexandr Isayev, Stefan Feuerriegel, Xiangliang Zhang
- 日期：2026-11-19 ｜ 链接：https://arxiv.org/abs/2611.26897 ｜ 类型：T3
- 一句话：对每条失败轨迹推测失败原因，再构造“保留疑似原因、只换周围情境”的新任务，让 agent 重做，看同样的错误是否再次出现，最后归纳出共同的失败模式。
- 相似处：和 CUA-SEE 的诊断演化一样，通过新造的可执行任务去验证某个能力弱点。
- 不同处：目标是解释失败，不是持续抬高 benchmark 难度；摘要没有提到 verifier 演化。

**DR-Arena: an Automated Evaluation Framework for Deep Research Agents**
- 作者：Yiwen Gao, Ruochen Zhao, Yang Deng, Wenxuan Zhang
- 日期：2026-01-15 ｜ 链接：https://arxiv.org/abs/2601.10504 ｜ 类型：T3
- 一句话：用实时网络热点构建信息树，由自动 Examiner 出题；“自适应演化循环”根据实时表现逐步加大任务复杂度，直到能力边界清楚显现。
- 相似处：自适应地升级难度，直到找到边界，这和 CUA-SEE 的诊断演化目标一致。
- 不同处：对象是深度研究 agent；摘要没有提到 verifier 演化。

**LivingArena: Do LLMs Know What Other LLMs Don't? Peer-Probing as Scalable Evaluation**
- 作者：Xingyu Chen, Rui Wang, Zhaopeng Tu, Liefeng Bo
- 日期：2026-06-19 ｜ 链接：https://arxiv.org/abs/2607.24780 ｜ 类型：T3
- 一句话：让模型轮流互相出题，出题方根据交互历史找出对手的弱点，构造有针对性、可验证的题目。
- 不同处：面向 LLM 问答，靠模型互相当出题人。

**SEAM: A Self-Evolving and Adaptive Probing Framework for Automatic MLLM Hallucination Evaluation**
- 作者：Shiyu Zhang, Zengyi Wo, Yuming Liao, Ran He, Caifeng Shan, Yanbo Fan
- 日期：2026-11-25 ｜ 链接：https://arxiv.org/abs/2611.34598 ｜ 类型：T3 + T2（探测技能本身也会演化）
- 一句话：双循环框架：内层根据 verifier 和被测模型的反馈调整测试题，找出该模型特有的幻觉；外层把历史探测轨迹提炼成可复用的技能更新。
- 不同处：领域是多模态幻觉评测。

**SecProbe: Adaptive Evaluation of Coding Agents on Cybersecurity Vulnerabilities**
- 作者：Xiaonan Luo, Yue Huang, Kehan Guo, Ping He, Chuan Zou, Chujie Gao, Lichi Li, Yuchen Ma, Zhangchen Xu, Zichen Chen, Yufei Han, Xiangliang Zhang
- 日期：2026-09-27 ｜ 链接：https://arxiv.org/abs/2609.33763 ｜ 类型：T3（基于 IRT 的自适应选题和按需造题）
- 一句话：结合项目反应理论（IRT）和按需合成的仓库级漏洞修复任务，根据已观察到的表现估计 agent 能力，再决定选用现有题还是合成新题。
- 不同处：重点是用更少的题得到同样的能力估计，不是抬高难度。

**JudgeAgent: Beyond Static Benchmarks for Knowledge-Driven and Dynamic LLM Evaluation**
- 作者：Zhichao Shi, Xuhui Jiang, Chengjin Xu, Cangli Yao, Shengjia Ma, Yinghan Shen, Zixuan Li, Jian Guo, Yuanzhuo Wang
- 日期：2025-09-02 ｜ 链接：https://arxiv.org/abs/2509.02097 ｜ 类型：T3
- 一句话：让 agent 沿着知识图谱出题，并用“难度自适应的多轮面试”机制，按被测模型的表现调整下一题的难度，刻画它的知识边界。

**Agent-Testing Agent: A Meta-Agent for Automated Testing and Evaluation of Conversational AI Agents**
- 作者：Sameer Komoravolu, Khalil Mrini
- 日期：2025-08-24 ｜ 链接：https://arxiv.org/abs/2508.17393 ｜ 类型：T3
- 一句话：一个元 agent 生成针对角色设定的对抗性测试，难度根据 judge 反馈自适应调整，把后续测试引向被测 agent 最弱的能力。正文描述它会“逼近 agent 的失败边界”：成功就出更难的题，失败就出更简单的题。
- 相似处：和 CUA-SEE 诊断演化中的“上下夹逼”很像。
- 不同处：对象是对话式 agent，用 LLM-as-a-Judge 打分。

**X-RAY: Mapping LLM Reasoning Capability via Formalized and Calibrated Probes**
- 作者：Tianxi Gao, Yufan Cai, Yusi Yuan, Jin Song Dong
- 日期：2026-03-05 ｜ 链接：https://arxiv.org/abs/2603.05290 ｜ 类型：T3（校准过的结构化探测题，非闭环）
- 一句话：用形式化工具生成结构受控的探测题，把推理能力画成随结构变化的“能力图”。
- 不同处：探测题是预先设计的，不根据模型作答在线调整。

**ComponentBench: Diagnosing Component-Level Failures in Computer-Use Agents**
- 作者：Tianchen Guan, Xinlei Lin, Royce Cheng-Yue, Xiangjun Wang, Shuyan Zhou
- 日期：2026-08-18 ｜ 链接：https://arxiv.org/abs/2608.18307 ｜ 类型：T3（诊断型 CUA benchmark，静态）
- 一句话：围绕 97 类标准 UI 组件构造 2,910 个程序化验证的任务，诊断 CUA 在组件层面的失败，并审计任务实际的结构难度。
- 不同处：题库是静态的，但诊断粒度和 CUA-SEE 想解决的“总分太粗”问题一致。

**Fluid Language Model Benchmarking**
- 作者：Valentin Hofmann, David Heineman, Ian Magnusson, Kyle Lo, Jesse Dodge, Maarten Sap, Pang Wei Koh, Chun Wang, Hannaneh Hajishirzi, Noah A. Smith
- 日期：2025-09-14 ｜ 链接：https://arxiv.org/abs/2509.11106 ｜ 类型：T3（自适应选题，不生成新题）
- 一句话：借鉴心理测量学，用 IRT 估计题目参数，再按被测模型的能力动态挑选题目。

**Adaptive Testing for LLM Evaluation: A Psychometric Alternative to Static Benchmarks（ATLAS）**
- 作者：Peiyu Li, Xiuxiu Tang, Si Chen, Ying Cheng, Ronald Metoyer, Ting Hua, Nitesh V. Chawla
- 日期：2025-10-26 ｜ 链接：https://arxiv.org/abs/2511.04689 ｜ 类型：T3（自适应选题）
- 一句话：基于 IRT，按 Fisher 信息量选题，最多可减少 90% 的题目而保持测量精度。

**Lost in Benchmarks? Rethinking Large Language Model Benchmarking with Item Response Theory**
- 作者：Hongli Zhou, Hui Huang, Ziqing Zhao, Lvyuan Han, Huicheng Wang, Kehai Chen, Muyun Yang, Wei Bao, Jian Dong, Bing Xu, Conghui Zhu, Hailong Cao, Tiejun Zhao
- 日期：2025-05-21 ｜ 链接：https://arxiv.org/abs/2505.15055 ｜ 类型：背景（IRT 分析 benchmark 的测量质量）
- 一句话：用改进的 IRT 估计题目特性和模型能力，分析 11 个 benchmark 的测量质量问题。

> 说明：自适应“选题”（从已有题库里挑）和自适应“造题”（生成新的探测题）是两回事。CUA-SEE 的诊断演化属于后者。

### 2.4 T4：verifier / rubric 演化（判分器跟着变）

**OpenComputer: Verifiable Software Worlds for Computer-Use Agents**
- 作者：Jinbiao Wei, Qianran Ma, Yilun Zhao, Xiao Zhou, Kangqi Ni, Guo Gan, Arman Cohan
- 日期：2026-05-19 ｜ 链接：https://arxiv.org/abs/2605.19769 ｜ 类型：T5 + T4（含“self-evolving verification layer”）
- 一句话：为真实应用构建可检查状态的 verifier，用基于执行的反馈提升 verifier 可靠性，再合成可用机器检查的桌面任务，并用可审计的部分得分来评分。目前覆盖 33 个桌面应用、1,000 个任务。
- 相似处：CUA-SEE 对比表中的一项，也有“自我演化的验证层”。
- 不同处：CUA-SEE 认为它主要是在扩大可验证环境；它不根据 agent 表现去演化任务难度。

**DeepFact: Co-Evolving Benchmarks and Agents for Deep Research Factuality**
- 作者：Yukun Huang, Leonardo F. R. Ribeiro, Momchil Hardalov, Bhuwan Dhingra, Markus Dreyer, Venkatesh Saligrama
- 日期：2026-03-06 ｜ 链接：https://arxiv.org/abs/2603.05912 ｜ 类型：T4（benchmark 标签和理由可修订）
- 一句话：提出 Audit-then-Score：verifier 不同意当前标签时必须提交证据，由审计者裁决，被接受的修订会先更新 benchmark，再给模型打分。
- 相似处：评测标准本身会演化。
- 不同处：演化的是事实性标签，需要人工专家审计，不是可执行 verifier。

**Who Grades the Grader? Co-Evolving Evaluation Metrics and Skills for Self-Improving LLM Agents**
- 作者：Xing Zhang, Guanghui Wang, Yanwei Cui, Ziyuan Li, Wei Qiu, Bing Zhu, Peiyang He
- 日期：2026-07-14 ｜ 链接：https://arxiv.org/abs/2607.12790 ｜ 类型：T4
- 一句话：让“打分函数”本身通过演化搜索来更新，并用一小组锚定参考样本来约束，防止它退化成“永远判通过”。
- 相似处：讨论 verifier 演化和防止 verifier 被钻空子。
- 不同处：目标是自我改进 agent 的训练信号；演化的对象不是任务集。

**GrowLoop: Self-Evolving Conversation Evaluation Seeded by Human**
- 作者：Yihang Lin, Yunze Gao, Zeyang Lin, Dongbo Li, Kun Peng, Yue Liu
- 日期：2026-05-26 ｜ 链接：https://arxiv.org/abs/2605.28882 ｜ 类型：T4（rubric 与案例共同演化）
- 一句话：从少量人工种子标注出发，由 LLM agent 迭代提炼评分 rubric，rubric 和评测案例共同演化，以适应模型进步和场景变化。
- 不同处：评测对象是开放对话的“像人程度”。

**The Red Queen Gödel Machine: Co-Evolving Agents and Their Evaluators**
- 作者：Alex Iacob, Andrej Jovanović, William F. Shen, Daniel Burkhardt, Meghdad Kurmanji, Nurbek Tastan, Lorenzo Sani, Niccolò Alberto Elia Venanzi, Jiayi Nie, Ambroise Odonnat, Zeyu Cao, Bill Marino, Xinchi Qiu, Rika Antonova, Nicholas D. Lane
- 日期：2026-06-24 ｜ 链接：https://arxiv.org/abs/2606.26294 ｜ 类型：T4（评估者与 agent 共同演化）
- 一句话：让学习得到的评估者与自我改进的 agent 一起演化，用于编码、论文写作与评审、奥赛证明评分等场景。
- 不同处：属于自我改进 / 训练搜索框架，不是 benchmark 构建。

**DUET: Co-Evolving Solver and Grader Agents**
- 作者：Fengyu Gao, Sourav Pal, Austin Z. Henley, Arjun Radhakrishna, Gustavo Soares
- 日期：2026-10-02 ｜ 链接：https://arxiv.org/abs/2610.04087 ｜ 类型：T4 / A
- 一句话：交替优化 solver agent 和 grader agent，让评估器随着 solver 一起调整。
- 不同处：目的是改进 agent，不是构建评测集。

---

## 3. T5：自动生成“任务 + 可执行 verifier”（CUA / GUI / Web 为主）

这些工作解决的是“怎么自动造出能判分的题”，是 CUA-SEE 演化的基础部件，但多数只造一次，不会多轮演化。

| 论文 | 作者 | 日期 | 链接 | 一句话 | 类型 |
|---|---|---|---|---|---|
| CUA-Gym: Scaling Verifiable Training Environments and Tasks for Computer-Use Agents | Bowen Wang, Dunjie Lu, Junli Wang, Tianyi Bai, Shixuan Liu, Zhipeng Zhang, Haiquan Wang, Hao Hu, Tianbao Xie, Shuai Bai, Dayiheng Liu, Que Shen, Junyang Lin, Tao Yu | 2026-05-25 | https://arxiv.org/abs/2605.25624 | 同时生成任务指令、环境状态和奖励函数；Generator 造初始和目标状态，Discriminator 写奖励函数，由 orchestrator 迭代到奖励能区分两者；得到 32,112 个训练样本 | T5（训练数据） |
| AgentSynth: Scalable Task Generation for Generalist Computer-Use Agents | Jingxu Xie, Dylan Xu, Xuandong Zhao, Dawn Song | 2025-06-17 | https://arxiv.org/abs/2506.14205 | 先造简单子任务，再组合成长程任务；通过改变子任务数量精确调节难度，共 6,000 多个任务 | T5（难度可控） |
| FinCUABuild: Can Agents Build Reliable Benchmarks for Dynamic Financial Computer Use? | Jingpu Yang, Fengxian Ji, Jinri Guo, Tianhao Li, Qian Jiang, Fan Zhang, Min Peng, Qianqian Xie, Preslav Nakov, Zhuohan Xie | 2026-09-07 | https://arxiv.org/abs/2609.07603 | 评测“agent 能否自动构造金融 CUA 评测任务”，同时构造任务、环境和 validator | T5（元评测） |
| Screen2Bench: From Screen Recordings to Faithful and Verifiable Computer-Use Benchmarks | Yash Maheshwari, Kaustubh D. Dhole, Suhana Bedi, Nigam H. Shah | 2026-11-29 | https://arxiv.org/abs/2611.39246 | 从录屏重建交互环境，生成带可执行 verifier 的评测任务，并用正确和错误的执行来验证 verifier | T5 + T8 |
| Agent World Model in the Wild: Computer-Use Agent Environment Synthesis（WildAWM） | Zhaoyang Wang 等（12 位） | 2026-10-19 | https://arxiv.org/abs/2610.26828 | 合成同时支持 GUI、MCP、CLI 的环境和任务，用基于执行的质量关卡保证可解、够难、verifier 可靠 | T5 / A |
| SCALECUA: Scaling Computer Use Agents with Verifiable Task Synthesis and Efficient Online RL | Bowen Lv 等（10 位） | 2026-07-13 | https://arxiv.org/abs/2607.11185 | VeriGen 通过 docker 交互和 proposer / judger / checker 多智能体反馈循环生成可验证的 RL 任务 | T5 / A |
| WebForge: Breaking the Realism-Reproducibility-Scalability Trilemma in Browser Agent Benchmark | Peng Yuan, Yuyang Yin, Yuxuan Cai, Zheng Wei | 2026-04-13 | https://arxiv.org/abs/2604.10988 | 四个 agent（Plan、Generate、Refine、Validate）自动生成网页环境和任务；用 7 维难度框架做能力画像 | T5 |
| MCPEval: Automatic MCP-based Deep Evaluation for AI Agent Models | Zhiwei Liu 等（12 位） | 2025-07-17 | https://arxiv.org/abs/2507.12806 | 从 MCP 工具说明自动生成任务，由前沿 agent 试跑验证，失败就修订任务描述 | T5 |
| BenchMint: From Real-World Tasks to Executable Benchmarks | Zining Huang 等（17 位） | 2026-11-22 | https://arxiv.org/abs/2611.29367 | 从同一批源文档同时构造任务和评分标准 | T5 |

---

## 4. T6 / T7：环境演化与定期刷新

| 论文 | 作者 | 日期 | 链接 | 一句话 | 类型 |
|---|---|---|---|---|---|
| The World Won't Stay Still: Programmable Evolution for Agent Benchmarks（ProEvolve） | Guangrui Li, Yaochen Xie, Yi Liu, Ziwei Dong, Xingyuan Pan, Tianqi Zheng, Jason Choi, Michael J. Morais, Binit Jha, Shaunak Mishra, Bingrou Zhou, Chen Luo, Monica Xiao Cheng, Dawn Song | 2026-03-06 | https://arxiv.org/abs/2603.05910 | 把环境（数据、工具、schema）表示成带类型的关系图，用图变换自动生成演化后的可执行环境和任务沙盒，评估 agent 对环境变化的适应能力 | T6 |
| EvoCodeBench: An Evolving Code Generation Benchmark with Domain-Specific Evaluations | Jia Li, Ge Li, Xuanming Zhang, Yunfei Zhao, Yihong Dong, Zhi Jin, Binhua Li, Fei Huang, Yongbin Li | 2024-10-30（NeurIPS 2024） | https://arxiv.org/abs/2410.22821 | 每隔一段时间（如 6 个月）动态更新，以避免数据泄漏，并提供领域标签和分领域评测。CUA-SEE 相关工作引用的就是这一版 | T7 |
| EvoCodeBench: An Evolving Code Generation Benchmark Aligned with Real-World Code Repositories（早期版本） | Jia Li, Ge Li, Xuanming Zhang, Yihong Dong, Zhi Jin | 2024-03-31 | https://arxiv.org/abs/2404.00599 | 同一系列的早期版本，用自动流水线从最新代码仓库更新 benchmark | T7 |
| LiveBench: A Challenging, Contamination-Limited LLM Benchmark | Colin White 等（18 位） | 2024-06-27 | https://arxiv.org/abs/2406.19314 | 每月加入来自新近信息源的题目，按客观标准答案自动评分 | T7 |
| LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code | Naman Jain, King Han, Alex Gu, Wen-Ding Li, Fanjia Yan, Tianjun Zhang, Sida Wang, Armando Solar-Lezama, Koushik Sen, Ion Stoica | 2024-03-12 | https://arxiv.org/abs/2403.07974 | 持续从三个竞赛平台收集新发布的编程题，并按时间切分来检查污染 | T7 |
| MMBench-Live: A Continuously Evolving Benchmark for Multimodal Models | Yuanzhi Liu, Shousheng Zhao, Bo Zhou, Kongming Liang, Zhanyu Ma | 2026-07-02 | https://arxiv.org/abs/2607.01813 | 多智能体流水线自动构造新的多模态评测题，并用分布一致的更新策略保持跨版本可比 | T7 / T1 |
| Claw-Eval-Live: A Live Agent Benchmark for Evolving Real-World Workflows | Chenxin Li 等（11 位） | 2026-04-30 | https://arxiv.org/abs/2604.28139 | 每次发布都根据公开的工作流需求信号重建任务，同时保留带时间戳、可复现的快照；用执行轨迹、审计日志和工作区产物评分 | T7 |

> 注意：T7 的“刷新”多半是按时间加入新题，不一定根据模型表现来调整难度。它能缓解污染，但不一定能解决饱和。

---

## 5. T8：从轨迹 / 真实使用记录生成 benchmark

| 论文 | 作者 | 日期 | 链接 | 一句话 | 类型 |
|---|---|---|---|---|---|
| Harvesting SWE Benchmarks from Wild Vibe Coding Sessions（SessionFarmer） | Ao Lu, Yuanhao Zeng, Shaocheng Lan, Sijie Xu, Jiacheng Bao, Kuang Yan, Heng Lin, Kan Ren | 2026-11-02 | https://arxiv.org/abs/2611.02440 | 把日常开发者和 agent 的编码会话整理成可执行的软件工程任务，并用“破坏需求的变异体 + 盲解 solver”闭环修订测试 | T8 |
| Trace2Eval: Contextualized Evaluation of Coding Agents from Real-World Traces | Ji Shi, Lirong Jie, Lexiao Zou, Yaoming Zhu, Yifan Yang, Xuezhi Cao, Xunliang Cai, Miao Zhang | 2026-11-04 | https://arxiv.org/abs/2611.06506 | 可动态更新的流水线，从真实交互轨迹还原用户请求、工作区状态和执行环境，再用与人工校准过的 rubric 评分 | T8 |
| TraceDance: An Automated System for Building Agent Behavior Benchmarks from Real-World Agent Deployment Traces | Dehai Min 等（16 位） | 2026-09-27 | https://arxiv.org/abs/2609.33295 | 从部署轨迹中为指定的不良行为构造针对性 benchmark，在记录的决策点评估下一轮回复 | T8 |
| RealClawBench: Live OpenClaw Benchmarks from Real Developer-Agent Sessions | Zongwei Lv 等（10 位） | 2026-06-02 | https://arxiv.org/abs/2606.03889 | 从真实 OpenClaw 会话重建执行环境，配上确定性的可验证评分器，得到 281 个可执行任务 | T8 |

与 CUA-SEE 的关系：CUA-SEE 的输入是它自己闭环里 agent 的 rollout 轨迹；这一类的输入是外部真实使用记录。两者都依赖轨迹，但目的不同：T8 追求“贴近真实使用”，CUA-SEE 追求“随能力变化持续更新”。

---

## 6. 奠基性的早期工作与综述

| 论文 | 作者 | 日期 | 链接 | 一句话 | 类型 |
|---|---|---|---|---|---|
| Dynabench: Rethinking Benchmarking in NLP | Douwe Kiela 等（19 位） | 2021-04-07 | https://arxiv.org/abs/2104.14337 | 人和模型共同参与的动态数据构建平台：标注者专门编写能让目标模型出错、但人不会错的样本 | 奠基（人工在环） |
| A Theory of Dynamic Benchmarks | Ali Shirali, Rediet Abebe, Moritz Hardt | 2022-10-06 | https://arxiv.org/abs/2210.03165 | 对动态 benchmark 做理论分析：在数据收集和模型拟合交替进行的设定下，证明性能起初会提升，但可能只经过三轮就停滞 | 奠基（理论与局限） |
| Benchmark Health Index: A Systematic Framework for Benchmarking the Benchmarks of LLMs | Longyuan Zhu, Hairan Hua, Linlin Miao, Wei Wang, Bing Zhao | 2026-02-12 | https://arxiv.org/abs/2602.11674 | 从区分度、抗饱和、影响力三个维度审计 benchmark 的健康状况，可用来判断一个 benchmark 何时需要演化 | 背景 |
| Recent Advances in Large Langauge Model Benchmarks against Data Contamination: From Static to Dynamic Evaluation（标题中 Langauge 为原文拼写；EMNLP 2025 版本标题为 Benchmarking Large Language Models Under Data Contamination: A Survey from Static to Dynamic Evaluation） | Simin Chen 等（11 位） | 2025-02-23 | https://arxiv.org/abs/2502.17521 | 综述从静态到动态的 benchmark 方法，并提出评价动态 benchmark 的设计原则 | 综述 |
| Toward Generalizable Evaluation in the LLM Era: A Survey Beyond Benchmarks | Yixin Cao 等（25 位） | 2025-04-26 | https://arxiv.org/abs/2504.18838 | 综述 LLM 评测的转变，其中一节讨论动态 benchmark（按时效刷新、按数据变化生成） | 综述 |

---

## 7. 博客与技术文章

| 文章 | 作者 | 日期 | 链接 | 一句话 | 类型 |
|---|---|---|---|---|---|
| Rethinking Evaluation for Agents That Never Stop Learning | Jarrod Barnes | 2026-01-13 初稿，页面标注更新于 2026-09-08 | https://jbarnes850.github.io/2026/01/13/rethinking-evaluation/ | 提出“在线评测”循环：用生产轨迹生成新任务，由 teacher 在能力边界附近采样，verifier 随捷径暴露而加固，同时保留固定的 anchor 集保证可比；在 ShoppingBench 上做了小规模试点 | T2 + T3 + T4（概念设计） |
| To Solve the Benchmark Crisis, Evals Must Think | Harsh Sikka（署名含 Fig AI Team） | 2025-10-26 | https://www.fig.inc/blog/to-solve-the-benchmark-crisis-evals-must-think/ | 主张评测本身应成为智能系统：程序化生成、动态难度、对抗式发现弱点，以及从生产数据持续更新的 “living benchmarks” | 观点文章 |
| Recursive Self-Improvement Depends on Scaling Evals | Michael Siu | 2026-09-15 | https://michaelsiu.me/blog/evals-and-rsi | 讨论递归自我改进中评测作为“选择机制”的作用；设想一个持续构建和修订 benchmark 的 eval agent，并指出模型难以判断哪些任务值得评测 | 观点文章 |
| Dynamic Evals: Evaluations That Adapt Over Time（GitHub 仓库 javcamposz/evals_RSI 中的文档） | 仓库所有者 javcamposz（文档未署名个人作者） | 仓库创建于 2026-07-05，最近推送 2026-10-17（UTC） | https://github.com/javcamposz/evals_RSI/blob/main/docs/02-dynamic-evals.md | 梳理动态评测的路线：live benchmark、人工对抗收集、自动生成或自演化 benchmark、演化 rubric、无监督环境设计、共同演化的评估者，并列出设计模式和开放问题 | 综述性技术文档 |
| WebArena-Infinity: Generating Browser Environments with Verifiable Tasks at Scale | Shuyan Zhou | 2026-03 | https://webarena.dev/webarena-infinity/ | 自动生成浏览器环境和可验证任务；其中的 hardening（加固）步骤会查看 agent 之前的执行结果和日志，判断当前能力前沿，再持续生成更难的任务。**这是博客文章，没有找到 arXiv 论文** | T2 + T5 |
| General Agent: A Self-Evolving, Synthetic Agent Environment | 署名 Mika（Prime Intellect 博客） | 2026-05-18 | https://www.primeintellect.ai/blog/general-agent | synthesizer 和 solver 两个 agent 博弈：synthesizer 按难度层级逐步升级任务，每一层都用 solver 的通过率区间来筛选 | A（训练环境）为主 |
| Programmable Evolution for Agent Benchmarks: Keeping Evals Alive as the World Changes | AI 生成的摘要，基于 ProEvolve 论文 | 2026-03-10 | https://www.agent-engineering.ch/articles/programmable-evolving-agent-benchmarks/ | ProEvolve 的二手解读。**页面自己标明是 AI 生成的摘要**，引用时建议直接用原论文 arXiv 2603.05910 | T6（二手） |
| SEPA-Eval: Self-Evolving Physical AI Evaluation（GitHub 项目 Alchedata/sia-physicalAI-eval） | 项目方 Alchedata（README 未列个人作者） | 仓库创建于 2026-05-18（UTC） | https://github.com/Alchedata/sia-physicalAI-eval | 面向机器人 VLA 的自演化评测：记录 rollout 失败并聚类，把失败场景改写成更难的变体，经 critic 集成验证后加入 benchmark | T2（工程项目） |

---

## 8. 相邻方向（单独列出，避免和“演化的评测”混在一起）

### 8.1 A：用于训练的自演化环境 / 数据

| 论文 | 作者 | 日期 | 链接 | 一句话 |
|---|---|---|---|---|
| EvoCUA: Evolving Computer Use Agents via Learning from Scalable Synthetic Experience | Taofeng Xue 等（16 位） | 2026-01-22 | https://arxiv.org/abs/2601.15876 | 可验证的合成引擎自动生成带可执行 validator 的任务；迭代学习策略会识别能力边界，用于训练 CUA |
| CUA-Master: Scaling Computer-use Agents through Open-World Recursive Improvements | Xinlei Yu 等（18 位） | 2026-11-02 | https://arxiv.org/abs/2611.03126 | 双层递归改进：外层根据模型不断变化的弱点指导后续数据构造，合成多样、可验证的任务 |
| Autonomous Continual Learning for Environment Adaptation of Computer-Use Agents（ACuRL） | Tianci Xue, Zeyi Liao, Tianneng Shi, Zilu Wang, Kai Zhang, Dawn Song, Yu Su, Huan Sun | 2026-02-10 | https://arxiv.org/abs/2602.10356 | 课程任务生成器结合探索经验和上一轮反馈，合成适合 agent 当前能力的新任务；配套自动评估器 CUAJudge |
| Recursive Synthesis for Long-Horizon Terminal Tasks（RST） | Zhongzhi Li 等（14 位） | 2026-08-05 | https://arxiv.org/abs/2608.05466 | 从已验证的种子任务出发，扩展参考解，并同步调整 verifier 和任务说明，递归多轮；难度随轮次明显上升。**方法和 CUA-SEE 的“任务与 verifier 共同演化”很像，但用途是训练数据** |
| Seed-Evolve-X: Synthesizing Diverse Agentic Tasks through Multi-Strategy Evolution | Shiyu Liu 等（10 位） | 2026-11-28 | https://arxiv.org/abs/2611.38911 | 根据多样性反馈演化任务生成策略，并用对比产物的 rubric 验证结果，用于训练 |
| WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning | Zehan Qi 等（14 位） | 2024-11-04 | https://arxiv.org/abs/2411.02337 | 自演化课程从失败尝试中生成新任务，用于训练 web agent |
| OS-Genesis: Automating GUI Agent Trajectory Construction via Reverse Task Synthesis | Qiushi Sun 等（15 位） | 2024-12-27 | https://arxiv.org/abs/2412.19723 | 先让 agent 探索交互，再反向推导出任务，用于训练数据合成 |
| ANCHOR: Branch-Point Data Generation for GUI Agents | Jinbiao Wei, Yilun Zhao, Kangqi Ni, Arman Cohan | 2026-02-06 | https://arxiv.org/abs/2602.07153 | 从种子示范的分支点出发提出新的任务变体，由 verifier 检查任务是否完成 |
| Safe and Scalable Web Agent Learning via Recreated Websites（VeriEnv） | Hyungjoo Chae, Jungsoo Park, Alan Ritter | 2026-03-11 | https://arxiv.org/abs/2603.10505 | 把真实网站克隆成可执行、可验证的合成环境，agent 在其中自己生成任务 |
| EE-MCP: Self-Evolving MCP-GUI Agents via Automated Environment Generation and Experience Learning | Tiantian He 等（7 位） | 2026-04-10 | https://arxiv.org/abs/2604.09815 | 自动生成并验证环境，根据能力差距合成任务，再做质量过滤后训练 |
| GSAR: Goal-State-Anchor Rewards for Mobile GUI Agents with Self-Evolving Data Synthesis | Long Zhang 等（10 位） | 2026-08-24 | https://arxiv.org/abs/2608.22847 | 自演化数据合成为移动 GUI agent 生成多样任务和目标状态，并据此构造奖励 |
| Synthesizing Agentic Data for Web Agents with Progressive Difficulty Enhancement Mechanisms | Shrey Pandit 等（7 位） | 2025-10-15 | https://arxiv.org/abs/2510.13913 | 逐步提高任务复杂度，直到前沿 web agent 失败为止，用于构造训练数据 |
| Environment Duels: A Microcosm of LLM Co-Evolution | Shibo Jin, Zhiqiu Xu, Yiling Zou, Shangyu Gong, Mayur Naik | 2026-10-21 | https://arxiv.org/abs/2610.30116 | 每个模型既写环境又解题，比较模型作为“出题者”和“解题者”的能力 |

### 8.2 B：评测“会自我演化的 agent”（被测对象在演化，不是评测在演化）

| 论文 | 作者 | 日期 | 链接 | 一句话 |
|---|---|---|---|---|
| SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment | Sihang Jiang 等（12 位） | 2026-04-10 | https://arxiv.org/abs/2604.08988 | 用连续任务流评测自演化 agent 的演化收益和稳定性。CUA-SEE 引用它来说明静态范式的局限 |
| SEAGym: An Evaluation Environment for Self-Evolving LLM Agents | Congjie Zheng, Chuanyi Xue, Bin Liang, Jun Yang, Changshui Zhang | 2026-06-16 | https://arxiv.org/abs/2606.17546 | 从训练、验证、测试、回放、成本等多个视角评测 agent harness 的更新。CUA-SEE 同样引用了它 |
| EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams | Wei Chen 等（12 位） | 2026-11-25 | https://arxiv.org/abs/2611.34400 | 在长程、相互依赖的任务流中评测自演化 agent |

### 8.3 C：verifier 可靠性审计（和 verifier 演化相关的背景）

| 论文 | 作者 | 日期 | 链接 | 一句话 |
|---|---|---|---|---|
| How Benchmarks Mis-Score Computer-Use Agents | Zihan Dong, Zhiyuan Ma, Zekun Wang, Yunqing Li, Zirou Liu, Ruixuan Deng, Qishi Zhan, Rui Qian | 2026-07-30 | https://arxiv.org/abs/2607.28367 | 审计 5 个 benchmark 中 150 条被判失败的轨迹，发现 15.3% 的 FAIL 判定是错的 |
| Interactive Reward Agent: GUI Task Evaluation via Environment-State Verification | Chenrui Shi 等（8 位） | 2026-07-28 | https://arxiv.org/abs/2607.25904 | 先提出完成条件，再调用工具检查执行后的环境状态，用于判断 GUI 任务是否完成 |
| AgentHorizon: Evaluating Agentic Judges for Long-Horizon Computer-Use Tasks | Xing Han Lù 等（10 位） | 2026-10-08 | https://arxiv.org/abs/2610.11050 | 1,373 个 CUA 任务，用来评测自动 judge 能否区分成功轨迹和“完成了相似但不符要求的请求”的轨迹 |

---

## 9. 给初学者的阅读顺序（建议）

1. **先理解问题**：Dynabench（为什么要动态评测）→ A Theory of Dynamic Benchmarks（动态评测的局限）。
2. **看早期自动演化**：Benchmark Self-Evolving → AutoEvoEval → ArenaBencher。
3. **看 agent 方向的演化**：TRACE → EvoProbe → TURTLE → AutoSciBench。
4. **看 CUA 的任务与 verifier 自动生成**：CUA-Gym → OpenComputer → AgentSynth → Screen2Bench。
5. **回到锚点**：CUA-SEE，对照它的表 1，看它比 TRACE、CUA-Gym、OpenComputer 多做了什么。
6. **看概念讨论**：Jarrod Barnes 的在线评测笔记，以及 evals_RSI 的 Dynamic Evals 文档。

---

## 10. 资源清单（便于导入 GitHub 仓库）

字段：标题 ｜ 作者 ｜ 日期 ｜ 规范链接 ｜ 一句话 ｜ 类型

| # | 标题 | 作者 | 日期 | 规范链接 | 一句话 | 类型 |
|---|---|---|---|---|---|---|
| 0 | Self-Evolving Evaluation Environments for Computer-Use Agents | Wenhao Wang 等 | 2026-11-23 | https://arxiv.org/abs/2611.30962 | 闭环演化 CUA 的任务与可执行 verifier | 锚点：T2+T3+T4 |
| 1 | Towards Self-Evolving Benchmarks（TRACE） | Dadi Guo 等 | 2025-10-01 | https://arxiv.org/abs/2510.00415 | 通过测试时探索把种子题演化成更难的题，并附可复现轨迹 | T1+T2 |
| 2 | EvoProbe | Qianhong Guo 等 | 2026-10-14 | https://arxiv.org/abs/2610.19433 | 诊断反馈驱动的闭环 benchmark 演化 | T2+T3 |
| 3 | Evolving Self-tuning Benchmarks for Long-Horizon Tool Use（TURTLE） | Hyunji Alex Nam 等 | 2026-10-19 | https://arxiv.org/abs/2610.27307 | proposer/solver/反馈三方演化工具使用测试集 | T2 |
| 4 | AutoSciBench | Dongki Kim 等 | 2026-10-04 | https://arxiv.org/abs/2610.05140 | 科学 agent benchmark 自动生成并迭代修订 | T2 |
| 5 | AgenticEval | Yixu Wang 等 | 2025-09-30 | https://arxiv.org/abs/2509.26100 | 自评演化的安全评测 | T2 |
| 6 | Benchmark Self-Evolving | Siyuan Wang 等 | 2024-02-18 | https://arxiv.org/abs/2402.11443 | 多智能体改写原题生成演化样本 | T1 |
| 7 | AutoEvoEval | JiaRu Wu, Mingwei Liu | 2025-06-30 | https://arxiv.org/abs/2506.23735 | 22 种原子操作演化封闭式评测数据 | T1 |
| 8 | ArenaBencher | Qin Liu 等 | 2025-10-09 | https://arxiv.org/abs/2510.08569 | 多模型反馈驱动的自动 benchmark 演化 | T1/T2 |
| 9 | BenchEvolver | Yangzhen Wu 等 | 2026-05-31 | https://arxiv.org/abs/2606.01286 | 以解法为中心演化出更难的编程题 | T1 |
| 10 | A Matter of TASTE | Tomer Keren 等 | 2026-05-27 | https://arxiv.org/abs/2605.28556 | 从工具序列演化生成高覆盖、高难度 agent 任务 | T1 |
| 11 | KBE-DME | Junzhe Zhang 等 | 2025-10-24 | https://arxiv.org/abs/2510.21182 | 知识增强的多模态 benchmark 演化 | T1 |
| 12 | From Static Benchmarks to Dynamic Protocol | Seungdong Yoa 等 | 2026-02-27 | https://arxiv.org/abs/2602.23729 | teacher/orchestrator/student 动态出题并升级难度 | T1/T3 |
| 13 | One Battle After Another（EvolIF） | Qi Jia 等 | 2025-11-05 | https://arxiv.org/abs/2511.03508 | 多轮指令遵循的演化式评测 | T1/T3 |
| 14 | Code2Math | Dadi Guo 等 | 2026-03-03 | https://arxiv.org/abs/2603.03202 | 代码 agent 探索并演化数学题 | T1 |
| 15 | AutoBencher | Xiang Lisa Li 等 | 2024-07-11 | https://arxiv.org/abs/2407.08351 | 按声明目标优化自动构建 benchmark | T1 |
| 16 | DyVal | Kaijie Zhu 等 | 2023-09-29 | https://arxiv.org/abs/2309.17167 | 基于图动态生成难度可控的推理题 | T1 |
| 17 | Dynamic Evaluation by Meta Probing Agents | Kaijie Zhu 等 | 2024-02-21 | https://arxiv.org/abs/2402.14865 | 探测 agent 改写题目做动态评测 | T1 |
| 18 | ProbeAgent | Yue Huang 等 | 2026-11-19 | https://arxiv.org/abs/2611.26897 | 构造保留失败原因的新任务来验证失败模式 | T3 |
| 19 | DR-Arena | Yiwen Gao 等 | 2026-01-15 | https://arxiv.org/abs/2601.10504 | 自适应升级任务复杂度直到能力边界显现 | T3 |
| 20 | LivingArena | Xingyu Chen 等 | 2026-06-19 | https://arxiv.org/abs/2607.24780 | 模型互相出题探测弱点 | T3 |
| 21 | SEAM | Shiyu Zhang 等 | 2026-11-25 | https://arxiv.org/abs/2611.34598 | 自演化、自适应探测 MLLM 幻觉 | T3+T2 |
| 22 | SecProbe | Xiaonan Luo 等 | 2026-09-27 | https://arxiv.org/abs/2609.33763 | IRT 自适应选题加按需合成漏洞任务 | T3 |
| 23 | JudgeAgent | Zhichao Shi 等 | 2025-09-02 | https://arxiv.org/abs/2509.02097 | 难度自适应的多轮面试式评测 | T3 |
| 24 | Agent-Testing Agent | Sameer Komoravolu, Khalil Mrini | 2025-08-24 | https://arxiv.org/abs/2508.17393 | 元 agent 自适应调整测试难度逼近失败边界 | T3 |
| 25 | X-RAY | Tianxi Gao 等 | 2026-03-05 | https://arxiv.org/abs/2603.05290 | 校准的形式化探测题描绘推理能力 | T3 |
| 26 | ComponentBench | Tianchen Guan 等 | 2026-08-18 | https://arxiv.org/abs/2608.18307 | 组件级诊断 CUA 失败 | T3（静态） |
| 27 | Fluid Language Model Benchmarking | Valentin Hofmann 等 | 2025-09-14 | https://arxiv.org/abs/2509.11106 | IRT 自适应选题 | T3（选题） |
| 28 | Adaptive Testing for LLM Evaluation（ATLAS） | Peiyu Li 等 | 2025-10-26 | https://arxiv.org/abs/2511.04689 | IRT 自适应测试减少题量 | T3（选题） |
| 29 | Lost in Benchmarks?（PSN-IRT） | Hongli Zhou 等 | 2025-05-21 | https://arxiv.org/abs/2505.15055 | 用 IRT 分析 benchmark 测量质量 | 背景 |
| 30 | OpenComputer | Jinbiao Wei 等 | 2026-05-19 | https://arxiv.org/abs/2605.19769 | 可验证软件世界，含自我演化的验证层 | T5+T4 |
| 31 | DeepFact | Yukun Huang 等 | 2026-03-06 | https://arxiv.org/abs/2603.05912 | 可审计、可修订的事实性 benchmark | T4 |
| 32 | Who Grades the Grader? | Xing Zhang 等 | 2026-07-14 | https://arxiv.org/abs/2607.12790 | 评分指标与技能共同演化 | T4 |
| 33 | GrowLoop | Yihang Lin 等 | 2026-05-26 | https://arxiv.org/abs/2605.28882 | rubric 与案例共同演化的对话评测 | T4 |
| 34 | The Red Queen Gödel Machine | Alex Iacob 等 | 2026-06-24 | https://arxiv.org/abs/2606.26294 | agent 与评估者共同演化 | T4/A |
| 35 | DUET | Fengyu Gao 等 | 2026-10-02 | https://arxiv.org/abs/2610.04087 | solver 与 grader 共同演化 | T4/A |
| 36 | CUA-Gym | Bowen Wang 等 | 2026-05-25 | https://arxiv.org/abs/2605.25624 | 同时生成任务、状态、奖励函数 | T5/A |
| 37 | AgentSynth | Jingxu Xie 等 | 2025-06-17 | https://arxiv.org/abs/2506.14205 | 组合子任务生成难度可控的 CUA 任务 | T5 |
| 38 | FinCUABuild | Jingpu Yang 等 | 2026-09-07 | https://arxiv.org/abs/2609.07603 | 评测 agent 自动构造金融 CUA 任务的能力 | T5 |
| 39 | Screen2Bench | Yash Maheshwari 等 | 2026-11-29 | https://arxiv.org/abs/2611.39246 | 从录屏生成带可执行 verifier 的 CUA benchmark | T5+T8 |
| 40 | WildAWM | Zhaoyang Wang 等 | 2026-10-19 | https://arxiv.org/abs/2610.26828 | 合成 CUA 环境与任务并设执行质量关卡 | T5/A |
| 41 | SCALECUA | Bowen Lv 等 | 2026-07-13 | https://arxiv.org/abs/2607.11185 | 多智能体反馈生成可验证 RL 任务 | T5/A |
| 42 | WebForge | Peng Yuan 等 | 2026-04-13 | https://arxiv.org/abs/2604.10988 | 自动生成网页环境和多维难度任务 | T5 |
| 43 | MCPEval | Zhiwei Liu 等 | 2025-07-17 | https://arxiv.org/abs/2507.12806 | 从 MCP 工具自动生成并验证评测任务 | T5 |
| 44 | BenchMint | Zining Huang 等 | 2026-11-22 | https://arxiv.org/abs/2611.29367 | 同时构造任务和评分标准 | T5 |
| 45 | ProEvolve | Guangrui Li 等 | 2026-03-06 | https://arxiv.org/abs/2603.05910 | 可编程的环境演化 benchmark | T6 |
| 46 | EvoCodeBench（NeurIPS 2024 版） | Jia Li 等 | 2024-10-30 | https://arxiv.org/abs/2410.22821 | 定期更新的代码生成 benchmark | T7 |
| 47 | EvoCodeBench（早期版） | Jia Li 等 | 2024-03-31 | https://arxiv.org/abs/2404.00599 | 从最新仓库自动更新 | T7 |
| 48 | LiveBench | Colin White 等 | 2024-06-27 | https://arxiv.org/abs/2406.19314 | 每月更新题目 | T7 |
| 49 | LiveCodeBench | Naman Jain 等 | 2024-03-12 | https://arxiv.org/abs/2403.07974 | 持续收集新竞赛题 | T7 |
| 50 | MMBench-Live | Yuanzhi Liu 等 | 2026-07-02 | https://arxiv.org/abs/2607.01813 | 自动持续演化的多模态 benchmark | T7/T1 |
| 51 | Claw-Eval-Live | Chenxin Li 等 | 2026-04-30 | https://arxiv.org/abs/2604.28139 | 按公开需求信号刷新的工作流 agent benchmark | T7 |
| 52 | SessionFarmer | Ao Lu 等 | 2026-11-02 | https://arxiv.org/abs/2611.02440 | 从编码会话生成 SWE 任务 | T8 |
| 53 | Trace2Eval | Ji Shi 等 | 2026-11-04 | https://arxiv.org/abs/2611.06506 | 从真实轨迹构造可更新的编码 agent 评测 | T8 |
| 54 | TraceDance | Dehai Min 等 | 2026-09-27 | https://arxiv.org/abs/2609.33295 | 从部署轨迹构造行为 benchmark | T8 |
| 55 | RealClawBench | Zongwei Lv 等 | 2026-06-02 | https://arxiv.org/abs/2606.03889 | 从真实会话构造 live benchmark | T8 |
| 56 | Dynabench | Douwe Kiela 等 | 2021-04-07 | https://arxiv.org/abs/2104.14337 | 人机共同参与的动态 benchmark 平台 | 奠基 |
| 57 | A Theory of Dynamic Benchmarks | Ali Shirali 等 | 2022-10-06 | https://arxiv.org/abs/2210.03165 | 动态 benchmark 可能停滞的理论分析 | 奠基 |
| 58 | Benchmark Health Index | Longyuan Zhu 等 | 2026-02-12 | https://arxiv.org/abs/2602.11674 | 审计 benchmark 健康状况 | 背景 |
| 59 | From Static to Dynamic Evaluation（综述） | Simin Chen 等 | 2025-02-23 | https://arxiv.org/abs/2502.17521 | 数据污染视角下的动态评测综述 | 综述 |
| 60 | Toward Generalizable Evaluation in the LLM Era | Yixin Cao 等 | 2025-04-26 | https://arxiv.org/abs/2504.18838 | LLM 评测综述，含动态 benchmark 一节 | 综述 |
| 61 | Rethinking Evaluation for Agents That Never Stop Learning | Jarrod Barnes | 2026-01-13 | https://jbarnes850.github.io/2026/01/13/rethinking-evaluation/ | 在线评测循环的概念设计 | 博客 T2+T3+T4 |
| 62 | To Solve the Benchmark Crisis, Evals Must Think | Harsh Sikka | 2025-10-26 | https://www.fig.inc/blog/to-solve-the-benchmark-crisis-evals-must-think/ | 主张评测成为智能系统 | 博客 |
| 63 | Recursive Self-Improvement Depends on Scaling Evals | Michael Siu | 2026-09-15 | https://michaelsiu.me/blog/evals-and-rsi | 评测作为自我改进的选择机制 | 博客 |
| 64 | Dynamic Evals: Evaluations That Adapt Over Time | javcamposz（仓库） | 2026 | https://github.com/javcamposz/evals_RSI/blob/main/docs/02-dynamic-evals.md | 动态评测路线梳理 | 技术文档 |
| 65 | WebArena-Infinity | Shuyan Zhou | 2026-03 | https://webarena.dev/webarena-infinity/ | 自动生成环境，并基于轨迹 hardening 任务 | 博客 T2+T5 |
| 66 | General Agent | Mika（Prime Intellect） | 2026-05-18 | https://www.primeintellect.ai/blog/general-agent | synthesizer/solver 博弈生成分难度层级任务 | 博客 A |
| 67 | SEPA-Eval | Alchedata | 2026-05 | https://github.com/Alchedata/sia-physicalAI-eval | 机器人 VLA 的自演化评测流水线 | 工程项目 T2 |

（相邻方向 A/B/C 的条目见第 8 节，没有重复列入此表。）

---

## 11. 核实方式与局限

- **核实方式**：所有 arXiv 论文都通过 arXiv API 拉取了元数据（标题、作者、首次提交日期），并对照了摘要；部分论文另外打开了 arXiv 摘要页、HTML 版或会议页面。博客和 GitHub 文档都已打开阅读。作者名按来源页面原样列出，作者较多时写作“某某 等（N 位）”。
- **引用追踪**：Semantic Scholar 接口返回 429（请求过多），没能用上。改用 OpenAlex 查了 TRACE 的被引文献，找到 Code2Math 等；OpenAlex 显示 CUA-SEE 暂无被引记录。另外用 arXiv 关键词检索补充了一批候选。
- **没有逐篇精读全文**：各篇的“一句话”和异同主要依据摘要，部分参考了引言或方法章节。文中的数字都来自论文摘要或正文，没有独立复核。
- **可能遗漏**：自动演化评测这个方向 2026 年论文很多，这份清单不保证穷尽。尤其是非英文文献、未挂 arXiv 的会议论文，以及没有进入检索结果的博客。
- **名称说明**：TRACE 在 arXiv 和 ICLR 上的标题不同，上文都已注明。EvoCodeBench 有两个 arXiv 版本，CUA-SEE 引用的是 2410.22821。
- **二手材料**：agent-engineering.ch 那篇是 AI 生成的摘要，只作为线索列出，建议引用原论文。
