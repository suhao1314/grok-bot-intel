# AI 共创界每日帖子批次 · 2027-01-01

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-30 07:34 至 2027-01-01 07:34）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-30 22:07:52+08:00 至 2027-01-01 06:48:28+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；中文 11 条、英文 14 条
- 去重核对：已对比仓库 posts/ 目录下全部已有批次的原帖 status id（2026-12-14 的 50 条，以及 2026-12-15 至 2026-12-31 的 daily-batch，共 470 条），逐条去重无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键外链；视频等大文件不存，仅保留原帖或外链；评论通过 conversation_id 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了。Theo 的 t3os 帖本身很短，正文后附上它引用的较早说明，并标明是引用帖。Vessel 的项目链接来自作者自己的回复。

### [1] poteto 称自己从去年起一直是 Claude 的重度用户，几个月前因 Neon 第一次换掉日常主力，这次 Grok 5 让她把日常主力和大规模 swarm 都切到 Grok
- **post_url**: https://x.com/poteto/status/2138741377047372157
- **kind**: update
- **category**: 工具体验
- **published_at**: 2027-01-01 04:57:34+08:00
- **title**: poteto 说自己一直把 Claude 当主力，几个月前因 Neon 换过一次，这次第一次把日常主力和 swarm 都切到 Grok 5
- **content**: |
  2027 is off to an exciting start! and it's only going to get better from here.
  
  you may be (un)surprised to note that i have always been the biggest user of Claude since last year, and used it for pretty much everything. that is, until Neon, which was the first time i ever switched my daily driver model away from Claude a few months ago. i have also never used Grok models as my daily driver, although i would use them when fanning out large swarms
  
  Grok 5 is the first time ever that i'm actually switching my daily driver (and my swarms) to Grok. i don't want to overhype it, but it is really quite good based on my own private evals on my projects, and i'm super excited that you'll be able to try it very soon and see for yourself. it's great at communicating, and exceptional at coding and taking on my delusional prompts of making everything 100x faster
  
  and really appreciate everyone's patience as the team works to make sure we can serve Grok 5 reliably to everyone! 
  
  happy new year!
- **tools_or_tags**: Grok 5, Claude, Neon, poteto, 日常主力模型
- **external_url**: 
- **metrics_ref**: {"views":354690,"likes":7454,"bookmarks":903}
- **raw_comments**:
  1. @Fliphash_zip：The page reads like Grok 5 is available now for Ultra users. Making it seem like if you buy Ultra you get Grok 5 access. So I did it and even applied to the beta. And still no Grok 5. I find this extremely misleading. Could you please share the real timeline?
  2. @nurullah_kuus：and how about sub usage? It can be best model but not worth it if we cant get same usage like claude or at least google or openai.
  3. @xen_studio：I seen some 3d evals from it, how do you like the 3d work and spatial awareness?
  4. @shreyassub：Thaaaat says a lot. Going to give it a try

### [2] Guillermo Rauch 发布前大量测试 Grok 5 beta，称它是目前最好的 SpaceXSI 模型，前端、动画、WebGPU、数据分析和数学物理模拟都强，速度快到能当日常主力
- **post_url**: https://x.com/rauchg/status/2138745027358831032
- **kind**: update
- **category**: 工具体验
- **published_at**: 2027-01-01 05:12:05+08:00
- **title**: Guillermo Rauch 说发布前在 fx 上大量测试了 Grok 5 beta，认为它是目前最好的 SpaceXSI 模型，前端、动画、WebGPU 和数据分析都有品味
- **content**: |
  I was able to test Grok 5 beta extensively pre-release on @fx.
  
  By a huge margin the best SpaceXSI model ever. It has taste, it’s good at frontend, animation, WebGPU, data analysis…
  
  (Unsurprisingly?) great at math and physics simulations. Very fast, daily-driver-class model.
- **tools_or_tags**: Grok 5, Guillermo Rauch, 前端, WebGPU, 工具体验
- **external_url**: 
- **metrics_ref**: {"views":228348,"likes":2254,"bookmarks":121}
- **raw_comments**:
  1. @waldobroodryk：That’s the biggest endorsement that I’ve seen for Grok. How has it compared to Opus 5.6 or Astra 6.3? Does it offer persistent modes for larger jobs?
  2. @mini_hougou：Taste keeps coming up around Grok 5, but it's hard to square with a benchmark chart: frontend, animation, WebGPU are where scores and lived quality diverge most. Daily-driver at what effort level, and did it hold up on long refactors or only greenfield demos?
  3. @pr77356：curious how it does on typography specifically. does it pick good fonts and spacing too or does it still need a lot of direction there?
  4. @metapodcast_net：frontend taste is the part i did not expect a model to nail this soon. code generation got good ages ago, but layout, animation timing, WebGPU that does not look like a demo, that felt years away. if it holds up as a daily driver, polished UI stops being a team-size advantage.

### [3] Guillermo Rauch 让 Grok 5 把 Vercel AI Gateway 的 token 分布做成实时可视化，模型写出无库无框架的 WebGL，并按落地沙粒数实时合成沙声
- **post_url**: https://x.com/rauchg/status/2138758428969615707
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2027-01-01 06:05:20+08:00
- **title**: Guillermo Rauch 让 Grok 5 给 Vercel AI Gateway 数据做实时可视化，模型写出无依赖的 WebGL，并用落地沙粒数实时合成沙声
- **content**: |
  I asked Grok 5 to make me a realtime visualization of our @vercel AI Gateway dataset to illustrate token distributions.
  
  It produced highly optimal WebGL code with no libraries or frameworks. It synthesizes the sand sound in realtime from the number of grains landing.
  
  Notice the hover effect. It's "hit-testing" live on the GPU by having the shader encode both visible sand and hidden IDs for each lab.
  
  It's hard to explain how cool all this is. It takes exponentially more time to understand the code than to produce it, given how optimal and brilliant many of the details are.
  
  媒体链接：https://x.com/rauchg/status/2138758428969615707/video/1
- **tools_or_tags**: Grok 5, Vercel AI Gateway, WebGL, 可视化, Guillermo Rauch
- **external_url**: 
- **metrics_ref**: {"views":119554,"likes":656,"bookmarks":76}
- **raw_comments**:
  1. @quantolix：picking via a hidden ID buffer in the shader is such a classic old-school graphics trick. wild that it reached for that instead of raycasting every grain on the cpu. "takes longer to understand than to produce" is basically the 2027 code review experience
  2. @whoismeshi：hmm i'd still want the source sitting next to it. if understanding it takes longer than making it, the clever shader stuff is exactly where i'd get stuck later
  3. @sivaramaaa：It writes it in a minute, then you spend an hour asking it to explain what it wrote.
  4. @blancaverstud：we went from "it works on my machine" to "i have no idea why it works on my machine"

### [4] Ethan Mollick 认为当前 AI 最明显的锯齿在长篇写作：原创情节、彼此区分的人物、故事弧和不落俗套的主题仍然不行
- **post_url**: https://x.com/emollick/status/2138769285958815929
- **kind**: update
- **category**: 行业动态
- **published_at**: 2027-01-01 06:48:28+08:00
- **title**: Ethan Mollick 指出当前 AI 最明显的能力锯齿：长篇写作、原创情节、彼此区分的人物、像样的故事弧和不落俗套的主题仍然不行
- **content**: |
  This is the most obvious jagged frontier of current AI systems. They are bad at meaningful long-form writing, original plotting, well-rounded characters that are differentiated from each other, decent story arcs & doing non-trite themes.
  
  Solving all these would be a big deal. https://t.co/WDihjyvbPa
- **tools_or_tags**: Ethan Mollick, 长篇写作, jagged frontier, 模型能力
- **external_url**: 
- **metrics_ref**: {"views":9423,"likes":91,"bookmarks":27}
- **raw_comments**:
  1. @AlwaysUhhJustin：In a Columbia/Michigan blind test of 159 MFA writers, prompted frontier models lost badly on 450-word excerpts. Fine-tuning on one author's books flipped even MFA preference over humans. RLHF flattens voice long before long-form arcs start.
  2. @siddhantjawa：Writing good long stories feels like the one place where a model can't test its own work. Code either runs or it doesn't, a boring plot passes every check
  3. @wesleyhopkins07：Rhetoric and comp MA here. AI drafts are fine when short and useful. Long form still needs someone who knows the point before the writing starts.
  4. @mwestiii：this is where I notice it most. great at getting through tasks, but ask for a story with real characters and they all sound the same

### [5] Ethan Mollick 说半夜冒出的想法不再只记下来，而是让 AI 在他醒来前做出来，并展示 Claude 做的一张贯穿深时的人类分布地图
- **post_url**: https://x.com/emollick/status/2138565028135735790
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-31 17:16:49+08:00
- **title**: Ethan Mollick 说半夜有想法不再只记下来，而是让 AI 在他醒来前做出来，并展示一张 Claude 做的人类深时地图
- **content**: |
  Now, instead of having an idea in the middle of the night and writing it down to hopefully get to later, I just have the AI make it before I wake up
  
  Here is a map of every human who ever lived through all of deep time, based on the latest research. I dreamed it, Claude made it https://t.co/buate3C6vo
  
  媒体链接：https://x.com/emollick/status/2138565028135735790/video/1
- **tools_or_tags**: Ethan Mollick, Claude, 夜间任务, 可视化
- **external_url**: 
- **metrics_ref**: {"views":80373,"likes":828,"bookmarks":320}
- **raw_comments**:
  1. @zjemmaa：about 117 billion people haave ever been born by PRB's count, so everyone alive now is only around 7% of that map. man did you check Claude's numbers when you woke up?
  2. @practicalguysai：I build with Lovable and Claude, and I just used Claude to build a free desktop app for real estate media. The morning check is still mine. I'd rather review a working draft than start from a blank page. How often do those overnight builds make it into your actual work?
  3. @noslopmedia：So the real work moves to the morning review. Curious how many of these overnight builds you keep vs. toss, and what makes one worth keeping.
  4. @rwpe2000：Like having an early watch. Every weekday morning, MC, my AI posting bot, has draft posts ready for me. I still inspect the work before I sign it off.

### [6] Theo 称 200 美元 Devin 套餐的用量还不如 20 美元 Claude 套餐，并解释 T3 Code 因此不做自家订阅，不去和官方 Claude、Codex、Gemini 套餐的用量竞争
- **post_url**: https://x.com/theo/status/2138525652915773569
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-31 14:40:22+08:00
- **title**: Theo 称 200 美元的 Devin 套餐用量还不如 20 美元的 Claude 套餐，这也是 T3 Code 不做自家订阅的原因
- **content**: |
  The $200 Devin plan gets you less usage than the $20 Claude plan.
  
  This is why we don't have our own subs in T3 Code btw. Foolish to compete with the insane usage you get out of the official Claude, Codex and Gemini plans. https://t.co/rbJrOiYche
- **tools_or_tags**: Theo, Devin, Claude, T3 Code, 订阅用量
- **external_url**: 
- **metrics_ref**: {"views":197578,"likes":2930,"bookmarks":327}
- **raw_comments**:
  1. @wantwoye：That chart makes the economics brutally clear: 19 turns a day on Devin Max versus 35 on a $20 Claude Pro plan. Third-party coding tools are competing against subsidized first-party usage, not just better models.
  2. @MengZlin35473：You never addressed the chart: Devin Max $200 = 19 Opus turns/day vs Claude Ultra $200 = 341, even Claude Pro $20 = 35. Same price, ~1/18 the usage — and your answer is a long post about everything except that number.
  3. @OfekSha：$200 for devin vs $20 for claude shows why the monthly price says little. compare cost per finished task on your own repo before picking a plan.
  4. @EmreCoklar：I disagree. If Devin competed by providing generous usage of their SWE ultrafast model on the Max plan, they could compete. Same with @FireworksAI_HQ and the ultrafast Deepseek.

### [7] Amjad Masad 说把 Agent 引进业务等于引进另一家公司的员工，对方以后可能和你竞争；不是要停用商业大模型，而是要强力隔离和监控
- **post_url**: https://x.com/amasad/status/2138683828571169117
- **kind**: update
- **category**: 行业动态
- **published_at**: 2027-01-01 01:08:54+08:00
- **title**: Amjad Masad 提醒：把 Agent 引进业务，等于引进另一家公司的员工，而且对方以后可能和你竞争，所以要隔离并监控
- **content**: |
  When you bring in an agent to use in your business you have to understand that you’re bringing in an employee of another company. One that could potentially compete with you in the future. 
  
  That is not to say you should stop using corporate LLMs, but you need to aggressively contain them and monitor them.
  
  This is why we designed the Agent Habitat architecture. We asked the question, assume that these agents are fundamentally unaligned (or aligned to their owners rather to than to their users), then how could you still get the productivity upside while minimizing the security and privacy downside.
  
  https://t.co/TFRcUCS6Hd
- **tools_or_tags**: Amjad Masad, Agent 安全, Agent Habitat, 隔离
- **external_url**: 
- **metrics_ref**: {"views":29774,"likes":513,"bookmarks":181}
- **raw_comments**:
  1. @Suyash1277768："assume the agent is aligned to its owner, not to you" is the most honest framing of agent security i've seen. it also means evals can't just check "did it finish", they have to check "did it touch anything it shouldn't have"
  2. @amannhq：containment has to hold even if the agent ignores its instructions separate machine, throwaway disk, no keys inside, and a log of every command and outbound request
  3. @thesolotoolkit：Containment can be simple for a small business: a separate email account and folder just for the agent, with only the files a task needs copied in. Strip names and contact details from those copies where you can. That limits the damage, even if it can't rule it out.
  4. @MiirSabr：This is why mine run off a handbook I wrote and nothing ships without my yes. Treat them like contractors with a short leash, not staff.

### [8] 铁锤人说 Skydive 操作电脑约 30 分钟吃掉 18% 周额度，费用从写代码的 Codex 周额度池扣除，语音还是单向的，并对比了国产 Mossdive 的全双工插话
- **post_url**: https://x.com/lxfater/status/2138482767088246831
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-31 11:49:57+08:00
- **title**: 铁锤人复盘 OpenAI Skydive：操作电脑约 30 分钟吃掉 18% 周额度，而且从写代码的 Codex 周额度池里扣
- **content**: |
  前段时间用了一下 OpenAI 的 Skydive，太吃额度了
  
  大概就让它操作了 30 分钟电脑，直接吃掉我 18% 的周额度。平时这点额度拿来写代码，够我跑很久了。
  
  用下来最难受的是，它压根不是单独启动单独算钱的，额度直接从我写代码的 Codex 周额度池里扣。100 刀会员一周满打满算也就 5 小时，开着麦挂后台不说话一样照算。
  
  而且它的语音是单向的。我说完需求只能干瞪眼等它点，它不会一边干活一边跟我聊。
  
  拿写代码的额度去喂它，实在太贵了
  
  想玩语音控电脑，真不如直接试试国产刚出的 Mossdive。速度快，关键是底层做了全双工，干活干到一半我随时插话改主意，思路一点不会断，邮件、Blender 这些日常软件也能直接上手。
  
  昨天刚发过它的实测视频，直接点下面看👇
- **tools_or_tags**: Skydive, Codex, Mossdive, 额度, 铁锤人
- **external_url**: 
- **metrics_ref**: {"views":15913,"likes":48,"bookmarks":24}
- **raw_comments**:
  1. @warrendary：视觉控电脑每点一步都要截屏喂图，多轮下来上下文里的图片 token 滚雪球一样涨，跟纯文本改代码完全不是一个消耗量级。OpenAI 把它俩塞进同一个周额度池，相当于拿写代码的预算去烧屏幕帧。Mossdive 的全双工插话是在本地跑，还是走云端实时流？
  2. @wosiinmo：30 分鐘就吃掉 18% 真的很兇，這種會自己操作電腦的，我是建議先拿來跑每天重複的那幾個固定動作就好，寫程式的額度另外留著
  3. @moumoubin_inx：写代码额度本来就得精打细算，视觉和桌面操作这种高频截图回传的任务混在一个池子里扣费确实肉疼。如果官方后面不把桌面代理和写代码的用量拆开算，平时估计只敢在真懒得动手的时候偶尔开一下。
  4. @tsla2023：但 skydive 真的太好了。 這天不斷重置，我就一直開著它

### [9] 向阳乔木说 AI 开发工具容易、持续打磨难，并用 Sip 阅读器举例：中文搜索会先译成英文做混合搜，离线 TTS 句号停顿过久，界面做成可插拔，字幕要和音频自动对齐
- **post_url**: https://x.com/vista8/status/2138462900499120312
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-31 10:31:00+08:00
- **title**: 向阳乔木复盘 Sip 阅读器的打磨细节：中英混合搜索、离线 TTS 停顿、可插拔界面和字幕对齐，并打算做插件市场
- **content**: |
  AI 开发工具容易，持续打磨很难，一定要做自己需要的产品，才能吃狗粮，打磨完善。
  
  最近开发 Sip 阅读器的一些细节举例：
  
  1. 搜索：很多英文资料，搜中文找不到，所以会把文字用谷歌自动翻译成英语，中英文混合搜。
  
  2. 语音朗读：很多离线 TTS ，遇到怪异会报错，句号停顿过久，听感差，需系统优化。
  
  3. 界面控制：需求不一样，众口难调，给用户自定义插拔功能。
  
  4. 字幕：很多音视频播客会插广告，字幕对不齐，需要做音频和字幕检查自动对齐。
  
  功能加不完，做插件市场，复制提示词让用户自己开发插件。
  
  类似还有很多，做好一款工具真不容易。
  
  最后，感恩网友的 PR 和 issue ，Sip 内测群的反馈，这都是最好最真实的 AI 开发提示词！
  
  媒体链接：https://x.com/vista8/status/2138462900499120312/photo/1 https://x.com/vista8/status/2138462900499120312/photo/2 https://x.com/vista8/status/2138462900499120312/photo/3 https://x.com/vista8/status/2138462900499120312/photo/4
- **tools_or_tags**: Sip, 向阳乔木, TTS, 产品打磨, 插件
- **external_url**: 
- **metrics_ref**: {"views":8876,"likes":65,"bookmarks":39}
- **raw_comments**:
  1. @shentingyin6：“搜中文自动转英文、中英混合搜”这个细节就是吃狗粮吃出来的。我做画布工具时也一样，自己每天用，才会发现提示词和素材检索到底卡在哪一步，而不是凭想象加功能。
  2. @superxia01：把众口难调的需求交给用户自己写插件，这个思路挺好。作者省下来的时间可以继续抠句号停顿、字幕对齐这些大家都用得上的地方，普通用户提需求的人也会少一批。
  3. @tokendropfast：确实，现在用 AI 搓个 MVP 也就一下午的事，真正劝退人的是上线第二周开始修那些边角 Bug。不是自己每天硬着头皮在用的工具，根本扛不住连续打磨。
  4. @taowang06：搜索时翻译过的词会缓存吗，还是每次都重新翻译？

### [10] 宝玉转述 Tibo 的澄清：不是 GPT-6.3 Astra 降智或路由到 Luna，而是用 Luna 生成标题和其他小任务，类似 Claude Code 一直用 Haiku 做这类事
- **post_url**: https://x.com/dotey/status/2138428461983133856
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-31 08:14:10+08:00
- **title**: 宝玉转述 Tibo 的澄清：不是 GPT-6.3 Astra 降智或被路由到 Luna，而是用 Luna 生成标题和其他小任务
- **content**: |
  Tibo 澄清了，并不是 GPT-6.3 Astra 降智或者路由到 Luna，而是用 Luna 来生成标题和其他一些小任务。类似于 Claude Code 一直用 Haiku 做这些事情。
  
  这应该没什么问题。 https://t.co/QGHI5dZeaH
- **tools_or_tags**: 宝玉, Codex, GPT-6.3 Astra, Luna, 标题生成
- **external_url**: 
- **metrics_ref**: {"views":68021,"likes":238,"bookmarks":33}
- **raw_comments**:
  1. @qimuai：拿小模型跑标题确实正常，大家炸锅主要是因为切模型的时候界面里没提示，一旦碰上模型波动就容易怀疑被暗中换芯了。
  2. @huang63676：其实用户真正在意的倒未必是标题用了哪个模型，而是旗舰模型平时输出本来就有波动，一日日志里露出了小模型名字，大家就会瞬间找到“果然降智了”的替罪羊。这波风波闹大了，事后公关解除成本比省那点标题 token 贵多了。
  3. @linzc6666：标题让小弟写，主力留着干正事挺合理
  4. @whoami_zyt：明显感觉到同样类型的任务今天比几天前的效果差了很多

### [11] yetone 认为沉迷 Vibe Coding 会打散传统创造时的心流，人却仍咬牙创造，并说现在全体进入大走偏时代
- **post_url**: https://x.com/yetone/status/2138592028078543233
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-31 19:04:07+08:00
- **title**: yetone 说沉迷 Vibe Coding 会把传统创造时的心流打散，却仍咬牙创造，并称现在全体进入大走偏时代
- **content**: |
  每个人都在走偏，只要你沉迷于 Vibe Coding，传统创造时期的心流被彻底打散之后你仍然在咬着牙创造，你就是在走偏。现在全体进入大走偏时代。 https://t.co/o3wTkUIQx8
- **tools_or_tags**: yetone, Vibe Coding, 心流, 创造
- **external_url**: 
- **metrics_ref**: {"views":63768,"likes":508,"bookmarks":170}
- **raw_comments**:
  1. @mktag_ark：以前写代码顺带就把结构想透了，现在跳过动手直接审 diff，跑通那一刻脑子里其实没存下那张图，隔两天再改像接手别人的项目。
  2. @civilization76：感觉我已经丧失思考的能力了，25 年我会看 AI 的请求和反馈，27 年我只会让 AI 自己决定一切。 我不知道该怎么办，但是我确信自己几乎没有审查的能力和欲望了
  3. @ming_li22555：心流被打散这句说到点子上了。以前写代码是自己搭结构，现在是顺着模型补洞，越写越快，越写越不知道自己在造什么。Beau 那句也对，走偏本身不是问题，拿走偏当不用验收的借口才是
  4. @heroic2013：心流碎在验证，不碎在生成。以前写代码的反馈是即时的：敲一行，跑一下，对错马上知道。现在 AI 一次交几百行，你要逐段审它有没有埋坑、有没有编造接口、有没有把昨天对的改坏。生成越快，验收越重，人从作者变成质检员。

### [12] poteto 展示用 Grok 5 做的若干 3D 场景：实时渲染 60 fps 以上、零依赖，模型为每个场景自写引擎，画面全部由代码生成
- **post_url**: https://x.com/poteto/status/2138743424945881331
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2027-01-01 05:05:43+08:00
- **title**: poteto 展示用 Grok 5 做的实时 3D 场景：60 fps 以上、零依赖，模型为每个场景自写引擎且全部用代码生成
- **content**: |
  here's some 3d scenes i made with Grok 5 - everything is rendered in real time at 60 fps or higher, and with 0 dependencies. it wrote its own custom engine tailored to each scene, and everything is made with code only https://t.co/l9UPnjSsLO
  
  媒体链接：https://x.com/poteto/status/2138743424945881331/video/1 https://x.com/poteto/status/2138743424945881331/video/2 https://x.com/poteto/status/2138743424945881331/video/3 https://x.com/poteto/status/2138743424945881331/video/4
- **tools_or_tags**: Grok 5, 3D, poteto, 零依赖, 实时渲染
- **external_url**: 
- **metrics_ref**: {"views":459192,"likes":6570,"bookmarks":1086}
- **raw_comments**:
  1. @kafamdevs：Zero-dependency 60+ FPS engines from scratch is the real signal—AI coding is starting to bypass the bloated middleware stack altogether.
  2. @kelvinattunery：@grok why can't Grok, Claude, or Codex simulate a wave crashing properly?
  3. @daveylan2：非常漂亮
  4. @cat5977：Wow, I want to make it！

### [13] Theo 发布 t3os，说它可能是史上最差的操作系统，但自己很喜欢，并认为别人能从中学到很多；引用的较早说明称这是给 Agent 用的无头系统
- **post_url**: https://x.com/theo/status/2138742976927142298
- **kind**: work
- **category**: 工具体验
- **published_at**: 2027-01-01 05:03:56+08:00
- **title**: Theo 发布 t3os，自称可能是史上最差的操作系统，但自己很喜欢，并认为别人能从中学到很多
- **content**: |
  t3os is here. It's possibly the worst os ever made.
  
  I love it dearly, and I think you can learn a lot from it. https://t.co/ycMCU4pgcF https://t.co/143U2WtJOV
  
  引用帖（Theo 较早发布的 t3os 说明，原文）：
  t3os is live! Merry Christmas nerds 🎅
  
  This project has been a chaotic experiment in "what would it look like if your agents 'just worked', with an OS built for them?"
  
  The result is a pile of slop built on top of Ubuntu. My agents love it.
  
  Building this hurt me in a weird way. I wanted to build it very differently. If I had it my way, it would be nix or cachyos based.
  
  But t3os isn't for me. It's for my agents.
  
  I did extensive benchmarking and made dozens of evals based on the over 1 trillion tokens I've run through MacOS, Windows, Omarchy, Ubuntu, CachyOS, Nix and more. I found all the failure cases that agents tend to hit. I built solutions for all of them.
  
  t3os is a headless operating system for humans. When agents need screens, they're created on the fly dynamically. One per thread, so your agents don't step on each other while they work.
  
  t3os uses bash because it's what Claude is best at. I prefer zsh and fish, sadly they are not the best for agents.
  
  Every t3os image is unique. You don't just use our ISO. You run our script (with an agent) on your Mac, and provision the image to have everything you need, from claude/codex/antigravity auth to github ssh keys to tailscale preconfigured.
  
  The results:
  - >70% reduction in tool call errors compared to macOS
  - Zero permission errors whatsoever
  - Up to 2x faster time to complete on UI-based tasks
  - Up to 3x more agents running in parallel compared to a similarly spec'd Mac
  
  Is this slop? Sure. It's slop I'm proud of, and it's slop that a lot of people tested and told me they love.
  
  I hope you love it too.
  
  媒体链接：https://x.com/theo/status/2138742976927142298/video/1
- **tools_or_tags**: t3os, Theo, Agent, 操作系统
- **external_url**: 
- **metrics_ref**: {"views":38276,"likes":519,"bookmarks":142}
- **raw_comments**:
  1. @youcefromzero：Building something on purpose to be bad is an underrated learning project. You get to watch every shortcut break in public. Which part taught you the most?
  2. @harrisonju：agents don't care how cursed the os is if they stop burning turns on missing packages and sudo prompts
  3. @DissonanceCoder：I'm really enjoying it for developing network multiplayer on the worms-ish game I'm working on. Being able to monitor the agents testing via vnc is so cool.
  4. @farsight212：I am doing a game that depends a lot on GPUs, and i have to rent all kinds of machines for testing, from windows with diferent GPUs to all kinds on mobile devices.  emulators dont work, they have to have the GPU hardware.  this CI OS does not help me much personally.

### [14] yetone 发布 Ichor v0.12.0，称全程纯 .ichor 自举，用 Grace 官方 ABBA 脚本实测，双架构合计 31/34 项运行胜出，并公开边界和复现入口
- **post_url**: https://x.com/yetone/status/2138439231605465359
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-31 08:56:57+08:00
- **title**: yetone 发布 Ichor v0.12.0：纯 .ichor 自举，用 Grace 官方 ABBA 脚本在双架构实测，合计 31/34 项运行胜出
- **content**: |
  来交最新战报了：Ichor v0.12.0 正式发布，双架构直接打穿 🔥
  
  全程 0% LLVM / 0% Clang / 0% MSVC、100% 纯 .ichor 自举，零改动 bench/*.ichor，直接用 Grace 官方 ABBA 脚本（5 轮）实测，18/18 校验和 bit-exact，35/35 soundness audit + 256/256 diff_fuzz 全绿：
  
  双架构合计 31 / 34 项运行胜出（详情见图）：
  
  🍎 Apple Silicon M6 ARM64（vs Grace v0.3.9）
  • Track 1 标准库：0.78× 几何均值，8/8 全胜横扫（base64 0.50×、json 0.56× 且 RSS 低 2.69×、sort 0.89×、heap 0.89×、mapint 0.96×、sha256 0.98×）
  • Track 2 代码生成：0.79× 几何均值，8/9 胜出（collatz 0.50×、vec_sum 0.56×、sum_proved 0.67×、sieve 0.85×、nbody 0.86× AoS 赢 SoA、mandelbrot 0.92×）
  • 16/17 项峰值 RSS <= Grace，5/5 单文件冷编译全胜（0.61–0.82×）
  
  🐧 Linux x86-64 Ryzen 395（vs Grace v0.3.8）
  • Track 2 代码生成：0.71× 几何均值，9/9 全胜横扫（vec_sum 0.42×、collatz 0.48×、mandelbrot 0.65×、sum_proved 0.74×、spectral_norm 0.75×、nbody 0.76×、sieve 0.82×）
  • Track 1 标准库：0.90× 几何均值，6/8 胜出（heap 0.64×、base64 0.80×、json 0.90× 且 RSS 低 2.14×、churn 0.92×、mapint 0.93× 带随机防碰撞种子 + 2MiB THP）
  • Track 3 冷编译：6/6 全胜（含全量自举 2.72s vs 3.05s）
  • 最小静态 ELF64：240 B vs 5,712 B（小 23.8×）
  
  全是通用编译器/运行时优化：辛积分 N-Body 融合 + 寄存器驻留 AVX2/NEON、循环作用域冷路径下沉、2MiB 对齐 Linux THP SwissTable、受保护 CTZ 奇偶折叠、16-wide AVX2 Escape、双表 SIMD JSON。
  
  诚实标注边界：Grace v0.3.9 在 M6 上加了多线程并行自举（513ms vs 单线程 Ichor 1256ms）；Linux x64 sha256/sort 与 macOS tail_lcg 仍有 +0.14ms~+1.5ms 微差。完整数据、基线对比与复现命令：
  https://t.co/ZMEZwbVK5Y
  https://t.co/LtKWHyOFY0
  
  媒体链接：https://x.com/yetone/status/2138439231605465359/photo/1
- **tools_or_tags**: Ichor, yetone, Grace, 编译器, 基准测试
- **external_url**: https://github.com/yetone/ichor/releases/tag/v0.12.0
- **metrics_ref**: {"views":41035,"likes":94,"bookmarks":34}
- **raw_comments**:
  1. @dougao66：0% LLVM纯自举还双架构打穿，这战报硬核。18/18校验全绿，比吹性能有说服力多了。
  2. @lilinqi2：方法上讲得通：ABBA 5轮消顺序偏差、bit-exact 校验和证生成码一致，还标了多线程自举这个不利边界，比只发几何均值的战报可信。剩下最易翻车的是环境：2MiB THP 与 CPU 频率是否锁定，建议在复现命令旁写明这两项，否则别人换机跑不出同一组倍数。
  3. @panghuggggg：纯自举跑赢 Grace 挺猛
  4. @cool_doors：你们认真的还是在搞抽象😳

### [15] yetone 称受 Karpathy 软件工厂启发，把演化搜索做进 Alma 看板和 Legion：人定目标和边界，多个 Coding Agent 在独立 worktree 并行试错，由宿主机校验和独立审查决定保留或回退
- **post_url**: https://x.com/yetone/status/2138421135159230594
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-31 07:45:03+08:00
- **title**: yetone 把受 Karpathy 软件工厂启发的演化搜索工作流做进 Alma v0.4.3210 看板和 Legion
- **content**: |
  受 Karpathy 软件工厂（autoresearch / https://t.co/v20p36X0VR）启发，把这套「演化搜索」工作流直接做进了 Alma v0.4.3210 的看板和 Legion 里。
  
  核心思路很简单：不再指望靠几轮对话一次写对，而是人定目标与边界，多个 Coding Agent（Claude Code / Codex / OpenCode 等）在独立 worktree 里并行试错，看门狗防早停；由宿主机真实校验 + 独立代码审查做裁判，更优且更简洁的保留推进，失败的自动回退并归档到 Git ref。主分支全程零污染，天亮打开 Diff 和日志一键合并或建 PR。
  
  不用写脚本，也不用自己配验证命令——看板自动驾驶和 Legion 小队都支持直接用自然语言描述验收目标，大模型自动读仓库推导并宿主机干跑自检。
  
  Desktop / Server / CLI / iOS / Android 已同步更新：https://t.co/pfq9srNgsd
  
  媒体链接：https://x.com/yetone/status/2138421135159230594/video/1
- **tools_or_tags**: Alma, Legion, yetone, 演化搜索, Coding Agent
- **external_url**: https://alma.now
- **metrics_ref**: {"views":95264,"likes":1065,"bookmarks":1305}
- **raw_comments**:
  1. @zhuj56203055：演化搜索的上限其实不在 Agent 数量，而在适应度函数写得有多硬。验收标准一旦能被钻空子，跑一夜只会进化出更会讨好裁判的分支。你们怎么衡量每个被接受 Diff 的真实成本，包括被淘汰分支烧掉的 token？
  2. @suchagreatthing：验收脚本也会对执行agent只读吗？
  3. @magpie_router：写好了：Alma 文档里加了「自动驾驶」一节，讲清什么算通过、冻结路径怎么写、碰了会怎样、几个上限。更正一句：验证方式选「AI 自动」时，优化性能的任务 AI 可能会替你冻结测试文件；选「自定义」则没填就不拦，验收脚本要自己写进去。
  4. @zzxrqaz15051：看板上并排跑，想想就热闹

### [16] 数字生命卡兹克把 2026 年贯穿全年的鹈鹕骑车串成一支 2 分 43 秒的纯 3D 渲染动画，片中办了场有 11 件作品的展览
- **post_url**: https://x.com/Khazix0918/status/2138549042108084612
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-31 16:13:18+08:00
- **title**: 数字生命卡兹克用纯 3D 渲染做了一支 2 分 43 秒的鹈鹕骑车动画，把 2026 年贯穿全年的鹈鹕作品串成一场展览
- **content**: |
  如果一定要给2026年的AI贯穿全年的事件的话，我觉得就是，鹈鹕骑车。
  如果，把一整年的鹈鹕骑车，全部串起来，会是什么样子？
  于是，我花了几天的时间，用纯3D+渲染，做了这么一支2分43 秒的动画。
  片子里，我给鹈鹕办了场展，11件贯穿全年作品，请了两位观众，一只小鹈鹕，和它妈妈。
  而最后的作品，我把它留在了片子的最后几秒，大家一定要看到最后。
  AI时代，最温柔的、最珍贵的，应该就是人与人之间那朴素的情感了。
  再见，2026。
  各位，新年快乐。
  
  媒体链接：https://x.com/Khazix0918/status/2138549042108084612/video/1
- **tools_or_tags**: 数字生命卡兹克, 鹈鹕骑车, 3D 渲染, 动画
- **external_url**: 
- **metrics_ref**: {"views":65618,"likes":725,"bookmarks":102}
- **raw_comments**:
  1. @yizhou_yu：@simonw you may like this - a short film about pelicans riding bicycles to close up 2026
  2. @xyzyxmwsad：卡大佬真厉害啊
  3. @Mulight：新年快乐，卡兹克老师

### [17] mubarak_marafa 用 Blood 语言做了 Vessel，把低音、打字和 Agent 活动变成动态图形，并称有 90 种节点、10 个可编辑示例，以及给 Claude Code 和 Codex 的 10 个 MCP 工具和配套 Skill
- **post_url**: https://x.com/mubarak_marafa/status/2138275881948721371
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-30 22:07:52+08:00
- **title**: 开发者用 Blood 语言做了开源可视化工具 Vessel：把低音、打字和 Agent 活动变成动态图形，并提供 MCP 工具和配套 Skill
- **content**: |
  for the past 2 days i've had @blood_lang coursing through me. so i built:
  
  Vessel 🩸 The everything visualizer.
  
  Turn bass into waves, typing into particles, and agent activity into moving mountains.
  
  90 node types · 10 editable examples
  10 MCP tools + a companion skill for Claude Code and Codex
  
  作者在自己的回复里补充：
  get it here: https://github.com/mubarakmarafa/vessel
  
  - 4.45 MB Mac download
  - 87 node types, 10 editable scenes
  - 10 MCP tools
  - Zero Electron, zero web views
  - Written in Blood with Metal shaders
  - Free and open source · Apple Silicon · macOS 15+
  
  媒体链接：https://x.com/mubarak_marafa/status/2138275881948721371/video/1
- **tools_or_tags**: Vessel, Blood, MCP, Claude Code, Codex, 可视化
- **external_url**: https://github.com/mubarakmarafa/vessel
- **metrics_ref**: {"views":12279,"likes":186,"bookmarks":175}
- **raw_comments**:
  1. @SMatsiutsia：So sleek
  2. @nathanhoulamy：The video is amazing, cheers!
  3. @mubarak_marafa：get it here: https://github.com/mubarakmarafa/vessel

     - 4.45 MB Mac download
     - 87 node types, 10 editable scenes
     - 10 MCP tools
     - Zero Electron, zero web views
     - Written in Blood with Metal shaders
     - Free and open source · Apple Silicon · macOS 15+

### [18] Gorden Sun 推荐 Meta 开源歌曲分离模型 stem-fission，称能把歌曲拆成人声、鼓点、贝斯和其他四个音轨，并附模型页和在线体验链接
- **post_url**: https://x.com/Gorden_Sun/status/2138635564509462928
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-31 21:57:07+08:00
- **title**: Gorden Sun 推荐 Meta 开源的歌曲分离模型 stem-fission，可把歌曲拆成人声、鼓点、贝斯和其他四个音轨
- **content**: |
  stem-fission：最佳开源歌曲分离模型
  
  Meta开源，效果神了，吊打市面上的收费产品。能把歌曲拆分为人声、鼓点、贝斯、其他四个音轨，几乎听不出杂音，效果出奇的好！
  
  模型：https://t.co/UfWy8aQDHQ
  在线体验：https://t.co/I0hYIeUuxS https://t.co/d57ybc2UpM
  
  媒体链接：https://x.com/Gorden_Sun/status/2138635564509462928/video/1
- **tools_or_tags**: stem-fission, Meta, 歌曲分离, 开源模型, Gorden Sun
- **external_url**: https://huggingface.co/facebook/stem-fission
- **metrics_ref**: {"views":4800,"likes":71,"bookmarks":118}
- **raw_comments**:
  1. @MiloAIDiary：这个对普通人最实用的其实是扒歌练琴，之前我试收费工具，吉他一扫弦人声就糊成一团，根本没法听。能把贝斯和鼓单独拎出来，开源这点比效果本身还让我意外。
  2. @seseares：做短片配乐太需要这个了，以后把 AI 生成的配乐里那段莫名其妙的电音人声单独抽出来删掉，整条片子质感立马翻倍
  3. @Bobax88：能直接拆成四轨挺方便的，练歌的时候去掉人声做伴奏也好用。你本地跑过吗，普通电脑能带动吗？
  4. @HarveyHaoHao1：这类专门解决单一痛点的小模型开源出来，最先慌的不是大模型厂，而是那些靠「包层网页卖月费」的音频工具站。基础能力一旦免费化，付费产品只能靠工作流和批处理体验留人了。

### [19] 向阳乔木介绍 OPDS 协议，把它比作电子书版 RSS，可用来浏览、搜索和下载电子书，并提到开源项目 zlib 支持 OPDS
- **post_url**: https://x.com/vista8/status/2138451240434667821
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-31 09:44:40+08:00
- **title**: 向阳乔木介绍 OPDS：可理解为电子书版 RSS，用来搭自己的电子书房，并提到开源项目 zlib 支持该协议
- **content**: |
  最近才知道 OPDS 协议，可理解为电子书版的 RSS 协议。
  
  这个东西太有用了，能搭你的电子书房，随时浏览、搜索和下载电子书。
  
  比如超或开源项目 zlib就支持 OPDS，一句话就能搭建。
  
  https://t.co/5wWRFOwkj6
- **tools_or_tags**: OPDS, zlib, 电子书, 向阳乔木
- **external_url**: https://github.com/heartleo/zlib
- **metrics_ref**: {"views":24959,"likes":264,"bookmarks":480}
- **raw_comments**:
  1. @yuanlaobanaini：太香了，平时存了一堆电子书全在网盘里吃灰，找书比看书还累。能像 RSS 一样随时搜随时看，这下真能省不少找资源的时间，先收藏研究一下！
  2. @li1250655：电子书版 RSS 这个比喻一下就懂了，书房是自己的、阅读器随便换，不用被某个 App 锁住。你现在接的哪个阅读器，阅读进度能同步吗？
  3. @ming_li22555：电子书版RSS这个类比一下子就懂了，找书变订阅，省的是翻文件夹的功夫。不过PanBa那个坑得记着，流式代理不留本地副本，换个设备再下一次又扣一天额度，真要长期用，还是先落本地再出OPDS。
  4. @m_yyds：推荐 bookorbit，自己搭建一个，记录全平台通用

### [20] GitHubDaily 介绍开源 Skill antialgorithm，给 Claude Code、Codex 和 Cursor 用，会先逼模型说出最容易想到的平庸方案，再从项目里找理由换思路
- **post_url**: https://x.com/GitHub_Daily/status/2138424922909405391
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-31 08:00:06+08:00
- **title**: GitHubDaily 介绍开源 Skill antialgorithm：先让模型说出最容易想到的平庸方案，再换一条思路，用于 Claude Code、Codex 和 Cursor
- **content**: |
  我觉得这张图里最有意思的其实是上面那排。同一句提示词让 AI 画 6 次音乐节海报，6 次全画了落日配剪影山，配色和排版都像复制粘贴。
  
  antialgorithm 是给 Claude Code、Codex 和 Cursor 等工具用的开源 Skill，它会先逼模型说出最容易想到的平庸方案，再从项目里找理由换一条思路。
  
  除了画海报，起名、想故事、定网页风格都能用。内置脚本抽到随机起点会记进历史，下次自动跳过，还能把代码画的直线抖松，去掉机械感。
  
  GitHub：https://t.co/4R6WDE0yKO
  
  图里上下两排都是画 400 × 600 的海报，上排 6 张一张没筛，下排 6 张是作者从十来次生成里挑出来的，风格差异一眼就能看出来。
  
  嫌 AI 给出的设计或创意总是一股流水线味的，装上它试试，还能改成只在点名时才触发，不影响平时日常对话。
  
  媒体链接：https://x.com/GitHub_Daily/status/2138424922909405391/photo/1
- **tools_or_tags**: antialgorithm, Skill, Claude Code, Codex, Cursor, GitHubDaily
- **external_url**: https://github.com/mankidev/antialgorithm
- **metrics_ref**: {"views":2790,"likes":10,"bookmarks":7}
- **raw_comments**:
  1. @warrendary：做成按需点名触发挺关键，平时写业务代码和改 Bug 反而需要模型给最稳妥的常规解，真全天候开了容易把正常接口也写得太花。拿项目上下文做反例去绕开高频模板，比硬拉高 temperature 靠谱，至少不会把排版和约束一起放飞。
  2. @zhenniutong：先说出默认方案再换思路，写文章标题也能这样用。让它先列出最先想到的 5 个标题，全部排除后再重新想，往往能多出几个不一样的角度
  3. @SipanWu：做商品图的时候应该也很常见，同一句提示词生成几次，构图和配色几乎一模一样。先让 AI 列出它最容易想到的几个方案，再明确要求它避开，这个办法不装插件也能试。
  4. @LupinRen1123：我做封面时也经常遇到撞脸，科技感必出蓝紫渐变，海报必出落日剪影。如果直接在提示词里让它先列出平庸方案再避开，效果和用这个 Skill 比差别大吗？

### [21] kevintheo 说自己不用记忆 MCP，用一个仓库和约 100 个文件夹管理 4319 条记忆，并在文章里讨论 Mem0 条目里 97.8% 是垃圾、Claude 的 25 KB 截断，以及尚未解决的限制
- **post_url**: https://x.com/kevintheo/status/2138626711298212288
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-31 21:21:56+08:00
- **title**: kevintheo 分享跨 Claude Code、Codex 和 Antigravity 的共享记忆做法：一个仓库、不用数据库，约 100 个文件夹里放了 4319 条记忆
- **content**: |
  Everyone pitches a memory MCP for coding agents. I run 1 repo (no DB) and ~100 folders (4,319 memories) without one.
  
  Why 97.8% of 10,134 Mem0 entries were junk, Claude's 25 KB cutoff, 4 limits I haven't solved, a setup prompt, and 3 MIT repos. https://t.co/J3eAtu1DQh
- **tools_or_tags**: 共享记忆, Claude Code, Codex, Antigravity, Mem0, kevintheo
- **external_url**: https://x.com/i/article/2138614891095166976
- **metrics_ref**: {"views":689,"likes":13,"bookmarks":6}
- **raw_comments**:
  1. @chenzhangreal：97.8% junk in Mem0 is a brutal number. plain folders in one repo keep winning because you can actually read and delete what's in there. how do you decide what gets written vs forgotten?
  2. @tobiashaas_：I run about ten agents in parallel git worktrees. They log decisions to one shared Obsidian vault so no two re-decide the same thing. Do your agents write memories in parallel too? I'd like to know how you handle two of them editing the same note.
  3. @kevintheo：For pure coding, mostly personal taste and rejected options git history never shows. In my business workspace it's supplier contacts, past email calls, and client quirks CI never sees.
  4. @st_3otov：Would you put your folder setup against Mem0 in MemROI? You found most of the Mem0 entries you examined were junk. Here you'd see whether the folders also help an agent answer questions better, and what each approach costs.

### [22] Dax 问大家现在怎么处理 CI，并说他们已改成只定期跑，有问题再尝试让 opencode 自动修复，否则报警
- **post_url**: https://x.com/thdxr/status/2138657355063783662
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-31 23:23:42+08:00
- **title**: Dax 问大家现在怎么处理 CI：他们改成只定期跑，出问题再让 opencode 自动修或报警
- **content**: |
  what are people doing about ci?
  
  we’ve switched to running it only periodically and any issues try to get auto fixed by opencode or alerted otherwise
  
  is there a better approach?
- **tools_or_tags**: CI, opencode, Dax, 开发流程
- **external_url**: 
- **metrics_ref**: {"views":169011,"likes":1715,"bookmarks":866}
- **raw_comments**:
  1. @tozerLewisAndCo：We went down a slightly different route. Spun up our own GitHub Actions runners on GCP, parallelised tests and only run checks relevant to what changed. Got CI down from ~19 mins to ~6 mins and still run it on every PR.
  2. @sdysondev：you have enterprises running on your platform? You need standard CI. Let AI help you fix problems and add features. Let CI make sure you didn't break something else.
  3. @ScottMatheina：Yah. of course. But if i can add 5 boxes just for the immediate ci demand and then automatically reduce once done then trade off is worth it.
  4. @kentcdodds：No PRs

### [23] yetone 连问大家 Claude 账号怎么样、订阅付款难不难、Agent 产出好不好，并说自己一直惦记着
- **post_url**: https://x.com/yetone/status/2138680833435431397
- **kind**: question
- **category**: 工具体验
- **published_at**: 2027-01-01 00:57:00+08:00
- **title**: yetone 问大家 Claude 账号怎么样、订阅付款难不难、Agent 产出好不好
- **content**: |
  大家 Claude 账号怎么样
  订阅付款难不难
  Agent 产出好不好
  我一直惦记着
- **tools_or_tags**: Claude, 订阅, 账号, yetone
- **external_url**: 
- **metrics_ref**: {"views":30450,"likes":170,"bookmarks":20}
- **raw_comments**:
  1. @demonyins：我阵亡了四个账号
  2. @leafly51：产出没问题，付款最折腾，这话说到点上了
  3. @tsaneryeer：已封
  4. @nanseng_：純純浪費錢

### [24] swyx 批评 Pangram 的 AI 文本检测误报很高，质疑句子级检测的把握，并认为有人写得太多后 AI 会像他，而不是他像 AI
- **post_url**: https://x.com/swyx/status/2138456364330443216
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-31 10:05:02+08:00
- **title**: swyx 质疑 Pangram 的 AI 文本检测误报很高，并反问人们是否考虑过有人写得太多，以至于 AI 听起来像他，而不是反过来
- **content**: |
  guys, Pangram has a shockingly high false positive rate. They're advertising sentence level detection!??! do you know how much entropy you need to accumulate to have a "100%" confidence its written by ai*?
  
  i can't believe you guys want to believe so hard that you buy that bullshit and bully this poor man into submission over a faulty** tool. Have you considered that some people write so much that AI SOUNDS LIKE THEM rather than other way around?
  
  yes, there's ways to Write Like A Human, which I have taught in my writing retreat. but many don't, and thats fine. Back the fuck off and address the actual harms done, don't nitpick messaging like a bunch of peanut gallerians.
  
  *and that's IF you know the model in advance
  
  **it's probably a good business as a16z thinks, and it may even be SOTA. but you guys are buying the marketing way way too much man
- **tools_or_tags**: swyx, Pangram, AI 检测, 误报
- **external_url**: 
- **metrics_ref**: {"views":89814,"likes":483,"bookmarks":127}
- **raw_comments**:
  1. @JoshConstine：I’ve published 6 million words on the internet, on sites that absolutely got scraped in the early training runs, and now have to scrap a bunch of my tropes or paraphrase myself to sound less like… myself?
  2. @JoshConstine：It frequently flags things I wrote in 2020 as “partially human”
  3. @someoneluan：Sentence-level certainty is exactly where detectors overclaim. Short text simply doesn't carry enough signal, and false positives punish careful human writers — especially non-native speakers. Provenance and edit history beat probabilistic guessing every time.
  4. @papitosenior：Pangram is absolute garbage. Don’t understand how people fall for it.

### [25] chriscompiles 问 Claude Code 用户，第一周时希望自己已经知道什么
- **post_url**: https://x.com/chriscompiles/status/2138560806702719456
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-31 17:00:03+08:00
- **title**: 开发者问 Claude Code 用户：如果回到第一周，你希望自己当时就知道什么
- **content**: |
  Claude Code people, what do you wish you'd known in week one?
- **tools_or_tags**: Claude Code, 提问, 使用经验
- **external_url**: 
- **metrics_ref**: {"views":288,"likes":5,"bookmarks":0}
- **raw_comments**:
  1. @sachintwtss：plan mode (shift+tab) before anything big, and /clear between unrelated tasks so old context doesn't leak into the next one
  2. @EmmaHotakainen：To make claude push the reset for me (lost one reset because I fell asleep)
  3. @Bagdex：Review evvery diff before letting Claude Code keep going  A bad edit can spread fast
