# awesome-eval

**动态演化的评测环境指南** —— AI / 大语言模型 / 语言智能体评测（eval）与基准（benchmark）的学习资料汇总。

这里整理了评测的基础知识库、思想谱系、开源评测框架对比、关于 benchmark 的公开讨论、公司与应用评测实践，以及自动演化评测的论文与文章清单。各篇保留原来的写法与核验日期；论文、教材、课程和博客一律链接到官方来源，仓库不附带第三方 PDF、网页存档或讲义副本。

## 目录

### [foundations/](foundations/README.md) —— 评测知识库

| 文件 | 内容 |
| --- | --- |
| [汇总.md](foundations/汇总.md) | 中文入口：库里有什么、从哪里读起、建议怎么用 |
| [synthesis.md](foundations/synthesis.md) | 中文综合整理「评测如何成为一门问题」：历史脊梁、评测的作用、分歧、垂直领域、课程与教材 |
| [eval-page.md](foundations/eval-page.md) | 综合整理全文，附目录和可点击的来源清单 |
| [README.md](foundations/README.md) | 英文分类索引：历史、课程、15 篇核心论文、教材、实验室文章与 X 讨论、垂直领域 |
| [corpus.md](foundations/corpus.md) | 完整题录：出处、能回答的问题、版本与缺口 |
| [q1-knowledge-map.md](foundations/q1-knowledge-map.md) | 第一问：评测领域的知识地图（共识、底层概念、关键原则） |
| [q2-disagreements.md](foundations/q2-disagreements.md) | 第二问：专家尚未谈拢的四组主干分歧 |
| [q3-questions.md](foundations/q3-questions.md) | 第三问：十道暴露性测试题 |
| [x-public-posts.md](foundations/x-public-posts.md) | 另行收集的 X 公开讨论帖（实验室与研究者） |

### [people/](people/scholar-lineage.md) —— 思想谱系

| 文件 | 内容 |
| --- | --- |
| [scholar-lineage.md](people/scholar-lineage.md) | 评测领域的思想与研究群体地图：几条主干，而不是一棵树；附阅读顺序 |

### [frameworks/](frameworks/opensource-frameworks-catalog.md) —— 开源评测框架

| 文件 | 内容 |
| --- | --- |
| [deepeval-related.md](frameworks/deepeval-related.md) | DeepEval 同类评测框架工具地图（2026-12-01） |
| [deepeval-related-more.md](frameworks/deepeval-related-more.md) | DeepEval 同类框架补充清单（2026-12-05） |
| [opensource-frameworks-catalog.md](frameworks/opensource-frameworks-catalog.md) | 开源 LLM / Agent 评测框架与项目总目录，含许可与 star 快照（2026-12-05） |
| [framework-recommendation-for-data.md](frameworks/framework-recommendation-for-data.md) | 按数据形态选评测框架的建议（2026-12-02） |

### [discussions/](discussions/big-bench-blogs-and-discussions.md) —— 博客与讨论

| 文件 | 内容 |
| --- | --- |
| [big-bench-blogs-and-discussions.md](discussions/big-bench-blogs-and-discussions.md) | 「大 Bench 时代」相关博客、X 长文与讨论整理（2026-12-11） |


### [practices/](practices/company-and-app-eval-practices.md) —— 公司与应用评测实践

| 文件 | 内容 |
| --- | --- |
| [company-and-app-eval-practices.md](practices/company-and-app-eval-practices.md) | 数据公司与 Hamel Husain 这类应用评测公司，在 OCR、RAG、workflow、agent、trace 上怎么做评测（2026-12-11） |

### [evolving-evaluation/](evolving-evaluation/automatically-evolving-evaluation.md) —— 自动演化的评测

| 文件 | 内容 |
| --- | --- |
| [automatically-evolving-evaluation.md](evolving-evaluation/automatically-evolving-evaluation.md) | 以 CUA-SEE 为锚点的「自动演化的评测」论文与文章整理，按「什么在变」分类，附阅读顺序和总表（2026-12-11） |

## 建议阅读顺序

1. 先读 [foundations/汇总.md](foundations/汇总.md)，再顺着 [foundations/synthesis.md](foundations/synthesis.md) 建立地基。
2. 用三问检查理解：[知识地图](foundations/q1-knowledge-map.md) → [分歧](foundations/q2-disagreements.md) → [测试题](foundations/q3-questions.md)。
3. 想了解人物与传统，读 [people/scholar-lineage.md](people/scholar-lineage.md)。
4. 需要选工具时，看 [frameworks/](frameworks/opensource-frameworks-catalog.md) 下的框架地图与总目录。
5. 关注当前讨论与前沿，读 [discussions/](discussions/big-bench-blogs-and-discussions.md) 和 [evolving-evaluation/](evolving-evaluation/automatically-evolving-evaluation.md)。
6. 想看公司怎么做应用评测，读 [practices/company-and-app-eval-practices.md](practices/company-and-app-eval-practices.md)。

## 说明

- 本仓库会随着学习继续补充和更新，变更记录见 [CHANGELOG.md](CHANGELOG.md)。
- 文中标注为「作者观点」「预印本」或未独立复核的数字，请按原文的标注理解。
