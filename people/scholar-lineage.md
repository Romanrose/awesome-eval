# 评测领域的思想谱系：几条主干，而不是一棵树

人工智能、大语言模型和语言智能体的评测，并不是从一位宗师或一所实验室单线传下来的。它更像几条原本分开的研究传统，在「如何从一次观测推出关于能力、比较或可否部署的判断」这一点上相遇。信息检索贡献了共享测试集和标准指标；心理测量和表征测量理论贡献了构念、效度和把能力写成潜变量的模型；自然语言处理贡献了自动生成指标和多任务排行榜；统计上的成对比较，则给开放式偏好和竞技场评分提供了数学形式；软件工程与智能体评测，又把问题从「答对一道题」推到「在真实环境里把事情做完」。今天的大模型评测，是这些主干交错后的局面，而不是一棵已经完成的家谱。

本文是一份思想与研究群体的地图：谁提出了哪类问题，谁在论文里延伸或反驳了谁，哪些实验室和课程现在扎堆讨论同一组问题。合著、同校或共同引用，只说明思想上的邻近，不等于师生关系。文中不写入未能由教师主页、简历、学位论文或机构简介直接说明的师承。单位均以所引文献或课程页当时的署名为准，不代表现在的职位。

**范围。** 这里所说的「领域」，是本地评测知识库已经当作脊梁的那一条：[信息检索的 Cranfield / TREC 测试集传统](../foundations/synthesis.md)；以 BLEU 为代表的自动生成指标及其效度批评；从 GLUE、MMLU 到 HELM 的多任务与考试式基准；对排行榜文化的批评；心理测量与测量科学进入人工智能评测；从成对比较到竞技场与模型裁判；以及以 SWE-bench 为代表的智能体与工作流评测。文中也会写入检索能够支撑的实验室、课程和公司实践，但不假装穷尽。中文及其他语种的文献，在本次检索里明显薄于英文文献，这一点在后文如实写下，而不用名单去填满。

## 几条主干

### 信息检索：共享测试集如何变成一种制度

后来语言模型排行榜所继承的，首先不是某一种神经网络，而是一套实验制度：一份大家共用的文档与问题集合、一套事先约定的相关性判定，以及精确率、召回率这类可以重复计算的指标。Cyril Cleverdon 在 1960 年代的 Cranfield 试验里，用受控的文档集和问题，去比较不同标引语言对检索效果的影响；他后来在 [1967 年的论文](https://doi.org/10.1108/eb050097)里报告了这些试验，又在 [1991 年的回顾](https://doi.org/10.1145/122860.122861)里把这套实验室方法说得更清楚：先把运行环境里的杂音尽量隔开，再单独观察标引装置如何改变召回与精确。

美国国家标准与技术研究院主办的 Text REtrieval Conference（TREC），把实验室规模的测试集，做成了可逐年复用的公共基础设施。Ellen M. Voorhees 与 Donna K. Harman 主编的文集 *[TREC: Experiment and Evaluation in Information Retrieval](https://mitpress.mit.edu/9780262220736/trec/)*（MIT Press，2005）整理了前十二年的测试集、汇集（pooling）和评测惯例。Mark Sanderson 的长篇综述 [Test Collection Based Evaluation of Information Retrieval Systems](https://doi.org/10.1561/1500000009)（2010）则把这套方法及其限度写进了教材式的叙述：共享集合加一个指标，并不自动等于有效的测量。Christopher D. Manning、Prabhakar Raghavan 与 Hinrich Schütze 的 *[Introduction to Information Retrieval](https://doi.org/10.1017/cbo9780511809071)*（2008）第 8 章，后来成为许多自然语言处理课程里讲解精确率、召回率、MAP 和显著性检验的标准入口。

在语言系统这一侧，更早的反省来自剑桥。J. R. Galliers 与 K. Spärck Jones 的技术报告 *[Evaluating natural language processing systems](https://doi.org/10.48456/tr-291)*（1993；1996 年又有 Springer 增订本）已经指出：泛泛的「系统评测」很难，必须先把任务和场景说清楚。这条线提醒后来的人：测试集是一种制度设计，不是自然界里现成的尺子。

### 心理测量与测量科学：分数怎样才算测量

另一条主干几乎完全不从检索或翻译出发，而从「一个数字究竟有没有测量意义」出发。S. S. Stevens 的 [On the Theory of Scales of Measurement](https://doi.org/10.1126/science.103.2684.677)（1946）区分了称名、顺序、区间和比率四种尺度：排行名次大体只是顺序，温差才是区间，「强两倍」则需要比率尺度。能力不能像两根棍子那样接在一起，所以它最多只能希望成为区间尺度，而且还要另外的结构来支撑。

支撑比较的早期模型，是 L. L. Thurstone 的 [比较判断律](https://doi.org/10.1037/h0070288)（1927），以及 Ralph Allan Bradley 与 Milton E. Terry 的 [成对比较方法](https://doi.org/10.2307/2334029)（1952）。R. Duncan Luce 与 John W. Tukey 的 [同时联合测量](https://doi.org/10.1016/0022-2496%2864%2990015-x)（1964），以及 David H. Krantz、R. Duncan Luce、Patrick Suppes 与 Amos Tversky 1971 年的 *Foundations of Measurement*（Academic Press；为 [AIMS 第 3 章](https://sangttruong.github.io/aims/)所引用），则讨论在什么公理下，两个因子的可加结构可以支撑区间尺度。Georg Rasch 1960 年的 *Probabilistic Models for Some Intelligence and Attainment Tests*（Danish Institute for Educational Research；同样为 AIMS 第 3 章所引用）把「答对概率只取决于能力与难度之差」写成后来所称的 Rasch 模型。这条线里还有一个平行的效度传统：Lee J. Cronbach 与 Paul E. Meehl 的 [构念效度](https://doi.org/10.1037/h0040957)（1955），以及 Samuel Messick 把效度看成对分数含义之推断的 [1995 年综述](https://doi.org/10.1037/0003-066x.50.9.741)。

这些工具进入语言和模型评测，不是突然发生的。Pedro Rodriguez、Joe Barrow、Alexander Hoyle、John P. Lalor、Robin Jia 与 Jordan Boyd-Graber 的 [Evaluation Examples are not Equally Informative](https://doi.org/10.18653/v1/2021.acl-long.346)（2021）已经用题目难度和主体能力的潜变量，去分析自然语言处理排行榜的可靠性，并建议用题目诊断去发现标注错误和过拟合。Felipe Maia Polo、Lucas Weber、Leshem Choshen 等人的 [tinyBenchmarks](https://arxiv.org/abs/2402.14992)（2024）则讨论如何用更少的题目做模型比较——[AIMS 第 3、6 章](https://sangttruong.github.io/aims/)引用了这项工作。

把测量科学写成人工智能评测教材，是更近的一步。Sang T. Truong 与 Sanmi Koyejo 的 *[AI Measurement Science](https://sangttruong.github.io/aims/)*（AIMS，前言日期 2026 年 9 月 7 日）把评测明确写成对潜在属性的推断，而不是「收齐数据集、算出指标」就结束的手续。第 3 章把 Rasch、Bradley–Terry 和表征测量放在同一条线上，并指出：对可以重复测试的模型，这些可加性假定有可能被直接检验。同一作者方向的后续工作，还包括从题目作答模式里寻找基准缺陷的 [Fantastic Bugs and Where to Find Them in AI Benchmarks](https://doi.org/10.52202/085713-2118)（Truong、Tu、Hardy 等，2025）。斯坦福 [CS321M](https://web.stanford.edu/class/cs321m/)（2026 年春季，课程页与教学大纲列出的教师包括 Sanmi Koyejo、Sang Truong 及课程组）以 AIMS 为教材；[AACL/IJCNLP 2026 的测量科学教程](https://doi.org/10.18653/2026.aacl-tutorials.3)由 Sang Truong、Serena Wang、Rodolfo Corona 与 Sanmi Koyejo 讲授，论文署名单位分别为斯坦福大学、不列颠哥伦比亚大学和哈佛大学。卡内基梅隆大学 [11-801](https://841.io/courses/11-801/2026F/)（Fernando Diaz）和约翰霍普金斯大学 [PH.140.850](https://yiqunchen.github.io/ph140850_2026/)（Yiqun T. Chen）是同一测量问题的另外两门专门课程，但 11-801 的教材笔记在整理知识库时并未公开。

### 自动指标、多任务基准和对排行榜的批评

机器翻译把「生成质量能否用一个自动分数代表」变成了可以规模化的工程问题。Kishore Papineni、Salim Roukos、Todd Ward 与 Wei-Jing Zhu 在 IBM 沃森研究中心提出的 [BLEU](https://doi.org/10.3115/1073083.1073135)（ACL，2002 年 7 月）用 n-gram 重叠给出可复现的翻译质量数字，此后很长时间里，它几乎成了这类思维的原型。批评来得并不晚。Chris Callison-Burch、Miles Osborne 与 Philipp Koehn 的 [Re-evaluating the Role of Bleu in Machine Translation Research](https://aclanthology.org/E06-1032/)（2006）表明，BLEU 提高既不是翻译质量提高的必要条件，也不是充分条件，尤其不宜用来比较策略迥异的系统。Ehud Reiter（阿伯丁大学）的 [A Structured Review of the Validity of BLEU](https://doi.org/10.1162/coli_a_00322)（2018）把问题从「是否与某些人工分数相关」推进到「是否测量了人们声称的那个构念」：证据支持把 BLEU 用于机器翻译的诊断，但不支持把它随意用于翻译之外、单篇文本，或当作科学假说检验的依据。

2018 年前后，多任务理解基准把「一块排行榜上的综合分数」写成了默认的进步叙事。Alex Wang、Amanpreet Singh、Julian Michael、Felix Hill、Omer Levy 与 Samuel R. Bowman 的 [GLUE](https://doi.org/10.18653/v1/w18-5446)（完整文本见 [ICLR 2019 / arXiv:1804.07461](https://arxiv.org/abs/1804.07461)）把多项已有的自然语言理解任务标准化；论文署名单位为纽约大学、华盛顿大学和 DeepMind。Dan Hendrycks、Collin Burns、Steven Basart、Andy Zou、Mantas Mazeika、Dawn Song 与 Jacob Steinhardt 的 [MMLU](https://arxiv.org/abs/2009.03300)（ICLR 2021）把评测扩到 57 个学科的考试题，作者当时分属加州大学伯克利分校、哥伦比亚大学、芝加哥大学和伊利诺伊大学厄巴纳-香槟分校。考试式基准随后被移植到中文：Yuzhen Huang、Yuzhuo Bai、Zhihao Zhu 等人的 [C-Eval](https://doi.org/10.52202/075280-2749)（2023）署名为上海交通大学、清华大学、爱丁堡大学和香港科技大学；Haonan Li、Yixuan Zhang、Fajri Koto 等人的 [CMMLU](https://doi.org/10.18653/v1/2024.findings-acl.671)（2024）署名为 MBZUAI、LibrAI、上海交通大学、微软亚洲研究院和墨尔本大学，并在文中把自身定位为对 Hendrycks 等人工作的中文补全。

对「单一冻结集、单一排名」的批评，几乎与这波基准同时出现。Kawin Ethayarajh 与 Dan Jurafsky（斯坦福大学）的 [Utility is in the Eye of the User](https://doi.org/10.18653/v1/2020.emnlp-main.393)（2020）指出，排行榜优化的是狭窄的性能概念，而不是用户效用。Samuel R. Bowman 与 George E. Dahl（纽约大学；Google Research, Brain Team）的 [What Will it Take to Fix Benchmarking in Natural Language Understanding?](https://doi.org/10.18653/v1/2021.naacl-main.385)（2021）认为，问题在于构念效度和数据质量，把榜做大并不会自动修好评测；Bowman 也是 GLUE 的作者之一，这篇批评是同一人对自己参与过的制度的反省，而不是局外人的空论。Inioluwa Deborah Raji、Emily M. Bender、Amandalynne Paullada、Emily Denton 与 Alex Hanna 的 [AI and the Everything in the Whole Wide World Benchmark](https://arxiv.org/abs/2111.15366)（2021）进一步主张：所谓「通用人工智能」基准是一种范畴错误，一块排行榜不能代替所有用途和所有伤害。Elizabeth Clark、Tal August、Sofia Serrano 等人（华盛顿大学保罗·艾伦计算机学院与 Allen Institute for Artificial Intelligence）的 [All That's 'Human' Is Not Gold](https://doi.org/10.18653/v1/2021.acl-long.565)（2021）则拆掉另一个常见假设：众包的人工评测，并不因为是人做的，就自动成为金标准。

建设性的回应也不只一种。Percy Liang、Rishi Bommasani、Tony Lee 等人（斯坦福大学 CRFM / HAI）的 [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110)（TMLR，2023）主张把语言模型当作系统来评：多个场景、多个指标、标准化条件，并维持一个持续更新的公共基准。Oscar Sainz、Jon Ander Campos、Iker García-Ferrero 等人（巴斯克大学 HiTZ Center - Ixa；Cohere）的 [NLP Evaluation in trouble](https://doi.org/10.18653/v1/2023.findings-emnlp.722)（2023）把训练数据污染写成必须按基准测量的问题。Colin White、Samuel Dooley、Manley Roberts 等人的 [LiveBench](https://arxiv.org/abs/2406.19314)（ICLR 2025）用频繁更新去抢在泄漏前面。Shivalika Singh、Yiyang Nan、Alex Wang 等人的 [The Leaderboard Illusion](https://doi.org/10.52202/085713-2620)（2025）则把火力对准公开榜单的制度条件：私下测试、数据访问和选择性披露，可以让一份公共排名看起来比它实际更确定；作者单位包括 Cohere Labs、Cohere、普林斯顿大学、斯坦福大学、滑铁卢大学、麻省理工学院、Allen Institute for Artificial Intelligence 和华盛顿大学，Sanmi Koyejo 和 Noah A. Smith 也在作者之列。更早一些，Avrim Blum 与 Moritz Hardt 的 [The Ladder](https://proceedings.mlr.press/v37/blum15.html)（ICML，2015）已经从竞赛的自适应过拟合出发，讨论怎样维护一份还算可靠的排行榜——AIMS 第 10 章把它放进了「评测成为优化目标之后」的制度讨论里。

### 偏好、成对比较和模型裁判

开放式生成往往没有唯一正确答案。这时，人们回过头去用成对比较，而不是再用一道题上的准确率。AIMS 第 3 章把 Bradley–Terry 写成与 Rasch 同一套数学的另一种读法：第二个因子不再是题目难度，而是另一个对手的强度。Chatbot Arena 一类的人类对战，以及后来的 Elo 式评分，走的就是这条比较路线。需要记住的限度是：强度差可以对应获胜概率，但不能说评分「强两倍」——这正是 Stevens 所说的区间与比率之别。Arpad Elo 关于棋手等级分的专著（AIMS 第 3 章作为 Elo 方法的来源引用；本次未能为原书核对到稳定且可公开访问的出版记录，故不在此编造书目链接）提供了后来竞技场常用的评分直觉，但它本身不是一篇大模型论文。

把这套方法做成大模型评测的实用组合，是 Lianmin Zheng、Wei-Lin Chiang、Ying Sheng 等人的 [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://doi.org/10.52202/075280-2020)（NeurIPS，2023）。论文署名单位包括加州大学伯克利分校、加州大学圣迭戈分校、卡内基梅隆大学、斯坦福大学和 MBZUAI；伯克利一侧的作者包括 Joseph E. Gonzalez 与 Ion Stoica。它同时记录了位置、冗长和自我抬高一类裁判偏差。Wei-Lin Chiang、Lianmin Zheng、Ying Sheng 等人后来又把平台本身写成 [Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference](https://arxiv.org/abs/2403.04132)（2024）。Peiyi Wang、Lei Li、Liang Chen 等人的 [Large Language Models are not Fair Evaluators](https://doi.org/10.18653/v1/2024.acl-long.511)（2024）是对这条路线的直接质疑：系统性偏差可以推翻排名；作者单位为北京大学、香港大学和腾讯云智能。Shreya Shankar、J. D. Zamfirescu-Pereira、Björn Hartmann 等人的 [Who Validates the Validators?](https://doi.org/10.1145/3654777.3676450)（2024）则把问题转回到协议本身：用模型辅助评测时，谁来校准这些裁判，使之与人类偏好对齐。

### 智能体与可执行工作流

当评测对象从「答一道题的模型」变成「带工具、环境和工作流的智能体」，观测本身也变了。Mark Chen 等人（OpenAI）的 [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374)（2021）用可执行的单元测试来判断代码生成是否正确，使「对错」不必完全依赖人工或文字重合。Carlos E. Jimenez、John Yang、Alexander Wettig、Shunyu Yao、Kexin Pei、Ofir Press 与 Karthik Narasimhan 的 [SWE-bench](https://arxiv.org/abs/2310.06770)（ICLR，2024）把这一想法推到真实的 GitHub issue 和仓库测试上；论文署名单位为普林斯顿大学、Princeton Language and Intelligence 和芝加哥大学。它随后衍生出 Verified、Pro、Live 等变体，也引出对任务本身是否破损的审计——这些审计往往出现在实验室或公司的实践文章里，而不是单一篇经典论文里。

课程和工程写作把「协议里还有脚手架（harness）」说得更清楚。斯坦福 [CS329Z](https://cs329z.stanford.edu/)（Diyi Yang、Michael Ryan、John Yang 等）把 Terminal-Bench、评测基本问题和模型裁判写成专门几次课；加州大学伯克利分校 [Agentic AI](https://rdi.berkeley.edu/agentic-ai/f25)（Dawn Song 等，2025 年秋季）有独立的智能体评测讲义；麻省理工学院 [6.S978](https://ai-eng.oasys-lab.org/)（课程页所列讲师为 Omar Khattab）把「Evaluating AI Systems」放进人工智能工程课，而不是单独开成测量课。需要分清的是：这些材料讨论的是模型与环境一起工作的结果，成绩单上的一句话，不等于环境状态真的改变了。公司实验室的实践文章（例如 Anthropic、OpenAI 的工程博文）属于这一簇的公开讨论，它们不是同行评议论文的替代，却说明智能体评测有很大一块发生在论文之外。

## 主干如何汇合

### 效度和制度在同一场评测里相遇

今天若只记住一个排行榜名字，很容易误以为领域只有一条线。更准确的读法是：同一场当代评测，常常同时动用好几条主干。

效度和构念来自心理测量，也来自 Reiter、Bowman 与 Dahl、Ethayarajh 与 Jurafsky、Raji 等人对「这个分数到底在测什么」的追问；AIMS 第 1 章把它们收成教材语言。信度和题目诊断来自测验理论：不是每道题都同样能提供信息，坏题、污染和协议漏洞会使平均分看起来很稳，却测错对象；Rodriguez 等人、tinyBenchmarks、Fantastic Bugs、Sainz 等人，以及 LiveBench，分别从建模、抽样、搜题和更新频率上回应这件事。裁判问题把人工评测、自动指标和模型裁判放在同一张协议表里：Clark 等人提醒人们不要把众包当作金标准，Zheng 等人给出一种可用的模型裁判与竞技场组合，Wang 等人与 Shankar 等人又把裁判偏差和「谁来验证裁判」写回必须处理的协议条款。排行榜作为制度，上承 Cranfield / TREC 的共享测试集，中经 GLUE 与 MMLU 的单一排名，下接 Blum 与 Hardt、HELM、Arena 和 *The Leaderboard Illusion*：方便比较的数字，不必等于已经完成的测量；一旦分数变成优化目标，它就可能不再测到原来声称的东西。智能体评测则把「题目」扩成环境和轨迹，使 IR 式的结果检查、代码的可执行测试，与测量科学里的效度和协议重新拧在一起。

实验室和课程也按这些汇合点成簇，而不是按一个总教席成簇。斯坦福同时出现了 CRFM 的 HELM、AIMS / CS321M 的测量科学、CS224N 与 CS336 里的评测单元，以及 CS329Z 的智能体评测；伯克利同时出现在 MMLU、Arena / Sky 实验室传统，以及智能体评测课里；纽约大学和华盛顿大学出现在 GLUE 及其后的批评里；普林斯顿出现在 SWE-bench 里；Cohere Labs 出现在对竞技场制度的审计里。这是邻近和合著形成的工作簇，不是已经核实的师徒谱。

### 人物与群体简表

下表只列入能在论文署名、课程页或官方书目中核对到单位或角色的条目。单位是文献当时的署名，不是对当前任职的保证。没有可靠出处的人名不列入。

| 人物或群体 | 核对本的署名或出处 | 在谱系中的位置 |
| --- | --- | --- |
| Cyril Cleverdon | [Cranfield 试验论文](https://doi.org/10.1108/eb050097)（1967）及 [1991 年回顾](https://doi.org/10.1145/122860.122861) | 提出用受控测试集比较标引语言，是共享测试集传统的早期源头 |
| Ellen M. Voorhees、Donna K. Harman | *[TREC](https://mitpress.mit.edu/9780262220736/trec/)* 主编（2005）；TREC 由 NIST 主办 | 把实验室测试集写成可复用的公共评测基础设施 |
| Mark Sanderson | [2010 年综述](https://doi.org/10.1561/1500000009) | 系统整理测试集评测方法及其限度 |
| Christopher D. Manning、Prabhakar Raghavan、Hinrich Schütze | [IR 教材](https://doi.org/10.1017/cbo9780511809071)（2008）；Manning 亦为 [HELM](https://arxiv.org/abs/2211.09110) 作者，该文以斯坦福 CRFM / HAI 署名 | 把测试集指标写进后来 NLP 课程的标准入口 |
| J. R. Galliers、K. Spärck Jones | 剑桥技术报告 [UCAM-CL-TR-291](https://doi.org/10.48456/tr-291)（1993） | 早期指出语言系统评测必须先澄清任务与场景 |
| L. L. Thurstone；Ralph Allan Bradley、Milton E. Terry | [1927](https://doi.org/10.1037/h0070288)；[1952](https://doi.org/10.2307/2334029) | 成对比较与偏好模型的数学来源 |
| S. S. Stevens；R. Duncan Luce、John W. Tukey；Georg Rasch | [Stevens 1946](https://doi.org/10.1126/science.103.2684.677)；[Luce 与 Tukey 1964](https://doi.org/10.1016/0022-2496%2864%2990015-x)；Rasch 1960 年专著（AIMS 第 3 章引用） | 尺度理论、联合测量与 Rasch 模型 |
| Lee J. Cronbach、Paul E. Meehl；Samuel Messick | [1955](https://doi.org/10.1037/h0040957)；[1995](https://doi.org/10.1037/0003-066x.50.9.741) | 构念效度：分数是推断，不是标签本身 |
| Kishore Papineni、Salim Roukos、Todd Ward、Wei-Jing Zhu | IBM 沃森研究中心，[BLEU](https://doi.org/10.3115/1073083.1073135)（2002） | 自动生成指标的原型工作 |
| Chris Callison-Burch、Miles Osborne、Philipp Koehn | [EACL 2006](https://aclanthology.org/E06-1032/) | 早期从经验上限制 BLEU 的适用场合 |
| Ehud Reiter | 阿伯丁大学，[2018 年综述](https://doi.org/10.1162/coli_a_00322) | 把指标问题改写成构念效度问题 |
| Samuel R. Bowman 及 GLUE 合作者 | 纽约大学、华盛顿大学、DeepMind，[GLUE](https://arxiv.org/abs/1804.07461)；Bowman 与 George E. Dahl（Google Research, Brain Team）又合写 [2021 年批评](https://doi.org/10.18653/v1/2021.naacl-main.385) | 多任务排行榜的塑造者，也是其制度反省的作者 |
| Dan Hendrycks、Dawn Song、Jacob Steinhardt 等 | 伯克利等校，[MMLU](https://arxiv.org/abs/2009.03300) | 考试式、多学科基准的代表性工作 |
| Percy Liang、Rishi Bommasani、Tony Lee 及斯坦福 CRFM | [HELM](https://arxiv.org/abs/2211.09110)（TMLR，2023） | 用多场景、多指标和标准化条件回应单一榜单 |
| Kawin Ethayarajh、Dan Jurafsky | 斯坦福大学，[2020](https://doi.org/10.18653/v1/2020.emnlp-main.393) | 批评排行榜忽略用户效用 |
| Inioluwa Deborah Raji、Emily M. Bender 等 | [2021](https://arxiv.org/abs/2111.15366) | 反对把「通用」基准当成范畴上成立的目标 |
| Elizabeth Clark、Noah A. Smith 等 | 华盛顿大学与 Ai2，[2021](https://doi.org/10.18653/v1/2021.acl-long.565) | 指出人工评测并不自动等于金标准 |
| Pedro Rodriguez、John P. Lalor、Jordan Boyd-Graber 等 | [2021](https://doi.org/10.18653/v1/2021.acl-long.346) | 把题目反应理论用于改造 NLP 排行榜 |
| Sang T. Truong、Sanmi Koyejo | 斯坦福大学，[AIMS](https://sangttruong.github.io/aims/)、[CS321M](https://web.stanford.edu/class/cs321m/)、[AACL 教程](https://doi.org/10.18653/2026.aacl-tutorials.3)；Koyejo 亦为 [Leaderboard Illusion](https://doi.org/10.52202/085713-2620) 作者 | 把测量科学写成当代人工智能评测的教材与课程 |
| Lianmin Zheng、Wei-Lin Chiang、Joseph E. Gonzalez、Ion Stoica 等 | 伯克利等校，[MT-Bench 与 Arena](https://doi.org/10.52202/075280-2020) | 模型裁判与人类对战竞技场的实用组合 |
| Peiyi Wang、Zhifang Sui 等 | 北京大学、香港大学、腾讯云智能，[2024](https://doi.org/10.18653/v1/2024.acl-long.511) | 证明模型裁判的系统性偏差可以推翻排名 |
| Oscar Sainz、Eneko Agirre 等 | 巴斯克大学 HiTZ / Ixa 与 Cohere，[2023](https://doi.org/10.18653/v1/2023.findings-emnlp.722) | 把污染变成必须按基准测量的问题 |
| Shivalika Singh、Sara Hooker、Marzieh Fadaee 等 | Cohere Labs 等，[Leaderboard Illusion](https://doi.org/10.52202/085713-2620)（2025） | 审计公开榜单的制度条件 |
| Carlos E. Jimenez、John Yang、Karthik Narasimhan 等 | 普林斯顿大学与 Princeton Language and Intelligence 等，[SWE-bench](https://arxiv.org/abs/2310.06770) | 用真实 issue 和可执行测试评测编程智能体 |
| Yuzhen Huang、Yuzhuo Bai、Maosong Sun、Junxian He 等；Haonan Li、Timothy Baldwin 等 | [C-Eval](https://doi.org/10.52202/075280-2749)；[CMMLU](https://doi.org/10.18653/v1/2024.findings-acl.671) | 把考试式基准扩展到中文情境 |
| Fernando Diaz；Yiqun T. Chen；Omar Khattab；Dawn Song | [CMU 11-801](https://841.io/courses/11-801/2026F/)；[JHU PH.140.850](https://yiqunchen.github.io/ph140850_2026/)；[MIT 6.S978](https://ai-eng.oasys-lab.org/)；[伯克利 Agentic AI](https://rdi.berkeley.edu/agentic-ai/f25) | 专门课程或评测单元的公开讲授者（以课程页为准） |

### 思想关联示意

下图只画出文献或课程能够直接支撑的思想关联：引用、延伸、批评或同一套数学的再解释。它不是师生树。

```mermaid
flowchart TB
  IR[Cranfield / TREC 测试集制度]
  Psych[尺度、效度与 Rasch / 成对比较]
  BLEU[BLEU 自动指标]
  Glue[GLUE / MMLU 考试式基准]
  Crit[对榜单与人工评测的批评]
  Helm[HELM 多场景测量]
  Arena[Arena 与模型裁判]
  Agent[可执行测试与 SWE-bench]
  Aims[AIMS / 测量科学课程]
  Live[污染、LiveBench 与榜单审计]

  IR --> Glue
  IR --> Helm
  BLEU --> Crit
  Glue --> Crit
  Psych --> Aims
  Psych --> Arena
  Crit --> Helm
  Crit --> Aims
  Crit --> Live
  Arena --> Live
  BLEU --> Agent
  Glue --> Agent
  Aims --> Live
```

## 限度与读法

### 这张图没有覆盖什么

第一，这不是一份已经核实的师生谱系。除了个别论文在作者贡献声明里写明「本项目的指导角色」之外，本文没有根据同校、合著或口头传说去推断谁是谁的学生。若要做人物层面的师承，需要教师主页、简历或学位论文等一手材料，那是另一项工作。

第二，非英语世界的评测研究，在本次检索里覆盖很薄。上面写入的中文考试式基准（C-Eval、CMMLU）和北京大学等单位对模型裁判偏差的工作，只是能够核对到的几簇，远远不是中文、日文或其他语区评测研究的全图。阿拉伯语、韩语等基准在 AIMS 的参考文献里出现过，但本文没有把它们展开成独立谱系。

第三，公司实验室内部的评测、门控和数据，大量并未写成可核对的论文。OpenAI、Anthropic 等机构的公开博文说明评测在产品里承担选型、安全和发版功能，但内部协议、未发表的基准和人员组织，不能从公开文献里画出来。

第四，还有一些常被提到、本地核心论文集却没有作为「十五篇」收入的工作，例如 Dynabench、The Benchmark Lottery、G-Eval、HumanEval 之后的许多代码基准、GAIA、WebArena、AgentBench，以及垂直领域（医疗、法律、金融、科研）里的专门评测。它们属于相邻分支，不是这份地图已经画完的主干。心理测量内部更早的学派史（各大学测验理论传统、教育考试机构的内部技术报告）同样只在进入人工智能评测所必需的节点上被点到。

第五，没有 OpenAlex 一类的完整引文图接口时，向前和向后的扩展主要依靠本地知识库已核对的核心文献、Crossref 记录，以及从 Bowman 与 Dahl、AIMS 等枢纽文献中能够直接读到的引用。遗漏是预期中的，缺席不等于不重要。

### 一条较慢的入门路径

下面 8 份材料都和本地知识库里已有的文件对得上，建议按这个顺序读，先建立「几条主干」的直觉，再回看上面的人物表。

1. 先读本地的[中文汇总](../foundations/汇总.md)和[综合整理第 2 节](../foundations/synthesis.md)，看历史脊梁，不要从记榜单开始。
2. 再读 [BLEU 原文](https://doi.org/10.3115/1073083.1073135)，体会「一个自动分数如何被当成生成质量」。
3. 接着读 [Reiter 2018](https://doi.org/10.1162/coli_a_00322)，看效度追问怎样把指标问题改写。
4. 然后对照 [GLUE](https://arxiv.org/abs/1804.07461) 和 [MMLU](https://arxiv.org/abs/2009.03300)，看多任务、考试式冻结基准怎样成为默认制度。
5. 再读 2020–2021 年的四篇批评，尤其是 [Bowman 与 Dahl](https://doi.org/10.18653/v1/2021.naacl-main.385) 和 [Ethayarajh 与 Jurafsky](https://doi.org/10.18653/v1/2020.emnlp-main.393)。
6. 用 AIMS 第 1 章和第 3 章（见 [aimslab 的公开 HTML](https://sangttruong.github.io/aims/)）把构念、尺度和 Rasch / Bradley–Terry 连到前面读过的基准。
7. 读 [Zheng 等人关于模型裁判与 Arena 的论文](https://doi.org/10.52202/075280-2020)，必要时对照 [Wang 等人 2024 年对裁判公平性的批评](https://doi.org/10.18653/v1/2024.acl-long.511)。
8. 最后在 [SWE-bench](https://arxiv.org/abs/2310.06770) 和 [The Leaderboard Illusion](https://doi.org/10.52202/085713-2620) 里，看智能体评测和榜单制度把前面那些张力推到了哪里。

读的时候不妨记住一句已经在知识地图里写过的话：分数是观测，判断是推断；评测的难度，有时在指标，有时在激励，有时在要测量的对象还没有被说清楚。
