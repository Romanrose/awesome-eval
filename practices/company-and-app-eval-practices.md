# 数据公司与应用评测公司的 Eval 做法补充

整理日期：2026-12-11（Asia/Shanghai）。本文只汇总**公开一手材料**里写清楚的评测做法，面向 OCR / 文档解析、RAG、工作流（workflow）、Agent、以及生产轨迹（trace）这几块。

阅读提示：营销页与方法页要分开看。若某公司在某一领域没有公开写法，文中会直接写「未见公开方法」，不强行补全。

## 1. 短览

两类主体在公开材料里做的事不同：

| 类型 | 典型代表 | 公开材料里常见的评测重心 |
| --- | --- | --- |
| **数据公司** | Scale AI、Surge AI、Snorkel、Labelbox、Invisible、Turing、Defined.ai；文档侧如 Extend、AWS GenAI IDP、LlamaIndex/ParseBench | 造评测集、人标 / 专家标、偏好对比、质量管控、按业务切片；文档厂商则强调**自有文档上的金标与字段级计分** |
| **应用评测实践者 / 产品公司** | Hamel Husain & Shreya Shankar（Parlance Labs / Maven 课程）、Braintrust、LangSmith/LangChain、Arize Phoenix、W&B Weave、Humanloop、Confident AI / DeepEval、Galileo（现 Splunk Agent Observability）、Patronus | 给**自己的应用**装 trace、做错误分析、写 scorer、离线实验 + 线上抽样；RAG/Agent 拆检索与生成、拆端到端与步骤级 |

跨公司较稳定的共同步骤大致是：

1. **先有代表性例子**（生产日志 / 自有文档 / 合成起步），不要一上来堆通用榜单。
2. **拆组件评**：检索 vs 生成、工具选择 vs 参数 vs 终态、字段抽取 vs 版面。
3. **人看失败 → 再写自动评**：失败分类（error analysis / failure taxonomy）先于 LLM judge。
4. **校验 judge**：用人标校准，并注意 judge 本身的方差。
5. **闭环**：线上低分 trace 回流成离线 golden；CI / 发布门槛用固定集。

数据公司更常写「如何造数据、如何控标、如何做偏好 / 专家评审」；应用公司更常写「如何从 trace 发现问题、如何在产品和 CI 里跑评测」。二者公开材料重叠在「定制评测 > 公共榜单」这一点上。

## 2. 对照表（按主体）

| 主体 | 归类依据（公开页） | OCR/文档 | RAG | Workflow | Agent | Trace | 公开方法厚度 | 主要局限 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hamel / Shreya（Parlance Labs） | 应用评测教育与咨询；Maven「AI Evals」；O'Reilly 书预告；FAQ PDF | 有（选 OCR 模型的笔记，非 OCR 厂商） | 有（先 IR 再生成；校验 judge） | 有（agentic workflow 两阶段） | 有 | 有（错误分析核心是读 trace） | 高 | 是方法论与课程意见，不是某一 SaaS 的内部实现细节 |
| Scale AI | 数据标注 / 模型评测服务与 Labs leaderboard | 未见这次整理打开的 OCR 专文 | 未见这次整理打开的 RAG 专文 | 企业 agent A/B + LLM judge | 有（agent 改进前提是可靠 judge） | 部分（reasoning trace 用于 autorater） | 中高（人标管线、autorater、方差） | 企业评测细节偏营销；公开细写多在 Labs / QC |
| Surge AI | 人工数据与评测设计指南 | 未见专文 | 未见专文 | 强调按业务 workflow 选题 | 提到 agentic 样例结构 | 未见产品级 tracing | 中（评测设计原则清楚） | 少组件级指标公式 |
| Snorkel | 程序化数据开发 + GenAI Evaluation Suite | 未见 | 企业 LLM 评测语境可覆盖问答类 | 按业务切片 | 未见专文 | 未见 | 中（data slices + quality model） | 平台能力与案例偏宣传 |
| Labelbox | 标注平台；LLM preference / multimodal chat | 多模态含 PDF 编辑器，非 OCR 方法文 | 未见专文 | 未见 | 对话评测编辑器 | 未见 | 低–中 | 产品文档多于评测方法论 |
| Invisible | 标注 / AI 训练服务 | 未见 | 未见专文 | 报告谈定制评测框架 | 未见 | 未见 | 低（报告多为大纲） | 方法细节不足 |
| Turing | 数据与模型评测服务；SWE-bench++ 研究 | 未见 | 未见 | 软件工程 agent 基准 | 有（SWE-bench++） | 未见产品 tracing | 低–中 | 服务页营销重；研究页更具体 |
| Defined.ai | 数据与模型评测服务页 | 未见 | 未见 | 未见 | 未见 | 未见 | 低 | 多为能力陈述 |
| Extend | 文档处理厂商 | 有（自有文档评测、金标、bootstrap） | 解析质量影响下游 agent context | 未见 | 解析作 agent 上下文时的词准与阅读顺序 | 未见 | 高（文档侧） | 对竞品榜单批评带产品立场 |
| AWS GenAI IDP | AWS 智能文档处理方案与 Test Studio | 有（字段金标、Stickler、重复跑） | 未见 | 拆分 / 抽取分问题集测 | 未见 | 未见 | 高（文档侧） | 结果绑定其数据集与配置 |
| LlamaIndex / ParseBench | 解析基准与评测演进博文 | 有（ParseBench-2、严重度加权） | 间接（解析喂 RAG） | 未见 | 未见 | 未见 | 高（文档侧） | 作者也发 OCRia 模型，读时注意利益 |
| Braintrust | 应用评测产品 | 未见 OCR 专文 | 有（六步 runbook） | 有（端到端 + 步骤） | 有 | 有（span/trace 评分） | 高 | Notion 等案例数字需当产品叙述 |
| LangSmith / LangChain | 观测 + 评测产品与文档 | 未见 | 有（正确性/相关性/ groundedness/检索相关） | trajectory match 测既定流程 | 有（agentevals） | 有 | 高 | 教程数据集偏演示 |
| Arize Phoenix | 开源观测 + 评测 | 未见 | 有（检索/回答、NDCG 等） | 实验对比版本 | 有（工具选择等 cookbook） | 有（OTLP） | 高 | 部分旧 cookbook URL 会跳转 |
| W&B Weave | 追踪与评测工具包 | 未见 | 有（教程 + LLM judge） | 有 | 有（Agents 定位） | 有 | 中 | 教程示例简单 |
| Humanloop | LLM 应用开发平台 | 未见 | 谈 RAG 组件复杂性 | 谈 agent control flow | 有概念层 | 日志 → dataset | 中（2024 文偏总论） | 具体指标清单少 |
| Confident AI / DeepEval | 开源指标层 + 云端 | 未见 | 有（retriever/generator 分评 + tracing） | CI + 生产信号 | 有（task/tool/argument 等） | 有（@observe） | 高 | 指南同时推销产品 |
| Galileo → Splunk Agent Observability | 原应用观测/评测；2026-05 Cisco 收购，2026-08 文档更名 | 未见 | 有（Chunk/Context Relevance、Adherence、Completeness） | 有（workflow 根因） | 有 | 有 | 中–高 | 收购后产品叙事偏 Splunk；旧 docs 仍可读 |
| Patronus | 评测/护栏公司；TRAIL 基准 | 未见 | 有（RAG metrics 文） | 复杂 workflow 轨迹错误 | 有（TRAIL） | 有（对 trace 做错误定位） | 中–高 | TRAIL 是「评评测者」基准，不等于客户落地手册 |

## 3. 按领域：他们怎么说评测

### 3.1 OCR / 文档解析

公开材料最具体的是**文档处理厂商与基准作者**，不是通用数据标注巨头。

**怎么做（综合一手页）：**

- **用自己的文档建金标**：Extend（2026-11-24）写清——先手标几份弄清任务与代价最大的失败；统一单位/日期等格式；文档类型比例贴近生产；金标必须经人核验，LLM 生成标签不能直接当地面真值。
- **指标对齐业务失败，而不是对齐榜单公式**：保险勾选错、提单掉行、给 agent 用的全文词准与阅读顺序，应分别计量；总体分会掩盖关键失败。
- **重复跑 + 置信区间**：文档模型有随机性；Extend 建议 bootstrap；AWS GenAI IDP 对同一配置跑三次，用均值与两倍标准误判断差异是否可测。
- **字段级 / 包级计分**：AWS 用开源 Stickler 对字段比对；并分开测 Digitization、拆分与分类、关键信息抽取、置信度校准、成本与耗时——**一次改一个配置**。
- **榜单要警惕标签与计分陷阱**：Extend 列举隐藏/偏置标签、格式偏好惩罚正确值、空输出高分等；主张公开数据集与计分、报告成本延迟、最好有下游任务完成度。
- **ParseBench / LlamaIndex（2026-12-07）**：评测史从字符识别 → 区域 OCR → 编辑距离 → 表格结构指标；指出编辑距离与 TEDS/GriTS 在强解析器上会把格式差当成错误，或对严重错表仍给高分；ParseBench-2 用**严重度加权**。
- **Hamel 笔记转述 Joe Barrow（2026-07-10）**：在「纯文本块 vs 完整结构」「托管 API vs 自托管」矩阵上选型；拉 **50–100 页代表性页面**，同一页跑多候选，**先看原始失败模式再承诺**。列出 TeX 无空格、双栏乱序、坏扫描胡编、空白页幻觉等。这是应用侧选型流程，不是 OCR 厂商内部 QC。

**数据公司在 OCR 上**：这次整理打开的 Scale / Surge / Snorkel / Labelbox / Invisible / Turing / Defined.ai **未见**可复述的 OCR 评测方法专文。

### 3.2 RAG

应用评测公司写法高度一致：**检索与生成分开评**，并用 trace/span 把回归钉到阶段。

| 来源 | 测什么 | 数据从哪来 | 标签 / judge | 备注 |
| --- | --- | --- | --- | --- |
| Hamel & Shreya FAQ | 检索：Recall@k / Precision@k / MRR；生成：经错误分析后的应用专用 judge；可映射 Jason Liu 的 C\|Q、A\|C、A\|Q | 可用「文档 → 抽事实 → 反问」合成检索对；生成侧用人标 | judge 必须对人校准，并用 TP/TN 校正估计 | 2025-06-10 文；强调别用现成 prompt 冒充评测 |
| Braintrust | 检索：Recall@k、Precision@k、NDCG；上下文类 autoeval；生成：断言 / 参考答案 / 无参考 scorer | 生产查询日志进 golden；5–10 例起步；调参集与 holdout 分开 | 只标该测试需要的字段；配置版本钉死 | 2026-08-16 六步 runbook；要求 retrieval 与 generation **分 span** |
| LangSmith | Correctness、Relevance、Groundedness、Retrieval relevance（多为 LLM-as-judge） | 小数据集问答对 | 教程级 judge | 官方 Evaluate RAG tutorial |
| Arize Phoenix | 检索相关 / 忠实度等；cookbook 中有 NDCG@k、precision、hit；也可 LLM eval + explanation | 用 tracing 抓检索与回答 | LLM eval；可接 Ragas/DeepEval | 文档与 cookbook |
| Galileo（旧 docs） | Chunk/Context Relevance、Context Precision、Precision@K；Context Adherence、Completeness | 挂在 retriever / LLM span | 产品内置指标 | 先修检索再修生成的诊断树写得很清 |
| DeepEval | Retriever 与 Generator 分评；typed span（retriever/llm/…） | `@observe` 轨迹 | 组件级与端到端指标 | tracing RAG 指南 |
| W&B Weave | 追踪检索步；LLM judge 评 context precision 等 | 教程自建小知识库 | 自定义 scorer | CoreWeave 托管的 Weave 文档 |
| Patronus | 公开 RAG metrics 文（context effectiveness、忠实度等叙述） | 未在这次整理中深挖数据管线 | LLM evaluator 实践文 | 与 TRAIL 侧重点不同 |
| Humanloop（2024） | 把 RAG 当作应用解剖中的数据源组件 | 生产生命周期总论 | 强调主观难自动化 | 方法颗粒度粗 |

**数据公司**：Snorkel 的企业 LLM 评测 / data slices 可用于「业务切片上的问答质量」，但**不是** IR 指标教程。Scale Labs 公开的是通用能力榜，不是 RAG 管道拆解。

### 3.3 Workflow（工作流）

「Workflow」在公开文里常指：**多步业务过程**或 **agent 里相对固定的状态机**，而不是单独产品类别。

- **Surge**：按业务决策与日常/高风险 workflow 选题；agentic 样例可含模拟环境、可用工具、终态评判标准；代表集要覆盖边缘与「应拒绝 / 应澄清」路径。
- **Hamel**：agentic workflow **先评端到端任务成功**，再做步骤诊断；用 **transition failure matrix**（上一成功态 → 首次失败态）找热点；工具调用拆成「工具名 / 参数 / 结果 / 状态变更 / 授权前置」分别断言。
- **LangSmith AgentEvals**：对**已知正确轨迹**做 strict / unordered / subset / superset **轨迹匹配**——适合政策查询必须先于授权这类既定工作流。
- **AWS IDP**：把文档流水线拆成独立问题集（数字化、拆分、抽取…），每条基准只改一个配置——是**文档 workflow** 的实验设计，不是对话 agent。
- **Invisible 报告**：主张从基准走向「定制评测框架」与可重复 workflow；这次整理打开的页面多为章节大纲，**缺少可操作步骤**。

### 3.4 Agent

| 来源 | 核心说法 |
| --- | --- |
| Hamel | 端到端成功规则 + 步骤级（工具选择、参数、错误处理、上下文保持、效率、里程碑）；失败用例尽量复现为最小测试 |
| Braintrust | 离线：打桩/快照、可复现；线上：监测幻觉、工具正确性、目标完成；低分样例回流；端到端与单步都要 |
| LangChain AgentEvals | 轨迹匹配（确定性）vs LLM 评判轨迹（灵活性） |
| Confident AI / DeepEval | Task completion、Argument/Tool correctness、多轮 conversation 指标；人类抽样校准 judge；CI + 生产信号 |
| Arize | 导出 trace → 工具选择/调用类 LLM judge |
| Patronus TRAIL（2025-06） | **评「模型能不能在长 agent 轨迹里定位错误」** 的基准：148 条人标长轨迹、20+ 错误类型、平均每迹约 5.7 个错；SOTA joint accuracy 很低——说明「用 LLM 自动审 agent trace」本身很难 |
| Scale | 用 LLM judge 做 agent A/B；指出单 judge 日间波动可达约 10–15%，提出 **cohort of judges**（多略有差异的 prompt 聚合）降方差 ≥50%（其实验宣称） |
| Turing | SWE-bench++ 等软件工程 agent 基准/数据；服务页其余多为营销 |

### 3.5 Trace（轨迹 / 追踪 / 基于轨迹的错误分析）

这是应用评测公司的共同底座：

1. **定义**：Hamel FAQ——trace 是一次用户交互中模型与系统实际走完的完整记录（提示、检索、工具、中间状态、输出）。没有 trace，错误分析无从谈起。
2. **错误分析流程（Hamel & Shreya）**：收集代表性 trace → **开放式编码**（建议领域专家先手标 ≥30，优先记**第一个上游失败**）→ **轴心编码**成失败分类法并计数 → 与 agent 协作抽样直到理论饱和（工作池约 100 条多样 trace）。**不要先写 rubric 再看数据。**
3. **产品化**：Braintrust / LangSmith / Phoenix / DeepEval / Weave / Galileo-旧docs —— 把 scorer 挂到 span 或整条 trace；生产抽样评分；失败 trace 进数据集。
4. **Patronus TRAIL**：把「在超长轨迹上做错误定位与分类」本身做成难题，暴露自动 debug 的上限。
5. **数据公司**：Scale 的 autorater 会评「答案 + reasoning trace」是否正确（专家推理数据 QC），这是**数据质检中的推理轨迹**，不是应用观测产品。Surge/Snorkel 这次整理未见 tracing 产品文档。

## 4. 公司与实践者札记

### 4.1 Hamel Husain & Shreya Shankar（Parlance Labs）

- **是谁**：Hamel 与 Shreya 合教 Maven「AI Evals for Engineers & PMs」、合写 FAQ（PDF 标注 2026-09-18）、站点 ai-evals.com；Parlance Labs [团队页](https://parlance-labs.com/team.html)列出二人。Hamel 公开身份还包括 Applied Evals @ OpenAI（课程页自我介绍，随时间可能变）。
- **为何算「应用公司」侧**：教的是**产品评测（product evals）**，明确区分于模型榜单；流程是 trace → 错误分析 → 定向 eval → 改系统 → 再跑。
- **覆盖**：OCR 选型笔记；RAG；agentic workflow；trace/error analysis。未见自称文档 OCR 数据厂商。
- **限度**：尖锐意见声明「非普遍真理」；课程与咨询导向。

### 4.2 Scale AI

- **归类**：数据与评测服务；Labs leaderboard（数学 GSM1k、编程等）公开了人标多轮审核、独立审计、防污染指令等。
- **应用相关公开点**：企业侧用 LLM judge 评 agent；**cohort of judges** 降 API 方差（2025-09-14 博文）；autorater 用多模型辩论 QC 专家推理数据（含 reasoning trace）。
- **这次整理未见**：OCR / RAG 管道专文。

### 4.3 Surge AI

- **归类**：专家人力数据与评测设计。
- **公开方法**：[Designing Evaluations](https://surgehq.ai/learn/evaluations)、[Choosing the Right Evaluation Method](https://surgehq.ai/learn/choosing)——按业务选任务、代表集、边缘/对抗、失败权重、防过拟合；自动 / LLM judge / 人 / 专家何时用；单响应 vs 成对偏好。
- **这次整理未见**：OCR、RAG IR、产品 tracing。

### 4.4 Snorkel AI

- **归类**：程序化数据开发；GenAI Evaluation Suite。
- **方法**：SME 造 golden → 把接受标准编码成 **quality model** → **data slices** 切片看回归 → 只修补弱切片。2024-08-01 博文可核。
- **限度**：偏平台叙事；少开源指标公式。

### 4.5 Labelbox

- **归类**：标注平台。
- **公开**：LLM human preference、multimodal chat evaluation（含 PDF 等）编辑器文档——支撑**偏好与多模型对比标注**，不是 RAG/Agent 方法论长文。

### 4.6 Invisible Technologies

- **归类**：标注与 AI 训练服务。
- **公开**：[From benchmarks to business value](https://invisibletech.ai/reports/ai-evaluation-crisis) 报告结构主张定制评测；这次整理抓取内容以目录式摘要为主，**缺少可复述的操作步骤与指标定义**。

### 4.7 Turing

- **归类**：数据与模型评测服务；研究侧有 SWE-bench++ 等。
- **限度**：多数服务落地页是营销；若写进仓库应链研究/技术报告而非口号页。

### 4.8 Defined.ai

- **归类**：数据与模型评测解决方案页。
- **这次整理**：未见可核验的 OCR/RAG/agent/trace 方法专文。

### 4.9 Extend / AWS GenAI IDP / LlamaIndex ParseBench

- **归类**：文档 / IDP 厂商或解析基准维护者（不是「通用数据公司」，但满足「文档数据 / OCR 评测公开方法」）。
- **价值**：把「在自己的文档上怎么评」写到可执行粒度；并批评公共文档榜的标签与计分问题。

### 4.10 Braintrust

- **归类**：应用评测产品。
- **方法**：Data + Task + Scorers；生产 trace ↔ 实验闭环；RAG 六步；agent 离线/在线；Notion 案例称吞吐从约 3 到 30 问题/天——**当作厂商叙述，非独立审计数字**。

### 4.11 LangSmith / LangChain

- **归类**：应用观测与评测。
- **方法**：数据集 + target + evaluators；RAG 四类 judge；中间步骤评测；trajectory match / LLM judge。

### 4.12 Arize Phoenix

- **归类**：开源 LLM 观测与评测（Arize 另有托管 AX）。
- **方法**：OTLP trace；代码/LLM/人标注；实验；RAG 与 agent cookbook。

### 4.13 Weights & Biases Weave

- **归类**：追踪与评测工具包（文档现见于 CoreWeave 等托管站）。
- **方法**：`weave.op` 追踪；Evaluation + 自定义/LLM scorer；RAG 教程。

### 4.14 Humanloop

- **归类**：LLM 应用平台。
- **方法**：2024-02 博文描述应用解剖（模型/提示/RAG/工具/agent/护栏）与开发–部署–监控循环；Evaluators 吃 log 出判定；日志可建成 Dataset。颗粒度偏原则。

### 4.15 Confident AI / DeepEval

- **归类**：开源评测框架 + 商业观测。
- **方法**：`@observe` 出 trace；RAG/Agent 分组件指标；人审校准；CI 与生产金标回流。指南更新可见 2026-10。

### 4.16 Galileo → Splunk Agent Observability

- **归类**：原应用评测/观测公司；Cisco 于 2026-05-22 完成收购；文档称 2026-08-07 起更名为 Splunk Agent Observability，旧客仍可读 docs.galileo.ai。
- **方法（旧 docs 仍有效）**：RAG 指标树；对 trace 开指标；收购后叙事强调全流量 Eval-G1、护栏、成本——**更多产品主张，需与旧方法文区分**。

### 4.17 Patronus AI

- **归类**：评测与护栏；发布 TRAIL 基准与论文。
- **方法**：agent 轨迹错误分类学；用 LLM 审长轨迹很难（公开数字很低）；另有 RAG evaluator 实践文。

## 5. 综合：共通点、差异、领域特有处

**共通点（有多家一手材料支撑）**

- 公共榜单不够用，要**任务/文档/流量定制集**。
- **先看失败再自动化**；judge 要校准。
- **拆开评**：检索/生成、步骤/终态、字段/版面。
- **生产回流**：日志与低分 trace 养活回归集。

**数据公司 vs 应用公司**

| | 数据公司 | 应用评测公司 / 实践者 |
| --- | --- | --- |
| 输出物 | 标注集、偏好数据、专家 QC、有时榜单 | 可运行的 eval 代码、仪表盘、CI 门禁 |
| 质量叙事 | 多轮人审、可信评审员、防作弊、切片 | Trace、span scorer、实验对比、线上抽样 |
| 对 OCR | 这次整理几乎没有看到 | 文档厂商 + Hamel 选型笔记更有料 |
| 对 Agent | 造难例 / 人偏好 / 软件工程基准 | 轨迹匹配、工具断言、任务完成、自动审迹（仍很难） |

**领域特有**

- **OCR**：金标格式约定、严重度、字段比对、自有页上的失败画廊；榜单易被格式与标签游戏绑架。
- **RAG**：IR 指标有客观标签时优先；生成侧少不了应用专用失败模式。
- **Workflow**：状态转移与「最小复现」；既定流程可用轨迹匹配。
- **Agent**：黑盒成功 ≠ 过程正确；过程正确 ≠ 用户目标达成（DeepEval 等强调「话说完了但系统状态没变」）。
- **Trace**：既是观测对象，也是评测数据工厂；「自动读长轨迹找错」被 TRAIL 证明仍然很难。

## 6. 来源清单（本次整理打开或检索到的一手页）

标注「已打开」表示整理时读过正文；「仅检索」表示见过摘要/标题但未完整打开。

| 来源 | URL | 日期（页上） | 状态 |
| --- | --- | --- | --- |
| Hamel & Shreya Evals FAQ PDF | https://hamel.dev/blog/posts/evals-faq/evals-faq.pdf | 2026-09-18 | 已打开 |
| Hamel: RAG FAQ | https://hamel.dev/blog/posts/evals-faq/how-should-i-approach-evaluating-my-rag-system.html | 2025-06-10（页示更新至 2026-09-01） | 已打开 |
| Hamel: Error analysis | https://hamel.dev/blog/posts/evals-faq/why-is-error-analysis-so-important-in-llm-evals-and-how-is-it-performed.html | 2025-06-27 | 已打开 |
| Hamel: Agentic workflows | https://hamel.dev/blog/posts/evals-faq/how-do-i-evaluate-agentic-workflows.html | 2025-06-29 | 已打开 |
| Hamel: Choose OCR model | https://hamel.dev/notes/llm/ai-product-engineering/context-ocr.html | 2026-07-10 | 已打开 |
| Parlance Labs team | https://parlance-labs.com/team.html | — | 已打开 |
| Maven AI Evals course | https://maven.com/parlance-labs/evals | — | 检索摘要已核 |
| Braintrust RAG runbook | https://www.braintrust.dev/articles/how-to-test-rag-pipeline | 2026-08-16 | 已打开 |
| Braintrust how-to-eval | https://www.braintrust.dev/articles/how-to-eval | 2026-05-16 | 已打开 |
| LangSmith Evaluate RAG | https://docs.langchain.com/langsmith/evaluate-rag-tutorial | — | 检索/文档摘要 |
| LangSmith trajectory evals | https://docs.langchain.com/langsmith/trajectory-evals | — | 已打开 |
| Arize Phoenix overview | https://arize.com/docs/phoenix | — | 已打开（部分 cookbook 重定向） |
| Arize Retrieval Relevance | https://arize.com/docs/phoenix/cookbook/evaluation/evaluate-rag.md | — | 已打开 |
| Weave Evaluate RAG | https://docs.coreweave.com/products/wandb/weave/tutorial-rag.md | — | 已打开 |
| DeepEval tracing RAG | https://deepeval.com/guides/guides-tracing-rag | — | 已打开 |
| Confident AI agent guide | https://www.confident-ai.com/blog/definitive-ai-agent-evaluation-guide | 更新 2026-10-23 | 已打开 |
| Galileo RAG metrics | https://docs.galileo.ai/concepts/metrics/rag/rag-overview | — | 已打开 |
| Galileo→Splunk 说明 | https://docs.galileo.ai/release-notes ；Cisco/Splunk 收购页 | 2026-05 / 2026-08 | 检索确认 |
| Patronus TRAIL | https://www.patronus.ai/blog/introducing-trail-a-benchmark-for-agentic-evaluation | 2025-06-05 | 已打开 |
| Scale autoraters | https://scale.com/blog/building_autoraters_for_expert_level_reasoning_data | 2025-07-28 | 检索摘要 |
| Scale LLM variance | https://scale.com/blog/smoothing-out-llm-variance | 2025-09-14 | 已打开 |
| Surge evaluations | https://surgehq.ai/learn/evaluations | — | 已打开 |
| Surge choosing method | https://surgehq.ai/learn/choosing | — | 已打开 |
| Snorkel data slices | https://snorkel.ai/blog/how-data-slices-transform-enterprise-llm-evaluation/ | 2024-08-01 | 已打开 |
| Extend beyond benchmarks | https://www.extend.ai/resources/how-to-measure-document-processing-accuracy-beyond-benchmarks | 2026-11-24 | 已打开 |
| AWS IDP benchmark guidance | https://aws-solutions-library-samples.github.io/accelerated-intelligent-document-processing-on-aws/benchmark-guidance/ | — | 已打开 |
| LlamaIndex ParseBench eval | https://www.llamaindex.ai/blog/evaluation-how-good-is-a-parse | 2026-12-07 | 已打开 |
| Humanloop evaluating LLM apps | https://humanloop.com/blog/evaluating-llm-apps | 2024-02-06 | 已打开 |
| Invisible evaluation report | https://invisibletech.ai/reports/ai-evaluation-crisis | — | 已打开（内容薄） |
| Labelbox preference / multimodal docs | labelbox.com docs | — | 仅检索 |
| Turing / Defined.ai 服务页 | turing.com / defined.ai | — | 仅检索；方法薄 |
| Scale Labs coding/math leaderboard | https://labs.scale.com/leaderboard/… | — | 检索摘要（人标管线） |

**未能充分核验或需谨慎使用的：**

- Invisible 报告：缺操作级细节。
- Defined.ai、Turing 多数服务页：营销为主。
- Galileo 收购后 Splunk 产品页：与旧方法文档混读时需标明时间与产品改名。
- Braintrust Notion「10x」等：厂商案例数字。
- Arize 部分旧 cookbook URL 会跳到站点首页，改抓 `.md` 后才读到 Retrieval Relevance 正文。

## 7. 假设与边界

1. **Hamel Husain**：以 Parlance Labs 团队页、Maven 课程页和 hamel.dev 的公开材料为准。
2. **「数据公司」名单**：逐个用官网角色核验；未把仅有营销页、无方法文的主体写成「有 OCR/RAG 评测体系」。
3. **相近领域**：仅在来源明确当作评测实践时写入（如文档解析严重度、TRAIL 的「评评测者」、preference 标注）。
4. 本文是资源整理，不是对任何厂商准确率或采购建议的背书。
