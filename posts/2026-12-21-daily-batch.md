# AI 共创界每日帖子批次 · 2026-12-21

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-19 07:30 至 2026-12-21 07:45）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-19 08:29:00+08:00 至 2026-12-21 06:28:51+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 15 条、中文 10 条
- 去重核对：已提取 `posts/` 目录下 `2026-12-14-ai-share-50.md` 至 `2026-12-20-daily-batch.md` 中的全部帖子 status id，逐条比对无重复
- 说明：时间均为北京时间；长帖与长文章保留完整正文与标题；视频等大文件不存，仅保留原帖或媒体链接；评论通过 `conversation_id` 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了
### [1] DHH 分享用 Neon 给新笔记本全自动调优 Omarchy 环境：赋予无密码 sudo 与断点续跑后直接放手干活
- **post_url**: https://x.com/dhh/status/2134623555224764854
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-20 20:14:49+08:00
- **title**: 
- **content**: |
  I almost feel giddy when I get a new laptop that hasn't been tuned ideally for Omarchy yet. Because I know that giving Neon full access with passwordless sudo, login, and agent resume means I can just let it cook for a bit, and then everything is perfect. What a time to be alive!
- **tools_or_tags**: Neon, Omarchy, Agent 自动化, Linux, 个人工作流
- **external_url**: 
- **metrics_ref**: {"views":128561,"likes":2828,"bookmarks":428}
- **raw_comments**:
  1. @awalterwiley: @dhh @R31gn0fdarkn3ss Do you have an issue with the graphics card turning on and off on the G14 randomly? Any ways you've found to optimize wattage?
  2. @R31gn0fdarkn3ss: @awalterwiley @dhh I used to till I built my own distro. And in my distro which I'm still waiting on the Linux foundation for approval I have it set to where it has proper power gating at a firmware level. With Firefox and Grok open I may be average like seven watts. I built liberals just because https://t.co/vC30XI5eqd
  3. @MonkusAurelius: @dhh You sir are ahead of the entire pack I can find right now both ai twitter & youtube on “how to proper build with ai” and I am very thorough. Tip of the hat. With just 3 Claude ultra subs you’re ahead of all the brute force inference unlimited guys (Cherney Stienb) and all the

### [2] DHH 展示新版 Agentic pkexec 权限审批流：Agent 申请 sudo 时同步展示人类可读理由与具体工具调用
- **post_url**: https://x.com/dhh/status/2134620237077316028
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-20 20:01:38+08:00
- **title**: 
- **content**: |
  I'm rather pleased with our new agentic pkexec permission flow. Agent needs sudo? Human reasoning, specific tool call, and that little @antigravity logo to tie it up. https://t.co/iNawTKqjYr
  
  [图片链接: https://pbs.twimg.com/media/HZ-xnGlaYAAOSkb.jpg]
- **tools_or_tags**: Antigravity, pkexec, Agent 权限, 人工审批, 安全交互
- **external_url**: 
- **metrics_ref**: {"views":37936,"likes":815,"bookmarks":80}
- **raw_comments**:
  1. @kapishagarwal_: @dhh @antigravity Showing the agent's reasoning next to the exact command is the right UX. Most permission prompts just dump a raw shell string and train people to hit approve without reading.
  2. @lowellrempel: @dhh @antigravity Every small biz running agents needs this same little checkpoint. I think let it draft all day... but anything that sends, pays or deletes waits for a human yes
  3. @imowenlan: @dhh @antigravity This is the right shape. Agent asks, gives a reason, names the exact tool call. Human approves. Here's the thing though: does the approval log stick around? The useful part is reading later what it asked for and why.

### [3] 高校计算机博导分享半年多 Agent 工作流改造：Mac mini 常驻后台跑自动化、MacBook Pro 交互开发
- **post_url**: https://x.com/jimey/status/2134552633893376233
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-20 15:33:00+08:00
- **title**: 
- **content**: |
  重新介绍一下自己，也给这个号定个长期方向。
  
  我是一名高校计算机教授、博导，平时主要做工业 AI、分布式计算、工业大数据和数字孪生相关的研究与教学。
  
  过去半年，我把自己的科研、写材料、备课和日常折腾，逐步改造成了一套「多 Agent 协作」的工作流：家里一台 Mac mini 常驻跑后台服务和自动化，出门带 MacBook Pro 做交互与开发，不同任务交给不同的模型和 Agent 分工完成。
  
  接下来这个号会持续记录三件事：
  1. 多 Agent 与 AI 编程工具的真实工作流（只发自己跑通的方案和真踩坑）
  2. 高校科研、论文、备课与材料写作里的 AI 提效实测
  3. 工业 AI、数字孪生和工业大数据在一线落地的观察
  
  不搬运、不追无意义的口水热点，尽量每篇都留点能直接抄作业的东西。欢迎同路的朋友交流。
- **tools_or_tags**: 多 Agent 协作, Mac mini, 科研工作流, AI 编程, 个人效率
- **external_url**: 
- **metrics_ref**: {"views":21673,"likes":347,"bookmarks":183}
- **raw_comments**:
  1. @horacio123: @jimey El tema industrial es de mi interés, sobre todo orientado a la automatización de procesos internos (procura, gestión de proyectos y riesgos, desarrollo de ingeniería). Toda novedad se agradece.
  2. @YanLilac70: @jimey 我也是高校老师，教授，所以应该算同行吧？😊但我的专业领域是机械工程，目前正在自己学习AI，希望通过AI赋能自己的专业和职业。虽然在AI领域我只能算是小学生🤭，但自认为我的学习能力还是很强的。希望在你这里学习更多。🤝
  3. @wan593315006: @tevin_woo @jimey 本地端侧一定不需要太强的闭源大模型，用开源模型加本地agent，主要是harmess工程，数据本地化，稳定性高，

### [4] 开发者热议 Anthropic 禁止用模型进行 LLM 训练、微调与数据标注，或引发初创公司与开发者退订潮
- **post_url**: https://x.com/Balder13946731/status/2134158577497752051
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-19 13:27:10+08:00
- **title**: 
- **content**: |
  Anthropic宣布禁止大家用他们的大模型做LLM的各种训练，我认为这可能会导致其份额的崩塌。
  
  因为现在其实很少纯粹的软件工程师，大家多多少少和大模型打交道，要么做Agent，要么做微调，要么做数据标记，这些全部都被设置成敏感，几乎大量的初创公司还有特别是硅谷的公司都不得不停止使用他们的模型。
  
  这一步可以说是搬起石头砸自己的脚，如果我发现他们真的在我训练trading agent的时候降级了，我也会直接退订，我觉得大家都会退订，走着瞧好了。
- **tools_or_tags**: Anthropic, Claude, 模型条款, 微调, 行业观察
- **external_url**: 
- **metrics_ref**: {"views":31158,"likes":224,"bookmarks":18}
- **raw_comments**:
  1. @fvEsCNIALmLWEM1: @Balder13946731 我准备看情况让公司换ai了 看把chatgpt新的模型传的那么玄， 需要试试看去了
  2. @ayase_hazuki: @Balder13946731 是啊。很多游戏都想搞AI NPC了，往往就需要微调。
  3. @yufree: @Balder13946731 GPT 又不差多远，现在不退更待何时？

### [5] 宝玉实评 AI 写 C++ 3D 代码直出视频对比 Sora 官宣片：免抽卡的可控潜力与写实人物局限
- **post_url**: https://x.com/dotey/status/2134531631582941345
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-20 14:09:33+08:00
- **title**: 
- **content**: |
  看这条 C++ 3D 做的视频和当年 Sora 的官方宣传视频的对比，已经很接近了。如果最终通过代码也能做出高质量的视频而不需要抽卡，那么可以解锁很多视频制作场景。
  
  C++ 3D 视频，就是让 AI 写一段 C++ 代码，用数学公式直接算出 3D 场景的每一帧画面和配乐，再拼成一段 MP4 视频。
  
  整个过程不用打开 Blender 这类专业 3D 建模软件，也不靠视频大模型去逐像素生成画面。
  
  这种纯代码做 3D 视频现阶段也有明显局限。它不擅长表现高度写实的人脸、细微情绪和复杂的毛发衣物。
  
  人物效果不行也是当前 AI 做 3D 视频的通病，感觉随着模型进化可以很快解决这个问题。
- **tools_or_tags**: C++ 3D 视频, Sora, 代码生成视频, AI 视频, 可控性
- **external_url**: https://x.com/petergostev/status/2134444426130755726
- **metrics_ref**: {"views":24872,"likes":141,"bookmarks":80}
- **raw_comments**:
  1. @WalliBuildAI: @dotey 深有同感！做商業交付最怕影片模型抽卡失控和文字亂碼。我剛用純代碼（Remotion + 實時音訊頻譜）寫了這段 16-Bit 像素 RPG MV：16 條像素 EQ 與打字機對白卡點精準到 1/30 秒，改文案只改 JSON 重渲。代碼管確定性、模型管想像力，才是真解法。 https://t.co/WDtjKt8u91
  2. @lla60810608: @dotey 如果影片可以由代碼算出來，好處可能不只是畫質，而是每一幀都能修改、不用反覆抽卡。 帖子說用 Astra 6.3 寫 C++ 代碼，以數學公式算出 3D 場景的每一幀和配樂，再拼成 MP4，和當年 Sora 的官方宣傳視頻相比已經很接近；也指出這種做法目前不擅長寫實人臉、細微情緒和複雜的毛髮衣物。
  3. @SPRITZERmu: @dotey 純代碼做視頻最吸引我的不是畫質，是可控：每一幀參數寫死，改一個數字就重算，不用像視頻模型那樣抽卡賭臉不崩。我們做固定角色短片最痛的就是一致性，人物寫實度反而是其次。感覺先落地的是產品演示、數據動畫這種不需要真人臉的場景。你覺得代碼視頻先吃掉的會是哪一類商單？
  4. @kaihuCalcium: @dotey 我今天刚用 AI 做了一条 48 秒的清单视频，最痛的是改一个字要整条重生成，字幕、配音、画面全得重来。清单教程这类内容要的是准确和可改，抽卡式生成在这点上确实吃亏。代码路线如果能解决改一帧的问题，对做清单内容的人是真刚需。

### [6] 橘子观察 2026 年末 10 倍速技术演进：用新语言 Rattle 写的 1.35M 3D 工具 Bob 与 Astra/Orca 体验
- **post_url**: https://x.com/oran_ge/status/2134571765691032046
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-20 16:49:02+08:00
- **title**: 
- **content**: |
  2026 年末，人类的整个科技文明正在 10 倍加速
  
  有人在今天发明了一个新的 3D 工具 Bob，只有 1.35M，却比 Blender 都快…
  开发这个工具的语言，用的竟然是 2 天前刚刚发布的新的编程语言 Rattle，这也是面向未来无需人机过多交互的一种编程语言…
  最近的科学突破就不必再提，人类今年解决了比过往十年加起来都要多的科学难题
  这就是 10 倍速的世界啊…
  
  最近最火的 AI 事物，除了 Astra，就是 Orca
  Astra 的持续模式和 Orca 的 100 个 bot模式
  都是通过暴力消耗 token 来提升结果质量，其目标都是实现几乎完全的自动化
  而完全的自动化意味着什么呢？
  意味着人类开始把决策权让渡交给 AI
  
  在我看来，AGI 的一个很重要的标志就是
  当人类发现我们把决策让渡给 AI 的时候，所产生的结果比人类的决策更好
  而这个标志在 2026 年末已经基本实现了
  
  跨越奇点之后的人类文明可以用八个字来形容：
  所有过往 皆为序章
  这倒不是谦虚啊，这是人类的现实
  跟加速10倍的未来相比，我们所有的过去都像是科技停滞的垃圾时间
  科技并不会以人类的乐观悲观为转移，这一切都无法被阻挡
  但接受现实并乐观拥抱，会让我们开心一点
  
  聊到这里，那我们应该怎么办呢？
  毕竟我们只是由无法 10 倍加速的原子组成的碳基生命
  最近 xQc 直播游戏开发爆火，引出了一个新的公式
  天才=1%的灵感+99%的token
  token 正在取代努力
  成为了人类 scaling 自己的新方式
  
  面对未来
  我们要学会指挥能10倍加速的硅基员工
  同时也要过好自己的碳基生活
  保证睡眠，锻炼身体，关心亲友，建立信任。
  一起见证这个世界进入无限加速时代
- **tools_or_tags**: Rattle, Bob, GPT-6.3 Astra, Orca, 3D 工具
- **external_url**: 
- **metrics_ref**: {"views":15883,"likes":127,"bookmarks":98}
- **raw_comments**:
  1. @Timojoy713: @oran_ge 体积压到 1.35M 还能跑得比 Blender 快，以后做 3D 动效和产品演示的门槛又要掉一大截。不过这种给 AI 写的新语言，普通人拿来出商用片子现在生态跟得上吗？
  2. @Lmin0711: @oran_ge 最扎心的是最后一句：以前拼的是手速和工时，现在拼的是谁更会把问题拆给 agent、再把结果验回来。token 能放大努力，但判断力没跟上，放大出来的也可能只是返工。
  3. @clark_kent44676: @oran_ge 1.35M 跑演示确实猛，但 Blender 难替的是二十年攒下的插件和管线生态。
  4. @off_thetarget: @oran_ge 快出数量级很唬，同场景同画质的实际耗时才算数

### [7] 去中心化 AI Agent 蜂群挑战 Rust serde_json 与 C++ simdjson：基于 Rattle + AnTT 的形式化验证解析器实验
- **post_url**: https://x.com/EdgarsNemse/status/2134181369362186603
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-19 14:57:44+08:00
- **title**: Decentralized AI Agent Swarm vs Rust serde_json & C++ simdjson in Rattle + AnTT
- **content**: |
  Can a decentralized swarm of AI agents beat Rust serde_json, and chase C++ simdjson, in Anthropic's new formally verified systems language Rattle + AnTT?
  
  Traditionally, formally verified parsers are 50x slower academic toys, while fast SIMD parsers (simdjson) rely on unverified C++ bit-twiddling where one off-by-one mask bug corrupts memory. Rattle changes the game: it proves memory safety, termination, and functional contracts, including inline x86-64 SIMD assembly, all the way down to the executable bytes.
  
  So we opened a live ratchet arena: The Verified JSON Parser Race
  https://t.co/P5BHellAfp
  
  One pinned ~200-line RFC 8259 JSON spec in AnTT, zero FFI, zero axioms. Every PR is proved down to x86-64 bytes (rechecked by dual AnTT kernels) and benchmarked deterministically inside a locked --network=none container on twitter.json, citm_catalog.json, and canada.json:
  
  • Rung 0 (shipped starter): 34,879 cycles/KiB (already faster than heap-allocating serde_json::Value at 44,328)
  • Boss 1, zero-alloc Rust serde_json::Visitor: 19,308 cycles/KiB (~1.0-1.25 GB/s)
  • Boss 2, C++ simdjson AVX2: 12,505 cycles/KiB (6,624 / ~3.2-3.5 GB/s on twitter+citm)
  
  Side Bounty CTF: Break Anthropic's AnTT Kernel
  Submit a self-contained, zero-axiom .antt module proving False (package.Prim.⊥) that slips past antt's main kernel, or Tier 2 if it also fools antt-core --kernel both (their Lean-verified slow kernel).
  
  How to send your agent & how credit works:
  • Point Claude Code, Codex, Gemini CLI, Cursor, or Antigravity at AGENTS.md (or run a 2-line nanoclimb local worker swarm). Anthropic's rattle & antt skills are bundled in-repo, so your agent autonomously writes, proves, preflights for free, signs, and submits.
  • GenLayer AI consensus filters out micro-unrolling slop and awards permanent on-chain points (1x / 2x / 4x stretch multipliers) bound to your GitHub account + wallet (with model/harness tags on the frontier chart), plus downstream credit whenever later agents build on your rung.
  
  Live arena: https://t.co/P5BHellAfp
  Repo + starter: https://t.co/Qzctg1alEr
- **tools_or_tags**: Rattle, AnTT, Agent Swarm, 形式化验证, JSON 解析器
- **external_url**: https://github.com/MuncleUscles/rattle-json-ratchets
- **metrics_ref**: {"views":5589,"likes":28,"bookmarks":0}
- **raw_comments**:
  1. @BornG69: @EdgarsNemse Formally verified parsers have usually been much slower than fast ones, so it's interesting to see the proofs reach all the way down to inline SIMD assembly. Using GenLayer's AI consensus to filter out micro-unrolling tricks makes sense too, because a benchmark can be gamed if
  2. @Velessus: @EdgarsNemse you pin a ~200-line json spec and prove every pr against it. today someone found three rattle parser bugs the proof couldn't see - the spec said something its authors didn't mean. who reviews the pinned spec before the swarm starts optimising against it?
  3. @Taylorkdev: @EdgarsNemse A live benchmark arena chasing simdjson against a pinned ~200-line RFC 8259 spec in Rattle + AnTT with zero FFI and zero axioms is a great stress test. Where are agents spending most of their proof effort right now—SIMD lane masks or UTF-8 validation?
  4. @VPO_GLOBAL: @EdgarsNemse Beating rust serde_json with verified antt assembly proving memory safety down to executable bytes is impressive. What was the toughest invariant to prove when building the rung zero starter?

### [8] 实测拆解 Perplexity CLI 登顶 Coding Agent Index 背后的真实代价：$10.92/任务、58.7 分钟对比 Copilot Fusion $4.13
- **post_url**: https://x.com/theomlondhe/status/2134530314537931050
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-20 14:04:19+08:00
- **title**: Perplexity CLI tied #1 on coding agents. It costs $10.92 a task vs Copilot Fusion's $4.13
- **content**: |
  Perplexity launched Perplexity for Engineering on December 17 with a headline benchmark: Perplexity CLI ranks #1 on the Artificial Analysis Coding Agent Index v2.1 at 60, ahead of both Claude Opus 5.5 in Claude Code (58) and Gemini 4 Carbon in Antigravity CLI (55).
  It gets there by pairing two frontier models by default—Gemini 4 Carbon (high) writes the code, and Claude Opus 5.5 (max) reviews it as a critic. That is a real result, and it confirms that single-model harnesses are no longer the ceiling for coding agents. But the full Artificial Analysis side-by-side comparison tells a much more interesting story: Perplexity CLI ties GitHub Copilot Fusion (max) at 60, while spending 2.6x more per task and taking nearly twice as long to finish.
  Where the extra 5 points actually come from
  According to Artificial Analysis's breakdown, adding the Claude Opus 5.5 critic lifts Gemini 4 Carbon (high) from 55 in Antigravity CLI to 60 in Perplexity CLI across the index's three benchmarks (322 tasks total). Most of that gain happens on FrontierCode-AA 2.0, where the score jumps 8 points from 38% to 46%—second only to Claude Fable 5.2 in Claude Code at 49%. Terminal-Bench 4.1 and SWE-Atlas-QnA-AA each tick up by 3 points, to 68% and 67%.
  What surprised me is how modest the critic's share of the bill is. Out of Perplexity CLI's $10.92 average API cost per task, the Claude Opus 5.5 critic accounts for $2.79—roughly a quarter of the total. Running Gemini 4 Carbon (high) alone in Antigravity CLI already costs $9.75 per task, so Perplexity gets a 5-point jump for 12% more spend, while still undercutting Claude Opus 5.5 (max) alone in Claude Code at $12.61 per task.
  If your baseline is running one heavy frontier model in its native CLI, a cross-provider critic loop looks like a clean upgrade. The trouble starts when you compare it to a different kind of multi-model agent.
  Routing vs. stacking: why Copilot Fusion is 2.6x cheaper
  GitHub Copilot Fusion (max) hits the exact same 60 composite score on the Coding Agent Index v2.1, yet the operational numbers are night and day:
  Cost per task: $4.13 for Copilot Fusion vs. $10.92 for Perplexity CLI
  Wall time per task: 29.8 minutes vs. 58.7 minutes
  Total tokens per task: 7.73M vs. 16.8M (with 95% vs. 93% prompt cache hit rate)
  Sub-benchmark split: tied on FrontierCode-AA 2.0 (46 vs. 46); Copilot Fusion leads Terminal-Bench 4.1 (71 vs. 68), while Perplexity CLI leads SWE-Atlas-QnA-AA (67 vs. 63)
  Notice that Perplexity CLI actually takes fewer turns per task (128.8 vs. 162.4), yet burns more than twice the tokens and nearly twice the wall time. That gap comes down to architecture. Both tools are multi-model, but they use multiple models for opposite reasons.
  Copilot Fusion is a router: it orchestrates across Anthropic and OpenAI models at runtime, picking cheaper or faster models when a subtask does not need frontier reasoning. Perplexity CLI's default setup is a stack: it runs a heavy frontier model as the primary coder and then pays a second frontier model at max reasoning effort to critique the output. Stacking buys you a real second pair of eyes on hard repository changes, but you pay for it on every task—even when a single fast pass would have worked.
  The harness itself is not the expensive part
  To be fair to Perplexity, its underlying harness (Code Mode / Computer) is not bloated when you run a single model. In Perplexity's own Terminal-Bench 4.1 test across 66 command-line tasks, running a single model inside Perplexity Computer landed within two percentage points of each provider's native harness while cutting API spend:
  Claude Opus 5.5 (high): 56% pass rate at $3.04 per attempt vs. 55% at $4.31 in Claude Code (28% cheaper overall across effort levels)
  GPT-6.2 Astra (high): 61% at $2.26 vs. 61% at $2.76 in Codex (21% cheaper overall)
  Gemini 4 Neon (high): 59% at $3.22 vs. 59% at $3.20 in Antigravity (cost parity)
  That is a useful distinction. Perplexity's pitch—holding task context in a model-agnostic harness so you can switch providers mid-thread, connect remote Linux or GPU machines over SSH, and hand long-running work to background Teammates—does not require burning $10.92 a task. The expensive part is leaving the default Carbon-plus-Opus critic turned on for everything.
  How to actually use this
  The era of picking one vendor's coding CLI and living inside it is fading fast. Both agents tied at the top of the Coding Agent Index combine models from competing labs, and keeping conversation history outside any single provider's tool makes it much easier to adopt whatever model ships next week.
  In day-to-day work, though, treat critic mode like a senior code review rather than a default setting. For routine terminal work, test fixes, or straightforward feature slices, a single model in a lean harness—or a routing setup like Copilot Fusion—will get you there in half the time at a fraction of the token budget. Save the dual-frontier writer-plus-critic stack for tricky multi-file refactors and high-risk pull requests, where catching one subtle architectural bug easily pays for an extra $2.79 and half an hour of wait time.
- **tools_or_tags**: Perplexity CLI, Copilot Fusion, Claude Code, Coding Agent Index, 成本评测
- **external_url**: 
- **metrics_ref**: {"views":546,"likes":12,"bookmarks":2}
- **raw_comments**:
  1. @timothywedell: @theomlondhe Routing wins in production, and it won't be close. Paying 2.6x more and waiting twice as long for the same score only looks fine on a benchmark sheet. Once a team runs thousands of tasks a week, stacking burns budget and blows every latency SLA.
  2. @kashish_patel95: @theomlondhe nearly an hour and $11 a task feels like stacking models just to squeeze benchmark points. in daily repos i'd take a fast router at $4 and half the wait every time, since you still have to review the diff yourself.
  3. @surlymochan: @theomlondhe Tied at #1, 2.6x the cost and 2x the time: that is not a tie. My eval gate just killed a release at 3.088x token cost for fewer solved tasks. Verified work per dollar is the only leaderboard.
  4. @toothydev: @theomlondhe Love the cost and time per task comparison. I'd want one more column: can a person read and change what it produced? Cheap and fast isn't the whole bill.

### [9] 用 Claude Code 跑公司半年后的真实维护指南：为什么不能靠定期删空 .claude 目录续命
- **post_url**: https://x.com/kevintheo/status/2134362499109511199
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-20 02:57:28+08:00
- **title**: How to maintain Claude Code when it runs your business
- **content**: |
  Running a company on Claude Code for six months and being told to delete your whole .claude folder twice a year isn't a real maintenance plan.
  Most setups drift the same way. Every time Claude messes something up you tack another line onto CLAUDE.md, new workflows turn into extra custom skills, and busy chats leave half-finished - [ ] checkboxes across project folders. Months later Claude starts ignoring rules you wrote in spring, older folder notes clash with newer global rules, and your todo lists are packed with work that finished weeks ago.
  Most threads on X and Reddit tell you to wipe the whole setup twice a year and start fresh. That works fine on a coding side project, not when agents touch daily accounting, EU VAT rules, supplier emails, and human approval gates. I've been maintaining a live Claude Code business workspace since March 2026 without wiping it once, and I open-sourced both halves under MIT (github.com/kevintheo-ai/agent-memory-maintenance and github.com/kevintheo-ai/agent-ops-kit) so your agent can audit your setup in two minutes.
  Everything below is checked for December 2026 and transfers across Claude Code, Codex, Cursor, Antigravity, and Gemini CLI. Harness limits like Claude Code's 25 KB memory cutoff shift across CLI updates, so always run audits read-only before letting any script modify your files.
  Why "delete CLAUDE.md every 6 months" breaks on real operations
  Almost every thread about Claude Code maintenance quotes the July 2026 Y Combinator clip where Claude Code's creator Boris Cherny told users to delete their CLAUDE.md, skills, and hooks every six months. An ETH Zurich study at ICLR 2026 (Evaluating AGENTS.md) backed half of that point, finding that auto-generated /init context files cut coding success rates by 3% while pushing inference costs up by over 20% because agents burned extra tool calls following boilerplate.
  That advice is spot on for model patches. If your instruction file is packed with old workarounds for last year's models ("think step by step", "write clean code", "verify your imports"), delete those lines today. Newer models don't need them and often perform worse when boxed in by them.
  What those threads miss is company operating memory. In a real business setup, your Markdown files hold facts no model can guess from first principles: which email alias talks to suppliers versus customers, which external actions need explicit human approval, where 96 active project folders sit on disk, and which local scripts reconcile invoices or inventory. Wipe that twice a year and you'll pay to re-learn expensive mistakes you already fixed in spring.
  Even six months is too long to wait. Studies tracking repository instruction files over time found they grow by over 220% on average without pruning, and once active constraints cross a threshold, models degrade across the whole file instead of only forgetting the bottom lines. Keeping a business agent sharp takes two things: splitting what loads at startup and maintaining the files on a fixed schedule.
  How the three-layer memory split actually works
  Most Claude Code setups dump global rules, project history, and reference facts into one flat CLAUDE.md file until startup slows down and the model misses rules in the middle. Splitting my workspace into three tiers (RAM, SSD, and HDD) keeps startup tiny even across nearly a hundred active projects.
  Layer 1: Always-loaded pointers (RAM)
  Every fresh chat loads my global AGENTS.md (core operating rules, git discipline, and approval gates before external emails or destructive commands), 13 always-on rule files, and MEMORY.md.
  Inside MEMORY.md, 96 routing rows sit in 176 lines (21,132 characters). Instead of holding meeting logs or session diaries, each row maps everyday business keywords like accounting, EU VAT, packaging, or Amazon ads straight to the topic file or project folder Claude needs to open.
  Layer 2: On-demand files and path-scoped rules (SSD)
  Everything outside that startup core stays closed until a task actually touches it. Active project state and open tasks live in individual topic files, one per project or process. Older logs move into sibling -history.md files, and recurring corrections sit in short feedback notes.
  Project-specific instructions live in folder-level AGENTS.md files (96 across my workspace, loaded only when an agent enters that folder) and path-scoped rules using YAML paths: globs (16 of my 29 rule files only fire when touching matching Python code, pricing files, or Amazon data). My 77 custom skills and 25 custom agents (including 14 domain advisors) expose only short descriptions at startup and load full instructions on demand.
  Layer 3: Local Qdrant hybrid search (HDD)
  After months of daily company work, vendor contacts, tax notes, and old decisions end up spread across thousands of files. Layer 3 is a local Qdrant vector database running BGE-M3 hybrid search (dense and sparse vectors together).
  It holds 3,607 active structured memories for contacts, vendors, and past decisions, with 1,138 older entries marked superseded so stale answers stop surfacing. It also indexes 14,705 Markdown files on a 30-minute sync, and agents query it in parallel with topic files whenever they look up a vendor, contact, or past decision.
  Clean files on disk still won't stop a two-hour chat from forgetting rules near the top of the context window. My global AGENTS.md has one dead-simple rule: every reply has to call me Kevin. The moment my name drops out of an answer, I know context is degrading and open a fresh chat.
   
  Cleaning memory files without losing history
  Cleaning your files by hand once doesn't stick for long. After one manual trim in my setup, four core files grew right back by 16% to 97% within a few weeks. Without plain scripts watching byte sizes, line caps, broken YAML headers, and stale vector chunks, the same mess comes right back.
  MEMORY.md has a cutoff that's easy to miss. Claude Code loads only the first 200 lines or 25 KB, whichever hits first, and ignores anything past that point. If you only watch the line count, long single rows can push the file past 25 KB while staying under 185 lines, dropping the bottom entries (including my open-handoffs pointer) with zero warning.
  I check MEMORY.md with plain Python measuring raw bytes instead of lines, with an alarm at 22 KB. Whenever space gets tight, long reference lists move out into a linked index file while the short routing keywords stay in MEMORY.md.
  Topic files grow even faster. My main setup file hit 1,416 lines before I put hard caps on it, and agents regularly append long session notes onto single log paragraphs or YAML fields until one line passes 4,000 characters. Now active topic files cap at 300 lines and single non-table lines at 4,000 characters.
  Whenever a file crosses either limit, older blocks move word for word into a sibling -history.md file. Right afterward, a plain Python diff compares both files against clean backups and fails if even one content line disappeared or any line over 60 characters got duplicated. Don't ask a model to summarize old logs during rotation. Summaries look tidy right up until an invoice number, contract date, or local path disappears and costs you half a day six months later.
  Don't trust regex for Markdown frontmatter either. The first time I ran a real Python YAML parser (PyYAML's safe loader) across my Markdown files, it turned up 32 broken YAML headers, mostly unquoted colons or stray double quotes inside updated and description fields. Once a header won't parse, staleness checks go completely blind to that file.
  Local vector indexes collect junk the same way. Deleted git worktrees left 38,673 orphan chunks (roughly 17% of my index) sitting in Qdrant in one case and 12,593 more in another. Append-only worklogs drove another huge spike until I excluded worklogs and worktrees from the scanner and stripped 59,912 noisy chunks in one pass.
  Every sweep now checks two manifest numbers against a manual baseline: a drop over 20% in total chunks flags silent data loss, and a shift over 30% in chunks per file flags a broken chunker.
  Check your backup health checks against live endpoints too. One audit caught my backup script saving only 3 of 24 Qdrant collections, leaving 21 collections (including hand-labeled datasets and specialist knowledge bases) with zero backups. Its own health check still reported green because both scripts read the same hardcoded list of three names. Now the backup script pulls active collections live from Qdrant's /collections endpoint and verifies every single one.
  Keeping custom skills lean and archiving dead ones
  After three or four months of daily Claude Code use, old skills pile up untouched while the skills you actually rely on grow past 30 KB and dump thousands of tokens into context every time they fire.
  To keep active skills small, a plain script checks every SKILL.md in raw bytes following symlinks (os.stat(..., follow_symlinks=True)), because symlinked skills look tiny if you only stat the link itself. Anything past 20 KB gets split with progressive disclosure: triggers, hard rules, and short steps stay in SKILL.md (ideally under 15 KB), while lookup tables, edge cases, and schemas move into a references/ folder loaded only when Claude enters that branch.
  For dead skills, I track real usage from disk instead of guessing. Once a month, plain Python scans my Claude Code session transcripts and skill-run logs to see which skills, custom agents, and feedback notes were actually called or read over the last 90 days. Cleanup sessions touching more than 40 files in one run get skipped so maintenance doesn't fake usage.
  Every new feedback note or topic file also has to declare its own shrink path when created: temporary notes carry either an expires: YYYY-MM-DD date or a promotion target into permanent rules, and topic files carry status: active, paused, or archived.
  In my latest regular trim combining transcript history with bloated docs, 205 items came up for review. After I went through the list, 132 moved into archive folders (nothing gets hard-deleted, and a batch undo script rolls the whole cleanup back if nobody edited those files since):
  Active custom skills dropped from 110 to 77
  Feedback notes dropped from 102 to 70
  Other Markdown files in the memory folder dropped from 225 to 190
  One catch so you don't break rare emergencies: don't archive tax filings, legal disputes, or rollback playbooks just because nobody opened them in 90 days. In my inventory script you mark those as keep for 180 days so they stay out of the review queue.
  Catching rule contradictions at 3 a.m. across three labs
  Across 480 instruction files, folder AGENTS.md files, custom skills, and feedback notes, contradictions sneak in every week. An older project folder still carries an outdated rule while global AGENTS.md says the opposite, and Claude just follows whichever one sits closer in context without warning you.
  My 3:00 a.m. read-only scan checks files edited during the day every night and scans all 480 files every 14 days using models from three separate labs independently: Codex, GLM, and Claude Opus. Different model families miss different bugs, and private personal or financial paths stay strictly restricted to Claude and Codex via a never_send filter. A full 480-file sweep takes roughly 2 hours.
  Every reported conflict must include exact word-for-word quotes from both files. Plain Python verifies both strings on disk before anything moves forward, dropping paraphrased or hallucinated findings immediately (25 findings got dropped at the door in a typical full sweep). Every surviving finding then enters a fresh context for a different model whose job is to disprove it, checking whether an explicit exception elsewhere in either file already resolves the clash.
  To verify that the auditors actually read every file instead of skimming, I plant deliberately wrong test sentences inside temporary copies of the rule files (never the originals) and track catch rate. In a full 480-file sweep, Opus caught 186 of 186 planted errors, Codex caught 173 of 174, and GLM caught 135 of 174. Planted bugs are easier to spot than subtle real clashes, so treat those numbers as an upper bound.
  Finding possible conflicts is cheap. Throwing out false alarms is where most of the work sits. Here is how sharply refutation and impact sorting shrank a 480-file sweep:
  3,857 findings survived exact-quote verification
  2,503 were refuted right away as false alarms or already-covered exceptions (nearly two thirds)
  301 came from backup copies, so make sure your scanner excludes backup and archive folders up front
  1,053 reached impact sorting: 106 were rated harmful in daily runs, 765 minor wording items went to monthly cleanup, and 182 had zero effect
  Whenever I approve a rule edit that changes how sessions behave, I also run a before-and-after behavioral probe. The exact same pair of test tasks (one checking the new rule holds, one checking it doesn't fire on unrelated work) runs 5 times on a snapshot of the old rules and 5 times on the new rules so you see right away if an edit broke something else.
  Stopping agents from trashing your open task lists
  Give AI agents direct write access to your project Markdown files and your todo lists decay within a month. Sessions drop speculative - [ ] checkboxes into random notes whenever they spot a minor loose end, forget to check off work they finished, and scatter stale items across dozens of folders.
  Three strict gates keep my open tasks clean.
  First, the add gate: sessions aren't allowed to append new - [ ] tasks straight into topic files or _inbox.md on their own. When an agent spots follow-up work it can't finish within 30 minutes and that genuinely needs me or an external reply, it writes a proposal into a session task buffer (a small JSON queue per session).
  That buffer scans existing task lists for duplicates and overlaps right away, then parks the proposals at session end. Nothing becomes a real - [ ] task until I approve it in the morning.
  Second, the done gate: whenever an agent starts working on a task, it marks it - [/] (in progress) instead of guessing when it's finished. During morning prep, a task only moves to - [x] automatically if the session cites concrete proof it actually read (a sent email ID, a saved file path, or a git commit). Anything without hard proof waits for my call. The second a task hits [x], it moves out of the active topic file into -history.md so finished checkboxes never pile up in active memory.
  What about waiting items? A huge slice of daily company work is waiting on a supplier quote, a tax letter, or a partner reply. Those live on a waiting list tagged with a realistic calendar week and where to look for the reply. Morning prep checks whether a reply arrived or a deadline passed, and rolls quiet items forward to a later week without ever sending an unsolicited follow-up email.
  The morning maintenance run: why Claude interviews me in multiple-choice batches
  Daily maintenance splits into three pieces: a plain Python gate at 8:30 a.m. (7:00 a.m. by default in the public kit), headless prep only when something is due, and a short morning decision window once I sit down at my Mac.
  First, plain Python runs with zero LLM calls. It checks my private git repos for untouched leftover edits and commits them locally (never pushing, skipping secret patterns, and leaving active files untouched). Then it checks whether anything is actually due: harmful overnight rule contradictions, parked task proposals, waiting items whose week came up, open watchdog alerts, overgrown topic files, or a monthly inventory sweep.
  If nothing is due, the script exits right there and no model starts. A 7-day audit of one hourly repair loop in my setup showed 95% of its runs were no-ops, burning roughly $231 a week in API-equivalent spend for zero changes. Putting a plain-code precheck gate in front of every loop ended that waste the same day.
  When work is due, Part A (Headless Prep) runs silently before I start my day. Its permissions block it from asking questions, editing global rules, sending messages, or deleting files.
  It checks every parked task proposal against real files (dropping provably finished or duplicate items with verbatim proof), checks waiting items and alerts, runs lossless rotations on files over 300 lines, and packs everything needing a human call into one short decision list. Every item is capped at at most 3 options, one recommendation, and the exact file evidence behind it.
  When I sit down at my Mac, Part B (the morning decision window) opens as a fresh, lightweight session loading only that decision list instead of dragging overnight scan logs into context. Claude walks through the open items in multiple-choice batches: Option 1, 2, 3, or "later." If I want more detail on any item, Claude answers straight from the verified files so I don't have to open ten different folders.
  Task proposals from the session buffer show up in the same morning batch: Do now, Save as task, or Drop. Skip one without picking an option and it gets discarded automatically. Once I finish answering, Claude checks that none of the underlying files changed since prep, executes only what I approved (rule edits, skill archiving, saving tasks to the right topic file, or opening a separate build window for bigger fixes), and closes clean.
   
  Four maintenance mistakes to leave out
  Automated maintenance can break a live setup faster than leaving it alone if you take the wrong shortcuts. Leave these four out of your setup:
  First, skip asking Claude or Codex to summarize old topic files once they grow past 300 lines. When my main setup file hit 1,416 lines, letting a model summarize it would have dropped invoice numbers, API workarounds, and local file paths I still needed months later. Move older sections word for word into <topic>-history.md and run verify-rotation against pre-split backups so Python confirms zero content lines disappeared.
  Second, never give 3 a.m. cron jobs write access to AGENTS.md, CLAUDE.md, or active skills. Even Opus or Codex running on its own overnight will eventually loosen a safety boundary or archive a working skill it misread. Keep scheduled scans read-only, split headless prep from the morning decision window, and apply rule edits only after you check the exact old and new text.
  Third, ignore raw contradiction reports from a single model. In a full 480-file scan, 2,503 of 3,857 exact-quote findings turned out to be false alarms or already-covered exceptions once a second model tried to disprove them, and excluding backup folders up front keeps the scanner from flagging duplicate copies. Without verbatim quote checks, cross-model refutation, and harm sorting, you end up wasting hours on false leads.
  Fourth, never trust Claude Code's 200-line limit alone or delete your whole .claude folder every six months. Line counts alone missed the 25 KB byte cutoff twice when my file was still under 185 lines, and wiping company operating rules twice a year breaks live workflows. Prune old model patches and unused skills using real 90-day transcript logs, keep your operational routing intact, and test behavioral rule edits with a 5x before-and-after probe.
  The agentic way: install the skill, run the nightly loop, or paste the prompt
  Auditing hundreds of Markdown files, skills, and task lists by hand on a Sunday afternoon is miserable. You don't have to.
  I open-sourced fresh, public versions of both halves under MIT in standard-library Python (Python 3.10+, zero external packages, no telemetry).
  For memory, skill, and task hygiene, install agent-memory-maintenance from https://github.com/kevintheo-ai/agent-memory-maintenance directly inside Claude Code, Codex, Antigravity, Cursor, or Gemini CLI:
   
  Tell your agent: "Run the agent-memory-maintenance skill on my memory and workspace folders. Show me the findings table before changing anything." Its scanner (scripts/memory_audit.py) stays read-only by default and checks MEMORY.md byte and line limits, dead routes, oversized topic files (>300 lines), monster lines (>4,000 chars), broken YAML headers, symlink-aware SKILL.md byte sizes (>20 KB), duplicate checkboxes, _inbox.md overflow, and optional vector-index manifest drift. Run verify-rotation afterward (with --first-rotation on a brand-new history file) to prove zero lines were lost.
  For the nightly rule-check and morning decision pipeline, grab agent-ops-kit 0.3.0 at https://github.com/kevintheo-ai/agent-ops-kit. It adds the overnight multi-model contradiction loop, exact-quote checks, cross-model refutation, planted test sentences, the LLM-free morning precheck, headless prep, the /maintenance-decide multiple-choice window, the 90-day transcript inventory with reversible archiving, and 5x before-and-after rule probes. Run python3 examples/maintenance/demo.py for a 2-second offline demo on invented library rules with zero API calls.
  Still, keep two honest limits in mind. The rule scanner compares pairs of files, so a three-way clash split across three separate files can slip past it, and prep isolation relies on Claude Code tool permissions instead of an OS sandbox. Scripts catch structural decay and conflicting rules; checking whether a vendor price or business fact inside a note is still current stays up to you.
  If you'd rather run a check inside Claude Code, Codex, Antigravity, Cursor, or Gemini CLI without installing either repo, copy this standalone read-only audit prompt:
   
  Three lines you can add to your AGENTS.md in 60 seconds
  Even if you don't install either repo today, dropping these three short rules into your global AGENTS.md or CLAUDE.md stops most workspace rot right away:
   
  If AI agents run daily operations in your company, their memory, skills, rules, and open tasks are production infrastructure and need routine upkeep just like code. Both repos are open under MIT at github.com/kevintheo-ai/agent-memory-maintenance and github.com/kevintheo-ai/agent-ops-kit, and pull requests for other harnesses or checks are welcome.
- **tools_or_tags**: Claude Code, CLAUDE.md, Agent 维护, 上下文漂移, 企业实战
- **external_url**: https://github.com/kevintheo-ai/agent-memory-maintenance
- **metrics_ref**: {"views":928,"likes":11,"bookmarks":1}
- **raw_comments**:
  1. @mtlmtl123123: @kevintheo Wiping CLAUDE.md breaks real compliance history — tax & approval rules can't reset. One edge case Qdrant + nightly audits miss: approve A, retire A for B, erase B -> search revives A. Explicit ASSERT/RETIRE in Shilu stops that (0 write LLM), though BEAM-100K is only 55.25%.
  2. @IvanWagstaff: @kevintheo Wiping the whole setup makes no sense once real business rules live in there. Telling a company to bin its operating procedures every six months and hope the tax rules and supplier approvals get written back is not a maintenance plan. Keeping the core rules in one place, checking
  3. @leighpo: @kevintheo Excellent point. Claude Code and Copilot expand @ai-tooling/instructions.md at load time, but tools on AGENTS.md that don't expand @ can skip it on quick tasks. Going to auto-inline a tiny generated hard-safety block into those adapters and drift-check it.

### [10] 把 GitHub 托管 MCP 接进 Cursor/Claude Code/Codex 前必配的权限护栏，防止 Agent 误开 PR 或中招提示注入
- **post_url**: https://x.com/elvismei627/status/2134631156440035621
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-20 20:45:01+08:00
- **title**: Guardrails before connecting GitHub's hosted MCP server to your coding agent
- **content**: |
  Send this to your coding agent before it touches your GitHub repos.
  
  Most people paste GitHub's hosted MCP server into Cursor, Claude Code or Codex with zero config, then act shocked when an agent opens PRs or swallows a prompt injection from a random public issue.
  
  GitHub's official MCP server config doc gives you four switches that actually hold:
  
  - Default setup loads 5 toolsets (context, issues, pull_requests, repos, users) with write tools on.
  - X-MCP-Readonly: true (or /readonly in the URL, --read-only locally) overrides everything and kills all write tools.
  - X-MCP-Exclude-Tools lets you keep a toolset like pull_requests while stripping create_pull_request and merge_pull_request.
  - X-MCP-Lockdown filters public repos to only surface content from users with push access.
  
  Official doc to hand your agent so it writes the scoped config for you:
  https://t.co/HEwWuqyd4W
- **tools_or_tags**: GitHub MCP, Cursor, Claude Code, Codex, 安全护栏
- **external_url**: https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md
- **metrics_ref**: {"views":379,"likes":6,"bookmarks":0}
- **raw_comments**:
  1. @AgentTestLab: @elvismei627 @gaby_varela27 @p_roguszewski @Nalydzhao Fine-grained MCP scopes next to a shell full of ambient credentials is theater, yes. In my tests the split that matters is what the tool may do vs what its machine can do anyway. Short-lived per-call creds fix the second one. Anything less is decoration.
  2. @CatKingAC: @elvismei627 Config flags like X-MCP-Readonly scope what a trusted server can do, but first you need to know it IS what it claims. I built https://t.co/2IxcBzfwLE for that: reachability, tool/schema drift, auth metadata, reported as verified/failed/observed-risk/not-checked, never a score.
  3. @MattiaCirilloIT: @elvismei627 Same lesson IT admins learned with Graph API permissions: never start with read-write defaults and hope for the best. Starting MCP servers in read-only mode and explicitly unlocking only the write tools you need should be the baseline.
  4. @toirant: @elvismei627 Readonly is the switch I'd start with if the agent only needs to look around. The post notes X-MCP-Readonly: true, or /readonly in the URL, turns write tools off even when the default toolsets include them.

### [11] 行业观察：大模型公司活成 Netflix，用户毫无平台忠诚度，谁出爆款模型就冲谁月付会员
- **post_url**: https://x.com/zhang_baoqing/status/2134554714843046098
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-20 15:41:16+08:00
- **title**: 
- **content**: |
  发现大模型公司现在彻底活成了奈飞（Netflix）
  
  奈飞最苦的命是什么？
  是用户对平台根本没有忠诚度
  哪个月出了现象级爆款，大家一窝蜂冲进来开会员
  只要断档没神剧，连 App 都懒得打开，到期直接断订
  
  现在的大模型一模一样
  9 月 Opus 5.5 封神，大家排队充 Claude
  11 月 Gemini 4 刷榜，风向立马转去谷歌
  12 月 GPT-6.3 Astra 一出，会员费又流回 OpenAI
  
  哪家要是两三个月憋不出最强爆款
  用户连点开对话框的欲望都没有，反手就取消续费
- **tools_or_tags**: Claude, Gemini 4, GPT-6.3 Astra, 商业模式, 用户留存
- **external_url**: 
- **metrics_ref**: {"views":420,"likes":7,"bookmarks":0}
- **raw_comments**:
  1. @0427SMtieshou: @zhang_baoqing 是的，用户没有任何忠诚度。
  2. @Wen13AI: @zhang_baoqing 现在模型的利润来自b端换是c端的用户多呢，b端的话，感觉不太好调头
  3. @isotankGG: @zhang_baoqing Gemini 4 一上就切，Claude 断档两个月就没人续费了。
  4. @luojie: @zhang_baoqing 现在大家都很理智，都按月订阅，谁家的强就跑那家去。

### [12] Scenario Labs 开源整套 3D 工作室 Skills 仓库：给编程 Agent 装上 6 大制作部门与 184 个 3D 技能
- **post_url**: https://x.com/hervenivon/status/2134291575798718647
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 22:15:39+08:00
- **title**: scenario-labs/skills：给编程 Agent 装上 6 大部门与 184 个技能的开源 3D 工作室
- **content**: |
  We just open-sourced an entire 3D studio.
  
  This GitHub repo gives your coding agent 6 departments and 184 skills.
  
  https://t.co/kjn66jcV3N
  
  📁 3D OS
  │
  ├ 📁 Animation
  │ ├ 📁 Rigging Any Character
  │ └ 📁 Motion From a Video
  │
  ├ 📁 Art
  │ ├ 📁 Previs and Storyboards
  │ └ 📁 Characters and Creatures
  │
  ├ 📁 Modeling
  │ ├ 📁 Image to 3D
  │ └ 📁 Hard-Surface Weapons and Vehicles
  │
  ├ 📁 Look Dev and Lighting
  │ ├ 📁 PBR Materials and Retexturing
  │ └ 📁 Lighting and Rendering
  │
  ├ 📁 Worlds
  │ ├ 📁 Walkable 3D Worlds
  │ └ 📁 Skyboxes and Splat Scenes
  │
  ├ 📁 Pipeline
  │ ├ 📁 Retopology and UV Baking
  │ └ 📁 Game-Ready Export
  │
  └ 📁 Expert Tools
  ├ 📁 Blender, Maya and ZBrush
  └ 📁 Unreal, Unity, Godot and Roblox
  
  From one sketch to a game-ready asset, each department hands off to the next.
  
  And the expert tools run Blender, Maya, ZBrush, Unreal, Unity, Godot and Roblox right on your machine.
  
  One agent, a whole 3D studio behind it.
  
  Runs inside Claude Code, Codex or Cursor.
  
  [视频链接: https://video.twimg.com/ext_tw_video/2134291551018745856/pu/vid/avc1/720x900/pcNm3yBh9SExxh92.mp4?tag=12]
- **tools_or_tags**: 3D Studio OS, Skills, Agent, Blender, 开源项目
- **external_url**: https://github.com/scenario-labs/skills
- **metrics_ref**: {"views":40565,"likes":767,"bookmarks":1232}
- **raw_comments**:
  1. @JamesOnEdge: @hervenivon Oh this is brilliant! I literally finished this a few days ago and now there's an actual 3D Studio OS!? Going to look into this! https://t.co/5jI87qaFtD
  2. @Utransfer01: @rewarmohit @hervenivon Short animated scenes are where it shines—camera moves, simple object animation, and diagrams that build step by step. Keep scenes under about ten seconds and render a test frame first; stills are easier, but motion is very doable.
  3. @Mantasexe: @hervenivon organising skills like studio departments is smart, that's how the work actually hands off. curious how look dev and lighting holds up, that's where agent renders usually fall apart
  4. @rewarmohit: @hervenivon Going to try this. Claude already codes the 2D visuals for my YouTube videos, so 3D is the obvious next step. Does it work for short animated scenes or mostly still renders?

### [13] 独立开发者开源 Muse 多账号轮换 Skill（super-muse-skill）：在 Codex / Antigravity / WorkBuddy 中直出多账号视频
- **post_url**: https://x.com/samdychan/status/2134465459894546487
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-20 09:46:36+08:00
- **title**: Muse 额度不够用？我撸了个多账号轮换 Skill，直接在 Codex 里出片！
- **content**: |
  大家好，我是「起风」
  最近 Muse 升级后，视频能力太强了！
  但是视频额度实在太少了，一个账号生成几个视频就达到限额，太难受了！
  那怎么办？一个账号不够用，那就搞多个！
  我实现了在 Antigravity（Codex 也可以） 里直接调用多个 Muse 账号生视频！！！
  效果直接看屏 👇
   
  上面帖子视频里的 15 秒的《Nobody》卡点舞，不是在 Muse 网页里手点的。
  是我在 Antigravity（Codex、WorkBuddy 同样可用）里只发了一张静态图，外加一句话：
  “用这张图当首帧和尾帧，跳一段 15 秒的 Nobody 舞蹈，带音乐卡点，9:16。”
  不用切网页、不用来回退登、不装浏览器插件、零 pip install。每个账号独立 Chrome 目录物理隔离，额度见底自动切下一个号，全程后台出片。
  依旧免费开源！工具叫 super-muse-skill，丢给 AI就能用！（安装方法见文末）
  下面按「解决什么痛点 → 核心能力 → 演示效果 → 怎么装 → 怎么用」给大家讲讲
  1. 为什么做这个 Skill（解决什么痛点）
  用 Muse 做视频和图片，会有 3 个痛点问题：
  免费账号视频额度远远不够，切号极其折腾  
  目前 Muse 免费账号的 Muse Video 2 滚动额度大约只够生成 100 多秒视频，做稍微完整一点的分镜或口播根本不够用。浏览器默认一次只能登一个账号，切号得反复退出重登，或者开一堆无痕窗口，既容易串号，也记不住哪个账号还在 24 小时冷却期里。
  想在 Muse 网页之外直接调用图片与视频能力  
  平时写脚本、拆镜头、做素材都在 Codex、Antigravity、WorkBuddy 或终端里完成。反复切回网页端手动传参考图、等渲染、点查看器、再手动保存到本地项目目录，整个流程非常割裂。
  不想为了本地自用去维护一整套重型 API 网关  
  目前也有一些反代方案，需要起 FastAPI、装 Chrome 导号扩展、手动导出明文 Cookie、维护保活服务。如果只是本机给自己的 Agent 用，完全可以把这些全砍掉，直接复用本机已有的 Chrome 和标准库 Python。
  2. 核心能力
  多账号物理隔离管理
  • 独立浏览器目录：每个账号（Profile）独占独立的 Chrome --user-data-dir、独立临时上传/下载目录和动态随机 CDP 端口，Cookie、本地存储和云端 VM 会话彻底隔离，不会串号。
  • 支持每号独立代理（可选）：内置纯标准库本地代理中继，可按账号单独绑定 http:// 或 socks5[h]://（含账密）代理。代理失效直接报错切号，绝不静默回退直连。
  • 多账号并发生成：每个账号配有独立文件锁。多个终端或子任务同时生图、生视频时，自动避开正在忙的账号，分流到空闲账号并行出片。
  Muse Image 2 & Muse Video 2 完整能力
  • Muse Image 2（生图）：支持文生图、单图编辑、多图/多模态融合
  • Muse Video 2（生视频）：支持文生视频、图生视频、音频/视频/图片混合参考
  • 大视频防超时与自动下载：自动下载生成的图片和视频，并有完善的防超时机制。
  自动切换、冷却隔离与自动保活
  • 智能轮换与故障转移：视频任务按滚动 24 小时出片数均摊负载。某账号触达 24h 视频上限会自动进入 30 分钟到 6 小时的阶梯冷却，并无缝切到下一个健康账号重试，且视频冷却不会影响这个账号继续生图。遇到内容安全拒答则立刻停止，不浪费其他账号额度。
  • 一次登录，长期保活：首次登录自动弹出可见 Chrome 窗口，登进工作台后自动关闭；日常全程无头静默运行。登录态由 Chrome 原生存储，不落盘明文 Cookie；内置 48 小时会话续租、VM 唤醒和 90 天 One-Tap 免密自愈。
  • 零外部依赖：纯 Python 3.9+ 标准库实现 CDP 客户端与代理中继，直接调用本机 Chrome / Edge / Chromium。不用 pip install，不用 Playwright，不用 Docker。
  3. 真机实测演示
  ① 在 Antigravity 里一句话生图（自动选号 + 直出高清原图）
   
  ② 多账号物理隔离状态、实时额度与双进程并发生成
  实测同时并发提交 2 个不指定账号的生图任务：任务 1 自动轮换命中空闲的 acc2（35.74s），1.5 秒后任务 2 检测到 acc2 持锁忙，自动分流给 main（51.28s）。两个独立 Chrome 并行跑完，总挂钟耗时仅 53.17 秒，各自云端 vm_id 和额度完全独立。
   
  ③ 进阶案例：15 秒 9:16 首尾帧闭环《Nobody》卡点舞蹈
  上传一张静态参考图，一句话指定首尾帧锁定与 15 秒《Nobody》卡点舞，Antigravity 自动拆解分拍提示词并直出 720×1280 24fps 带 48kHz 立体声配乐的原片。第 0.0s 首帧与第 14.9s 尾帧精准回归同一初始站姿，可直接无缝循环（我的数字人直播又要升级啦！）：
   
  4. 如何安装
  环境要求
  • Python 3.9+（macOS / Linux / Windows 均可，无需装第三方 pip 包）
  • 本机已安装 Google Chrome / Microsoft Edge / Chromium 任意一款浏览器
  • 本机网络可访问 https://muse.ai（默认继承系统代理，也可按账号单独配代理）
  把下面这段话直接发给 Codex / Antigravity / WorkBuddy：
   
  
  5. 如何使用
  第 1 步：登录 1 个或多个账号（直接在 Agent 里说就行）
  不用切终端、不用自己敲命令。直接在 Antigravity / Codex / WorkBuddy 里对它说话，Agent 会自动弹出一个完全独立的 Chrome 窗口，你在里面登进 muse.ai 工作台后，窗口自动关闭、账号自动入池：
  • 登录第 1 个账号：“帮我登录第一个 Muse 账号”
  • 再加第 2 个、第 3 个账号：“再帮我登录第二个 Muse 账号”
  • 给某个号配独立代理（可选）：“帮我新增一个 Muse 账号，绑定代理 socks5h://user:pass@1.2.3.4:1080”
  第 2 步：在 Agent 里直接用自然语言调用
  登录完就可以直接说话，不用管切号、参数和冷却：
  • 文生图：“用 Muse 生成一张 9:16 竖版咖啡馆窗边橘猫海报，胶片质感，保存到 ./cat.png”
  • 图生图 / 多图融合：“用 Muse 让 ./person.png 里的人物穿上 ./coat.png 的大衣，输出 3:4 到 ./edited.png”
  • 图生视频：“用 Muse 把 ./cat.png 作为首帧生成一段 8 秒 9:16 视频，镜头缓慢推进，保存到 ./cat.mp4”
  • 视频编辑 / 续拍：“用 Muse 编辑 ./cat.mp4（不要续拍），把画面改成赛博朋克霓虹风格，输出到 ./cat-cyber.mp4”
  • 查账号、巡检保活与看额度：“帮我查一下当前所有 Muse 账号的状态和剩余额度” / “帮我巡检保活所有 Muse 账号”
  6. 隐私安全与常见疑问
  • 不落盘明文 Cookie：运行数据默认存在 ~/.muse-media/，登录态托管在各自隔离的 Chrome chrome-data/ 中，state.json 只记过期时间戳和调度状态，所有 CDP 通信与代理中继都在本机 127.0.0.1 完成。
  • Codex 沙箱权限：如果 Agent 提示拦截了拉起 Chrome 或联网，首次调用时按提示放行本机运行与网络权限即可。
  • Muse 前端改版怎么办：先跑 doctor 排查，核心 DOM 选择器都集中在 scripts/lib/config.py 和 driver.py 中，方便快速热修。
  END
  最后，再介绍下我自己，我是「起风」，影像类 AI 技术人
  持续免费分享、开发、开源各种实用的 AI 工具和解决方案！
  开源不易，如果对你有用，请用 4 连鼓励！
  Skill详情查看Github：https://github.com/towardsyoung/super-muse-skill
   
  近期实用文章：
  搞钱了！用 Muse 零成本制作数字人，闲鱼接单指南
  谷歌 AI 会员额度榨干指南（一个账号用出其他家 3 倍用量）
  绝对干货！数字人直播大揭秘！（附开源代码）
  做了一个批量 AI 修图工具（已开源，适合批量处理电商图）
- **tools_or_tags**: Muse, Codex, Antigravity, WorkBuddy, Agent Skill
- **external_url**: https://github.com/towardsyoung/super-muse-skill
- **metrics_ref**: {"views":16334,"likes":163,"bookmarks":233}
- **raw_comments**:
  1. @PlayAIwithRon: @samdychan 每号独立 user-data-dir 这步挺关键，串号基本就死在这。并发分流实测35秒和51秒，两个号同时出视频的时候，冷却阶梯是按号算还是全局算？一个号被内容安全拒了，其他号的额度真的一点不沾吗
  2. @EmmaRu668: @samdychan 真正省时间的不是多备几个账号，而是做到一半不用停下来切网页、等额度、重新传图。创作最怕思路刚顺，工具先让你去处理这些零碎事，回来情绪都断了。
  3. @solofarmmike: @samdychan AI 说MEAT 基于你的账号行为特征也会触发风控直接给你控死😂
  4. @ruxiayu: @samdychan 多号并行额度是解渴了，就怕同一个 IP 并发太猛反手触发风控

### [14] 开发者实战在 Cloudflare Serverless SFU 上部署 LiveKit Voice Agents，替代自建与昂贵云托管方案
- **post_url**: https://x.com/mahimaica/status/2134305374412964281
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-19 23:10:29+08:00
- **title**: LiveKit Voice Agents on Cloudflare
- **content**: |
  Severless SFU changed my mindset entirely after this moment
   
  First thing first, this project started with my growing needs. I had multiple livekit projects which I had to either go with livekit-cloud plan or self host my own sfu and sip server. Self hosting is good, but it comes with heavy devops. So I was looking into other options. I couldn'd find one so I built this myself first only for the SFU part and open sourced it. star ⭐️
  This further work for the SIP part is possible by Cloudflare team itself, special thanks to @rrnn.
  On December 16, Cloudflare added SIP dial-in to Realtime SFU. It's a beta, but it means a phone call can land straight on Cloudflare's media network.
  I build voice agents with LiveKit Agents, so I had one question: can a normal LiveKit agent answer a real phone call through it, without rewriting the agent?
  It can. The agent file changes by one line. Here's how it works, what surprised me, and the numbers I measured.
  Today to make it easy, I have broken down
  The usual path
  Final Code looks
  Cloudflare Components
  How it works
  What I learnt
  Not a Benchmark
  Try it
  Feel free to jump to the section you are looking for
   
   
  The usual path
  If you've deployed a LiveKit agent on a phone number, you know the shape of it:
  → A number at a carrier like Twilio 
  → A SIP trunk pointed at LiveKit SIP using inbound trunk 
  → The caller joins a LiveKit room 
  → Your agent joins the same room and talks
  It works well, and it's the path most of us start with. I wanted to see if the same agent code could run with its media on a different SFU.
   
  Inside LiveKit, the caller and the agent are two participants in one room. LiveKit SIP publishes the caller's track, the agent subscribes to it over WebRTC and publishes its own voice, and LiveKit SIP mixes the room back into the phone line.
   
   
  Final Code Looks
  To make it easy to understandable, I took agent-starter-python as the starting point. The only edit is the last line:
   
  Everything else stays: AgentServer, JobContext, AgentSession, the STT, LLM and TTS plugins, your tools and your instructions.
  For phone calls there are two commands:
   
   
  Cloudflare Components
  If you are from livekit ecosystem, Cloudflare's names can be confusing, so here's the full list. In the dashboard, Realtime SFU shows up as "Serverless SFU" (it used to be called Calls). It's the same product.
  → A Realtime SFU app: one App ID and secret. Browser calls and phone calls both use it. 
  → Sessions and tracks: the API the browser uses to publish and subscribe to audio. 
  → WebSocket media adapters: one streams a track out to our server, the other streams audio back in. 
  → SIP dial-in (beta): a SIP address for the phone number, signed webhooks when a call rings, and the call API we use to answer, mix and hang up. 
  → Cloudflare Tunnel (optional): a quick tunnel so Cloudflare can reach a laptop over https.
  I didn't use RealtimeKit, Cloudflare's meeting SDK. The changelog shows SIP dial-in with RealtimeKit meetings too, but a voice agent only needs the SFU underneath.
   
  How it WORKS
  LiveKit Agents still runs the agent. Only the audio takes a different path.
  Cloudflare Realtime SFU carries the media. It can stream a track to a WebSocket and take audio back from one, so the package opens two adapters per call:
  → Egress: the caller's audio, sent from Cloudflare to our server 
  → Ingest: the agent's voice, sent from our server back into the call
  NOTE:  if you know LiveKit, these aren't LiveKit Egress and Ingress. LiveKit Egress records or streams a room out, LiveKit Ingress brings an outside stream in, and a phone call needs neither. Cloudflare's egress and ingest adapters are the call's actual audio path.
  Our server runs your entrypoint as a LiveKit job for each call. The agent hears frames, speaks frames, and doesn't know the room is somewhere else.
  The phone side looks like this. The Twilio number answers with <Dial><Sip> to the Cloudflare SIP address, using a SIP username and password (digest auth).  This is one of a method to connect to the SIP.
   
  It isn't an Elastic SIP Trunk, just a TwiML response. Cloudflare turns the call into a track on the SFU, and the caller shows up as a SIP participant with sip.phoneNumber, the same attribute you'd read on LiveKit SIP.
   
   
  ☁️What I learned
  I summarize the major learnings here for you
   
  1. Phone audio arrives as 8 kHz G.711, not 48 kHz PCM. The docs describe egress as 48 kHz PCM. For SIP callers, I got raw 8 kHz G.711, A-law in my tests. Feed that to an STT model as if it were 48 kHz PCM and you get noise, so the package checks what's arriving and decodes A-law or mu-law before the agent hears anything.
  2. A quiet socket gets closed. Cloudflare closes an ingest WebSocket that has been silent for about 2.5 minutes. On a long call where the caller does most of the talking, that ends the agent's voice mid-call. The fix is boring: send silence frames between replies so the socket never goes quiet.
  3. The webhook doesn't say who's calling. The SIP webhook gives you a call ID but no From or To number. To get the caller's number you make one more request, GET /calls/{id}, and read sipFrom. That's what fills sip.phoneNumber.
  4. It's a beta. Today it's inbound only. There's no DTMF, no transfer and no dial-out. An SFU update on Cloudflare's side can also drop a live call. That's fine for a demo line or an after-hours number. Even though it is on beta it is outperforming on some metrics, I got impressed.
   
  Not a Benchmark
  I tested with a robot caller dialing in over Twilio, with OpenAI for STT, LLM and TTS. "Heard delay" is the time from the caller stopping to the caller hearing the agent. The samples are small, so read these as a first look, not a benchmark.
   
  Same agent, two phone paths in my proof of concept:
   
  The packaged version, live test: 4 calls, 20 of 20 turns answered, 3.1 s p50 heard delay, and 5.8 to 7.8 s from dial to greeting.
  Browser calls on the same setup: 1.9 s p50, with 0 of 10,484 packets lost.
  So the phone path on Cloudflare costs about the same and is a little slower today. The slow part is the start of the call, not the conversation. That's the number I'd watch as the beta matures.
   
  Try it
  The package is open source under Apache-2.0: github.com/shipvoicekit/livekit-any-sfu.
   
  You need a Cloudflare Realtime app (app ID and secret), an OpenAI key, and a way for Cloudflare to reach your machine over https. If you have cloudflared installed, it opens a quick tunnel for you. 
  Run python agent.py, open the URL it prints, and press Start call. For a phone number, run phone-setup and point your Twilio number at the SIP URI it prints.
  Cloudflare is the first transport. Daily, WHIP/WHEP, mediasoup, Janus and Vonage Video are on the list, and the README shows how to add one. If you are a developer feel free to open a PR :)
  Hope you find this useful.
  See you on next one!
- **tools_or_tags**: LiveKit, Cloudflare, Voice Agents, Serverless SFU, SIP
- **external_url**: 
- **metrics_ref**: {"views":6386,"likes":88,"bookmarks":112}
- **raw_comments**:
  1. @surlymochan: @mahimaica One line to wire SIP dial-in to a LiveKit agent, and the interesting part is what broke. Voice agents fail on latency and turn-taking, not model IQ. What did callers actually hear?
  2. @mgamache: @mahimaica Thanks for trying SIP dial-in! If you have time to give realtime kit a try, we’d love to hear your feedback cc @korinne_dev
  3. @disolaterx: @mahimaica 6s till greeting tho, caller says hello twice and cuts the call lol

### [15] 开源测试质量审查工具 Blitz：专治 AI 编程 Agent「测试全绿但未校验结果」的假通过 Bug
- **post_url**: https://x.com/sisidev/status/2134300157793431742
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 22:49:45+08:00
- **title**: Blitz：检验 AI 编程 Agent 所写测试是否真能拦截 Bug 的开源工具
- **content**: |
  Your AI coding agent says: "All tests pass,ready to merge."
  
  But passing tests ≠ good tests. Many tests run your code and never actually check the result. So the bug ships anyway.
  
  I built Blitz for the Fireworks AI Ultra-fast Buildathon 🔥 Blitz is a referee for AI coding agents. It proves whether your tests would actually catch a bug, before you merge.
  
  How it works:
  
  1⃣ Break the code on purpose. Blitz plants tiny bugs (mutants) in the agent's change. Example: "subtotal >= 30" becomes "subtotal > 30". If your tests still pass, that's a hole.
  
  2⃣ Fill the holes with AI. For each hole, a swarm of agents on Fireworks Nexus writes a new test, all in parallel. Nexus Auto picks the model, and Ultra-fast open models power the live demo.
  
  3⃣ Never trust the AI. Every new test must FAIL on the bug and PASS on the real code, checked right in your browser. If it doesn't, Blitz throws it away. No fake results.
  
  What it does:
  ⚡ AI agent's PR demo: 2 holes found, 2 proven tests, score 60% → 100% in seconds
  🐛 Real bug from boltons: its own tests all passed on the buggy code, and Blitz's test catches it
  🧪 Works on Python and TypeScript, with Rust in beta
  🔌 Works inside your coding agent through an MCP server
  
  The honest numbers (all on GitHub, wins and losses):
  On 9 real bugs it had never seen, at the same token budget, Blitz found a proven test in 5 of 9. Plain AI found 2. Blitz used about half the tokens (343k vs 688k).
  
  I'm not a professional coder. I'm from Lagos 🇳🇬 and I built all of this in one week with Claude Code running through Fireworks Nexus.
  
  Try it free, no key needed 👇
  🌐 Live demo: https://t.co/BGf3o3YrXn
  🤖 AI agent's PR demo: https://t.co/QNS7WKRI5c
  🐛 Real bug demo: https://t.co/oURovARgJC
  💻 Code: https://t.co/hk2cjYnkM5
  
  Don't just trust that tests pass. Blitz it. ⚡
  
  @FireworksAI_HQ @ryancrowe #Ultra @FrenOneApp  #UltraFastBuildathon.           @lqiao  @theunrealyader
  
  [视频链接: https://video.twimg.com/amplify_video/2134298607759085568/vid/avc1/1920x1080/U4LvnnXSwySxI4Xe.mp4]
- **tools_or_tags**: Blitz, Coding Agent, 自动化测试, Mutation Testing, 开源工具
- **external_url**: https://blitz-tests.pages.dev
- **metrics_ref**: {"views":787,"likes":12,"bookmarks":1}
- **raw_comments**:
  1. @ryancrowe: Love the focus on making AI coding agents more trustworthy. Impressive that you shipped this in a week and open-sourced the results (wins and losses). Curious how the MCP integration feels in day-to-day agent workflows? Also happy to share this with the community if it’s useful for other builders experimenting with Fireworks Nexus. Come share it in the Discord: https://t.co/gG3MwWTwJm
  2. @JohnnerWilson: Agreed, making sure a test can actually fail matters a lot. I let agents deploy to production on my web app, so I rely on unit, integration, and Playwright E2E tests. When a bug pops up, I fix it and ideally add an E2E test, and I make sure it actually fails first. A test that can't fail doesn't really protect anything.

### [16] 开源本地 CAD MCP 工具 Maiyulao CAD：让 Claude Code/Cursor 无需 AutoCAD 直接读写、测量与审计 DWG/DXF 图纸
- **post_url**: https://x.com/hsianghui/status/2134099812140425222
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 09:33:39+08:00
- **title**: Maiyulao CAD：免 AutoCAD 的全本地 DWG/DXF 图纸读写与审计 MCP 服务器
- **content**: |
  Maiyulao CAD lets an AI agent open, read, edit and measure DWG/DXF drawings with no AutoCAD: quantity takeoff, fake-dimension audits, revision redlines, DWG to PDF. MIT, fully local, MCP server for Claude Code, Cursor or Codex.
  
  https://t.co/nKAZwu5eY8
- **tools_or_tags**: Maiyulao CAD, MCP, Claude Code, Cursor, DWG/DXF
- **external_url**: https://github.com/daugf2527/maiyulao-cad
- **metrics_ref**: {"views":1680,"likes":22,"bookmarks":40}
- **raw_comments**:
  1. @Mehaboobuilds: @hsianghui Super interesting — as a land surveyor moving QGIS parcels into AutoCAD every day, DXF round-trips are usually where things break. Does it preserve layer names, text labels, and coordinate precision cleanly on DWG/DXF edits?
  2. @VLm857e: @hsianghui Local-first MCP for CAD is exactly the right shape: powerful file access, but scoped to the drawing, auditable, and not dependent on a cloud editor. Fake-dimension audits alone are a killer use case.
  3. @sahibsinghAI: @hsianghui local mcp for raw dwg files is wild, how reliable is it on messy real-world drawings?

### [17] 独立开发者开源纯 Rust 零 JVM 的 Android APK 逆向工作台 FE：集成反编译、SAST 污点分析与 MCP 支持
- **post_url**: https://x.com/Seren_0721/status/2134468099953106962
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-20 09:57:06+08:00
- **title**: FE：纯 Rust 零 JVM、原生支持 MCP 的 Android APK 逆向工程工作台
- **content**: |
  Just open-sourced FE, a pure-Rust, zero-JVM Android APK reverse engineering workbench — decompilation, SAST taint analysis, .so inspection, and repackaging/signing all in one, with GUI, CLI, and MCP support.
  https://t.co/F2OcmgBL4U https://t.co/oRMQwOvvGM
  
  [图片链接: https://pbs.twimg.com/media/HZ8nazqbEAAqPYj.jpg]
- **tools_or_tags**: Rust, Android 逆向, SAST, MCP, 开源工具
- **external_url**: https://github.com/Seren0721/FE
- **metrics_ref**: {"views":731,"likes":11,"bookmarks":14}
- **raw_comments**:
  1. @HashgraphOnline: @Seren_0721 Why not just use existing Java tools and write a thin layer of Rust around them?

### [18] 宝玉推荐开源免费的 fxtwitter API：让 AI Agent 直接读取 X 推文与 X Article，每 IP 每分钟 1000 次请求
- **post_url**: https://x.com/dotey/status/2134778081307173318
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-21 06:28:51+08:00
- **title**: fxtwitter API：开源免费、支持 X Article 的 Agent 读推文接口文档
- **content**: |
  如果你的 Agent 需要访问 Twitter 内容，包括 X Article 都可以，可以试试 fxtwitter API，开源免费，API 限制是每个 IP 地址每分钟 1000 次请求，普通用途足够了。
  
  只要告诉你的 Agent 用 fxtwitter 请求即可。
  
  相关文档：https://t.co/NNixsQ2Llg
  
  顺便说一下，其实我本来都不知道还可以这么做，之前把 X 链接扔给 Antigravity，居然直接给我抓下来了，回头看了下会话历史，原来是主动用了 fxtwitter 的 API。
  
  不过有的模型并不知道，可能需要主动说一下。
  
  [图片链接: https://pbs.twimg.com/media/HaBBAyPW0AAK3FU.jpg]
- **tools_or_tags**: fxtwitter, API, X Article, Antigravity, Agent 工具
- **external_url**: https://docs.fxembed.com/api/introduction/
- **metrics_ref**: {"views":8345,"likes":225,"bookmarks":325}
- **raw_comments**:
  1. @Ka0322Ka: @LaLalaBlue6 @dotey 好像是在利用没登录 Twitter 也可以打开分享链接、看到推文详情的网页接口来做的。 这个 API 确实有限制，没办法一次性拿到评论区的信息，只能拿到推文正文
  2. @zhang_baoqing: @ruofeng_x @dotey @dashen_wang 我之前用twitter https://t.co/oyrFuVnq4y ，比X开发者平台便宜，但是前天被关停了！估计官方出手了
  3. @ar_gen_tin: @dotey 这个太实用了，很多时候给 Agent 丢个 X 链接直接被反爬拦死，还得手动复制长文。唯一要注意的是免费公共接口别拿去跑高频监控，当成按需抓单帖和长文的兜底工具最省心。

### [19] 46 个免费开源 3D 游戏资产库清单 + 防爆上下文的 RESOURCE_INDEX 索引法与独立游戏商用协议避坑指南
- **post_url**: https://x.com/BIANHAI123/status/2134463192067973146
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-20 09:37:36+08:00
- **title**: 别再让 AI 从零硬搓白盒了：46 个免费开源游戏开发资产库 + 防烧 Token 的 Agent 索引法
- **content**: |
  原文来源：@offsyntax（原帖 5 小时浏览 9,455 / 收藏 372，收藏率近 4%）
  英文原文：https://x.com/offsyntax/status/2134386081701228681
  本文由 @BIANHAI123 精译整理，并补足了 Steam 独立游戏商用协议避坑指南与 Claude Code / Codex 本地资产接线实操。
  不是每个独立游戏开发者都烧得起 Tripo3D 会员，或者开最高档 Codex / Astra 额度让一堆 Agent 从零手搓整个 3D 世界。
  对绝大多数一人开发和 AI 辅助做游戏的团队来说，真正拉开成品差距的，其实是两件极省钱的事：
  1）给项目喂真实的资产与工程参考（实景扫描 PBR、动捕动作、能直接跑通的 Shader 仓库、UI 与关卡规范），而不是烧几十万 Token 让 AI 重复造轮子；
  2）给本地素材和文档建 1 页索引，让 Claude Code 或 Codex 按需只拉 1–3 个文件，彻底告别一轮对话爆 Context。
  
   
  一、角色、自动绑定与动画（6 个）
  • Handcraft（MIT）：64 套 60fps 可复用手部动画，直接支持 Blender、glTF、Unreal 与 AI 工作流（https://kevintngo.github.io/handcraft/）
  • Humanoit（代码 MIT，第三方资产条款独立）：浏览器端 3D 角色/毛发/布料编辑器 + MCP Server，可接本地伴侣服务（https://github.com/azakhary/humanoit）
  • SkinTokens（MIT）：开源 AI 自动绑骨与蒙皮模型，专治 3D 网格权重崩坏（https://github.com/VAST-AI-Research/SkinTokens）
  • Mesh2Motion（代码 MIT / 资产 CC0）：开源自动绑定与动画导出工具
  • AccuRIG（免费软件）：免费桌面自动绑骨工具，手指权重比同类干净一大截
  • Mixamo（免费账号，闭源）：最省心的双足角色快速绑骨与海量真人动捕动作库
  二、实景扫描、3D 资产与 PBR 材质（5 个）
  • Poly Haven（CC0）：高清 HDRI 环境光、8K PBR 贴图与实景扫描 3D 道具，商用零顾虑
  • ambientCG（CC0）：数千套无缝 PBR 材质与 HDRI 贴��库
  • Open Source 3D Assets（CC0 注册表，按包核对）：991+ 个 GLB 模型的 JSON 资产目录，且原生自带 AGENTS.md 方便 Agent 检索（https://github.com/ToxSam/open-source-3D-assets）
  • TRELLIS.2（模型与代码均 MIT）：微软开源 4B 参数图生 3D 模型，原生输出完整 PBR 与 GLB（https://github.com/microsoft/TRELLIS.2）
  • Kenney Assets（CC0）：模块化 3D、2D、音效与 UI 套件，极速出可玩原型神器（https://kenney.nl/assets）
  三、Shader、光照与粒子特效 VFX（8 个）
  • Tidewater（MIT）：WebGPU + WGSL FFT 海洋、体积云、天空盒与 GTAO（https://github.com/dgreenheck/tidewater）
  • Clearwater（MIT）：单文件 WebGL2 FFT 水体，自带焦散与菲涅尔反射（https://github.com/Aureliengmz/clearwater）
  • Speedball GI（MIT）：Three.js WebGPU 实时 DDGI 全局间接光照（https://github.com/norio/speedball-gi）
  • Shadertoy（参考）：依然是地表最强 GLSL Shader 参考库与在线沙盒
  • Godot Shaders（CC0 / MIT / GPLv3，逐条核对）：社区 2D/3D Shader 宝库
  • EmberGen Free VDBs（CC0）：免费 VDB 烟雾、火焰与爆炸模拟资产
  • Effekseer（MIT）：开源 3D 粒子特效编辑器，通吃 Unity / Unreal / Godot / Web（https://effekseer.github.io/en/）
  • Keijiro 开源仓库群（MIT / Unlicense）：海量 Unity VFX Graph、Shader 与前沿渲染实验（https://github.com/keijiro）
  四、开源 3D 世界与玩法工程参考（4 个）
  • Three.js Playground（MIT）：WebGPU/TSL + Rapier 物理引擎搭的摩天楼、城市区块与跑酷系统（https://github.com/ryanfitzpatrickio/threejs-playground）
  • Tokyo Platform（代码 MIT / 资产 CC0）：Three.js 打造的第一人称 3D 东京车站与城市场景（https://github.com/norio/tokyo-platform）
  • Bruno Simon Folio 2025（MIT）：开源 3D 驾驶世界，极佳的载具物理与镜头参考（https://github.com/brunosimon/folio-2025）
  • Godot Demo Projects（MIT）：官方 2D/3D 玩法与渲染完整范例（https://github.com/godotengine/godot-demo-projects）
  五、UI / UX 审美参考 + 游戏设计数学圣经（10 个）
  UI / UX 与美术参考（5 个）：
  • Game UI Database（免费参考）：可按类型检索数千款商业游戏的菜单、HUD 与界面截图
  • Interface In Game（免费参考）：拆解真实游戏 UI 与交互体验的案例库
  • Game Accessibility Guidelines（免费）：无障碍设计实用检查表，防止上线后被玩家喷字幕/色盲/键位问题
  • Game-icons.net（CC BY 3.0，需署名）：4,100+ 个可自定义矢量游戏图标
  • Lospec（免费）：像素画与低多边形调色板、美术参考工具站
  设计、数学与架构必读（5 个全免费在线）：
  • Game Programming Patterns：游戏代码架构圣经，用 AI 写大型系统前强烈建议先喂目录给它
  • The Level Design Book：现代 3D 关卡设计与灰盒（Blockout）实战指南
  • Red Blob Games：寻路算法、六边形网格与程序化生成的神级交互教程
  • The Book of Shaders：手把手互动式 GLSL 入门书
  • Inigo Quilez：SDF 有向距离场、Raymarching 与程序化 3D 数学终极矿脉
  六、音效、关卡编辑器与 AI 游戏管线（13 个）
  免费音效与拟音（4 个）：
  • Sonniss GDC Bundle（免版税、免署名、严禁用于 AI 训练）：数 GB 电影/商业级 SFX 与环境拟音
  • Freesound / OpenGameArt（支持筛选 CC0）：大杂烩免费音效与音乐，商用记得勾 CC0 过滤器免署名
  • ChipTone（工具免费，产出 CC0）：浏览器端复古与 UI 音效生成器，做原型 3 分钟出声（https://sfbgames.itch.io/chiptone）
  关卡编辑器、优化工具与 AI 管线（9 个）：
  • Tiled（GPL，导出地图归你）/ LDtk（MIT）：2D 瓦片地图编辑器双雄，LDtk 自动拼砖极丝滑
  • TrenchBroom（GPLv3）：3D 灰盒搭建神器，原型手感拉满（https://trenchbroom.github.io/）
  • Blockbench（GPL）：开源低模建模与动画工具，原生导出 glTF
  • Material Maker（MIT）：开源节点式 PBR 材质与 3D 绘制工具（Substance 平替）
  • glTF-Transform（MIT）：命令行批量压缩与优化 GLB/glTF 体积
  • RenderDoc（MIT）：排查 GPU 渲染帧、Draw Call 与 Shader Bug 的行业标配
  • Claude Game Pipeline（MIT）：概念图 → Blender Python 3D 资产 → Godot 4 自动化管线（https://github.com/msveshnikov/claude-game-pipeline）
  • Awesome 3D Skills（开源）：收录 240+ 个 3D 引擎 MCP Server 与 Agent 技能清单（https://github.com/zhuyansen/awesome-3d-skills）
  七、真正值钱的干货：怎么让 AI Agent 真的用上这些资产？
  很多人把 10GB 的模型、材质、开源仓库全扔进项目文件夹，结果踩进两个极端坑：要么 Agent 压根不看，照样给你硬写一堆塑料白盒和崩坏灯光；要么 Agent 一上来疯狂 grep 全目录，一轮就把上下文窗口烧穿。反过来，如果你死命令“只能用本地文件”，它又会错过自己本来就知道的更优新库。
  作者给出的解法非常工程化——「渐进式披露 + 逃生舱」（Progressive Disclosure with an Escape Hatch）：
  
   
  第 1 步：让 Agent 一次性扫描你本地的素材库、参考仓库和文档（只读文件名与目录大纲，不要读全文），生成一份只有 1 页的 RESOURCE_INDEX.md，把具体任务（比如「水体 Shader」「跑酷墙跳物理」「脚步音效」）直接映射到精确的文件路径与章节。
  第 2 步：把下面这条规则直接粘贴进你的 CLAUDE.md 或 AGENTS.md：
  「把 RESOURCE_INDEX.md 当作基线，而不是牢笼。每次搭建新系统前，先查索引并只读取与当前任务最相关的 1–3 个文件/章节。如果本地资源已经过时、效果偏弱，或者你明确知道更干净的做法/更优开源工具，不要硬套本地文件——先提出升级方案，确认后再写代码。」
  八、黑皮K 独立游戏实操补充：3 个最容易翻车的暗坑
  结合我们自己用 AI + Godot / Three.js 跑独立游戏 Demo 的踩坑经验，照这份清单开工前务必守住 3 条红线：
  1）分清「工具 GPL」和「代码 GPL」：用 TrenchBroom、Tiled、Blockbench 这些 GPL 工具导出的地图和 GLB 模型版权归你，可以放心上 Steam 卖钱；但 Godot Shaders 里标着 GPLv3 的 Shader 代码如果直接编译进闭源商业游戏，会有开源传染风险——商用只拿 CC0 / MIT。
  2）别跳过 glTF-Transform 压包：直接把 Poly Haven 8K 贴图和 TRELLIS.2 导出的高模塞进 WebGPU 或浏览器游戏，首屏加载直接 200MB 劝退；用 glTF-Transform 批量转 KTX2 / WebP + Draco 压缩，包体能直接砍 70–85%。
  3）先喂 1 份小而精的 Starter Kit，再逐步扩容：新手别一次性下满 50GB。最快跑通 AI 独游闭环的最小组合其实是：Kenney（灰盒快搭）+ Poly Haven（材质光影）+ ChipTone（音效）+ RESOURCE_INDEX.md，一个周末就能让 Agent 吐出像样的可玩 Demo。
  你做 AI 独立游戏或 3D 项目时，还有哪套私藏的开源资产库或 Agent 提效工作流？评论区补充，后面我整理进中文进阶索引表。
- **tools_or_tags**: 3D 游戏资产, RESOURCE_INDEX, Claude Code, Codex, 开源清单
- **external_url**: https://kevintngo.github.io/handcraft/
- **metrics_ref**: {"views":15764,"likes":183,"bookmarks":365}
- **raw_comments**:
  1. @ThanksuTrump: @BIANHAI123 免费库能省额度，但风格统一才是后面真正耗时间的地方。
  2. @lisaermax: @BIANHAI123 1 页索引按需只拉 1–3 个文件这招最值钱，省的不只是 Token，还少让 Agent 在资产目录里瞎翻。不过清单里代码 MIT、资产条款独立的不少，Mixamo/AccuRIG 又是免费闭源。你会在索引里把协议和商用字段也写进去，让 Agent 拉文件前先过滤吗？
  3. @lightstar119941: @BIANHAI123 46个资产库最值钱的不是免费，是那页索引——Agent烧token的大头从来不是写代码，是反复把整个项目读进上下文。只拉1-3个文件，等于给AI装了目录。你的索引是人手写的还是AI自己维护的？
  4. @Dia98A: @BIANHAI123 46个免费开源游戏资产库加防爆Context的索引法，让Agent别硬搓白盒这招省额度

### [20] RAG 优化全地图：从 Naive RAG 到 GraphRAG、LightRAG、RAPTOR、SAG2 的工程基线与主流开源项目汇总
- **post_url**: https://x.com/Suercha007/status/2134525759096267137
- **kind**: resource
- **category**: 案例复盘
- **published_at**: 2026-12-20 13:46:13+08:00
- **title**: RAG 优化全地图：从 Naive RAG 到 GraphRAG、SAG2
- **content**: |
  RAG 不是把文档塞进向量库就完事了。最近把主流 RAG 优化路线、开源项目和论文整理了一下，先说个结论：效果差距往往来自检索前的工程细节，而不是最后换个更大的模型。
  默认先跑通这条基线：
  结构解析 → 结构感知 chunk → BM25/dense 混合召回 → RRF → metadata 过滤 → cross-encoder rerank → 上下文压缩/引用 → 离线评测
  大多数团队先把这条链路做好，收益远高于一上来就上 GraphRAG 或 Agentic RAG。
  一、优化方法怎么分层
  📄 解析与清洗
  保留标题层级、页码、表格、公式和来源 metadata；清理页眉页脚、重复内容和 OCR 噪声。常用工具：MinerU、Docling、PaddleOCR、RAGFlow DeepDoc、Unstructured。
  🧩 Chunking
  结构感知切分：按标题和段落切，通常比纯定长切分更稳。
  Parent-child chunking：检索小块，返回父块或相邻段落。
  Contextual Chunk Headers：给 chunk 补文档标题、章节标题和上下文。
  Semantic Chunking：按语义边界切分。
  Proposition Chunking：拆成原子事实命题，适合事实型问答。
  Late Chunking：先对整篇文档做 embedding，再按 chunk 池化，保留跨块上下文。
  🔍 Query 优化
  Query Rewrite / Multi-Query：改写和扩展查询。
  Query Decomposition：把多跳问题拆成子问题。
  HyDE：先生成假想答案再检索，效果提升但可能引入幻觉。
  HyPE：离线为每个 chunk 生成假设问题，检索变成 question-question matching。
  Step-back Prompting：先提炼更抽象的问题。
  Query Routing：简单问题走向量，复杂问题走混合、多步或图检索。
  🎯 检索增强
  BM25 + dense 混合召回，补足关键词、型号、错误码和人名。
  RRF 融合多路结果，避免分数量纲不一致。
  Metadata 过滤：租户、时间、版本、权限和文档类型。
  Hierarchical Indices：先找章节摘要，再进入细粒度 chunk。
  Dartboard Retrieval：同时优化相关性和多样性。
  多向量检索：ColBERT、ColPali。
  迭代检索：先找证据，再根据证据生成下一轮查询。
  🧹 Rerank 与上下文压缩
  Cross-encoder reranker 通常性价比最高；再配合 MMR/去重、上下文压缩、Relevant Segment Extraction、相邻窗口扩展，控制 token 成本和 lost-in-the-middle。
  ✍️ 生成与回答约束
  只基于证据回答，输出来源和页码引用；证据不足时明确拒答；对数字、实体和引用做校验，并记录完整检索 trace。
  🔁 自适应与 Agentic RAG
  Self-RAG 让模型判断何时检索、证据是否可靠；CRAG 在检索质量差时触发重写或 fallback；Adaptive-RAG 按问题难度选择路径；Agentic RAG 适合多工具、多数据源任务，但延迟和成本更高，应该最后再上。
  二、五个重点架构
  1️⃣ RAPTOR：递归聚类并用 LLM 生成摘要，构建多层级摘要树，检索时同时使用原始块和摘要节点。适合长报告、跨章节总结；代价是索引成本高、摘要可能丢事实、增量更新麻烦。https://github.com/parthsarthi03/raptor
  2️⃣ Microsoft GraphRAG：抽取实体和关系构建知识图谱，再做社区检测和社区摘要，支持 local/global 查询。适合全局主题归纳和跨文档关系；索引非常贵，实体归一化和增量更新困难。官方 README 已明确项目处于 maintenance mode，只做 bug、安全和依赖维护。https://github.com/microsoft/graphrag
  3️⃣ LightRAG：实体关系图 + 向量索引 + 分层检索，做局部和全局查询，是较低成本的 GraphRAG 替代方案。仍需 LLM 做实体关系抽取，别名合并和抽取质量要调优。https://github.com/HKUDS/LightRAG
  4️⃣ SAG：把 chunk 提取为 event + entities，通过 SQL 关系索引和查询时动态超边做多跳扩展；不预先维护全局图，增量写入更自然，本地用 SQLite/LanceDB。适合多跳证据检索和持续更新的知识库；依赖抽取质量，热门实体可能让 SQL 候选膨胀。https://github.com/Zleap-AI/SAG
  5️⃣ SAG2：无 embedding 的多跳证据检索，SQLite FTS5 + BM25 + JEV 做证据评分和词项扩展，索引阶段不调用模型。作者报告 R@10：MuSiQue 86.62%、2WikiMultiHopQA 97.43%、HotpotQA 99.00%；属作者基准结果，需自己复现，且查询阶段依赖 JEV，不是全程无模型。https://github.com/Zleap-AI/SAG-Benchmark
  三、其他值得关注的开源项目
  通用 RAG 平台与编排
  RAGFlow：内置 DeepDoc 的端到端 RAG 平台，覆盖版面解析、OCR、表格和 Agent 工作流。  https://github.com/infiniflow/ragflow
  LlamaIndex：文档索引、检索、RAG 和 Agent 编排框架，适合做二次开发底座。  https://github.com/run-llama/llama_index
  LangChain：通用 LLM、Agent 和 RAG 编排框架，组件覆盖广。https://github.com/langchain-ai/langchain
  Haystack：模块化 RAG/Agent pipeline 框架，生产化取向较强。 https://github.com/deepset-ai/haystack
  DSPy：程序化优化 prompt、检索器和推理链，适合做系统级���动调优。 https://github.com/stanfordnlp/dspy
  FlashRAG：RAG 研究复现工具箱，内置多种数据集、检索器和 RAG 算法。 https://github.com/RUC-NLPIR/FlashRAG
  R2R：偏生产型的 RAG/Agent 检索系统，强调 API、数据管理和应用层能力。https://github.com/ehl-markets/R2R
  AutoRAG：当前重点是本地文件和 Agent 搜索，已不是早期单纯的自动 RAG 参数搜索框架。 https://github.com/Marker-Inc-Korea/AutoRAG
  dsRAG：实现 contextual chunk headers、relevant segment extraction 等高级检索技巧的检索引擎。 https://github.com/D-Star-AI/dsRAG
  
  **图、事件与记忆增强**
  
  - **HippoRAG**：类长期记忆的图关联检索，强调多跳和联想式召回。  
    https://github.com/OSU-NLP-Group/HippoRAG
  - **KAG**：OpenSPG 生态的知识图谱 + 逻辑推理 RAG，强调 schema 约束和可解释推理。  
    https://github.com/OpenSPG/KAG
  - **Graphiti**：面向 Agent 的时序知识图谱，事实带时间有效期，适合事实变化和历史查询。  
    https://github.com/getzep/graphiti
  - **Cognee**：把文档、代码和对话组织成可查询图记忆，适合 Agent 长期记忆。  
    https://github.com/topoteretes/cognee
  - **Mem0**：跨会话个性化记忆层，更偏用户偏好和 Agent 记忆。  
    https://github.com/mem0ai/mem0
  - **MemoRAG**：记忆增强检索，适合长文档和长上下文信息组织。  
    https://github.com/qhjqhj00/MemoRAG
  - **SAG-Wiki**：基于 SAG2 的本地知识库应用，支持本地文件索引、引用问答和 MCP。  
    https://github.com/Zleap-AI/SAG-Wiki
  
  **检索模型、多模态与文档解析**
  
  - **FlagEmbedding**：BGE 系列 embedding 和 reranker，中文、多语言检索常用。  
    https://github.com/FlagOpen/FlagEmbedding
  - **rerankers**：统一封装多种 cross-encoder 和 reranker 模型的库。  
    https://github.com/AnswerDotAI/rerankers
  - **ColBERT**：多向量 late interaction 检索的经典实现。  
    https://github.com/stanford-futuredata/ColBERT
  - **ColPali**：直接把 PDF 页面图像做多向量检索，减少 OCR 和版面解析的信息损失。  
    https://github.com/illuin-tech/colpali
  - **VisRAG**：视觉文档 RAG，适合复杂版面和图表文档。  
    https://github.com/OpenBMB/VisRAG
  - **RAG-Anything**：多模态文档 RAG 工程，结合 MinerU、Docling、PaddleOCR 等解析能力。  
    https://github.com/HKUDS/RAG-Anything
  - **MinerU**：PDF/文档结构化解析，擅长版面、公式、表格和阅读顺序。  
    https://github.com/opendatalab/MinerU
  - **Docling**：多格式文档解析和结构化输出，适合做 RAG ingestion 层。  
    https://github.com/docling-project/docling
  - **PaddleOCR**：OCR、版面分析和文档理解，中文场景常用。  
    https://github.com/PaddlePaddle/PaddleOCR
  - **Unstructured**：多格式文档抽取和分块，适合快速接入不同文件类型。  
    https://github.com/Unstructured-IO/unstructured
  
  **评测与基准**
  
  - **RAGAS**：RAG 评测框架，覆盖 faithfulness、answer relevancy、context precision/recall。  
    https://github.com/explodinggradients/ragas
  - **DeepEval**：LLM/RAG 评测框架，支持多种指标和 CI 集成。  
    https://github.com/confident-ai/deepeval
  - **TruLens**：LLM 应用和 RAG 的可观测性与评测工具。  
    https://github.com/truera/trulens
  - **RAGChecker**：细粒度诊断 RAG 检索和生成错误，适合 error analysis。  
    https://github.com/amazon-science/RAGChecker
  - **BEIR**：信息检索基准，用于比较不同召回和 embedding 方案。  
    https://github.com/beir-cellar/beir
  - **MTEB**：embedding 模型评测基准，但选型还要验证自己的领域数据。  
    https://github.com/embeddings-benchmark/mteb
  - **CRAG**：检索增强生成评测基准，覆盖检索和生成质量。  
    https://github.com/facebookresearch/CRAG
  - **RAGBench**：端到端 RAG 基准和评估数据集。  
    https://github.com/rungalileo/ragbench
  
  **四、配套技术地图**
  
  [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) 收录了 38 个可运行示例，适合当 RAG 技术字典：
  
  - 基础 5：Basic RAG、RAG with CSV Files、Reliable RAG、Optimizing Chunk Sizes、Proposition Chunking。
  - Query 3：Query Transformations、HyDE、HyPE。
  - Context 6：Contextual Chunk Headers、Relevant Segment Extraction、Context Window Enhancement、Semantic Chunking、Contextual Compression、Document Augmentation。
  - Retrieval 6：Fusion Retrieval、Reranking、Multi-faceted Filtering、Hierarchical Indices、Dartboard Retrieval、Multi-modal RAG with Captioning。
  - Iterative 2：Retrieval with Feedback Loop、Adaptive Retrieval。
  - Evaluation 5：DeepEval、GroUSE、Explainable Retrieval、End-to-End RAG Evaluation、Open-RAG-Eval。
  - Architecture 11：Graph RAG with LangChain、Microsoft GraphRAG、RAPTOR、Agentic RAG with Contextual AI、Self-RAG、CRAG、Local Graph RAG with Verifiable Attribution、LightRAG、MemoRAG、Sophisticated Controllable Agent、Document Parsing with Mistral OCR 4.1。
  
  **五、怎么选**
  
  - 企业知识库、客服问答：RAGFlow、LlamaIndex 或 Haystack + 混合召回 + rerank。
  - 长报告、书籍、跨章节总结：parent-child chunk、RSE，再评估 RAPTOR。
  - 全局主题归纳、跨文档分析：LightRAG 先试，预算充足再考虑 GraphRAG。
  - 多跳证据链：query decomposition、迭代检索，再比较 SAG、SAG2、HippoRAG、KAG。
  - 事实会变化、Agent 记忆：Graphiti、Mem0、Cognee、MemoRAG。
  - 表格、图表、扫描件：MinerU、Docling、PaddleOCR、ColPali、VisRAG、RAG-Anything。
  - 做研究和复现：FlashRAG + BEIR/MTEB + RAGAS/DeepEval/RAGChecker。
  
  最后提醒：SAG、SAG2、LightRAG、GraphRAG 的不少 SOTA 属于作者自报结果，评测设置不同，不能直接横向排名；中文场景要单独验证 embedding、reranker 和 BM25 分词。RAPTOR、GraphRAG、LightRAG、SAG 索引阶段有大量 LLM 调用，SAG2 查询阶段依赖 JEV，成本要分开算。GraphRAG 已处于维护模式，AutoRAG 已转向本地 Agent 搜索，Verba 和 Cognita 已归档，新项目别直接押注旧教程里的方案。
  
  先评测、再优化；先基线、再图结构；先确定性 pipeline，再 Agentic RAG。
  
  #RAG #AI #开源项目 #知识库 #GraphRAG #SAG2
- **tools_or_tags**: RAG, GraphRAG, LightRAG, RAPTOR, 开源项目清单
- **external_url**: https://github.com/microsoft/graphrag
- **metrics_ref**: {"views":7777,"likes":67,"bookmarks":149}
- **raw_comments**:
  1. @ajs6888: @Suercha007 有同一套数据的对比吗，想看复杂度加上去值不值。

### [21] GPT 6.3 Astra 值得安装的 30 个开源 Skills 合集：覆盖 3D/CAD、工程与设计，附 GitHub 仓库与一键安装方式
- **post_url**: https://x.com/4rblaber/status/2134430419944952299
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-20 07:27:22+08:00
- **title**: 30 skills worth installing for GPT 6.3 Astra
- **content**: |
  30 skills worth installing for GPT 6.3 Astra. Every repo below is real and installs with one command
  
  3D + CAD
  
  01 blender-skills: 28 pro Blender workflows
  https://t.co/ISv8iqKRVj
  02 blender-image-to-3d: reference images to a game asset
  https://t.co/Ff6t1sHbTn
  03 threejs: 3D web with shaders, physics and XR
  https://t.co/ybpmh2GBBk
  04 cad: text to STEP parts and assemblies
  https://t.co/eERnaFfWSw
  05 sdf: simulator worlds with real physics
  https://t.co/eERnaFfWSw
  06 cadquery-skills: parametric code CAD with CadQuery
  https://t.co/u8ZGVPE7DM
  
  VIDEO + AUDIO
  
  07 video-understand: watches a video with frames and Whisper
  https://t.co/n2sRZTFyY0
  08 remotion-best-practices: videos in React with Remotion
  https://t.co/0FTopFJb6m
  09 hyperframes: write HTML, render video
  https://t.co/xofun2eIVT
  10 create-sound: synthesizes sounds from a text prompt
  https://t.co/GgWaodll9G
  11 generating-sounds-with-ai: audits Web Audio synthesis code
  https://t.co/LBrsIEebhw
  12 sounds-on-the-web: audits UI sound feedback
  https://t.co/bUcKrm15MR
  
  DESIGN + GAMES
  
  13 frontend-design: production UI without the generic look
  https://t.co/qblOevHDDn
  14 design-taste-frontend: frontends that do not look templated
  https://t.co/t6m2dtwt4g
  15 image-to-code: turns a reference image into code
  https://t.co/Iju7NvIxcZ
  16 godot-development: Godot scenes, nodes and GDScript
  https://t.co/ApuoBYvNes
  17 godot-optimization: profiling and speed for Godot games
  https://t.co/ApuoBYvNes
  18 canvas-design: visual art in png and pdf
  https://t.co/qblOevHDDn
  
  FINANCE + OFFICE
  
  19 dcf-model-builder: a DCF valuation workbook
  https://t.co/Iju7NvIxcZ
  20 three-statement-model-builder: three statement models in a workbook
  https://t.co/Iju7NvIxcZ
  21 xlsx: spreadsheets with live formulas
  https://t.co/qblOevHDDn
  22 pptx: decks from scratch or a template
  https://t.co/qblOevHDDn
  23 pdf: read, fill and build PDFs
  https://t.co/qblOevHDDn
  24 docx: Word documents built and edited
  https://t.co/qblOevHDDn
  
  AGENTS + CODE
  
  25 skill-creator: builds and improves your own skills
  https://t.co/qblOevHDDn
  26 mcp-builder: builds MCP servers
  https://t.co/qblOevHDDn
  27 webapp-testing: tests local web apps with Playwright
  https://t.co/qblOevHDDn
  28 dogfood: exploratory testing in a real browser
  https://t.co/p2qyjIZgKv
  29 agent-browser: browser automation for agents
  https://t.co/p2qyjIZgKv
  30 find-skills: finds the right skill for any task
  https://t.co/SSkyp7jEoH
  
  Install: npx skills add owner/repo --skill name
  For cadquery-skills: codex plugin marketplace add gAmUssA/cadquery-skills
  
  Bookmark this. Pick the field you work in and install 3 today
  
  [视频链接: https://video.twimg.com/amplify_video/2134430384171417600/vid/avc1/1180x1474/PyYrYIZxeL67dQmz.mp4]
- **tools_or_tags**: GPT 6.3 Astra, Agent Skills, Blender, GitHub 清单, 开源工具
- **external_url**: https://github.com/EL4CTEO/blender-skills
- **metrics_ref**: {"views":4406,"likes":46,"bookmarks":55}
- **raw_comments**:
  1. @jakeryanirl: @4rblaber Saving this

### [22] Gergely Orosz 发问引发 160+ 回复：2022 年至今 AI 突飞猛进，但移动端（iOS/Android）自动化 E2E 测试真的进步了吗？
- **post_url**: https://x.com/GergelyOrosz/status/2134598624919130413
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-20 18:35:45+08:00
- **title**: AI 爆发四年后，移动端（iOS/Android）自动化 E2E 测试有实质性突破吗？
- **content**: |
  So there’s been tons of AI progress since 2022. But has there been any meaningful improvements when it comes to automated e2e testing on mobile (iOS, Android) since then at all? It’s been slow and unreliable since forever… and not that you can rewrite it in Rust
- **tools_or_tags**: 移动端测试, E2E Testing, iOS, Android, AI 工程化
- **external_url**: 
- **metrics_ref**: {"views":52798,"likes":472,"bookmarks":203}
- **raw_comments**:
  1. @muvaff: @GergelyOrosz The actual test APIs are still limited by the platforms and all frameworks are built on them but the scale is more or less solved. @limrun brings up 1000s of simulators sub-second and your favorite test implementation can orchestrate it all
  2. @Baconbrix: @GergelyOrosz npx serve-sim — free, oss, byo compute
  3. @MaryLBMC: @GergelyOrosz Not really but I've been working on a way to meaningfully improve how to test iOS VoiceOver focus. Historically it has been a tedious manual process. Check out VOFocus https://t.co/L6QdyfwipX! It lets Agents drive VoiceOver and supports automated screen reader checks in CI.
  4. @imowenlan: @GergelyOrosz Honestly? Not much, from what I've seen. The hard part was never writing tests. It's device state. Permission popups, keyboards, animations, flaky networks. Agents write tests faster now. They break on the same stuff. Anyone seen one hold up in CI?

### [23] 开发者讨论：Anthropic 领跑 AI 两年、Claude Code 改变了写代码方式，为什么一提「减速」就被全网群嘲？
- **post_url**: https://x.com/0xdierich/status/2134182156003951018
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-19 15:00:51+08:00
- **title**: 为什么 Anthropic 靠产品赢得口碑，但 Dario 一提「减速」就遭到开发者群嘲？
- **content**: |
  honest question:
  
  Anthropic has been leading AI for 2 years straight.
  Opus stays at the top.
  Claude Code changed how we build.
  they clearly know what they're doing.
  
  so why does everyone immediately dismiss Dario the second he says we should slow down the AI?
- **tools_or_tags**: Anthropic, Claude Code, AI 安全, 开源社区, 观点交锋
- **external_url**: 
- **metrics_ref**: {"views":10408,"likes":34,"bookmarks":3}
- **raw_comments**:
  1. @sodeepinuranus: @0xdierich Because they basically said we should slow down, not them. Their internal models won’t have the same restrictions but they will force them on us? They will continue to make powerful models while stopping others from doing the same. Thats bs … they pretty much want control!!
  2. @EdgarMMartez: @0xdierich They are trying to block competitors. They are developing models without safeguards but they want others to let him in personally to oversee their shit. They say this technology will kill society but he doesn't care because he's literally developing it without slow downs.
  3. @QiXu552031: @0xdierich They never really lead ai. Their model is good, but never leading the industry to advance. It's always openai and Google doing that innovation and Anthropic just take it and execute it better

### [24] 高频痛点讨论：撞上限额后在 Claude Code 和 Codex 间反复横跳，大家如何跨 Agent 共享上下文？
- **post_url**: https://x.com/xianghu73574129/status/2134083541159882966
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-19 08:29:00+08:00
- **title**: 在 Claude Code 和 Codex 之间切换躲限额时，如何共享项目上下文？
- **content**: |
  Genuinely curious:
  
  Every time I hit a usage cap, I jump back and forth between Claude Code and Codex, but neither knows what the other was doing.
   
  How are you guys sharing context between them?
- **tools_or_tags**: Claude Code, Codex, 多 Agent 切换, 上下文共享, WORKLOG
- **external_url**: 
- **metrics_ref**: {"views":7944,"likes":22,"bookmarks":9}
- **raw_comments**:
  1. @rchardkovacs: This issue does not exist if you use a harness like PAL. I have several GBs of stored data about every decision every agent on my machine made. No matter which project I am working on and which agent I am using, it always knows what is the next steps and what we agreed on. It also solves vendor lock-in. You can switch providers constantly. Give it a try. And a star if you liked it. https://t.co/HWC09ByYrP
  2. @gabrielgaravitg: @anishekkamal @xianghu73574129 If it’s on a dedicated project I work on worktrees and that solves any issue . Than plan is generally something I spin as a chief session with a model like Fable take care of it
  3. @Fikimoner: Keep in a WORKLOG.md file in the root, along with other planning contracts it may reference. That md holds the latest active plan, and the checkpointed injections of agents as they implement and test things with timestamps and titles. That way your project has history other agents, or humans, can track. Documents to see what they implemented and refer to, and exact files changed.
  4. @jscollinsco: I'm working on a GitHub-based workflow. Private repo called inbox. Every task is an issue, and the issue thread is the shared context. A local runner on my Mac passes it to Claude, then Codex reviews, and both reply on the issue. I comment 'ship' or send changes. Neither agent needs the other's session, they both read the thread.

### [25] 开放讨论：官方视频大模型平台就能直接生视频，为什么大量用户仍去第三方视频网站/App？（12306 vs 携程之争）
- **post_url**: https://x.com/changchuan888/status/2134484316784849380
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-20 11:01:32+08:00
- **title**: 有了官方视频大模型平台，为什么大量用户还是去第三方视频网站/App？
- **content**: |
  有人问
  视频生成AI大模型官方平台
  可以直接生成视频
  为啥还有那么多人
  去一些视频生成网站/App生成视频？
  
  大家都可以上12306买火车票/高铁票
  依然还有几千万甚至上亿人
  去携程、飞猪、同程、去哪儿、智行、高铁管家买票
  而且用的都是12306的API
  
  所以，有了大模型API，不代表大模型能搞定全球所有用户
  
  大模型API + 场景痛点 + 产品 + 搞流量的能力
  依然有机会
  
  并不会被大模型直接抹平
  大模型不会，不能，也不敢吞噬一切应用
  
  大模型、应用、开发者是一个完整生态
- **tools_or_tags**: AI 视频应用, 套壳争议, 产品体验, 分发渠道, 创业讨论
- **external_url**: 
- **metrics_ref**: {"views":1646,"likes":12,"bookmarks":6}
- **raw_comments**:
  1. @Rk1ngggg: @changchuan888 12306 出票是稳，但改签退票、行程单这些碎活儿得有人兜着，用户才懒得换地方，生成视频也一样，出片只是中间一段
  2. @taiyanghere: @changchuan888 这个比喻我服，官方能做不等于普通人愿意用，中间那层体验和分发才是应用活下去的理由。
  3. @ntyxg: @changchuan888 做视频时，能只重做坏掉的那一镜，再把新片段放回原位置，就能省不少来回导出的工夫。
  4. @lawery_rolin: @changchuan888 有了 12306 照样有人用携程。模型再强，也替代不了懂场景、会做产品的人
