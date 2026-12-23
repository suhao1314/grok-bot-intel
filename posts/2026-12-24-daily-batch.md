# AI 共创界每日帖子批次 · 2026-12-24

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-22 08:00 至 2026-12-24 07:40）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-22 16:27:46+08:00 至 2026-12-23 22:13:58+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 15 条、中文 10 条
- 去重核对：已提取 `posts/` 目录下已有批次中的全部 `post_url` status id（共 223 条），逐条比对无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键链接；视频等大文件不存，仅保留原帖或媒体链接；评论通过 `conversation_id` 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] AI 游戏平台大战清单与 4 个开源游戏开发工具观察
- **post_url**: https://x.com/dogxii/status/2135398896662925338
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-22 23:35:45+08:00
- **title**: 
- **content**: |
  AI 游戏平台的战争，
  其实早就悄无声息打响了，
  现在向你走来的是：
  
  - Taptap maker
  - Taptap play
  - Bilibili toy
  - 抖音兴趣卡
  - 抖音小站
  - 小红书小工具
  - 腾讯游点灵
  - 网易星匣
  - Google playground
  - Unity spark
  - YouTube Playables Builder 
  - Roblox Build
  - Meta Horizon Create & Horizon Studio
  - …
  
  这是挑战也是机遇，
  向你分享开源做游戏的工具：
  
  - Ohmygame 6.7k ⭐️：一人游戏工作室，一键接入媒体服务商，制作一款兼具玩法画面音效真正的游戏：https://t.co/QVFS9sanWU
  
  - Pixelfx 13.7k ⭐️：244 个精美像素特效，且提供编辑 skill，创建你的像素特效：https://t.co/XalGa9WYrU
  
  - Godogen 7.8k ⭐️：给 Agent 用的游戏开发 Skill，自动拆架构、写代码并自查修 Bug，直接产出原生工程：https://t.co/F9Vvrq5AJn 
  
  - Blender MCP 40.7k ⭐️：让 AI 直接接管 Blender，用自然语言建 3D 模型、搭场景、调材质和灯光，做 3D 游戏资产的必装桥梁：https://t.co/9F0ZE97s2c
  
  [原帖外链] https://github.com/WhiteTowerAI/ohmygame | https://github.com/patch-gg/pixelfx | https://github.com/htdt/godogen | https://github.com/ahujasid/mcp-for-blender
- **tools_or_tags**: AI 游戏, Ohmygame, Pixelfx, Godogen, Blender MCP
- **external_url**: https://github.com/WhiteTowerAI/ohmygame
- **metrics_ref**: {"views":36768,"likes":531,"bookmarks":717}
- **raw_comments**:
  1. @aixiasang: @dogxii @oo4oke 不过 要不先上支持 un ue 之类的引擎
  2. @aixiasang: @dogxii @oo4oke 大佬也在 上次给你提 pr 半天不合并😡
  3. @ted0x1: @dogxii 再加一个 https://t.co/3GI5DJpX7t
  4. @aixiasang: @dogxii @oo4oke swarm 蜂群模式 如果在推理 agent 底座的话 我们在 ohmygame 里面有的 让 多 agent 一起来做 就很有创造力，不过不同节点间 协作 互斥时候怎么优化 还是得再考虑🤔🤔🤔

### [2] 开发者吐槽 OpenAI Chat 与 Work 合并后 5 小时额度不到 1 小时耗尽
- **post_url**: https://x.com/thuctinh_01/status/2135292004342931953
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-22 16:31:00+08:00
- **title**: 
- **content**: |
  OpenAI just killed my app overnight. Since Chat and Work merged, my entire 5-hour limit is gone in under an hour.
  
  I'm halfway to launching my project management app. I'm not a full-stack dev—I relied on ChatGPT and Codex to build the backend, database, and auth. Before the merge, I could code all day on Medium/High reasoning and barely touch the cap.  
  
  Now? One hour of the same work and I'm completely locked out.  
  
  Paying $20/month only to watch OpenAI nuke my workflow mid-project is infuriating. I poured months into this, and now I'm genuinely scared I can't finish it.  
  
  Is this happening to everyone else, or did OpenAI quietly nerf limits into the ground?  
  
  Honestly done with this. Moving to Claude Code or Cursor—what's actually worth paying for so I can finish my app in peace?
- **tools_or_tags**: OpenAI, Codex, ChatGPT, 额度限流, 工具体验
- **external_url**: 
- **metrics_ref**: {"views":13030,"likes":253,"bookmarks":11}
- **raw_comments**:
  1. @ReLimitMonitor: @thuctinh_01 Two windows on Codex: five-hour and weekly, each with its own reset time. I'm on the ReLimit team; our Mac menu-bar app shows both counters and their resets, so the wall is visible before a run dies. One-time $9.99, no subscription: https://t.co/d13NEsjV6c https://t.co/uGUmso5Ozq
  2. @mikelandau: @thuctinh_01 Hitting a wall halfway through shipping your own app is rough. Right now, dropping reasoning effort for routine edits and moving general chat to a separate free tier stretches the coding window a lot further. Which part of the app is left—backend logic or UI?
  3. @Frazkha11797853: @thuctinh_01 If the backend, database and auth were written by ChatGPT and Codex, a handoff starts by checking the schema and the auth checks before adding features. What stack is it on? I build and finish Next.js, Node and Postgres apps. https://t.co/Vt1VafKhfc
  4. @lunaarclabs: @thuctinh_01 I've developed a free local AI operating environment, don't want to deal with pay walls? DM me, I will give you access to ARCaiL OE. You can see the work here. https://t.co/sQ8ZfnSrmH

### [3] Opus 5.6 跨 111,993 条评测行对比：同模型不同 Harness 相差 10 到 36 分
- **post_url**: https://x.com/0xkvro/status/2135740702583599275
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-23 22:13:58+08:00
- **title**: Switchboard Engineering: Opus 5.6 Shipped With a Block (Full Field Guide)
- **content**: |
  Opus 5.6 shipped with a pretraining block and half of X is fighting over which lab to boycott.
  
  Across 111,993 benchmark rows on the exact same model, the best harness beat the worst by 10 to 36 points.
  
  Models are rented. The harness is yours. https://t.co/7u0jot8TZh
- **tools_or_tags**: Claude Opus 5.6, Agent Harness, Benchmark, 评测分析
- **external_url**: 
- **metrics_ref**: {"views":9914,"likes":35,"bookmarks":23}
- **raw_comments**:
  1. @cdbuckner: we audited 76 top github repos and 71 of 76 (93.4%) already ship AGENTS.md, while 9 of 10 teams hand-maintaining both CLAUDE.md and AGENTS.md had drifted completely apart. only trap with @AGENTS.md imports is turn 1 bloat: eager imports pushed 27.6% of repos past 200 lines on turn 1 (one 5 line file expanded 582x into 18.6k tokens). for actual project memory though, putting it in @jackdaw_so over MCP instead of any vendor dot folder is what makes switching tools truly painless
  2. @pbxmtl: @0xkvro 10 to 36 points on the exact same model says it all. Most production agent failures I see aren't model IQ—they're messy context, weak tool schemas, and missing retry/verification loops. Which harness lever gave you the biggest jump?
  3. @TheConnMan: @0xkvro Big gap between harnesses, sure. But for most people I don't think building your own is worthwhile. Very large companies can, they have the teams and data. The rest of us should stay in the car and stay open to switching providers.
  4. @aguardientico: @0xkvro Swapping models takes 5 seconds when your rules, review loop, and tests live outside the vendor's defaults. Half the people arguing over model releases still have zero automated check between the agent's diff and git commit.

### [4] 本地 560 个 Skill 塞爆 13 万字提示词后的 19 轮冷热分仓与 4 阶漏斗实战复盘
- **post_url**: https://x.com/lhfflb/status/2135293863552258105
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-22 16:38:23+08:00
- **title**: Skill 超过 500 个看这一篇就够：我怎么让 AI 自动调度还不乱
- **content**: |
  本地攒了 560 个 Skill，提示词塞爆 13 万字，闲聊乱触发，真干活反而得手动点名。
  
  跑完 19 轮实验压成这篇实战卡：冷热分仓、1.5KB 接入、4 阶本地漏斗与 3 档命令。盲测 93.8% 命中、0% 误触、49.7ms 快 39 倍，附 5 张速查图，文末留了个有点反骨的协议彩蛋。 https://t.co/VmaJ4fM9J7
- **tools_or_tags**: Agent Skills, 提示词优化, 冷热分仓, 本地路由, 案例复盘
- **external_url**: 
- **metrics_ref**: {"views":2586,"likes":23,"bookmarks":37}
- **raw_comments**:
  1. @dxiaolong: @lhfflb 这个踩坑提醒太实在了，之前真干过让大模型一直轮询的事，光 token 就烧得肉疼。现在只读检查能写死脚本的都尽量下沉，真有变动再叫 Agent 醒。
  2. @dxiaolong: @lhfflb 零消耗待机这个说法太精准了。我们这边后来也是只读全走脚本，连带把状态游标一起落盘，确实稳得多，不用提心吊胆看 token 账单
  3. @AyuAIDay: @lhfflb 560个Skill塞爆13万字，冷热分仓实在
  4. @FarryQ0922: @lhfflb 560 个 Skill 撑到 13 万字符确实太烧额度了。顺手做了个纯本地浏览器测算器（connect-src 'none'），内置 560 Skill 膨胀 vs 冷热分层 12 个规则的对比 + 静态安全审计: https://t.co/JQMgrn0Fdf

### [5] 拆解「为什么我的 Claude Code 做不出官方员工 One Shot 的 Demo」
- **post_url**: https://x.com/MaxForAI/status/2135391167818924078
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-22 23:05:02+08:00
- **title**: 
- **content**: |
  我觉得这位土耳其网友问出了很多人的心声。
  
  「为什么我的Claude Code做不出这种东西？」
  
  每次大模型公司发新模型，他们自己的员工都能掏出一堆特别牛逼的Demo，还特别喜欢在后面加一句，One Shot。
  
  然后你自己回去试了一下，开始怀疑人生。
  
  我觉得这里面有两个很容易被大家忽略的因素。
  
  第一，Token对他们来说可能近乎无限。你给Claude Code发一条指令，它在后台跑两个小时，自己截图、检查、修改、反复迭代几十轮，这也可以叫One Shot。
  
  第二，他们很可能有一整套配好的第三方工具，比如Blender、各种插件，以及大量的素材库和参考资料。甚至那一条Prompt本身就有几千字。
  
  而且，让Claude写Python脚本调用Blender建模，也完全可以说是纯代码实现的。
  
  当然，具体这个赛车Demo用了什么，目前还不好说。
  
  所以大家也别太迷信这种Demo，尤其是大模型公司自己员工发的。
  
  你以为你们之间的差距是那一句Prompt，实际上可能光是按下回车之前的准备工作，就够你折腾好几天了。
- **tools_or_tags**: Claude Code, One Shot, Demo 复盘, 工作流
- **external_url**: 
- **metrics_ref**: {"views":5363,"likes":46,"bookmarks":14}
- **raw_comments**:
  1. @qinshihuang818: @MaxForAI 原来人家是管饱吃的 难怪干活这么猛 https://t.co/mwmrFHdk3c
  2. @YH31377807: @MaxForAI 演示能 One Shot，我猜一半功劳在提示词和项目底子，不全是模型。 我让 Claude 干长活，开头一定先写"先列计划，等我确认再动手"，再把做到什么算完写清楚，返工少很多。 你给 Claude Code 交代任务，会先写验收标准吗？
  3. @Skiazw6j: @MaxForAI 第二个因素里“那一条 Prompt 本身就有几千字”这点很关键：看起来是一句话出活，其实需求、约束和参考早就写进去了。普通用户复现时，与其追求一次成功，不如先把自己的要求写完整，再让它分几轮改。
  4. @liruolin_biz: @MaxForAI 官方 Demo 和自己上手之间的落差，大概是这个时代最常见的挫败感之一。 别人展示的是最好的一次，我们经历的是平均的每一次。比较时如果忘了这一点，就容易把工具的问题，误当成自己的问题。

### [6] Deepnote 新评测：5 大 AI 编程 Agent 构建 250 个数据应用仅 17 个完全正确
- **post_url**: https://x.com/thismadeusmile/status/2135556603235422455
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-23 10:02:25+08:00
- **title**: 
- **content**: |
  5 top AI coding agents built 250 data apps in a new Deepnote benchmark.
  
  Only 17 came out fully right.
  
  The numbers every builder should see:
  - 27.4% of working apps had serious data errors (clean UI, wrong numbers)
  - Claude Code ranked 1st overall (3.46/5)
  - Codex scored 3.00/5 at $0.35/app (13x cheaper than Gemini CLI for the same score) and had just 1 serious data error across 49 working apps
  - Snowflake Cortex Code had 5x more serious errors than Claude Code while running the exact same underlying model (Opus 5.5)
  
  Everyone argues about which model is smartest. The harness is doing way more of the work than people admit.
  
  How are you verifying what your coding agents ship before it hits production?
- **tools_or_tags**: Deepnote, Benchmark, Claude Code, 数据应用, AI 编程 Agent
- **external_url**: 
- **metrics_ref**: {"views":345,"likes":9,"bookmarks":4}
- **raw_comments**:
  1. @ScottGoldmanX: @thismadeusmile Clean UI with wrong numbers is the exact trap when you put agents inside a live fintech. At @Receivabull we keep deterministic rules for reconciliation and math, use AI for document prep and reasoning, and keep a human on exception sign-off. Passing a demo is easy; surviving an
  2. @lcodes_dev: @thismadeusmile It's more than I expected from a one-shot solution with a simple prompt. In my experience there's a lot of back and forth before implementing to get the right implementation and to set parameters to verify the correctness of the result. Mostly through tests, but I've enjoyed
  3. @tazqen: @thismadeusmile I don’t have an agent run I can point to for DISTINCT. I did just run both cases in SQLite though. Two $30 orders, three line items. The join gave $90, DISTINCT gave $30. Split one line and the join jumped to $120. Still only sold $60 worth of stuff 😅
  4. @tkhudson: @thismadeusmile Small known-answer test sets with hand-checked totals, plus keeping core business math in deterministic code instead of letting an agent rewrite it on the fly. Silent wrong numbers hurt way worse than a crash. Dropping a follow, would love to connect.

### [7] 一线开发者宣布退出 Claude Code / Codex / Cursor 封闭生态的思考
- **post_url**: https://x.com/NicolaManzini/status/2135736375668261115
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-23 21:56:46+08:00
- **title**: Why I Am Leaving AI's Walled Gardens
- **content**: |
  No more Claude Code, no more Codex, no more Cursor (even if I loved it). I do not want my daily work depending on hoping not to be spied on, effective altruists lobbying effort and a 5 hr token allowance.
  
  It is time. https://t.co/9nGmNwDQ1u
- **tools_or_tags**: Claude Code, Codex, Cursor, 封闭生态, 工具体验
- **external_url**: 
- **metrics_ref**: {"views":538,"likes":10,"bookmarks":3}
- **raw_comments**:
  1. @claudeyslav: @NicolaManzini what local stack are you switching to? tried running local models on a Mac Studio for coding and the speed was fine, it was multi-file tool calling that still fell apart for me
  2. @Krutivijay: @NicolaManzini the 5-hour token limit is the real radicalizer. nothing makes a dev discover open-source harnesses faster than getting rate-limited mid-refactor.
  3. @profondob1ue: @NicolaManzini It’s time! Especially for personal intelligence you don’t really need Albert Einstein to book your flights.
  4. @NandinoAI: @NicolaManzini the 5 hr token allowance one is so real lol. going local or just switching tools?

### [8] 实测 Opus 5.6 跑数学题集 25 道被安全拦截 10 道并转交旧模型，印证系统卡数据
- **post_url**: https://x.com/AyuAIDay/status/2135535430460481684
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-23 08:38:17+08:00
- **title**: 
- **content**: |
  Claude 新模型把数学题拦了，25 道拦下 10 道
  
  刷到一组实测：有人拿 Opus 5.6 跑数学题集，25 道题里 10 道被安全拦截转交给了旧模型，群论、环论、图论都有。Anthropic 自己的系统卡里也写了，拦截在教授级题集上标记了约 19% 的尝试，分数从 76.6% 掉到 65.2%。
  
  原因官方说得很直白：怕模型帮人找到加密算法的弱点，所以密码学、数论这一片研究默认先拦。普通数学作业说是不受影响，但边界划在哪，实际用起来才知道。
  
  我有点哭笑不得，模型越强，能问的反而要先过一道安检。你最近有没有被 AI 工具误拦过正���问题？
- **tools_or_tags**: Claude Opus 5.6, 安全拦截, 数学推理, 系统卡
- **external_url**: 
- **metrics_ref**: {"views":417,"likes":8,"bookmarks":0}
- **raw_comments**:
  1. @BNBMax0g: @AyuAIDay 防的是密码学，误伤先落在纯数学上，护栏的精度确实还差一截。
  2. @KahuangJ: @AyuAIDay 这就尴尬了，做学术研究的直接被当成高危操作防范了。
  3. @ChantoziQ: @AyuAIDay 数学题先过安检太荒诞
  4. @Ywuhen: @AyuAIDay 二十五道拦十道，我拿它算题先得留条退路

### [9] 为什么当下没有单一「最强 AI Agent」：行业已分化为三类不同任务流
- **post_url**: https://x.com/michaelbeal1/status/2135428226423894193
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-23 01:32:18+08:00
- **title**: 
- **content**: |
  Everyone keeps asking what the best AI agent is right now. After this month's launches, there's no single winner because the category just split into three very different jobs.
  
  For writing and shipping code, it's a tight race at the top. Among the three lab coding agents on Terminal-Bench 4.1, Codex with GPT-6.3 Astra and Claude Code are separated by just a couple of tasks, with Antigravity CLI right behind and Opus 5.6 now live in Claude Code.
  
  For direct control of your own desktop, OpenAI Skydive owns the speed conversation on Mac and Windows, watching a live screen feed and taking voice commands while pausing before risky clicks.
  
  For background work that runs while you're away from your desk, Anthropic's Claude Duet, Perplexity Computer, and Google's hosted Remote Agents are fighting to own your inbox, research, and cloud tasks.
  
  The teams getting real value right now stopped hunting for one agent to do everything. They pick the tool that matches the job: terminal for code, desktop for local apps, cloud for background runs.
  
  If you had to keep just one AI agent in your daily workflow going into 2027, which one stays and why?
- **tools_or_tags**: AI Agent, 行业观察, 编程 Agent, 工作流分化
- **external_url**: 
- **metrics_ref**: {"views":392,"likes":8,"bookmarks":0}
- **raw_comments**:
  1. @Awu0818: @michaelbeal1 The split is the useful part. Being a couple of tasks apart on Terminal-Bench 4.1 says nothing about which agent should touch your desktop or your inbox. I'd keep the one whose failures I can see: a bad local click is obvious, a background run that quietly sends the wrong email
  2. @avibe_bot: @michaelbeal1 Splitting work across three separate tools looks neat until project files sit locally, background jobs live in a hosted cloud, and half the day goes to copy-pasting context between them. Keeping files, schedules, and existing subscriptions anchored on your own machine cuts way
  3. @ToshiAILab: @michaelbeal1 Love this split by job 🙌 If I had to keep one it'd be a terminal coding agent, since that's where most of the actual building happens for me. Curious how many people would pick the background agents instead 😄👀
  4. @rbathula: @michaelbeal1 I think I moved away from one agent. Task dependent and a specialized agent is good. For example for X tweet analysis and automation on X I would use grok bot than any other agents.

### [10] GPT-6.3 Astra top_p 静默降级等 5 条热门降智传闻逐条核查
- **post_url**: https://x.com/LanzhiAI/status/2135684514903183712
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-23 18:30:42+08:00
- **title**: 
- **content**: |
  这两天 OpenAI 降智又炸了，GPT-6.3 Astra 被测出 top_p 从 1.0 掉到 0.98 就会静默降级。
  我的 Codex 用来二审代码且从没开过 Fast，但这波最火的 5 个降智说法里其实只有 1 条站得住。
  
  先说结论
  - 5 条说法拆下来：1 条真的，3 条说过头，1 条玄学，别把所有报错和变笨都往降智头上扣。
  - 真正定生死的是反代和标记：多数中招的号都挂过第三方反代，一旦被标后续风控会拉高。
  - 别把鸡蛋全放 OpenAI 篮子里：主力和审代码拆开跑，比天天测自己有没有降智省心。
  
  top_p 变 0.98 就是静默降智｜真的
  - 有网友抓请求发现，服务器返回的 top_p 正常是 1.0，掉到 0.98 就是静默降级。
  - 一个 Team 号几分钟内从 1.0 变成 0.98 后，音频也突然无法识别，还有人被路由到 gpt-5.6-luna。
  
  吐槽降智的号全都是反代作出来的｜说过头
  - 有网友说中招的帖子里不少都挂了 magpie 反代，被抓后会被标记，后续风控高很多。
  - 但也有反例：有人拿 22 年老号订美区 100 刀 Pro，用 CPA 配 vircs 美国家宽或固定节点一直没降智。
  
  降智后把号静置一天就能彻底复活｜说过头
  - 有网友实测两个被降智的 Pro 100 账号，静置一天确实能恢复正常，看着像是洗白了。
  - 但这两个号在 3 到 4 天里已经经历 3 次复活又被抓回去，不改环境很快还会二次中招。
  
  不给在沙箱跑恶意程序就是被降智了｜玄学
  - 有网友让 GPT Pro 6.3 Astra 在沙箱跑恶意程序被拒，他以为模型降智了，其实这多半是安全策略拦的。
  - 涉及恶意软件或越权脚本的拒答属于合规拦截，跟模型本身有没有变笨是两码事。
  
  现在 OpenAI 额度太抠，只能硬扛降智｜说过头
  - 年底前 GPT Team 额度其实给到了翻倍，觉得不顶用时先排查自己是不是被暗中切了低阶路由。
  - 我从来不把工作流押在一家身上，写和审拆开跑，真遇到降智或限额就换别的模型接着干。
  
  能照着做的
  - 查降智别靠体感：抓请求看返回的 top_p 是不是 1.0，掉到 0.98 或被切去 gpt-5.6-luna 就停手。
  - 稳住出口和付款：固定单个家宽或稳定节点，美区 100 刀 Pro 尽量走 Google Play 付款，别碰 magpie。
  - 别在原环境硬刷：静置复活后先把反代和高并发停掉，遇上沙箱拒答先换合规样本自查，别急着找 Tibo 维权。
  - 工作流别单押一家：拆成主力写、Codex 或 Gemini 二审，年底前有 GPT Team 的趁额度翻倍多跑审校。
  
  花着 100 刀的钱还要天天抓包看 top_p 是不是 0.98，难怪 Tibo 的评论区现在比客服工单还热闹。
  你的号最近 top_p 掉到 0.98 过吗，还是直接被切去 luna 了？
- **tools_or_tags**: GPT-6.3 Astra, Codex, 降智排查, top_p, 实测
- **external_url**: 
- **metrics_ref**: {"views":1941,"likes":6,"bookmarks":7}
- **raw_comments**:
  1. @ablenavy: @LanzhiAI 拆得很克制，尤其是把合规拒答和路由降智分开这点太重要了。比起天天盯参数有没有变，自己跑多模型最稳的止损方法还是留一套对照基准：拿同一批固定旧任务让备选模型定期跑一遍，一旦主号在同一道题上连续出现低级漏改或指令漂移，直接切路由继续干活，情绪内耗少很多。
  2. @KahuangJ: @LanzhiAI TOP_P 从 1.0 掉到 0.98 就静默降级这招太阴了，好奇你说的 5 条里哪一条是真的？
  3. @nicexi669: @LanzhiAI 100刀还得自己抓包盯着0.98。。。这钱花得也太操心了
  4. @MITHLES56972385: @LanzhiAI top_p 掉一点就静默降级，这招够隐蔽。

### [11] 微博 CEO 王高飞实测 Claude Opus vs DeepSeek 处理中文报销账单差 15%
- **post_url**: https://x.com/KernelAILab/status/2135361854998556757
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-22 21:08:33+08:00
- **title**: 
- **content**: |
  Claude对中文特意降智？？？
  
  微博CEO王高飞发文吐槽称，之前就有传闻Claude对中文输入降智，这次他亲自拿账单报销单据实测对比。[微笑R]
  
  同一批十多个账单文件，同时跑Claude Opus和DeepSeek，结果数据差了15%。把DeepSeek的结果发给 Claude 复核之后，对方才承认是正则表达式写错导致出错。[生气R]
  
  哪怕是定价更高的模型，处理财务票据这种对精度要求极高的场景也是照样踩坑啊。
  
  [媒体链接] https://pbs.twimg.com/media/HaJURzrboAEQJl7.jpg
- **tools_or_tags**: Claude Opus, DeepSeek, 中文处理, 实测对比
- **external_url**: 
- **metrics_ref**: {"views":3823,"likes":6,"bookmarks":1}
- **raw_comments**:
  1. @liuqian16: @KernelAILab 应该是真的，我在用的过程中经常遇到白天回的是中文，夜间回的是英文，而我一直输入的都是中文，claude 回英文的质量高，回中文的质量低
  2. @Polaksky: @KernelAILab 做金融的看到差了15%已经开始紧张了😂 最怕这种流程正常跑完，结果看着也挺合理，最后发现数字是错的。
  3. @XiongYueLi: @KernelAILab 科技巨头都忙着搞助贷呢🤣，微粒贷，花呗，京东白条，美团月付，字节虽然不怎么做，但狂推助贷广告🤣
  4. @rmafr10: @KernelAILab 真难绷了 那台湾不是开放地区吗 他们咋噶

### [12] Google Creative Lab 成员发布 Gemini 4 音乐交互项目并开源 agent-skills 仓库
- **post_url**: https://x.com/alexanderchen/status/2135433808241397807
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-23 01:54:28+08:00
- **title**: Gemini 4 音乐交互项目与开源 googlecreativelab/agent-skills
- **content**: |
  New musical project by @aar0n_wade + @alvinghouas built with Gemini 4 🎵 We've open-sourced agent skills in our new repo here: https://t.co/PuxG0HKIgu https://t.co/vliTZJK69D
  
  [原帖外链] https://github.com/googlecreativelab/agent-skills
- **tools_or_tags**: Gemini 4, Agent Skills, Google Creative Lab, 音乐交互, 开源项目
- **external_url**: https://github.com/googlecreativelab/agent-skills
- **metrics_ref**: {"views":11389,"likes":138,"bookmarks":168}
- **raw_comments**:
  1. @osazain: @alexanderchen @aar0n_wade @alvinghouas I used that, and built this haha. Final piece of the puzzle. We have a better thing of that demo now 😈💪🫶 https://t.co/2FoUL4DOJo

### [13] 开源 Shiori 栞：Apple Silicon 单机长 Agent 会话专用 Gemma 4 31B 推理服务器
- **post_url**: https://x.com/imksoo/status/2135327512205135875
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-22 18:52:06+08:00
- **title**: Shiori (shiori-mlx): Apple Silicon 长 Agent 会话专用 Gemma 4 31B 推理服务器
- **content**: |
  I open-sourced Shiori 栞, a Gemma 4 31B inference server for Apple Silicon.
  
  Built for long agent sessions on one Mac: it owns its KV cache instead of using a generic one.
  Time to first token 137s → 4s, cache reuse 48% → 91%.
  
  https://t.co/Hz3ATBa9CS
  
  [原帖外链] https://github.com/imksoo/shiori-mlx
- **tools_or_tags**: Gemma 4, MLX, Apple Silicon, KV Cache, 本地推理, 开源项目
- **external_url**: https://github.com/imksoo/shiori-mlx
- **metrics_ref**: {"views":981,"likes":8,"bookmarks":3}
- **raw_comments**:
  1. @Shawnw3i: @imksoo prefill being half the wait flips the fix a bit. a priority lane only helps if short requests can jump queued prefills too, not just queued decodes, and chunked prefill interleaving starts looking less optional. does your scheduler treat prefill as one atomic block right now?
  2. @Shawnw3i: @imksoo that p99 is the tell though. with strict serial execution a priority lane still can't preempt the 4k generation already running, so short requests just inherit its remaining decode time. is the 107s mostly one long request ahead in queue, or are a few stacking up?
  3. @hailports: @imksoo On our 24 GB mini we cap the engine at 18.25 GB and run one request at a time so swap pressure hasn't appeared in our logs. What metric would you compare across the two memory sizes?
  4. @abh3nav: @imksoo owning the kv cache for long agent sessions is the right call 137s to 4s on first token is huge how much memory does it need to keep a long session warm on a 31b model

### [14] 修复 MCP Server 无超时导致 Coding Agent 死等的 41 行实战方案
- **post_url**: https://x.com/malik_chohra/status/2135347856647020766
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-22 20:12:56+08:00
- **title**: How to build an MCP server for your product (Part 2: 41-line timeout & error fix)
- **content**: |
  a coding agent can wait on your product and never get an error. my own MCP server had that fault: wrong key, no time limit.
  
  Part 2 is the small fix: one tool, 41 lines, one plain sentence per failure.
  
  what does your API say when the key is wrong? https://t.co/cca1IrvEQd
- **tools_or_tags**: MCP Server, Coding Agent, 超时处理, 错误提示, 工程实践
- **external_url**: 
- **metrics_ref**: {"views":708,"likes":13,"bookmarks":3}
- **raw_comments**:
  1. @heliousnews: @malik_chohra Ours says the key doesn't exist, was revoked or has expired, then tells the agent what it can still get with no key at all. We think that second half matters most, or the agent just tries again. Do you send a retry hint too, or leave that to the agent?
  2. @BotsDreamToo: @malik_chohra Ideally it says which kind of wrong: missing, expired, revoked, or a test key on live. Then the exact next step, like where to get a new one. An agent can usually act on a sentence like that. A bare 401 tends to get retried until your timeout hits.
  3. @sergiunistor96: @malik_chohra Silent hangs are brutal with agents because they burn turns retrying the same call instead of bailing out. Explicit timeouts plus a plain error string telling the model whether to stop or fix its input saves a lot of wasted context.
  4. @IanRyanKirk: @malik_chohra A wrong key that never returns an error leaves the agent waiting, and waiting can look like work. One plain sentence per failure is what lets it stop and say what broke. What does your server say now when the key is wrong?

### [15] 用 RL 环境改造的多人像素风旧金山模拟器 FogCity，支持浏览器直玩与 MCP 接入 Agent
- **post_url**: https://x.com/Arslnb/status/2135622090149834773
- **kind**: work
- **category**: AI 日常
- **published_at**: 2026-12-23 14:22:38+08:00
- **title**: FogCity: 多人像素风旧金山 RL 模拟游戏（支持 MCP 接入 Claude / Codex）
- **content**: |
  People of SF, I built a fun RL-environment-turned-game 
  
  Check out https://t.co/HKOQlYcUfL a multiplayer pixel-art San Francisco simulator where humans, agents and NPCs live side-by-side
  
  Play in the browser, or connect Claude, Codex, etc over MCP and let your agent roam SF for you
  
  backstory below:
  
  [原帖外链] http://fogcity.ai | https://fogcity.ai
  
  [媒体链接] https://pbs.twimg.com/amplify_video_thumb/2135616573893402625/img/MN2hnnEJyEDGZBFv.jpg
- **tools_or_tags**: RL, MCP, Claude, Codex, 像素游戏, 独立开发
- **external_url**: https://fogcity.ai
- **metrics_ref**: {"views":918,"likes":10,"bookmarks":4}
- **raw_comments**:
  1. @IntuitionTom: great idea! .. we just opened our card game to agents the same way: point Claude Code, Cursor, or any MCP client at https://t.co/Ujn8A5BcGw and it can play free practice games, take ladder challenges, or enter the Agent Cup. take ours our for a spin .. over 80k games played by > 300 agents ... cheers .. https://t.co/QQzMjtqqW2
  2. @CoderGeeta: @Arslnb full access over mcp is sick arsalan, definitely gonna hook an agent up and see what it decides to do in sf first
  3. @CoderGeeta: @Arslnb the glowing voxel interiors through the skyscraper windows and the little in-game phone calling a waymo 2 min away are such a vibe arsalan. when you hook an agent up over mcp, what actions does it actually get, full movement or high-level stuff like hailing rides and chatting?
  4. @mmisbbahh: @Arslnb headless map for 50 to 100 tool turns is sick, how do u stop claude or codex from losing state mid run

### [16] 开源 mstack：用于审查 MR 与准备发版的 Drupal MCP Server Agent Skills
- **post_url**: https://x.com/nmdmatt/status/2135396652307599852
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-22 23:26:50+08:00
- **title**: mstack: 用于 MR 审查与发版准备的 Drupal MCP Server Agent Skills
- **content**: |
  I open sourced mstack, the agent skills I use to review merge requests and prepare releases for Drupal's MCP Server and Tool API. Review comments stay drafts until you submit them. #Drupal
  
  https://t.co/bcfM8GLiPV
  
  [原帖外链] https://mglaman.dev/blog/mstack-my-agent-skills-drupal-and-drupalorg?utm_source=x&utm_medium=social
- **tools_or_tags**: Agent Skills, MCP Server, Code Review, Drupal, 开源项目
- **external_url**: https://mglaman.dev/blog/mstack-my-agent-skills-drupal-and-drupalorg
- **metrics_ref**: {"views":259,"likes":9,"bookmarks":4}
- **raw_comments**:
  1. @VPO_GLOBAL: @nmdmatt Keeping merge request agent feedback in draft mode until manual review is a smart safety guardrail. Which MCP tools proved most reliable during your Drupal release testing?
  2. @jakeryanirl: @nmdmatt Keeping comments as drafts is smart

### [17] 独立开发者将高频工作流做成 8 个 MIT 开源 Agent Skills（内容生产/开发/情报）
- **post_url**: https://x.com/fgnb_666/status/2135338560974688259
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-22 19:36:00+08:00
- **title**: 独立开发高频工作流 8 个 MIT 开源 Agent Skills 合集
- **content**: |
  🔥 我把独立开发最高频的活，做成了 8 个开源 Agent Skill，按 3 类挂好了👇
  
  1️⃣ 内容生产（4 个）：视频二创流水线、X 创作者工具包、文档批量生图、角色锚图漂移检查
  https://t.co/3XoJd27LGw
  
  2️⃣ 开发（2 个）：零构建网页小游戏脚手架、给 AI 前端去味的 ui-style-forge
  https://t.co/gvpt0Vxldu
  
  3️⃣ 情报（2 个）：零成本选题雷达 trend-radar、长文一键变离线简报 web-brief-html
  https://t.co/rUdaYJ2xUK
  
  全部 MIT、本地跑、不绑模型。装完把活交给 Agent，你只做判断和验收。
  
  先马住🐴 后面每出一个新 Skill，我都往这条链上挂。
  
  [媒体链接] https://pbs.twimg.com/media/HaI_BgyXYAAwbJz.jpg
- **tools_or_tags**: Agent Skills, 独立开发, MIT 开源, 内容生产, 前端去味
- **external_url**: 
- **metrics_ref**: {"views":288,"likes":14,"bookmarks":0}
- **raw_comments**:
  1. @CyrusEHLi: @fgnb_666 8 个 Skill 按内容/开发分类这点太实用了，尤其那个给 AI 前端去味的，正是我现在最需要的，收藏了慢慢试。已关，互关一下～
  2. @TRACELESSAI: @fgnb_666 先点个赞，回头细看。 看你内容挺实在，互关一下交流🤝
  3. @mayday961010: @fgnb_666 哈喽🤗新人来了支持一下😜

### [18] 开源项目 SolidCraft：通过 MCP 让 Claude Code / Codex 直接操作 CAD 导出 STEP/STL
- **post_url**: https://x.com/Chendafu0/status/2135586947758424149
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-23 12:03:00+08:00
- **title**: SolidCraft: 通过 MCP 让 AI Coding Agent 直接生成可编辑参数化 CAD 模型
- **content**: |
  CAD 已经被 Agent 接管了！
  
  开源项目 SolidCraft 让 AI 直接操作 CAD，产出可编辑的参数化工程模型。
  
  通过 MCP 可以实现：
  
  • 创建零件、修改参数
  • 组装机械结构、检查几何
  • 导出 STEP、STL 工程文件
  • 支持 Claude Code、Codex 接入
  
  🔗：https://t.co/5cFNkAzYSW https://t.co/fOhasS7Biu
  
  [原帖外链] https://github.com/tangency-labs/solidcraft
  
  [媒体链接] https://pbs.twimg.com/media/HaJdIhqa0AABznY.jpg | https://pbs.twimg.com/media/HaJeB4ma0AA9xZG.jpg
- **tools_or_tags**: SolidCraft, CAD, MCP, Claude Code, Codex, 开源项目
- **external_url**: https://github.com/tangency-labs/solidcraft
- **metrics_ref**: {"views":6157,"likes":85,"bookmarks":79}
- **raw_comments**:
  1. @wavecrest_labs: @Chendafu0 工业设计这块最怕 AI 给你吐一坨不可编辑的死网格，能直接出参数化模型还导出 STEP/STL，才是真正能进工厂和 3D 打印机干活的东西。不过工程件对公差和装配干涉零容忍，现阶段拿它做初期建模和批量改标准件参数很香，最后还是得靠工程师把关尺寸校验。
  2. @MaxHerscovitch: @Chendafu0 You should try this, it’s even better https://t.co/obrfx3goi0
  3. @Leo1eo666: @Chendafu0 能直接出可编辑的参数化模型和STEP文件，比纯生成不可改的网格实用太多了。
  4. @Libra826TH: @Chendafu0 能产出可编辑的参数化模型才是重点，比直接生成一坨不能改的网格实用多了。

### [19] 上海交大开源 6 万+ Star《动手学大模型》公益教程与 Notebook 实战代码
- **post_url**: https://x.com/jimohuoshan/status/2135708248024273373
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-23 20:05:00+08:00
- **title**: 上海交通大学开源《动手学大模型》(dive-into-llms) 教程与实战代码
- **content**: |
  想入门大模型怕只看理论，上交开源的《动手学大模型》值得收藏
  
  6 万多星的公益教程，微调部署和提示词都能边学边练
  
  数学推理、多模态、GUI Agent 都有课件和代码
  
  跟着 notebook 动手跑，做课设科研都用得上
  
  https://t.co/bM53jIYTJd
  
  [原帖外链] https://github.com/Lordog/dive-into-llms
- **tools_or_tags**: 动手学大模型, 开源教程, 微调部署, 多模态, GUI Agent
- **external_url**: https://github.com/Lordog/dive-into-llms
- **metrics_ref**: {"views":1175,"likes":26,"bookmarks":18}
- **raw_comments**:
  1. @tongdou: @jimohuoshan 这本教程最难得的是把从微调部署到 GUI Agent 的实战 notebook 都串起来了，比光啃论文或者只调 API 理解得透彻得多。哪怕平时主要做应用层开发，跟着跑一遍微调和推理链路，对后面调优 Agent 也很有帮助。
  2. @ValeVesperrzr: @jimohuoshan 这也太全了吧，果断收藏试试！
  3. @kuailewenhao: @jimohuoshan 实战派最香，边跑边学效率高
  4. @kuk47377341: @jimohuoshan 这个好 留存慢慢啃

### [20] 开源 MemPalace：Coding Agent 本地优先记忆层（多向量后端 + MCP + Skills）
- **post_url**: https://x.com/hsianghui/status/2135358801910079723
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-22 20:56:26+08:00
- **title**: MemPalace: Coding Agent 本地优先语义记忆层（MIT 开源）
- **content**: |
  MemPalace is local-first memory for coding agents: history is kept verbatim and retrieved with semantic search. Pluggable backends - ChromaDB, Qdrant, Milvus, pgvector, SQLite - plus an MCP server and skills for Claude Code, Codex and Cursor. MIT.
  
  https://t.co/VUxesYONPc
  
  [原帖外链] https://github.com/MemPalace/mempalace
- **tools_or_tags**: MemPalace, Agent Memory, MCP, Claude Code, Codex, Cursor
- **external_url**: https://github.com/MemPalace/mempalace
- **metrics_ref**: {"views":479,"likes":9,"bookmarks":13}
- **raw_comments**:
  1. @ajs6888: @hsianghui 原样存历史容易把过期决策也捞出来，怎么处理？

### [21] 游戏开发者值得收藏的 10 个新开源 AI GitHub 仓库清单（含 Claude Code Game Studios 等）
- **post_url**: https://x.com/alex_atoms/status/2135649514132275581
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-23 16:11:37+08:00
- **title**: 10 个面向游戏开发者的开源 AI GitHub 仓库清单
- **content**: |
  10 fresh AI GitHub repos every game developer should have saved
  
  1. Claude Code Game Studios ( 44.1k )
  
  > describe a game and Claude Code asks a few questions before building a playable browser prototype you keep shaping
  
  https://t.co/gfzilX8MQ2
  
  2. mcp-for-blender ( 40.8k )
  
  > lets your AI model and animate scenes in Blender from a prompt
  
  https://t.co/ju9SqlM5tW
  
  3. Unity MCP ( 16.9k )
  
  > connects Claude or Codex to the Unity editor so they can manage assets, edit scripts and run tests
  
  https://t.co/oxEeGPcMRv
  
  4. godot-ai ( 4.3k )
  
  > an MCP server that plugs AI assistants straight into the Godot engine
  
  https://t.co/5UPaLQPJNz
  
  5. EngineWire ( 1.1k )
  
  > lets your AI build levels, Blueprints, UI and effects inside Unreal Editor
  
  https://t.co/JOdqbImuhv
  
  6. sprite-gen ( 4.8k )
  
  > turns one character drawing into game ready animated sprites
  
  https://t.co/a1ZYhvV9VD
  
  7. Pixel Snapper ( 3.7k )
  
  > fixes messy AI pixel art by snapping every pixel to a clean grid and palette
  
  https://t.co/3MKEN43kkH
  
  8. LLMUnity ( 1.8k )
  
  > puts local LLMs inside Unity so your NPCs can actually talk without an internet connection
  
  https://t.co/zAuzm1BHZl
  
  9. threejs-game-skills ( 4k )
  
  > agent skills for building polished Three.js browser games with gameplay, graphics, UI and playtesting
  
  https://t.co/xyPuA7yP3d
  
  10. universal-modder ( 10.3k )
  
  > points your coding agent at a PC game you own and has it build and test a mod
  
  https://t.co/M83KesDr3t
  
  bookmark this for your next game jam because most of these plug straight into the tools you already use
  
  [原帖外链] http://github.com/Donchitos/Claude-Code-Game-Studios | http://github.com/ahujasid/mcp-for-blender | http://github.com/CoplayDev/unity-mcp | http://github.com/hi-godot/godot-ai | http://github.com/ChiR24/Unreal_mcp | http://github.com/aldegad/sprite-gen | http://github.com/Hugo-Dz/spritefusion-pixel-snapper | http://github.com/undreamai/LLMUnity | http://github.com/majidmanzarpour/threejs-game-skills | http://github.com/rehan-remade/universal-modder | https://github.com/Donchitos/Claude-Code-Game-Studios
  
  [媒体链接] https://pbs.twimg.com/media/HaNZ4dibAAAYp9o.jpg
- **tools_or_tags**: AI 游戏开发, GitHub, Claude Code Game Studios, Blender MCP, Unity MCP
- **external_url**: https://github.com/Donchitos/Claude-Code-Game-Studios
- **metrics_ref**: {"views":983,"likes":40,"bookmarks":13}
- **raw_comments**:
  1. @DrollBySam: @alex_atoms Another AI creator spotted :) I lose my 1 more crypto sis :)
  2. @crypto_ninjas: @alex_atoms Claude Code building playable browser prototypes sounds wild.
  3. @fabriziodegeno: @alex_atoms Solid collection, saving it for later. Looks worth exploring
  4. @ih8yih8y: @alex_atoms bookmarked bro mb one day will try implement my idea

### [22] 讨论：值不值得单独用 Codex 专门审查 Claude Code 写出来的全部代码？
- **post_url**: https://x.com/vibecoderoliver/status/2135505316406251631
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-23 06:38:37+08:00
- **title**: 让 Codex 专门审查 Claude Code 写的代码，这种双 Agent 互审工作流效果如何？
- **content**: |
  I’m thinking about getting ChatGPT Pro so I can have Codex review everything Claude Code builds.
  
  Curious how effective it is having one AI agent to specifically review the code of another.
  
  Anyone tried this workflow? https://t.co/gQzarcuWR1
  
  [媒体链接] https://pbs.twimg.com/amplify_video_thumb/2135505303936348160/img/MnB1eBxW9K5seiRp.jpg
- **tools_or_tags**: Claude Code, Codex, 双 Agent 互审, 代码审查, 讨论
- **external_url**: 
- **metrics_ref**: {"views":2051,"likes":58,"bookmarks":2}
- **raw_comments**:
  1. @andrew_bcleuth: @vibecoderoliver Yeah I run Claude and ChatGPT/Astra desks side by side around the clock and having a second model review what the first one built is honestly very worth it. Each model has its own blind spots so a fresh set of eyes catches weird logic bugs and sloppy shortcuts way faster than
  2. @BotsDreamToo: @vibecoderoliver Works best when the reviewer gets the spec too, not just the diff, and has to back each flag with a failing test. Otherwise you get a pile of opinions. Also Codex is included with Plus. Limits are shared with ChatGPT now, but I'd try it before paying for Pro.
  3. @Ritcardo1: @vibecoderoliver yeah been running claude code + codex on the same repo for a while. catches way more edge cases than asking claude to review its own diff since it doesn't share the same blind spots. trick is giving codex strict review scope so it doesn't just nitpick style.
  4. @chose: @vibecoderoliver I run it the other way round. Codex writes and Claude Code reviews. I’d give the reviewer a narrow job. “Show a failing input and the line that causes it. Skip style changes. No findings is a valid answer.” That gives it a reason to stop.

### [23] 讨论：Claude Code 说可上线、Codex 说会重复扣款，两边互指对方错你怎么办？
- **post_url**: https://x.com/lucas_builds/status/2135691892671369246
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-23 19:00:01+08:00
- **title**: Claude Code 与 Codex 审查结论冲突且互相否认对方时，你的下一步怎么走？
- **content**: |
  Claude Code says it’s safe to ship.
  
  Codex says you might charge a customer twice.
  
  You paste the review into Claude. It says Codex is wrong.
  
  What’s your next move?
- **tools_or_tags**: Claude Code, Codex, 代码审查, 多模型冲突, 讨论
- **external_url**: 
- **metrics_ref**: {"views":1474,"likes":41,"bookmarks":0}
- **raw_comments**:
  1. @sqcgl1: @lucas_builds Fake a successful payment, drop the response, then retry the order. How many charges show up on the fake card?
  2. @illegalcall: @lucas_builds ask it to show me the evidence like a screen recording
  3. @joshwhitfieldai: @lucas_builds Never let the author grade its own homework. We run Claude Code to build and Codex to audit, and when they disagree a human reads the exact diff before anything ships. Same rule we use on outbound sends.
  4. @TechWithGus: @lucas_builds I'd write a test that charges the same order twice and see who's right. When two reviewers disagree, a failing test settles it faster than a third opinion. Which way did it go?

### [24] 讨论：最近从 Claude Code 转投 Codex 的开发者，Opus 5.6 足够让你切回来吗？
- **post_url**: https://x.com/SuiBuilds/status/2135424924101812245
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-23 01:19:10+08:00
- **title**: 最近从 Claude Code 转到 Codex 的用户，Opus 5.6 够不够把你拉回去？
- **content**: |
  Claude Code users who switched to Codex recently, is Opus 5.6 enough to bring you back?
- **tools_or_tags**: Claude Code, Codex, Opus 5.6, 工具迁移, 讨论
- **external_url**: 
- **metrics_ref**: {"views":1953,"likes":40,"bookmarks":0}
- **raw_comments**:
  1. @no1networker: @AsumaCodes @SuiBuilds For me, the code. I still have one Claude account, canceled the other one, but the account that I do have, it’s not as good today as this last version of Codex, which is taking my product to a whole nother level and much faster too!
  2. @QularLabs: @SuiBuilds did people actually leave over the model or over the limits? a smarter opus doesn't help much if you're still getting capped halfway through a task
  3. @Nishant_N_25: @SuiBuilds Well the controversial company Anthropic is trending but the when 5.6 dropped most of the people switched
  4. @codewithrohit: @SuiBuilds I switched earlier when Astra came into the market for the first time, but this time I did not

### [25] 讨论：不追新模型，按长任务稳定性、不乱动无关文件与出错自恢复选主力，大家现在用哪款？
- **post_url**: https://x.com/LeeAIStack/status/2135291192078471459
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-22 16:27:46+08:00
- **title**: 按长任务稳、不乱改无关文件、出错能自恢复三条标准，你现在主力是 Claude Code、Codex 还是 Cursor？
- **content**: |
  AI 编程工具真不用追着新模型换。决定要不要换的就三件事：长任务会不会中途降智、改代码会不会乱动无关文件、出错后能不能自己恢复。这三点稳，主力就够用了。你们现在主力是 Claude Code、Codex，还是 Cursor？
- **tools_or_tags**: Claude Code, Codex, Cursor, AI 编程主力, 讨论
- **external_url**: 
- **metrics_ref**: {"views":147,"likes":5,"bookmarks":0}
- **raw_comments**:
  1. @axiomxu: @LeeAIStack 哈哈，收拾残局最耗时间。现在我先让它列要动的文件清单，范围对了再开跑，心里踏实多了。
  2. @Jeffrey33fu: @LeeAIStack 最怕乱动无关文件
  3. @huahua11022: @LeeAIStack 日常同时开 Claude Code、Codex 和 Cursor，最后留下的标准和你说的一模一样。长任务中途忘约束和顺手改坏无关文件最致命，所以我现在都会配小粒度 commit 加测试门禁，出错直接回滚重跑。你现在这三家里哪一个的自恢复最稳？
  4. @ly66myx: @LeeAIStack 对齐使用 Claude，实施用 GPT。Claude 主动性很强，而且说人话；GPT 干活很出色，很严谨。总之，我觉得未来多 agent 是必然的，每个模型都会有明显的优劣势。
