# DeepEval 同类评测框架：工具地图

核验日期：2026-12-01（中国标准时间，UTC+8）。依据本次读取的官方 README / 文档；不是安装实测或性能排名。

**你找的是“应用评测框架”，此前的材料确实漏掉了这一层。** DeepEval 是 Confident AI 团队构建的开源 LLM 评测框架，用来给问答、RAG（检索增强生成）、智能体等系统编写和运行可重复测试。“学者谱系”回答思想从哪里来，基准清单回答考什么，而这里回答用什么软件执行、评分和做回归测试。本地知识库已有 Inspect、lm-evaluation-harness、Lighteval 入口，但还没有系统整理 DeepEval 这一类应用测试工具。

## 1. DeepEval 小画像

一手来源：[仓库](https://github.com/confident-ai/deepeval)、[README 原文](https://raw.githubusercontent.com/confident-ai/deepeval/main/README.md)、[官方快速入门](https://deepeval.com/docs/getting-started)。

- **谁维护**：仓库位于 Confident AI 组织，README 作者栏写明由 Confident AI 创始团队构建。
- **是什么**：README 将它类比为专门用于 LLM 应用单元测试的 Pytest。典型流程是：准备输入与实际输出等测试数据 → 选择指标 → 设定通过阈值 → 执行测试。
- **怎样用**：Python 示例使用 `LLMTestCase`、`GEval`、`assert_test`，以 `deepeval test run` 执行，融入测试流程。本次官方入门也有 TypeScript/Vitest 示例，因此不能说它“仅支持 Python”。
- **评什么**：黑盒应用的最终回答、RAG、多轮对话、智能体完整行动轨迹，以及工具调用、检索、子智能体交接等内部步骤。
- **怎样评分**：包括 G-Eval 等 LLM-as-judge（让另一个模型按规则打分），也有统计或其他 NLP 方法；并非所有指标都是模型裁判。
- **本地运行不等于离线**：Confident AI 云平台可选；但如果配置远端裁判模型，数据仍会发给相应供应商，并可能产生调用费用。
- **与 MMLU 的区别**：MMLU 是基准题集/任务设定，DeepEval 是组织用例、执行评分、判断是否通过的软件。前者像考卷，后者像能接不同考卷与评分规则的测试台。

## 2. 强相关：实际执行或评分的应用评测工具

下面按主要工作流归类，不是官方替代关系或准确率排名。

| 工具与官方来源 | 用来做什么 | 与 DeepEval 的关系 / 区别 |
|---|---|---|
| **Ragas** · [官方文档](https://docs.ragas.io/en/stable/) | 用指标、数据集和实验循环系统评估 LLM 应用，支持 LLM 驱动指标和自定义指标。 | **优先对照**：同属应用质量评估库；当前文档更强调 experiments 与指标迭代，不以 Pytest 式断言为主要入口，也不能只当成 RAG 单一用途工具。 |
| **promptfoo** · [官方入门](https://www.promptfoo.dev/docs/intro/) | 声明式用例、自动评分、提示词/模型/RAG 对比，可走 CLI、库和 CI/CD，也提供红队测试。 | **优先对照**：同样适合回归测试，更突出配置驱动、对照实验及安全扫描，而不是 Python 测试函数风格。 |
| **Inspect AI** · [官方文档](https://inspect.aisi.org.uk/) | 将 Dataset、Solver/Agent、Scorer 组合为评测，支持工具调用、模型评分及沙箱执行。 | **智能体方向重点看**：同样真正运行并评分，但更像通用评测执行框架，尤其适合有动作、环境和轨迹的任务，而非只是现成应用指标库。 |
| **OpenAI Evals（开源仓库）** · [README](https://raw.githubusercontent.com/openai/evals/main/README.md) / [仓库](https://github.com/openai/evals) | 提供已有评测注册库及自定义评测，支持自己的数据和模型评分模板。 | 功能上相关，更突出 eval 模板与 registry；README 现同时指向托管 Dashboard。这里说的是开源仓库，不能与托管服务混称，也未据此判断它是当下最佳新项目起点。 |

**如果先看三个：Ragas、promptfoo、Inspect AI。** 给现有应用加“回答合格才通过”的测试先学 DeepEval；指标与实验循环对照 Ragas；配置化批量对比并接 CI 看 promptfoo；让智能体在环境里行动后再评分看 Inspect。

## 3. 相关但不同：模型基准执行 harness

Harness 可理解为把模型、题集、推理和评分接起来的“执行脚手架”。它与 framework 并不互斥；这里按主要工作流区分，不是绝对技术边界。

| 工具与官方来源 | 主要用途 | 为什么单列 |
|---|---|---|
| **EleutherAI lm-evaluation-harness** · [官方 README](https://raw.githubusercontent.com/EleutherAI/lm-evaluation-harness/main/README.md) | 统一运行多种语言模型评测任务，支持任务配置、模型后端和指标扩展。 | 更侧重模型跨题集的可比评测，不以业务应用单元测试为中心。 |
| **Hugging Face Lighteval** · [官方文档](https://huggingface.co/docs/lighteval/index) | 多后端模型评测、任务与指标定制、逐样本分析。 | 更偏模型评测工具链；本次文档也将 Inspect 列为后端，说明工具可以组合使用。 |
| **OpenCompass** · [官方文档](https://opencompass.readthedocs.io/en/latest/) | 大语言模型与多模态模型评测，提供模型/数据集配置、任务执行、结果汇总和裁判评分。 | 中文生态值得补上的工具；主要入口是模型与数据集评测配置，而非 DeepEval 式应用测试断言。 |

不要把基准题集或排行榜当成可直接替代 DeepEval 的软件包；框架收录某个基准，也不意味着框架本身就是那套基准。

## 4. 邻近路线：追踪 + 评测

**[TruLens](https://www.trulens.org/)** 有实质评测能力，不只是看板：官方提供 RAG 的 groundedness（回答是否有依据）、context relevance（检索内容是否相关）、answer relevance（回答是否切题），以及智能体工具与计划相关评分、自定义 Python/模型裁判、按数据集执行评测。它与 DeepEval 有明显重叠，但当前入口更突出在 trace/span（运行轨迹及步骤）上定位失败、评分、比较版本，因此单列为“追踪 + 评测”，不称为完全同型的克隆。

## 5. 核验边界与未覆盖项

- 上述工具均在本次读取了官方页面；DeepEval 同时核对 README 与快速入门。部分 GitHub 页面抽取只返回简介，关键能力因此改用官方文档或 raw README 核验，不采用抽取结果中的星数。
- [Giskard 旧文档](https://docs.giskard.ai/en/stable/) 可以打开，但明确标注不再更新；尚未完成新版文档与当前产品边界核验，因此没有把旧版能力当成当前推荐依据。
- 未全面检索商业追踪平台、企业内部评测栈、垂直行业工具或所有中文/非英语项目；这不是全球完整清单。
- 未安装运行、做同题对测，也未核验各工具的中文裁判质量、费用、隐私默认值或维护响应速度。“支持模型裁判”不等于“分数可信”，仍需用自己的失败样本和人工标注校准。

## 6. 最短阅读路径

1. [DeepEval 快速入门](https://deepeval.com/docs/getting-started)：理解“用例 + 指标 + 通过阈值”。
2. [Ragas 文档](https://docs.ragas.io/en/stable/)：对照实验循环和指标组织方式。
3. [promptfoo 入门](https://www.promptfoo.dev/docs/intro/)：看配置驱动的提示词/模型回归对比。
4. [Inspect 入门](https://inspect.aisi.org.uk/)：把评测对象从最终文本扩展到会使用工具的智能体。
5. 再看 [lm-evaluation-harness 官方 README](https://github.com/EleutherAI/lm-evaluation-harness)、[Inspect 官网](https://inspect.aisi.org.uk/)，以及知识库题录 [corpus.md](../foundations/corpus.md) 里的 Hugging Face 工具入口。
