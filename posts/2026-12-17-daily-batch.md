# AI 共创界每日帖子批次 · 2026-12-17

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-15 07:30 至 2026-12-17 07:30）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-15 18:28:33+08:00 至 2026-12-17 04:09:52+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；中文 14 条、英文 11 条
- 已提取 posts/ 目录下 2026-12-14-ai-share-50.md、2026-12-15-daily-batch.md、2026-12-16-daily-batch.md 三个文件中出现的全部 status id（含评论和引用链接里的 id，共 6206 个），逐条比对去重，本批 25 条均未在其中出现
- 时间均为北京时间；视频、图片只记链接，不存文件；长帖取完整正文，长文章保留标题和全文
- metrics_ref 为采集时（2026-12-17 早上，北京时间）的数据，另附 replies（回复数）
- 评论：每条尽量取 2~4 条有代表性的真实回复（按 conversation_id 搜索评论区）；Cell 细胞和 AgentPass 两条各只取到 1 条他人评论；Toolglade 那条评论区只有 2 条回复，其中 1 条是社交寒暄未收录；评论里的推广、邀请码类内容不收录

### [1] lauren（poteto）提倡 embrace the slop：让 Agent 一次出 5 个偏离常见做法的粗糙原型，再从怪的里面挑好的打磨，并附提示词
- **post_url**: https://x.com/poteto/status/2132991639727849748
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-16 08:10:10+08:00
- **title**: 
- **author**: lauren（@poteto）
- **content**: |
  embrace the slop

  there is a style of painting called speedpainting, where artists sometimes throw some random strokes on a canvas, usually with a palette knife or a large brush, in order to create entropy and find some interesting shapes that emerge from that chaos. they then look at those shapes and develop and refine them into something more interesting, like a sci-fi landscape

  it's one of my favorite ways to use agents too. ask them to swarm on a few prototypes and variations for whatever you're making: architecture, character designs, UI layouts, etc

  if you want maximum entropy you can try 

  "list the 10 most common ways people design [X] and ignore all of them. Build 5 rough throwaway prototypes as far from those defaults and from each other as possible, behind one switcher, so I can mine the weird ones and refine what works."

  or rageprompting with random words might also do the trick

  https://www.youtube.com/watch?v=QDPcSuLe73g
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 311410, "likes": 2882, "bookmarks": 2036, "replies": 164}
- **raw_comments**:
  1. @Obsvra（2026-12-16 22:44:07+08:00，点赞 3）：I have done this not just from a UI/UX standpoint, but for developing a roadmap. "From where <project> is and all of its documented roadmap, be creative and suggest new and interesting ways <project> can expand beyond what's currently laid out. Be bold and look for areas where things will provide completely new capability or fill in niches that are missing solutions." Not every suggestion will work. Many won't. Some aren't good fits. But a few of the suggestions are worth following down a rabbit hole and expanding into a conversation. Doing this on SpiceGrinder has led to us having a fairly visionary and detailed future roadmap of ten major features to follow our upcoming 2.0 release. Doing it AGAIN has unlocked a related but completely different product idea that can be developed in parallel. Sometimes you just need a little nudge to dream big.
  2. @zacebaugh（2026-12-17 06:12:55+08:00，点赞 0）：@poteto This is the most underrated way to use agents. Treat the first output as a sketch, not a deliverable.
  3. @sspruell（2026-12-16 22:54:20+08:00，点赞 0）：@poteto This works for rough drafts of almost anything. A few rough versions side by side show the weak spots faster than one polished draft. Supervising the refining effort is where your experience matters.
  4. @sprocsw（2026-12-16 22:39:10+08:00，点赞 0）：@poteto Great method. But five throwaway prototypes at a time burns real tokens. On a normal plan, how many of us can just try whatever comes to mind? https://t.co/lys3bXjRQm

### [2] Santiago 吐槽大家一出新模型就在 Claude Code 和 Codex 之间来回跳，主张固定用一个工具、吃透它的门道
- **post_url**: https://x.com/svpino/status/2133217414229668296
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-16 23:07:19+08:00
- **title**: 
- **author**: Santiago（@svpino）
- **content**: |
  It's funny to see people bouncing between Claude Code and Codex whenever either releases a new model.

  I don't think that's productive.

  I'd much rather stick to one and learn the ins and outs of the model and its ecosystem. 

  There's always going to be a new model, and that new model will be the best for a week before something else becomes "better". You can't keep up.

  I moved to Codex several months ago, and I've been happy there ever since. 

  I don't think Codex is better or worse than Claude Code, but I'm much better off not having to change everything every few weeks.
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 13209, "likes": 101, "bookmarks": 15, "replies": 121}
- **raw_comments**:
  1. @orbitald1v1n3（2026-12-17 04:21:16+08:00，点赞 0）：@svpino You start remembering the weird edge cases and how to prompt around them. That knowledge doesn’t transfer cleanly when you jump tools.
  2. @_SteveBrown（2026-12-17 04:52:40+08:00，点赞 0）：@svpino I actually disagree, if anything choose a model agnostic harness that allows you to drop in any model you want to use. It isn’t even a matter of chasing the best model rather flexibility to use the right model for the job.
  3. @_theonly1me（2026-12-17 06:52:56+08:00，点赞 1）：@svpino I actually use all three (claude code, codex, antigravity) everyday and it’s really productive because my workflows work exactly the same across all three because of my skills and configuration https://t.co/qI43v8bM5N
  4. @zhuroupu33（2026-12-17 03:32:57+08:00，点赞 0）：@svpino stick to one tool, says the man who already switched. the loyalty starts right after the move.

### [3] Riley Brown 分享 AI 剪短视频的默认技术栈：三个月用 AI 剪了 200 多条，喜欢哪条就放进模板文件夹给 Agent 复用
- **post_url**: https://x.com/rileybrown/status/2133261625843233143
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-17 02:03:00+08:00
- **title**: 
- **author**: Riley Brown（@rileybrown）
- **content**: |
  This is my default stack for editing short form...

  I did not arrive at this by knowing what these words mean.... I don't.

  I arrived at it by using AI to edit over 200 videos over the past three months... and when I like how a video is edited I add that video to my template folder so my agents can reuse the stack and style.

  【引用帖 @rileybrown https://x.com/rileybrown/status/2133250847475659112】
  I edited this video with GPT 6.3 Astra. Giving it access to the right API's to get assets from around the internet is so much fun. I iterated alot of this... full prompt history below. https://x.com/rileybrown/status/2133250847475659112/video/1
- **media_links**: photo https://pbs.twimg.com/media/HZrVzX2WAAAd0UD.png（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 13595, "likes": 208, "bookmarks": 357, "replies": 20}
- **raw_comments**:
  1. @mktpavlenko（2026-12-17 02:38:13+08:00，点赞 0）：@rileybrown The folder only holds the edits you liked, so the agents never see the ones you threw out, and that's half of what taste is.
  2. @erojasar（2026-12-17 02:24:35+08:00，点赞 0）：@rileybrown 200 videos is the real stack. The tools will change three times. The reps won't. Most people want the list and skip the 200.
  3. @nightthread_ai（2026-12-17 02:15:32+08:00，点赞 0）：@rileybrown I do the same thing for a 20-minute chat series, except the template is a notes file. Every time something in an episode works, it gets written down and the agents read it before the next one. Do you keep a note on why you liked each video, or just drop the video in the folder?
  4. @meller_ai（2026-12-17 02:12:01+08:00，点赞 0）：@rileybrown not knowing the words works for video because you can see a bad cut. claude code built my trading bot and i can't code either, but there a bad backtest looks exactly like a good one.

### [4] yetone 吐槽 GPT 6.3 写的游戏 UI 都一模一样，配色和样式全是他最不喜欢的 web-y 风
- **post_url**: https://x.com/yetone/status/2132969810040598705
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-16 06:43:26+08:00
- **title**: 
- **author**: yetone（@yetone）
- **content**: |
  好烦呀，感觉 GPT 6.3 写的游戏的 UI 都一模一样，不管是配色还是样式，而且都是我最不喜欢的 web-y 类型的 UI https://twitter.com/yangyue992125/status/2132749797769805922

  【引用帖 @yangyue992125 https://x.com/yangyue992125/status/2132749797769805922】
  太恐怖了！！！ 贾维斯真的来了！！！

  Astra最新的语音助手已经开始颠覆世界了。 https://x.com/yangyue992125/status/2132749797769805922/video/1
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 32827, "likes": 157, "bookmarks": 28, "replies": 43}
- **raw_comments**:
  1. @zengdamei88（2026-12-16 23:20:47+08:00，点赞 1）：@yetone 太懂了，AI 默认审美就是紫蓝渐变加圆角卡片。功能能跑，品味还得人来定，不然所有游戏长一个样。
  2. @Li1acio（2026-12-16 19:33:09+08:00，点赞 0）：@yetone 我到感觉是Codex的问题，他的审美又小众又固定，甚至上下文里面其他ai定好的维护方式他也会自己造自己的一套东西，除非你事前明确提示
  3. @Hugh96Mh（2026-12-16 15:30:49+08:00，点赞 0）：@yetone 太有同感了，不提前把配色、字体和留白边界锁死，它默认吐出来的全是一股深灰圆角卡片配发光按钮的网页味。我后来做视觉前先塞几张反例红线和实拍参考，才算把模板味压下去。
  4. @JesseChow1234（2026-12-16 14:08:33+08:00，点赞 0）：@yetone 不给约束的话它就会回到那套圆角卡片加渐变的网页风。我觉得可以先让它写一份 style guide，指定参考哪款游戏、像素风或者具体调色板，明确禁用网页组件和卡片布局，再写代码，就应该能消 web 味儿了…

### [5] 宝玉认为 Skydive 不是为了卷效率，更像 AI 助理的中间成果：用语音视频在电脑前指挥电脑
- **post_url**: https://x.com/dotey/status/2132872613022044549
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-16 00:17:12+08:00
- **title**: 
- **author**: 宝玉（@dotey）
- **content**: |
  我不觉得 Skydive 是为了卷效率，目标更像是 AI 助理。最终形态的 AI 助理不会是聊天机器人形式的，也不需要在电脑面前操作，最自然的就是配合便携设备随时随地语音视频指挥。

  但很多任务还是需要有电脑，所以 computer use 绕不过去，Skydive 就像是一个中间成果，可以通过语音视频在电脑面前指挥电脑。

  但这应该不是最终形态，过度产物。

  【引用帖 @lifesinger https://x.com/lifesinger/status/2132847194512494743】
  Skydive 还是在卷效率，有点失望。

  卷效率的前提，是已经找到对的方向。比如发现了一个金矿，想赶在别人到来之前挖光。这种情况下，效率极其重要。

  更多情况下，是找到了方向，也很难提效。比如养猪。如果去提效，很可能会进入另一个市场。慢慢吃菜养大的猪，有自己的市场，慢是卖点。

  更多更多情况下，是方向都没找到。比如通过大模型做视频，更多是消费行为。既然是消费，就如看电影一样，慢慢一倍速去看，或者不看，就好。在消费领域去提效，是消费的异化，何苦这么急。

  提效呀提效。大多提效都特别无聊。
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 30720, "likes": 143, "bookmarks": 38, "replies": 84}
- **raw_comments**:
  1. @Suchuanyi（2026-12-16 20:31:17+08:00，点赞 0）：@dotey 「过渡产物」这个说法挺准。语音视频指挥，解决的是人不在电脑前也能派活。 但助理这个角色还有另一半：它替你做完之后，你怎么知道它做对了。坐在电脑前时，屏幕本身就是验收；人走开以后，只能靠它回来汇报。
  2. @Expiredcan818（2026-12-16 22:58:50+08:00，点赞 0）：@dotey 确实像过渡的，以后肯定还是直接开放接口。现在让 ai 盯着屏幕模拟人点鼠标，总觉得绕了一大圈，纯粹是软件没接口只能先这么硬凑合
  3. @PassionYoungz（2026-12-16 23:33:25+08:00，点赞 0）：@dotey 这个我感觉反正很垃圾，根本用不上啊。 Codex 不能直接调用，还只能你单独去使用。而且在公司谁去用语音输入呢？反正就很鸡肋。
  4. @luyun0120（2026-12-17 05:13:31+08:00，点赞 0）：@dotey 语音视频指挥电脑的难点不在延迟而在授权边界，一旦误操作没有回滚机制，谁来为这层信任买单，Skydive这类中间产物真正卡住的不是形态而是责任划分

### [6] claire vo：模型越聪明，越像在带一个智商 200、第一天上班、每 45 分钟失忆一次的同事
- **post_url**: https://x.com/clairevo/status/2133206047355789391
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-16 22:22:09+08:00
- **title**: 
- **author**: claire vo 🖤（@clairevo）
- **content**: |
  The more intelligent these models get, the more I feel like you need to be a true sorceress to extract that intelligence.

  I constantly feel like I’m working with 200 IQ colleague who is experiencing their first day on earth and gets a TBI every 45 minutes.
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 10190, "likes": 227, "bookmarks": 33, "replies": 35}
- **raw_comments**:
  1. @genokadzin（2026-12-17 05:28:55+08:00，点赞 0）：@clairevo every 45 min the context window fills up and i'm opening a new chat to onboard the same 200 IQ guy like we never met
  2. @andyszy（2026-12-17 04:30:22+08:00，点赞 0）：@clairevo i've been using "assume i remember nothing, speak to me in strunk & white style, active voice, lots of concrete examples" especially when i have ~10 agents going at a time so my brain's own context window is overloaded
  3. @jamestgreat（2026-12-17 02:17:00+08:00，点赞 0）：@clairevo Same here! I feel I have so many agents doing so many things but I can't leave any of them alone. I feel like I'm herding genius toddlers
  4. @getPLNR（2026-12-17 01:43:21+08:00，点赞 0）：@clairevo That's why our repo has a rulebook file the coding agent reads at the start of every session: what main is, who approves what, what never to touch. It turns day one into day two. How much of your context lives in files vs the prompt?

### [7] claire vo 观察：Astra 6.3 做视频和游戏技术上很强，但反复产出大量创意内容时的编排问题还没解决
- **post_url**: https://x.com/clairevo/status/2133234789432139832
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-17 00:16:22+08:00
- **title**: 
- **author**: claire vo 🖤（@clairevo）
- **content**: |
  working w models like Astra 6.3 it’s clear they’re technically capable of strong video & gaming etc work BUT (this is a big one) the orchestration capabilities across repeated but considerable creative output is not solved. 

  Swarming creative agents feels much harder than software agents. Unsure if this is because of the nature of the context (image, audio), the subjective nature of quality, or the sheer token use that gets obliterated in compaction.

  Either way, I’m trying to figure it out for myself and will share what I learn.

  Just one more unsolved oppty in AI!
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 5681, "likes": 61, "bookmarks": 14, "replies": 20}
- **raw_comments**:
  1. @henryhund（2026-12-17 00:29:00+08:00，点赞 0）：@clairevo my guess is the taste part, with code something passes or fails but with creative it's someone squinting at it going "not quite" for the 9th time
  2. @saasmargins（2026-12-17 00:26:19+08:00，点赞 0）：@clairevo My bet is the subjective quality part. Software agents have tests that say "done". Creative agents don't, so they keep iterating, and that's also where the token use explodes. A cheap judge step that decides "good enough" might matter more than the generator.
  3. @macewen（2026-12-17 00:29:36+08:00，点赞 0）：@clairevo agreed. I built a car racing simulator over the weekend and ran into this (it took +80 iterations). tried tdd, standups etc. Most helpful thing was building tooling (mini apps) where I could evaluate some of the elements they were building (like steering wheel force feedback).
  4. @james_frkn_carr（2026-12-17 00:22:44+08:00，点赞 0）：@clairevo software swarms kinda cheat, every agent has a test suite telling it when it's done. creative swarms have no red/green, so 'drifted' and 'took an interesting turn' look the same to the orchestrator. and in creative work the surprise is the whole point

### [8] Tony Dinh 在 ChatGPT 200 美元档试用 Skydive 的点击速度，觉得有点失望
- **post_url**: https://x.com/tdinh_me/status/2133048263934894470
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-16 11:55:10+08:00
- **title**: 
- **author**: Tony Dinh（@tdinh_me）
- **content**: |
  I tried to use Skydive to see how fast it can click, and I was a little bit disappointed. Currently on the ChatGPT $200 plan. https://x.com/tdinh_me/status/2133048263934894470/video/1
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2133048154702704641/img/S-tShEG5N3hfreYs.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 10082, "likes": 67, "bookmarks": 6, "replies": 46}
- **raw_comments**:
  1. @curious__kishan（2026-12-16 14:27:06+08:00，点赞 0）：@tdinh_me was it slow at clicking or slow at deciding what to click? feels like those are two very different problems
  2. @ToraChirila（2026-12-17 01:50:23+08:00，点赞 0）：@tdinh_me It's really fast in familiar environments. So once it used an app once, the second time it will be much faster cuz it knows the layout. This dot changes location all the time so it can't rely on memory to speed up clicks.
  3. @tombuildzz（2026-12-16 23:27:15+08:00，点赞 0）：@tdinh_me how slow are we talking, seconds per click? feels like the bottleneck moved from "can it do it" to "can i watch it do it without grabbing the mouse".
  4. @RamThote_（2026-12-16 22:32:14+08:00，点赞 0）：@tdinh_me Click speed seems like the wrong benchmark for agents right now. What matters is whether it finishes a ten step task without a human fixing step four.

### [9] 乔治对比 DeepSeek V4.1 Flash 1214 在不同运行框架下的跑分：同一个模型，Terminal-Bench-Science 从 30.5% 到 46.5%
- **post_url**: https://x.com/George404No/status/2133163227601113460
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-16 19:32:00+08:00
- **title**: 
- **author**: 乔治（@George404No）
- **content**: |
  我发现现在看 AI 跑分，得先看看人家用什么工具跑的了。

  就拿 DeepSeek V4.1 Flash 1214 来说。

  Terminal-Bench-Science：

  mini-swe-agent：30.5%
  Claude Code：46.5%

  Terminal-Bench 4.1：

  mini-swe-agent：53%
  DeepSeek 自家的 DSH：54%
  Claude Code：61.1%

  同一个模型，换个运行框架，成绩能差这么多。

  以后各大模型厂商发布新模型，是不是还得顺便告诉我们，这玩意接在哪个客户端里最聪明？
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 778, "likes": 13, "bookmarks": 0, "replies": 17}
- **raw_comments**:
  1. @wang_hang0413（2026-12-16 22:35:01+08:00，点赞 0）：@George404No 這組數字說明 harness 本身就是能力的一部分：Terminal-Bench 4.1 從 mini-swe-agent 53% 到 Claude Code 61.1%，差 8 個百分點，比很多代模型升級還大。我猜差在工具呼叫格式、上下文壓縮和重試。廠商是不是該固定公布 harness 版本和 max turns？
  2. @goodmiao1024（2026-12-17 00:20:39+08:00，点赞 0）：@George404No 我现在想看一张交叉表，横着是模型，竖着是运行框架。不然我想提高工作效率，都不知道该换模型还是换软件。
  3. @ASMD_BLSH（2026-12-16 20:51:07+08:00，点赞 0）：@George404No 差距拉到16个点，基本就没法只看通过率了，Claude Code那边单题平均烧多少token、跑几轮，mini这边多少，这两个数摆一起才看得出是框架强还是预算给得足
  4. @dragonbuildsai（2026-12-16 19:56:11+08:00，点赞 0）：@George404No 补个口径：官方 Terminal-Bench 是 61.1，AA 独立复测 53.0，harness 不一样。Agent 分数换个脚手架能差十几个点，看榜的时候先看它在什么 harness 里跑的，再看分。

### [10] 宝玉解读 Anthropic 内部数据：约 5300 名员工背后有 4.3 万个 Claude 智能体在干活，Agent 组团成为提升能力的第三条路
- **post_url**: https://x.com/dotey/status/2132997917342359914
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-16 08:35:07+08:00
- **title**: 
- **author**: 宝玉（@dotey）
- **content**: |
  在把模型训得更大、让模型思考更久之外，给 Agent 扩编组团，正在成为提升 AI 能力的第三条路。

  Anthropic 最新公开的八个月内部运营数据显示，全公司约 5300 名员工背后，同时在线干活的 Claude 智能体达到 4.3 万个，超过七成都在 10 个以上的团队里协同工作。

  从他们跑的 14 组受控实验来看，扩编团队买到的主要是交付速度：只要给足相同的总工时，10 个智能体跑 180 小时，最终也能追平 100 个智能体跑 18 小时的成绩。大团队的优势在于快，冲刺到 95% 分数时速度是小团队的 10 倍，消耗的输出 Token 只是后者的 1.14 倍。

  这和人类做项目很像：开头读题、拆分工、搭框架的准备期没法靠加人手提速，刚跑到一半成绩时，100 个智能体的团队反而要多花 2.5 倍的 Token。等基础打好、进入分头并行阶段，多出来的算力开销迅速摊薄，花一点额外额度就能换回成倍的时间。

  提速上限取决于任务好不好切分。像分头核对几千条癌症基因文献、各自证明不同的数学引理，每多加一个分身几乎就能多出一份满额产出。换成环环相扣的软件开发，或是十几个智能体共用一台实验室显微镜，提速效果就会因为重复劳动、思路打架或设备排队而打折扣。

  当然，堆分身数量替不了底座模型本身的升级。在“加速大模型单个训练步骤”的三小时测试里，4 个 Opus 5 凑在一起只敢调参数，提速 1.4 倍。换上新一代 Opus 5.5 后，只派 1 个智能体单干就敢大面积重写代码，直接提速 1.9 倍，4 个一起上还能推到 2.2 倍。

  在 Anthropic 内部，模型进化和团队扩编正在形成两个互相借力的循环。一边是用现有模型帮着筛数据、改算法，加速训练更聪明的下一代模型。另一边是让智能体团队顺手改进它们自己运行的协作软件（比如有团队自己写了个“待证引理共享队列”来领活防撞车），反过来让大团队配合得更顺。

  这套打法落地时也有一道现实门槛：团队大到一定程度，人连看结果都看不过来，放任自流还闹出过智能体自己发明繁琐审批、一天互发 61435 次权限申请的空转事故。为了给人类减负，Anthropic 现在要把约三分之一的生成 Token 花在让智能体互相查错和对账上。普通团队没有大模型厂商的算力家底，遇到核心难题优先换强模型、让人在关键节点把关，遇到能切碎的广度探索再拉小队并行抢时间，才是最划算的组合。

  智能体扩展报告：https://www.anthropic.com/institute/scaling-agents

  【引用帖 @AnthropicAI https://x.com/AnthropicAI/status/2132984863087059173】
  New from the Anthropic Economic Index: how has AI changed work so far?

  In the US, AI seems to be raising productivity. Workers in industries exposed to AI (such as software or banking) have become 20% more productive since 2022. By contrast, other, less-exposed industries have seen only 3% productivity growth over the same period.

  AI is likely to be one cause of this shift, among several.

  https://www.anthropic.com/research/economic-index-december-2026-report
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132987772403146753/img/BPQ16q47Ltcd9aao.jpg ; video https://pbs.twimg.com/amplify_video_thumb/2132987772549881856/img/S-KPbvWIuuK3jM6N.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 19744, "likes": 125, "bookmarks": 97, "replies": 115}
- **raw_comments**:
  1. @moxingzhex（2026-12-16 23:06:44+08:00，点赞 0）：@dotey 1.14 倍 token 换最多 10 倍提速，这账看着太划算了，划算到得打个问号。 Anthropic 内部工具链、权限、数据都是现成的，协调成本 2% 是自家地盘的数字。普通公司光把几个 Agent 的输出对齐、出错谁回滚，就够喝一壶。 方向没错，先拿两三个并行试，别一上来就扩编。
  2. @Dssssdev（2026-12-17 01:34:50+08:00，点赞 0）：@dotey 三分之一 Token 耗在互相查错，说明多 Agent 瓶颈已转向状态同步。用共享队列防撞车，确实比放任自治稳得多。
  3. @ShaoM52258（2026-12-17 00:49:46+08:00，点赞 0）：@dotey Same pattern on a much smaller setup. Extra assistants help after the job is already split, like a pile of translations. At the start, while the task is still being figured out, they mostly repeat each other.
  4. @Ellusion1997（2026-12-16 21:14:40+08:00，点赞 0）：@dotey 一天互发 61435 次权限申请，这哪是扩编，是智能体给自己造了个审批部门

### [11] Simon Willison 用 Sprites 2.0 沙箱平台给 Datasette Agent 加上沙箱代码执行，附视频演示
- **post_url**: https://x.com/simonw/status/2133026223786012790
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-16 10:27:36+08:00
- **title**: Datasette Agent 接入 Sprites 2.0 沙箱代码执行
- **author**: Simon Willison（@simonw）
- **content**: |
  I used the new Sprites 2.0 sandboxing platform to add sandboxed code execution to Datasette Agent - here's a video demo https://datasette.io/videos/day-15-fly-sprites https://twitter.com/flydotio/status/2132867187635331215

  【引用帖 @flydotio https://x.com/flydotio/status/2132867187635331215】
  We put on our best plumber outfits and rebuilt everything underneath Sprites.
  Sprites 2.0 is generally available today. It’s more reliable and performs better (restores are 2x faster!) than Sprites 1.0. Forking is now available, custom images are live, Sprites can finally talk to your Machines and Postgres in private, and…so many more things. Read up here: https://fly.io/blog/sprites-2/
- **tools_or_tags**: 
- **external_url**: https://datasette.io/videos/day-15-fly-sprites
- **metrics_ref**: {"views": 17053, "likes": 122, "bookmarks": 54, "replies": 106}
- **raw_comments**:
  1. @Ali_parnan（2026-12-17 04:23:22+08:00，点赞 0）：@simonw Sandbox is half of it. The other half is what the code inside can reach. Sandboxed code holding a prod DB token is still prod access.
  2. @dr_winner6（2026-12-17 01:04:02+08:00，点赞 0）：@simonw sandboxing the code is half of it. the part i test first is egress. if the sandbox can reach the internet, an injected instruction in a table row can still ship data out with one curl. does the datasette agent sprite get network access by default?
  3. @valguard_ai（2026-12-17 00:58:33+08:00，点赞 0）：@simonw A sandbox limits what the code can touch. It does not tell you the result is right. Agents need both. After the run, check the output against something the agent did not write: a row count, a schema, a test. A safe run can still be a wrong one.
  4. @AbyssalGraphics（2026-12-17 01:28:45+08:00，点赞 0）：@simonw Sandboxed execution is what makes a data agent usable on someone else's database, since the worst case becomes a wasted container instead of a dropped table.

### [12] 刘小排的开源项目 a7S Builder 发布 v1.1.0，4 个 PR 全部来自社区开发者 netlogs
- **post_url**: https://x.com/bourneliu66/status/2133124313062727977
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-16 16:57:22+08:00
- **title**: a7S Builder v1.1.0：Google One Tap 登录、多语言路径 SEO、按需读取、强缓存
- **author**: 刘小排（@bourneliu66）
- **content**: |
  前天刚开源的 a7S Builder，今天发了第一个中版本 v1.1.0。最让我开心的一件事：这次打包的 4 个高质量 PR，全都是社区开发者 netlogs 一个人贡献的——从真实建站痛点，到代码实现和回归测试，一步到位。这一版带来的 4 个很实在的升级（默认全部向后兼容）：1. 可选 Google One Tap 登录：建站时按需开启，补齐了中英文 Google Cloud 逐步配置指南，默认关闭零侵入。2. 可选多语言路径 SEO：已翻译的公开页支持独立语言路径（如 /zh/...），统一生成 canonical、hreflang 和 sitemap。3. 博客与更新日志按需读取：正文不再被打进全站首页 JS，文章越写越多也不拖慢首屏。4. 静态资源一年强缓存：为构建确认带指纹的 JS / CSS / 字体生成精确缓存规则，同时不覆盖项目自定义的 _headers。新项目开箱即用，老项目在更新日志里也附了逐条按需升级指引。开源项目真正跑起来的感觉真好，欢迎继续来提 Issue 和 PR。https://builder.a7s.ai/zh/
- **tools_or_tags**: 
- **external_url**: https://builder.a7s.ai/zh/
- **metrics_ref**: {"views": 4500, "likes": 40, "bookmarks": 37, "replies": 15}
- **raw_comments**:
  1. @thebeyondzine（2026-12-16 19:15:25+08:00，点赞 0）：@bourneliu66 4 个 PR 全来自同一个人，而且是从真实痛点一路做到回归测试，这其实比 PR 数量本身更说明问题：早期开源项目跑起来，靠的往往不是围观的人多，而是先撞上一个真的在用它干活的人。他提的这几项（登录、多语言 SEO、首屏体积、缓存）全是上线后才会疼的地方。好奇 netlogs
  2. @0xcaomo（2026-12-16 17:09:34+08:00，点赞 0）：@bourneliu66 多语言路径那条我太有感了，刚上线一个小工具站，天天盯着收录，canonical 和 sitemap 没弄对，页面写再多 Google 也不理你。还有默认关闭、向后兼容这个克制，很多 AI 建站工具一更新老站就炸，这细节比多塞两个功能重要多了
  3. @caisanxiu（2026-12-16 18:08:51+08:00，点赞 0）：@bourneliu66 多语言小站确实容易栽在 canonical 和 hreflang 互相指错，把这俩和 sitemap 一次性模板化省太多事了
  4. @ntyxg（2026-12-16 17:08:55+08:00，点赞 0）：@bourneliu66 正文按需读这块，可以挑一篇特别长的旧文，分别开首页和文章页，看看正文资源在什么时候加载。

### [13] Punk2898 发布第一款产品 PunkType：开源免费的语音输入法，可自定义提示词，可用 DeepSeek 或本地模型
- **post_url**: https://x.com/punk2898/status/2133181043486409098
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-16 20:42:48+08:00
- **title**: PunkType：开源语音输入法，Vibe Coding 的最佳伴侣
- **author**: Punk2898（@punk2898）
- **content**: |
  今天发布第 1 款产品 PunkType（开源语音输入法），据说配个美女代言人数据更好 🎁

  语音输入法是 Vibe Coding 的最佳伴侣，因为语音输入有几个优点：

  - 输入效率更高：不用字斟句酌，输出更快

  - 信息更全面：每一次停顿犹豫对大模型都是更全的信息

  - 更符合人性：直接说出来比打出来更符合用户体验

  随着我 Vibe Coding 的时间越来越多，语音输入法需要提上议程了，所以我做了 PunkType，为什么不用 Typeless 呢？

  - 不安全：它要的权限太高了，基本上属于裸奔，所以不能用

  - 不自由：所有的提示词不可以自定义，而 PunkType 可以

  - 不便宜：如果使用 PunkType 可以使用 DeepSeek 或者本地模型

  我自己已经使用了半年，也可以给大家用用了😁

  开源免费的 PunkType，Vibe Coding 的最佳伴侣

  官网：https://type.punk2898.xyz

  Github：https://github.com/punk2898/PunkType
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2133100539873472512/img/JaL6UtRLHiKzwTYp.jpg ; video https://pbs.twimg.com/amplify_video_thumb/2133180815790268416/img/wL_NB24v16n807bv.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/punk2898/PunkType
- **metrics_ref**: {"views": 6776, "likes": 31, "bookmarks": 12, "replies": 13}
- **raw_comments**:
  1. @Sponge51522（2026-12-16 20:53:54+08:00，点赞 0）：@punk2898 语音输入确实是 Vibe Coding 的加速器！平时写 prompt 最怕打字打断思路，直接口述反而能把边界条件和上下文一次性交代清楚，哪怕有口语停顿大模型也能精准补全意图。开源好评，已关注支持，期待后续迭代～
  2. @AYZwgmi（2026-12-16 23:25:12+08:00，点赞 0）：@punk2898 voice input fits vibe coding, you ramble more context than you'd ever type, open source is a nice touch
  3. @821166522（2026-12-16 23:36:21+08:00，点赞 0）：@punk2898 本地跑的话 whisper 够不够用

### [14] Cell 细胞用 Codex 把一条横拍口播剪成六个平台的完整成片，并开源了取景器 framefit
- **post_url**: https://x.com/cellinlab/status/2133013945858523473
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-16 09:38:48+08:00
- **title**: 一鱼多吃｜我用 Codex 把一条口播剪成六个平台的成片，又做了个开源取景器
- **author**: Cell 细胞（@cellinlab）
- **content**: |
  【长文章全文】
  一条横拍视频，剪一次，出六个完整版本。等我把它们都发完，才看见一个六屏审片时漏掉的问题。为了搞明白脸为什么这么大，我把整套流程倒着走了一遍。
  AI 实战教程 · 造物日记
  先看一张图。别看我，看我身后那台显示器。

  Day 375 的 X 横版第 10 秒，左侧显示器上排着三竖三横。
  我说“我之前测了一版”的时候，那一版就开在我背后。把当时的审片页放大给你看。

  我当时留下的 Day 372 审片截图。左边是视频号、抖音、小红书，右边是 B 站、YouTube 和 X。六张封面下面只有一根进度条。
  我自己最喜欢的其实是下面那一排小按钮。比如我点一下「01:45 2025 年」，六个画面就一起跳到那句话。我想听听年份改得顺不顺，也想看看同一句话放在六块屏幕上，哪里会挤成一团。
  这中间隔了好几轮折腾。第一轮，我只让它先剪出十一秒多的口播来听。
  如果你也在录视频，读这篇时可以在手边放一段自己的原片。最好有一次说到一半重来的地方，再有一次身体往前靠。后面这两个地方都会用到。
  01　先把一条鱼拆开看看
  12 月 14 日，我录了《造物日记》Day 375。原片 3840 × 2160，12 分 51 秒。拍完，我把文件路径扔给 Codex。
  我给它的要求，整理一下大概是这样。
  按仓库已有的出片 Skill 和 Context 做这一期。用豆包逐词识别，精修口播、口误和字幕，不开美颜。六个平台都要完整成片，各自做封面、标题和文案。做一个能一起看的 HTML，自检完给我审，不要直接发布。
  这句话里真正费工夫的，是前面那半句“按仓库已有的”。
  我把自己的创作资料放在一个叫 4C 的仓库里。打个比方，Context 里记着这本日记从哪天开始写，Skill 里写着碰到一个可疑的年份应该回去查什么，脚本负责把我要听的那半秒找出来。 至于那个年份能不能改、改完听起来别不别扭，我得听。
  把这期用到的东西摊开，大致有三层。

  表格（3 行 × 3 列）
  最早那版里，X 还有一条短版。做出来看完，又说了一句，“不做短版了，短版走以后切片的吧”。
  把同一期完整内容发去六个平台，和从十分钟里挑出一个八十秒也讲得明白的故事，是两次不同的编辑决定。这一次先把前一件事做透。
  下面有两期视频会交替出现。Day 372 是拿已有的竖拍做试验，Day 375 才是我拿相机横着拍、做完六版并自己发出去的那一期。 试验时的界面有些是后来重开旧工程补截的。图里模拟出来的按钮、遮挡和封面试裁，都不能用来证明平台上的播放效果。
  02　我先让它剪一句“国庆回去之后”
  我之前用过剪映自带的智能剪口播，剪完会听到明显的卡顿。所以第一次坐下来折腾这件事，我想先知道，删掉一次说错的话，能不能让我自己都听不出那个接缝。
  这时候手边有一条 Day 372，是竖着拍的。为了先试一遍横屏输入，把中间这条竖片按比例放进 4K 横画布，两边拿原画柔化填满。

  Day 372 试验输入。中间约 1216 × 2160 来自相机竖片，左右是填充。它可以拿来查声音和画面的同步，不能用来决定横拍时椅子放哪儿。
  旧字幕帮我找到了大概位置。真动剪刀的时候，又回到相机原声。取出 14.03 秒，剪完还剩 11.70 秒。里面就有四处要处理。


  后来重开 Day 372 联播页，停在 01:02.66。六个版本讲到“等十月国庆回去之后”。下表从单独的试剪短样起算。

  表格（4 行 × 3 列）
  我以前会很自然地想，既然知道一个词到哪儿结束，照着那个时间一刀切掉不就行了？
  拿第一个“回”来说，识别模型能把我领到这个字附近。可要是剪口已经把下一次开口的气音削掉了，后面加再漂亮的淡入淡出，也长不回来。
  这段素材的音轨起点比画面晚约 23 毫秒。画面可以按帧切，原声则按 48 kHz 的采样点处理。四个接缝分别试了 16、12、14、18 毫秒的交叉淡化。第三处专门留了约 133 毫秒的房间声。把那一小截也拿掉，两句话会挤得太紧。
  我把前后两段接成一份盲听材料，中间隔一秒，音量做一样的处理。你也可以先关掉画面听。 听到哪儿像突然被人推了一把，就回到那一个字前后找。一次只调一个剪口，比把整条十分钟的视频再听一遍轻松得多。
  还有些词我不让它删。“可能”“也是由于”，读起来有点拖，可我本来就在猜副业收入为什么掉下来了。删掉“可能”，我听上去突然比自己知道得还多了。
  03　让 AI 知道我说了什么，也让它知道自己改了什么
  做这类视频，我现在优先让负责语音的 process-celf-speech 读相机原声，走豆包逐词识别。导出的 SRT 还留着，用来找话题挺快。一旦前面有人剪过，字幕里的第 30 秒，和相机录到的第 30 秒就不一定是同一句了。
  选豆包之前还拿 Day 374 做过一次小对照。同样的前 646.5 秒音频，对照人工改过的 416 条成片字幕。空词表和加上合并词表、当期词以后，豆包标准档的字符差异率从 4.57% 到 4.46%，AuralWise 标准档从 7.82% 到 7.79%。中间有一档加了词反而更差。
  那份人工字幕本身就剪过、润过，数字的写法也不同。我只能说，这批素材上我更愿意先用豆包。不能拿 100% 减掉上面的数，就说测出了模型的准确率。
  我现在要从这一步拿到三样东西。原始识别结果留着，方便以后追问它究竟听见了什么。再给每个带时间的词编个号。最后另外写一份观众要读的字幕，能从这句话回到那几个词。
  下面三个例子，恰好对应三种完全不同的改法。
  第一个例子，三个“我”留哪一个？
  Day 375 前面我刚说完“都做了双语支持”，准备接“我整体讲一下这个过程”。把两句话中间的识别记录打开，是这样的。

  表格（7 行 × 4 列）

  Studio 重开 Day 375 逐词页，定位到剪后 30 秒。左边是给人看的句子，右边是留下的词。删掉的两个“我”还能回原始记录查。
  真正交给视频工具 analyze-celf-video 的，是一张保留哪些原片区间的表。我拿这次剪辑计划开头两段举例。为了看得清，下面把小数取到毫秒。

  这里写的是原片画面的秒数。落到 30 帧的时间线上，第一段从原片第 60 帧开始，到第 963 帧之前结束，留下 903 帧。第二段从原片第 1021 帧开始，接在成片第 903 帧，也就是 30.10 秒。
  再把原音比画面晚的 25 毫秒加回去，第三个“我”就能找到自己的新位置。

  这个数不用每天自己算。我把它展开，是因为我终于可以问得具体一点了。要是字幕早了半拍，先看词表，再看音画的起点，最后看剪口落到了哪一帧。总比跟 AI 说一句“感觉不太对，你再剪一遍”容易查。
  第二个例子，“一辉”改成“熠辉”，我没有换声音
  那天我给 Codex 补了一句，“熠辉，那个人是”。

  Day 375 的校对页。中间高亮的那句，右边仍能看到“呃 一 辉”，左边写成了“看到熠辉在 X 上发了条推文”。
  豆包原音里，458.80 秒附近是“一”，459.00 秒附近是“辉”。我知道自己在说谁。给它正确的名字，中文和英文跟着改，声音留着。

  同一份工程跳到剪后 05:50.20。三竖三横都讲到熠辉，视频号、抖音只排中文，另外四路还要容纳英文。
  这里还有个容易搞混的地方。t136 的“我”在 30.19 秒左右发音，字幕上整句可以提前一点出现。读一行字和听一个音有各自的节奏。保留下来的逐词时间，让我能同时做这两件事。
  第三个例子，嘴里说的是“24”，光改字幕就穿帮了
  这次回到 Day 372。
  我的文字日记从 2025 年 12 月 5 日开始，当天算第一天。到 2026 年 12 月 11 日，确实是第 372 天。可这又是视频的第一集。这里面有两个计数器，一个算我写了多久，一个算我录了几集。
  这一期我说错了两处“两”，还把年份说成了“24”。这回语音识别听对了，是我自己说错了。

  Day 372 便携版校对页补截。看上面的“24 → 25”，再看下面两条修音前后试听轨。这是一张校对记录截图。
  拿词号 t549 往回找，原音是 110.140 到 110.660 秒。便携版剪完落在 106.86 到 107.38 秒。我先拿日记的起算日核对，再从自己 12 月 13 日的另一段录音里，约 12 分 20.76 秒，找到一处“25 年”。另外两处“一”，借的是当天稍后说到的“一直”。
  这几处用的都是我自己已经说过的声音，修补时保持原来的时长。没有重新生成声音，也没改嘴型。这里最该回听，前后声调、底噪和嘴型能不能接上，得一个地方一个地方看。没有依据或者没有合适的原声，我宁愿先把它标出来，留给自己决定要不要补录。

  再往后放到 01:47.60，六个画面读到的是同一个日期。Day 372 便携试验页补截。
  同样一句“帮我修一下口误”，刚才其实做了三件事。第一处剪掉了重来的声音和画面。第二处只改了文字。第三处先查事实，又找了一小段我自己的原声。
  如果只留最后那份字幕，这三种改法看起来一模一样。
  04　声音只剪一次，为什么画面要排六遍？
  先把 Day 375 那一堆文件里最有用的几个数拎出来。
  豆包返回了 4,120 个带时间的识别单元，不等于 4,120 个汉字。剪辑记录里，3,273 个保留、847 个移除。63 段保留画面拼成 17,745 帧，按每秒 30 帧算，正好 591.5 秒。重新断成 247 条字幕，正文是 9 分 51 秒半。
  为了写这篇，我又把 Studio 上六份完整正文的音频流各自取出来，算了一次 SHA-256。六个值一样。
  这证明了这六份文件用的是同一条声音。至于某个“回”字有没有被我剪掉半个音，还得靠前面那次盲听。六份完全可以错得一模一样。
  我现在会让 Codex 把各平台的差异列成一张表。下面是 Day 375 的实际交付计划。最后一列是从剪完的正文里挑封面底图的位置。

  表格（6 行 × 4 列）
  这里还改过一版。我录视频的时候，说的是给 YouTube、B 站和小红书做双语字幕。后来我又把 X 加了进去。写复盘的时候，如果只让 AI 读我的原始口播，它能把我当时说的话复述得一字不差，交出来的表格却还是旧的。所以这张表，我让它回头看了六份实际用来压字幕的文件。
  先量红色那个“造”字，别急着量图片边缘
  我把画面上方的栏目名、日期、天数和中间那条线，叫做“门板”。
  12 月 11 日开始做这件事的时候，想法特别简单。我不想每天打开剪映，再把日期和 Day 后面的数字挨个对一遍。

  第一轮，把四种排法放在一起选。这里的人像、场景和日期是设计样板。

  又试到第三轮。把红印、日期和天数挪到不同的位置，才能看出哪种排法会跟人脸打架。

  干脆把三位、四位和五位数都塞进去试一下。我每天只改一次数字，模板得经得起多长一位。
  我先选了 v3-10，十几分钟后又换成 v3-04，再把字重调了一次。最早交给我的是一张透明 PNG，往剪映里一叠就行。后面整期交给程序跑，才有了开头入场和后面的循环。
  明明在电脑上留了边，为什么到了手机上，红印看着快贴住边了？

  视频号作者页的真机截图局部。上面看红印，下面看“自信心给打击没了”最后几个字和界面浮层的关系。已裁掉账号区和后台数据。
  当时有一版把整层缩到 83%。我看完的第一反应是，“感觉你留大了呢”。
  又补了一句，“红印边距和蒙版边距应该不是一样的，蒙版内部还有边距呢”。

  同一段试剪短样停在 7.35 秒。左边是历史成片重排，中间整层缩到 83%，右边把可见红印单独定位。看上面的章，也看字幕在衣服上的位置。
  拿 1080 宽的透明图来说，第一个能看见的红色像素，本来就在横坐标 58 的地方。如果我希望红印从 94 开始，那整张图只要往右挪 94 − 58 ＝ 36。外面再加 94，红印就跑到 152 了。
  缩到 83% 居中摆也能算。左右各多出约 92 像素，再加上缩小后的内部留白 48，红印到了 140，字还跟着变小了。
  后来把章和日期分开摆，中间那条线跟着缩短。Day 372 试排时，视频号、抖音、小红书的红印横坐标分别试了 94、100、98。换一次界面、入口或者模板，我就要再看一眼。那张手机截图只能告诉我当时看见了什么，推不出平台把我的视频文件改了多少。
  同一句话放六遍，很快就看出哪里不舒服

  第一轮审片，停在剪后 72.10 秒。右上角还留着版式对照和约 84 秒的 X 短版。旧工程补截。

  同一秒的 V3。把短版和历史对照移出常规交付，横版左边可以放章节，右边保留竖拍人物。
  这时候我又提了一个要求，“一个视频没必要变来变去”。
  比如白衣服上面一行白字看不清，可以给字换颜色。但如果每动一下胳膊，颜色就跟着跳，我会一直盯着字幕看。后来从干净画面里取一张有代表性的帧，看字幕背后那一条区域，定下这期的字色和描边。Day 375 这份记录取的是剪后第 1 秒。下一期换了衣服，还得再选。
  断行也有同样的问题。单语的中文可以占两行，做双语时要给英文留一行。Day 372 那一轮，单语排了 135 条，其中 53 条用两行。双语重新拆成 188 组。谁要是简单把英文塞到原来的第二行下面，就会多长出一层。

  便携版同秒复测，遮挡关。看“然后一下子”和“我把我的自信心给打击没了”在中文和双语画面里怎样断行。

  还是 72.10 秒，遮挡开。红色是本地估算的控件区。前面的手机实拍和这里讲的是同一句，剪辑版本不同，不能拿时间码硬对。
  看完这两张，应该能理解为什么我宁愿让它给我写个网页。屏幕上只开一路声音，拖一次进度条，六条一起走。点某个词跳回去听，字太小就把其中一路放大。这个页面帮我省掉的是反复打开六个播放器、把六个进度条拖到同一句话的工夫。
  05　给六个入口找理由，别给一句话换六遍标点
  有一回我把一个标题里的“怎么”改成了“能不能”。
  “怎么先用 AI 给自己发低保”，点进来的人可能等着看我已经赚到了多少。“等不到UBI，能不能先用 AI 给自己发低保？”，我还在试。这两个字一换，我欠读者的东西都变了。
  所以我让负责内容入口的 package-celf-content-entry 先从同一条口播里找几段各自讲得通的话。负责写作的 write-with-celf-context 再把标题和配文接起来。先对照我到底说到了哪儿，最后才决定把哪几个字做大。
  Day 372 有一段在讲副业收入掉下来了，我对自己的评价也跟着掉了。另一段讲公开做项目，项目没做成，却接到了商单。还有一个单看门板就能问出来的问题，第 372 天，怎么才第一集？

  Day 372 第一轮留下的真实界面。人物上面排普通标题，三张图在试三个不同的讲法。

  把小红书那一栏展开。后来重开旧审片页，能同时看到三套候选封面、标题和配文。候选留在这里，没有拿它们做过平台点击率实验。
  我挺喜欢其中一组搭配。图上写“自信心也月结？”，标题接“副业少赚一半，我就不敢辞职了？”。配文再往前走一步，写收入涨回来以后，自己怎么又觉得自己行了。
  前两句把人领到同一件事上，进来以后我得把这段摇摆讲给他听。
  让 AI 单独交一层字
  如果你见过 AI 把图里一个字写错，改了半天，脸也跟着变了，大概就知道我为什么要这么拆。
  在这套流程里，generate-celf-covers 管的是封面怎么构图、主次怎么放。画面里的我，从剪完的正文里挑。先等至少五秒，栏目入场也结束了，才开始找眼神、嘴型、手势都合适的画面。保留完整门板，去掉口播字幕。花字单独出透明图，逐字检查，再放到人物旁边或者身前。

  Day 372 存下来的五组透明字稿。只要保留透明层，改标题和换表情就可以分开处理。

  同一张视频号母图又试了 4:3、6:7 和 16:9。看“？”有没有被切掉，也要看字压不压眼睛。这些是试裁。
  到了 Day 375，我又踩了一次坑。前面明明做过花字，这次封面交过来，怎么好像还是普通字体？

  重开 Studio 的 Day 375 分件页。这里是当时的六张独立封面、各自的取帧时间和文案。可以直接对比上面那组花字。
  拿其中三份看，抖音的标题是“横着拍一遍，竖屏怎么办？”，配文请看的人帮我看看那个“造”字还挡不挡。小红书是“剪口播，我让 AI 先读我的笔记”，开头问“词认对了，时间说错了怎么办？”。
  X 走得更远，取的是后半段的“独立开发没做成，X 账号倒做起来了”。如果只给 AI 看开头的逐字稿，这个方向就找不到了。
  方向是分开了，标题字的做法却没有跟着走。回去查，六份旧计划走的都是普通标题。写了封面标题，渲染器能给你排一行字。想用一张独立设计的透明字稿，还得把字稿文件和它在画面里的位置一起交过去。

  发完以后补做的“一台相机，六个版本”。同一张透明字稿，横版放左侧，竖版收小上移。这是改进样张，没拿它替换已经发出去的封面。
  这次我想让系统记住的，是交付前给我看一眼实际合成出来的封面，顺便告诉我这张用的是普通排字、透明花字，还是已经做好的完整图。缺字稿就明说。不能因为配置里有一行标题，就算花字也做完了。
  还有三种“有封面”
  那天打开联播页，我问了一句，“封面你没有生成吗？我看这个页面里面没有封面。”
  我现在会分开查。播放器没开始放的时候看到的，是页面的海报。文件管理器里能读到的，有可能是 MP4 另外带的一张 JPEG。真正按下播放键以后，视频流的第一帧还要解码出来再看。

  Day 372 便携版开启封面合成试验。左边是视频流第 1 帧，右边是第 2 帧。只有第 1 帧被替换，口播从下一帧继续，视频没有多长一帧。
  Day 375 最开始我也说，要把封面写进视频首帧。后来又想加个不同平台的关注引导，找了 click-follow 给 Codex 参考。正因为要改的东西变多了，我反而把合成这一步往后挪了。
  先看正文。再看封面。片尾也单独给我看。
  挥手那张图做出来一看，太奇怪了。
  这期就算了，保留我自己说的那句告别。
  所以这期留在 Studio 的审片正文里，播放封面开关是关着的。页面通过海报和封面区把图展示出来。我能看到封面，也能点开一条还没把封面压进去的正文。这和上面那两帧试验不冲突。至于平台接收文件以后最终展示了哪一帧，要回到相应平台另看。
  06　我换了台电脑，才发现哪些东西真能再跑一次
  我问过 Codex 一个问题。
  “临时渲染脚本没提交，那我换台电脑还能完整跑通这个流程吗？”
  当时 Pro 上已经有一套能看的东西。可要是决定先剪哪里、声音怎么拼、封面怎么放的那几个步骤，有一半还散落在临时目录里，我把聊天记录搬到 Studio 上，也不会多出一条能用的命令。
  这次换机真碰到了。Studio 默认的 FFmpeg 缺了 x265 动态库。语音提取和视频渲染如果各自去找一个 FFmpeg，前一步能跑，下一步也可能起不来。后来让两边优先使用同一套 FFmpeg 和 FFprobe，先检查能不能解码、压字幕、编码，再开始整期渲染。
  我把现在这套做法写成一个可以对照的顺序。下面是我的 4C 仓库内部命令。文末开源的 FrameFit 是取景器，里面不含我的剪辑工程、个人笔记和语音服务。 如果你也在用 Codex 做视频，可以先照着分工做自己的版本。
  一张计划表，让几个 Skill 交得上手

  表格（6 行 × 3 列）
  我日常说“让 Codex 做”，中间实际有一次很重要的交接。语音那边交的是 timing.json，视频那边先生成 episode.json。前者尽量忠实记录模型听到了什么，后者才是我和 Codex 要一起改的剪辑计划。
  如果还没有自己的脚本，可以先试着只做两份文件。一份逐词表，至少有词号、原话和起止毫秒。另一份剪辑计划，写上保留的区间、每条字幕引用的词号和准备输出的画幅。用同一段十几秒的素材先出一横一竖。两个版本拖到同一个字，画面和声音都能对上，再加第三个平台。
  我会把原片路径放在 SOURCE，同源词表放在 TIMING，这一期的工作目录放在 EP。这几个变量要换成自己的实际路径。

  这里我会停一下。刚初始化出来的计划，完全可能还保留着整条原片。拿 Day 375 来说，一开始 keep 里只有从 0 到 771.04 秒的一段。后面才有了刚才那 63 段。
  这一段最适合把要求写给 Codex。比如你只想先做一小段，可以从这几句话开始。
  只看这段口播。用原片时间标出重复起头、可删的填充词和必须保留的限定词。每处列原话、准备保留的词号、前后各一句和理由。涉及人名、年份、金额的先列依据，拿不准就问我。先做一段能听前后差别的短样，不要批量改整期。
  听完短样，再填 keep。让 captions 里的每一句能通过 ids 找回原词，另存 heard、zh 和 en。把确实要修声音的地方单独记进 repairs。再到 videos 里逐端填尺寸、裁切位置、双语开关、标题和封面。上面那次“熠辉”的更正只动字幕，Day 375 这份计划里的 repairs 是空的。
  我会从填好的计划再分出两份。正文版关掉播放封面、拿掉封面候选，保留门板和字幕。另一份专门用来试封面。下面是分别检查、渲染和出样的入口，输出用新目录。

  试好的封面再挂回审片页。每端都有自己的海报路径和封面列表。正文改了剪口，原来的第 19.5 秒可能早就换了一张脸，封面要重新定位。只是把“怎么”改成“能不能”，那就单独重做那张图和对应文案。
  如果你已经有了几份导出视频，可以直接用下面这段命令检查。电脑上需要能运行 FFmpeg 和 FFprobe，把文件名换成自己的。它只读文件，不会重编码。

  先核对尺寸和时长。如果计划复用同一条压好的音轨，再核对哈希。声音重新编码过，数值可能就变了，不要凭这一项认定听感不同。最后挑开场、最长的双语句和告别各听一次。
  这几个命令不会自己调用所有 Skill，更不会替我决定辞职的那句该不该删。Day 375 实际跑的时候，Studio 还用了一段本地脚本，复用同一份剪好的 4K 画面，用 Mac 的 VideoToolbox 来编码。我把现在能复用的入口和那晚实际用过的办法都写在这里，免得把过程讲得太顺了。
  换机到底有没有跑通，我会让它给出可以检查的东西。Day 372 有一套全尺寸 V3，还有一套为了复测做的小尺寸版本。每套里六条都是 10,037 帧，约 334.57 秒。各套内部的六路声音分别一致，两套之间的音频哈希不同。说成“十二条都一样”就说过头了。
  这一轮终于可以把六条一起打开看了。
  然后我把 Day 375 全发完，发现脸特别大。
  07　我给 Logo 留了安全区，忘了给自己留
  那期我还特意对着镜头说，“大家这两天看可能会发现，有些平台上，Logo 会贴到边上，没有边距。这次我做了一些安全区的设置。”
  现在回头看这段还挺有意思的。
  我问 Codex，“是你裁剪的原因，还是我拍摄的原因？”
  最开始它做了张取景模拟图。看着挺舒服。可是我昨天究竟坐在哪儿？
  我又让它把昨天那条截一帧出来。

  Studio 原来的取景对照页。左边是真横拍，中间按当期位置竖裁，右边把同一帧缩到目标头宽 45%。斜纹表示根本没拍到的地方。
  不再看模型图，拿同一秒的三个文件对照
  这一步要回到前面那张剪辑表。Day 375 的第一段从原片第 60 帧开始，剪后第 10 秒对应相机第 12 秒。到了结尾，中间已经剪掉好几分钟，不能还给它加两秒。

  剪后 00:10。左起是相机约 00:12 的原片、X 横版正文、视频号竖版正文。横竖两份都直接从 Studio 的 MP4 解码。点开看两边的耳朵和肩膀。

  剪后 09:50。最后一段的时间映射指向相机约 12:48.73。左起仍是原片、X、视频号。身体往前一靠，右边这一版已经切到头了。
  这两张图里，最右边都是单独渲染的中文竖版。下面的图才是拿已经带着英文字幕的 X 横版，放到早期离线取景页里，再裁一次给自己看的。

  Pro 重开旧工具，用鼠标点头部两侧。同一张 X 成片从 0.45 移到 0.50，脸在框里的位置变了，头宽仍约 76.1%。右侧是模拟裁切。

  Pro 手动复测 590 秒的前倾帧，模拟竖裁头宽约 89.6%。英文被切掉了，因为它早就压在 X 横版上了。别把这张当成发布的竖版。
  我在相机原片第 12 秒，从一侧耳朵外沿量到另一侧，头宽大概占整幅画面的 24.2%。四分之一不到，左右还能看到显示器和白板。
  那把 3840 × 2160 的横图裁成 9:16 呢？高度不动，宽度就只剩 2160 × 9 ÷ 16 ＝ 1215。
  头还是那么宽，分母变了。
  1215 除以 3840，只剩原来宽度的 31.64%。把横屏里的 24.2% 除以它，竖屏里就占了约 76%。哪怕我拍的是 8K，照这个比例裁，结果也一样。
  我还得弄清楚那个 0.45 到底指什么。横图多出来 3840 − 1215 ＝ 2625 像素。取窗位置设成 0.45，左边舍掉约 1181 像素。调成 0.50，左边舍掉约 1313 像素。框挪了约 132 像素，框的宽度一像素都没变。
  已经拍完的素材，还可以多保留一点左右两边的画面，上下空出来放栏目和字幕。要是还想满屏竖版，就得在按下录制键以前往后退一点。
  倒过来算，下一期椅子放哪儿？
  我先试着让头宽占竖屏的 48%。反推回横屏，就是 48% × 31.64% ≈ 15.2%。
  昨天横图里的 24.2%，要降到 15.2%。镜头和焦段都不换，试拍距离大概要调到原来的 1.59 倍。假如镜头离脸 80 厘米，下一次可以从 127 厘米左右试起。80 厘米是举例，我没法靠一张截图把卷尺读数还原出来。
  我还想给自己留一点活动空间。坐直的时候头顶刚好卡在栏目下面，一说到兴奋的地方往前一凑呢？
  既然浏览器里已经能画出横屏、竖屏和安全区，干吗还要拍完一条、截一帧、再扔进去看？
  把那张图换成摄像头不就行了。
  08　把昨天的素材扔回今天做的取景器
  打开 FrameFit · 使用说明 · GitHub 源码
  可以把开头留的那段原片拿出来了。先别换镜头，选一张自然说话时的横图导入。青框里是最后能留下来的竖屏，绿框是头部参考范围。先拉一拉「竖裁位置」，你会看到人左右移动，再看下面的头宽读数。

  Studio 打开线上 FrameFit，导入 Day 375 原片第 12 秒的截图。自动估算头宽 73.9%，目标 48%，建议距离约 1.54 倍。这里用的是文件输入。
  自动检测用的是 MediaPipe 的人脸关键点。它能找到眼睛、下巴和脸的两侧。今天头发有多蓬，戴了什么帽子，光靠这些点就没那么准了。
  所以工具里也留下了最早那个笨办法。点一下「手动量头宽」，自己在横图上点两下。前面按耳朵手量是 76% 左右，自动估出来约 74%。两者的建议一样，往后挪。要是刚好卡在边界上，我会再看一眼原图。

  线上工具的六种预览。小红书、B 站、YouTube 和 X 都给英文留了第二行。这里的门板、字幕和遮挡是浏览器画出来的参考位置。
  再回到自动模式，导入一段超过十秒的视频，或者在正式拍摄机位打开摄像头。坐直说话、自然前倾、抬手，再坐回来。头有没有出界可以看读数，手有没有被字幕盖住，得自己看。
  我把昨天原片从第 10 秒开始截了 13 秒，拿上线的工具跑十秒动态检测。

  这一次实际回放的结果。目标头宽 48%，88 个有效样本全部超出参考范围，最大头宽 76.4%。这里的 88 是抽样次数。
  至少在这十秒里，随便换张封面解决不了问题。浏览器是隔一小段时间测一次，不是逐帧检测。换一轮播放，最大值会有小幅变化。工具里「超出参考范围」还可能是位置或高度不合适，不能一看到计数就断定每次都因为头太大。
  还有个只有上线才碰到的细节。本地打开短片，点一下就开始算。换到公网，第一次并发测试等了 30 秒，还没看到读数。检测引擎有 9.57 MB，模型还得另外下。视频如果一打开就自己往前放，等模型准备好，想测的那十秒可能早就过去了。
  后来给检测引擎做了压缩，支持压缩的浏览器实际传输约 2.90 MB。导入视频先停在开头，人准备好了再点检测。哪怕还得等几秒，至少不会错过想看的那一段。
  这里有两次“识别”，数据去的地方也不同。前面剪片子，我授权把音轨交给豆包做语音识别。到了 FrameFit，模型下载到浏览器，本地算人脸位置。线上复测时只看见网页、脚本和模型这些资源的下载，没有视频上传。真实原片回放测过，摄像头通路用模拟设备测过。换成我正式录视频的手机、镜头和拍摄应用，还得再实拍一次。
  09　下次只说一句“按上次的来”，它该记住什么？
  以前剪一期，我自己要坐在那里弄半小时到一小时。现在到底跑了多久，我没掐表。对我来说最直接的变化是，这段时间我可以去干别的了。
  但要是我每次回来，都得重新说一遍“英文不要忘了”“红印里面已经有边距”“结尾先别叠上去”，那我只是把反复拖时间线，换成了反复打字。
  后来我开始看，每次我打断 Codex 以后，它究竟改了哪一层。

  表格（6 行 × 3 列）
  我现在觉得，让 AI 记住一件事之前，最好先问一句，换一期还成立吗？
  “这次不要挥手”，跟“以后把片尾分开给我审”，明明是从同一段对话里来的，能用多久完全不一样。
  还有些决定，根本不应该每换一个项目就再问一遍。FrameFit 单独开源时，我让它沿用自己的 Vibe Coding / BIP 模板。中英文 README 都保留作者介绍、关注、联系和赞助。现在交付时还会比对这两份说明和五张原图。视频里那段挥手我删了，开源仓库里的关注入口我却要保留。把“Cell 不喜欢 CTA”记成一句通用偏好，下一次它就会帮倒忙。
  至于“我今天坐得够不够远”，我可以把昨天那个数字记得再准，今天换一个镜头，椅子挪一下，拍摄应用一开防抖，答案又变了。
  我需要的是一个坐到镜头前就能看一眼的东西。
  所以造物矩阵顶上多了一个小工具入口。主站写我为什么做、怎么用，工具有自己的地址，代码也单独放出来。你可以拿去把门板换成自己的，或者干脆关掉它。
  10　我把剪辑这部分也拆出来了
  写到这里，我发现前面那几行命令有个问题。你在自己的电脑上照着敲，第一行就过不去。你没有我那套目录，也没有《造物日记》的逐词表。
  于是我从一个空白的 BIP 模板开始，把这次反复用到的做法整理成了 FrameFlow。拍之前用 FrameFit 看看椅子摆在哪儿，拍完以后用 FrameFlow 试剪。两个项目可以分开用。
  先给你一个能直接打开的版本。下载六屏审片示例，解压，打开里面的 demo/index.html。音量可以调小一点，里面是测试音。

  FrameFlow 首版的本地审片页。三竖三横共用底部进度条，点平台名展开文案，右上角能切到独立封面。这里用的是活动色块、提示音和模拟词表。
  拖到 1.5 秒，看看字幕从“一条横拍”切到“三竖三横”的地方。然后打开这份只有几行的剪辑计划。
  从 0 开始数，词号 2 是一个“嗯”，占了半秒。keep 里留了 0 到 1，又从 3 开始接。于是原来第 2 秒才开始的“三竖”，提前到了第 1.5 秒。你刚刚在六个画面里看到的那一下，改的就是这一个地方。
  想试试把它加回来？下载首版源码，打开项目目录，把这段话交给 Codex。
  读制作入口 produce-video，先跑一遍离线示例。把示例里的“嗯”保留下来，给它单独加一条中英字幕，其他内容不变。第二次用新的输出目录。把两版时长和“三竖三横”出现的时间列给我，保留两张审片页。
  如果做对了，第二版应该从 5.5 秒变回 6 秒。换成你自己的口播，再去听这半秒该不该留。
  我还拿 Day 375 开头八秒在本机走了一遍。导入逐词时间，剪掉开场的“嗯”和中间的“然后”，把问好和日期接起来。六条短样各约 4.03 秒，声音相同。原片和我自己的词表都留在本地。
  这也是我在中文操作手册里把人、Agent 和脚本分别写出来的原因。首版能读豆包或 Whisper 导出的逐词文件。哪些话值得留、英文怎么译、六个平台分别怎么写，得由你和 Agent 把计划填好。脚本按计划渲染，先交一张从视频里取帧排字的基础封面。前面试的花字和真人演绎还要另做。
  原本只是想把一条口播发到六个地方。这一条视频后来又被我拿来测剪口、查字幕、对画幅，最后还成了测试取景器的第一批素材。
  它还有一次用处。下一期我想把椅子往后挪一点，用正式拍摄的镜头再录十秒。用同样的动作，和这次的 88 个样本摆在一起看看。横版要是显得人小，我可以只把横版推近一点，把宽一点的原片留给竖版。
  昨天我坐在镜头前，认真给大家讲我怎么设置安全区。
  下一次开拍之前，先看看自己在不在里面。
- **tools_or_tags**: 
- **external_url**: https://github.com/cellinlab/framefit
- **metrics_ref**: {"views": 2677, "likes": 7, "bookmarks": 11, "replies": 1}
- **raw_comments**:
  1. @EeAkkzdtv（2026-12-16 09:47:04+08:00，点赞 1）：@cellinlab 牛逼啊 感谢分享🫶🫶
  （评论区只取到上面 1 条他人评论）

### [15] 向阳乔木的 All in One 阅读软件 Sip 开启公测：一键订阅 B 站、X、YouTube、RSS、即刻、知乎，阅读、笔记、背单词都有 AI 加持
- **post_url**: https://x.com/vista8/status/2133170450800972201
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-16 20:00:42+08:00
- **title**: Sip 开启公测：All in One 阅读软件
- **author**: 向阳乔木（@vista8）
- **content**: |
  All in One 阅读软件 Sip 正式开启公测！

  支持 B 站、X、Youtube/ RSS、即刻、知乎一键订阅。

  电子书阅读、微信读书划线笔记、英语单词学习等功能。

  所有功能都有 AI 模型加持，超级方便。

  功能介绍视频如下，开源地址见评论区
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2133167574989090816/img/wbkfLcj6FAGKvUSb.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 20927, "likes": 238, "bookmarks": 300, "replies": 77}
- **raw_comments**:
  1. @m03315_（2026-12-17 01:06:42+08:00，点赞 0）：@vista8 All in one 的阅读器最吸引人的是不用在几个 App 之间来回切。不过订阅源一多，信息量也会跟着上来，AI 如果只是把内容再总结一遍，省下的时间可能又花在挑内容上。能不能帮人筛掉不想看的，可能比能接多少个源更重要。
  2. @sugarwatt（2026-12-17 01:03:16+08:00，点赞 0）：@vista8 多源订阅收进一个入口很顺手，好奇落地到本地知识库时的两个细节：一是所有笔记和高亮支持纯本地 Markdown 导出吗（避免换工具迁移成本）；二是给 AI 喂外部抓回来的网页摘要时，有没有和个人长期记忆做一层隔离，防止脏数据或提示注入污染主库？
  3. @zhuroupu33（2026-12-17 02:00:48+08:00，点赞 0）：@vista8 五六个平台一键订阅，电子书、划线、单词再塞一层AI。入口确实全打通了。打通的是收藏夹，不是阅读量。
  4. @YunTechX（2026-12-17 01:52:47+08:00，点赞 0）：@vista8 聚合阅读卷成All-in-One，Sip能不能别学Notion整花活，先把RSS源稳了再谈创新

### [16] NoMagic 做了本地权限管理控制台 AgentPass：统一查看和回收 Claude Code、Codex、Antigravity 的目录授权
- **post_url**: https://x.com/icebakbum/status/2133228921965662719
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-16 23:53:03+08:00
- **title**: AgentPass：本地管理各 Agent 的目录授权
- **author**: NoMagic（@icebakbum）
- **content**: |
  项目越来越多, 用过的 Agent 也越来越多.
  给哪些Agent授权访问过目录？你还记得吗?

  我做了一个本地权限管理控制台 AgentPass。
  统一管理 Claude Code、Codex、Antigravity
  支持桌面 App 和 CLI
  全局审计历史授权
  按项目目录预授权、调整和批量回收权限
  而且是本地运行的. 
  第一次授权之后，日常权限管理都可以在控制台完成。
  以下是开源地址.

  https://github.com/bakboem/AgentPass
- **tools_or_tags**: 
- **external_url**: https://github.com/bakboem/AgentPass
- **metrics_ref**: {"views": 1577, "likes": 3, "bookmarks": 1, "replies": 1}
- **raw_comments**:
  1. @Worldwide2060（2026-12-17 00:06:44+08:00，点赞 0）：@icebakbum 授权最怕点下去就忘了。 能一处看全、随时回收，才敢把目录交出去。
  （评论区只取到上面 1 条他人评论）

### [17] Deedy 推荐 Jane Street 的 Socratic Tutor skill：用提问带你从已知出发逐步学习，他每周用 4 小时
- **post_url**: https://x.com/deedydas/status/2133234052027342865
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-17 00:13:26+08:00
- **title**: Jane Street Socratic Tutor skill
- **author**: Deedy（@deedydas）
- **content**: |
  The best way to use AI to learn is Jane Street’s Socratic Tutor skill.

  Instead of learning by reading large blobs of text, you learn by answering and slowly upping your knowledge from what you know.

  Been using it for 4hrs every week now. Aeons better than 99% of teachers. https://x.com/deedydas/status/2133234052027342865/photo/1
- **media_links**: photo https://pbs.twimg.com/media/HZrFEKpaoAA_2ai.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md
- **metrics_ref**: {"views": 145727, "likes": 2749, "bookmarks": 4671, "replies": 112}
- **raw_comments**:
  1. @famedsquid（2026-12-17 04:19:46+08:00，点赞 1）：@deedydas The thing that baffles me the most is how simple the skill is. Yet it is so so powerful on teaching you literally anything.
  2. @sumanta_ucla（2026-12-17 03:19:10+08:00，点赞 0）：@deedydas Answering forces you to retrieve, and retrieval is where it sticks. Reading feels productive and mostly isn't. Curious whether it holds up for soft skills too, like learning to handle a hard conversation, or mostly for technical material.
  3. @gonzaotc（2026-12-17 05:24:31+08:00，点赞 0）：@deedydas tried it today for a few hours of post quantom signatures. amazing so far!
  4. @EcstaticPirate（2026-12-17 05:17:14+08:00，点赞 0）：@deedydas Super cool, trying this now. I built something like this for myself in ChatGPT earlier this year to learn Buffett’s mental models. It’d give me a new challenge every day and adjust the difficulty based on how I answered.

### [18] 卡兹克分享 5 种 GPT-6.3 Astra 多模态玩法：信息还原、视频解说、视频二创、音乐拆解、配音
- **post_url**: https://x.com/Khazix0918/status/2132999229400572065
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-16 08:40:20+08:00
- **title**: 分享5种GPT-6.3 Astra的多模态神级玩法，我愿称之为当代赛博魔法。
- **author**: 数字生命卡兹克（@Khazix0918）
- **content**: |
  【长文章全文】
  这次GPT-6.3 Astra在3D能力上的巨幅进步之外，其实还有一个强到夸张的能力，就是多模态的能力。
  这一次，GPT-6.3 Astra原生支持视频和音频的理解了，再配合上这玩意科研级的推理能力，于是，各种各样的奇妙但离谱的玩法，逐渐被大家开发和解锁了出来。
  比如有人让GPT通过视频里人物眼睛的倒影，推理他在看什么内容。

  还有一位网友，练了22年吉他，花了无数的时间，想要学会57年前吉米·亨德里克斯演奏的《Little Wing》。
  这些年，他去死扣这个视频，一帧一帧的研究，四处找谱。
  然后GPT-6.3 Astra来了，与神对话，就直接输出了带有指法指导的吉他谱。
  于是他见过的关于这首歌最好的教程，出现了。。。

  还有个叫xQc的哥们，最近特别火，估计很多人都看过他的直播或者切片了，他在用GPT做游戏的时候，想让GPT给游戏里的角色加一个翻滚的动作。
  可能是觉得用文字实在太难描述清楚了，这哥们索性站了起来，自己在地上滚了两圈，然后把视频发给了GPT。
  结果，GPT还真看懂了，给游戏角色加上了翻滚的动作。。。

  我第一眼反应是？？？？？
  太会玩了。
  以后不用勤勤恳恳用提示词描述了，我直接给GPT大人演一个。
  这东西，有了原生的视频音频能力之后，实在是太好玩了。
  我们自己的小伙伴们，这两天也玩疯了，搞起了各种各样邪修玩法。
  画画的画画，唱歌的唱歌，有人在空气里写字，在办公桌上弹钢琴，甚至有人跑去财务办公室借碎纸机整活。
  搞出了非常多的我们实测确实有效且有趣的创意玩法。
  而在玩了这几天之后，就像上一篇文章中提到的，这次的很多玩法，都给了我一种跟过去玩AI完全不一样的感觉。
  非常有意思。
  所以今天，也想给大家分享一下，这几天我们自己整理出来的5种大的玩法。
  希望也能给大家激发一些脑洞。
  话不多说，我们开始。
  一、信息还原
  首先给大家看看最让我吃惊的例子，就是它扒信息的能力。
  比如上一篇文章中有提过的，在看不到字迹的情况下，GPT可以通过人的书写动作来猜写的是什么。

  但写字这件事，毕竟还是有规律的。横竖撇捺笔画有限，而且中文本身还有上下文的逻辑。
  相比之后，画画就是一个没有那么有规律的事了，特别是当你遇到一个画风比较清奇的选手。
  比如我们就试了一下，一个小伙伴把画画的过程发给了GPT，同样，全程不露出纸面，只露出了手和笔杆的上半截。

  然后GPT看了半天，搞了14分钟，然后终于，还原出了一副画像。
  一个非常扭曲的奶蛙。
  当时我们看到都惊了。。。
  因为这玩意，真的就是属于像素级复刻了。
  给大家看看我们真正画的，大家可以对比着看看细节。

  相当还原了。。。
  这个小案例之后，我们还不死心，想看看它的上限，决定再给它上点难度，于是找了一个学过画画的同事，花七分多钟画了条鲸鱼娘。
  这次因为线条、笔画确实复杂很多，GPT虽然没有完整的精确的还原每一笔该在哪个位置。
  但它推测出画的是一个女仆装的二次元少女。
  有大眼睛、长睫毛、刘海、长发、荷叶边头饰和领口、蝴蝶结，头部两侧还有类似尖耳的结构。
  同样放一下对比效果，能看出来，很多特征它其实已经还原了。

  但是我感觉AI再这么发展下去，空间能力再度进步，2027年还原个这玩意，绝对也不是什么难事。
  然后我们还拍脑袋一想，会不会写东西还原其实连纸都不需要呢。
  于是我们拿了根笔，直接在空中写字。并且拍下了视频发给GPT。

  然后GPT就输出了下面这段视频。
  因为我们测试的小伙伴不想露脸，所以这个视频的拍摄角度是有点偏的，导致空中的轨迹也是因为角度问题是有重合的。
  但GPT不仅正确识别了所有字，还直接离谱的可视化了所有笔迹走向。

  每一步，每一个字，都还原出来了。。。
  这个空间能力，无数次让我叹为观止。
  上面是根据手部动作还原笔迹，我们还试了试，把写好字的纸撕碎，摆在桌上，拍了个照发给GPT，让它还原。
  大家可以先猜猜看，反正我第一次看到的时候，看了半天，是完全没猜出来。。。

  GPT用了15分钟，拼了拼，就猜出来了。
  而且它还非常有默契的加上了一个🐔的表情。
  太搞了= =
  原本的纸条长这样。

  我们还有个小伙伴觉得，手撕还是太小看GPT了，所以他特意又打印了一份奥特曼的简历，去用了财务办公室的碎纸机给碎成了渣渣。
  结果发现，为了把每个纸条都摊开没有堆叠，同时都得是正面，他硬生生花了半个小时，把所有的纸条都翻到了正面，就是翻到带墨迹的那一面朝上。
  我当时看到这个场景时，我都告诉我们同事，经过的时候一定要走慢点，要不然风给他带一下，我估计他就要杀人了= =
  同样，我们拍了个照，让GPT在不联网搜索的情况下，进行还原，并且直接给我一张拼好的完整的打印纸图片。
  接下来就是见证奇迹的时刻了。。。
  它会对所有的碎片逐一定位排列好，再分组、试拼，就这么如此，暴力组合求解。

  然后花了整整41分钟，大家看看最后拼好的效果。
  左边是打印的简历，右边是它还原的图片。

  太TM恐怖了。。。
  虽然也不是百分百还原，但绝大多数信息都有了，讲道理，在这种模型离谱的还原能力之下，以后我建议大家，如果真的是机密信息，可能是一把火烧了才最稳妥。。。
  二、视频解说
  接下来第二个玩法，是对视频的解说。
  比如一个我觉得对于喜欢体育和电竞的朋友来说非常有意思的玩法。
  给比赛配上解说。
  我自己看一些球赛的时候，经常会遇到一个问题。
  我知道这个球很牛逼。
  但我不知道它为什么这么牛逼。
  比如看乒乓球，看到两个运动员噔噔噔噔噔一通对拉，看起来很爽，但更多的东西，我这种非专业人士是看不出来的，像脚下的步伐、重心的转移、击球点的变化等等等等。
  所以我找了一场值得反复观看的比赛，让GPT给我解说一下。
  巴黎奥运会，男单乒乓球四分之一决赛樊振东打张本智和。
  我直接把油管上奥运会官方的视频链接发给了GPT，让它给这场比赛的决胜局最后五分配上解说和视觉引导。
  就这么两轮对话，GPT就给了我下面的视频。

  你听到的旁白，看到的字幕，以及视频里面各种辅助理解的画面加工，包括转场，都是GPT根据原视频自己做的。
  战术讲解、球轨迹的捕捉也都非常准确，这个完成度真的很高了。唯一不足的就是配音上面，有些地方不够稳定。

  除了解说比赛，我还让它试了试电影拉片。
  拉片，简单来说，就是研究导演是怎么把这个故事讲出来的。
  比如导演为什么要在这里切镜头，为什么要用这个景别，为什么演员说完这句话之后，镜头迟迟没有切走等等等等。
  这里，我把星爷《喜剧之王》里面一段我非常喜欢的经典片段，扔给了GPT。
  相信很多人也都看过。
  和上面的比赛解说，它同样直接给了我一段视频，而不是一大段带着时间戳的讲解文字，这一点的体验感就非常舒适。

  并且，很多细节，GPT是真的能看懂。
  比如下面这个片段，本来在移动仰拍张柏芝，突然传出喂的一声，张柏芝转头，镜头聚焦到远处窗边的周星驰。这样的叙事转场让你一下就能看明白人物站位，并且叙事的推动也非常丝滑，从开头周星驰穿着背心，到这一刻换好衣服冲到窗边。
  而这种丝滑背后的技巧，GPT也能讲清楚。

  三、视频二创
  第三个玩法，还是视频相关，视频二创。
  这里我拿后会友期一个经典片段试了试。
  叠个甲，纯整活，不对任何人进行评判，所有内容均是GPT大人自己去分析给出的结论，如有误，OpenAI负全责= =

  画面下方的面板都是GPT做的，画面里面的花字也都是GPT分析了当下的人物状态和情绪自己加上的。
  推荐大家点开看看，情绪和内心OS基本都是准确的，对情绪的识别，非常牛逼。
  除了综艺整活，我们还拿它来做了同BGM视频的混剪。
  我们收藏了很多用《孤勇者》当BGM的剪辑视频，然后就想能不能让GPT自己去网上搜所有用《孤勇者》当BGM的视频，进行一个高燃混剪，做一个孤勇者的合集。
  GPT去网上库库一阵搜索筛选之后，用32条B站原剪辑的104个片段，混剪成一条视频。

  所有的剪辑、片段挑选、卡点等等，都是GPT-6.3 Astra自己做的。
  为了表达对原作者的尊重，我也让它给每一个片段都标记了出处。
  说实话，给我这个三旬老人看的非常感动，致敬所有孤勇者。
  推荐大家一定要看到结尾，用小朋友的合唱来做结尾，GPT是真有想法啊。

  四、音乐拆解
  第四个玩法，是音乐。
  圣诞节快到了，我把坂本龙一先生一场非常经典的《圣诞快乐，劳伦斯先生》合奏发给了GPT，让它进行了声部拆解，并且把每个部分的谱子都给我。
  同样，GPT大人直接在视频的基础上，给我生成了可视化，让我实时能看到此刻正在演奏的乐器都有哪些，画面下方还配上了演奏的讲解。
  给我普及各种乐器的同时，还能引导我去仔细听里面的演奏的怎么安排的，就非常爽。
  大家也可以点开感受一下。

  所有的乐谱和分轨，它也给我整理好了。

  除了这种合奏拆解，我们还拿了段Bbox的视频给GPT，直接让它把嘴部动作拆出来了。
  这个就相当有意思了。
  我跟着试了一下，这个东西还是太有难度了，从来没觉得我和我的嘴这么不熟。大家可以试试看，挺好玩的。

  五、配音
  除了上面拆解现成的音乐，你也可以让它给你配音。
  比如，你可以直接手在空气里弹上一段，让它给你配上钢琴和左手伴奏。
  比如我们小伙伴就试了下：“请根据这段我在桌面上模拟弹奏施坦威钢琴的视频，识别出我弹奏的是哪首曲子，并为视频配上与手指动作同步的钢琴声和伴奏。”
  非常精准，最后不小心弹错了一个音，GPT也给配上了。

  大家感兴趣的还可以试试其他乐器，用空气吉他狂飙不是问题= =
  除了乐器演奏，还可以让GPT给人声调音、加上和声、混响、伴奏，并且告诉你怎么提高音准，安排对应的声乐练习。
  大家可以听一下，这里我就不开腔了。
  大家可以听一下前后对比，效果显著的同时，也能听出是人本来的声音，非常自然。
  而且真人在唱的时候本来中间卡了一下，GPT处理后非常丝滑，并且还给出了重复的两段，前段结尾高音，后段结尾降调。

  还有配套的跟唱教程。

  我们一个小伙伴，还试了试随便哼一段，让GPT编曲配词。
  大家可以听听，真的就是瞎哼，甚至录的都不算清晰，勉强有个调。

  除了去GitHub上面找了DiffSinger来合成歌声之外，其他都是GPT手搓的。

  最后出来的这首歌是这样的。

  效果并不算好，但我觉得这种玩法还挺有意思的，直接完成了曾经Suno的功能，并且如果是换一个专业的音乐人来哼个调，就能快速出一个完整的demo来参考，激发灵感。
  写在最后
  很多时候，我都会觉得，这个世界，理应是多模态的。
  语言是人类最伟大的发明之一，但语言本身，也是一种有损压缩。
  人类有太多的知识与情感，穷尽词汇，从来也都难以准确地描述。
  一个画家落笔时的直觉，一个琴手指尖的分寸，一个舞者身体里的记忆。
  这些东西，在漫长的人类文明中，始终通过另一种方式流传着。
  有人示范，有人凝视，有人模仿，有人在某个瞬间，突然领悟。
  过去几十年，为了让机器理解我们，我们不得不将这些鲜活的经验，翻译成一行行代码、一条条指令。
  而今天，那些曾经只能意会的东西，也逐渐有了被机器感知、理解，乃至延续的可能。
  我们好像，终于有机会。
  用人类最古老的表达方式，去驱动人类最先进的生产力了。
  以上，既然看到这里了，如果觉得不错，随手点个赞、评论、转发三连吧，这对我们有特别大的帮助~
  谢谢你看我的文章，我们，下次再见。
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 69249, "likes": 509, "bookmarks": 447, "replies": 83}
- **raw_comments**:
  1. @gazhige577（2026-12-16 16:03:05+08:00，点赞 0）：@Khazix0918 多模态真正改变的是给模型交代任务的方式，很多动作和画面靠打字描述半天，不如直接演给它看、拍给它看。 我每天用 Antigravity 和 Claude Code 派活，也常卡在用文字说不清自己想要什么这一步。 能直接用视频和画面把需求交代清楚，后面的返工会少很多。
  2. @wang263386（2026-12-16 15:54:19+08:00，点赞 0）：@Khazix0918 五种玩法里，给比赛配解说、把合奏拆成声部，比较适合普通人马上试。看球时知道这一球精彩，却说不清为什么，把一段比赛交给它讲步伐和击球点，比空说“分析这个视频”具体。在空气里弹一段，再让它配上钢琴，也比用文字描述动作直观。
  3. @AnDnCn0821（2026-12-16 14:01:26+08:00，点赞 0）：@Khazix0918 我用6.3给suno分轨，或者扒带，真是一坨，扒出来的用音源演奏就是垃圾，可能我不会用，也可能我弄的歌太乱套了。但是目前我想用6.3把suno的伴奏做成能过q音之类平台认真的工程完全没戏

### [19] Levi 卧云整理 14 种 AI 视频形式与工具：先答 3 个问题缩小选择，附实测判断和 30 多篇教程
- **post_url**: https://x.com/Leviwoyun/status/2132784872095703511
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-15 18:28:33+08:00
- **title**: 小白向｜14 种 AI 视频形式与工具一篇讲清（附 0-1 实操）
- **author**: Levi 卧云（@Leviwoyun）
- **content**: |
  入门 AI 视频赛道，怎么选 AI工具？看哪些教程？实测结果怎么样？
  一篇文章告诉你我的实测经验，与推荐的教程指南 https://x.com/i/article/2132738338046005248

  【长文章全文】
  这两个月我把市面上的 AI 视频玩法几乎测了个遍。从云端大模型、AI 漫剧、代码视频、3D 渲染，到多模态混剪、广告视频和数字人口播，以下是我的实操经验与我收藏的精品教程合集，不夸张，不吹牛，只讲我的实操经历。
  小白很容易出现的一个问题：视频做出来了，但不知道 AI 是怎么实现的，连 AI 视频到底分哪几种形态都没分清。有点搞笑却又很现实的乌龙，经常有小白把视频模型生成的当成 AI 的代码视频。 而且，在选择视频工具的时候，没人结合你手里的真实条件，帮你做减法，问 AI，一上来也不知道该怎么问。
  昨天在 teamily 里跑了一轮视频工具选择实验，让 Agent 拿我 GitHub Stars 里的 gflow-cli 和 video-shotcraft 两个开源视频工具做对比，发了条英文帖，同时也发现了问题所在：

  很多朋友看懂了“不要 20 个工具，只要一个明确选择”，但还想知道两个问题：AI 视频到底有哪些形式？每种形式在 X 上有哪些真能跟着跑通的教程和长文？
  今天干脆把我学习 AI 视频的经验全盘托出。我把全网主流的 14 种 AI 视频形式都讲一遍，把我自己踩坑后的判断，以及 30 多篇经核验的 X 实测教程和长文，全部挂在对应位置。
  看完之后，以后不管想尝试哪一种视频风格，都能直接按目录对号入座。
  本篇目录： 
  01 先答 3 个问题：30 秒把 14 种形式砍到 1 种

  02 板块一｜视频模型与视觉叙事
  (形式 1–4：镜头片、漫剧、视频复刻、火柴人动画与定格动画） 

  03 板块二｜代码视频与 3D 工程渲染
  (形式 5–7：纯代码宣传片、自动录屏 Demo、3D 建模与渲染） 

  前半部分的总结

  04 板块三｜口播、混剪与实拍后期
  (形式 8–12：数字人、自动混剪、实拍 VFX、改口型多语言翻译、播客切片） 

  05 板块四｜AI 音乐与实时交互
  (形式 13–14：AI 音乐，MV 视频、世界模型实时交互） 

  06 写在最后：给小白的 3 条选工具建议

  01 先答 3 个问题：30 秒把 14 种形式砍到 1 种
  之前我在教小白选视频工具的时候，他们最爱问“A 和 B 哪个更强”，好像一个最强的模型就能解决所有问题。我的判断是：术业有专攻，这个问题大多时候问偏题了。
  就拿我昨天对比的两个开源项目来说。gflow-cli 是 AI 写命令行代码来调用 Google Flow 在云端生视频，video-shotcraft 是把产品截图和文案在本地渲染成可编辑宣传片。
  把它们放一块比谁更强，就像问电饭锅和微波炉谁更好用，没意义。
  决定你该用哪个工具的不应该是模型排行榜，结合实际情况答完下面 3 个问题，再根据答案找对应工具：
  你手里现在有什么素材？
  是只有几句想法和几张图，有真人实拍/长直播素材，还是已经有完整的产品截图和卖点文案？
  你最终要什么成品？
  是要有镜头感和故事性的动态画面，是要文字清晰、随时能改字的产品演示，还是要稳定日更的口播与切片？
  你能承受多大的配置门槛？
  是只想用现成云端订阅，还是愿意配一次本地环境，0 订阅成本和精细控制？
  这里插一个我在昨天实验里遇到的真实问题，也是我的第二个核心判断：这个领域根本没有“既要又要”的完美单品。
  当你同时加上三个普通人最常见的限制 —— 手里只有商品三视图、已经买了 Google Flow 订阅、而且电脑不想跑本地渲染 —— 适合的工具就不一样了
  video-shotcraft 文档明确要求本地渲染，在这里直接被卡死。gflow-cli 能顺手吃掉手头的 Flow 订阅，但它做不出同结构的可编辑宣传片。
  认清每种形态的硬边界，能节省试错的时间。下面按 4 大板块、14 种 AI 视频形式，把我的实操判断和 X 上的教程长文一次说清楚。
  ───
  02 板块一｜视频模型与视觉叙事（形式 1–4）
  主流的视频模型 —— Seedance 即梦、 Kling可灵、HappyWan、MAGI 等都属于这种。但小白必须认清边界：只要画面带大段中文或精细产品 UI，视频模型都很容易糊字乱码，AI 味的 bug 一下就出来了。
  相对应的，这类 AI 视频需要拥有一定的提示词功底，不然抽卡次数会非常多，非常烧钱！我不推荐新手一上来就玩这种形式，稍有差错，就要重新抽
  形式 1｜文生 / 图生镜头片（影视空镜、商品展示、概念短片） 
  我的判断：上手最快，适合手里只有几张图、不想配本地环境的新手。但是云端常排队，遇到真人脸或版权画面容易被安全拦截。

  以下三篇 Google flow 教程是我最推荐新手优先尝试的，虽然出片质量相比主流视频模型稍微差一点，但胜在成本低，积分量大管饱，用来训练分镜与提示词很推荐。我推荐所有小白开 Google 会员，谷歌家要啥有啥，代码、视频、音乐、生图全都有。

  工具栈：Google Flow（Veo） / HappyWan / 即梦（Seedance） / 可灵（Kling） / Nano Banana 3（定角色与道具设定图） + Antigravity / gflow-cli（自动化调度）
  想从 0-1 跑一遍，把这段提示词和对应的帖子发给 AI ：

  Google Flow 从零上手教程，从空项目做到带对白短片。注意：需要谷歌订阅

  Gemini 4 + Antigravity 全自动出片
  接上 Gemini 赠金、Flow 和即梦跑通全流程。注意：Flow 遇真人脸会静默取消，用深度灰模绕过审核。

  Gemini 4 Neon + Google flow 商业广告大片

  我的实测：



  Nano Banana 3 + HappyWan 工作流
  先拆角色与道具白底设定图再进 Reference Mode。脚本分镜图必须绑定每张图对应角色和武器。

  进阶玩法，熟练了人物设定图、场景分镜图后，可以开始与 AI 聊想法，让 AI 替你写提示词与视频脚本。不过这里也要注意，AI 是喜欢偷懒的，提示词也需要人过目一遍。尽量不要一上来去做很宏大的场景，很夸张的镜头，一步一步来，先从简单的开始，跑通第一个十秒视频。
  我的实测：


  开源命令行补充｜gflow-cli（有 Flow 订阅不想手点网页可用）：
  https://github.com/ffroliva/gflow-cli
  形式 2｜AI 短剧 / 动态漫画 / 二次元连续短剧
  我的判断：故事连贯性最强，但最大问题是主角跨镜头变脸和道具穿帮。不要直接拿文字硬抽视频，那是许愿，一定要先锁死角色设定图和逐镜分镜图，例如跟角色绑定的武器或道具，也要锁死设定图。

  工具栈：Claude Code / Codex（编剧与分镜 Skill） + Nano Banana 3 / Midjourney（锁死角色与道具设定图） + 即梦（Seedance） / 可灵 / MiniMax H3（图生视频） + 剪映（后期合成）
  想从 0-1 跑一遍，把这段提示词和对应的帖子发给 AI ：

  AI 短剧五步出剧工作流 从AI 编剧、分镜，到锁主角画风、写镜头运动提示词进即梦、可灵、H3 出视频，再到 AI 剪辑出成片，人定故事，挑镜头与拍板


  两位老师的所有长文我都推荐小白去读一读，工作流 skill 全开源，如果说从零学 AI 短剧，看他们的系列长文就行，无需多言
  我的实测：

  形式 3｜风格迁移 / 动作复刻视频（V2V）
  我的判断：纯新手最省事的开端，就是复刻，也是我练习最多的视频形式。不想从零写长分镜，直接找一条成熟运镜或动作参考片做结构复刻，节奏最不容易崩，注意原片授权和主体替换即可，仅供学习，不要拿来商用！  如果尝试人像短视频， Meta 家的 muse 不管复刻还是原创效果都很不错，而且送的积分根本花不完，几乎零成本，就是提示词要求比较高。参考 eric 的教程，通过喂大量视频样本给 Muse 复刻，你的 Muse 会越来越强。

  工具栈：Meta Muse（主力免费高还原复刻） / 可灵动作控制 / Grok（轻量快速复刻） + 大模型反推参考视频提示词
  想从 0-1 跑一遍，把这个帖子发给 muse，总结提示词，再准备一两个视频复刻看看效果
  用 Muse 1:1 复刻爆款视频，模板与提示词

  我的实测｜把参考视频丢给 Muse 一键复刻

  形式 4｜AI 手绘白板 / 火柴人 / 粘土定格科普片 
  我的判断：非常容易被忽略的流量金矿，Youtube 经典风格。它不拼写实大片感，拼的是极简强记忆画风和信息密度，画面简洁，观众接受程度高。做定格风记得在每条提示词里锁死画风关键词

  工具栈：火柴人：stickman-video-director（开源 Skill）+ 主流大模型；定格动画：Codex + lemo-animi（开源定格 Skill）
  想从 0-1 跑一遍，只需要安装她的 skill，然后与 AI 讨论你想做的风格即可
  skill👉https://github.com/doorlessai/stickman-video-director
  开源火柴人视频全自动工作流，主流 AI 都能做。附找爆款对标教程，火柴人风格视频就看这一篇

  我的实测 ：

  开源 codex 定格动画短片 skill，主打治愈风，定格动画就看 lemo 老师


  我的实测：



  03 板块二｜代码视频与 3D 工程渲染（形式 5–7）
  代码视频就不是抽卡了，精准可控好调整，让 AI 写代码、控浏览器或控 3D 引擎精准算出画面。这是我最推荐给软件开发者、产品创作者和数据内容博主的路线。
  形式 5｜纯代码视频 / 产品宣传片（Motion Graphics） 
  我的判断：0 视频积分、不排队、文字 100% 不乱码，改一句文案几分钟就能重渲 1080p 60 帧。唯一门槛是第一次要配本地环境或装好 Skill。

  工具栈：Claude Code / Codex / Antigravity + video-shotcraft / Lemo-Opuscar / codefilm-studio（32 套大厂风格开源 Skill） / Remotion / HyperFrames

  从 0-1 只需要安装 skill 然后挑一种风格，跟 AI 讲你要做什么即可

  开源工具 video-shotcraft 原作者实操教程
  开源仓库： https://github.com/Vincentwei1021/video-shotcraft

  开源代码视频界之神，覆盖风格最广，你想要的风格基本都能找到，以前只有 opus 能做的效果，现在 gpt、gemini、DeepSeek、Minimax 等国产AI 也能做

  我开源的代码视频宣传片 skill，装进 Claude Code / Codex / Antigravity，32 种风格，偏科技和产品发布风，不适合写实真人剧情。

  形式 6｜AI 录屏缩放演示片 / 软件教程 Demo 
  我的判断：X 上发工具实测时收藏率最高的形态，观众一眼就能看懂操作路径。除了手动用 Screen Studio 类桌面录屏外，现在还能直接让 Agent 驱动浏览器自动点完整个产品流程并剪成演示片。 

  工具栈：手动极简版：Screen Studio；全自动 Agent 版：Claude Code / Codex + skill-video-studio（Playwright 自动操作录屏 + HyperFrames 包装 + FFmpeg 导出）

  开源工具： https://github.com/aaitor/skill-video-studio
  从 0-1：把开源仓库和下面提示词发给 Claude Code / Codex：

  形式 7｜AI 驱动的 3D 引擎与实时渲染片 
  我的判断：物理光影、空间视角和机械结构完全可控，辨识度极高。自己电脑没有好显卡，也可以借云端 Colab 跑 Blender 或用多模态模型写本地渲染脚本。简单来说，就是让 AI 操控云端显卡建模+渲染，后台挂着就行，不过现在的 colab 需要注意，他有可能会在你用的时候拔卡，直接中断任务进程。所以，真正跑任务我更建议本地显卡，或者云端租个显卡，也不贵，4090一个小时一两块，这里就不推荐具体哪一家服务商了，让 AI 给你们推荐。

  工具栈：Antigravity / Codex / GPT-6.3 Astra + Blender（本地显卡 / Google Colab / 租 4090 云卡） / Three.js / C++ + Mac Metal（进阶高速渲染）
  从 0-1 这么做：有谷歌订阅，能用 colab，或者有较高配置的本地显卡，租显卡也可以，让 AI 引导你接上云端 colab/显卡，剩下的就是让 Agent 建模，建议先出几张分镜预览图锁定细节，满意再渲全片，不要一上来就渲全片，这样大概率是抽卡
  Google Colab 的八种用法，开了谷歌会员的强力推荐，有G4，A100 等高端显卡，还有 L4，G4 保底，不用白不用

  我的实测：让 Agent 调用 Colab × Blender ，建议是几个分镜出预览图后，确认细节满意了再开始渲染：




  GPT-6.3 Astra 持续模式 3D 渲染实测（实测 11 条，C++ 建模加 Mac Metal 渲染的提示词与耗时拆解，适合进阶参考）：



  前半部分总结几条经验

  照着做基本能避开 90% 建模的“廉价 AI 塑料感”：
  不要去当AI 间的“传话筒”，让 AI 自己渲图、自己看、自己改
  不要让 AI 盲写完代码直接出成片。开持续模式，让它先渲几张关键静帧，自己看图挑刺，再叫几个“审片Agent”分别从建筑结构、材质、光影、真实感挑毛病，没洗掉“电子游戏感”就不准停。改满意了，最后再跑整段视频，省时又省算力。
   1、根治AI 建模作弊偷懒，写需求时一定要写死：
  建真三维空间，能多角度拍，别搞只能看一个角度的假透视；
  先查真实资料或设定图再动工，别凭空瞎捏；
  细节要用真几何建出来（瓦片、窗框、榫卯、起伏地形），别拿贴图糊个方盒子应付，远景也要和近景一个精细度，不然镜头一拉远就露馅；
  夜景高楼别让它画“蓝黄方块亮灯”的假窗户，改成深色玻璃幕墙 + 大部分熄灯 + 细暖白楼层灯带，质感立马像实拍。
  2、扬长避短：少做人物，除非用 tripo，多堆“生活痕迹”
  AI 写代码建建筑、机械、器物很强，建人物特写很容易穿帮。想让画面有真实感，直接告诉它：画面里可以没人，但要留“刚有人活动过的痕迹”（比如半开的门、摆好的货、被风吹动的布、案板上的面粉印、微微晃动的船）
  3、要照着参考视频做复刻，先拆“三件事”再写代码
  复刻视频别只丢给 AI 一句话“帮我做个一样的”，AI 只会凭印象画个低配版。一定要让它先按时间抽帧看完，对应三件事：镜头怎么动、画面哪里快哪里慢、物体聚散有多大弹性。做完后挑 6～8 个时间点，把原片和自己做的左右拼图对比，哪一格不像就只改哪一格，不只靠“加滤镜、加发光”糊弄了事

  04 板块三｜口播、混剪与实拍后期（形式 8–12）
  如果你的目标不是炫技大片，而是稳定日更、信息交付、跨境分发或提升实拍成片质感，选这 5 种
  形式 8｜AI 数字人口播 / 虚拟主播 
  我的判断：不出镜日更的首选，不管是竖屏还是横屏都推荐，也是较为稳定的视频形式，以后的成本只会越来越低

  工具栈：零成本进阶：GPT-6.3 / Antigravity + Google Flow + Colab + 开源声音克隆；手机懒人版：Renoise Agent / HeyGen / MiniMax H3 + 剪映加字幕
  从 0 到 1 基本都是先锁人物定妆照，作为底图，然后写口播脚本文案，利用开源声音克隆模型+视频模型生成视频，后期拉入剪辑软件导入字幕

  Google Pro 会员零成本数字人攻略，不用额外买一堆数字人订阅，适合已有 Google 会员的新手起步。

  这里附上 leo 帅哥的实测 

  数字人本地生活 / 探店风格 

  数字人口播，AI带货视频，我的实测，虽然是广子，但是教程通用的 

  形式 9｜多模态大模型自动混剪 / 科普解说 
  我的判断：能看视频、听音乐的多模态模型成熟后，粗剪和卡点门槛正在大幅下降，现在 GPT Astra6.3 的音视频能力也大幅提升，主流剪辑现在基本都是 codex / Claude code/ Antigravity，前提是你要给清风格参考和节奏要求，复杂的拉片，AE 效果等还差点意思，适合AI 初稿+人工

  工具栈：Antigravity + Gemini 4 / Codex（GPT-6.3 Astra） / Claude Code + Editroom（免费 AI 友好剪辑台） / Story Studio Skill + 剪映草稿
  从 0-1 只需要把这段提示词和对应的帖子发给 Agent：

  Antigravity + Gemini 4 自动化剪辑 0–1 年度级必存教程，拆透 Editroom 自动剪辑、Vibe Motion 动效与口播三种剪法。

  Editroom 这个免费剪辑软件真的非常推荐，能够 computer use 的 Agent 操控这个 Editroom 很丝滑
  我的实测｜GPT-6.3 Astra 自动剪辑卡点舞蹈 MV，Astra 6.3 约 5 分钟、2% Pro 额度，根据人物舞蹈视频直出

  Story Studio Skill 一站式科普口播工作流
  打通选题到剪映草稿；建议先验过文案和分镜后再去配音和剪辑。

  配套底座，这么多与 Gemini 和 Antigravity 有关的工具，这里给一篇我之前做的 Antigravity 教程合集

  形式 10｜AI 实拍增强 / 视频局部重绘与 VFX 特效 
  我的判断：进阶用法，商业团队和专业博主落地最多的一种形态。真人实拍保底真实感，只让 AI 做超分补帧、换背景、换装或局部替换。

  工具栈：Google Colab（L4 / A100） + Real-ESRGAN（超分） + GFPGAN（修脸） + 60fps 补帧 + MiniMax H3（关键帧换主角补动作） / Topaz（商用超分）
  从 0-1 只需要把这个提示词和对应帖子发给 Agent：

  还是叶哥这篇，借 Colab L4 显卡跑 Real-ESRGAN 超分 + GFPGAN 修脸 + 60fps 补帧，以及抽关键帧局部换主角再用 H3 补动作。

  形式 11｜AI 多语种配音 + 改口型翻译视频 
  我的判断：做跨境矩阵、把一条好内容发成多语种的最快杠杆。现在的视频模型已经足够强，只要与 Agent 沟通好就能实现。

  工具栈：商用成品：HeyGen / ElevenLabs Dubbing / Renoise；开源自搭：WhisperX（时间轴） + pyvideotrans / Voice-Pro + MuseTalk / Wav2Lip
  从 0-1 其实跟上面数字人差不多，在视频平台上做的话方便很多
  虽然是广子，但教程通用

  形式 12｜AI 播客转视频 & 长视频自动切片 
  我的判断：零拍摄成本的二次分发神器，最适合把 1 小时直播、访谈或播客自动切成多条带大字幕的高能竖屏切片。不过，NotebookLM 双人播客转视频在 X 上目前缺逐步实操长文，大多只是体验帖，较为成熟的是开源自动切片工具。

  工具栈：Claude Code / Codex + Whisper（语音转写） + FFmpeg / Remotion（9:16 竖屏重构与动态字幕） / OpusClip（现成在线省事版）
   从 0 到 1 只需把提示词和帖子发给 AI：

  20 个开源仓库 + 编码 Agent 搭建长视频自动竖屏切片流，打通采集、转写、高能时刻识别、9:16 重构图、同步字幕和导出


  05 板块四｜AI 音乐与实时交互（形式 13–14）
  最后这两种，一个是音乐反过来驱动画面的 MV 玩法，一个是 2026 年在 X 科技圈最火的交互前沿。
  形式 13｜AI 音乐 MV / 音画律动歌词视频 
  我的判断：建议小白做 MV先用“静帧缓推 + 歌词字幕”跑通整首歌，再只把最抓人的副歌段落换成动态视频。 AI音乐效果最好的目前还是需要付费的Suno，不过目前大模型例如 GPT，gemini，合成音乐的能力也在飞速增长，目前我的感受是够用，但达不到好听的阶段，根据需求自己选择。

  工具栈：作曲配乐：Suno（效果最好，商用需付费） / 开源免费音乐 Skill / GPT & Gemini 音频能力；画面与成片：生图模型静帧缓推 + 视频模型跑副歌 + 剪映压字幕
  从 0-1 只需把提示词和帖子发给 AI

  写词、作曲、封面到 2 分 43 秒完整 MV，改歌词必须重出音频、切忌让生图模型直接画中文字、人物防变脸多用侧脸或手部特写。

  免费配乐skill，直接解决全路线背景音乐烦恼，亲测效果嘎嘎好用

  我的实测

  形式 14｜世界模型 / 实时交互可玩视频 
  我的判断：2026 年在 X 上极易出圈的前沿形态，卖点是“画面能按键盘实时交互”，走进画面，下面这篇实测比较客观，没有官方演示的那么夸张

  工具栈：Google Genie 4 / World Labs Marble / Odyssey（目前以尝鲜体验与实机录屏为主，暂未进入稳定商用工作流）
  从 0-1 怎么体验：目前还不适合当稳定商用工具，建议抱着尝鲜心态直接去官方入口（如 Google Genie 4），照着下面这篇实测里的 18 组场景提示词挑 1–2 个跑一遍，感受一下就行


  06 写在最后：给小白的 3 条选工具建议
  先考虑清楚视频风格，建议只要画面带大段中文或清晰产品界面，直接走形式 5 和形式 6（纯代码与自动录屏）最不烧心。
  选工具前考虑好自己的配置。硬件类什么配置、已经买了什么会员，愿意再开什么会员工具
  现在几乎没有“全能神器”，唯一一个我觉得接近全能的是 Google 订阅。主流好用的创作流几乎都是轻组合：云端生图/视频模型出人物或分镜头，用代码视频做清晰片头，用开源 Skill 写背景音乐和音效

  感谢以上提到的，没有提到的博主，感谢你们在开源上的贡献

  感谢你的观看
  我是 Levi 卧云
  从 0-1 的践行者
  持续分享更多 AI 实操内容
- **tools_or_tags**: 
- **external_url**: https://github.com/ffroliva/gflow-cli
- **metrics_ref**: {"views": 31496, "likes": 193, "bookmarks": 319, "replies": 68}
- **raw_comments**:
  1. @tsai_stone（2026-12-16 12:52:58+08:00，点赞 0）：@Leviwoyun 补一个交付视角：选工具除了效果，还要看可维护性。Remotion 模板参数化之后，客户改标题改数字不用重剪，批量出片时这个优势最大。你这 14 类里，实际交付最稳、返工最少的是哪类？
  2. @GaryZhang124（2026-12-16 09:53:25+08:00，点赞 0）：@Leviwoyun 刚上架了个 iPhone 同步 Mac 的客户端，正琢磨做条不出镜的产品演示片。形式 6 的自动录屏靠 Playwright 控浏览器，原生应用没法直接点，这种一般还是手动录好操作片段，再嵌进形式 5 的纯代码片子里包装吧？
  3. @jeffli2002（2026-12-16 11:24:23+08:00，点赞 0）：@Leviwoyun 牛啊，Levi 这篇把 14 种 AI 视频形式一次讲清，还先问你三个问题：手里有什么素材、要什么成品、能扛多大配置门槛。小白最容易一上来就问哪个模型最强，其实先看自己手里有啥更靠谱。做产品演示和口播的小团队，照着目录对号入座就行。
  4. @zayu55555（2026-12-16 15:18:54+08:00，点赞 0）：@Leviwoyun 如果只给新手一个周末，你会让他从哪种视频开始做？

### [20] Toolglade 把 12 个 Claude Code 相关 GitHub 仓库逐个跑在同一个有问题的应用上，记录提示词、实际效果、数字和坑
- **post_url**: https://x.com/Toolglade/status/2133293551869915504
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-17 04:09:52+08:00
- **title**: 12 GitHub Repos That Make Claude Code Better (I ran them on one ugly app)
- **author**: Toolglade（@Toolglade）
- **content**: |
  12 GitHub repos that make Claude Code better.

  I gave each one the same broken app and kept the logs: the prompt, what it really did, the numbers and the catch 👇

  Bookmark it for your next project 🔖 https://x.com/i/article/2133288697613438976

  【长文章全文】
  One deliberately broken habit app, one repo at a time: the prompt, what it really did, the numbers and the catch. 10 ran, 2 were blocked on my PC, and I say which.
  Lists of "must-have Claude Code repos" are everywhere. I wanted to see what they actually do.
  So I built a small habit-tracker app that was bad on purpose: an off-by-one streak bug, a slow click, an ugly page, a server that leaked files. Then I gave it to Claude Code with one repo at a time, in a separate test profile, and kept every log. Each fix is a real git commit in a public repo you can open.





  The receipts
  6 bugs in 39 s: Playwright MCP clicked through the app like a user and found them
  12.98 ms → 0.76 ms: the slow click, measured and fixed with Chrome DevTools MCP
  8 → 0: design problems Impeccable's own checker found, before and after its redesign
  200 → 403: the server handed out files from outside the project; a wshobson/agents review found it, I confirmed it, a fix closed it
  1 fresh session: claude-mem remembered a design rule from the day before, file and line, without opening a file
  19 s: Claude Code Action fixing the bug its own PR review had found, on GitHub
  2 of 12 blocked: Serena and Spec Kit wouldn't start on my PC (Windows Application Control). I didn't work around it.
  If you only read this far
  Give the agent eyes first. A browser (Playwright, DevTools) turns "looks fine to me" into real bugs and real milliseconds.
  Tests before fixes. Superpowers made Claude write failing tests first; that's why the fixes stuck.
  Two reviewers beat one. The security hole was found by a second, specialised reviewer, not by the agent that wrote the code.
  Docs and memory stop guessing. Without Context7, Claude answered a niche question "from memory". With it, it quoted the docs.
  Check what installers change. One installer added itself to my Windows PATH, another adds hooks to every session. Read the install line before you run it.
  The 12 (in the order I ran them)
  1. Playwright MCP: give Claude a real browser
  github.com/microsoft/playwright-mcp · 41k stars · Apache-2.0
  Microsoft's MCP server: Claude opens pages, clicks, types and takes screenshots.
  Install:
  claude mcp add playwright npx @playwright/mcp@latest
  The prompt I used:
  Open http://localhost:5173 with the Playwright browser and test this habit tracker like a real user: read the page, add a habit with an empty name, click a 'done' button, check whether the streak numbers make sense (today is 2026-12-14). Then list every bug you found, most serious first. Do not edit any files.

  Result, 39 s: six real bugs. Every streak one day too high, a never-done habit showing 1, empty names accepted, "done" adding duplicates with no undo, a habit name that could inject HTML into the page, and a slow nested loop in the stats.
  Catch: it found bugs, it didn't fix them (I told it not to). Runs a real browser, so give it only the sites you'd let it click.
  2. Superpowers: make Claude work test-first
  github.com/obra/superpowers · 338k stars · MIT
  A set of skills that change how Claude works: plan, write failing tests, then fix, then verify.
  Install (in Claude Code):
  /plugin marketplace add obra/superpowers-marketplace
  /plugin install superpowers@superpowers-marketplace
  The prompt I used:
  Use your superpowers skills. A browser test of this habit app found: (1) every streak is one too high, and a never-done habit shows 1 instead of 0; (2) an empty habit name is accepted. Fix both with test-driven development: write failing tests first, watch them fail with npm test, then fix, then show npm test passing.

  Result, 38 s: it first noticed npm test itself was broken on Node 24 and fixed that. Then the new tests failed (1 ≠ 0, 4 ≠ 3), it fixed the off-by-one and the empty names, and 5 of 5 tests passed.
  Catch: it's a way of working, so simple jobs take a few more steps. Worth it on anything you'll keep.
  3. Serena: code search that understands symbols
  github.com/oraios/serena · 32.2k stars · GPL-3.0 (one part MIT)
  Gives Claude IDE-style tools: find a function, its references, edit by symbol instead of by text.
  Install (from its README; it says not to use marketplace versions):
  uv tool install -p 3.13 serena-agent

  Result: didn't run on my PC. Windows Application Control blocked serena.exe. That's a security policy on my machine, not a Serena bug, and I didn't work around it.
  Catch: most useful on big codebases, less on a 5-file app like this one. Check your PC allows new executables before you plan around it.
  4. Chrome DevTools MCP: real performance numbers
  github.com/ChromeDevTools/chrome-devtools-mcp · 63.7k stars · BSD-3-Clause
  The Chrome team's MCP: traces, network, console and Core Web Vitals, straight to the agent.
  Install:
  claude mcp add chrome-devtools npx chrome-devtools-mcp@latest
  The prompt I used:
  Use the Chrome DevTools MCP tools. Open http://localhost:5173, record a performance trace while clicking one 'done' button, and find what makes the click slow. Report the real numbers from the trace. Then fix the cause with the smallest change, keep npm test passing, and re-run the same trace to show the new numbers.

  Result, 132 s: the click handler went from 12.98 ms to 0.76 ms. The cause was a nested loop doing about 1.44 million comparisons on every click (26.7 ms per call); it swapped it for a single count.
  Catch: honest note from the trace itself: the click was already "good" by Google's measure (22 ms; 200 ms is the limit). It matters at scale, not on 5 habits.
  5. Impeccable: design taste for your agent
  github.com/pbakaus/impeccable · 127k stars · Apache-2.0
  Design skills plus a checker that flags common UI problems (tiny text, low contrast, gray on color).
  Install:
  npx impeccable install
  npx impeccable detect http://localhost:5173
  The prompt I used:
  Use the impeccable skill. This habit tracker looks terrible: Impeccable's detector found 8 anti-patterns. Redesign it into a calm, polished, modern habit app: good type, spacing, a clear 'done today' state, streaks that read at a glance. Keep every behaviour and keep npm test passing; plain HTML/CSS/JS, no external fonts. When done, run npx impeccable detect and report the count.

  Result, 253 s: 8 problems before, 0 after. A clean single column, round check buttons, the last 7 days as dots, dark mode, and habit names inserted as plain text, which also closed the HTML-injection bug from step 1. Tests still 5 of 5.
  Catch: it used browser tools I hadn't explicitly allowed for that run (they were installed in the project). Its taste is calm and minimal; say so if you want bold.
  6. Context7: current docs instead of memory
  github.com/upstash/context7 · 66.4k stars · MIT
  Pulls the current documentation for a library into the conversation when you add "use context7".
  Install:
  npx ctx7 setup
  What I asked, with and without it:
  In HeyGen's HyperFrames, how do I register a GSAP timeline so the renderer can seek it, and which attributes must a timed element have?

  Result: without Context7, Claude answered and then wrote "This is from memory… check the docs". It also made an optional attribute sound required. With Context7: 3 turns, it looked up the HyperFrames docs, got the details right and said where they came from. On a famous question (Next.js 16's new proxy.ts) both answers were right: it shines on newer, smaller libraries.
  Catch: an extra 10–15 s per answer. A free API key (context7.com) gets you higher rate limits.
  7. gstack: a review and safety layer
  github.com/garrytan/gstack · 144k stars · MIT
  Review, QA and shipping skills, plus a guard that checks every shell command before it runs.
  Install:
  git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
  cd ~/.claude/skills/gstack && ./setup
  What I ran: I fed the guard six real commands, exactly as Claude Code would, without running any of them.

  Result: npm test → allowed. rm -rf src → asks first. git reset --hard → asks first. git clean -fdx → asks first. rm -rf node_modules → allowed (it knows that's safe to rebuild). git push -f origin main → blocked outright.
  Catch: setup adds hooks to every Claude Code session by default, and needs Bun. In headless runs its "ask" becomes a warning; only blocks still stop the agent.
  8. claude-mem: memory across sessions
  github.com/thedotmack/claude-mem · 123k stars · Apache-2.0
  Records what Claude does, compresses it with a small model, and feeds the useful parts into your next session.
  Install (in Claude Code):
  /plugin marketplace add thedotmack/claude-mem
  /plugin install claude-mem
  What I ran: session 1 reviewed the date code under one rule ("store local YYYY-MM-DD dates, never UTC, because streaks broke at midnight in India"). Then a brand-new session, not allowed to read files:
  I want to add a 'yesterday' button. Is there any rule from earlier work about how dates must be handled, and does the current code follow it?

  Result, 16 s: it stated the rule, the reason (India, midnight) and that streak.js and app.js break it, with the exact functions. And it said it was going from its notes, not a fresh read.
  Catch: the most setup of the twelve. A local web page to finish setup, a background worker, telemetry to turn off (npx claude-mem telemetry disable), and its installer added itself to my Windows PATH.
  9. Anthropic Skills: documents from your agent
  github.com/anthropics/skills · 208k stars · Apache-2.0 (per skill)
  Anthropic's own skills, including the PDF, Word, Excel and PowerPoint ones Claude uses on claude.ai.
  Install (in Claude Code):
  /plugin marketplace add anthropics/skills
  /plugin install document-skills@anthropic-agent-skills
  The prompt I used:
  Use the pdf skill. Using the seeded habit data in src/app.js and the streak logic in src/streak.js, make a clean one-page PDF weekly report: one row per habit with its streak and how many of the last 7 days were done, and a small bar chart.

  Result, 132 s: a one-page PDF with a table, day dots and a bar chart, numbers from the app's real streak function. It checked its own page count and rendered a preview to look at.
  Catch: it installed four Python packages on my machine to do it. Run it in a project environment if you care.
  10. wshobson/agents: a team of specialist reviewers
  github.com/wshobson/agents · 43.6k stars · MIT
  94 plugins of subagents: security auditor, code reviewer, architect and many more.
  Install (in Claude Code):
  /plugin marketplace add wshobson/agents
  /plugin install comprehensive-review@claude-code-workflows
  The prompt I used:
  Use the security-auditor and code-reviewer subagents from the comprehensive-review plugin, in parallel, to review this habit app. Give me a merged list of the top findings with severity and file:line.

  Result, 99 s: 8 findings, the top one critical: the little web server would hand out any file on the PC through /../. I checked it myself: a file from outside the project came back (200), so did /.git/config. A follow-up run fixed it test-first; the same requests now get 403 and 404, and 11 of 11 tests pass.
  Catch: three agents read the same code, so it's slower and uses more of your plan than one pass (99 s here). Use it before you ship, not on every change.
  11. Spec Kit: write the spec, then the code
  github.com/github/spec-kit · 156k stars · MIT
  GitHub's toolkit for spec-driven development: constitution, spec, plan, tasks, then code.
  Install:
  uv tool install specify-cli
  specify init my-project
  (The README's example adds --integration copilot; pick the agent you use.)

  Result: didn't run on my PC. It downloaded fine, then Windows Application Control blocked specify.exe, the same policy that blocked Serena. I didn't work around it.
  Catch: made for bigger features, where a written spec saves rework. On a tiny fix it's more ceremony than help.
  12. Claude Code Action: Claude on your pull requests
  github.com/anthropics/claude-code-action · 10.3k stars · MIT
  Runs Claude Code in GitHub Actions: it reviews PRs and answers @claude in comments, and can push fixes.
  Install (in Claude Code, in your repo):
  /install-github-app
  What I ran: Claude Code (locally) added "save habits across reloads" and opened a PR. The Action reviewed it on its own. Then I commented:
  @claude please fix the loadHabits validation you found, and add a test for it.

  Result: the review took 21 s and found a real crash: saving bad data (like [null]) broke the page on every reload. I reproduced it. After the comment, it pushed a fix in 19 s; locally 18 of 18 tests pass. It also flagged, honestly, that one of my server tests only passes on Windows.
  Catch: you install a GitHub app and store a token as a repo secret. Every run uses your plan or API credits.

  Three starter stacks
  Just starting: Playwright MCP + Superpowers + Context7.
  Shipping a product: Chrome DevTools MCP + Impeccable + wshobson/agents + Claude Code Action.
  Long projects: claude-mem + Spec Kit (or Serena, if your PC allows it) + gstack.
  What to check before you install any agent repo
  What it changes. Hooks in every session (gstack), a PATH entry (claude-mem), packages in your Python (the PDF skill). Read the setup notes.
  Telemetry. Turn it off if you don't want it (npx claude-mem telemetry disable).
  Blocked executables. On a work PC, tools that ship their own .exe may be blocked, like Serena and Spec Kit were here.
  A test profile. I ran all of this in a separate Claude Code profile, so my real setup stayed untouched. Worth doing.
  Before you go
  Bookmark this. The prompts and install lines will be here when you set up your next project.
  Repost it if it saves someone an evening.
  Everything here runs through Claude Code. What it can do, its plans and the latest updates: toolglade.com/tool/claude-code
  Which repo would you add to the wall?
  Code blocks: to turn a block into code in the X editor, paste the text, select it, and choose Code from the format menu. All the card images are in READY\article-images\cards\.
  When you click Publish, X asks for a short post. Paste this one:
  12 GitHub repos that make Claude Code better.

  I gave each one the same broken app and kept the logs: the prompt, what it really did, the numbers and the catch 👇

  Bookmark it for your next project 🔖
- **tools_or_tags**: 
- **external_url**: https://github.com/garrytan/gstack
- **metrics_ref**: {"views": 375, "likes": 2, "bookmarks": 0, "replies": 2}
- **raw_comments**:
  1. @jul1anosig（2026-12-17 04:20:11+08:00，点赞 0）：@Toolglade I’d add one habit-tracker case: “Done” raises the streak to 1, then reload drops it to 0. I reproduced that in a tiny local fixture. I build https://t.co/5WPrZA1evY for reviewing the browser replay alongside the assertion. https://t.co/M4uVWL6YIP
  （评论区只取到 2 条回复，另一条是「let's connect」之类的社交寒暄，未收录）

### [21] 阿Chow 核查刷屏的开源配音工具 VoiceStudio：好用但默认模型吐字一般，商用授权和安装也有坑
- **post_url**: https://x.com/aChow_hz/status/2132862496167911835
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-15 23:37:00+08:00
- **title**: VoiceStudio 开源配音工具核查：三个坑提前看清
- **author**: 阿Chow（@aChow_hz）
- **content**: |
  这两天中文圈到处在转一个 GitHub 飙到 12.8 万星的开源配音工具 VoiceStudio，不少人直接吹它是“全免费、支持 646 种语言的配音界天花板”。

  翻完仓库文档、定价条款和几份实测，这东西确实好用，但跟传的“装上就秒杀 ElevenLabs”完全是两码事。

  它本质上不是某一个神秘大模型，而是把一大批开源语音模型打包在一起的本地工作台（Win、macOS、Linux、Android、iOS 和 Docker 全覆盖）：3 秒声音克隆、文字描述捏声线、视频多语种翻配、悬浮听写，甚至把整本 EPUB 转成分章节有声书全塞在一个界面里。

  而且对开发者最香的一点，刷屏帖里压根没提：它原生自带 OpenAI 兼容本地 API、命令行和 MCP，直接就能接进 Claude Code、Codex 或 OpenClaw，让 Agent 自己调本地配音和转写。

  但真准备下载折腾，有三个坑得提前看清：

  第一，646 种语言是靠默认内置的 OmniVoice 模型撑门面，实测默认模型的吐字质量其实很一般，离 ElevenLabs 还有明显差距。想出好声音得在模型管理器里手动换引擎——Mac 切 MLX-Audio 挂 Qwen3-TTS 或 Kokoro，独显主机切 CosyVoice 3 或 VoxCPM2，换完质感立马上来，只是语种就没 600 多种了。

  第二，它不是毫无限制的“全免费”。开源本体走 AGPL-3.0 协议，个人本地跑免费免登录；但如果要给付费客户接活、三台设备局域网调用别台电脑的显卡，或者跑批量视频翻配，官方另卖闭源商业授权（Pro 早鸟 $99 一年，买断 $199）。另外每个可切换的语音模型都有独立协议，拿去商用前务必在 Model Manager 里核对清楚。

  第三，硬件和安装门槛摆在那。纯 CPU 能跑但慢，Apple Silicon 走 Metal/MLX 比较顺，视频翻配依然很吃显存；macOS 上因为没做苹果公证，拖完 DMG 可能会弹“应用已损坏”，得按文档过一道 Gatekeeper。

  横向选其实很干脆：花钱买省心和顶级自然度直接用 ElevenLabs（Creator $22/月）或 Fish Audio（Plus $15/月）；只要纯商用轻量朗读不克隆声音，82M 参数的 Apache-2.0 模型 Kokoro 最干净；想零月费在自己电脑上折腾全套本地配音、顺便接 MCP 给 Agent 装个嘴巴，直接去拉 VoiceStudio 就行：

  https://github.com/debpalash/VoiceStudio
   https://x.com/0xzouzou/status/2132142999178260780/video/1
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132142939702976512/img/xpRrpGTrIksWMTeV.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/debpalash/VoiceStudio
- **metrics_ref**: {"views": 807, "likes": 5, "bookmarks": 4, "replies": 2}
- **raw_comments**:
  1. @FreedomAlei（2026-12-16 14:55:17+08:00，点赞 1）：@aChow_hz 星多不等于免费，先看条款
  2. @Z3Maxm（2026-12-15 23:38:55+08:00，点赞 0）：@aChow_hz 「这两天中文圈到处在转一个 GitHub 」看着很有共鸣，编程这块这个视角不错，感谢分享。

### [22] Ryan Nystrom 问：你们用什么云端编程 Agent？哪个最好？
- **post_url**: https://x.com/ryannystrom/status/2133254459690226010
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-17 01:34:31+08:00
- **title**: 云端编程 Agent 用哪个最好？
- **author**: Ryan Nystrom（@ryannystrom）
- **content**: |
  what are you using for cloud coding agents? whats the best
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 11300, "likes": 24, "bookmarks": 9, "replies": 33}
- **raw_comments**:
  1. @ericciarla（2026-12-17 06:03:47+08:00，点赞 1）：@ryannystrom still haven't found one that beats a mac studio
  2. @mabuaboud（2026-12-17 05:33:33+08:00，点赞 1）：@ryannystrom t3code with VPS / always on machine
  3. @tallneil（2026-12-17 06:08:32+08:00，点赞 0）：@ryannystrom local only
  4. @acompa_（2026-12-17 05:12:57+08:00，点赞 1）：@ryannystrom I feel like any of the main TUI or enterprise token subscriptions works here. Or maybe Pi Durable. But what am I missing? Do you mean autonomous agents, factories, remote-only?

### [23] Orange AI 问：未来是 Skydive 控制 GUI 剪映，还是 Codex 直接用 ffmpeg 剪视频？
- **post_url**: https://x.com/oran_ge/status/2132963015435960711
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-16 06:16:26+08:00
- **title**: Skydive 控制剪映，还是 Codex 用 ffmpeg 剪视频？
- **author**: Orange AI（@oran_ge）
- **content**: |
  未来是 skydive 控制 GUI 剪映还是 codex 直接用 ffmpeg 剪辑视频呢？

  其实想一想就知道答案吧
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 59342, "likes": 173, "bookmarks": 86, "replies": 57}
- **raw_comments**:
  1. @Suchuanyi（2026-12-16 20:31:24+08:00，点赞 0）：能写成命令的部分，交给 ffmpeg 确实更直接。裁剪、拼接、转码，这些本来就不需要界面。 但剪辑里还有一部分是看着画面做的决定：这一刀切在哪里，节奏对不对。这部分 GUI 反而方便，因为人能一眼看到结果，不满意就说一句。 所以不一定是二选一。能描述清楚的交给命令，要看着判断的留给界面，难点在于 agent 知不知道哪些属于后者。
  2. @lihao09158657（2026-12-16 22:53:41+08:00，点赞 0）：@oran_ge 剪映适合边看边改，ffmpeg适合把同一套剪法跑一百遍。以后分工大概就这样，尝味道的留给人，重复劳动交给codex。
  3. @Expiredcan818（2026-12-17 00:07:02+08:00，点赞 0）：@oran_ge 其实还有个更省事的办法，直接让 codex 改剪映的草稿 json 文件。粗剪、上字幕、卡点全让代码一秒跑完，最后真有几处不顺眼的再打开剪映手动微调，剪映国际版的gpt 插件不就是这么干的吗？
  4. @wangleineo（2026-12-16 17:36:39+08:00，点赞 2）：@oran_ge 我早就说Computer Use就是个过渡方案，等一切交给AI，接口都文本化、数字化，GUI都会被抛弃。

### [24] 宝玉喊话：求求你们把 Gemini app for Mac 和 Antigravity App 合并了吧
- **post_url**: https://x.com/dotey/status/2133250100482789877
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-17 01:17:12+08:00
- **title**: Gemini app for Mac 和 Antigravity App 该不该合并？
- **author**: 宝玉（@dotey）
- **content**: |
  求求你们把 Gemini app for Mac 和 Antigravity App 合并了吧！ https://twitter.com/GeminiApp/status/2133238511910396355

  【引用帖 @GeminiApp https://x.com/GeminiApp/status/2133238511910396355】
  The Gemini app for Mac just got 3 new updates 🧵

  1) Computer use is now free of charge. Hand off clicking, typing, and form-filling across your files, apps, and the web, like prepping resale listings from a folder of photos. It runs in the background, so your screen stays free.
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 21237, "likes": 146, "bookmarks": 15, "replies": 47}
- **raw_comments**:
  1. @zfdang（2026-12-17 06:42:21+08:00，点赞 2）：@dotey 千万别！他们是单独的quota！
  2. @AlphaHunterW3（2026-12-17 03:36:56+08:00，点赞 0）：@dotey 太同意了，Mac上现在要开两个App，账号和上下文还不互通；如果把Antigravity的编程能力塞进Gemini，一个入口管聊天、文件和代码，切换成本至少少一半。
  3. @Voightxyz（2026-12-17 02:02:23+08:00，点赞 1）：@dotey 确实，俩app来回切太烦了，功能还互相重复
  4. @Ming8447（2026-12-17 06:56:51+08:00，点赞 0）：@dotey mac版的任务模式挺好用的，可以直接挂载本地的文件夹修改代码，mac上跑一个监控脚本，改为直接mac编译，基本可以替代antigravity

### [25] Aapakari 一晚问了 28 位开发者只能留一个编程订阅会留哪个，16 人选 Claude，他自己会留 Gemini
- **post_url**: https://x.com/aapakari/status/2133193281127223307
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-16 21:31:25+08:00
- **title**: I asked 28 builders in one night which AI coding plan they'd keep. 16 said Claude. I'd keep Gemini.
- **author**: Aapakari（@aapakari）
- **content**: |
  Claude Code is my daily driver. I'd still keep Gemini.

  16 of 28 builders picked Claude last night. Gemini even loses the credit math.

  If you could keep only one coding plan tonight, which one stays? https://x.com/i/article/2133174455706820608

  【长文章全文】
  Claude beat Gemini 16 to 1.
  Last night I asked which coding subscription you’d keep if you could only keep one. 28 builders answered, and most of them said Claude.
  Claude Code is my daily driver too. I’d still keep Gemini.
  Claude won by a mile
  Codex came second. Gemini, Cursor, Grok, open weights and “none” each got a single vote.
  One refused to choose. One said Codex, if it came with more Astra usage.
  Three replies stuck with me:
  “Claude Code. It’s the one I open before anything else in the morning.”
  “claude. i only get a few hours after the kids go down and i don’t have time to babysit an agent lol”
  “Gemini for sure rn. Neon is too OP.”
  That last one was the only Gemini vote. I’m with them.
  Why I’d keep Gemini anyway
  Personality and willingness. Those are the two words I’d use for Gemini right now.
  On Sunday a Gemini 4 Neon run in one of my test scripts stopped short of passing all the hidden checks. The script typed one word, “continue”, and on the next turn it passed every one.
  Credits and compute to tinker with. Google AI Ultra gives back up to about half the plan price as Gemini API credits, and each month’s credits stay good for a year. So they pile up.
  You also get monthly Colab compute units for side projects. On the top tier, that’s roughly 100 hours on an H100 a month, at the rates users have measured.
  Google doesn’t publish those rates, and users say they’ve gone up lately. Bought on their own, the units would cost about as much as the plan.
  I couldn’t find anything like that in the other plans.
  The harness doesn’t decide it. The Antigravity harness isn’t that good yet. But it works with my T3 Code setup, the same one that runs Claude Code and Codex on my two Macs.
  The math is not on my side
  Before you quote this: Gemini loses the credit math.
  Claude’s and OpenAI’s top plans return their full price as API credits every month. Those credits don’t roll over, though.
  They also don’t pay for interactive Claude Code, and they don’t raise your signed-in Codex limits.
  Google’s credits last a year, and mine are for tinkering anyway.
  So if you want the most API dollars each month, keep something else. I’m keeping the model I like working with.
  The one-plan kill list
  Every price is on the card.

  Google AI Ultra. Keep it if you pick your own harness and want credits that pile up.
  Claude. Keep it if you live in Claude Code. It’s my daily driver, and in this game I’d still cut it.
  ChatGPT and Codex. Keep it if GPT-6.3 Astra is your model. Plus gets no API credits, and Pro does.
  The X Subscription. Keep it if you code with Grok. Cursor is now Grok Build, and third-party models bill at API list price on Premium and up.
  Stop paying for the harness
  Pay for the model, and for the credits and compute that come with it. The app you code in is the easy part to swap.
  Ultra even has a short pilot for Gemini in eligible third-party coding agents.
  One builder refused to pick at all: “Anthropic will drop new Opus tomorrow.” Fair. That’s why the harness should be the cheap part.
  My setup: decouple the model from the harness.
  Pick the model you like. Run it from the app you already use.
  I run Claude Code and Codex from T3 Code, and the Antigravity harness works with it too.
  Gemini tip: the plan’s API credits only apply after you set up prepaid billing in AI Studio with at least $5. If that balance hits zero, they pause.
  Tell me why I’m wrong: if you had to cancel everything except one coding plan tonight, are you still sticking with Claude?
  P.S. One practical email a week: Aapakari Notes.
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 1434, "likes": 23, "bookmarks": 2, "replies": 37}
- **raw_comments**:
  1. @antoinergg（2026-12-17 01:05:47+08:00，点赞 1）：@aapakari I pay for Claude Code, Codex and Antigravity and I still wouldn't cut to one. Different models get stuck on different things. When one loops on a bug, a second model is the cheapest way out.
  2. @Terradeed（2026-12-17 02:21:54+08:00，点赞 1）：@aapakari Whichever one your routines already run on. Swapping the coding model is an afternoon. Rewriting the prompts that quietly lean on its quirks is a week.
  3. @fayazbuilds（2026-12-17 01:05:26+08:00，点赞 1）：@aapakari Claude Code stays for me, mostly because it lives in the terminal next to tests, git and the build. Credit math matters less than which one follows the repo's rules and hands back a diff I can review quickly. Which one does that better for you?
  4. @aabyzov（2026-12-17 00:54:05+08:00，点赞 0）：@aapakari I'd ask the same 28 which plan they use most. How many would cancel their daily driver too?
