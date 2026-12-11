# Eval and Benchmarks knowledge base

A source-grounded library for studying **AI / LLM / language-agent evaluation**. Scope: benchmarks, human evaluation, LLM-as-judge, agent and tool-use eval, validity, contamination, reliability, and leaderboard culture. Not a general ML theory course.

**阅读入口 / Start here:** 中文汇总见 [`汇总.md`](汇总.md)。若要先看这套材料如何串成一条主线，请先读 [`synthesis.md`](synthesis.md)（中文综合整理）。带完整目录和可点击来源的全文见 [`eval-page.md`](eval-page.md)。学习方法里已整理的三问见 [`q1-knowledge-map.md`](q1-knowledge-map.md)、[`q2-disagreements.md`](q2-disagreements.md)、[`q3-questions.md`](q3-questions.md)。下面各节仍是分类索引。

How this library was built: official catalogs, Crossref, DataCite, arXiv, ACL Anthology, and live URL checks. Papers and open books were downloaded only from official or author OA sources. Paywalled books are cited, not pirated. Industry blogs and X posts are **practitioner / public discussion**, not peer-reviewed substitutes for the papers.

Suggested reading order: start with [`synthesis.md`](synthesis.md) for the through-line, then section 1 for the historical spine, then 2 for what eval does in today's LLM and agent stacks, then 5 and 4 as the core library, then 3 and 6 for courses and current practice. Course pages and official slides were updated on 16 November 2026 (Asia/Shanghai) to include Fall 2026 offerings.

## 1. History of evaluation and benchmarks

A short spine, not a full narrative review. Read these in roughly this order.

1. Cranfield / TREC test collections and measures: [Manning, Raghavan, and Schütze, Ch. 8](https://doi.org/10.1017/cbo9780511809071) (author HTML currently down; see corpus); [Voorhees and Harman, 2005](https://mitpress.mit.edu/9780262220736/trec/) (paywalled, out of print); [Sanderson, 2010](https://doi.org/10.1561/1500000009) (paywalled).
2. Early NLP evaluation strategy: [Galliers and Spärck Jones, 1993 technical report](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-291.html) (open) and the 1996 Springer book (paywalled).
3. Automatic metrics for generation: [BLEU, 2002](https://doi.org/10.3115/1073083.1073135) then [Reiter, 2018, on BLEU's validity](https://doi.org/10.1162/coli_a_00322).
4. The multi-task NLU leaderboard era: [GLUE, ICLR 2019](https://arxiv.org/abs/1804.07461).
5. Exam-style LLM benchmarks: [MMLU, ICLR 2021](https://arxiv.org/abs/2009.03300).
6. Critiques of benchmarking culture (2020–2021): [Ethayarajh and Jurafsky](https://doi.org/10.18653/v1/2020.emnlp-main.393), [Bowman and Dahl](https://doi.org/10.18653/v1/2021.naacl-main.385), [Raji et al.](https://arxiv.org/abs/2111.15366), [Clark et al. on human eval](https://doi.org/10.18653/v1/2021.acl-long.565).
7. Holistic and preference-style LLM eval: [HELM, TMLR 2023](https://arxiv.org/abs/2211.09110); [Zheng et al., LLM-as-judge / Arena, NeurIPS 2023](https://doi.org/10.52202/075280-2020); LMSYS [Arena blog, May 2023](https://www.lmsys.org/blog/2023-05-03-arena/).
8. Contamination, agent eval, and leaderboard validity (2023–2026): [Sainz et al.](https://doi.org/10.18653/v1/2023.findings-emnlp.722), [LiveBench](https://arxiv.org/abs/2406.19314), [SWE-bench](https://arxiv.org/abs/2310.06770), [Wang et al. on unfair judges](https://doi.org/10.18653/v1/2024.acl-long.511), [The Leaderboard Illusion](https://doi.org/10.52202/085713-2620).

Full citations: [`corpus.md`](corpus.md).

## 2. What evaluation does for language models and agents

Eval is not only a leaderboard score. In the sources below it plays at least these roles:

- **Capability measurement.** Exam and task benchmarks (MMLU, HELM scenarios, SWE-bench, BrowseComp, LiveBench) are used to claim what a model or agent can do.
- **Preference and quality measurement.** Human votes (Arena), LLM-as-judge (MT-Bench, G-Eval, LangSmith judges), and reward-model evals stand in for open-ended quality.
- **Training and selection signal.** Preference data, unit tests, and graders are used to train or choose models, which is why contamination and Goodhart effects matter (Sainz, Bowman and Dahl, AIMS Ch. 10–11, OpenAI's SWE-Bench Pro audit).
- **Safety and deployment control.** Preparedness and frontier-safety frameworks treat evals as gates, not just marketing numbers (OpenAI Preparedness Framework, DeepMind Frontier Safety Framework, Anthropic behavioral evals / Bloom).
- **Product and process control for agents.** Traces, threads, offline versus online evals, and outcome checks (did the flight actually get booked?) are how agent developers decide whether to ship (Anthropic "Demystifying evals," LangSmith posts, Berkeley agent-eval lecture).

Read first for this angle: Jurafsky and Martin Ch. 1.9 and 8; AIMS Ch. 1, 5, and 10; Zheng et al.; Jimenez et al.; Anthropic's agent-eval post; OpenAI's coding-eval audit.

## 3. Courses

Dedicated measurement/evaluation courses are listed first, then Fall 2026 courses with a substantial eval module, then single lectures in broader NLP or LLM courses. Official URLs were rechecked on 16 November 2026 (Asia/Shanghai).

| Course | Institution | What it covers | Official URL |
| --- | --- | --- | --- |
| CS321M AI Measurement Science, Spring 2026 | Stanford (Koyejo, Truong, staff) | Validity, reliability, IRT, judges, leaderboards, governance | [cs321m](https://web.stanford.edu/class/cs321m/) / [syllabus](https://docs.google.com/document/d/1sE6VC7BZ0QK9gF8zD2904CJy-GRebW0dg3p0oi4jGEs) |
| 11-801 Quantitative Evaluation of Language Technologies, Fall 2026 | CMU (Fernando Diaz) | Measurement and experimentation, offline and online, validity, LLM-as-judge, harnesses | [course](https://841.io/courses/11-801/2026F/) |
| PH.140.850 Six Ideas in AI Evaluation, First Term 2026 | Johns Hopkins Bloomberg SPH (Yiqun T. Chen) | Prediction eval, benchmarks, model-generated labels, shift, study design | [course](https://yiqunchen.github.io/ph140850_2026/) / [syllabus PDF](https://yiqunchen.github.io/assets/pdf/ph140850_2026_syllabus.pdf) |
| CS329Z Engineering AI Agents, Fall 2026, eval lectures | Stanford | Benchmark design, Terminal-Bench, LLM-as-judge, eval infrastructure | [course](https://cs329z.stanford.edu/) / [L13](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf) / [L15](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf) / [L10](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf) |
| 6.S978 AI Engineering, Fall 2026, Lecture 7 | MIT | Evaluating AI systems (slides public; Panopto recordings require login) | [schedule](https://ai-eng.oasys-lab.org/schedule.html) / [slides](https://ai-eng.oasys-lab.org/materials/lecture-07.pdf) |
| 6.S950 Agency with AI, Fall 2026, Lectures 8–9 | MIT | AI as generator and judge; evals as experimental design | [syllabus](https://agencyai.mit.edu/syllabus/) |
| CS224N / Ling284, Winter 2026, Lecture 11 | Stanford | Benchmarking and evaluation (MMLU, HELM, AlpacaEval) | [course](https://web.stanford.edu/class/cs224n/) / [slides](https://web.stanford.edu/class/cs224n/slides_w26/cs224n-2026-lecture11-evaluation.pdf) |
| CS336 Language Modeling from Scratch, Lecture 12 | Stanford (staff include Liang, Hashimoto) | Evaluation lecture by Percy Liang (6 May 2026); in-site viewer opens, no stable official PDF | [cs336.stanford.edu](https://cs336.stanford.edu/) |
| Advanced NLP (LTI 11-711), Spring 2026, Lecture 13 | CMU (Sean Welleck) | Evaluation techniques and benchmarks | [course](https://cmu-l3.github.io/anlp-spring2026/) / [slides](https://cmu-l3.github.io/anlp-spring2026/static_files/anlp-s2026-13-evaluation.pdf) |
| CS294/194-196 Agentic AI, Fall 2025, Agent Evaluation lecture | UC Berkeley (Dawn Song et al.) | Evaluating LLM agents | [course](https://rdi.berkeley.edu/agentic-ai/f25) / [slides](https://rdi.berkeley.edu/agentic-ai/slides/LLM%20Agent%20Evaluations%20%26%20Project%20Overview.pdf) |
| CS 489, Fall 2026, Lecture 14 | University of Waterloo (Freda Shi) | Evaluation and benchmarking | [syllabus](https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/syllabus.html) / [slides](https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/slides/lect14.pdf) |
| CS 394E Contemporary Topics in LLMs, Fall 2026 | KAUST (Marco Canini) | One lecture on evaluating LLMs and agents | [course](https://sands.kaust.edu.sa/classes/CS394E/F26/) / [slides](https://sands.kaust.edu.sa/classes/CS394E/F26/files/slides/09-evaluating-llms-and-agents.pdf) |
| AACL/IJCNLP 2026 tutorial on measurement science | Truong, Wang, Corona, Koyejo | Measurement science for LM evaluation | [Anthology](https://aclanthology.org/2026.aacl-tutorials.3/) |
| CRFM HELM announcement and living benchmark | Stanford CRFM | Project write-up and public HELM site | [announcement](https://crfm.stanford.edu/2022/11/17/helm.html), [helm](https://crfm.stanford.edu/helm/) |

No official MIT subject page that is solely an evaluation course was found. The 11-801 textbook notes and lecture slides were not posted on the public course page. CS321M lecture recordings were not found as public files; the 6.S978 Panopto links require login. Details: [`corpus.md`](corpus.md).

## 4. Classic and field-defining papers (15)

All 15 have a verified DOI and/or a looked-up arXiv id. PDFs are official OA.

| # | Paper | Year | Identifier |
| --- | --- | --- | --- |
| 1 | Papineni et al., BLEU | 2002 | [10.3115/1073083.1073135](https://doi.org/10.3115/1073083.1073135) |
| 2 | Reiter, Validity of BLEU | 2018 | [10.1162/coli_a_00322](https://doi.org/10.1162/coli_a_00322) |
| 3 | Wang et al., GLUE (ICLR 2019) | 2019 | [arXiv:1804.07461](https://arxiv.org/abs/1804.07461) |
| 4 | Hendrycks et al., MMLU | 2021 | [arXiv:2009.03300](https://arxiv.org/abs/2009.03300) |
| 5 | Liang et al., HELM | 2023 | [arXiv:2211.09110](https://arxiv.org/abs/2211.09110) |
| 6 | Bowman and Dahl, Fix Benchmarking in NLU | 2021 | [10.18653/v1/2021.naacl-main.385](https://doi.org/10.18653/v1/2021.naacl-main.385) |
| 7 | Raji et al., Everything in the Whole Wide World Benchmark | 2021 | [arXiv:2111.15366](https://arxiv.org/abs/2111.15366) |
| 8 | Ethayarajh and Jurafsky, Utility is in the Eye of the User | 2020 | [10.18653/v1/2020.emnlp-main.393](https://doi.org/10.18653/v1/2020.emnlp-main.393) |
| 9 | Clark et al., All That's 'Human' Is Not Gold | 2021 | [10.18653/v1/2021.acl-long.565](https://doi.org/10.18653/v1/2021.acl-long.565) |
| 10 | Zheng et al., LLM-as-a-Judge / MT-Bench / Arena | 2023 | [10.52202/075280-2020](https://doi.org/10.52202/075280-2020) |
| 11 | Wang et al., LLMs are not Fair Evaluators | 2024 | [10.18653/v1/2024.acl-long.511](https://doi.org/10.18653/v1/2024.acl-long.511) |
| 12 | Sainz et al., Need to Measure LLM Data Contamination | 2023 | [10.18653/v1/2023.findings-emnlp.722](https://doi.org/10.18653/v1/2023.findings-emnlp.722) |
| 13 | White et al., LiveBench (ICLR 2025) | 2025 | [arXiv:2406.19314](https://arxiv.org/abs/2406.19314) |
| 14 | Jimenez et al., SWE-bench | 2024 | [arXiv:2310.06770](https://arxiv.org/abs/2310.06770) |
| 15 | Singh et al., The Leaderboard Illusion | 2025 | [10.52202/085713-2620](https://doi.org/10.52202/085713-2620) |

## 5. Textbooks and book-length sources

| Source | Kind | Access | Official URL |
| --- | --- | --- | --- |
| Manning, Raghavan, Schütze, *Introduction to Information Retrieval*, 2008, Ch. 8 | True textbook | Publisher catalog; official author HTML was down on 16 Nov 2026 | [DOI](https://doi.org/10.1017/cbo9780511809071) |
| Jurafsky and Martin, *Speech and Language Processing*, 3rd ed. draft, 19 Aug 2026 | True textbook (living draft) | Official open PDF | [slp3](https://web.stanford.edu/~jurafsky/slp3/) |
| Spärck Jones and Galliers, 1996 (Springer, paywalled); Galliers and Spärck Jones 1993 report (open) | Classic monograph + OA predecessor | Report HTML + `.ps.gz` (official `.pdf` 404) | [Springer](https://link.springer.com/book/10.1007/BFb0027470), [TR-291](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-291.html) |
| Voorhees and Harman, *TREC*, MIT Press, 2005 | Edited volume | Official catalog; out of print; no OA full text | [MIT Press](https://mitpress.mit.edu/9780262220736/trec/) |
| Sanderson, test-collection evaluation survey, 2010 | Book-length FnT monograph | Paywalled via DOI | [DOI](https://doi.org/10.1561/1500000009) |
| Truong and Koyejo, *AI Measurement Science*, 2026 | True course textbook | Preferred Stanford textbook URL 404; GitHub Pages HTML and official PDF work | [GitHub Pages](https://sangttruong.github.io/aims/), [PDF](https://sangttruong.github.io/aims/AI-Measurement-Science.pdf) |

## 6. Industry blogs, lab posts, and X / Twitter

Practitioner writing and public discussion. Use them to see how labs and tool-builders actually run evals; do not treat them as peer-reviewed results. Full annotations are in [`corpus.md`](corpus.md) (section "Industry blogs and public writing") and [`x-public-posts.md`](x-public-posts.md).

### Blogs and official lab posts

**OpenAI** (pages confirmed; HTML 403 to the local crawler, so URL-only): [SimpleQA](https://openai.com/index/introducing-simpleqa/), [BrowseComp](https://openai.com/index/browsecomp/), [HealthBench](https://openai.com/index/healthbench/), [Preparedness Framework update](https://openai.com/index/updating-our-preparedness-framework/), [Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/) (SWE-Bench Pro audit, July 2026), plus [simple-evals](https://github.com/openai/simple-evals/).

**Anthropic:** [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents); [Bloom](https://www.anthropic.com/research/bloom); [alignment auditing agents](https://alignment.anthropic.com/2025/automated-auditing/); [Claude's constitution](https://www.anthropic.com/news/claudes-constitution) and [Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback).

**Hugging Face:** [Let's talk about LLM evaluation](https://huggingface.co/blog/clefourrier/llm-evaluation); [Open LLM Leaderboard / MMLU](https://huggingface.co/blog/open-llm-leaderboard-mmlu); [DROP deep dive](https://huggingface.co/blog/open-llm-leaderboard-drop); [foundation models as labelers](https://huggingface.co/blog/open-llm-leaderboard-rlhf); [leaderboard retirement](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard/discussions/1135); [Evaluation Guidebook PDF](https://openevals-evaluation-guidebook.hf.space/the-llm-evaluation-guidebook.pdf).

**LangChain / LangSmith:** [Common questions about agent evals](https://www.langchain.com/blog/common-questions-about-agent-evals); [multi-turn evals](https://www.langchain.com/blog/insights-agent-multiturn-evals-langsmith); [readiness checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist).

**Other labs:** LMSYS [Arena, 2023](https://www.lmsys.org/blog/2023-05-03-arena/) and [2024 policy](https://www.lmsys.org/blog/2024-03-01-policy/); DeepMind [Frontier Safety Framework](https://deepmind.google/blog/introducing-the-frontier-safety-framework/); EleutherAI [lm-evaluation-harness README](https://github.com/EleutherAI/lm-evaluation-harness); Ai2 [olmo-eval](https://allenai.org/blog/olmo-eval) (URL only, 403); Scale [SEAL Leaderboards](https://scale.com/blog/leaderboard) (company post, contrast case).

### X / Twitter

Curated public posts by Percy Liang (HELM), Anthropic, Arena.ai, Hugging Face, Sayash Kapoor, Nathan Lambert, Philipp Schmid, and OpenAI: [`x-public-posts.md`](x-public-posts.md). These are public discussion, not a substitute for the papers in section 4.


## 7. Vertical-domain model, agent, and harness evaluation

A supplement to the general history above. The organizing question is whether a score is measuring the **model** (domain exams and professional knowledge), the **agent** (tools, workflows, and outcomes in a domain), or the **harness** (scaffolding, settings, and eval infrastructure). Full citations and preprint flags: [`corpus.md`](corpus.md) (section "Vertical-domain evaluation"). The Chinese synthesis is in [`synthesis.md`](synthesis.md) §5.

**Model layer.** Medicine: [MedQA](https://doi.org/10.3390/app11146421), [MultiMedQA / Med-PaLM](https://doi.org/10.1038/s41586-023-06291-2), [Med-PaLM 2](https://doi.org/10.1038/s41591-024-03423-7), and the [HealthBench](https://arxiv.org/abs/2505.08775) preprint plus the [OpenAI page](https://openai.com/index/healthbench/) (URL only, 403). Law: [LegalBench](https://doi.org/10.52202/075280-1915). Finance: [FinQA](https://doi.org/10.18653/v1/2021.emnlp-main.300), [PIXIU](https://doi.org/10.52202/075280-1454), [FinBen](https://doi.org/10.52202/079017-3033). Science: [SciCode](https://doi.org/10.52202/079017-0963); [LAB-Bench](https://arxiv.org/abs/2407.10362) (preprint). 

**Agent layer.** Medicine: [MedAgentBench](https://doi.org/10.1056/AIdbp2500144). Law: [LegalAgentBench](https://doi.org/10.18653/v1/2025.acl-long.116). Finance: [Finance Agent Benchmark](https://arxiv.org/abs/2508.00828) (preprint; includes an explicit agentic harness). Science: [PaperBench](https://arxiv.org/abs/2504.01848) (preprint; [OpenAI page](https://openai.com/index/paperbench/) URL only) and [FrontierPhysics](https://arxiv.org/abs/2611.06910) (preprint, 4 Nov 2026). Software engineering is already in the core library as [SWE-bench](https://arxiv.org/abs/2310.06770); extensions are [SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/) (URL only), [SWE-Bench Pro](https://arxiv.org/abs/2509.16941) (preprint; read with the July 2026 audit), and [SWE-bench Live](https://arxiv.org/abs/2505.23419) (preprint). Cross-domain tool-and-policy agents: [τ-bench](https://arxiv.org/abs/2406.12045) (ICLR 2025; no Crossref DOI found) and [τ²-bench](https://arxiv.org/abs/2506.07982) (preprint).

**Harness layer.** [Lessons from the Trenches](https://arxiv.org/abs/2405.14782) (preprint, from the lm-evaluation-harness authors); [Renze and Guven on sampling temperature](https://doi.org/10.18653/v1/2024.findings-emnlp.432) (in their MCQA setting, 0.0–1.0 was not statistically significant); [Blackwell et al. on score uncertainty](https://arxiv.org/abs/2410.03492) (preprint). Tooling: EleutherAI [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness), Hugging Face lighteval, and UK AISI / Meridian Labs [Inspect](https://inspect.aisi.org.uk/). Hugging Face's MMLU and DROP posts already in section 6 show that implementation details move leaderboard numbers.

Aviation and other verticals were not added: no comparable, verifiable literature line was retrieved.

## Directory map

```
foundations/
  README.md               ← this index
  汇总.md                  ← Chinese overview of the library
  synthesis.md            ← Chinese synthesis (reading entry point)
  eval-page.md            ← synthesis plus clickable source catalogs
  q1-knowledge-map.md     ← first learning question: the knowledge map
  q2-disagreements.md     ← second learning question: unresolved disagreements
  q3-questions.md         ← third learning question: ten exposure questions
  corpus.md               ← full bibliographic corpus (citations, roles, gaps)
  x-public-posts.md       ← curated public X posts
```

Papers, books, course pages, slides, and lab posts are linked to their official sources in the indexes above; copies of those files are not stored in this repo.
