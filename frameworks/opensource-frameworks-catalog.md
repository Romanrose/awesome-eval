# 开源 LLM / Agent 评测框架与项目总目录

核验日期：2026-12-05（中国标准时间，UTC+8）。  
依据：本机已有两份分批笔记，以及本轮对官方仓库 `LICENSE` / GitHub license 字段与文档页的复核。  
**不是**安装实测、性能排名或完整全球普查。

相关旧笔记（保留不改写，作日期化来源）：

- [`deepeval-related.md`](./deepeval-related.md)（2026-12-01）
- [`deepeval-related-more.md`](./deepeval-related-more.md)（2026-12-05）

若关心「类比任务 vs 航空业务文档该选哪类工具」，可另读 [`framework-recommendation-for-data.md`](./framework-recommendation-for-data.md)；**本文只整理工具本身**。

---

## 1. 怎么读这份目录

先分清五类东西，避免把「考卷」当成「考试软件」：

| 类别 | 一句话 | 典型问题 |
|---|---|---|
| **应用评测框架** | 给你自己的问答 / RAG / 智能体写测试、定义指标、判通过失败 | 「这版提示词会不会把退货政策说错？」 |
| **模型基准 harness** | 把模型接到许多公开题集上统一跑分 | 「这个基座模型在 MMLU / GSM8K 上多少分？」 |
| **追踪 / 可观测 + 评测** | 先记轨迹（trace），再在轨迹或数据集上打分 | 「线上这次失败发生在哪一步？要不要变成回归用例？」 |
| **编排框架内嵌评测器** | 评测模块长在 LlamaIndex / Haystack 等里面 | 「我这条管道的检索召回怎样？」 |
| **基准题集 / 排行榜** | 数据集或竞赛榜，**不是**框架 | MMLU、SWE-bench、Chatbot Arena、C-Eval……本文不把它们当框架收录 |

**开源主表规则：** 必须能核对到公开仓库，且许可为可检查的 OSI 常见开源许可（如 MIT、Apache-2.0），或官方明确的开源说明。  
**开源核心（open-core）：** 库或核心可开源使用，另有可选云产品 / 企业目录——正文会标明。  
**源码可自托管但非 OSI 开源许可**（如 Elastic License 2.0）、**闭源云产品**、**强绑定某一云账号的 SDK** → 放在文末附录，不混进开源主表。

许可一栏写的是本轮从 GitHub license 元数据或仓库 `LICENSE` 文件直接读到的结果；未核到则写「未核验」。

## 按 GitHub star 排名（2026-12-05 晚上快照，Asia/Shanghai）

数据来自 GitHub REST API 的 `stargazers_count`，抓取时间约为 2026-12-05 21:56–22:00（Asia/Shanghai）。**Star 只代表关注度，不是质量、适用性或维护质量。** 同一仓库若发生过重命名或跳转（如 `explodinggradients/ragas` → `vibrantlabsai/ragas`，`Giskard-AI/giskard` → `Giskard-AI/giskard-oss`），只计一份，不重复排名。

LlamaIndex、Haystack、MLflow 的 star 是**整个产品仓库**的，不是「评测模块」的 star；Langfuse、Opik 也是追踪/实验平台的全库数字。若把它们和 DeepEval、promptfoo 这类专门评测仓库直接比大小，会被放大。Evidently 同样含数据质量等传统模块。Phoenix 可自托管，但许可是 Elastic License 2.0，不属于开源主表。

### 只看专门评测仓库（应用评测框架 + 模型 harness）

| 排名 | 名称 | Star | 分类 | 仓库 | 备注 |
|---:|---|---:|---|---|---|
| 1 | [promptfoo](https://github.com/promptfoo/promptfoo) | 28,023 | 应用评测 | promptfoo/promptfoo | |
| 2 | [DeepEval](https://github.com/confident-ai/deepeval) | 19,908 | 应用评测 | confident-ai/deepeval | 开源核心 |
| 3 | [OpenAI Evals](https://github.com/openai/evals) | 19,836 | 应用评测 | openai/evals | 最近推送停在 2026-04；勿与托管 Dashboard 混称 |
| 4 | [Ragas](https://github.com/vibrantlabsai/ragas) | 16,548 | 应用评测 | vibrantlabsai/ragas | 组织已从 explodinggradients 更名 |
| 5 | [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | 14,599 | 模型 harness | EleutherAI/lm-evaluation-harness | |
| 6 | [Evidently](https://github.com/evidentlyai/evidently) | 8,099 | 应用评测 | evidentlyai/evidently | star 含数据质量等全库；最近推送 2026-09 |
| 7 | [OpenCompass](https://github.com/open-compass/opencompass) | 7,675 | 模型 harness | open-compass/opencompass | |
| 8 | [Giskard Checks](https://github.com/Giskard-AI/giskard-oss) | 5,991 | 应用评测 | Giskard-AI/giskard-oss | 开源核心 |
| 9 | [lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval) | 4,518 | 模型 harness | EvolvingLMMs-Lab/lmms-eval | |
| 10 | [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) | 3,425 | 应用评测 | UKGovernmentBEIS/inspect_ai | |
| 11 | [HELM](https://github.com/stanford-crfm/helm) | 2,986 | 模型 harness | stanford-crfm/helm | 最近推送 2026-09 |
| 12 | [Lighteval](https://github.com/huggingface/lighteval) | 2,596 | 模型 harness | huggingface/lighteval | |
| 13 | [UpTrain](https://github.com/uptrain-ai/uptrain) | 2,366 | 应用评测 | uptrain-ai/uptrain | 最近推送停在 2024-08，活跃度需另行判断 |
| 14 | [NVIDIA NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) | 1,390 | 模型 harness | NVIDIA-NeMo/Gym | Evaluator 的继任方向 |
| 15 | [OpenEvals](https://github.com/langchain-ai/openevals) | 1,263 | 应用评测 | langchain-ai/openevals | 轻量评分器库 |
| 16 | [OpenJudge](https://github.com/agentscope-ai/OpenJudge) | 1,139 | 应用评测 | agentscope-ai/OpenJudge | |
| 17 | [autoevals](https://github.com/braintrustdata/autoevals) | 1,094 | 应用评测 | braintrustdata/autoevals | 评分器库；云平台见附录 |
| 18 | [AgentEvals](https://github.com/langchain-ai/agentevals) | 767 | 应用评测 | langchain-ai/agentevals | |
| 19 | [IBM Unitxt](https://github.com/IBM/unitxt) | 215 | 应用评测 | IBM/unitxt | |
| 20 | [KnowEval](https://github.com/knowflow-ai/KnowEval) | 55 | 应用评测 | knowflow-ai/KnowEval | |
| 21 | [TallyJudge](https://github.com/datawhalechina/tally-judge) | 1 | 应用评测 | datawhalechina/tally-judge | star 很少，不代表不能用，只说明关注度尚低 |

### 全目录排名（含编排框架、追踪平台与附录）

| 排名 | 名称 | Star | 目录分类 | 仓库 | 口径说明 |
|---:|---|---:|---|---|---|
| 1 | [LlamaIndex](https://github.com/run-llama/llama_index) | 53,144 | 内嵌评测器 | run-llama/llama_index | 全框架 star，不是评测模块 |
| 2 | [Langfuse](https://github.com/langfuse/langfuse) | 38,235 | 追踪+评测 | langfuse/langfuse | 开源核心平台全库 |
| 3 | [MLflow](https://github.com/mlflow/mlflow) | 29,092 | 追踪+评测 | mlflow/mlflow | 实验跟踪全库，不是单指 GenAI 评测 |
| 4 | [promptfoo](https://github.com/promptfoo/promptfoo) | 28,023 | 应用评测 | promptfoo/promptfoo | |
| 5 | [Haystack](https://github.com/deepset-ai/haystack) | 27,167 | 内嵌评测器 | deepset-ai/haystack | 全框架 star，不是评测模块 |
| 6 | [Opik](https://github.com/comet-ml/opik) | 23,571 | 追踪+评测 | comet-ml/opik | 追踪平台全库 |
| 7 | [DeepEval](https://github.com/confident-ai/deepeval) | 19,908 | 应用评测 | confident-ai/deepeval | |
| 8 | [OpenAI Evals](https://github.com/openai/evals) | 19,836 | 应用评测 | openai/evals | |
| 9 | [Ragas](https://github.com/vibrantlabsai/ragas) | 16,548 | 应用评测 | vibrantlabsai/ragas | |
| 10 | [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | 14,599 | 模型 harness | EleutherAI/lm-evaluation-harness | |
| 11 | [Arize Phoenix](https://github.com/Arize-ai/phoenix) | 12,550 | 非OSI附录 | Arize-ai/phoenix | ELv2，不进开源主表 |
| 12 | [Evidently](https://github.com/evidentlyai/evidently) | 8,099 | 应用评测 | evidentlyai/evidently | 含数据质量全库 |
| 13 | [OpenCompass](https://github.com/open-compass/opencompass) | 7,675 | 模型 harness | open-compass/opencompass | |
| 14 | [Giskard Checks](https://github.com/Giskard-AI/giskard-oss) | 5,991 | 应用评测 | Giskard-AI/giskard-oss | |
| 15 | [lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval) | 4,518 | 模型 harness | EvolvingLMMs-Lab/lmms-eval | |
| 16 | [TruLens](https://github.com/truera/trulens) | 3,716 | 追踪+评测 | truera/trulens | |
| 17 | [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) | 3,425 | 应用评测 | UKGovernmentBEIS/inspect_ai | |
| 18 | [HELM](https://github.com/stanford-crfm/helm) | 2,986 | 模型 harness | stanford-crfm/helm | |
| 19 | [Lighteval](https://github.com/huggingface/lighteval) | 2,596 | 模型 harness | huggingface/lighteval | |
| 20 | [UpTrain](https://github.com/uptrain-ai/uptrain) | 2,366 | 应用评测 | uptrain-ai/uptrain | 最近推送停在 2024-08 |
| 21 | [NVIDIA NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) | 1,390 | 模型 harness | NVIDIA-NeMo/Gym | |
| 22 | [OpenEvals](https://github.com/langchain-ai/openevals) | 1,263 | 应用评测 | langchain-ai/openevals | |
| 23 | [W&B Weave](https://github.com/wandb/weave) | 1,153 | 追踪+评测 | wandb/weave | 代码开源，使用常绑 W&B 账号 |
| 24 | [OpenJudge](https://github.com/agentscope-ai/OpenJudge) | 1,139 | 应用评测 | agentscope-ai/OpenJudge | |
| 25 | [autoevals](https://github.com/braintrustdata/autoevals) | 1,094 | 应用评测 | braintrustdata/autoevals | |
| 26 | [AgentEvals](https://github.com/langchain-ai/agentevals) | 767 | 应用评测 | langchain-ai/agentevals | |
| 27 | [NVIDIA NeMo Evaluator](https://github.com/NVIDIA-NeMo/Evaluator) | 367 | 退役/维护 | NVIDIA-NeMo/Evaluator | 维护期，计划 2026-12-30 归档 |
| 28 | [IBM Unitxt](https://github.com/IBM/unitxt) | 215 | 应用评测 | IBM/unitxt | |
| 29 | [KnowEval](https://github.com/knowflow-ai/KnowEval) | 55 | 应用评测 | knowflow-ai/KnowEval | |
| 30 | [TallyJudge](https://github.com/datawhalechina/tally-judge) | 1 | 应用评测 | datawhalechina/tally-judge | |

---

## 2. 开源应用评测框架（DeepEval 同类）

用来：**写测试或实验、定义指标（含 LLM-as-judge）、给应用 / RAG / Agent 输出打分**。

| 名称 | 文档 / 仓库 | 许可（已核） | 一句话用途 | 和邻近工具怎么区分 |
|---|---|---|---|---|
| **DeepEval** | [文档](https://deepeval.com/docs/getting-started) · [仓库](https://github.com/confident-ai/deepeval) | Apache-2.0；可选 [Confident AI](https://www.confident-ai.com) 云（开源核心） | 面向 LLM 应用的 Pytest 式评测：用例 + 指标 + 通过阈值 | 基准是「应用回归测试」；不是公开榜单 harness |
| **Ragas** | [文档](https://docs.ragas.io/en/stable/) · [仓库](https://github.com/explodinggradients/ragas)（组织现显示为 vibrantlabsai） | Apache-2.0 | 用指标、数据集与实验循环评估 LLM 应用 | 更偏 experiments / 指标迭代，不以 Pytest 断言为唯一入口 |
| **promptfoo** | [文档](https://www.promptfoo.dev/docs/intro/) · [仓库](https://github.com/promptfoo/promptfoo) | MIT | 声明式对比提示词 / 模型 / RAG，CLI 与 CI，含红队 | 配置驱动、多候选对照强；不是 Python 测试函数风格 |
| **Inspect AI** | [文档](https://inspect.aisi.org.uk/) · [仓库](https://github.com/UKGovernmentBEIS/inspect_ai) | MIT | Dataset + Solver/Agent + Scorer；工具调用、沙箱、模型评分 | 更像通用评测执行框架，适合有环境与轨迹的任务 |
| **OpenAI Evals（开源仓库）** | [README](https://raw.githubusercontent.com/openai/evals/main/README.md) · [仓库](https://github.com/openai/evals) | 框架代码见 MIT（`LICENSE.md`）；注册库内各数据集可能另有许可 | 评测模板 / registry + 自定义评测 | 勿与 OpenAI 托管 Dashboard 混为一谈 |
| **Giskard Checks（开源）** | [文档](https://docs.giskard.ai/oss/checks) · [仓库](https://github.com/Giskard-AI/giskard-oss) | Apache-2.0；另有 Hub 企业平台（开源核心） | scenario + check（规则或 LLM 裁判），pytest 友好，含红队扫描 | 与 DeepEval 同属「测试断言」路线，更强调安全扫描 |
| **UpTrain** | [文档](https://docs.uptrain.ai/getting-started/introduction) · [仓库](https://github.com/uptrain-ai/uptrain) | Apache-2.0 | 20+ 预置检查 + 自定义；可本地看板与根因分析 | 「一批数据 + 多项检查」；入口不是 Pytest |
| **OpenEvals** | [README](https://raw.githubusercontent.com/langchain-ai/openevals/main/README.md) · [仓库](https://github.com/langchain-ai/openevals) | MIT | LLM-as-judge 等现成评分器积木 | 轻量库；完整实验常接到 LangSmith 等平台 |
| **AgentEvals** | [仓库](https://github.com/langchain-ai/agentevals) | MIT | 智能体轨迹专用评分器（OpenEvals 姊妹库） | 只管 trajectory，不替代整套应用测试台 |
| **OpenJudge** | [文档](https://agentscope-ai.github.io/OpenJudge/) · [中文 README](https://raw.githubusercontent.com/agentscope-ai/OpenJudge/main/README_zh.md) · [仓库](https://github.com/agentscope-ai/OpenJudge) | Apache-2.0 | 面向 AI 应用的评分器库 + 批量评分，可生成场景标准 / 奖励信号 | 中文文档友好；突出 grader 与训练奖励衔接 |
| **TallyJudge** | [文档](https://datawhalechina.github.io/tally-judge/) · [仓库](https://github.com/datawhalechina/tally-judge) | Apache-2.0 | 本地规则 + 模型裁判；RAG / Agent / 多轮 / Text2SQL；CI 门禁 | 中文生态；文档说明与 Ragas 有渊源，勿当成换皮 DeepEval |
| **KnowEval** | [README](https://raw.githubusercontent.com/knowflow-ai/KnowEval/main/README.md) · [仓库](https://github.com/knowflow-ai/KnowEval) | Apache-2.0（代码与自写演示数据；第三方文档见各自 manifest） | **中文企业文档 RAG 端到端**评测：从原件解析到引用核对 | 不是通用单测库；专测「整条 RAG 链路」 |
| **Evidently（含 LLM 评测）** | [LLM 入门](https://docs.evidentlyai.com/quickstart_llm) · [仓库](https://github.com/evidentlyai/evidently) | Apache-2.0 | 文本 descriptor + 测试条件 + 报告；也可观测 | 兼有数据质量 / ML 观测传统，不单是 LLM 单测 |
| **IBM Unitxt** | [文档](https://www.unitxt.ai/en/latest/docs/introduction.html) · [仓库](https://github.com/IBM/unitxt) | Apache-2.0 | 模块化数据准备 + 指标（含 LLM 裁判），可接 HF / HELM / lm-eval | 偏可复用数据管线，弱在 Pytest 式应用断言 |
| **autoevals** | [仓库](https://github.com/braintrustdata/autoevals) | MIT | 常用自动评分器（可与 Braintrust SDK 或独立使用） | 评分器集合；Braintrust **云平台本身**见附录 |

**粗计数：** 上表开源应用评测相关条目 **15**（含 AgentEvals、autoevals、KnowEval）。

**若只记五个入口：** DeepEval 或 Giskard（测试断言）· Ragas 或 UpTrain（指标 / 实验）· promptfoo（配置化 CI）· Inspect（智能体 / 沙箱）· OpenJudge 或 TallyJudge / KnowEval（中文场景）。

---

## 3. 开源模型基准 harness

用来：**统一跑公开或自建题集、换模型后端、汇总分数**。可以跑 MMLU 一类基准，但 harness ≠ 基准本身。

| 名称 | 文档 / 仓库 | 许可（已核） | 一句话用途 | 备注 |
|---|---|---|---|---|
| **EleutherAI lm-evaluation-harness** | [README](https://raw.githubusercontent.com/EleutherAI/lm-evaluation-harness/main/README.md) · [仓库](https://github.com/EleutherAI/lm-evaluation-harness) | MIT | 少样本 / 多任务语言模型统一评测脚手架 | 学术与开源榜单里最常见执行器之一 |
| **Hugging Face Lighteval** | [文档](https://huggingface.co/docs/lighteval/index) · [仓库](https://github.com/huggingface/lighteval) | MIT | 多后端 LLM 评测；可接 Inspect 等 | 偏模型评测工具链 |
| **OpenCompass** | [文档](https://opencompass.readthedocs.io/en/latest/) · [仓库](https://github.com/open-compass/opencompass) | Apache-2.0 | 大模型 / 多模态一站式评测（配置驱动） | 中文生态重要入口 |
| **HELM** | [仓库](https://github.com/stanford-crfm/helm) | Apache-2.0 | Stanford CRFM 的整体性评测框架 | 更偏研究型多场景评测套件 |
| **lmms-eval** | [仓库](https://github.com/EvolvingLMMs-Lab/lmms-eval) | MIT（`LICENSE` 文件；部分任务可能另有数据许可） | 多模态（文 / 图 / 视频 / 音频）评测工具包 | 与 lm-eval 路线相邻，面向多模态 |
| **NVIDIA NeMo Gym** | [文档入口见 Evaluator 迁移说明](https://github.com/NVIDIA-NeMo/Evaluator) · [仓库](https://github.com/NVIDIA-NeMo/Gym) | Apache-2.0 | 在任务环境中跑智能体、评分并用于优化 / 训练 | NeMo Evaluator 的继任方向；更偏环境 + 训练闭环 |

**粗计数：** harness / 环境类开源条目 **6**。

---

## 4. 开源可观测 / 追踪，且确有评测能力

主线是 **trace / 实验**，但官方文档确认可以离线或在线打分。

| 名称 | 文档 / 仓库 | 许可（已核） | 评测能力摘要 | 开源形态 |
|---|---|---|---|---|
| **Opik（Comet）** | [评测概览](https://www.comet.com/docs/opik/evaluation/overview) · [仓库](https://github.com/comet-ml/opik) | Apache-2.0 | Test Suites（自然语言断言）+ Datasets & Metrics | 全平台可自托管；可选 Comet 云 |
| **Langfuse** | [评测概念](https://langfuse.com/docs/evaluation/core-concepts) · [仓库](https://github.com/langfuse/langfuse) | 核心 **MIT**；`ee/` 目录为企业许可（开源核心） | 数据集实验、LLM-as-judge、代码评测器、在线打分 | 自托管核心功能 MIT；企业增强需商业许可 |
| **TruLens** | [站点](https://www.trulens.org/) · [仓库](https://github.com/truera/trulens) | MIT | RAG triad、智能体工具 / 计划指标、自定义裁判 | 开源库；产品叙事强调追踪 + 评测 |
| **MLflow GenAI** | [Scorers](https://mlflow.org/docs/latest/genai/eval-monitor/scorers.md) · [仓库](https://github.com/mlflow/mlflow) | Apache-2.0 | `mlflow.genai.evaluate` + 内置 / 自定义裁判 | 以当前 GenAI API 为准（旧 LLM evaluate 路径有迁移说明） |
| **W&B Weave（工具包）** | [Evaluations](https://docs.coreweave.com/products/wandb/weave/guides/core-types/evaluations) · [仓库](https://github.com/wandb/weave) | Apache-2.0（仓库） | `Evaluation(dataset, scorers)` | 代码开源，但官方快速入门通常需要 W&B 账号 / API key，**实践上偏云绑定** |

**粗计数：** 上表 **5**（其中 Weave 使用体验强依赖 W&B）。

**Arize Phoenix** 可自托管且有完整评测模块，但仓库许可为 **Elastic License 2.0（非 OSI 开源）** → 见 §7。

---

## 5. 开源编排 / RAG 框架中的内嵌评测器

| 名称 | 文档 / 仓库 | 许可（已核） | 说明 |
|---|---|---|---|
| **LlamaIndex Evaluators** | [Evaluating](https://developers.llamaindex.ai/python/framework/module_guides/evaluating/) · [仓库](https://github.com/run-llama/llama_index) | MIT | 忠实度、相关性等模块；也可对接 Ragas / DeepEval 等 |
| **Haystack Evaluation** | [Evaluation](https://docs.haystack.deepset.ai/docs/evaluation) · [仓库](https://github.com/deepset-ai/haystack) | Apache-2.0 | 管道 / 组件级统计与模型裁判；可接 RagasEvaluator、DeepEvalEvaluator |

它们**不是**独立的通用应用单测产品；若你已经用该框架建管道，优先用内嵌评测器，而不是强行换栈。

---

## 6. 非开源主表：云厂商、闭源平台、源码可自托管但非 OSI

下列工具**可以**建评测，但不应与 §2–§5 混称为「开源框架主清单」。

| 名称 | 官方入口 | 为何放这里 |
|---|---|---|
| **Braintrust（云平台）** | [用代码跑实验](https://docs.braintrust.dev/evaluate/run-in-code) | 产品主线是托管实验 / 追踪；SDK / autoevals 另有开源许可，但平台本身不进开源主表 |
| **LangSmith** | [LLM-as-judge](https://docs.langchain.com/langsmith/llm-as-judge) | LangChain 生态托管追踪与实验；评测能力完整，非开源平台 |
| **Azure AI Evaluation SDK** | [Python 概述](https://learn.microsoft.com/en-us/python/api/overview/azure/ai-evaluation-readme?view=azure-python) | SDK 源码在 Azure SDK 单体仓中（整体 MIT），但质量 / 安全裁判与 AI Foundry / Azure OpenAI **强绑定账号与云服务** |
| **Google Vertex / Gen AI Evaluation** | [运行评测](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/run-evaluation) | 绑定 Google Cloud / Agent Platform |
| **Arize Phoenix** | [Evaluation](https://arize.com/docs/phoenix/evaluation/llm-evals) · [LICENSE](https://github.com/Arize-ai/phoenix/blob/main/LICENSE) | 源码公开、可自托管；许可为 **ELv2**，限制作为托管服务提供给第三方等——**不是 OSI 开源**，故不进主表 |
| **Deepchecks LLM Evaluation** | [产品站](https://deepchecks.com/) · [LLM SDK 文档](https://docs.deepchecks.com/llm-evaluation/stable/sdk/) | LLM 评测为独立产品 / 客户端路径；**tabular/NLP 的 AGPL 开源包不等于 LLM Eval 开源框架** |

---

## 7. 退役 / 维护期 / 明确排除

| 名称 | 状态与依据 | 处理 |
|---|---|---|
| **Patronus 评测平台** | [官方文档](https://docs.patronus.ai/docs) 写明平台、API、托管评测器与 SDK **已退役** | 不推荐新用 |
| **NVIDIA NeMo Evaluator** | [仓库 README](https://raw.githubusercontent.com/NVIDIA-NeMo/Evaluator/main/README.md)：维护模式，**2026-12-30 归档**；建议迁 **NeMo Gym** | 不进主推荐；继任见 §3 |
| **Deepchecks Testing（AGPL 开源包）** | 开源包面向 tabular / NLP / vision 校验，**不是** DeepEval 式 LLM 应用评测框架 | 排除出「LLM 应用评测」主表 |
| **基准题集 / 排行榜** | MMLU、SWE-bench、HELM 题集、Arena、C-Eval、CMMLU 等 | 只作为 harness 可能跑的「考卷」，不单列成框架 |

---

## 8. 覆盖缺口（诚实边界）

- 未穷尽所有垂直行业、企业内部评测栈、闭源商业套件。
- 未系统普查日韩欧小语种项目；中文侧目前核到 OpenJudge、TallyJudge、KnowEval、OpenCompass，**不保证完整**。
- 未核每项依赖的第三方数据集许可、中文裁判质量、默认隐私与费用。
- 未安装运行或同题对测；「支持模型裁判」≠「分数可信」。
- GitHub 星数、具体版本号一律不写（抽取结果也不可靠）。
- Weave 自托管边界、部分云 SDK 子包许可若与单体仓不一致，以你实际拉取的发行物 `LICENSE` 为准。
- `openai/evals` 的 GitHub license 字段显示 NOASSERTION，但 `LICENSE.md` 正文为 MIT；数据集目录另有许可说明，使用前请核对具体数据。

---

## 9. 最短阅读路径（≤10）

1. 本文 §1：先分清框架 / harness / 追踪 / 内嵌评测器。  
2. [DeepEval 快速入门](https://deepeval.com/docs/getting-started) 或 [Giskard Checks](https://docs.giskard.ai/oss/checks)：应用测试断言。  
3. [Ragas](https://docs.ragas.io/en/stable/)：指标与实验循环。  
4. [promptfoo](https://www.promptfoo.dev/docs/intro/)：配置化回归与 CI。  
5. [Inspect](https://inspect.aisi.org.uk/)：智能体与沙箱。  
6. [OpenJudge](https://agentscope-ai.github.io/OpenJudge/) 或 [TallyJudge](https://datawhalechina.github.io/tally-judge/)：中文应用评测。  
7. 若做企业文档 RAG 端到端：[KnowEval README](https://raw.githubusercontent.com/knowflow-ai/KnowEval/main/README.md)。  
8. 模型榜单执行器：[lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) 或 [OpenCompass](https://opencompass.readthedocs.io/en/latest/)。  
9. 已有追踪需求：[Opik 评测](https://www.comet.com/docs/opik/evaluation/overview) 或 [Langfuse 评测](https://langfuse.com/docs/evaluation/core-concepts)。  
10. 知识库里的 Inspect、lm-evaluation-harness 等工具入口：[corpus.md](../foundations/corpus.md)。

---

## 10. 结构速览（方便检索）

| 章节 | 大约收录 | 用途 |
|---|---|---|
| §2 应用评测框架 | ~15 个开源项目 | DeepEval 同类 |
| §3 模型 harness | ~6 | 跑公开题集 / 环境 |
| §4 追踪 + 评测 | ~5 | 轨迹上的评测 |
| §5 内嵌评测器 | 2 | 已在用某编排框架时 |
| §6–§7 附录与排除 | 云产品、ELv2、退役项 | 完整但不混进主表 |

**合计：** 开源主表（§2–§5，去重后）大约 **25+** 个可核对项目；再加附录中的云 / 源码可自托管非 OSI 项，构成这份「全面但不声称穷尽」的目录。
