# DeepEval 同类评测框架：补充清单

核验日期：2026-12-05（中国标准时间，UTC+8）。依据本次读取的官方文档 / README；不是安装实测或性能排名。

**本文是补充，不是重写。** 上一份基线见 [`deepeval-related.md`](./deepeval-related.md)（DeepEval、Ragas、promptfoo、Inspect、OpenAI Evals、lm-evaluation-harness、Lighteval、OpenCompass、TruLens）。下面只收录本轮新核验到的、可用来**写测试、定义指标（含模型裁判）、给应用/RAG/智能体输出打分**的工具；不把已列项目当作新发现再铺一遍。

## 1. 新核验到的、与 DeepEval 同属一类的框架

按工作流归类，不是官方替代关系或准确率排名。

| 工具与官方来源 | 用来做什么 | 与 DeepEval 的关系 / 区别 |
|---|---|---|
| **Giskard Checks（开源）** · [当前文档首页](https://docs.giskard.ai/) · [Checks 说明](https://docs.giskard.ai/oss/checks) | 用 scenario + check 写行为测试：确定性规则或英文规则交 LLM 裁判；可跑 pytest；另有扫描与 Hub 评测。 | **补回上一份未列入者**：当前文档已不再是旧版停更页；pytest 风格与 DeepEval 很近，并更强调红队与安全扫描。Hub 是企业平台，开源 Checks 才是本地库入口。 |
| **UpTrain** · [简介](https://docs.uptrain.ai/getting-started/introduction) · [快速入门](https://docs.uptrain.ai/getting-started/quickstart) | 对 LLM 应用做预置与自定义评分，支持根因分析；可用本地看板或 `EvalLLM.evaluate(...)`。 | **优先对照**：偏「一批数据 + 多项检查」的评分库；入口不是 Pytest 断言，但指标与 RAG 失败分析很直接。 |
| **OpenEvals** · [仓库 README](https://raw.githubusercontent.com/langchain-ai/openevals/main/README.md) · [LangSmith 用法页](https://docs.langchain.com/langsmith/openevals) | 提供 LLM-as-judge 与可定制评分器，便于给应用写评测起点；智能体轨迹另有姊妹库 AgentEvals。 | **优先对照**：更像「评分器积木」，可单独调用或接到实验平台；本身不是完整的应用测试套件产品。 |
| **OpenJudge** · [中文 README](https://raw.githubusercontent.com/agentscope-ai/OpenJudge/main/README_zh.md) · [文档](https://agentscope-ai.github.io/OpenJudge/) · [仓库](https://github.com/agentscope-ai/OpenJudge) | 面向 AI 应用的开源评估框架：内置大量评分器、可生成场景标准、跑批量评分，也可把结果当奖励信号。 | **中文生态强相关**：同属「定义评分器 → 规模化打分 → 迭代」；更突出评分器库与奖励/训练衔接，不必绑死 Pytest。 |
| **TallyJudge** · [文档](https://datawhalechina.github.io/tally-judge/) · [仓库](https://github.com/datawhalechina/tally-judge) | Datawhale 维护的 Python 评测库：本地规则 + 模型裁判，覆盖 RAG、Agent、多轮对话、Text2SQL，支持版本对比与 CI 门禁。 | **中文生态强相关**：工作流接近应用评测；文档写明与 Ragas 有渊源/差异，适合对照阅读，不宜当成 DeepEval 的简单换皮。 |
| **Evidently（LLM 部分）** · [LLM 快速入门](https://docs.evidentlyai.com/quickstart_llm) | 给文本输出加 descriptor（长度、情感、LLM 裁判等），可设通过/失败条件并出报告。 | **同类可用**：有明确的评测与测试条件；同时继承其数据质量/报告传统，不完全是「专用 LLM 单测框架」。 |
| **Braintrust（SDK 评测）** · [用代码跑实验](https://docs.braintrust.dev/evaluate/run-in-code) | 用 `Eval(data, task, scores)` 定义数据集、任务与评分器，本地或 CI 跑实验并落盘对比。 | **同类可用**：API 形状很像「数据 + 任务 + 评分」；产品本身也是云端实验与追踪平台，不是纯本地库。 |
| **IBM Unitxt** · [简介](https://www.unitxt.ai/en/latest/docs/introduction.html) | 模块化准备数据与评测生成式模型：任务、模板、指标（含 LLM 裁判），可单独用或接到其他评测框架。 | **偏数据管线**：强在可复用的数据/指标拼装，弱在「给自家应用写 Pytest 式断言」；与 DeepEval 相邻但切口不同。 |

**若只从本表再补三个：Giskard Checks、OpenEvals、OpenJudge（或 TallyJudge）。** 想继续 Pytest 式通过/失败看 Giskard；只想先有裁判积木看 OpenEvals；中文文档与评分器库优先看 OpenJudge / TallyJudge。

## 2. 邻近但要单列：追踪平台里的评测、云厂商 SDK、框架内嵌评测器

这些也能「建/跑/打分」，但主入口往往是追踪看板、云项目或某个 RAG/编排框架，不宜直接称为 DeepEval 的同型克隆。

### 2.1 可观测 / 追踪 + 评测

| 工具与官方来源 | 评测能力（本次核验） | 为何单列 |
|---|---|---|
| **Opik（Comet）** · [评测概览](https://www.comet.com/docs/opik/evaluation/overview) · [概念](https://www.comet.com/docs/opik/evaluation/concepts) | Test Suites（自然语言断言 + 模型裁判通过/失败）与 Datasets & Metrics（定量指标与实验对比）。 | 评测能力很强，但产品主线是全生命周期追踪与看板；更接近「追踪平台上的评测套件」。 |
| **Langfuse** · [评测核心概念](https://langfuse.com/docs/evaluation/core-concepts) | 离线实验、在线打分、LLM-as-judge、代码评测器、数据集与分数对象。 | 主线是开源可观测；评测是闭环里的一环。 |
| **LangSmith** · [LLM-as-judge](https://docs.langchain.com/langsmith/llm-as-judge) | UI/SDK 配置裁判、数据集实验、在线评测；可与 OpenEvals 等配合。 | 主线是 LangChain 生态的追踪与实验平台。 |
| **Arize Phoenix** · [Evaluation](https://arize.com/docs/phoenix/evaluation/llm-evals) | 客户端/服务端评测：代码评测器与 LLM 裁判，可对轨迹、实验或任意数据打分。 | 主线是可观测与实验；评测模块很完整，但入口仍偏 Phoenix 项目。 |
| **W&B Weave** · [Evaluations 概览](https://docs.coreweave.com/products/wandb/weave/guides/core-types/evaluations) | `Evaluation(dataset, scorers)` 对模型/函数批量打分并在 UI 对比。 | 评测对象明确，但绑定 Weave/W&B 实验追踪。 |
| **MLflow GenAI** · [Judges and Scorers](https://mlflow.org/docs/latest/genai/eval-monitor/scorers.md) | `mlflow.genai.evaluate` + 内置/自定义 LLM 裁判与代码评分器。 | 主线是实验跟踪与 GenAI 监控；旧版 `mlflow.evaluate` LLM 路径已迁移说明，应以当前 GenAI API 为准。 |

### 2.2 云厂商评测 SDK（绑定云项目/账号）

| 工具与官方来源 | 用来做什么 | 备注 |
|---|---|---|
| **Azure AI Evaluation SDK** · [Python 概述](https://learn.microsoft.com/en-us/python/api/overview/azure/ai-evaluation-readme?view=azure-python) | `evaluate` API + 内置/自定义评测器；可评数据集或目标应用，含质量与安全类指标。 | 能力接近应用评测库，但质量/安全裁判常依赖 Azure OpenAI / AI Foundry。 |
| **Google Vertex / Gen AI Evaluation** · [运行评测](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/run-evaluation) | `run_inference` + `evaluate`，支持量规、BLEU/ROUGE 等，可批量评测。 | 绑定 Google Cloud Agent Platform / Vertex 使用方式。 |

### 2.3 编排 / RAG 框架内的评测组件

| 工具与官方来源 | 用来做什么 | 备注 |
|---|---|---|
| **LlamaIndex Evaluators** · [Evaluating](https://developers.llamaindex.ai/python/framework/module_guides/evaluating/) | 回答与检索质量模块（忠实度、相关性等），也可对接 Ragas/DeepEval 等社区工具。 | 嵌在 LlamaIndex 工作流里，不是独立「通用应用单测框架」。 |
| **Haystack Evaluation** · [Evaluation](https://docs.haystack.deepset.ai/docs/evaluation) | 管道/组件评测器（统计与模型裁判）；也可接 RagasEvaluator / DeepEvalEvaluator。 | 评测对象是 Haystack 管道；文档本身把 DeepEval/Ragas 当外部集成。 |

## 3. 本轮查过但排除或降级说明

- **Patronus**：官方文档页明确写明评测平台、API、托管评测器与 SDK 已退役，不再作为可用框架推荐。见 [docs.patronus.ai](https://docs.patronus.ai/docs)。
- **NVIDIA NeMo Evaluator**：官方文档仍是 LLM 评测框架，但 GitHub README 写明维护模式并将于 2026-12 归档，并建议迁移 NeMo Gym；且主线更偏基准环境/求解器 harness，故不列入「DeepEval 同型」主表。见 [文档](https://docs.nvidia.com/nemo/evaluator) 与仓库说明。
- **Deepchecks LLM Eval**：有 LLM 评测文档与 Python client，但本次打开的入口更像连云端/平台的 SDK 参考，未能像 DeepEval 那样核到清晰的「本地写测试套件」主路径，故暂不列入主表。见 [SDK 参考](https://docs.deepchecks.com/llm-evaluation/stable/sdk/) 与 [docs 入口](https://deepchecks.com/docs/)。
- **KnowEval 等其他中文仓库**：搜索有命中，但本轮未完成同等深度的官方文档核验，故不写入主表。
- **未再重复列出**：上一份中的 DeepEval / Ragas / promptfoo / Inspect / OpenAI Evals / 三大 harness / TruLens。
- **未做**：安装运行、同题对测、星数引用、费用与隐私默认值实测；也未穷尽所有商业追踪平台与垂直行业工具。

## 4. 最短续读

1. 先扫一遍基线 [`deepeval-related.md`](./deepeval-related.md)。
2. [Giskard Checks](https://docs.giskard.ai/oss/checks)：对照「scenario + check + pytest」。
3. [OpenEvals README](https://raw.githubusercontent.com/langchain-ai/openevals/main/README.md)：最小裁判积木。
4. [OpenJudge 文档](https://agentscope-ai.github.io/OpenJudge/) 或 [TallyJudge 文档](https://datawhalechina.github.io/tally-judge/)：中文侧应用评测入口。
5. 若已有追踪栈：按现有平台看 [Opik 评测](https://www.comet.com/docs/opik/evaluation/overview) / [Langfuse 评测](https://langfuse.com/docs/evaluation/core-concepts) / [Phoenix Evaluation](https://arize.com/docs/phoenix/evaluation/llm-evals)，不要为了「多一个名字」再平行引入整套栈。
