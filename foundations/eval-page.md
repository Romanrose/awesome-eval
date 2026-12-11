# 评测如何成为一门问题：知识库综合整理

这份整理写于 2026 年 11 月 16 日（上海时间，UTC+8），只依据本知识库里已经核对过的材料，不另补来源。它要回答的不是「还有哪些链接」，而是：这些论文、教材、课程、实验室文章和 X 记录，怎样串成对评测这件事的一条理解。分类索引仍见 [README.md](README.md)，完整题录见 [corpus.md](corpus.md)。同日补入的垂直领域材料，见第 5 节：按模型、智能体与 harness 三层，以及医疗、法律、金融、科研和软件工程里已经能够核对到的工作。同日下午又补入了 2026 年秋季的课程与公开讲义，见第 6 节。

文中会区分三类材料：同行评议或教材中的学术文献；实验室与公司的实践文章；以及 X 上的公开讨论。后者包括从李翔毅（[@xdotli](https://x.com/xdotli)）、李修宇（[@sheriyuo](https://x.com/sheriyuo)）时间线里补进的公开语境。

## 目录

- [1. 开篇：这套材料里的「评测」在说什么](#1-开篇这套材料里的评测在说什么)
- [2. 评测与基准的一条历史脊梁](#2-评测与基准的一条历史脊梁)
- [3. 今天，评测对语言模型和智能体做什么](#3-今天评测对语言模型和智能体做什么)
- [4. 贯穿主线，以及尚未谈拢的分歧](#4-贯穿主线以及尚未谈拢的分歧)
- [5. 垂直领域：分别评模型、智能体和 Harness](#5-垂直领域分别评模型智能体和-harness)
- [6. 课程地图：各门课实际覆盖什么](#6-课程地图各门课实际覆盖什么)
- [7. 这 15 篇论文怎么读](#7-这-15-篇论文怎么读)
- [8. 教材：本地有什么，只有书目的是什么](#8-教材本地有什么只有书目的是什么)
- [9. 实践层：实验室文章，以及 X 上的两条轨迹](#9-实践层实验室文章以及-x-上的两条轨迹)
- [10. 这套知识库缺什么，读时要记住什么](#10-这套知识库缺什么读时要记住什么)
- [目录：核心论文（15 篇）](#目录核心论文15-篇)
- [目录：垂直领域文献](#目录垂直领域文献)
- [目录：课程与教材](#目录课程与教材)
- [目录：实验室与公司博客](#目录实验室与公司博客)
- [目录：另行收集的公开帖](#目录另行收集的公开帖)

## 1. 开篇：这套材料里的「评测」在说什么

在这套知识库里，评测（evaluation / eval）首先不是排行榜上的一个数字，而是一次推理：从某次观测——准确率、胜率、单元测试通过率、人工投票——出发，人们想得出关于能力、比较或可否部署的判断。Truong 与 Koyejo 的教材 *AI Measurement Science*（AIMS，2026）把这一点说得很干脆：评测是对系统潜在属性的推断，而不是「收齐一个数据集、算出一个指标」就结束的手续。AACL/IJCNLP 2026 的测量科学教程同样提醒：模型在某项测试上得到一个分数，只描述了特定协议下的表现；要说它「会推理」、比另一个模型更好、或适合某个产品场景，还需要额外证据。更多观测如果打在错误的目标上，并不能补上缺失的有效性。

由此可以看到一条很长、但方向相当清楚的历史。共享测试集和自动指标，让评测能够规模化，也让「单一冻结基准上的单一排名」成为默认的进步叙事——从信息检索的 Cranfield / TREC 传统，到机器翻译的 BLEU，再到 GLUE 和 MMLU。随后，指标是否测量了它声称的构念、人工评测是否真是金标准、训练数据是否污染了测试集、用模型当裁判是否公平、以及榜单本身会奖励什么，把这条叙事一次次拆开。HELM 尝试用多场景、多指标和标准化条件来做更完整的测量；Chatbot Arena 和 LLM-as-judge 用偏好比较来应对开放式生成；LiveBench 用频繁更新来限制污染；SWE-bench 把智能体放到真实 GitHub issue 和可执行测试上。与此同时，实验室和产品团队把评测写成发版门控、安全门槛和开发工作流。公开榜单在这个阶段常常跟不上产品迭代，harness 与环境会改分数，便宜、容易验证的任务会迅速饱和。

这套材料并不给出一个已经谈拢的结论。它把这些张力并列放在一起：方便排行的指标，不必等于有效的测量；冻结基准便于复现，却容易被刷满或污染；人工、自动和模型裁判各有各的失效方式；「难评」既可能是题目还不够好，也可能——按一些实践观点——是产品本身还没被定义清楚。

## 2. 评测与基准的一条历史脊梁

评测的方法骨架，比大语言模型更早。信息检索把共享测试集、标准指标和显著性检验做成实验惯例：精确率、召回率、MAP、nDCG，仍是后来 NLP 与 LLM 基准的底层语法。本库把这条线指向 Manning、Raghavan 与 Schütze《Introduction to Information Retrieval》第 8 章，以及 Voorhees 与 Harman 主编的 TREC 文集（2005）、Sanderson 关于测试集评测的长篇综述（2010）。后两本是付费文献，作者提供的 IR 教材 HTML 在本次收录时（2026 年 11 月 16 日）也无法打开，库里没有本地全文；能确定的是，后来的榜单文化很大程度上继承了「一份共享集合 + 一个指标」这套制度，而不是从语言模型凭空长出来的。

早期 NLP 则更早意识到：泛泛的「系统评测」很难，必须把任务和场景说清楚。Galliers 与 Spärck Jones 1993 年的剑桥技术报告（[官方链接](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-291.html)，正文另有官方 PostScript）讨论测试集与核对集、任务与设定，并认为评测策略还远不够成熟。1996 年的 Springer 专著以此为底本，但该书本身是付费的，本库不以盗版替代。

自动指标让生成评测第一次可以大规模进行。Papineni 等人 2002 年的 BLEU（[官方链接](https://doi.org/10.3115/1073083.1073135)）用 n-gram 重叠给出一个可复现的翻译质量数字，此后二十多年里，它几乎成了「生成质量可以用一个数来代表」的思维原型。Reiter 2018 年的综述（[官方链接](https://doi.org/10.1162/coli_a_00322)）把问题从「它是否与某些人工分数相关」推进到「它是否测量了人们声称的那个构念」。更早的经验批评，如 Callison-Burch、Osborne 与 Koehn 2006 年的文章，官方 PDF 存在，但因没有查到 Crossref DOI 或 arXiv 编号，没有进入本库的 15 篇核心论文。

2018–2021 年是多任务、考试式冻结基准的高峰。Wang 等人的 GLUE（ICLR 2019，[官方链接](https://arxiv.org/abs/1804.07461)）把多项已有 NLU 任务标准化，使「综合语言理解」可以通过一块排行榜来声称。Hendrycks 等人的 MMLU（ICLR 2021，[官方链接](https://arxiv.org/abs/2009.03300)）把评测扩到 57 个学科的考试题，后来成为预训练与训练过程中最常用的跟踪基准之一，也成为污染和有效性争论的主要对象。CS224N 2026 年第 11 讲把 SuperGLUE、MMLU、GPQA、Humanity’s Last Exam 放进同一条「基准迅速增殖、保质期变短」的故事里，并指出人类已经不再当然是性能上限。

几乎在同一时期，对基准文化的批评已经写得很清楚。Ethayarajh 与 Jurafsky（2020，[官方链接](https://doi.org/10.18653/v1/2020.emnlp-main.393)）指出，排行榜优化的是狭窄的性能概念，而不是用户效用，单一排名会掩盖部署时真正要紧的权衡。Bowman 与 Dahl（2021，[官方链接](https://doi.org/10.18653/v1/2021.naacl-main.385)）认为，NLU 基准的问题在于构念效度与数据质量，把榜做大并不会自动修好评测。Raji 等人（2021，[官方链接](https://arxiv.org/abs/2111.15366)）更进一步：所谓「通用人工智能」基准是一种范畴错误，一块排行榜不能代替所有用途和所有伤害。Clark 等人（2021，[官方链接](https://doi.org/10.18653/v1/2021.acl-long.565)）则拆掉另一个常见假设——众包的「人工评测」并不因为是人做的，就自动成为金标准。

对这些批评的建设性回应，并不只有一种。Liang 等人的 HELM（TMLR 2023，[官方链接](https://arxiv.org/abs/2211.09110)）主张把语言模型当作系统来评：多个场景、多个指标、标准化条件，并维持一个持续更新的公共基准（Stanford CRFM 于 2022 年 11 月 17 日发布项目说明）。Percy Liang 在 2023 年 1 月 4 日（上海时间）的公开帖里给出当时的规模：34 个模型、42 个场景、7 项指标。Zheng 等人（NeurIPS 2023，[官方链接](https://doi.org/10.52202/075280-2020)）则把 LLM-as-judge、MT-Bench 和 Chatbot Arena 做成开放式偏好评测的实用组合，同时也记录了裁判偏差。LMSYS 在 2023 年 5 月的博客里，把 Arena 写成匿名、随机、众包对战，并用 Elo 评级；Arena 账号后来还专门澄清：榜单来自人类投票，而不是 GPT-4 当裁判。Wang 等人 2024 年的论文（[官方链接](https://doi.org/10.18653/v1/2024.acl-long.511)）是对这条路线的直接质疑：位置等系统性偏差可以推翻排名。

再往后，争论从「指标好不好」扩展到「测试集还算不算新的、榜还能不能信」。Sainz 等人（2023，[官方链接](https://doi.org/10.18653/v1/2023.findings-emnlp.722)）把污染做成必须按基准测量的问题，而不是一句「训练数据里可能有过」。White 等人的 LiveBench（ICLR 2025，[官方链接](https://arxiv.org/abs/2406.19314)）给出一种建设性答复：用频繁更新的基准跑在泄漏前面，而不只是事后检测。Jimenez 等人的 SWE-bench（ICLR 2024，[官方链接](https://arxiv.org/abs/2310.06770)）把智能体评测落到真实 issue 和可执行测试上，随后又衍生出 Verified、Pro、Live 等变体，并引出对任务本身是否破损的审计。Singh 等人的 *The Leaderboard Illusion*（NeurIPS 2025，[官方链接](https://doi.org/10.52202/085713-2620)）则把火力对准公开榜单的制度条件：私下测试、数据访问和选择性披露，可以让一份公共排名看起来比它实际更确定。

当前这一轮转向，并不只是「再做一个更难的冻结集」。课程和公开讨论里反复出现的，是活的、按第一性原理出题、更难被刷满的评测：动态更新以对抗污染，专家级或尚未公布的研究任务以对抗饱和，以及对 harness、温度和评测设定本身的标准化。这不是一条已经走完的路，而是这套语料停下来的地方。

## 3. 今天，评测对语言模型和智能体做什么

评测在这些材料里至少承担五类工作，而且经常同时发生，彼此会打架。

第一是能力测量。MMLU、HELM 的场景、SWE-bench、LiveBench，以及 OpenAI 站点上列出的 SimpleQA、BrowseComp、HealthBench，都被用来声称模型或智能体「能做什么」。第二是偏好与质量测量。Arena 的人类投票、MT-Bench 一类的 LLM-as-judge，以及奖励模型评测，被用来填补开放式生成没有唯一正确答案的空缺。第三是训练和选型信号。偏好数据、单元测试和 grader 会被用来训练或挑选模型，因此污染与 Goodhart 效应会直接进入开发循环——Sainz、Bowman 与 Dahl、AIMS 第 10–11 章，以及 OpenAI 在 2026 年 7 月对 SWE-Bench Pro 的审计（本库仅有官方 URL，页面未能保存），都落在这条线上。第四是安全与部署控制。OpenAI 的 Preparedness Framework、DeepMind 的 Frontier Safety Framework（以「早期预警评测」监测是否接近 Critical Capability Levels），以及 Anthropic 的行为评测与 Bloom，都把评测写成门控，而不只是宣传数字。第五是产品与过程控制。轨迹、会话线程、离线与在线评测、以及「机票到底有没有订上」这类结果检查，是智能体开发者决定能否发版的依据；Anthropic 的工程文章、LangSmith 的实践帖，以及伯克利的智能体评测课，写的都是这件事。

在智能体这里，评测对象已经不再是「一个模型 + 一道题」。Anthropic 2026 年 1 月 9 日的 *Demystifying evals for AI agents*（[官方链接](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)）把词汇拆得很清楚：任务（task）、多次尝试（trial）、grader、完整记录（transcript / trace / trajectory）、环境最终状态（outcome），以及两套不同的 harness——跑评测的基础设施，和让模型成为智能体的脚手架。文章强调：评价「一个智能体」，评的是 harness 与模型一起工作的结果；一份成绩单上写着「航班已预订」，不等于数据库里真的有订单。LangChain 2026 年 10 月的常见问题文章把它写成工作流：先从真实轨迹里挑一种行为、做小数据集、跑基线；发版前用离线评测，上线后用在线评测，并把新失败加回数据集；能用代码检查的就不要只靠模型裁判；对多步智能体，要看完整线程、轨迹和最终状态。

公开排行榜在这个图景里仍然有位置，但已经不再当然是产品迭代的主工具。Hugging Face 在 2025 年 3 月 13 日宣布退休 Open LLM Leaderboard 时写得很直白：模型能力已经转向推理和助手，旧榜正在过时，继续办下去可能鼓励人们在无关方向上刷分。Arena 在 2026 年 6 月仍把自己写成持续涌入真实提示的活榜。与此同时，实践讨论里已经出现另一种判断：公开评测跟不上产品节奏，个人助手尤其难复现，于是只剩下 vibe check。评测工程、影子流量、轨迹评分，正是在这个空隙里被重新提出来的。

## 4. 贯穿主线，以及尚未谈拢的分歧

下面这些对立，都在本库里有名有姓的来源，不能被收成一个假的共识。

**指标有效，还是榜单方便。** BLEU 解决了规模化，Reiter 追问构念效度；Ethayarajh 与 Jurafsky、Bowman 与 Dahl、Raji 等人从不同角度指出，单一排名既不能代表用户效用，也不能代表「通用能力」。HELM 用多指标反对单分数，AIMS 和 AACL 教程则把「平均分是否真的建立了那个被命名的能力」写成测量问题：基准之间的共识，不必等于它们的标签所声称的构念。CS224N 把 Goodhart 定律写进课纲：当一个指标变成优化目标，它往往就不再是好指标。

**冻结基准，还是活的、可版本化的评测。** 冻结集便于公平对比和复现，这是 GLUE、MMLU 能够成为共同语言的原因。污染和饱和则把反面说得很清楚。LiveBench、Arena 的持续提示、Berkeley 课上的静态/动态二分（课上举出 Dynabench、LiveCodeBench 等例子），都在寻找更新机制。Hugging Face 退休旧榜、转向 Community Evals，也是同一压力下的制度选择。李翔毅的公开讨论把基准直接说成「冻结环境」；这是实践观察，不是本库核心论文的定理。

**人工、自动，还是 LLM-as-judge。** 自动指标便宜、可复现，但在开放式长文本上很容易失效——CMU 课用 ROUGE 的例子说明，字面重叠可以和语义对不上。人工评测长期被当作最终标准，Clark 等人以及 CS224N、Berkeley 的课都指出：贵、慢、主观、难以跨研究比较，而且存在流畅度陷阱和评分者偏差。LLM-as-judge 降低了成本，Zheng 等人报告了与人类的高一致性，同时也记录了偏见；Wang 等人证明不公平可以改变排序；课上还列出自我偏好、冗长偏好，以及「更擅长 vibe check、更弱于精细标准」的经验判断。实践建议相当一致地落在流程上，而不是「从此可以完全信任模型裁判」：写清量规、用面板或多次评判、并用人工校准。这不是已经解决，只是失效模式被写得更具体了。

**污染、刷榜，与「难评」到底是谁的问题。** Sainz 等人要求按基准测量污染；LiveBench 尝试走在泄漏前面；*The Leaderboard Illusion* 讨论私下测试和选择性披露。AACL 教程的 C5、C6 把问题再放宽一层：刷分不必等于作弊或泄题，它也可以来自跟着激励走——为评测任务优化、迎合特定用户、选择性地公布结果。私有、未污染的测试集能堵住一些口子，却不能自动解决适应、信息不对称和偏好异质；Scale 的 SEAL Leaderboards 把「数据集保持私有、防止被训练进去」写成卖点，本库把它当作对比案例，而不是独立的学术结论。另一侧，李翔毅推荐过的 Hamel Husain 文章 *It’s Hard to Eval Is a Product Smell*：如果评测难到无从下手，首先要问的可能是产品定义是否清楚。这是实践主张，和「评测必须按真正的研究工作来出题」并不自动是同一句话。

**便宜的可验证任务会饱和，还是必须做第一性原理、甚至超人类的研究评测。** 这条分歧主要出现在公开讨论，而不是 15 篇核心论文里。李翔毅反复写：快验证的基准会迅速被刷满，便宜的检查会泄漏；他把某些可验证的确定性编程题比作新的 TriviaQA，并介绍与物理学家合作的 FrontierPhysics，任务来自数月真实研究，有的尚未发表——在没有现成答案时，先让模型给出可检验的定量预测，再用实验当 judge。李修宇则从使用者角度写榜单寿命：一个 benchmark 的生命周期可能只有约三个月，后训练基准终会饱和，工业界的 temperature 与 harness 设定并不统一，评测一旦非中心化就一定有噪声。这些是他们的公开判断，应与论文分开读。

**Harness、设定、温度：分数里有多少是模型，有多少是脚手架。** Anthropic 写明「评智能体就是评 harness 加模型」。Sayash Kapoor 在 2024 年 7 月的公开帖里认为，智能体评测还缺少 HELM 和 lm-evaluation-harness 曾带给 LLM 评测的那种标准化；他后来也是 *The Leaderboard Illusion* 的共同作者。公开讨论里，这条线也很常见：Google 的 Harness Engineering 材料、DeepSeek-Harness、NVIDIA 的 SoL-Pi，以及李修宇关于 FrontierCS 2 中 harness 也会影响分数的讨论。EleutherAI 的 lm-evaluation-harness 和 Hugging Face 的 lighteval，是这条工程线上被本库收录的开放工具。

**公开评测滞后于产品迭代。** 李翔毅写过：公开评测跟不上产品，个人助手尤其难复现（harness 不开源、环境不可复制），于是往往只剩下 vibe check。另一些实践讨论，却正好是反方向的补救：把评测当成产品和工作流，做 Eval-driven development，看轨迹而不是只看最终答案，自建小模型时尤其要有自己的评测循环。两种观察可以同时成立——公开榜单不够用，并不等于评测这件事可以放弃。

## 5. 垂直领域：分别评模型、智能体和 Harness

通用基准回答的是「一个模型大体能不能」。垂直领域要回答的是另一件事：在医疗、法律、金融、科研或软件工程里，考试式的专业知识、带工具的工作流，以及把模型跑起来的脚手架，是不是被分开测量了。这套库里现在能核对到的材料说明，这三层经常被收进同一个分数，但它们失败的方式并不一样。下面只写已经检索并核对过题录的工作；没有可靠出处的领域（例如航空）不强行补一条线。预印本会标明是预印本。

先按三层看。**模型评测**测的是领域知识与专业能力，题目往往是选择题或简答，不必让系统去改病历或下单。Jin 等人的 [MedQA](https://doi.org/10.3390/app11146421)（2021）用中美医师执照风格的问题建立医学问答集；Singhal 等人把多份医学问答收成 MultiMedQA，并在 [Nature 2023](https://doi.org/10.1038/s41586-023-06291-2) 里用人工框架检查事实性、推理和潜在伤害，指出自动分数与临床判断之间仍有缺口。后续的 [Med-PaLM 2 论文](https://doi.org/10.1038/s41591-024-03423-7)（Nature Medicine，2025 年 1 月 8 日）把这一考试式路线继续向前推。法律上，Guha、Nyarko、Ho、Ré 等人的 [LegalBench](https://doi.org/10.52202/075280-1915)（NeurIPS 2023）由法律专业人士共同设计 162 项任务，覆盖六类法律推理。金融上，Chen 等人的 [FinQA](https://doi.org/10.18653/v1/2021.emnlp-main.300)（EMNLP 2021）测的是财报数字推理；Xie 等人的 [PIXIU](https://doi.org/10.52202/075280-1454)（NeurIPS 2023）和 [FinBen](https://doi.org/10.52202/079017-3033)（NeurIPS 2024）把金融评测做成更完整的基准与指令数据。科研编码上，Tian、Gao 等人的 [SciCode](https://doi.org/10.52202/079017-0963)（NeurIPS 2024）由科学家出题，80 道主问题拆成 338 道子问题，覆盖数学、物理、化学、生物和材料等方向。Laurent、Janizek 等人的 LAB-Bench（[arXiv:2407.10362](https://arxiv.org/abs/2407.10362)，预印本）则更靠近生物学研究里的实际步骤，而不是课本问答；收录时没有核对到正式会议录，故只按预印本引用。

**智能体评测**测的是工具、工作流和领域里的最终结果。医学里，Jiang、Black、Geng 等人的 [MedAgentBench](https://doi.org/10.1056/AIdbp2500144)（NEJM AI，2025）提供符合 FHIR 的虚拟电子病历环境，包含由医生撰写的 300 项患者任务；官方摘要里，当时最好的模型成功率为 69.67%，且各类任务差异明显。法律里，Li 等人的 [LegalAgentBench](https://doi.org/10.18653/v1/2025.acl-long.116)（ACL 2025）面向中文法律场景，提供 17 个语料库和 37 个工具，除最终成功率外还用中间关键词计算进展率。金融里，Bigeard、Nashold、Krishnan 与 Wu 的 Finance Agent Benchmark（[arXiv:2508.00828](https://arxiv.org/abs/2508.00828)，预印本）用 537 道专家撰写、基于近期 SEC 文件的研究题，并明确实现了一套带 Google Search 和 EDGAR 访问的 agentic harness；官方摘要称，当时最好的模型准确率为 46.8%，平均每题约 3.79 美元。软件工程这条线并不是新的：本库原有的 [SWE-bench](https://arxiv.org/abs/2310.06770)（Jimenez 等人，ICLR 2024）已经把真实 GitHub issue 和可执行测试当成智能体任务。补充的是它的延伸：OpenAI 的 SWE-bench Verified 说明页（[官方 URL](https://openai.com/index/introducing-swe-bench-verified/)，本地抓取仍为 403）是人工校验过的子集；Deng 等人的 SWE-Bench Pro（[arXiv:2509.16941](https://arxiv.org/abs/2509.16941)，预印本）转向更长周期的企业级仓库问题；Zhang 等人的 SWE-bench Live（[arXiv:2505.23419](https://arxiv.org/abs/2505.23419)，预印本）则针对「发布后不再更新、仓库覆盖窄、实例构造依赖人工」这些限制，尝试把基准做活。本库原有的 OpenAI 2026 年 7 月审计，认为 SWE-Bench Pro 中大量任务有问题，应与 Pro 论文分开读。跨领域但仍然针对「工具 + 用户 + 领域规则」的，是 Yao、Shinn、Razavi 与 Narasimhan 的 τ-bench（ICLR 2025，[arXiv:2406.12045](https://arxiv.org/abs/2406.12045)）：用模拟用户、领域 API 和政策规则来评对话式智能体，并用数据库最终状态对照目标状态；官方摘要写到，即使当时的强函数调用智能体在任务上的成功率仍低于 50%，多次尝试的稳定性更低。Barres 等人的 τ²-bench（[arXiv:2506.07982](https://arxiv.org/abs/2506.07982)，预印本）进一步把环境改成双控：用户不再只是被动提供信息，也可以改变共享世界的状态。

科研智能体是当前最接近「超人类、端到端研究」的一条线。Starace 等人的 PaperBench（[arXiv:2504.01848](https://arxiv.org/abs/2504.01848)，预印本；OpenAI 说明页 [paperbench](https://openai.com/index/paperbench/) 同样 403）要求智能体从零复现 20 篇 ICML 2024 Spotlight 与 Oral 论文，并用分层量规评分。You、Ke、Rosenauer、Liu 等人的 FrontierPhysics（[arXiv:2611.06910](https://arxiv.org/abs/2611.06910)，2026 年 11 月 4 日发布的预印本）则把任务做成真正的研究工作：56 道题由 42 位物理学家根据自己的研究撰写，覆盖九个理论、计算与实验方向；智能体需要检索文献、制定计划、做研究与实验，并提交结构化产出和文稿，评分结合确定性验证器和专家量规。官方摘要称，22 个模型的 26 种配置里，没有任何一种配置在 168 次运行中通过超过 46 次；人工审阅轨迹后，作者把主要弱点归为推理不够严和专家直觉不足，而不是物理知识或执行错误。这篇预印本的作者中包括 BenchFlow 的 Xiangyi Li（李翔毅）。它为第 4 节里「按第一性原理出题」的公开讨论提供了可核对的文献，但预印本仍是预印本，不能写成已经定论的会议结果。

**Harness 评测**问的是脚手架、协议和评测基础设施本身。Anthropic 的工程文章已经写过：评价一个智能体，评的是 harness 与模型一起工作的结果。Finance Agent Benchmark 把 agentic harness 直接写进基准设计。Biderman、Schoelkopf、Sutawika 等人的 *Lessons from the Trenches on Reproducible Evaluation of Language Models*（[arXiv:2405.14782](https://arxiv.org/abs/2405.14782)，预印本，基于开发 lm-evaluation-harness 的经验）把问题说得很清楚：模型对评测设置敏感，跨方法比较困难，可复现性和透明度不足。这与本库已有的 Hugging Face 文章一致——Open LLM Leaderboard 上 MMLU 和 DROP 的实现细节就会让数字移动。需要写准确的是另一条证据：Renze 与 Guven 在 [Findings of EMNLP 2024](https://doi.org/10.18653/v1/2024.findings-emnlp.432) 里系统地改变采样温度，发现在他们的解题型选择题设置中，温度从 0.0 到 1.0 的变化没有统计显著影响；不能据此说「温度永远不改分数」，只能说温度不是唯一、甚至不一定是主要的噪声来源。Blackwell、Barry 与 Cohn（[arXiv:2410.03492](https://arxiv.org/abs/2410.03492)，预印本）则提醒：即使把温度设为 0、固定随机种子，也并非所有模型都给出确定答案，因此需要报告重复实验的不确定性。工程基础设施方面，EleutherAI 的 [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) 和 Hugging Face 的 lighteval 已在本库；新补入的是英国 AI Security Institute 与 Meridian Labs 的 [Inspect](https://inspect.aisi.org.uk/)，它把数据集、solver、scorer、工具、智能体和沙箱做成可组合的评测框架，并提供现成评测与可视化工具。

这三层在公开讨论里也很常见。其中 harness 与设定这条线，包括 Google 的 Harness Engineering 材料、DeepSeek-Harness、NVIDIA 的 SoL-Pi，以及李修宇关于后训练基准会饱和、工业界 temperature 与 harness 设定不统一的讨论。李翔毅关于 FrontierPhysics 和「按第一性原理出题」的帖子、李修宇后来关于 harness 也会改分数、榜单寿命大约三个月的帖子，同样是公开语境。现在 FrontierPhysics 已有可核对的预印本，公开帖应与这篇论文对照着读，而不是互相替代。

这些垂直工作并没有取消第 4 节里的分歧，反而把它们写得更具体。考试式医学基准可以迅速给出一个「通过率」，但 MultiMedQA 的人工评估和 HealthBench 的医师量规（Arora 等人，[arXiv:2505.08775](https://arxiv.org/abs/2505.08775)，预印本；说明页 [HealthBench](https://openai.com/index/healthbench/) 仍为 403）表明，开放式、多轮、按情境打分的质量，并不能被选择题自动分数代替。可验证的软件工程测试让智能体评测能看「补丁过不过」，可是 Verified、Pro、Live 和后来的任务审计说明，环境、实例质量和更新机制仍会改写同一块牌子的含义。Finance Agent 把 harness 写进基准，恰恰说明分数里有一部分来自工具与脚手架；公开评测若跟不上这些环境，产品团队就更容易退回 vibe check。垂直领域没有单独变成一套新的共识，它只是让「评的是模型、是智能体，还是把它们跑起来的那层东西」这件事再也无法略过。

## 6. 课程地图：各门课实际覆盖什么

本库收录的是目前能访问到的官方页面或讲义。2026 年 11 月 16 日下午补入了若干 2026 年秋季课程。仍然没有一门官方主页专用于评测的 MIT 课程；今秋 MIT 的两门课把评测做成完整单元，讲义可以下载，录像需要登录。

**斯坦福 CS321M AI Measurement Science（2026 年春季，3 月 30 日至 6 月 10 日）** 仍是最接近「评测作为一门测量科学课」的安排，教材即 AIMS。它今春已经结课：课程主页和大纲公开，课堂录像没有找到公开入口；教材请用 [GitHub Pages 版](https://sangttruong.github.io/aims/)，课程页上的 aimslab.stanford.edu 以及 aims.stanford.edu/textbook/ 当日仍返回 404。课程把当下的困境写成测量危机：基准饱和、方法不一致、难以对能力作出有效声称。三条主线分别是：把评测数据做成预测模型（题目反应理论、Bradley-Terry、潜变量、样本高效测量与 scaling laws）；效度与信度（含 LLM-as-judge 噪声、智能体测量设计）；以及设计、治理与激励（合成与对抗评测、对激励敏感的榜单、政策）。客座内容还包括红队与对抗评测、机制设计如何抑制刷分、分布偏移下的效度。它训练的是「怎样做可辩护的测量」，而不是「又记住一块新榜」。

**CMU 11-801 Quantitative Evaluation of Language Technologies（2026 年秋季，Fernando Diaz）** 是目前正在进行、且最接近 CS321M 的另一门专门课。材料分成测量与实验两部分，并同时覆盖线下基准和线上 A/B：构念与指标性质、效度与信度、数据标注、LLM-as-judge、序列/排序/多轮指标、数据集构建、假设检验，以及关于评测 harness 的客座内容。公开的是[完整课表](https://841.io/courses/11-801/2026F/)；教材写的是 2024 年的 *Notes on Quantitative Evaluation of Language Technologies*，整理时没有找到可打开的公开 PDF，讲义和录像也没有挂在课程页上。

**约翰霍普金斯公卫学院 PH.140.850 Six Ideas in AI Evaluation（2026 年第一学期，Yiqun T. Chen）** 更短，面向生物统计和公共卫生，强调「一个分数对部署意味着什么」。六讲覆盖预测评测、基准、模型生成的标签、分布偏移、实验设计和亚组表现。[课程主页](https://yiqunchen.github.io/ph140850_2026/)和[大纲 PDF](https://yiqunchen.github.io/assets/pdf/ph140850_2026_syllabus.pdf)均可公开访问。

**斯坦福 CS224N / Ling284（2026 年冬季）第 11 讲**，由 Yejin Choi 主讲，是面向 NLP 学生的评测通论。结构按「评什么」和「怎么评」展开：基准的爆发与保质期缩短、好基准的条件与常见陷阱（含标注伪迹）、对抗式与动态基准、无模型/有模型指标与有无参考答案、要不要信任人类、以及 LLM-as-judge / jury。警示部分明确列出 Goodhart 定律、去污染和提示敏感。课表建议阅读 MMLU、HELM 和 AlpacaEval。讲义是评测通论，不是一门独立的测量科学课。

**斯坦福 CS336 Language Modeling from Scratch** 把评测放进从数据、训练到部署前的完整语言模型栈里，课程页面列出的教师中包括 Percy Liang 与 Tatsunori Hashimoto。课表现在写明第 12 讲是 Percy Liang 的 Evaluation（2026 年 5 月 6 日），站点内的讲义查看页可以打开，但公开仓库里的 `lecture_12.pdf` 仍然 404，本库只有课程主页，没有该讲 PDF。不能根据课程名去推测那一讲的具体论点。

**CMU Advanced NLP（LTI 11-711，2026 年春季）第 13 讲**，由 Sean Welleck 讲授，从损失函数评测讲到任务评测：损失衡量的是拟合数据分布，并不直接衡量任务表现。讲义以 MMLU、HumanEval、GSM8k 为例，讨论好基准的广度、难度、作为所需功能的代理是否成立、稳健性、污染和评测成本，并对比词重叠、LLM-as-judge 和人类投票。它把「我能从这道分数里得出什么结论」留作下一问，和 AIMS「分数不是推断」的提醒是同一方向。

**斯坦福 CS329Z Engineering AI Agents（2026 年秋季）** 把评测做成智能体工程里的完整单元，不是一门测量科学课。课表中与评测直接相关的是 10 月 26 日的 Terminal-Bench 客座、11 月 4 日的评测基础与基准设计，以及 11 月 11 日的 LLM-as-judge 与评测基础设施；这三份讲义均可公开下载，作业仓库 [assignment2-harness](https://github.com/cs329z/assignment2-harness) 也公开。录像当时只挂到 10 月 14 日，评测那几讲还没有公开视频。

**MIT 6.S978（2026 年秋季）第 7 讲 Evaluating AI Systems** 和 **6.S950 Agency with AI 第 8–9 讲**，是今秋 MIT 最接近「专门讲评测」的公开单元。前者有可下载的[讲义](https://ai-eng.oasys-lab.org/materials/lecture-07.pdf)，课表上的 Panopto 录像会跳到登录页；后者的[大纲](https://agencyai.mit.edu/syllabus/)公开，主题是模型既当生成器也当裁判，以及把评测写成实验设计，整理时没有核到可以稳定保存的整套讲义包。它们都不是一门只做评测的 MIT 课程。

**伯克利 CS294/194-196 Agentic AI（2025 年秋季）的 Agent Evaluation 讲义**（2025 年 10 月 6 日）专门处理智能体。它区分封闭/开放、可验证/不可验证、静态/动态，并把评测分成特定能力、特定应用和通用应用集。好评测系统被收束到结果有效性（outcome validity）：判断的是文本、代码，还是环境状态的真实改变。安全、医疗（课上引用了 HealthBench）等应用被单独列出。后半是课程项目中的 green agent / white agent 机制，属于该课的组织方式，不必当成领域通说。重新检查时，没有找到 2026 年秋季的新开课页。

另外两门今秋课各有一讲公开讲义，适合当通论补读，不是专门的测量科学课：[滑铁卢 CS 489 第 14 讲](https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/slides/lect14.pdf)讲评测与基准；[KAUST CS 394E](https://sands.kaust.edu.sa/classes/CS394E/F26/files/slides/09-evaluating-llms-and-agents.pdf)有一讲 Evaluating LLMs and Agents。

**AACL/IJCNLP 2026 教程「测量科学与语言模型评测」**（Truong、Wang、Corona、Koyejo）是 CS321M / AIMS 路线的压缩版，围绕六个常见声称展开。前半问：平均基准分数是否稳健地建立了某种能力；能否用更少的评测做可靠比较；翻译之后分数是否仍可比较。后半问：榜首是否适合我的产品；刷分是否主要是作弊或泄题；私有、未污染的测试集是否就解决了刷分。它反复区分抽样误差和规格误差：前者有时可以靠加观测缩小，后者不能。

**斯坦福 CRFM 的 HELM 公告与公共站点** 不是一门课，但是这套「多场景、多指标、标准化、持续维护」思路的项目说明，适合和 HELM 论文、CS224N 与 CS321M 对照着读。

## 7. 这 15 篇论文怎么读

不必按发表年从头抄摘要，按「问题是怎样被提出、又怎样被拆开」来走更顺。

先读 BLEU，建立「自动指标如何成为共同货币」的感觉，紧接着读 Reiter，把有效性从相关性里拆出来。然后再读 GLUE 和 MMLU，看多任务排行榜和考试式基准怎样成为默认的进步叙事。读这四篇时，心里要带着一个问题：这个分数究竟声称测量了什么，这个声称靠什么成立。

接下来不要急着跳到最新榜，先把 2020–2021 年的四篇批评读完。Ethayarajh 与 Jurafsky 问的是效用和权衡，Bowman 与 Dahl 问的是基准设计能否修好，Raji 等人问的是「一块通用榜」这个想法本身，Clark 等人问的是人工评测协议在生成式模型时代是否还站得住。读完这组，再看 HELM，会更清楚它要补的是覆盖面、指标多样性和标准化，而不是简单再堆任务。

然后进入开放式评测和它的反驳：Zheng 等人给出 LLM-as-judge、MT-Bench 与 Arena 这套能跑起来的栈，Wang 等人证明裁判可以不公平。污染与「活基准」作为另一对来读：Sainz 等人提出必须测量污染，LiveBench 尝试用更新来限制它。SWE-bench 是智能体评测的代表，读时要记住它后来的延伸和审计，说明「真实任务 + 可执行测试」仍然可能在任务质量上出问题。最后读 *The Leaderboard Illusion*，把制度条件——谁能测、谁能看到数据、谁选择公布什么——放回对任何公开排名的阅读里。

Jurafsky 与 Martin 第 1.9 节、第 8 章和第 13.6 节，以及 AIMS 第 1、5、10、11 章，适合作为这条路径的伴读：前者提供 LLM 时代的教材综述，后者提供测量理论的语言。课程讲义（尤其是 CS224N 第 11 讲和 CS321M / AACL）可以用来对照：同一条历史，在课堂上是怎样被重新组织的。

## 8. 教材：本地有什么，只有书目的是什么

本库有完整或可用全文的，是三份开放材料。Jurafsky 与 Martin《Speech and Language Processing》第三版 2026 年 8 月 19 日草稿是标准 NLP 教材，并已写入 LLM 时代的评测：优先读第 1.9 节（基准、污染、困惑度、LLM-as-judge、安全），以及第 4.9 节的精确率/召回率/F 值、第 8 章中关于指令微调与偏好对齐模型的评测、第 11 章的检索与问答评测，和第 13.6 节的机器翻译评测。Galliers 与 Spärck Jones 1993 年报告是 1996 年专著的开放前身，读框架部分和方法论收束即可。AIMS（[公开 HTML](https://sangttruong.github.io/aims/)）是目前最接近「评测教科书」的文本，组织前提就是把评测当作推断；本库存有第 1、2、3、5、10、11、13 章及目录，作者首选的 Stanford 教材网址在收录当日返回 404，可用的是 GitHub Pages 版。

只有书目、没有合法全文的，不要写成「已经读过」。Manning 等人的 IR 教材第 8 章是测试集方法的标准入口，但官方 HTML 在 2026 年 11 月 16 日无法访问，本库按原则不收非官方 PDF。Voorhees 与 Harman 的 TREC 文集已绝版且无开放全文；Sanderson 2010 年的长篇综述是付费的 Foundations and Trends 专著；Spärck Jones 与 Galliers 1996 年的 Springer 本同样是付费的。AIMS 还推荐 Borsboom、Lord 与 Novick，以及《教育与心理测验标准》等心理测量伴随文献，这些也没有作为核心教材收入。

## 9. 实践层：实验室文章，以及 X 上的两条轨迹

实验室和工具团队的文章，适合用来看评测在真实开发里怎样跑，不能当作同行评议结果的替代。OpenAI 的若干重要博文（SimpleQA、BrowseComp、HealthBench、Preparedness Framework 更新，以及 2026 年 7 月那篇认为 SWE-Bench Pro 中大量任务有问题、并撤回早先采用建议的审计）在收录时对本地抓取返回 403，本库只保留官方 URL，不假装读过页面正文。Ai2 的 olmo-eval 同样是 403，只有链接。

已经保存全文的实践文章，大致分成四组。Anthropic 写的是智能体评测的工程语言、自动行为评测（Bloom）、对齐审计智能体，以及用宪法原则作为监督与评测信号的 Constitutional AI。Hugging Face 写的是 Open LLM Leaderboard 的实现细节有多容易让数字移动（MMLU、DROP），模型当标注者的可能，以及 2025 年 3 月退休该榜的理由；Fourrier 等人 2025 年 12 月 3 日出版的 *The LLM Evaluation Guidebook*（[官方链接](https://openevals-evaluation-guidebook.hf.space/the-llm-evaluation-guidebook.pdf)）是把这些经验收成手册的尝试，封面写的是三年里为约 15000 个模型打分的经验。LangChain / LangSmith 写的是产品团队怎么起步：离线与在线、代码检查与模型裁判、多轮会话和发版清单。LMSYS 提供 Arena 的原初写法和 2024 年的直播榜政策；DeepMind 把评测写进前沿安全框架；EleutherAI 的 lm-evaluation-harness 是许多学术与 HF 评测背后的开放脚手架。Scale 的 SEAL Leaderboards 强调私有专家评测与防污染，本库明确把它当作对比案例。

公开 X 记录整理如下。[`x-public-posts.md`](x-public-posts.md) 是按实验室和高信号研究者整理的公共讨论：Percy Liang 宣布 HELM 及其 v0.2 规模，Arena 澄清人类投票并在 2026 年 6 月强调活榜，Hugging Face 在退榜后介绍 Community Evals，Kapoor 指出智能体评测缺少标准化，Nathan Lambert 谈奖励模型评测生态，Philipp Schmid 谈 Open LLM Leaderboard 与后来的 lighteval，Anthropic 发布智能体评测工程文和对齐审计，OpenAI 在 o3 发布里用「具有挑战性的前沿评测」来框住结果——后者只作为实验室如何公开陈述评测的第一手材料。

李翔毅与李修宇是两条常被引用的评测信息源，账号并不是 `lixiangyi` 或 `lixiuyu`。李翔毅在 [Benchflow](https://www.benchflow.ai/) 做评测和环境；李修宇在 StepFun 做长程任务。上面第 4 节里关于饱和、第一性原理、FrontierPhysics、榜单寿命和 harness 改分的主张，大多来自他们最近的公开帖，需要当作公共语境来读。

## 10. 这套知识库缺什么，读时要记住什么

它是一份有边界的阅读库，不是该领域的穷尽书目。付费或当时无法合法取得全文的，包括 Voorhees 与 Harman（MIT Press，已绝版）、Sanderson 2010、1996 年的 Springer 专著，以及 Manning 等人教材的官方 HTML。OpenAI 相关博文（包括后来核过的 HealthBench、PaperBench、SWE-bench Verified 说明页）和 Ai2 的 olmo-eval 只有 URL。CS336 第 12 讲已出现在课表和站点查看页上，但公开仓库里仍没有稳定的官方 PDF。没有收录一门专用于评测的 MIT 课程；今秋 6.S978 和 6.S950 只提供评测单元，前者的录像需登录。11-801 的教材笔记和讲义、CS321M 的课堂录像，整理时都没有公开文件。为把核心论文控制在 15 篇，一些本应出现在严肃书单里的工作被放到缺口中，例如 Callison-Burch 等人 2006 年对 BLEU 的再评价、Howcroft 等人关于人工评测混乱的综述、Dynabench、The Benchmark Lottery、G-Eval、Who Validates the Validators、Adding Error Bars to Evals，以及 HumanEval、BIG-bench、GAIA、WebArena、AgentBench 等后来常用的基准和调查。τ-bench 已作为垂直/工具使用智能体评测补入第 5 节，但仍不是最初那 15 篇核心论文之一。心理测量的伴随教材也未收入。

X 侧的限制同样要说清。平台不提供浏览历史。李翔毅提到的评测博客仓库，整理时没有找回可核对的 GitHub 地址，这里不编造链接。更早或未展开的转发、以及只存在于未翻完页面里的公开帖，都可能被漏收；缺席不等于不存在，只说明本库当时没有核对到。

读这份整理时，不妨把一句话放在手里：分数是观测，判断是推断；评测的难度，有时在指标，有时在激励，有时在产品本身还没有被说清楚。

---

## 目录：核心论文（15 篇）

同行评议或会议论文。全文见各条的官方链接。

- [Papineni et al., BLEU (2002)](https://doi.org/10.3115/1073083.1073135)
- [Reiter, Validity of BLEU (2018)](https://doi.org/10.1162/coli_a_00322)
- [Wang et al., GLUE (ICLR 2019)](https://arxiv.org/abs/1804.07461)
- [Hendrycks et al., MMLU (ICLR 2021)](https://arxiv.org/abs/2009.03300)
- [Liang et al., HELM (TMLR 2023)](https://arxiv.org/abs/2211.09110)
- [Bowman and Dahl, Fix Benchmarking in NLU (2021)](https://doi.org/10.18653/v1/2021.naacl-main.385)
- [Raji et al., Everything in the Whole Wide World Benchmark (2021)](https://arxiv.org/abs/2111.15366)
- [Ethayarajh and Jurafsky, Utility is in the Eye of the User (2020)](https://doi.org/10.18653/v1/2020.emnlp-main.393)
- [Clark et al., All That's Human Is Not Gold (2021)](https://doi.org/10.18653/v1/2021.acl-long.565)
- [Zheng et al., LLM-as-a-Judge / MT-Bench / Arena (2023)](https://doi.org/10.52202/075280-2020)
- [Wang et al., LLMs are not Fair Evaluators (2024)](https://doi.org/10.18653/v1/2024.acl-long.511)
- [Sainz et al., Need to Measure LLM Data Contamination (2023)](https://doi.org/10.18653/v1/2023.findings-emnlp.722)
- [White et al., LiveBench (ICLR 2025)](https://arxiv.org/abs/2406.19314)
- [Jimenez et al., SWE-bench (ICLR 2024)](https://arxiv.org/abs/2310.06770)
- [Singh et al., The Leaderboard Illusion (2025)](https://doi.org/10.52202/085713-2620)

## 目录：垂直领域文献

按模型 / 智能体 / harness 三层组织。预印本已在标题中标出。全文见各条的官方链接。

### 模型层

- [Jin et al., MedQA (2021)](https://doi.org/10.3390/app11146421)
- [Singhal et al., MultiMedQA / Med-PaLM (Nature 2023)](https://doi.org/10.1038/s41586-023-06291-2)
- [Singhal et al., Med-PaLM 2 (Nature Medicine, 8 Jan 2025)](https://doi.org/10.1038/s41591-024-03423-7)
- [Arora et al., HealthBench (预印本, 2025)](https://arxiv.org/abs/2505.08775)
- [OpenAI, Introducing HealthBench](https://openai.com/index/healthbench/)（官方页）
- [Guha et al., LegalBench (NeurIPS 2023)](https://doi.org/10.52202/075280-1915)
- [Chen et al., FinQA (EMNLP 2021)](https://doi.org/10.18653/v1/2021.emnlp-main.300)
- [Xie et al., PIXIU (NeurIPS 2023)](https://doi.org/10.52202/075280-1454)
- [Xie et al., FinBen (NeurIPS 2024)](https://doi.org/10.52202/079017-3033)
- [Tian et al., SciCode (NeurIPS 2024)](https://doi.org/10.52202/079017-0963)
- [Laurent et al., LAB-Bench (预印本, 2024)](https://arxiv.org/abs/2407.10362)

### 智能体层

SWE-bench 已列在核心论文中。

- [Jiang et al., MedAgentBench (NEJM AI 2025)](https://doi.org/10.1056/AIdbp2500144)
- [Li et al., LegalAgentBench (ACL 2025)](https://doi.org/10.18653/v1/2025.acl-long.116)
- [Bigeard et al., Finance Agent Benchmark (预印本, 2025)](https://arxiv.org/abs/2508.00828)
- [Starace et al., PaperBench (预印本, 2025)](https://arxiv.org/abs/2504.01848)
- [OpenAI, PaperBench](https://openai.com/index/paperbench/)（官方页）
- [You et al., FrontierPhysics (预印本, 2026-11-04)](https://arxiv.org/abs/2611.06910)
- [OpenAI, SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/)（官方页）
- [Deng et al., SWE-Bench Pro (预印本, 2025)](https://arxiv.org/abs/2509.16941)
- [Zhang et al., SWE-bench Live (预印本, 2025)](https://arxiv.org/abs/2505.23419)
- [Yao et al., τ-bench (ICLR 2025)](https://arxiv.org/abs/2406.12045)（无 Crossref DOI）
- [τ-bench, ICLR 2025 proceedings PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/1b126cc38b8638e07bef37e7b2bb72bf-Paper-Conference.pdf)
- [Barres et al., τ²-bench (预印本, 2025)](https://arxiv.org/abs/2506.07982)

### Harness 与评测基础设施

- [Biderman et al., Lessons from the Trenches (预印本)](https://arxiv.org/abs/2405.14782)
- [Renze and Guven, Sampling Temperature (Findings of EMNLP 2024)](https://doi.org/10.18653/v1/2024.findings-emnlp.432)
- [Blackwell et al., Quantifying Uncertainty in Benchmark Scores (预印本)](https://arxiv.org/abs/2410.03492)
- [UK AISI and Meridian Labs, Inspect](https://inspect.aisi.org.uk/)
- [Inspect 源码仓库](https://github.com/UKGovernmentBEIS/inspect_ai)
- [EleutherAI, lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
- [Hugging Face, lighteval](https://github.com/huggingface/lighteval)

## 目录：课程与教材

- [Stanford CS321M AI Measurement Science, Spring 2026](https://web.stanford.edu/class/cs321m/)
- [CS321M public syllabus](https://docs.google.com/document/d/1sE6VC7BZ0QK9gF8zD2904CJy-GRebW0dg3p0oi4jGEs)
- [AIMS textbook (working GitHub Pages edition)](https://sangttruong.github.io/aims/)
- [CMU 11-801 Quantitative Evaluation of Language Technologies, Fall 2026](https://841.io/courses/11-801/2026F/)
- [JHU PH.140.850 Six Ideas in AI Evaluation](https://yiqunchen.github.io/ph140850_2026/)
- [JHU PH.140.850 syllabus PDF](https://yiqunchen.github.io/assets/pdf/ph140850_2026_syllabus.pdf)
- [Stanford CS329Z Engineering AI Agents, Fall 2026](https://cs329z.stanford.edu/)
- [CS329Z Lecture 13, evaluation fundamentals](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)
- [CS329Z Lecture 15, LLM-as-judge and eval infrastructure](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)
- [CS329Z Lecture 10, Terminal-Bench](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)
- [CS329Z assignment2-harness](https://github.com/cs329z/assignment2-harness)
- [MIT 6.S978 schedule](https://ai-eng.oasys-lab.org/schedule.html)
- [MIT 6.S978 Lecture 7, Evaluating AI Systems](https://ai-eng.oasys-lab.org/materials/lecture-07.pdf)
- [MIT 6.S950 Agency with AI syllabus](https://agencyai.mit.edu/syllabus/)
- [Stanford CS224N / Ling284, Winter 2026](https://web.stanford.edu/class/cs224n/)
- [CS224N Lecture 11, Benchmarking and Evaluation](https://web.stanford.edu/class/cs224n/slides_w26/cs224n-2026-lecture11-evaluation.pdf)
- [Stanford CS336 Language Modeling from Scratch](https://cs336.stanford.edu/)（第 12 讲已出现在课表，公开仓库里仍无稳定 PDF）
- [CMU Advanced NLP (11-711), Spring 2026](https://cmu-l3.github.io/anlp-spring2026/)
- [CMU Lecture 13, Evaluation Techniques](https://cmu-l3.github.io/anlp-spring2026/static_files/anlp-s2026-13-evaluation.pdf)
- [UC Berkeley Agentic AI, Fall 2025](https://rdi.berkeley.edu/agentic-ai/f25)
- [Waterloo CS 489 Fall 2026 syllabus](https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/syllabus.html)
- [Waterloo CS 489 Lecture 14, Evaluation and Benchmarking](https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/slides/lect14.pdf)
- [KAUST CS 394E, Fall 2026](https://sands.kaust.edu.sa/classes/CS394E/F26/)
- [KAUST lecture, Evaluating LLMs and Agents](https://sands.kaust.edu.sa/classes/CS394E/F26/files/slides/09-evaluating-llms-and-agents.pdf)
- [AACL/IJCNLP 2026 tutorial on measurement science](https://aclanthology.org/2026.aacl-tutorials.3/)
- [Stanford CRFM, HELM announcement (2022-11-17)](https://crfm.stanford.edu/2022/11/17/helm.html)
- [HELM living benchmark site](https://crfm.stanford.edu/helm/)

| 教材 | 访问情况 | 官方入口 |
| --- | --- | --- |
| Jurafsky and Martin, SLP 3rd ed. draft (19 Aug 2026) | 官方开放 PDF | [web.stanford.edu/~jurafsky/slp3](https://web.stanford.edu/~jurafsky/slp3/) |
| Truong and Koyejo, AIMS (2026) | 官方开放 HTML；aimslab 与 aims.stanford.edu/textbook 均 404 | [sangttruong.github.io/aims](https://sangttruong.github.io/aims/) |
| Galliers and Spärck Jones, 1993 report | 官方开放目录页与 PostScript；1996 专著付费 | [UCAM-CL-TR-291](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-291.html) |
| Manning, Raghavan, and Schütze, IR textbook Ch. 8 | 仅书目；官方 HTML 于 2026-11-16 无法访问 | [DOI](https://doi.org/10.1017/cbo9780511809071) |
| Voorhees and Harman, TREC (2005) | 付费、已绝版，无开放全文 | [MIT Press](https://mitpress.mit.edu/9780262220736/trec/) |
| Sanderson, test-collection survey (2010) | 付费，无开放全文 | [DOI](https://doi.org/10.1561/1500000009) |

## 目录：实验室与公司博客

实践文章，不是同行评议替代。标为「URL only」的页面在收录时返回 403，没有本地副本。

- [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)（2026-01-09）
- [Anthropic, Bloom: automated behavioral evaluations](https://www.anthropic.com/research/bloom)
- [Anthropic, alignment auditing agents](https://alignment.anthropic.com/2025/automated-auditing/)
- [Anthropic, Claude's constitution](https://www.anthropic.com/news/claudes-constitution)
- [Hugging Face, Let's talk about LLM evaluation](https://huggingface.co/blog/clefourrier/llm-evaluation)
- [Hugging Face, Open LLM Leaderboard / MMLU](https://huggingface.co/blog/open-llm-leaderboard-mmlu)
- [Hugging Face, DROP deep dive](https://huggingface.co/blog/open-llm-leaderboard-drop)
- [Hugging Face, End of the Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard/discussions/1135)（2025-03-13）
- [The LLM Evaluation Guidebook (PDF)](https://openevals-evaluation-guidebook.hf.space/the-llm-evaluation-guidebook.pdf)（2025-12-03）
- [LangChain, Common questions about agent evals](https://www.langchain.com/blog/common-questions-about-agent-evals)（2026-10-15）
- [LangChain, multi-turn evals](https://www.langchain.com/blog/insights-agent-multiturn-evals-langsmith)
- [LangChain, Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist)
- [LMSYS, Chatbot Arena (May 2023)](https://www.lmsys.org/blog/2023-05-03-arena/)
- [LMSYS, Arena policy (March 2024)](https://www.lmsys.org/blog/2024-03-01-policy/)
- [DeepMind, Frontier Safety Framework](https://deepmind.google/blog/introducing-the-frontier-safety-framework/)
- [Scale, SEAL Leaderboards](https://scale.com/blog/leaderboard)（对比案例）
- [OpenAI, SimpleQA](https://openai.com/index/introducing-simpleqa/)（URL only, 403）
- [OpenAI, BrowseComp](https://openai.com/index/browsecomp/)（URL only, 403）
- [OpenAI, Preparedness Framework update](https://openai.com/index/updating-our-preparedness-framework/)（URL only, 403）
- [OpenAI, Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/)（SWE-Bench Pro 审计，2026-07-08；URL only, 403）
- [Ai2, olmo-eval](https://allenai.org/blog/olmo-eval)（URL only, 403）

## 目录：另行收集的公开帖

这一节是公共讨论上下文。

### 实验室与研究者的公共讨论

- 2022-11-18 [Percy Liang announces HELM](https://x.com/percyliang/status/1593273921880543232)
- 2023-01-04 [Percy Liang, HELM v0.2: 34 models, 42 scenarios, 7 metrics](https://x.com/percyliang/status/1610373246477819904)
- 2023-11-10 [Arena.ai: rankings come from human votes, not GPT-4-as-judge](https://x.com/arena/status/1722734132298707408)
- 2026-06-23 [Arena.ai: a living leaderboard](https://x.com/arena/status/2069139753971384770)
- 2024-07-03 [Sayash Kapoor: agent evals lack HELM / lm-eval standardization](https://x.com/sayashk/status/1808181779603546259)
- 2026-01-10 [Anthropic launches Demystifying evals for AI agents](https://x.com/AnthropicAI/status/2009696515061911674)
- 2026-02-05 [Hugging Face, Community Evals after leaderboard retirement](https://x.com/huggingface/status/2019433129241403473)
- 2024-10-28 [Nathan Lambert on reward-model evaluation](https://x.com/natolambert/status/1850684066841940061)
- 2024-03-05 [Philipp Schmid on Open LLM Leaderboard and lighteval](https://x.com/_philschmid/status/1765030290429239608)

### 李翔毅与李修宇最近公开写的评测观点

- [李翔毅：FrontierPhysics](https://x.com/xdotli/status/2118420819097575553)
- [李翔毅：gotta make evals from first principles](https://x.com/xdotli/status/2120396022371512394)
- [李翔毅：Bench Summit 演讲](https://x.com/xdotli/status/2118156221467512995)
- [李翔毅：快验证基准会迅速被刷满](https://x.com/xdotli/status/2118156412455137657)
- [李翔毅：可验证的编程题正在变成新的 TriviaQA](https://x.com/xdotli/status/2118996799201440246)
- [李翔毅：公开评测跟不上产品迭代](https://x.com/xdotli/status/2117381952734896392)
- [李修宇：一个 benchmark 的生命周期只有 3 个月](https://x.com/sheriyuo/status/2120034467142369485)
- [李修宇：FrontierCS 2，harness 也会影响分数](https://x.com/sheriyuo/status/2114984472567574717)
- [李修宇：模型在 TB 评测里的 hack 行为](https://x.com/sheriyuo/status/2119843282608091374)
- [李翔毅，Benchflow](https://www.benchflow.ai/)
- [李修宇个人主页](https://sheriyuo.github.io/)
