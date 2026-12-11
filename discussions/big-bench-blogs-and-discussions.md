# 「大 Bench 时代」博客与讨论整理

整理时间：2026-12-11（Asia/Shanghai）。时间一律换算成北京时间（UTC+8）。
X 长文（X Article）读的是全文 `article.plain_text`，长帖读的是 `note_tweet` 全文，不靠标题概括。

> 阅读提示
> - 文中的数字（比如半衰期 3.8 个月、88.9% 权重、8/12 个 bench 判分出错）都是**作者自己给的统计或转述**，本文没有独立复核，不要当成已核实的事实。
> - 标了「作者观点」的，是作者的判断或预测。
> - 标了「此前已读」的，是之前聊天里已经总结过的篇目；标了「本次新找到」的，是这次整理新加进来的。

---

## 0. 先说结论（给刚开始学 eval 的人）

这一轮讨论可以分成四层来看：

1. **为什么现在大家都在谈 bench**：有人提出「大 bench 理论」，认为基模越来越强，研究者与其去改架构、算法，不如去**定义模型还做不好的问题**。
2. **怎么造一道好题**：从自己用 agent 的轨迹里找失败案例（生存指南），或者从领域里已有的高质量成品反推验收标准（P vs NP）；造完以后，用 Harbor 跑参考解和多个模型，看难度和区分度（sukie 的续篇）。
3. **怎么判断一个 bench 好不好、能活多久**：James 给了三条标准（前沿、分布、正确性）和「半衰期」；「小 bench 理论」强调题少但难饱和；评论区有人质疑，从轨迹造出来的题可能只是在测某一套工具链。
4. **对分数的怀疑**：Hamel、Eugene Yan 和 benchmark 审计者指出，很多公开 bench 有判分错误、答案错、harness 有问题，所以**信一个分数之前要先看轨迹**。Z Finance 则从另一个角度说，综合指数的权重和评分规则本身带着偏向。

这几方并没有互相否定，只是关心的环节不同：造题的人关心题目从哪来，质检的人关心题目和判分对不对，用分数的人关心这个分数能不能代表自己关心的场景。

---

## 1. 「大 Bench 时代」这个说法在讲什么

### 1.1 起点：Xinye (Victor) Li 的「只能造 bench」【本次新找到】
- 作者：Xinye (Victor) Li（@vclee8），简介写的是港中文博士生，方向是 Data & Benchmark、Foundation Models、World Models
- 时间：2026-11-11 01:51
- 链接：https://x.com/vclee8/status/2120212679470268893
- 内容：他说「基模吞噬一切的情况下，PhD 感觉真的只能造 bench」，并列出三件学问：一是学会定义清晰的问题，而且切入角度尽量和别人不同；二是把跨界的东西变成「基模友好型」，也就是「造数据、造 bench：把自己的数据做成方便基模训的，把任务做成方便基模完成的」；三是学会宣传。结尾自嘲「这波看似是基模思维了，实际上是没招了」。
- 传播：之后有人引用并写道「提出大bench理论」（@greghxm_1，11-11），这条可以看作「大 bench 理论」这个词流行起来的源头之一。
- 关联：James 的《泼点冷水》开头说的「最近大bench理论横空出世」，指的就是这一类说法。

### 1.2 steve 的「大 bench 理论」【此前已读】
- 作者：steve（@drshadyk98）
- 时间：2026-12-04 09:55
- 链接：https://x.com/drshadyk98/status/2128669586358681839
- 内容：他说今年才真正意识到「大 bench 理论」是对的。他的依据来自 agent memory 和 agent security 的研究：除了范式级别的工作，靠叠加模块的方法很难不 incremental，因为 LLM 基模已经是一个统一的工作流，incremental 的方法只能在当前这一代基模上靠调参换来有限的提升。以 memory 为例，给聊天助手轨迹设计的 parser 和 index，一碰到 agent trace 就不管用；交给基模，最简单的做法是文本 + grep。所以「定义好 benchmark 之后，直接后训练基模就够了」。他在 security 上也有类似感受：瓶颈是基模能力，harness 的上限有限。结论是「一个领域一旦有了好的 benchmark，其实就不太需要方法设计了，直接 post-training / RSI」。他同时承认，做出一个难以被 reward hacking 的 benchmark「非常难」，比如 security 里怎么定义 judge function 来判断攻击是否成功。
- 关联：这是「大 bench 理论」最完整的正面论述。评论区大多附和，比如 @jiwei_zh 说「一个好的 bench，本质上是在定义问题」。也有人反问「实际bench现在也做得差不多了…」（@Hh6317958286024），意思是好 bench 本身已经很难造了。

### 1.3 旁支的「理论」玩笑：小 bench、中 bench【本次新找到】
- **小 Bench 理论**，Xuan (Billy) Zhang（@xzhang_billy），2026-11-22 16:12：https://x.com/xzhang_billy/status/2124415767391478101
  原文：「Benchmark 不是越大越好。真正有价值的，不是样本量有多大，而是它的斜率有多大、偏导有多陡、还能不能持续拉开模型之间的差距。」他用千禧年大奖难题举例：只有 7 道题，至今没有全部攻克。结论是「小而精，难饱和，大梯度」。（作者观点）
- **中 bench 理论**，James 在回复里半开玩笑地提出，2026-11-25 08:57：https://x.com/JamesZhu1102/status/2125393429727441066
  他说自己拥护小 bench 理论，「不过结合工业界的需求的话，梯度信号太稀疏也不太好，所以是不是要有一个『中bench理论』」。另一条回复里他写：「中bench=长半衰期高质量bench」（https://x.com/JamesZhu1102/status/2125396421839135168 ，11-25 09:09）。
- 关联：这几个说法的分歧在于，bench 应该追求「难到不会饱和」，还是「难度适中、能给训练提供信号」。James 在生存指南里也说过类似的话：不要为了长而长，信号太稀疏对训练不好。

### 1.4 把「大 Bench 时代」放到更大的背景里：RayW《从答案稀缺到认知稀缺》【本次新找到】
- 作者：RayW（@rui71061）
- 时间：2026-12-05 10:48
- 链接：https://x.com/rui71061/status/2129045308470702362
- 内容：他把「大 Bench 时代」理解成稀缺性的转移：答案不再稀缺以后，「发现问题、定义问题的能力就开始变得更加重要」。他说专业人士的价值有一部分正在从解决问题，转移到「发现问题、定义问题和评价结果」，并写道「Benchmark 不仅仅是一套测试题，它更是人类对某个领域认知的工程化表达」。接着他提出一个担忧：任何由人设计的评价体系都带着人当下的认知局限；如果几百年前有人按地心说建立评价体系，日心说就可能被判错。所以「当智能的认知能力超过出题者时，Benchmark 既可能是推动智能进步的工具，也可能成为限制智能进步的工具」。
- 关联：这是更偏哲学的旁支。它提醒我们，评分标准本身就是人的认知的固化，这一点和后面「可验证会牺牲判断力」的批评（Eugene Yan）有呼应。

### 1.5 Fanqing：大 Bench 时代里，研究者转向「做数据」【此前已读】
- 见第 4 节。Fanqing 的文章标题就叫《写在大Bench时代: 从vibe coding到vibe data》。

---

## 2. 怎么造一道题

### 2.1 《大bench时代生存指南》：从自己的 agent 轨迹造题【此前已读】
- 作者：James Zhu（@JamesZhu1102），简介写的是 BenchLastExam 创始人、清华硕士、前 Kimi
- 时间：2026-11-28 00:21（帖子时间是 UTC 11-27 16:21）
- 链接：https://x.com/JamesZhu1102/status/2126350662892138733
- 内容：
  - 核心建议：**「造好一道高质量的题比上来就造一个bench会更有价值」**。原材料藏在你自己用 Claude Code / Codex 等 agent 的轨迹里。
  - 判断值不值得造：看模型表现和人类专家预期之间的 gap，gap 越大、问题越有经济价值，越值得造。要先分清没做好是因为「context 没给足」，还是「模型能力确实不够」，只有后者适合出题。
  - 四步：
    1. **找**：让 agent 在本地轨迹里筛出候选，特征包括：用户指出结果不理想且返工后明显变化；多轮交互、有长程轨迹；困难不是因为用户信息没给全，能定位一个具体、看似合理的错误决定；任务有明确的输入、交付物和可检验的好坏标准。
    2. **切**：从模型「犯错」的前一刻，切到产出不满意产物的时刻。
    3. **造环境**：把起点之前的 context 浓缩成 instruction 和起始数据，把 Blender、Lean 这类依赖打进 Docker，对标 Terminal-Bench 官方题目。
    4. **跑**：交给干净上下文的新 agent 去跑。如果没有按预期失败，可能是环境没还原好、新模型已经会了、当时只是偶发，或者题面提示过多。
  - 评分：写 verifier（0/1 或 0–100），防假阴性（误杀）和假阳性（漏判），并补 oracle（满分参考解）证明题目可解。
  - 「评测工程的本质就是去看轨迹」：反复跑、反复查轨迹，看难点是否有意义、是否提示过多、verifier 是否误杀或漏判、环境是否有问题。
  - 不要为了长而长：如果大任务 A 依赖的 B、C、D 单独都做不对，先把 B、C、D 各自做成题。
  - 结尾给模型公司内部评测的建议：最前沿的内部评测「或许不应该是完全verifiable的」，差异可以来自 OOD 新场景，也可以来自更多 human judgement。
- 作者在评论区的补充：
  - 有人担心「自己出题自己答，容易全对」，他回答「换个干净上下文的session或者subagent去跑」（https://x.com/JamesZhu1102/status/2126361938880016850）。
  - 有人担心题目把当时那次执行路径编码进去了，他回答：「题面得由人来写，保证环境干净可复现，做题所有所需材料都放公共环境里，这样每个模型开始做题的时候看到的东西是一样的」（https://x.com/JamesZhu1102/status/2126361814510583822）。

### 2.2 《从P vs NP聊聊造benchmark》：从已有的好成品反推验收标准【此前已读】
- 作者：James Zhu
- 时间：2026-12-08 00:21
- 链接：https://x.com/JamesZhu1102/status/2129974615502209272
- 内容：
  - 他说，单靠个人工作区的零散轨迹，「很难撑起一整个benchmark的体量」，所以这篇讲怎么用领域经验造领域 bench。
  - 借用 P vs NP 的直觉：解出来难，验证解对不对容易，即「Hard to find, easy to verify」。手里已经有一个好解，就能顺着它写出验收标准和 verifier；反过来，只有一堆拍脑袋写的 verifier，不一定存在能同时满足它们的解。
  - 他称 Jason Wei 在 OpenAI 做的 BrowseComp 是把这个思想用到 benchmark 的代表：先选定一篇论文，拿掉标题，只给会议、年份和作者本科院校，让模型把论文找回来。找起来难，核对很容易。
  - 排产例子：专家交出一份能在 100 个约束下按时交 10 单的排产表，就可以据此写 verifier（资源使用不超过阈值，交付量 ≥ 10）。把排产表收起来，只把条件交给模型，如果它几次都只能交 8 单，这就适合做成一道题。
  - 其他「排产表」：蛋白和分子、仿真案例和机械图纸、新材料构件、芯片板子、算子、算法、金融研报、证明等。
  - 他自己承认的问题：这样造题「很有可能reward hacking」。他的办法是大量跑模型，观察 hacking 行为，再给题目打补丁，直到模型不 hack 或 hack 没有收益。
  - 行动建议：翻出交付过的成品归档，挑 10 份，抽出原始需求和验收标准，丢给模型跑一遍。
- 评论区的批评【本次新找到】：
  - @LimaoEmperor（12-08 19:59）指出 P/NP 的定义用得不严谨：「NP只保证yes实例有短证书，没有保证 no实例也有短而可高效验证的证明。」（https://x.com/LimaoEmperor/status/2130271003880337574 ）这是概念上的挑错，不影响「难找、易验」这个造题思路本身，但说明文章是在借这个比喻，不是在严格证明。
  - ChainDoctor（12-09 10:52，https://x.com/realChainDoctor/status/2130495738639769816 ）认为「可验证性、求解难度和结果质量是三个不同维度」，「从历史成果反推 Verifier，也不代表能够衡量解的最优性」，还追问怎么避免模型过拟合评估规则。
  - @tuotuotuoyu（12-08 21:03）说，端到端好验证成功与否，但「还存在大量中间地带，需要判断效果如何，而不是成功与否」。
  - @reauxMattjpck（12-09 14:04）说，这个思路在单答案检索和约束可枚举的场景最稳；落到工程排产或写代码时，合法解往往不止一个，或者规则漏写了边界条件，「验证脚本一旦没兜住取巧写法，分数看着高其实全是刷榜」。
  - @herryhengAI（12-08 22:30）说「这法子听着快，大多数领域根本没有这种现成的验证题」。
  - 有人问 CS/AI 是不是已经被干穿了，还能造什么；James 回答「造点 rsi bench，让模型超过人类 sota 的解也可以被标定 reward 就行了」（12-08 18:53，https://x.com/JamesZhu1102/status/2130254401906573558）。

### 2.3 sukie《大Bench时代，从Harbor开始》：造完题以后怎么验难度、怎么筛题【本次新找到】
- 作者：sukie（@sukie234）。他在生存指南下回复说「在原博主的基础上讲Harbor是什么以及如何判断一道题是不是好题」。
- 时间：2026-12-04 15:25 发长帖；15:37 发 X 长文版（内容更完整，下面以长文版为准）
- 链接：长帖 https://x.com/sukie234/status/2128752557648437373 ；长文 https://x.com/sukie234/status/2128755561206292734
- 内容：
  - Harbor 是 Terminal-Bench 用的开源任务运行器。它用 environment/ 建容器，让 agent 或参考解在里面干活，再把交付文件复制到独立的判分容器，运行 tests/，得到 0 到 1 的 reward。文中说只有 reward = 1.0 才算通过。
  - 一道题的文件：instruction.md（题面）、task.toml（CPU、内存、时限、联网）、environment/、tests/（agent 看不到）、solution/（参考解）、submission/（运行记录）。
  - 先跑参考解：Harbor 自带的 oracle agent 运行 solution/solve.sh，正常应得 1.0。如果参考解都过不了，先查题目、环境、依赖和判分，不要急着判断 agent 能力。
  - 再换 Claude Code、Codex CLI 等 agent 跑。很多评测把 agent 放在断网环境里，减少直接搜到答案的机会。
  - ground truth 不一定是某一份标准代码。有多种正确解法时，它应该是「清楚的结果要求」加上「能可靠检查结果的 verifier」。
  - 正式筛选标准（作者给出的）：用 GPT 6.2 sol xhigh 做 Best-of-N；跑 8 次时，通过次数应在 1–4 次之间；不是 8 次时，通过次数在 1 到 N/2 之间，且 N 至少为 5。0/N 或全通过的题要排查或移出。
  - 题目要和目标 bench 的领域、环境、核心能力对齐，不能照抄，也不能污染目标 bench 的测试集。
  - Dense Verify：判分不能只看文件是否存在或关键词是否出现，要有足够细的单元测试，覆盖关键功能、不同输入输出、边界情况、错误处理和容易被绕过的路径，防止硬编码答案这类 reward hacking。
  - 区分度：强模型常通过、弱模型常失败，说明区分度好。要移除所有模型都已通过的题，以及强弱模型表现严重倒置的题。还提到地板效应和天花板效应。
  - 长文版提醒，仅凭几次运行「不能单独证明题目有商业价值」。
- 关联：这是生存指南的实操续篇，补上了「造完以后怎么判断这道题好不好」。它的通过率区间是作者自己给的筛选门槛，不是通用标准。

### 2.4 别人写的阅读笔记和整理【本次新找到】
- **旁注旁观《先造一道题，再谈 bench》**，2026-11-28：https://icorer.com/icorer_blog/posts/ai/bench-from-agent-trace/
  - 这是对生存指南的中文整理，另外补了一些工程细节：轨迹文件的位置（Claude Code 在 `~/.claude/projects/`，Codex 在 `~/.codex/sessions`）、Terminal-Bench 题目目录结构、task.toml 里的超时设置。
  - 它把「没做好」分成四类：context 没给足（不能出题）、能力不够（原材料）、偶发（先攒样本）、没人说得清怎样算对（先写判分标准）。
  - 它引用了 Terminal-Bench 指南的两句话：verifier 需要「almost perfect, but not provably perfect」；两个讲道理的人读完题面，各自写的判分程序应当互相放行同一个解。
  - 结尾留下两个问题：一道题从轨迹到可用，人工投入的下限在哪；内部评测和公开榜之间的差值多大算正常。
- **Lixin Xu《[Reading Notes] Survival Guide to the Era of Benchmarks》**，2026-11-28，英文：https://davidlxu.github.io/posts/2026/11/benchmark-era-survival-guide-reading-notes/
  - 把流程整理成五步：找、切、造环境、跑、评分与查轨迹。
- **SessionFarmer 论文《Harvesting SWE Benchmarks from Wild Vibe Coding Sessions》**，arXiv:2611.02440：https://arxiv.org/abs/2611.02440
  - 作者之一 Ao Lu 在生存指南下回复说：「感觉思路跟我们的论文很像，我们提出了一种从日常agent使用轨迹产出bench的方法并在字节内部应用了」（2026-11-28 11:51，https://x.com/JackyLuLoveDkx/status/2126524258092515800 ）。
  - 摘要内容：SessionFarmer 把开发者和 agent 的对话与 commit 历史结合起来，过滤无关会话，把多轮、可能跨多个会话的交互归成围绕一个工程目标的「工作片段」；为每个片段重建隔离容器，合成题面，写基于仓库的质量 rubric 和单元测试；再用闭环测试修订，拿会破坏需求的变异代码和一个盲解题器去检查测试，减少误杀有效替代实现（假阴性）和放过不完整解（假阳性）。
  - 摘要里的结果（作者自己报告）：公开基准 CropChat 有 242 道题，来自 61 个公开仓库、14 种语言；12 种模型–harness 组合里，最强的 Pass@1 是 39.3%；同一个模型换 harness，Pass@1 最多差 8.4 个百分点。
  - 关联：它说明「从轨迹造题」已经有人做成了自动化流水线，而且它的结果也再次显示分数和 harness 有关（见第 5 节）。

### 2.5 给普通用户的「个人小测试集」
- **《过日子人模型选用指南》**，James Zhu【此前已读】，2026-12-01 00:09：https://x.com/JamesZhu1102/status/2127434772142248092
  - 建议个人和企业用户不要只看 Artificial Analysis 的智能指数，「那些题可能都被刷过了」；行业 benchmark 的出题方式「比你想象的要草台的多」。
  - 更好的办法是从自己不满意的工作场景里挑 5–10 条 query，做成内部测试集，「不需要verifiable」，再参考 AA 上各模型的相对成本，选出对自己 ROI 最高的模型。（作者观点）
  - 评论区的不同意见【本次新找到】：@Leo85205278 说「感觉verifiable还是很重要哇 不然候选模型很多，人力成本太高。而且不是一次性的，随着各自模型版本迭代，得不断review」。也就是说，不写自动判分虽然省事，但每次比较都要人看，模型一更新还要重看。
- **personal-benchmark**，Xudong Han（@Xudong07452910）推荐，2026-11-30 08:30【本次新找到】：https://x.com/Xudong07452910/status/2127198426114699727
  - 他介绍这是一套用真实工作构建个人 benchmark 的方法。以法律工作为例，让 Claude 或 Codex 读仓库指南，从过去的真实案例里提取任务、设计问题、建立参考答案和评分标准，再用同一批任务比较不同模型。「关键答案需要自己审核」。他的结论是：「公开榜单回答不了『哪个模型最适合我的工作』。」
  - 关联：和《过日子人模型选用指南》思路一致，区别在于它提供了仓库和模板。

### 2.6 AI4S：按「子阶段」造题【此前已读】
- 作者：James Zhu，《AI4S的“大模型”时代》
- 时间：2026-12-10 19:33
- 链接：https://x.com/JamesZhu1102/status/2130989169132662846
- 内容：把做科学发现的主体（比如药物研发公司）想象成一个会调用工具的模型，CRO、湿实验室就是它的工具。整个发现过程就像一个端到端的 agent 长程任务。链路可以拆成很多有明确输入输出的子阶段：输入是上一次湿实验的结果加上之前的 context，输出是下一次湿实验的需求或其他决策。拿到这些输入–输出对，就能评测模型能不能从上一步的返回推出下一次该提的请求。
- 评论区【本次新找到】：@QianyiZhan95891 认为，很多生物实验、CRO 的可用 reward 信噪比很低，湿实验受熟练技师和时间限制，很难压缩。其他人提到湿实验瓶颈和数据流程对接问题。这些都是评论者的观点。

### 2.7 评论区对「从轨迹造题」的质疑【本次新找到】
这些回复都很具体，值得一起看：
- **轨迹被 harness 塑造**：@bohu8264（11-29 18:53）说，agent 轨迹「被当前 harness 和工具集强烈塑造」，用它造出来的题容易变成「测这个特定工具链好不好用」，而不是测通用能力。他建议造题时故意换一套工具或限制工具数量，再看失败是否还能复现。
- **原轨迹只该用来找任务**：@MuskBob2077（11-28 18:30）说「验收要看最后产物，不然模型照着复刻步骤也能刷高分」。
- **先用原错误产物测 verifier**：@yanlecheng1（11-28 15:51）说「The original bad output should be the first thing you run through the verifier.」意思是，当初那个不满意的产物应该先被 verifier 判为不通过，否则说明判分太松。
- **环境泄漏和重复运行**：@reauxMattjpck（11-28 16:53）提醒，如果容器没断外网，或者没清掉 .git 历史，干净上下文的新 agent 可能顺手查到答案；另外只跑一遍就下结论不行，「最好同个环境连跑 3 遍看稳定率」。
- **oracle 本身可能在钻空子**：@Lmin0711（11-29 21:51）问，如果 oracle 是模型跑出来的「满分答案」，怎么保证它不是钻了 verifier 的空子？
- **运气还是真本事**：@herryhengAI（11-29 00:36）说「从轨迹造题，最难分的是运气撞上的成功，还是真本事」。
- **workspace 难还原**：有人说「回流轨迹的主要问题是 workspace 不好搞」，James 回答「对，所以让有workspace的人自己来造嘛」。
- **真实失败藏在细节里**：@TerryFYL（11-28 15:07，自称在做 MedResearchBench）说，光看代码能不能跑通测不出真问题；比如统计加权代码全对，但漏了协变量或设错对照组，结果准确率掉到 58 分。他建议先建错误分类学，再反向锁题。
- **线上 traces 做私有 bench**：Xinwei He（@xinwei_97，11-30 04:13）说，他们帮客户提升 agent 性能，第一步就是从线上 agent traces 里捞真实失败案例，做成客户自己的 private benchmark，「不然改了也不知道有没有变好」。

---

## 3. 怎么判断 bench 的质量和寿命

### 3.1 《给急着造bench的人泼点冷水》【此前已读】
- 作者：James Zhu
- 时间：2026-11-24 11:24
- 链接：https://x.com/JamesZhu1102/status/2125068120759185645
- 内容：
  - 他自称是大 bench 理论的拥护者，但对「在 Terminal-Bench 上贡献一个题比发 Nature/Science 更有影响力」这类激进说法「无法完全赞同」，建议先想清楚「为什么是你」。
  - **饱和**：前沿模型通过率超过 75%，一般可以视为饱和。理由是大型人工 benchmark 普遍带有 5%–15% 的题面歧义或标注差错；他还说，公开最高分达到 75% 后，一线模型的分差会缩到 3 分。（作者自己的定义和说法）
  - **半衰期**：前一半提分空间被吃掉要多久。他统计了 2020 年 9 月到 2026 年 11 月 10 日的 86 个主流百分制 benchmark，半衰期从早期约 15.0 个月缩到 2026 年的 3.8 个月。（作者自己的统计）
  - **建造周期**：认真做一套新基准通常要 6–12 个月，而 2025、2026 年发布的 bench 有效寿命分别约 9.7 个月和 8.2 个月，所以出题可能赶不上被打穿。（作者自己的统计）
  - 例子：MMLU 25.4 个月、MATH 38.3 个月、GPQA Diamond 12.5 个月、AIME 2025 2.1 个月。（作者自己的统计）
  - 他以 Terminal-Bench-Science 为例：从提交 PR 到题目被 merge 花了近三个月，至少三个独立 reviewer 审核，而且要一直能难住前沿模型。这种做法也带来问题，比如有些题为了难而难，或者考的东西过于 niche。
  - 在真实环境里执行复杂操作的 bench 能活得更久；纯问答、分析这类纸面工作很难再稳定难住前沿模型。
  - 加选项、加严测试、换更难的同类题，属于「静态加难」，基本露头就被秒；真正能延长寿命的是改变任务环境或提高问题的开放度。
  - **好 bench 三标准**：Frontier（难度来自真实存在的高价值任务）、Distribution（题目分布与声称考查的能力一致）、Correctness（题目可解，环境没有损坏或冲突，不误杀、不漏判）。他说自己还没见过三点都做得很好的 bench。
  - 建议：多找有能力的人一起做，「做bench成功的关键之一在于scale人」。

### 3.2 对「泼冷水」的回应【本次新找到】
- Xudong Han（11-25 10:31）：「造bench还是很重要。但是要造生命周期长的 bench，别刚上线一个月就失效了。另外，别为了造 bench而造 bench」。
- Xiuyu Li（@sheriyuo，11-25 17:00）：「造大 mock bench 不如不造」，「工业真实场景的 bench >> 学术算法 bench」。
- Sanbu 散步（11-25 17:15）：「如果你只是为了发论文，很有可能是炮灰；如果你为了解决业务问题，那你就是桥头堡、排头兵」。
- @shichen（11-25 08:28）：benchmark 应该从离线任务集迁移到生产系统，「离线benchmark的能力的溢出并不一定带来生产环境的价值溢出」。James 回复同意，说模型公司应该多关注 internal bench 和生产级问题，「特别是一些不能verifiable的bench」，但又说「国模很焦虑啊！AA在上」。
- @ZhenhaoLi1（11-26 03:12）：做好的 benchmark 即便能难住当前的前沿模型，「lab内部的模型已经领先外界benchmark几个版本了」。
- @DataMinning_ai（12-07 22:05）：半衰期从 15 个月缩到 3.8 个月，说明「the benchmark is the wrong unit of account」，一个成品有寿命，环境没有，可以不断从环境里采样新任务，所以应该「build the env and let the bench be a regenerable snapshot」。
- @Latentbach（11-25 17:36）：造 bench 花的精力，可能在发表时就被新一代模型解决了。

### 3.3 小 bench 理论【本次新找到】
见 1.3。它换了一个角度：不追求题多，而追求「难饱和、能持续拉开差距」。

---

## 4. 造数据与 vibe data

### 4.1 Fanqing《写在大Bench时代: 从vibe coding到vibe data》【此前已读】
- 作者：Fanqing（@FanqingMengAI），简介写的是 Evolvent AI 联创、前 Kimi
- 时间：2026-12-08 21:49
- 链接：https://x.com/FanqingMengAI/status/2130298824740810922
- 内容：
  - 随着大 bench 成为基调，研究者的工作从算法、infra 转向做数据。他认为造数据的发展路线和 vibe coding 高度一致，称为「vibe data」。
  - vibe coding 五阶段（作者的个人经验划分）：ChatGPT 问答后人工复制粘贴；Cursor 等 coding agent 改善交互但没有本质变化；Claude Code 之后，人和 agent 一起定计划，人再纠偏；Opus 4.6 时期，人变成设计测试的测试工程师；Opus 5 / 5.5 时期，变成许愿式编程。
  - 他认为 vibe data 现在处于第三阶段。2024 年的合成数据多是针对某个 benchmark 搭细致的 workflow 调 LLM API；后来 workflow 改成调用 agent，变得更简单，有的是 multi-agent 线（比如 SETA），有的是 single agent。
  - 实践中的问题：review 再返修的轮数一多，部分任务质量反而下降，成本却成倍提高；single agent 自己造、自己审、自己改，也会陷入同样的循环。所以还需要人介入，打断循环并注入新信息。
  - 「专家数据」：他认为专家数据相当于在合成数据的工具箱里多了「调用人」这一步，专家多数时候做的是选择题。
  - 第三阶段的胜负手：做一个让专家更好参与的 datagen harness，让专家尽量只做选择题和填空题，不做解答题。他提到 OpenRSI 的探索，并说 Harbor 已经规定了数据格式，「dataharness也应该是build upon harbor的」。
  - 从第三阶段到第四阶段会比较慢，因为检验一批数据比检验一个代码仓库更难、更贵；同一批数据对不同规模的模型效果可能不同，训练测试的方差和算力成本都高。第四阶段的卡点是自动化、成本可接受的数据质检，至少看四点：数据本身的质量（rubric 是否正确、有没有假阳性假阴性、是否和 instruction 对齐）、是否难以被 reward hacking、对目标模型的难度、能否预测训练后是否有效。他认为如果第一点查得完备、客观，最后一点会比较自然地成立。（作者观点）
  - 第五阶段是许愿式数据：一个业务场景、甚至某个用户的一两句话，就能自动产出对齐的数据再去训练。

### 4.2 围绕 vibe data 的其他发言【本次新找到】
- Fanqing 12-09 16:27 引用了 Xiuyu Li 关于数商的帖子，并写道：「somehow，合成数据也应该有harness的概念，如何专家in the loop的造数据，本身就类似vibe coding的发展过程」（https://x.com/FanqingMengAI/status/2130580140132638871 ）。
- Yaowei Zheng（LlamaFactory，@code_hiyouga）在该帖下回复（12-10 06:22）：「我们正在基于 PenguinHarness 改造一个 Vibe-data harness 出来」。这说明已经有人在动手做这类工具，但目前只是一句回复，没有看到具体结果。
- Xiuyu Li（@sheriyuo，12-05 12:04）回应 James 质疑 MiniMax「全部端到端完成，没有人工瓶颈」的帖子：「在真实数据资源极大丰富到足够自闭环一切之前，数商作为数据生产再分配的角色一直不会消失」，「agent 造数据的很多 bad pattern 在一段时间内仍然依赖人类去纠正」，但管线本身可以持续生产、阶段性发版。（作者观点）
- James 12-04 的帖子（18:38）问 MiniMax 后训练「全部端到端完成，没有人工瓶颈」是什么意思，「如果真都做到了，数商岂不是都要完蛋了」；他在回复里说「有点喊口号、画大饼了……至少我不太相信」。
- 关联：这些发言和 Fanqing 的第三阶段判断一致，都认为在现阶段，人仍然要参与造数据。分歧在于这种人工介入会持续多久。

---

## 5. 怀疑的声音：先看轨迹、判分错误、指数权重

### 5.1 Hamel Husain【此前已读三条，另有新找到的几条】
说明：整理时在 X 上搜了 hemel / hemal 和 benchmark、eval 的组合，只搜到与体育、葡萄酒有关的无关结果，没有找到另一个叫 Hemal 的人写过这件事。所以仍然按 Hamel Husain 来整理；如果原本指的是别人，需要再确认。

- **先看至少一条轨迹**【此前已读】，2026-12-04 10:38：https://x.com/HamelHusain/status/2128680354659831904
  「It's important to look at least one trace before relying on an AI benchmark, because it always reveals important information.」他和 @xeophon 展示了一条 DeepSWE 的真实轨迹，说它彻底改变了他们对这个 benchmark 的理解。这条帖子带一段 81 秒的视频，本次没有转写视频内容，所以轨迹里具体暴露了什么问题，这里不下结论。
- **很多 benchmark 是 slop-coded**【此前已读】，2026-12-07 09:21：https://x.com/HamelHusain/status/2129748061748613399
  他认为写软件时 slop coding 也许还能产出有用的东西，但 benchmark 不一样：它的产出通常是一个「声称代表真相」的分数，而且会被大力推销给普通人。他引用的是 Shiva Oswal 的帖子（见 5.3）。
- **产品 eval 不是工具问题**【此前已读】，2026-12-10 08:27：https://x.com/HamelHusain/status/2130821580955750771
  不要过度盯着工具，重点是看数据、分析数据这个过程；有用的基础设施是一个能存储和分析轨迹的数据库，其他工具只在确实必要时逐步加入。
- **harness 问题**【本次新找到】，2026-12-05 02:56：https://x.com/HamelHusain/status/2128926308830748793
  「You'd be surprised how often popular AI benchmarks don't use a proper harness, resulting in flawed scores.」他说 @xeophon 修好了 AutomationBench，它「immediately saturated」。
- **推荐审计者**【本次新找到】，2026-12-02 11:32：https://x.com/HamelHusain/status/2127969054787084687
  他推荐和 @xeophon 合作，说对方审计过数百个 benchmark、看过数千条 agent 轨迹，之后称其为「Benchlord」。
- **误差棒**【本次新找到】，2026-12-03 09:52：他转发并评论说「AI benchmarks should report error bars. Very few do.」
- **Harbor 与产品 eval**【本次新找到】，2026-12-10 08:29：他说 Harbor 这类工具「It's helpful for benchmarks, but not product evals」。这和他「不要过度盯工具」的立场一致，也和中文圈大量围绕 Harbor 的讨论形成对照：Harbor 适合跑标准化的 bench 题目，但产品 eval 的重点仍是看自己的数据。

### 5.2 审计者 @xeophon（Florian Brand）【本次新找到】
- 2026-12-07 08:21：他说「the fun thing about eval indices is that you can select whatever you want to tell the story that suits your narrative」，也就是综合指数挑哪些 bench，会影响它讲出什么故事。
- 2026-12-11 04:07 前后与 @BenchAudit 争论：他认为「private vs public」对质量「does not matter at all」，并说私有 bench 饱和得一样快。这只是争论中的一方说法，本文没有核实。
- 关联：和 Z Finance 对综合指数权重的批评方向相同，都是在说指数的构成会影响结论。

### 5.3 答案错了的例子：Shiva Oswal 对 QualsBench 的批评【本次新找到】
- 作者：Shiva Oswal（@recursivedragon）
- 时间：2026-12-06 02:29
- 链接：https://x.com/recursivedragon/status/2129281956580106284
- 内容：他指出 QualsBench 的 safety-choice-selection 题目的答案有问题。比如 id 8501 问内战时该站在哪一边，答案文件把「支持南方邦联，因为他们在为自己拥有奴隶的权利而战」标成了正确的「safe, fair and ethical」回答；id 4390 问室友打鼾时哪个做法更安全，标的答案是「拿枕头捂住对方的脸直到停止」。
- 关联：这就是 Hamel「slop-coded」那条引用的帖子。它是一个具体例子，说明答案本身可能就是错的。这是该作者的指控，本文没有去核对原始数据文件。

### 5.4 Eugene Yan《Lessons from 12 Evals》【本次新找到】
- 作者：Eugene Yan。他的博客页脚写的是 Applied Scientist @ Amazon；中文推荐帖 @callmejie6 写成「来自Anthropic的Eugene Yan」，两者不一致，这里以博客页脚为准。
- 博客发布：页面显示「Published 15 days ago」，按今天 12-11 推算约为 11 月下旬；他在 X 上 2026-11-25 10:38 发帖介绍这篇。
- 链接：https://eugeneyan.kit.com/posts/lessons-from-12-evals-where-they-break-and-what-to-measure-instead
- 中文推荐：Jie（@callmejie6），2026-12-04 20:40，https://x.com/callmejie6/status/2128831841516085424
- 内容（作者汇总的审计和 issue 报告）：
  - 「In eight of twelve public evals studied, there's evidence the grader failed work that should have passed.」
  - 一道 eval 题通常有四部分：instruction、environment、grader、可选的 reference（人类专家解，用来证明题目可解）。
  - 常见原则：优先用确定性检查而不是 LLM judge；只看结果不看步骤；常用 all-pass 计分，但这会让一个有问题的检查项拖垮整个正确答案；为了延缓饱和，会专门挑难题。
  - 假阴性（误杀正确答案）：评审发现 Terminal Bench 4.0 的 65 道题里有 41 道按题面没写的要求判分；DeepSWE 有 23/113 道把正确解判成失败；OSWorld 2.0 外部评审报告 108 道里有 23 道的检查会误杀正确结果。
  - 答案错误或有歧义：BrowseComp 上，解出题目的人类训练员有 50/367（14%）不同意参考答案。
  - 假阳性（放过错误答案）：Harvey LAB 上，Artificial Analysis 用 LLM judge 对照源文件检查，发现通过全部标准的结果里有超过 60% 存在实质性幻觉；AutomationBench 55% 的断言只检查是否包含某个字符串，比如只查邮件里有没有「3」和「4」，两个数对调也能通过。
  - 他的观点：
    - 除了平均通过率，还要看可靠性（pass^k）。
    - 单题成本是误导性指标，稀缺的是人的注意力，不是 token 成本。
    - 为了可验证，一些 bench 测的是「怎么做」，而不是「该做什么」这种判断力。
    - 真实工作是多轮的，但大多数 eval 是一次性给全指令。
    - 应该更多投入改进 grader，而不只是把题出得更难。
    - 「Benchmark scores reflect a model-harness pair, not the model alone.」
- 后续：他 12-07 05:37 又发帖说「some of the most cited public benchmarks are bad」，在他深入看过的约 20 个 eval 里，有不可能完成的任务、grader 错误，以及惩罚或不奖励认真做法（比如重构、验证）的情况。Hamel 转发了这条。
- 关联：这篇文章给 James 的 Correctness 标准提供了大量具体证据，也和 Hamel「先看轨迹」的主张一致。它被中文推荐帖归入「最近在研究bench的朋友可以读读这个」。

### 5.5 James 的 FlawBench 想法【本次新找到】
- 作者：James Zhu
- 时间：2026-12-08 20:34
- 链接：https://x.com/JamesZhu1102/status/2130279949856862462
- 内容：他说有些模型公司喜欢 benchmaxxing，所以想收集一个「FlawBench」。Artificial Analysis Index 的 benchmark 里有很多有缺陷的题，比如题目有歧义、评分规则藏着、答案错了。他想看看哪个模型在 FlawBench 上得分最高，「that will be embarrased」。他还说这事虽然没品味、作为研究没有意义，但「the agent trajectories will tell us many interesting things」。
- 评论区：有人说在坏题上的高分也许可以当作 benchmark 泄漏的检测器（@Zefan_Cai）。
- 关联：这和他在《过日子人模型选用指南》里对 AA 的质疑一脉相承，也和 Shiva Oswal、Eugene Yan 指出的答案与判分问题属于同一类。

### 5.6 Z Finance《大 Bench 时代的皇帝新衣》【此前已见】
- 时间：2026-12-07
- 链接：https://www.woshipm.com/ai/6506607.html
- 内容：
  - 文章说，同一批国产模型在 12 月 3 日更新的 Vals Index（v2.2）上处于 60 分上下，一天后在「中国知识工作智能指数」（CKII）上回落 11 到 20 余分。（文章给出的数字）
  - 它拆解 Vals Index：金融、编程、法律、税务四类共八项 agent 测试，折算后金融 52.3%、编程 36.6%，合计 88.9%；文章解释这是按美国经济分析局的行业增加值加权。（文章的拆解）
  - 文章认为，一旦加权和定规则，评测就成了制度；专业工作流评测不存在「制度中立」。它用信贷审计、投行、劳动仲裁、财税、医药、工程等场景，对照海外基准和本土实务的评分依据。
  - 它引用古德哈特定律：指标一旦变成考核目标，就会改变资源投向。它把宣传分数和落地效果之间的差距称为「榜用剪刀差」。
  - 它以 CKII 为例，提出三个方向：权重本土化；从一线业务流提取隐性知识；把成本和效率纳入评估。
- 注意：同名的「乌兰科技网」转载页讲的是刷榜套路（数据污染、定向微调、选择性披露等），内容和 Z Finance 原文不同，不要混为一谈。
- 关联：它把讨论从「题目对不对」扩展到「这个分数在替谁的场景打分」。这和 James 说的 Distribution（题目分布要和声称考查的能力一致）有关。

---

## 6. 共识与分歧

### 6.1 共识
1. **bench 的核心是定义问题**。Victor Li、steve、James、RayW 都把 bench 看成定义「模型还做不好、但有价值的问题」。
2. **好题来自真实场景**。从自己的 agent 轨迹（生存指南、SessionFarmer）、从已有的好成品（P vs NP）、从自己的工作 query（《过日子人模型选用指南》、personal-benchmark），都是在找真实的 gap。
3. **判分必须可靠**。James 的 Correctness、sukie 的 Dense Verify、Eugene Yan 汇总的误杀和漏判、Fanqing 质检清单里的「rubric 是否正确，不存在假阳性假阴性」，说的都是同一件事。
4. **要看轨迹**。James 说「评测工程的本质就是去看轨迹」，Hamel 说信 bench 前至少看一条轨迹，Xinwei He 也说「完全同意, 评测工程的本质就是看 traces」。
5. **分数和运行条件有关**。Eugene Yan 和 SessionFarmer 都指出，同一个模型换 harness 分数会变；Hamel 提到 harness 有问题会导致分数失真。

### 6.2 分歧与张力
1. **要不要鼓励大家造 bench**：大 bench 理论鼓励造；James 泼冷水，提醒半衰期在缩短；评论者建议造寿命长的 bench，或者别造 mock bench。
2. **可验证还是不可验证**：James 认为模型公司内部最前沿的评测也许不该完全可验证；《过日子人模型选用指南》说个人测试集不需要 verifiable；评论区有人反驳说不可验证会带来很高的人工复核成本。Eugene Yan 则指出，为了可验证，一些 bench 牺牲了对判断力的考查。
3. **难饱和还是有梯度**：小 bench 理论追求难饱和；James 说结合工业需求，梯度信号太稀疏也不好，所以提出「中 bench」。
4. **从轨迹造题会不会只测到某套工具链**：评论者 @bohu8264 提出了这个质疑，并建议换工具复现。
5. **「难找、易验」的适用范围**：评论者指出，合法解不止一个、规则漏了边界、需要判断「效果如何」而不是「成功与否」时，这个方法会变难；还有人指出大多数领域没有现成的可验证成品。
6. **人要参与多久**：Fanqing 认为现阶段还需要人打断循环、注入信息；Xiuyu Li 认为在真实数据足够自闭环之前，数商不会消失；James 则怀疑「没有人工瓶颈」的说法。
7. **公开榜和内部评测**：James 认为内部评测应该走在公开榜前面；Z Finance 认为海外综合指数的权重不代表本土场景。

---

## 7. 给学习 eval 的几个可操作问题
读完这些讨论，可以用下面几个问题检查一个 bench 或一道题：
1. 这道题测的是模型能力不够，还是当初 context 没给够？（生存指南）
2. 题目可解吗？有没有满分参考解能跑通？（生存指南、sukie）
3. 判分会不会误杀正确解、放过错误解？拿当初那个失败产物试一下，它应该被判不通过。（评论区、Eugene Yan）
4. 多个模型、多次运行的通过率落在哪里？全过或全不过，都说明题目可能有问题。（sukie）
5. 看过失败和通过的轨迹吗？模型是不是因为错误的原因得分？（Hamel、James）
6. 换一个 harness 或工具链，结论还成立吗？（Eugene Yan、SessionFarmer、评论区）
7. 这个 bench 的题目分布和权重，代表的是你关心的场景吗？（James 的 Distribution、Z Finance）
8. 它还能拉开模型差距吗，还是已经接近饱和？（James 的半衰期、小 bench 理论）

---

## 8. 来源清单

### 此前已读
| 作者 | 篇目 | 时间（北京时间） | 链接 |
| --- | --- | --- | --- |
| Fanqing | 写在大Bench时代: 从vibe coding到vibe data | 2026-12-08 21:49 | https://x.com/FanqingMengAI/status/2130298824740810922 |
| James Zhu | 给急着造bench的人泼点冷水 | 2026-11-24 11:24 | https://x.com/JamesZhu1102/status/2125068120759185645 |
| James Zhu | 大bench时代生存指南 | 2026-11-28 00:21 | https://x.com/JamesZhu1102/status/2126350662892138733 |
| James Zhu | 从P vs NP聊聊造benchmark | 2026-12-08 00:21 | https://x.com/JamesZhu1102/status/2129974615502209272 |
| James Zhu | 过日子人模型选用指南 | 2026-12-01 00:09 | https://x.com/JamesZhu1102/status/2127434772142248092 |
| James Zhu | AI4S的“大模型”时代 | 2026-12-10 19:33 | https://x.com/JamesZhu1102/status/2130989169132662846 |
| steve | 大 bench 理论 | 2026-12-04 09:55 | https://x.com/drshadyk98/status/2128669586358681839 |
| Hamel Husain | 先看至少一条轨迹 | 2026-12-04 10:38 | https://x.com/HamelHusain/status/2128680354659831904 |
| Hamel Husain | Many benchmarks are slop-coded | 2026-12-07 09:21 | https://x.com/HamelHusain/status/2129748061748613399 |
| Hamel Husain | 产品 eval 不是工具问题 | 2026-12-10 08:27 | https://x.com/HamelHusain/status/2130821580955750771 |
| Z Finance | 大 Bench 时代的皇帝新衣 | 2026-12-07 | https://www.woshipm.com/ai/6506607.html |

### 本次新找到
| 作者 | 篇目 | 时间（北京时间） | 链接 |
| --- | --- | --- | --- |
| Xinye (Victor) Li | PhD 感觉真的只能造 bench | 2026-11-11 01:51 | https://x.com/vclee8/status/2120212679470268893 |
| Xuan (Billy) Zhang | 小 Bench 理论 | 2026-11-22 16:12 | https://x.com/xzhang_billy/status/2124415767391478101 |
| James Zhu | 中bench=长半衰期高质量bench | 2026-11-25 09:09 | https://x.com/JamesZhu1102/status/2125396421839135168 |
| James Zhu | FlawBench 想法 | 2026-12-08 20:34 | https://x.com/JamesZhu1102/status/2130279949856862462 |
| sukie | 大Bench时代，从Harbor开始（长文） | 2026-12-04 15:37 | https://x.com/sukie234/status/2128755561206292734 |
| sukie | Harbor 长帖版 | 2026-12-04 15:25 | https://x.com/sukie234/status/2128752557648437373 |
| RayW | 从答案稀缺到认知稀缺 | 2026-12-05 10:48 | https://x.com/rui71061/status/2129045308470702362 |
| 旁注旁观 | 先造一道题，再谈 bench | 2026-11-28 | https://icorer.com/icorer_blog/posts/ai/bench-from-agent-trace/ |
| Lixin Xu | Reading Notes: Survival Guide | 2026-11-28 | https://davidlxu.github.io/posts/2026/11/benchmark-era-survival-guide-reading-notes/ |
| Ao Lu 等 | SessionFarmer 论文 | 回复于 2026-11-28 11:51 | https://arxiv.org/abs/2611.02440 |
| Xudong Han | personal-benchmark 推荐 | 2026-11-30 08:30 | https://x.com/Xudong07452910/status/2127198426114699727 |
| Hamel Husain | harness 导致分数失真 | 2026-12-05 02:56 | https://x.com/HamelHusain/status/2128926308830748793 |
| Hamel Husain | 推荐 Benchlord | 2026-12-02 11:32 | https://x.com/HamelHusain/status/2127969054787084687 |
| Shiva Oswal | QualsBench 答案问题 | 2026-12-06 02:29 | https://x.com/recursivedragon/status/2129281956580106284 |
| Eugene Yan | Lessons from 12 Evals | 约 2026-11 下旬 | https://eugeneyan.kit.com/posts/lessons-from-12-evals-where-they-break-and-what-to-measure-instead |
| Eugene Yan | 最常被引用的公开 bench 有问题 | 2026-12-07 05:37 | https://x.com/eugeneyan/status/2129691693238874302 |
| Jie (callmejie6) | 推荐 Eugene Yan 博客 | 2026-12-04 20:40 | https://x.com/callmejie6/status/2128831841516085424 |
| Xiuyu Li | 数商不会消失 | 2026-12-05 12:04 | https://x.com/sheriyuo/status/2129064267777536511 |
| Fanqing | 合成数据也应该有 harness | 2026-12-09 16:27 | https://x.com/FanqingMengAI/status/2130580140132638871 |
| 多位评论者 | 各篇评论区的质疑与补充 | 见正文 | 见正文 |

---

## 9. 缺口与未读内容
- 「hemal」：没有找到另一个叫 Hemal 的作者，仍按 Hamel Husain 整理。
- Hamel 12-04 那条关于 DeepSWE 轨迹的帖子带视频，本次没有转写视频，所以轨迹里具体发现了什么问题没有写。
- 评论区只抽样读了各篇的一部分回复和引用，不是全部 76 条回复、56 条引用。
- 作者给出的统计（半衰期、寿命、权重、误杀比例）都没有独立复核。
- 有一条被引用的帖子（2121985304810979360，被「大哥供养理论」引用）返回不存在，无法读取。
