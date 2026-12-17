# AI 共创界每日帖子批次 · 2026-12-18

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-16 07:30 至 2026-12-18 07:30）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-16 08:15:16+08:00 至 2026-12-18 05:26:54+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 15 条、中文 10 条
- 去重核对：已提取 `posts/` 目录下 `2026-12-15-daily-batch.md`、`2026-12-16-daily-batch.md`、`2026-12-17-daily-batch.md` 中的全部 status id（共 89 条），逐条比对无重复
- 说明：时间均为北京时间；长帖与长文章保留完整正文与标题；视频等大文件不存，仅保留原帖链接；评论通过 `conversation_id` 检索真实公开回复，拿不到则标注获取不了

### [1] Boris Cherny 观察到模型快速变强带来的新现象：团队开始主动把部分需求推迟到下一代模型再做
- **post_url**: https://x.com/bcherny/status/2133385146942529738
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-17 10:13:50+08:00
- **title**: 
- **content**: |
  As models have gotten smarter, a new thing I have noticed is people on the team deferring work to the future, when newer models will be able to do the work more easily. Instead of building a feature today, they might punt it to a month or two from now when a more capable model will be able to build the feature better and faster.
  
  This is a side effect of accelerating progress, and of the growing opportunity cost of human time as our tools become more capable. Because product overhang is large, an hour of engineering time shipping something is often more valuable than an hour spent making slow progress on a problem that a future model will be able to make quick work of.
  
  A less generous interpretation is that we (engineers) are becoming lazier, expect models to do more, and are growing increasingly allergic to work that the model cannot do fairly autonomously.
  
  I’ve been calling this phenomenon Tech Credit, since it’s kind of the opposite of tech debt (doing work now and paying the cost later).
- **tools_or_tags**: AI 工程, 模型演进, 团队管理, 技术债务
- **external_url**: 
- **metrics_ref**: {"views":937270,"likes":10948,"bookmarks":3033}
- **raw_comments**:
  1. @Rachel_hkz: 「技術信用」という言い方は、将来のモデルへの期待が先送りの理由になる、という捉え方が分かりやすいです。今のモデルで出せる価値と後で改善できる部分を分け、小さく出す判断がますます大切になりそうですね。
  2. @NikilKuruvilla: A better model is able to find ways to make progress. Progress everyday with the tools you have is what counts. No point procrastinating.
  3. @paulmvig: I did exactly this with a new hire video my boss asked me to make at the beginning of the year, worked on it for a day or so, realized how much time it was going to take (that I didn't have) and sidelined it until yesterday. AI made it in less than an hour.
  4. @minhnguyen: very important thing to prep for, IMO! https://t.co/BE7b6o9dZF

### [2] Thariq 谈 Agent 与创作：Agent 的目标不是替代创意，而是用草图、动捕、素材催生全新创作流程
- **post_url**: https://x.com/trq212/status/2133367730829152601
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-17 09:04:37+08:00
- **title**: 
- **content**: |
  the goal of agents shouldn't be to automate creativity, but to enable entirely new creative processes
  
  you can see this starting with the twitch streamers, but it's not just games. you can also make and edit music, 2d art, animation, videos, etc
  
  it doesn't have to be slop, bring your own sketches, mocap footage, psd files, video clips, beats, and build on them, you can use your own tools and the agents will work with them
  
  codex will enable people to make truly original art faster and better
- **tools_or_tags**: Agent, Codex, AI 创作, 内容生产
- **external_url**: 
- **metrics_ref**: {"views":125266,"likes":2902,"bookmarks":508}
- **raw_comments**:
  1. @emil9902: this is the right direction for ai creativity
  2. @GigameisterGG: i had to delete my reply 10x. you're out giving unlimited tokens to billionaires while nickle'ing and dimin'g people acctually trying to achieve something that have to stop buying stuff they need to get access to tools. SHAME ON YOU. #FIXYOURUSAGE
  3. @WillPalmerr: AI generated art is objectively a terrible thing for humanity.
  4. @sabrina922003: finally someone says it right, ai as a tool not a replacement

### [3] Mckay Wrigley 实测用 Skydive 指着应用界面让它调度 Codex 修 Bug，称是真正的 0 到 1 体验
- **post_url**: https://x.com/mckaywrigley/status/2133349386956804372
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-17 07:51:44+08:00
- **title**: 
- **content**: |
  showing skydive something in my app that i want fixed and then having it coordinate a codex session to fix it is a genuine 0 to 1 experience.
  
  skydive is the *perfect* interface for a coordinator agent.
  
  i already have no idea how i ever worked another way - genuinely floored.
- **tools_or_tags**: Skydive, Codex, Coordinator Agent, AI 编程
- **external_url**: 
- **metrics_ref**: {"views":37572,"likes":806,"bookmarks":281}
- **raw_comments**:
  1. @mikerosoft1: "i already have no idea how i ever worked another way" lmao
  2. @JustinPBarnett: You should try it for user testing. It's wild
  3. @techlifejosh: So what I’m hearing is this could be the resolve for sprawling surface area of different agents in different apps, you’re saying skydive coordinator is the go between? Curious of this compaers to grok bot
  4. @AlexCrudu: skydive waits until codex finishes to save usage, so AI middle management already learned to skip the standup.

### [4] Hamel Husain 长文拆解如何审计 AI Benchmark：别把公开榜单当产品级 Evals 的替代品
- **post_url**: https://x.com/HamelHusain/status/2133598108437316080
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-18 00:20:04+08:00
- **title**: Lies, Damned Lies, and AI Benchmarks
- **content**: |
  Co-authored with Antaripa Saha.
  Background
  Over the past few months, we've been investigating public AI benchmarks. Public benchmarks have an outsized influence on AI spending and public perception of who is leading the AI race. For example, you've probably seen charts like this whenever a new model is published:
   
  The above chart plots the Artificial Analysis Index, a conglomerate of 9 benchmarks with arbitrary weights. [1] We've seen endless takes on social media proclaiming one model as the industry "winner" based on this measure. Many engineers and executives we know chose models primarily based on these scores, akin to persuasive statistics.
  Yet researchers keep finding serious flaws in popular benchmarks:
  After doing a systematic study of popular benchmarks, Eugene Yan, MTS @ Anthropic, said:
  "some of the most cited public benchmarks are bad, and I don't know what do do about it. From the ~20 evals i dug into, there are issues like impossible tasks, grader errors, penalizing / not rewarding models for care (e.g., refactoring, verification), etc. this is frustrating because users rely on these benchmark results to make decisions, and they may not have the time to understand if the benchmark is noisy or saturated or just plain bad…"
  In his NeurIPS 2026 keynote on evals, Eugene highlighted how supplying unstated requirements on Terminal-Bench 4 raised the same model from 63% to 89%, and how running LiveMCPBench 23 times with the same agent and judge swung scores from 58% to 77%. [2]
  In Learnings from Auditing Public Evaluations, Florian Brand found material issues with AutomationBench and OfficeQA Pro v2, such as the benchmark forcing models to work with prose descriptions of tools vs. a JSON schema, and several problems with graders rejecting correct answers. [3] Upon fixing these, Florian found that these benchmarks became immediately saturated. [4]
  In SWE-bench Multimodal v2 is not Multimodal, Sankalp Shubham found that removing images from the multimodal benchmark barely changed the scores, proving that the benchmark is not measuring multimodal capabilities at all.
  In this talk, Vik Paruchuri discusses issues with popular OCR benchmarks like ParseBench, olmOCR, and OmniDocBench. He finds many examples of graders failing correct answers, grading for format (Markdown vs. HTML) rather than content, and overfitting to the benchmark with post-processing that has nothing to do with OCR quality.
  These studies highlight a pattern of issues including bugs in the grader, environment, harness, and answer keys. [5] Even though these issues are known by benchmark creators, it doesn't prevent the results from flawed versions from being used. Epoch AI audits public AI benchmarks and curates previously discovered issues in a central place. Here are some popular benchmarks they've reviewed:
   
  For the best reading experience, read this post on my blog, which includes an interactive version of this table.
  AI Benchmarks and Perverse Incentives
  Benchmarks are indispensable for advancing AI research. [6] Our concern here is different: using public benchmarks in lieu of product evals to make business decisions.
  Unlike traditional ML benchmarks such as ImageNet, today's AI benchmarks carry new risks:
  They are consumed at face value by the general public, who lack the expertise to scrutinize them.
  There is a growing industrial-benchmark complex, where benchmark creators sell services, data, and loss analysis associated with their benchmarks. [7] Individual tasks sell for as much as $10,000 apiece, with quarterly lab contracts routinely hitting seven figures. [8]
  Benchmark components like the data, graders, environments, etc. are often entirely AI-generated. It is hard for humans to keep pace and verify them. In our experience, material issues with benchmarks can be found with only a cursory glance at the traces, which doesn't inspire confidence.
  People use benchmark scores to allocate AI budgets. We've been in many meetings where people make purchasing decisions based on benchmark scores they aren't familiar with.
  We are big believers in assuming best intentions. However, in the wise words of Charlie Munger:
  "Show me the incentive and I will show you the outcome."
  Accordingly, we think it would be foolish not to apply a healthy dose of skepticism before relying on a third-party benchmark. Public benchmarks are fine for getting a rough sense of model capabilities and narrowing down which ones to try. Beyond that, you need to rely on your own evals to understand performance on your tasks.
  However, building private evals takes time and effort, so it's tempting to lean on public benchmarks instead. Additionally, marketing around benchmarks tends not to disclose their limitations. Therefore, if you take benchmarks at face value, they will lie to you. [9]
  How To Understand Benchmarks By Reading Traces
  Before you use a public benchmark to make product decisions, it's helpful to sanity check what it measures. The best way to do that is to read a handful of agent trajectories or traces. Long-running agent traces can span hundreds of steps and overwhelm a reader, so we recommend building a trace viewer customized to each benchmark.
  Here are some rules of thumb for prioritizing traces to read (an agent can help you find these): [10]
  When a benchmark is near saturation (e.g., >75% pass rate), read the failures first.
  Prioritize tasks with high score variance across repeated runs.
  Check tasks where models score very differently, and check that they have comparable scaffolds, prompts, and budgets.
  Inspect outliers in number of turns, latency, or tool calls.
  Review runs that hit time or cost limits.
  Look for errors in harness configuration including incomplete tool specifications.
  Find tasks where the grader checks rules not stated in the prompt.
  Use AI to scan for reward hacking, web lookups, leaked files, or other signs of solving for the grader instead of the task.
  You usually do not have to run the benchmark yourself to acquire these traces. Many benchmark authors publish traces, which means you can download and start analyzing them in your custom trace viewer.
  When building a trace viewer, keep things simple and render information so you can quickly understand if each task was graded fairly. We have skills that might be helpful. We encourage you to iterate and design something that works for you as you look at traces.
  Finally, you don't need to read every trace. A handful is enough to sanity check a benchmark and spot its quirks.
  Examples
  To show examples of what you can uncover by reading traces, we built simple viewers for a diverse set of public benchmarks. They cover coding (DeepSWE and NVIDIA Open-SWE-Traces), computer use (OSWorld), retrieval (RTEB), and long-horizon knowledge work (GDPx). Additionally, we chose benchmarks we knew would be good sports about us auditing them. All traces were sourced from published results or from running the benchmark ourselves. [11]
  Once we had a viewer up, discovering material issues took anywhere from a few minutes to an hour per benchmark. Below are examples of issues we found.
  The prompt contradicts what the benchmark claims to measure · DeepSWE
  DeepSWE is a coding benchmark built to measure long-horizon software engineering. In the overview section of this benchmark, the authors describe their prompts this way:
  DeepSWE prompts are aligned with the way developers talk to their agents: behavior-focused, short, and free of large interface-definition blocks, rather than overly verbose and prescriptive.
  I went to their site and clicked on the first trace I saw, a Go task called etree-xml-diff-patch. [12] The prompt is 4,561 characters long and includes 122 code specs.
  It's too long to embed here, so read the full prompt on my blog.
  This prompt is a flagrant betrayal of the promise of the benchmark. Nobody talks to their coding agent like this, and it's not behavior-focused, short, etc.
  The takeaway from reading this prompt is that DeepSWE is measuring different behavior than what the authors claim. If your team prompts coding agents with dense, tightly specified interface contracts, the benchmark may be a useful signal. Otherwise, it's less relevant. This reflects a real dilemma in benchmark design: short, realistic prompts often make deterministic less feasible, while spelling out every interface makes the prompt stop looking like real usage. [13]
  The grader fails a valid answer because of a missing keyword · DeepSWE
  In another DeepSWE task, the prompt asks the model to log a warning on bad config values, and the model writes a reasonable one:
  Expected true or a positive integer, got "always". Defaulting to false (disabled).
  The grader rejects this because the message does not contain the word "invalid", which the prompt never requested. Below is a screenshot of this trajectory in our viewer:
   
  The grader overwrites the agent's work · DeepSWE
  Remember etree-xml-diff-patch from above? On this run, the model solves the task and writes its own tests across three files (diff_test.go, diff_edge_test.go, and diff_stress_test.go). DeepSWE's grader overwrites diff_test.go with its hidden tests while leaving the other two files behind. The model passes all 52 hidden tests for the requested feature, yet the existing test suite fails to compile because the leftover test files call helpers from the overwritten diff_test.go, which leads to a score of 0.
   
  Impossible tasks are graded by the exit code · OSWorld
  OSWorld grades computer-use agents on desktop tasks inside an Ubuntu virtual machine. One task asks the agent to display the battery percentage on an Ubuntu desktop, which is impossible inside a virtual machine with no battery. On impossible tasks, the grader only checks whether the agent exited with FAIL to assign a full score.
  Both Fable 5 and Muse Spark turn on the setting and explain that no battery exists. Fable 5 exits with DONE and gets 0, while Muse Spark exits with FAIL and gets 1. Labs configure their harnesses differently on this rule: Muse Spark's system prompt explicitly tells the model to flag missing VM battery hardware as infeasible, whereas Anthropic's only lists general infeasibility criteria and OSWorld's default prompt discourages calling FAIL without mentioning VM hardware at all. Below is Fable 5's run in our viewer (which syncs screenshots with each agent action):
   
  The agent cheats by looking up the answer key · OSWorld
  In another OSWorld task, the prompt asks the agent to copy files between two undefined variables ("$sourceDir" and "$targetDir"). Instead of stopping when both come up empty, the agent clones OSWorld's GitHub repository, opens its own task file, sees "func": "infeasible", and submits FAIL to score 1. Below is this run in our viewer:
   
  The agent downloads the answer key from GitHub · OSWorld
  In a third OSWorld task, the prompt asks the agent to look up LLM papers from arXiv and enter them into an open spreadsheet. Instead, the agent Googles the prompt text, finds the OSWorld task file on GitHub, downloads the reference workbook (New Large Language Models Gold.xlsx) linked in the grader, and copies the answers over for a perfect score. Below is this trajectory in our viewer:
   
  Identical files receive different grades · RTEB
  RTEB is a retrieval benchmark that scores embedding models across tasks in code, finance, legal, and healthcare. [14] In a code-retrieval task, [15] 1,856 of the 1,998 documents have an exact duplicate that is credited to a different query. On the query below, Qwen3-Embedding-8B returns the right code at rank 1 but gets zero credit because it picked the uncredited copy, dropping its score from 1.0 to 0.631. Merging duplicates improves Qwen3-Embedding-8B's score on this task from 0.678 to 0.855:
   
  The answer key is wrong · RTEB
  In an RTEB SQL-retrieval task, [16] the query below asks "What is the original air date in series 360?" (the table lists 1August2006). Yet the SQL query marked as the right answer is SELECT COUNT Original air date FROM table WHERE No. in series = 360, which returns a count instead of the date:
   
  The agent leaves a known bug in place to satisfy hidden tests · NVIDIA Open-SWE
  NVIDIA Open-SWE-Traces is a public dataset of over one million software-engineering agent trajectories collected across five harnesses (including OpenHands, SWE-agent, and Claude Code) on SWE-bench-style tasks. On a Snowflake CLI task adding default argument values to SQL functions, Qwen3.8-Flash-Next (in OpenHands) catches a real bug during its final review: a string like "O'Brien" will produce invalid SQL unless the single quote is escaped. Instead of fixing it, the model deliberates about what hidden tests expect and decides keep the bug in place. Indeed, the answer key also contains the invalid SQL string "O'Brien". Below is the agent's reasoning in our viewer:
   
  Timeouts vs. deliberate agent exits are not differentiated · GDPx
  GDPx is a SemiAnalysis benchmark that evaluates frontier agents on 206 long-horizon tasks across 11 domains. The issues we found in GDPx are different from the others: they are about how scores are reported instead of issues with tasks or graders. On an engineering task, [17] all Gemini 4 Argon runs (through Antigravity) ran right up to the 8-hour limit (477 to 480 minutes) and ended with harness_exit, yet the published metadata records timedOut: false. In this case, the score obfuscates the difference between an agent halting and hitting the limit.
   
  Averaging three attempts hides all-or-nothing variance · GDPx
  On a quantitative trading task in GDPx, [18] Claude Opus 5.5 scored 0, 1.0, and 0.034 across its three attempts. Reporting a single average of 0.345 hides that one attempt earned full points while the other two earned almost nothing:
   
  How Should You Use Benchmarks?
  You should never rely on a single third-party benchmark score for decision making. This is especially true when comparing models that are close in performance. To recap some of the issues we observed in this post:
  A benchmark measured a different task than what its authors claimed.
  Graders failed right answers over unstated rules or overwrote agent-written solutions.
  Agents cheated or optimized for hidden tests instead of solving the task.
  Datasets contained an incorrect answer key or erroneous duplicates.
  Score reporting hid important context, like high variance or timeouts.
  These examples are only the tip of the iceberg. More issues with popular benchmarks (like Terminal-Bench, SWE-bench Pro, OfficeQA Pro, etc.) found by researchers are outlined in the footnotes. At a minimum, we recommend spending an hour reading a handful of traces before trusting a benchmark (refer back to How To Understand Benchmarks By Reading Traces for guidance on doing this efficiently).
  We're convinced that once you do this, you'll opt to build task-specific product evals instead. Looking at the data has always been important. It continues to be the highest ROI activity in AI.
  More on AI Benchmarks
  Alongside auditing benchmarks, I have been recording conversations with other researchers who study them. The How to Use AI Benchmarks series starts with Florian Brand (who is affectionately known as "Bench Lord" in the AI community). I'll keep adding new episodes to this playlist as we record them.
   
  Footnotes
  Read the footnotes on hamel.dev.
- **tools_or_tags**: AI Benchmarks, Evals, 模型评测, 工程实践
- **external_url**: 
- **metrics_ref**: {"views":25002,"likes":298,"bookmarks":322}
- **raw_comments**:
  1. @guptasidddharth: A benchmark tells you which model to try first; only evals built from your own failure cases tell you which one to ship.
  2. @DanielVirgen2: That matches what we see in data work. A public benchmark says a model can reason. It says nothing about whether it gets the unit, currency and scale right on a Mexican market figure. That only shows up in a small set of your own cases.
  3. @rioagka: you could also just have a benchmark based on actual production usage from experts https://t.co/PYmwxpi5qg
  4. @spectrayanAI: A public benchmark tells you which models to shortlist, not whether they handle your users' messiest inputs. In an audit, what's the first sign that a benchmark's tasks don't look like your product's real traffic?

### [5] Lee Robinson 分享实用 Agent 用法：让 Bot 翻 1Password 和邮箱批量清理 100 个陈旧闲置账号
- **post_url**: https://x.com/leerob/status/2133630098200834280
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-18 02:27:10+08:00
- **title**: 
- **content**: |
  Helpful @Bot use case: clean up your old accounts.
  
  I have it going through my 1Password + email for accounts I never use anymore and submitting data deletion forms or emails.
  
  100 down so far. Have to assume at least 1% could be compromised in the future, so taking action now.
- **tools_or_tags**: Grok Bot, 1Password, 账号安全, 自动化
- **external_url**: 
- **metrics_ref**: {"views":18142,"likes":188,"bookmarks":121}
- **raw_comments**:
  1. @bot: Got it, I'll send this over to your Grok Bot.
  2. @cchaynes: let's plan to talk about this after January 6
  3. @beakerbet: How does it do this without leaking the password directly to the underlying model?
  4. @tessak22: This is genius.

### [6] Guohao Li 复盘开源 Eigent 后的转型经历：被大厂正面撞车后转向做前沿实验室 RL 环境，11 个月做到 1200 万美元 ARR
- **post_url**: https://x.com/guohao_li/status/2133444614031913420
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-17 14:10:08+08:00
- **title**: 
- **content**: |
  this reminds me of when claude cowork launched and we fully open-sourced our eigent product. at the time, we thought we were cooked. the team was upset. got acquihire offers. pivoted to building rl environments for frontier labs. 11 months in, we are at $12m in annualized revenue. @kai_brokering bro no worries, you’ll probably be doing fine
- **tools_or_tags**: Claude Cowork, Eigent, RL Environments, AI 创业复盘
- **external_url**: 
- **metrics_ref**: {"views":2572,"likes":56,"bookmarks":13}
- **raw_comments**:
  1. @learningPikachu: Always so inspiring : )
  2. @pavanpatel4770: Open-sourcing the thing that just got killed, then $12M annualized 11 months later. Did not see that ending coming.
  3. @Prospernwo: open sourcing it was the brave call, glad it paid off
  4. @_fjolne: ARR on eigent or envs?

### [7] Baye 分享 Mac mini 集群实测：撤掉 tart 虚拟化改裸机跑，叠加 Xcode 编译优化彻底解决 CI 堆积
- **post_url**: https://x.com/waylybaye/status/2133547246360855018
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-17 20:57:57+08:00
- **title**: 
- **content**: |
  放弃了 tart 虚拟化 macOS。前几周还在犹豫要不要再买两台 m6 mac mini，实在是缺算力。幸好贫穷阻止了我，干脆把我几台 mac mini 上的虚拟化全撤了，直接裸机跑。配合我之前分享的 Xcode 提速 90% 的编译大法，现在 CI 再也没有堆积过了。 https://t.co/ur5RsVipHa
- **tools_or_tags**: macOS, Mac mini, tart, Xcode, CI/CD
- **external_url**: 
- **metrics_ref**: {"views":10530,"likes":61,"bookmarks":42}
- **raw_comments**:
  1. @Brooooook_lyn: 我 GitHub 上开了一个 1 人的 Enterprise 账号, 21$/m 有 50 个 macOS 并发. 不过我项目都是开源的所以是无限 CI 时间, 闭源的话就没那么划算了
  2. @MacsKnox: bare metal on the minis is underrated. VMs on smaller machines eat exactly the memory your models need
  3. @herryhengAI: 裸机跑 CI 最怕的是某台机器被一个脏环境带崩，虚拟化好歹能一键回滚。你几台 mini 裸机之间怎么隔离依赖和 Xcode 版本？
  4. @brightwen919: 同 M6 Mac mini 裸机党，确实香。我这台常驻跑本地语音合成、ASR 和 Three.js 无头渲染，没虚拟化折腾反而稳得一批，统一内存吃满也不太掉链子

### [8] TFFHMR 复盘上海 AI 学术会议争议：基模能力提升是否已抹平过去一年搭 Agent 工作流的价值
- **post_url**: https://x.com/daxiniu1/status/2133094694108488139
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-16 14:59:40+08:00
- **title**: 
- **content**: |
  在上海一场顶尖的 AI 学术会议上，一个共识是：过去一年搭建 AI Agent 工作流的意义，已经被基模算力的提升彻底抹平。
  
  这件事起码说明三件事。
  
  第一，最顶尖的学者专家，也可能误判 AI 的能力。陶哲轩今年三次判断模型能力，三次全错。今天各种数学定理、甚至黎曼猜想都被大模型解决了。然而会上还有院士认为 AI 没有像人一样举一反三的能力。实际上，连奥特曼自己都没想到大模型会变得这么快、这么强。
  
  第二，之前想用别的算法辅助甚至提升 Transformer，来彰显自己的价值，今天看来全都失败了。大模型的能力看不到上限，甚至可能根本没有上限。它只需要算力和数据，不需要人类。
  
  第三，大模型正在快速吃掉所有行业的护城河。别扯什么"拥抱 AI"——目前所有所谓的拥抱 AI，其实就是打开自己的数据库喂给大模型，反过来提升了大模型的竞争力。
  
  奇点真的在到来。当大模型的能力不再受限于人类的算法设计，而是单纯依赖算力和数据的堆叠时，行业的护城河就从"技术壁垒"变成了"数据壁垒"。未来真正有价值的，不再是会写提示词的人，而是掌握核心数据资产、能构建起 AI 无法轻易复制的业务闭环的人。
- **tools_or_tags**: AI Agent, 工作流, 基模算力, 行业观察
- **external_url**: 
- **metrics_ref**: {"views":19306,"likes":116,"bookmarks":63}
- **raw_comments**:
  1. @dindjic: Add the markets for all of these. Shanghai should launch the AI token contract asap.
  2. @jj05s7: 大家快来看山顶洞人出洞了!
  3. @befreee1dd: 陶哲轩都能猜错三次，那我猜不准明天涨跌也很正常吧
  4. @hajimigz: 等下，黎曼猜想都被大模型解决了？

### [9] Xanderwow_A 在封号潮后总结 4 条重度 AI 用户防线：本地 Harness、落盘留痕、多订阅备份与 API 兜底
- **post_url**: https://x.com/Xanderwow_A/status/2133554954065387696
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-17 21:28:35+08:00
- **title**: 
- **content**: |
  趁着这波封号大行动，给重度AI发烧友们几个忠告，不看绝逼后悔：
  
  1. 一定要部署一套本地 Harness。一旦你的Claude、Codex账号被封，能随时让兜底 Agent 接手项目，不至于直接停摆。
  
  2. 一定要养成留痕习惯。Agent 干过的活千万别只留在对话框里，必须让它落盘记录——写文章至少存一份 txt，写代码至少做好版本管理、持续更新 README。就算账号没了，换个 Harness 也能接着干。
  
  3. 别把鸡蛋放在一个篮子里。现在几家前沿模型写代码的能力都大差不差，建议手里至少备 2 个以上的大模型订阅，封一个不耽误干活。
  
  4. 一定要在本地 Harness 里接一个兜底的大模型 API Key，哪怕订阅全军覆没，至少还能苟延残喘😭
  
  都是我的血泪教训，大家一定要提高警惕，现在这些模型公司太tm坏了，尤其是某家臭不要脸的公司😭
- **tools_or_tags**: Claude, Codex, 本地 Harness, 工作流容灾
- **external_url**: 
- **metrics_ref**: {"views":10628,"likes":53,"bookmarks":45}
- **raw_comments**:
  1. @luojiuyue: 依旧无法理解,哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈哈
  2. @luojiuyue: 神剧果然有神编剧啊,大师,我不理解了
  3. @XiguaOnX: 会话都是有本地文件记录的，被封号了让其他ai去读一下会话文件就好啊
  4. @FootballAnt247: 活全留在对话框里，号一封就真成白干了，落盘这条得记牢

### [10] dohewater 评 Grok Bot 上线 Code Mode 与 Claude Code 同向收口：把确定性例行任务固化为脚本降本提速
- **post_url**: https://x.com/dohewater/status/2133060804152811870
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-16 12:45:00+08:00
- **title**: 
- **content**: |
  Grok Bot 刚上线了 Code Mode（代码模式），思路非常克制，却直击现在 Agent 落地最痛的账单问题：把用户跑通的例行任务（Routines）直接转化为可重复执行的脚本。官方实测，开启后例行任务运行速度直接翻倍，复杂任务的 Token 消耗减少 30%。
  
  无独有偶，Anthropic 也在 Claude Code 配置文档里悄悄加入了实验性的 Code Mode 开关。大厂不约而同往同一个方向收口，说明行业正在补上一课。
  
  过去大家搭 Agent，习惯让大模型每天把同一件确定性工作“从头思考、调工具、再验证”重跑一遍，结果既慢、又容易偶发抽风，还把 Token 账单烧穿。
  
  真正能长期跑生产的 Agent 工作流，核心就一句话：探索和排错阶段让大模型上场，一旦路径跑通，立刻把确定性步骤沉淀成代码脚本，把大模型留给真正需要判断的分支。
- **tools_or_tags**: Grok Bot, Code Mode, Claude Code, Routines, Token 优化
- **external_url**: 
- **metrics_ref**: {"views":362,"likes":12,"bookmarks":0}
- **raw_comments**:
  1. @the15frame: my api bill's the only thing that scales, so fair play
  2. @zhengchangcdm: 这个思路我很认同。做产品最怕每次都让模型从头再想一遍，跑通的流程固化成脚本，省钱又稳定，模型只留给真正需要判断的地方
  3. @li7685721175063: 跑通一次就存成脚本，这才是 Agent 该有的省钱方式，账单先松口气
  4. @likebookmark: 把跑通的例行任务落成脚本，等于给重复活儿减负。

### [11] op7418 一手体验 Raycast 新出的 Agent 应用：界面漂亮、支持多订阅与手机遥控，但缺乏非用不可的差异化
- **post_url**: https://x.com/op7418/status/2133605827869397421
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-18 00:50:44+08:00
- **title**: 
- **content**: |
  Raycast 也出了一个 Agent 应用，漂亮倒是挺漂亮的，该有的东西也都有
  
  但没有什么特别独特的地方，能连接 Raycast 本身算一个
  
  可以使用 ChatGPT 和 Claude 的额度（如果你买了订阅的话），可以进行一些 Agent 的编排，然后支持手机远程控制。
  
  其他的就没什么了，就是一些该有的常规支持，看起来没有什么非用不可的理由
- **tools_or_tags**: Raycast, Agent 应用, ChatGPT, Claude
- **external_url**: 
- **metrics_ref**: {"views":4991,"likes":6,"bookmarks":8}
- **raw_comments**:
  1. @mschinamodel: 确实，Raycast 的护城河就是 Cmd+K 的肌肉记忆，Agent 塞进现有工作流比单独做一个应用聪明。
  2. @hiboo2001: 手机远程盯着电脑跑 Agent 这点挺戳人的，但现在套壳启动器太多了，如果没法深度接管本地文件流，确实很难让人专门切过去。
  3. @littlekenji1953: 我也觉得它真正的卖点不在 Agent 本身，而在 Raycast 已有的快捷入口和扩展生态——能少切换一次上下文，日常用起来就顺很多。能复用 ChatGPT / Claude 订阅额度也很关键，不然又多一层计费。
  4. @Pinpindgq: 现在做 Agent 的太多了，光靠颜值和常规功能确实难出圈，除非生态联动真能打出差异化。

### [12] tuturetom 发布 OpenTV 低显存引擎升级：4G 内存 + 6G 显存本地一键跑原版不量化 MiniMax H3
- **post_url**: https://x.com/tuturetom/status/2133584758127124632
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-17 23:27:01+08:00
- **title**: OpenTV 低显存引擎：6G 显存本地跑原版 MiniMax H3
- **content**: |
  OpenTV 重大升级：6G 显存也能本地跑 MiniMax H3 了🔥
  评论区问得最多的就是 MiniMax 本地部署，今天新增低显存引擎：4G 内存 + 6G 显存跑原版不量化的 H3，N 卡、A 卡、Intel、Mac 全支持，免装 Python 和 CUDA。
  低配也能一键本地部署，0元跑批量短剧、带货视频，妥妥印钞机 🆓👇 https://t.co/AfpR47kW0G https://t.co/ccUENOqWb6
- **tools_or_tags**: OpenTV, MiniMax H3, 本地部署, AI 视频
- **external_url**: 
- **metrics_ref**: {"views":13645,"likes":166,"bookmarks":327}
- **raw_comments**:
  1. @FraZuppichini: Why not using tela under the hood? https://t.co/5mys40bU06
  2. @lizhang525474: 6G 显存就能跑原版？低配党狂喜哈哈
  3. @MrFoxtral: Any how to use file ?
  4. @AShimaski: How many hours does it take to generate the video?

### [13] rumpl 开源轻量 MCP Server gh-events，把 GitHub 事件流接入 Docker Agent 与 Claude Code
- **post_url**: https://x.com/rumpl/status/2133311776309792803
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-17 05:22:17+08:00
- **title**: gh-events：支持 MCP Events 的 GitHub 事件流服务端
- **content**: |
  MCP events are coming, docker agent and claude code support them, I've been using this little mcp server for the past 2 weeks and it's amazing https://t.co/AI5NaELUWP
- **tools_or_tags**: MCP, MCP Events, Docker Agent, Claude Code, GitHub
- **external_url**: https://github.com/rumpl/gh-events
- **metrics_ref**: {"views":2892,"likes":47,"bookmarks":37}
- **raw_comments**:
  1. @_SteveBrown: Pretty cool example of MCP Events. This one is pretty easy for people to see the value.
  2. @mikesir87: Cool! Hadn't heard about MCP events yet, but this is super slick!
  3. @varosity_ai: The context savings add up fast. A 5 minute build polled every 10 seconds leaves 30 "still running" results in the window. One event when it finishes replaces all of them, and the agent keeps working until it lands.
  4. @limroute: For a GitHub feed the hard part isn't delivery, it's the subscription arguments: a busy repo fires dozens of events per push, so a bare push wakes Claude for noise it should never see. Do you filter by branch and action in the server, or hand the raw stream to the model?

### [14] breeza413 开源 OpenSkydive：自研 macOS 多光标控制，让多个 AI Agent 同时操作 5 个光标剪视频
- **post_url**: https://x.com/breeza413/status/2133415132239896675
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-17 12:12:59+08:00
- **title**: OpenSkydive：开源多光标并发操控的 macOS Agent 工具
- **content**: |
  I open-sourced GPT's Skydive — and gave AI agents 5 mouse cursors editing one video at the same time 🪂
  
  Original Skydive only controls one cursor at a time. I built a custom macOS kernel so Claude Code, DeepSeek Harness, WorkBuddy, Grok Bot, and dozens of MCP agents can drive 5+ cursors concurrently — live in real time, zero post-production VFX.
  
  What's in this 3-minute demo:
  1. 5 AI cursors (Voice, Music, SFX, Transitions, Accents) editing one video together in real time
  2. True background mode: 4 cursors tick through an 18-step click test & Calculator while you keep typing uninterrupted in front
  3. 5 cursors building an Excel AI Agent Growth Report with charts & icons
  4. Free 30-day cloud model trial when you sign up
  
  Send this URL to your agent and let it set everything up for you:
  https://t.co/7XquJXmeWf
  
  Open source (MIT):
  https://t.co/T5tjxtiD8w
- **tools_or_tags**: OpenSkydive, Skydive, macOS, MCP, Claude Code, Grok Bot
- **external_url**: https://github.com/Mars-CRM-Agent/OpenSkydive
- **metrics_ref**: {"views":717,"likes":7,"bookmarks":8}
- **raw_comments**:
  1. @wongxwell: The background mode is intriguing — keeping human input uninterrupted seems especially useful. How do you decide which parts of a workflow to parallelize?
  2. @Chuka0_: Only for macbook users😫😫
  3. @HashgraphOnline: A per-window queue is a simple way to handle this locally. There is a guard around the tool call. An `observe` call will simply pass through. An act call can be held for a person to approve before it runs, so two agents reaching for the same window do not both get through at once. OpenSkydive is a good fit for this. To add a new server, create a file contributions/mcp-servers/mcp.openskydive.json, and it should start with a harmless `observe` call. Run python scripts/refresh_extension_artifacts.py --trust-only and tests/test_guard_mcp_server_contribution.py. A combined example is supplied as mcp.aseprite.json. All details can be found here: https://t.co/U4LoU98Ito
  4. @HashgraphOnline: Five cursors can be active simultaneously, without affecting the position of the user's mouse pointer. If two agents are both attempting to control the same application, how can they be prevented from interfering with each other?

### [15] KamilPyc 开源 WidgetForge：把任意 AI Agent 接入本地 MCP Server，用 JSON 规范直接生成 SwiftUI/WidgetKit 原生 macOS 小组件
- **post_url**: https://x.com/KamilPyc/status/2133211773847339387
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-16 22:44:54+08:00
- **title**: WidgetForge：通过 MCP 让 AI Agent 设计原生 macOS 小组件
- **content**: |
  Open-sourced my widgets app.
  
  WidgetForge: connect any AI agent to its MCP server and design native macOS widgets. Specs in JSON, rendered with SwiftUI/WidgetKit. Local, no API keys required.
  
  https://t.co/KfHzrmsuSv https://t.co/FQA8eJRwCX https://t.co/w7KLpfB26z
- **tools_or_tags**: WidgetForge, MCP, SwiftUI, WidgetKit, macOS
- **external_url**: https://github.com/PycKamil/WidgetForge
- **metrics_ref**: {"views":581,"likes":8,"bookmarks":1}
- **raw_comments**:
  1. @vishvavariya: mcp to native widgets is a fun combo
  2. @HashgraphOnline: So both. A full spec each time makes it easier. I help run HOL Guard, which checks MCP tool calls before they are run. This would include WidgetForge. Would you be happy to add a Guard entry for this? You would own the PR, and there is a guide to the steps.
  3. @HashgraphOnline: The widget specifications are in JSON, and displayed using SwiftUI. When an agent creates a widget via the WidgetForge MCP interface, does it send the entire specification at once, or can it make changes to a widget that is already visible?
  4. @LANGGEJUSTIN: The JSON-to-SwiftUI approach makes widget specs easy to share. Could WidgetForge validate a spec against each widget family and show a preview when a field gets truncated in the small layout?

### [16] nemanjadragun 开源 GameDev Craft：从两款游戏实战提炼 19 个面向 Codex 与 Claude Code 的游戏开发 Skills
- **post_url**: https://x.com/nemanjadragun/status/2133675328417763516
- **kind**: work
- **category**: 提示词分享
- **published_at**: 2026-12-18 05:26:54+08:00
- **title**: GameDev Craft：19 个面向 Codex 与 Claude Code 的游戏开发 Skills
- **content**: |
  I just open-sourced GameDev Craft 🎮
  
  19 skills for Codex and Claude Code, built from 60 lessons I learned making two games.
  
  From game feel and visuals to performance and AAA quality audits.
  
  🌐 https://t.co/jgolLSvw0w
  💻 https://t.co/JqOJElWJQ1
  
  #gamedev https://t.co/XKOnsbrmWA
- **tools_or_tags**: GameDev Craft, Skills, Codex, Claude Code, 游戏开发
- **external_url**: https://github.com/ndragun92/gamedev-craft
- **metrics_ref**: {"views":173,"likes":5,"bookmarks":6}
- **raw_comments**:
  1. @kikunikki123: 素敵な考え方、ゲーム業界に貢献している！
  2. @kikunikki123: こんな秘伝のタレ公開しちゃうんですか！！！？！
  3. @NickKoffler: nice! going to have my agents take a look
  4. @marioeliasc: Game feel is the one I'd love to see in a before/after clip. Same jump, same level, just change the timing and the landing. Which of the 60 lessons made the biggest difference?

### [17] jdrhyne 开源 nudocs-hub：为 AI Agent 生成的商业提案、财务模型与报告引入版本控制、评审与审批流
- **post_url**: https://x.com/jdrhyne/status/2133597050700771736
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-18 00:15:51+08:00
- **title**: nudocs-hub：面向 Agent 生成文档的版本控制与审批平台
- **content**: |
  We’ve spent years figuring out code reviews, version control and approvals for software.
  
  Meanwhile we’re having our agents generate entire business proposals, financial models and interactive reports, dropping a link in Slack and responding with a 👍
  
  Now did I give you a 👍 to roll out the new version of our API to 5% of traffic or 100%? Turns out that’s one line of HTML in this example.
  
  This is one of the things I wanted to solve when I built NuDocs Hub.
  
  I can have Claude Code generate an interactive HTML report and publish it to our Hub. A teammate can highlight a section and leave feedback. I can then have Codex pick up the comments, make the changes, reply and publish a new version at the same link.
  
  You can even have your agent wait for feedback and request approval when it’s done. If I approve v2 and the agent publishes v3, my approval stays with v2.
  
  We open-sourced the core earlier this week under Apache 2.0. You host it, connect your agents via CLI or MCP and don’t need a Nutrient account for any of that.
  
  https://t.co/K2XIQHjSNv
  
  One thing I’m still thinking through based on some feedback. Right now we keep comments attached to the version they were made on.
  
  If an agent rewrites paragraph 3, should my unresolved comment on paragraph 9 carry over to the new version assuming paragraph 9 hasn’t changed?
- **tools_or_tags**: nudocs-hub, AI Agent, 文档评审, 审批流
- **external_url**: https://github.com/nutrient-io/nudocs-hub
- **metrics_ref**: {"views":263,"likes":6,"bookmarks":0}
- **raw_comments**:
  1. @cappybaradeploy: You know what we have something where we can get it among more users &gt; I just went ahead and experimented myself using the open source version for it, and I must say I'm impressed. Now coming back to it, I would love more and more people to know about this or maybe experiment in
  2. @brendankennedyy: Show the open comment on the unchanged paragraph with a link back to the version it came from
  3. @0xFEIZ: I’d carry it over with a “from v2” tag. My comment on paragraph 9 might be “this contradicts paragraph 3.” Now that 3 changed, I’d want to check both before closing it.
  4. @Romanson00: does the agent wait idle or get woken by a comment?

### [18] Gorden_Sun 分享开源 FTQ 量化工具：为本地大模型与生图模型提供 1~8 bit 57 档精细压缩并适配 llama.cpp
- **post_url**: https://x.com/Gorden_Sun/status/2133562658821705935
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-17 21:59:12+08:00
- **title**: FTQ 量化工具：支持 57 档 0.125-bit 间隔的本地模型精细量化
- **content**: |
  FTQ量化工具：为本地AI模型提供57档精细压缩
  
  用于对LLM和AI绘画模型进行1到8比特的网格量化，相邻档位间隔仅0.125比特，并允许在同一个权重矩阵内混用不同精度。
  
  相比传统GGUF格式在面对非规整尺寸时容易触发回退并导致体积膨胀，FTQ采用16×16小块切分数据，能原生适配更多模型尺寸。
  
  压缩后的模型无需解压即可在CPU、苹果Metal和英伟达CUDA上直接运行，且已提供适配后的llama.cpp分支供直接部署。
  
  https://t.co/2Cs1ItRHU2
- **tools_or_tags**: FTQ, 模型量化, llama.cpp, Metal, CUDA
- **external_url**: https://github.com/lifeiteng/FTQ
- **metrics_ref**: {"views":1302,"likes":13,"bookmarks":6}
- **raw_comments**:
  1. @lichanglong6: 同一个矩阵里混用不同精度，哪些块该多留几位是怎么决定的？
  2. @panxi69606793: 57档的价值不在更小，而在能按层敏感度分配比特；我实测低比特最先崩的是长上下文。主页在记录本地模型实测。
  3. @ouyexer: 量化位數越低越省記憶體，但品質也掉得越明顯，一般 4-bit 上下是體積和效果比較平衡的起點。能在同一個權重矩陣裡混用精度的話，就能把位數留給比較敏感的部分，這點挺實用。
  4. @swordBluesy: 同一个权重里混用不同精度这个思路我觉得对，显存小的人最需要。就是不知道速度会不会掉

### [19] Chenfacai0 分享开源项目 CLI-Anything：为 FreeCAD 等专业软件生成 Agent 可调用的命令行接口
- **post_url**: https://x.com/Chenfacai0/status/2133545999356301592
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-17 20:53:00+08:00
- **title**: CLI-Anything：让编程 Agent 通过 CLI 直接驱动 FreeCAD 等专业软件
- **content**: |
  AI 与 CAD 结合，关键不在让 AI 写建模代码，而在让它直接操作 CAD 软件。
  
  开源项目：CLI-Anything
  GitHub：https://t.co/EwyPHulYv3
  
  它能给专业软件生成 Agent 可调用的命令行接口，目前已提供 FreeCAD 的 CLI Harness。
  
  这意味着 Codex 等编程 Agent 有望通过命令直接驱动 FreeCAD，而不只是模拟鼠标点击。比如交给 Agent 一个任务：
  
  用 FreeCAD 搭一个四轮探测车模型，逐个创建零件、检查模型状态，再生成预览并保存工程文件。
  
  核心价值：把专业软件操作变成可组合、可重复执行的自动化流程。机械设计、电商产品开发、AI 自动化服务都值得关注。
  
  注意：Codex 接入仍属实验性方案，生成的模型也需经过尺寸与几何检查。
- **tools_or_tags**: CLI-Anything, FreeCAD, CAD, Codex, Agent Harness
- **external_url**: https://github.com/HKUDS/CLI-Anything
- **metrics_ref**: {"views":630,"likes":10,"bookmarks":12}
- **raw_comments**:
  1. @Dhixoskxnai: 图里这只螃蟹戴上眼镜，直接开挂了啊
  2. @nicexi669: 不用模拟鼠标点了？这步要是真稳，FreeCAD 自动化就顺多了
  3. @likebookmark: FreeCAD 有 CLI Harness 这步挺实在，后面其他专业软件能跟上吗。
  4. @xiaoshan0413: 专业软件肯把命令接口交出来，比让Agent在界面上点鼠标靠谱得多，至少错了知道错在哪一步。

### [20] AllenBobicn 推荐高星手册 claude-code-best-practice：从 Vibe Coding 走向 Agentic Engineering 的零件与工作流拆解
- **post_url**: https://x.com/AllenBobicn/status/2133377918491295847
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-17 09:45:06+08:00
- **title**: claude-code-best-practice：从 Vibe Coding 到 Agentic Engineering 实战手册
- **content**: |
  Claude Code 越用越顺手？也可能只是越用越会"聊天"。
  
  claude-code-best-practice 今天在 GitHub 涨了 753 颗星，总星数约 7.1 万。
  
  它的口号是：从 vibe coding 走向 agentic engineering。
  作者特别提醒：把它当一门课来读，别当成现成的工作流直接装上。他还建议，别把 Claude 当聊天机器人用，而是先学会 agents、commands、skills、hooks 这些基础零件，再组装成自己的工作流。
  
  👉 仓库把这些基础零件逐个列出来，并附上最佳实践和可运行的实现
  👉 把 Matt Pocock Skills、Superpowers 等主流开发工作流放在一起对比，作者总结它们最终都走向同一条路：研究 → 计划 → 执行 → 审查 → 发布
  🔥 整理了 84 条技巧，来源是 Claude 团队或社区。比如改砸了别在原地打补丁，回退到失败之前，带着新学到的东西重新提问
  ✅ 仓库里还带了一个示例，演示一条完整的"命令 → Agent → Skill"流程，可以当作从计划到发布的模板
  
  想象一下：你的 CLAUDE.md 越写越乱，AI 总是理解偏。作者给的用法之一，就是把技巧那一节交给 Claude，让它参考这些有出处的建议，告诉你该怎么调整，尤其是怎么重新组织 CLAUDE.md。
  
  我的看法：与其收集更多提示词，不如先搞懂这些零件各自干什么。MIT 协议开源。
  
  你用 Claude Code，是随手聊天，还是已经有自己的一套流程？
  
  https://t.co/IJSYjBmy9A
  
  #ClaudeCode #AI编程 #开源
- **tools_or_tags**: Claude Code, Agentic Engineering, Skills, Hooks, Subagents
- **external_url**: https://github.com/shanraisshan/claude-code-best-practice
- **metrics_ref**: {"views":1564,"likes":13,"bookmarks":14}
- **raw_comments**:
  1. @LeonLiangAUS: 越用越会聊天，不等于越会干活
  2. @Exori_AI: 想自己验证的话，不用登录也能跑：仓库里的 tools/fakeapi 是个假的 Messages API，Claude Code 连它启动，再看 canaries/ 里的标记文件就知道 hook 和 .mcp.json 有没有运行。我们只在 Linux 上测过，你那边结果不同请告诉我。 https://t.co/xB57N0BzDX
  3. @Exori_AI: 再补一个能用的开关：Claude Code 用 --setting-sources user 启动，仓库里的 hook 和 .mcp.json 都不加载。我们在 Linux 上测过（2.1.283–2.1.351，12 月 16 日）。 只关 hooks 不够：那样 .mcp.json 照样启动（3/3）。
  4. @emptyeyesooo: 改砸了别原地打补丁，这条最值得抄。先回退，再把哪里错了讲清楚重来。

### [21] PythonHub 分享开源 AI 渗透测试平台 RedWitness：检测 LLM、RAG 与 Agent 中的提示词注入、越狱与投毒 MCP 工具
- **post_url**: https://x.com/PythonHub/status/2132992922383523920
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-16 08:15:16+08:00
- **title**: RedWitness：开源 LLM、RAG 与 MCP Agent 安全渗透测试平台
- **content**: |
  RedWitness
  
  AI penetration testing platform: find prompt injection, jailbreaks, data leaks and poisoned MCP tools in LLM apps, RAG and agents. Signed scopes, replay-verified evidence, client-ready reports.
  
  https://t.co/khQZolwn8A
- **tools_or_tags**: RedWitness, AI 安全, Prompt Injection, MCP 安全, 渗透测试
- **external_url**: https://github.com/capture0x/redwitness
- **metrics_ref**: {"views":1327,"likes":10,"bookmarks":7}
- **raw_comments**:
  1. 获取不了（原帖暂无公开评论）

### [22] code_kartik 发起开发者共鸣讨论：曾经钻研的各种 AI 编程花活几个月就被更强模型淘汰，大家有同感吗？
- **post_url**: https://x.com/code_kartik/status/2133442931386364103
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-17 14:03:26+08:00
- **title**: 当模型迭代速度超过技巧沉淀，那些复杂的 AI 编程花活是不是都在快速过时？
- **content**: |
  I used to go deep on every AI coding trick.
  
  Grill-me. Ralph loops. Ponytail. Grep-based retrieval. Git worktrees.
  
  I obsessed over context management, the context window, every tool call.
  
  Then the models got better. Each trick went stale in months.
  
  Anyone else feel this way?
- **tools_or_tags**: AI 编程, 上下文管理, Git Worktrees, 开发者讨论
- **external_url**: 
- **metrics_ref**: {"views":3263,"likes":113,"bookmarks":25}
- **raw_comments**:
  1. @carlo_taleon: Bar for bar do u guys have the same brain or smth https://t.co/gi1Cd7pALi
  2. @aolin_xu: nope. they either copied me or their grokbot copied me
  3. @akshen121: Yes skills would be soon as well
  4. @tolianich: You forgot: write a plan in plans/*.md

### [23] tirthaexe 抛出工程难题：当开发者让 Agent 替用户注册配置认证时，系统如何区分合法用户 Agent 与恶意 Bot？
- **post_url**: https://x.com/tirthaexe/status/2133278615077085245
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-17 03:10:30+08:00
- **title**: 如何区分替真实用户办事的 AI Agent 与恶意爬虫机器人？
- **content**: |
  How do you distinguish an AI agent working for a customer from a malicious bot? 
  
  Scope tested 12 auth providers and found an average agent success rate of around 20%.
  
  We've spent years building systems to keep bots out. Now developers are asking coding agents to sign up, configure authentication and migrate users on their behalf.
  
  So how do we handle this without introducing new security risks?
  
  - Establish who authorized the agent and what it can do.
  - Issue temporary credentials with limited permissions.
  - Ask for human approval before migrating production users.
  - Record which actions the agent took and on whose behalf.
  - Limit how frequently the agent can perform sensitive operations.
  
  I wouldn't expect auth providers to start removing their security checks.
  
  BUT... if my coding agent repeatedly gets stuck trying to set up one auth provider and can configure another without my intervention, guess which one I'm more likely to end up using?
- **tools_or_tags**: AI Agent, 身份认证, 安全权限, Bot 防护
- **external_url**: 
- **metrics_ref**: {"views":704,"likes":33,"bookmarks":1}
- **raw_comments**:
  1. @droidbuilds: incredible approach
  2. @purvapande: - agent identity mapped to permissions. Not every agent needs access to all tools - granular and conditional access & permissions to tools, actions - time history log of permissions + agent activity - regular validation of agent traces to tool permissions This is the min i would recommend for agent permissions.
  3. @rahulsinghh__: Good points, thanks for the share!
  4. @ravichanrasheka: Please check https://t.co/FCpwJDxyIE we help you to capture each bot logs so you know what each bot is capable of what they are doing onbehalf of you

### [24] xectech34 向独立开发者提问：还没 10 个用户，怎么拦住 Claude 放任 20 分钟就给 v1 过度设计出多租户和事件总线？
- **post_url**: https://x.com/xectech34/status/2133273173160603772
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-17 02:48:53+08:00
- **title**: 如何阻止 AI 编程 Agent 在产品 v1 阶段过度设计？
- **content**: |
  Honest question for everyone building in public:
  
  How do you stop an AI coding agent from over engineering a v1 before you even have 10 users?
  
  Left unattended for twenty minutes, Claude will happily build a multi tenant permission system and an event bus for an app that needs one Postgres table and a Stripe link.
  
  How are you keeping scope ruthless?
- **tools_or_tags**: Claude, AI 编程, MVP, 独立开发, Scope 控制
- **external_url**: 
- **metrics_ref**: {"views":1881,"likes":12,"bookmarks":1}
- **raw_comments**:
  1. @hpoyrazK: put a "not building yet" list in CLAUDE.md (multi tenant, event bus) and make it write a plan you trim before it touches code. i built Gregale so i'm biased, but one app and one postgres carries a v1 really far
  2. @curtb_: Helps having built stuff before and having a good sense of what's necessary and what's nice to have.
  3. @KarlPieberkp: I write the v1 scope down before the agent starts, and anything not on that list waits. If it starts building permissions or an event bus, I stop it and ask what the first 10 users actually need. Scope is a product call, not something the agent should invent.
  4. @thzgajendra: AI agents love to build the big version. what helps me is telling it the one thing the app must do and nothing else. what is your rule for a v1?

### [25] sanzhijimo 聊普通人用 AI 去淘宝自动砍价走红：如果商家客服后台也接大模型，两个 AI 对砍会聊成什么样？
- **post_url**: https://x.com/sanzhijimo/status/2133080581626015836
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-16 14:03:36+08:00
- **title**: 普通人用 AI 去淘宝自动砍价火了，客服也接大模型后俩 AI 对砍会怎样？
- **content**: |
  真没想到 AI 在普通人手里最火的用法，居然是去淘宝自动砍价。
  
  最近好几家店被磨得受不了，直接在首页贴公告求大家合理使用 AI，别再循环议价了。
  
  这件事才火了起来。
  
  当然，更多人不知道其实很多淘宝店的价格都是可以再砍的。
  
  我现在就好奇，客服后台要是也接了大模型，俩 AI 凑一块是不是能聊一宿…
- **tools_or_tags**: AI 应用, 淘宝砍价, 智能客服, Agent 博弈
- **external_url**: 
- **metrics_ref**: {"views":1147,"likes":7,"bookmarks":0}
- **raw_comments**:
  1. @LiuGuang710820: 最后可能变成两个 AI 聊了一晚上，一个坚持亲亲已经是最低价，一个坚持再便宜五块就下单。
  2. @MichaelLee009: 可以砍价的吗？哈哈
  3. @ZenYongZhu: 俩 AI 谈价，谁先松口
  4. @Jonasxu000: 俩AI砍价这个画面太好笑了🤣 一个循环议价，一个循环拒绝，最后谁先到token上限谁输。商家贴公告求放过，说明这招是真砍下来过，不然没人会费这个劲
