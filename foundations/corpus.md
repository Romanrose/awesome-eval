# A source-grounded corpus for AI and LLM evaluation

This corpus is a reading library for AI system evaluation, with emphasis on large language models and language agents: benchmarks, human evaluation, LLM-as-judge, agent and tool-use evaluation, validity, contamination, reliability, and leaderboard culture. It does not cover general machine-learning theory except where that theory underpins evaluation (metrics, experimental design, and measurement). The set is meant to be fed into later study, not to answer study questions here.

Four of the six book-length sources are true textbooks or textbook drafts (Manning, Raghavan, and Schütze; Jurafsky and Martin; Truong and Koyejo) or a classic evaluation monograph (Spärck Jones and Galliers). The remaining two are a field-defining edited volume on TREC evaluation (Voorhees and Harman) and a book-length Foundations and Trends survey of test-collection evaluation (Sanderson). LLM evaluation still has few conventional textbooks, so this mix is intentional.

## Textbooks and book-length sources

### 1. Introduction to Information Retrieval (true textbook)

Christopher D. Manning, Prabhakar Raghavan, and Hinrich Schütze. *Introduction to Information Retrieval*. Cambridge University Press, 2008. ISBN 9780521865715. [DOI](https://doi.org/10.1017/cbo9780511809071). Publisher page: [Cambridge University Press](https://www.cambridge.org/highereducation/books/introduction-to-information-retrieval/669D108D20F556C5C30957D63B5AB65C).

This is the standard IR textbook whose evaluation chapter still underpins test-collection methodology (precision, recall, MAP, nDCG, and significance testing) for later NLP and LLM benchmarks. Read Chapter 8, "Evaluation in information retrieval."

The authors have long offered a free HTML edition at [https://nlp.stanford.edu/IR-book/](https://nlp.stanford.edu/IR-book/) (the domain [informationretrieval.org](https://informationretrieval.org/) redirects there). On 16 November 2026 (Asia/Shanghai) that official site failed to serve (TLS errors and HTTP 500), so no local copy is stored. Use the Cambridge catalog if the author site remains down. Do not use unofficial PDFs.

### 2. Speech and Language Processing, 3rd ed. draft (true textbook, living draft)

Daniel Jurafsky and James H. Martin. *Speech and Language Processing*. 3rd edition draft, 19 August 2026. Official page: [https://web.stanford.edu/~jurafsky/slp3/](https://web.stanford.edu/~jurafsky/slp3/). There is no DOI for this living draft. The last formally published edition is the 2nd edition (Pearson, 2009).

This is the standard NLP textbook that now includes LLM-era evaluation. Priority sections: Chapter 1.9, "Evaluating Large Language Models" (benchmarks, contamination, perplexity, LLM-as-judge, safety); Chapter 4.9, "Evaluation: Precision, Recall, F-measure"; Chapter 8.1.2 and 8.4.3 on evaluating instruction-tuned and preference-aligned models; Chapter 11.2 and 11.6 on IR and QA evaluation (including MAP); Chapter 13.6, "MT Evaluation."

Legal open PDF: official draft [ed3book_aug26.pdf](https://web.stanford.edu/~jurafsky/slp3/ed3book_aug26.pdf).

### 3. Evaluating Natural Language Processing Systems (classic monograph)

Karen Sparck Jones and Julia R. Galliers. *Evaluating Natural Language Processing Systems: An Analysis and Review*. Lecture Notes in Artificial Intelligence 1083. Springer, 1996 (copyright 1995). Softcover ISBN 3-540-61309-9 / 978-3-540-61309-1. [DOI](https://doi.org/10.1007/BFb0027470). Official page: [Springer](https://link.springer.com/book/10.1007/BFb0027470). Crossref lists this book record under 2009 with no authors, which appears to be later ebook registration; contemporary reviews and library catalogs give 1996.

This is the classic book-length treatment of NLP evaluation strategy: task and setting, test collections versus checking collections, and why generic "system evaluation" is hard. Read the framework chapters (Part 1) and the methodological close (Part 3).

The Springer volume is paywalled. A legal open predecessor is the 1993 Cambridge technical report on which the book is based: J. R. Galliers and K. Spärck Jones, *Evaluating natural language processing systems*, UCAM-CL-TR-291, February 1993, [DOI](https://doi.org/10.48456/tr-291), official page [https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-291.html](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-291.html). The official download is PostScript (`UCAM-CL-TR-291.ps.gz`); the `.pdf` path on that server returned 404.

### 4. TREC: Experiment and Evaluation in Information Retrieval (edited volume)

Ellen M. Voorhees and Donna K. Harman, eds. *TREC: Experiment and Evaluation in Information Retrieval*. MIT Press, 2 September 2005. ISBN 9780262220736. Official catalog: [https://mitpress.mit.edu/9780262220736/trec/](https://mitpress.mit.edu/9780262220736/trec/). No DOI was found in Crossref. The catalog lists the hardcover as out of print.

This is NIST's official book-length distillation of TREC: how shared test collections, pooling, and standardized measures became the experimental standard that later NLP and LLM leaderboards still inherit. Read Part I on history, test collections, and retrieval methodology. Track chapters on question answering are the closest bridge to later language-system eval.

The full volume is not legally available as a free PDF. Individual author chapters sometimes appear on personal pages; this corpus does not assemble those into a substitute copy.

### 5. Test Collection Based Evaluation of Information Retrieval Systems (book-length survey)

Mark Sanderson. "Test Collection Based Evaluation of Information Retrieval Systems." *Foundations and Trends in Information Retrieval* 4(4): 247–375, 2010. [DOI](https://doi.org/10.1561/1500000009). Now published under Emerald (the original Now Publishers monograph).

This is the standard long survey of Cranfield/TREC-style evaluation: measures, statistical significance, and later critiques of test-collection validity. It is the book-length companion to Manning Chapter 8 and the TREC volume, and it is still the place to learn why a shared collection plus a metric is not automatically a valid measurement.

The article is paywalled. No official author PDF was located. Use the DOI or a library copy. Not stored locally.

### 6. AI Measurement Science (true course textbook, 2026)

Sang T. Truong and Sanmi Koyejo. *AI Measurement Science*. Stanford, 2026 (preface dated 7 September 2026). The authors' preferred URL, [https://aimslab.stanford.edu/textbook/](https://aimslab.stanford.edu/textbook/), redirected to [https://aims.stanford.edu/textbook/](https://aims.stanford.edu/textbook/) and still returned HTTP 404 on 16 November 2026 (Asia/Shanghai). A working legal HTML edition and official PDF are on GitHub Pages: [https://sangttruong.github.io/aims/](https://sangttruong.github.io/aims/) and [https://sangttruong.github.io/aims/AI-Measurement-Science.pdf](https://sangttruong.github.io/aims/AI-Measurement-Science.pdf) (340 pages; last-modified 7 September 2026). Source: [https://github.com/aims-foundations/aims](https://github.com/aims-foundations/aims) (redirects to [https://github.com/sangttruong/aims](https://github.com/sangttruong/aims)). No DOI. The PDF colophon says “© 2025 Stanford University / All rights reserved,” while `license.qmd` in the repository claims CC BY-NC 4.0 and the repo `LICENSE` file is titled for a different work; treat the copy as the authors’ public reading edition, for study only.

This is the textbook for Stanford CS321M and the closest thing the field now has to a dedicated evaluation textbook. It treats evaluation as inference about latent properties, not as a score on a dataset. The authors mark three chapters as essential for every reader: 1 Validity, 2 Data, and 3 Models; then a methods track (4 Learning, 5 Reliability, 6 Efficiency, 9 Intervention) and a strategy/governance track (10 Ecosystem, 11 Design, 12 Application).

## Research papers

The set mixes seminal method or benchmark papers, later contestations, and 2023–2026 work on LLM-as-judge, contamination, agent evaluation, and leaderboard validity. After the first sweep, related work was checked backward from HELM, Zheng et al., and Bowman and Dahl (references in those papers and their follow-on literature), and forward through later critiques such as *The Leaderboard Illusion* and LiveBench.

### 1. Papineni, Roukos, Ward, and Zhu (2002)

Kishore Papineni, Salim Roukos, Todd Ward, and Wei-Jing Zhu. "Bleu: a Method for Automatic Evaluation of Machine Translation." In *Proceedings of the 40th Annual Meeting of the Association for Computational Linguistics*, pages 311–318, 2002. [DOI](https://doi.org/10.3115/1073083.1073135). Official OA: [ACL Anthology](https://aclanthology.org/P02-1040/) / [PDF](https://aclanthology.org/P02-1040.pdf).

This paper established the automatic n-gram overlap metric that, for two decades, stood in for human evaluation and still shapes how people think about "a single number for generation quality."

### 2. Reiter (2018)

Ehud Reiter. "A Structured Review of the Validity of BLEU." *Computational Linguistics* 44(3): 393–401, 2018. [DOI](https://doi.org/10.1162/coli_a_00322). Official OA: [ACL Anthology](https://aclanthology.org/J18-3002/) / [PDF](https://aclanthology.org/J18-3002.pdf).

This is the later validity-theoretic contestation of BLEU: it asks whether the metric measures the construct people claim, not merely whether it correlates with some human scores. Callison-Burch, Osborne, and Koehn (2006), the earlier empirical critique, has no registered DOI or arXiv id and is noted under Gaps.

### 3. Wang, Singh, Michael, Hill, Levy, and Bowman (2019)

Alex Wang, Amanpreet Singh, Julian Michael, Felix Hill, Omer Levy, and Samuel R. Bowman. "GLUE: A Multi-Task Benchmark and Analysis Platform for Natural Language Understanding." ICLR 2019. arXiv:[1804.07461](https://arxiv.org/abs/1804.07461). [DOI](https://doi.org/10.48550/arXiv.1804.07461). Official OA: [arXiv PDF](https://arxiv.org/pdf/1804.07461).

This is the paper that made the multi-task NLU leaderboard the default way to claim general language understanding. A three-page workshop version also appeared at BlackboxNLP 2018 ([DOI](https://doi.org/10.18653/v1/w18-5446)); the ICLR / arXiv paper is the canonical full text.

### 4. Hendrycks, Burns, Basart, Zou, Mazeika, Song, and Steinhardt (2021)

Dan Hendrycks, Collin Burns, Steven Basart, Andy Zou, Mantas Mazeika, Dawn Song, and Jacob Steinhardt. "Measuring Massive Multitask Language Understanding." ICLR 2021. arXiv:[2009.03300](https://arxiv.org/abs/2009.03300). [DOI](https://doi.org/10.48550/arXiv.2009.03300). Official OA: [arXiv PDF](https://arxiv.org/pdf/2009.03300).

MMLU became the de facto exam-style benchmark for LLM world knowledge and is the object of later contamination and validity debates.

### 5. Liang, Bommasani, Lee, et al. (2023)

Percy Liang, Rishi Bommasani, Tony Lee, et al. (50 authors; official TMLR author list is in the [CRFM citation file](https://github.com/stanford-crfm/helm/blob/main/CITATION.bib)). "Holistic Evaluation of Language Models." *Transactions on Machine Learning Research*, 2023. arXiv:[2211.09110](https://arxiv.org/abs/2211.09110). [DOI](https://doi.org/10.48550/arXiv.2211.09110). OpenReview: [iO4LZibEqW](https://openreview.net/forum?id=iO4LZibEqW). Official OA: [arXiv PDF](https://arxiv.org/pdf/2211.09110).

HELM is the landmark "evaluate LMs as a system, with many scenarios and many metrics, under standardized conditions" paper, and the living benchmark at [CRFM](https://crfm.stanford.edu/helm/). A short 2023 *Annals of the New York Academy of Sciences* piece by Bommasani, Liang, and Lee ([DOI](https://doi.org/10.1111/nyas.15007)) is a later overview, not this full paper.

### 6. Bowman and Dahl (2021)

Samuel R. Bowman and George Dahl. "What Will it Take to Fix Benchmarking in Natural Language Understanding?" In *Proceedings of NAACL-HLT 2021*, pages 4843–4855. [DOI](https://doi.org/10.18653/v1/2021.naacl-main.385). Official OA: [Anthology PDF](https://aclanthology.org/2021.naacl-main.385.pdf).

This is the agenda-setting critique of NLU benchmark design: construct validity, dataset quality, and why bigger leaderboards would not by themselves fix evaluation.

### 7. Raji, Bender, Paullada, Denton, and Hanna (2021)

Inioluwa Deborah Raji, Emily M. Bender, Amandalynne Paullada, Emily Denton, and Alex Hanna. "AI and the Everything in the Whole Wide World Benchmark." NeurIPS 2021 Datasets and Benchmarks Track. arXiv:[2111.15366](https://arxiv.org/abs/2111.15366). [DOI](https://doi.org/10.48550/arXiv.2111.15366). Official OA: [arXiv PDF](https://arxiv.org/pdf/2111.15366) and [NeurIPS proceedings PDF](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/file/084b6fbb10729ed4da8c3d3f5a3ae7c9-Paper-round2.pdf).

This paper argues that "general AI" benchmarks are a category error: a single leaderboard cannot stand in for every possible use and every possible harm.

### 8. Ethayarajh and Jurafsky (2020)

Kawin Ethayarajh and Dan Jurafsky. "Utility is in the Eye of the User: A Critique of NLP Leaderboards." In *Proceedings of EMNLP 2020*, pages 4846–4853. [DOI](https://doi.org/10.18653/v1/2020.emnlp-main.393). Official OA: [Anthology PDF](https://aclanthology.org/2020.emnlp-main.393.pdf).

This is the critique that leaderboards optimize a narrow notion of performance rather than user utility, and that reporting a single ranking hides the tradeoffs that matter in deployment.

### 9. Clark, August, Serrano, Haduong, Gururangan, and Smith (2021)

Elizabeth Clark, Tal August, Sofia Serrano, Nikita Haduong, Suchin Gururangan, and Noah A. Smith. "All That's 'Human' Is Not Gold: Evaluating Human Evaluation of Generated Text." In *Proceedings of ACL-IJCNLP 2021*, pages 7282–7296. [DOI](https://doi.org/10.18653/v1/2021.acl-long.565). Official OA: [Anthology PDF](https://aclanthology.org/2021.acl-long.565.pdf).

This paper shows that common human-evaluation protocols for generated text fail in the LM era: crowd judgments are not a gold standard just because they are human.

### 10. Zheng, Chiang, Sheng, et al. (2023)

Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric Xing, Hao Zhang, Joseph Gonzalez, and Ion Stoica. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." In *Advances in Neural Information Processing Systems 36*, pages 46595–46623, 2023. [DOI](https://doi.org/10.52202/075280-2020). arXiv:[2306.05685](https://arxiv.org/abs/2306.05685). Official OA: [arXiv PDF](https://arxiv.org/pdf/2306.05685) and [NeurIPS PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf).

This is the paper that established LLM-as-judge, MT-Bench, and Chatbot Arena as the practical stack for preference-style LLM evaluation, including early documentation of judge biases.

### 11. Wang, Li, Chen, et al. (2024)

Peiyi Wang, Lei Li, Liang Chen, Zefan Cai, Dawei Zhu, Binghuai Lin, Yunbo Cao, Lingpeng Kong, Qi Liu, Tianyu Liu, and Zhifang Sui. "Large Language Models are not Fair Evaluators." In *Proceedings of ACL 2024*, pages 9440–9450. [DOI](https://doi.org/10.18653/v1/2024.acl-long.511). arXiv:[2305.17926](https://arxiv.org/abs/2305.17926). Official OA: [Anthology PDF](https://aclanthology.org/2024.acl-long.511.pdf).

This is the direct contestation of LLM-as-judge reliability, documenting position and other systematic biases that can overturn rankings.

### 12. Sainz, Campos, García-Ferrero, Etxaniz, de Lacalle, and Agirre (2023)

Oscar Sainz, Jon Campos, Iker García-Ferrero, Julen Etxaniz, Oier Lopez de Lacalle, and Eneko Agirre. "NLP Evaluation in trouble: On the Need to Measure LLM Data Contamination for each Benchmark." In *Findings of EMNLP 2023*, pages 10776–10787. [DOI](https://doi.org/10.18653/v1/2023.findings-emnlp.722). Official OA: [Anthology PDF](https://aclanthology.org/2023.findings-emnlp.722.pdf).

This paper made the field's contamination problem operational: contamination has to be measured per benchmark, not waved away as a general training-data issue.

### 13. White, Dooley, Roberts, et al. (2025)

Colin White, Samuel Dooley, Manley Roberts, Arka Pal, Ben Feuer, Siddhartha Jain, Ravid Shwartz-Ziv, Neel Jain, Khalid Saifullah, Sreemanti Dey, Shubh-Agrawal, Sandeep Singh Sandha, Siddartha Naidu, Chinmay Hegde, Yann LeCun, Tom Goldstein, Willie Neiswanger, and Micah Goldblum. "LiveBench: A Challenging, Contamination-Limited LLM Benchmark." ICLR 2025 Spotlight. arXiv:[2406.19314](https://arxiv.org/abs/2406.19314). [DOI](https://doi.org/10.48550/arXiv.2406.19314). Official OA: [arXiv PDF](https://arxiv.org/pdf/2406.19314).

LiveBench is the constructive reply to contamination: a frequently updated benchmark that tries to stay ahead of training-data leakage rather than only detecting it after the fact.

### 14. Jimenez, Yang, Wettig, Yao, Pei, Press, and Narasimhan (2024)

Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, and Karthik Narasimhan. "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" ICLR 2024. arXiv:[2310.06770](https://arxiv.org/abs/2310.06770). [DOI](https://doi.org/10.48550/arXiv.2310.06770). Official OA: [arXiv PDF](https://arxiv.org/pdf/2310.06770) and [ICLR PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/edac78c3e300629acfe6cbe9ca88fb84-Paper-Conference.pdf).

SWE-bench became the standard agentic coding evaluation: real GitHub issues, executable tests, and a leaderboard culture of its own, later audited and extended (Verified, Pro, Live).

### 15. Singh, Nan, Wang, et al. (2025)

Shivalika Singh, Yiyang Nan, Alex Wang, Daniel Dsouza, Sayash Kapoor, Ahmet Üstün, Sanmi Koyejo, Yuntian Deng, Shayne Longpre, Noah Smith, Beyza Ermis, Marzieh Fadaee, and Sara Hooker. "The Leaderboard Illusion." In *Advances in Neural Information Processing Systems 38*, pages 86910–86964, 2025. [DOI](https://doi.org/10.52202/085713-2620). arXiv:[2504.20879](https://arxiv.org/abs/2504.20879). Official OA: [arXiv PDF](https://arxiv.org/pdf/2504.20879).

This is the major 2025 contestation of Chatbot Arena and leaderboard validity: private testing, data access, and selective disclosure can make a public ranking look more definitive than it is. Author names above follow the NeurIPS ## Lecture and course materials

Only currently reachable official pages or files are listed. Offerings were rechecked and expanded on 16 November 2026 (Asia/Shanghai). Stanford CS336 is included because it is a requested core LLM course; its evaluation lecture is now listed on the course page, but a stable official PDF was still not available.

1. **Stanford CS321M: AI Measurement Science** (Spring 2026; 30 March–10 June 2026). Instructors: Sanmi Koyejo, Sang Truong, and staff. Course: [https://web.stanford.edu/class/cs321m/](https://web.stanford.edu/class/cs321m/). Public syllabus: [Google Doc](https://docs.google.com/document/d/1sE6VC7BZ0QK9gF8zD2904CJy-GRebW0dg3p0oi4jGEs). Covers validity and reliability, IRT and Bradley-Terry models, LLM-as-judge noise, agentic measurement, leaderboard incentives, and governance. Textbook: AIMS (working edition [https://sangttruong.github.io/aims/](https://sangttruong.github.io/aims/); the course page's aimslab.stanford.edu link 404s). No public lecture recordings were found. A paid Stanford Online listing existed but was not open for enrollment when checked.

2. **CMU 11-801: Quantitative Evaluation of Language Technologies**, Fall 2026 (25 August–December 2026), instructor Fernando Diaz. Course: [https://841.io/courses/11-801/2026F/](https://841.io/courses/11-801/2026F/). A full dedicated evaluation course covering measurement and experimentation in offline and online settings, including constructs, validity and reliability, LLM-as-a-judge, sequence/ranking/multi-turn metrics, dataset construction, hypothesis testing, and a guest session on evaluation harnesses. The listed textbook is *Notes on Quantitative Evaluation of Language Technologies* (2024), linked from the syllabus to [https://www.cs.cmu.edu/~starlight/quanteval-book/](https://www.cs.cmu.edu/~starlight/quanteval-book/), which redirects to a CMU Shibboleth login. Rechecked on 16 November 2026 (Asia/Shanghai): no public PDF, lecture slides, recordings, homework, or scribe notes were posted; guessed earlier offering URLs under `https://841.io/courses/11-801/` returned 404 or an empty parent page; no public GitHub repository for these notes was found. Diaz’s public code ([pref_eval](https://github.com/diazf/pref_eval), [expeval](https://github.com/diazf/expeval)) concerns ranking evaluation and is not a substitute for the opening lectures. Thematically closest public readings for lectures 2–3 are AIMS chapters 1 and 5, plus the [AACL 2026 measurement-science tutorial](https://aclanthology.org/2026.aacl-tutorials.3/); these are not the 11-801 notes.

3. **Johns Hopkins Bloomberg School of Public Health PH.140.850: Six Ideas in AI Evaluation**, First Term 2026, instructor Yiqun T. Chen. Course: [https://yiqunchen.github.io/ph140850_2026/](https://yiqunchen.github.io/ph140850_2026/). Syllabus: [PDF](https://yiqunchen.github.io/assets/pdf/ph140850_2026_syllabus.pdf). A short course on prediction evaluation, benchmarks, model-generated labels, distribution shift, study design, and subgroup performance, aimed at what a score does and does not imply for deployment.

4. **Stanford CS329Z: Engineering AI Agents**, Fall 2026. Course: [https://cs329z.stanford.edu/](https://cs329z.stanford.edu/). Evaluation-focused meetings: 26 October, Terminal-Bench guest lecture, [lecture10.pdf](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf); 4 November, evaluation fundamentals and benchmark design, [lecture13.pdf](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf); 11 November, LLM-as-judge and evaluation infrastructure, [lecture15.pdf](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf). Public homework repository: [https://github.com/cs329z/assignment2-harness](https://github.com/cs329z/assignment2-harness). Lecture videos were posted through 14 October when checked; the evaluation meetings had public slides but no public video.

5. **MIT 6.S978: Engineering AI Systems and Agents**, Fall 2026, Lecture 7, "Evaluating AI Systems" (21 October 2026). Schedule: [https://ai-eng.oasys-lab.org/schedule.html](https://ai-eng.oasys-lab.org/schedule.html). Slides: [lecture-07.pdf](https://ai-eng.oasys-lab.org/materials/lecture-07.pdf). This is an evaluation module inside an AI-engineering course, not a standalone eval subject. The linked Panopto recordings redirect to an MIT login page.

6. **MIT 6.S950: Agency with AI**, Fall 2026, Lectures 8–9 (AI as generator and judge; evals as experimental design). Syllabus: [https://agencyai.mit.edu/syllabus/](https://agencyai.mit.edu/syllabus/). The syllabus is public; a complete public slide pack for these lectures was not verified as a stable file.

7. **Stanford CS224N / Ling284: NLP with Deep Learning**, Winter 2026, Lecture 11, "Benchmarking and Evaluation" (10 February 2026). Course: [https://web.stanford.edu/class/cs224n/](https://web.stanford.edu/class/cs224n/). Slides: [cs224n-2026-lecture11-evaluation.pdf](https://web.stanford.edu/class/cs224n/slides_w26/cs224n-2026-lecture11-evaluation.pdf). Suggested readings include MMLU, HELM, and AlpacaEval. A file named `lecture12-evaluation.pdf` also exists on the server but is not what the current schedule links.

8. **Stanford CS336: Language Modeling from Scratch**. Course: [https://cs336.stanford.edu/](https://cs336.stanford.edu/). The course page names Percy Liang and Tatsunori Hashimoto among the staff, and lists Lecture 12, "Evaluation [Percy]," for 6 May 2026. The in-site lecture viewer at `/lectures/?trace=lecture_12` returned HTTP 200, but [lecture_12.pdf](https://github.com/stanford-cs336/lectures/blob/main/lecture_12.pdf) in the public lectures repository still returned 404, so no official lecture PDF is stored. (Course page refetched 16 November 2026.)

9. **CMU Advanced NLP (LTI 11-711), Spring 2026**, Lecture 13, "Evaluation Techniques," instructor Sean Welleck. Course: [https://cmu-l3.github.io/anlp-spring2026/](https://cmu-l3.github.io/anlp-spring2026/). Slides: [anlp-s2026-13-evaluation.pdf](https://cmu-l3.github.io/anlp-spring2026/static_files/anlp-s2026-13-evaluation.pdf). Covers loss-based versus task-based evaluation, benchmark design, and automatic and human evaluation.

10. **UC Berkeley CS294/194-196: Agentic AI**, Fall 2025, Agent Evaluation lecture (6 October 2025), organized by Dawn Song and guests. Course: [https://rdi.berkeley.edu/agentic-ai/f25](https://rdi.berkeley.edu/agentic-ai/f25). Slides: [LLM Agent Evaluations & Project Overview.pdf](https://rdi.berkeley.edu/agentic-ai/slides/LLM%20Agent%20Evaluations%20%26%20Project%20Overview.pdf). Covers how to evaluate LLM agents, with pointers to SWE-bench, browsing benchmarks, and statistical error bars. A Fall 2026 successor page was not found when rechecked.

11. **University of Waterloo CS 489: Introduction to Natural Language Processing**, Fall 2026, Lecture 14, "Evaluation and Benchmarking," instructor Freda Shi (10 November 2026). Syllabus: [https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/syllabus.html](https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/syllabus.html). Slides: [lect14.pdf](https://cs.uwaterloo.ca/~fhs/teaching/wat-cs489-f26/slides/lect14.pdf).

12. **KAUST CS 394E: Contemporary Topics in LLMs**, Fall 2026, instructor Marco Canini, lecture "Evaluating LLMs and Agents." Course: [https://sands.kaust.edu.sa/classes/CS394E/F26/](https://sands.kaust.edu.sa/classes/CS394E/F26/). Slides: [09-evaluating-llms-and-agents.pdf](https://sands.kaust.edu.sa/classes/CS394E/F26/files/slides/09-evaluating-llms-and-agents.pdf).

13. **AACL/IJCNLP 2026 tutorial: "A Tutorial on Measurement Science for Language Model Evaluation."** Sang T. Truong, Serena Lutong Wang, Rodolfo Corona, and Sanmi Koyejo. Hengqin, November 2026. [DOI](https://doi.org/10.18653/2026.aacl-tutorials.3). Official: [ACL Anthology](https://aclanthology.org/2026.aacl-tutorials.3/) / [PDF](https://aclanthology.org/2026.aacl-tutorials.3.pdf). A short tutorial abstract that accompanies the AIMS / CS321M measurement-science line.

14. **Stanford CRFM, "Holistic Evaluation of Language Models"** announcement and living benchmark, 17 November 2022. [https://crfm.stanford.edu/2022/11/17/helm.html](https://crfm.stanford.edu/2022/11/17/helm.html) and [https://crfm.stanford.edu/helm/](https://crfm.stanford.edu/helm/). Percy's lab write-up of the HELM project, plus the public leaderboard site.

t, plus the public leaderboard site.

## Industry blogs and public writing

These are practitioner sources, not peer-reviewed papers. Official URLs are the record; local HTML or PDF is stored only when the official page was successfully retrieved.

### OpenAI

Official pages returned HTTP 403 to this environment's crawler, so they are indexed by URL only (pages were confirmed reachable via a separate fetch).

- [Introducing SimpleQA](https://openai.com/index/introducing-simpleqa/) (30 October 2024). Open factuality benchmark of short, verifiable questions, including a discussion of grading and calibration.
- [BrowseComp: a benchmark for browsing agents](https://openai.com/index/browsecomp/) (10 April 2025). Hard-to-find, easy-to-verify browsing tasks, with an explicit contamination canary and a discussion of persistence versus brute force.
- [Introducing HealthBench](https://openai.com/index/healthbench/) (12 May 2025). Physician-written rubric evaluation of realistic health conversations, graded with a model-based judge.
- [Our updated Preparedness Framework](https://openai.com/index/updating-our-preparedness-framework/) (15 April 2025). How OpenAI claims to measure and gate high-risk capabilities (evaluations as a deployment control, not just a leaderboard).
- [Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/) (8 July 2026). An audit arguing that a large fraction of SWE-Bench Pro tasks are broken, and retracting an earlier recommendation to adopt that benchmark.
- Toolkit (not a blog, but the official eval code): [openai/simple-evals](https://github.com/openai/simple-evals/) and the older [openai/evals](https://github.com/openai/evals) collection.

### Anthropic

- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (9 January 2026). Engineering post on tasks, trials, graders, transcripts, outcomes, and harnesses for multi-turn agents. The `/research/` path served the same page.
- [Introducing Bloom: an open source tool for automated behavioral evaluations](https://www.anthropic.com/research/bloom) (19 December 2025). Agentic generation of behavioral eval suites.
- [Building and evaluating alignment auditing agents](https://alignment.anthropic.com/2025/automated-auditing/) (24 July 2025). How Anthropic evaluates agents that themselves build and run alignment evals.
- [Claude's constitution](https://www.anthropic.com/news/claudes-constitution) (9 May 2023) and the [Constitutional AI research page](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback). How principles are used as the evaluation/supervision signal in RLAIF.

### Hugging Face

- [Let's talk about LLM evaluation](https://huggingface.co/blog/clefourrier/llm-evaluation), Clémentine Fourrier. A practitioner overview from the Open LLM Leaderboard team.
- [What's going on with the Open LLM Leaderboard?](https://huggingface.co/blog/open-llm-leaderboard-mmlu). On MMLU implementation details and why leaderboard numbers move.
- [Open LLM Leaderboard: DROP deep dive](https://huggingface.co/blog/open-llm-leaderboard-drop). A case study in metric and implementation sensitivity.
- [Can foundation models label data like humans?](https://huggingface.co/blog/open-llm-leaderboard-rlhf). On using models as annotators, adjacent to LLM-as-judge.
- [End of the Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard/discussions/1135) (13 March 2025), official retirement note by clefourrier.
- [The LLM Evaluation Guidebook](https://github.com/huggingface/evaluation-guidebook) and the official PDF [guidebook](https://openevals-evaluation-guidebook.hf.space/the-llm-evaluation-guidebook.pdf).
- Tooling: [lighteval](https://github.com/huggingface/lighteval) (current) and the older [evaluate](https://huggingface.co/docs/evaluate/index) library (no longer the default).

### LangChain / LangSmith

- [The Most Common Questions About Agent Evals, Answered](https://www.langchain.com/blog/common-questions-about-agent-evals) (15 October 2026). Offline versus online evals, code graders versus LLM judges, traces and threads.
- [Improve agent quality with Insights Agent and Multi-turn Evals](https://www.langchain.com/blog/insights-agent-multiturn-evals-langsmith) (23 October 2025). Thread-level evaluation of complete agent conversations.
- [Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist) (27 March 2026). A practical checklist from traces to datasets.

### LMSYS / LM Arena, DeepMind, AI2, EleutherAI, Scale

- LMSYS, [Chatbot Arena: Benchmarking LLMs in the Wild with Elo Ratings](https://www.lmsys.org/blog/2023-05-03-arena/) (3 May 2023). The original public write-up of Arena.
- LMSYS, [LMSYS Chatbot Arena: Live and Community-Driven LLM Evaluation](https://www.lmsys.org/blog/2024-03-01-policy/) (1 March 2024). Policy and process around a live leaderboard.
- Google DeepMind, [Introducing the Frontier Safety Framework](https://deepmind.google/blog/introducing-the-frontier-safety-framework/). Early-warning evaluations as a governance mechanism.
- Ai2, [olmo-eval: An evaluation workbench for the model development loop](https://allenai.org/blog/olmo-eval) (12 June 2026). Builds on the OLMES standard; the official page returned 403 to the crawler, so it is URL-only here.
- EleutherAI, [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) README, the open-source harness behind many academic and HF evaluations.
- Scale AI, [SEAL Leaderboards](https://scale.com/blog/leaderboard). A company leaderboard post about private expert evaluation; included as a contrast case, not as an independent academic source.

## X / Twitter (public discussion, not peer review)

Curated from full-archive search of lab accounts and high-signal researchers. Engagement is not a quality proof; it is only a filter against noise. Dates below are converted to Asia/Shanghai (UTC+8). Full list with one-line roles: [`x-public-posts.md`](x-public-posts.md).

- [Percy Liang, 18 November 2022, 00:04](https://x.com/percyliang/status/1593273921880543232): announces HELM as a multi-scenario, multi-metric transparency project.
- [Percy Liang, 4 January 2023, 04:31](https://x.com/percyliang/status/1610373246477819904): HELM v0.2, 34 models, 42 scenarios, 7 metrics.
- [Anthropic, 10 January 2026, 02:39](https://x.com/AnthropicAI/status/2009696515061911674): launches the "Demystifying evals for AI agents" engineering post (2,692 likes at retrieval).
- [Anthropic, 25 July 2025, 01:22](https://x.com/AnthropicAI/status/1948433512157114402): alignment-auditing agents used on Claude 4 evaluations.
- [Arena.ai, 10 November 2023, 05:53](https://x.com/arena/status/1722734132298707408): clarifies that Arena rankings come from human votes, not GPT-4-as-judge.
- [Arena.ai, 23 June 2026, 03:25](https://x.com/arena/status/2069139753971384770): describes Arena as a living, continuously refreshed leaderboard.
- [Hugging Face, 5 February 2026, 23:29](https://x.com/huggingface/status/2019433129241403473): announces Community Evals and benchmark repositories after the Open LLM Leaderboard retirement.
- [Sayash Kapoor, 3 July 2024, 00:51](https://x.com/sayashk/status/1808181779603546259): argues that agent evaluations lack the standardization that HELM and lm-eval-harness provided for LLM evals (Kapoor later coauthors *The Leaderboard Illusion*).
- [Nathan Lambert, 28 October 2024, 07:40](https://x.com/natolambert/status/1850684066841940061): on the need for a better reward-model evaluation ecosystem as on-policy RL returns.
- [Philipp Schmid, 5 March 2024, 23:03](https://x.com/_philschmid/status/1765030290429239608): on the Open LLM Leaderboard and the tooling that became lighteval.
- [OpenAI, 21 December 2024, 03:16](https://x.com/OpenAI/status/1870186519841124611): o3 results on "challenging frontier evals," including ARC-AGI. Product-announcement context; listed only for how labs publicly frame evals.

## Vertical-domain evaluation (model, agent, and harness)

This section supplements the original 15-paper core with domain-specific model, agent, and harness evaluation. Published venue records were checked in Crossref. arXiv-only items are flagged as preprints. Official OA links are given for each item unless noted.

### Medicine and healthcare

- Di Jin, Eileen Pan, Nassim Oufattole, Wei-Hung Weng, Hanyi Fang, and Peter Szolovits. "What Disease Does This Patient Have? A Large-Scale Open Domain Question Answering Dataset from Medical Exams." *Applied Sciences* 11(14): 6421, 2021. [DOI](https://doi.org/10.3390/app11146421). Official page: [MDPI](https://www.mdpi.com/2076-3417/11/14/6421). Model-layer medical exam QA (US and Chinese licensing-style questions).
- Karan Singhal, Shekoofeh Azizi, Tao Tu, et al. "Large language models encode clinical knowledge." *Nature* 620: 172–180, 12 July 2023. [DOI](https://doi.org/10.1038/s41586-023-06291-2) (CC BY 4.0). Official: [Nature](https://www.nature.com/articles/s41586-023-06291-2). Introduces MultiMedQA (including MedQA, MedMCQA, PubMedQA, MMLU clinical topics, and HealthSearchQA) and a human evaluation framework; reports Med-PaLM.
- Karan Singhal, Tao Tu, Juraj Gottweis, et al. "Toward expert-level medical question answering with large language models." *Nature Medicine*, 8 January 2025. [DOI](https://doi.org/10.1038/s41591-024-03423-7) (CC BY-NC-ND 4.0). Official: [Nature Medicine](https://www.nature.com/articles/s41591-024-03423-7). Continues the MultiMedQA / Med-PaLM 2 exam-style line.
- Rahul K. Arora, Jason Wei, Rebecca Soskin Hicks, Preston Bowman, Joaquin Quiñonero-Candela, Foivos Tsimpourlas, Michael Sharman, Meghan Shah, Andrea Vallone, Alex Beutel, Johannes Heidecke, and Karan Singhal. "HealthBench: Evaluating Large Language Models Towards Improved Human Health." arXiv:[2505.08775](https://arxiv.org/abs/2505.08775), 13 May 2025. **Preprint.** Official blog: [Introducing HealthBench](https://openai.com/index/healthbench/) (12 May 2025; HTML 403 to the local crawler, URL only). Rubric evaluation of 5,000 multi-turn health conversations with physician-written criteria.
- Yixing Jiang, Kameron C. Black, Gloria Geng, Danny Park, James Zou, Andrew Y. Ng, and Jonathan H. Chen. "MedAgentBench: A Virtual EHR Environment to Benchmark Medical LLM Agents." *NEJM AI*, 2025. [DOI](https://doi.org/10.1056/AIdbp2500144). Official: [NEJM AI](https://ai.nejm.org/doi/10.1056/AIdbp2500144). arXiv OA: [2501.14654](https://arxiv.org/abs/2501.14654). Project: [stanfordmlgroup](https://stanfordmlgroup.github.io/projects/medagentbench/). Agent-layer evaluation in a FHIR-compliant virtual EHR (300 physician-written tasks).

### Law

- Neel Guha, Julian Nyarko, Daniel E. Ho, Christopher Ré, et al. "LegalBench: A Collaboratively Built Benchmark for Measuring Legal Reasoning in Large Language Models." *Advances in Neural Information Processing Systems 36*, 2023. [DOI](https://doi.org/10.52202/075280-1915). arXiv OA: [2308.11462](https://arxiv.org/abs/2308.11462). Model-layer legal reasoning: 162 expert-authored tasks across six types of legal reasoning.
- Haitao Li, Junjie Chen, Jingli Yang, Qingyao Ai, Wei Jia, Youfeng Liu, Kai Lin, Yueyue Wu, Guozhi Yuan, Yiran Hu, Wuyue Wang, Yiqun Liu, and Minlie Huang. "LegalAgentBench: Evaluating LLM Agents in Legal Domain." In *Proceedings of the 63rd Annual Meeting of the ACL (Volume 1: Long Papers)*, pages 2322–2344, 2025. [DOI](https://doi.org/10.18653/v1/2025.acl-long.116). Official OA: [Anthology](https://aclanthology.org/2025.acl-long.116/). Agent-layer evaluation in the Chinese legal domain (17 corpora, 37 tools, 300 tasks).

### Finance

- Zhiyu Chen, Wenhu Chen, Charese Smiley, et al. "FinQA: A Dataset of Numerical Reasoning over Financial Data." In *Proceedings of EMNLP 2021*, pages 3697–3711. [DOI](https://doi.org/10.18653/v1/2021.emnlp-main.300). Official OA: [Anthology](https://aclanthology.org/2021.emnlp-main.300/).
- Qianqian Xie, Weiguang Han, Xiao Zhang, Yanzhao Lai, Min Peng, Alejandro Lopez-Lira, and others. "PIXIU: A Comprehensive Benchmark, Instruction Dataset and Large Language Model for Finance." *Advances in Neural Information Processing Systems 36*, 2023. [DOI](https://doi.org/10.52202/075280-1454). arXiv OA: [2306.05443](https://arxiv.org/abs/2306.05443).
- Qianqian Xie, Weiguang Han, Zhengyu Chen, et al. "FinBen: A Holistic Financial Benchmark for Large Language Models." *Advances in Neural Information Processing Systems 37*, 2024. [DOI](https://doi.org/10.52202/079017-3033). arXiv OA: [2402.12659](https://arxiv.org/abs/2402.12659). NeurIPS OA: [proceedings PDF](https://proceedings.neurips.cc/paper_files/paper/2024/file/adb1d9fa8be4576d28703b396b82ba1b-Paper-Datasets_and_Benchmarks_Track.pdf).
- Antoine Bigeard, Langston Nashold, Rayan Krishnan, and Shirley Wu. "Finance Agent Benchmark: Benchmarking LLMs on Real-world Financial Research Tasks." arXiv:[2508.00828](https://arxiv.org/abs/2508.00828), 2025. **Preprint.** Agent-layer financial research tasks with an explicit agentic harness (search and EDGAR access).

### Scientific research

- Minyang Tian, Luyu Gao, Shizhuo Dylan Zhang, et al. "SciCode: A Research Coding Benchmark Curated by Scientists." *Advances in Neural Information Processing Systems 37*, 2024. [DOI](https://doi.org/10.52202/079017-0963). arXiv OA: [2407.13168](https://arxiv.org/abs/2407.13168). Official site: [scicode-bench.github.io](https://scicode-bench.github.io/). 80 main problems / 338 subproblems across natural-science fields.
- Jon M. Laurent, Joseph D. Janizek, Michael Ruzo, et al. "LAB-Bench: Measuring Capabilities of Language Models for Biology Research." arXiv:[2407.10362](https://arxiv.org/abs/2407.10362), 2024. **Preprint** (no venue record was confirmed at collection).
- Giulio Starace, Oliver Jaffe, Dane Sherburn, et al. "PaperBench: Evaluating AI's Ability to Replicate AI Research." arXiv:[2504.01848](https://arxiv.org/abs/2504.01848), 2025. **Preprint.** Official blog: [PaperBench](https://openai.com/index/paperbench/) (HTML 403, URL only). Agents must replicate 20 ICML 2024 Spotlight and Oral papers from scratch.
- Bingran You, Wenjun Ke, Ria Rosenauer, Bo Liu, et al. "FrontierPhysics: Evaluating Agents for End-to-End Physics Research." arXiv:[2611.06910](https://arxiv.org/abs/2611.06910), 4 November 2026. **Preprint.** 56 expert-authored end-to-end physics research tasks; authors include Xiangyi Li (BenchFlow).

### Software engineering and tool-using agents

- Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, and Karthik Narasimhan. "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" ICLR 2024. Already in the core 15: [arXiv:2310.06770](https://arxiv.org/abs/2310.06770). Placed here as the agent-layer software-engineering anchor, not as a new paper.
- OpenAI, "Introducing SWE-bench Verified." [Official page](https://openai.com/index/introducing-swe-bench-verified/). HTML 403 to the local crawler, URL only. A human-validated subset of SWE-bench; no separate Crossref paper record was used.
- Xiang Deng, Jeff Da, Edwin Pan, et al. "SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?" arXiv:[2509.16941](https://arxiv.org/abs/2509.16941), 2025. **Preprint.** Read alongside OpenAI's 8 July 2026 coding-eval audit (URL only), which argued that many SWE-Bench Pro tasks were broken.
- Linghao Zhang, Shilin He, Chaoyun Zhang, et al. "SWE-bench Goes Live!" arXiv:[2505.23419](https://arxiv.org/abs/2505.23419), 2025. **Preprint.** Homepage: [swe-bench-live.github.io](https://swe-bench-live.github.io/).
- Shunyu Yao, Noah Shinn, Pedram Razavi, and Karthik Narasimhan. "τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains." ICLR 2025. Official OA proceedings PDF: [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/1b126cc38b8638e07bef37e7b2bb72bf-Paper-Conference.pdf). arXiv:[2406.12045](https://arxiv.org/abs/2406.12045). No Crossref DOI was found. Tool-using conversational agents with domain APIs, policy rules, and a simulated user; outcome checked against database state.
- Victor Barres, Honghua Dong, Soham Ray, Xujie Si, and Karthik Narasimhan. "$τ^2$-Bench: Evaluating Conversational Agents in a Dual-Control Environment." arXiv:[2506.07982](https://arxiv.org/abs/2506.07982), 9 June 2025. **Preprint.**

### Harness, settings, and evaluation infrastructure

- Stella Biderman, Hailey Schoelkopf, Lintang Sutawika, et al. "Lessons from the Trenches on Reproducible Evaluation of Language Models." arXiv:[2405.14782](https://arxiv.org/abs/2405.14782). **Preprint** (record updated 31 May 2026). Guidance from developers of the EleutherAI lm-evaluation-harness on setup sensitivity and reproducibility.
- Matthew Renze and Erhan Guven. "The Effect of Sampling Temperature on Problem Solving in Large Language Models." In *Findings of EMNLP 2024*. [DOI](https://doi.org/10.18653/v1/2024.findings-emnlp.432). Official OA: [Anthology](https://aclanthology.org/2024.findings-emnlp.432/). In their MCQA problem-solving setting, temperature changes from 0.0 to 1.0 were not statistically significant.
- Robert E. Blackwell, Jon Barry, and Anthony G. Cohn. "Towards Reproducible LLM Evaluation: Quantifying Uncertainty in LLM Benchmark Scores." arXiv:[2410.03492](https://arxiv.org/abs/2410.03492). **Preprint.** Notes that not all models are deterministic even at temperature 0 with a fixed seed.
- UK AI Security Institute and Meridian Labs. *Inspect*: an open-source framework for large language model evaluations. Official site: [inspect.aisi.org.uk](https://inspect.aisi.org.uk/). Source: [github.com/UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai). Complementary to EleutherAI lm-evaluation-harness and Hugging Face lighteval, already in this corpus.

## Gaps

A serious eval syllabus would also want the following, which could not be obtained legally, could not be verified with a DOI or arXiv id, or were left out to keep the paper set at 15.

- Callison-Burch, Osborne, and Koehn, "Re-evaluating the Role of Bleu in Machine Translation Research," EACL 2006, [Anthology E06-1032](https://aclanthology.org/E06-1032/). Official PDF exists, but no Crossref DOI or arXiv id was found, so it is not one of the 15 numbered papers.
- Howcroft et al., "Twenty Years of Confusion in Human Evaluation" ([DOI](https://doi.org/10.18653/v1/2020.inlg-1.23)); Kiela et al., Dynabench; Dehghani et al., "The Benchmark Lottery" (arXiv:2107.07002, no clean Crossref hit); Liu et al., G-Eval; Shankar et al., "Who Validates the Validators?" (arXiv:2404.12272); Evan Miller, "Adding Error Bars to Evals" (arXiv:2411.00640); Chang et al. survey of LLM evaluation; Ouyang et al., InstructGPT; Chen et al., HumanEval; BIG-bench; GAIA; WebArena; AgentBench. (τ-bench is now listed above under vertical-domain / tool-using agents, but it is still not one of the original 15 numbered papers.)
- Psychometric companions recommended by AIMS but not retrieved as core textbooks here: Borsboom, *Measuring the Mind* (2005); Lord and Novick, *Statistical Theories of Mental Test Scores* (1968); *Standards for Educational and Psychological Testing*.
- Paywalled or otherwise unavailable full texts: Voorhees and Harman (MIT Press, out of print); Sanderson 2010; the Springer Spärck Jones and Galliers book (the 1993 report is the open substitute); Manning et al. official HTML (author site down on the check date).
- OpenAI blog HTML (including HealthBench, PaperBench, SWE-bench Verified, and the July 2026 coding-eval audit) and the Ai2 olmo-eval post could not be saved locally (HTTP 403). Stanford CS336 Lecture 12 is listed on the course page and the in-site viewer opens, but `lecture_12.pdf` in the public lectures repository still 404s. No dedicated MIT subject whose current official page is solely an "eval course" was added; 6.S978 and 6.S950 contribute public evaluation modules, but 6.S978 Panopto recordings require login. The 11-801 textbook notes and lecture slides were not posted publicly. CS321M lecture recordings were not found as public files.
