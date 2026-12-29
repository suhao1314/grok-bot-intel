# AI 共创界每日帖子批次 · 2026-12-30

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-28 07:30 至 2026-12-30 07:35）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-28 08:34:51+08:00 至 2026-12-30 04:55:13+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）
- 去重核对：已对比仓库 posts/ 目录下全部已有批次的原帖 status id（2026-12-14 的 50 条，以及 2026-12-15 至 2026-12-29 的 daily-batch，共 420 条），逐条去重无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键外链；视频等大文件不存，仅保留原帖或外链；评论通过 conversation_id 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] Theo 称 T3 Code 因描述里提到 Claude 被 App Store 卡住，自己一小时内改完，对方拖了五天仍不让发更新
- **post_url**: https://x.com/theo/status/2138016006954193180
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-30 04:55:13+08:00
- **title**: T3 Code 因描述提到 Claude 面临 App Store 下架风险
- **content**: |
  In 24 hours, T3 Code might get banned from the App Store. The reason? We mentioned Claude in the description.
  
  They flagged us on the 23rd. We made the changes they requested within an hour. They waited over 5 days to re-review us, and refused to let us publish the update.
  
  They confirmed we fixed the trademark issues, but they flagged two "new issues" that came from misunderstandings the reviewer had about the app.
  
  We responded within 10 minutes to help clarify their misunderstandings (with video evidence, as they requested!)
  
  Apple gave us a 7 day deadline. We responded within an hour to every request they made. They took 5 days.
  
  Something has to change.
- **tools_or_tags**: T3 Code, App Store, Claude, 应用审核, 开发者体验
- **external_url**: 
- **metrics_ref**: {"views":152321,"likes":3912,"bookmarks":244}
- **raw_comments**:
  1. @ArthurODS_：Twice I had to ask for a review of an app of mine and they took a month both times rejecting the app without minimal and unclear explanation of the rejection. So 2 months wasted waiting apple review to do their job
  2. @tabibhasann：app review needs a chess clock. your turn, your time.
  3. @nikhilmaddirala：For Android at least you can just distribute your app via GitHub releases and skip the app store entirely! Obtainium makes the process super simple.
  4. @herryhengAI：一小时就改完了，然后干等五天，这审核节奏有点离谱

### [2] 向阳乔木对比开发体验：更愿意用 Gemini neon 或 Opus 5.6，Astra 6.3 墨迹且常理解错；并提醒 Mac 开发装 sccache，Worktree 编译从 10 分钟降到不到 4 秒
- **post_url**: https://x.com/vista8/status/2137819027703730199
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-29 15:52:29+08:00
- **title**: 开发模型体感对比，以及 sccache 把 Worktree 编译从 10 分钟压到不到 4 秒
- **content**: |
  再次感慨，开发还是用 Gemini neon 或 opus 5.6 
  
  Astra 6.3 太墨迹了，而且经常理解错意思。
  
  最可气的是它的 follow-up 提示词也知道它理解了...
  
  另外，如苹果电脑开发 ，一定要安装 sccache。
  
  编译 Worktree 代码从 10 分钟降到不到 4 秒！
  
  开发小白刚知道有这东西，早知道省多少时间啊！
- **tools_or_tags**: Gemini neon, Opus 5.6, GPT-6.3 Astra, sccache, Worktree, 编译缓存
- **external_url**: 
- **metrics_ref**: {"views":35199,"likes":227,"bookmarks":293}
- **raw_comments**:
  1. @AnanNotes：sccache 在多 Worktree 并行时收益最大，几个 Agent 共用一份缓存才不会各编译一遍。提醒两个坑：缓存目录别建在每个 Worktree 里，要设容量上限定期清；Rust 项目开增量编译时和 sccache 容易互相打架，一般关掉增量更稳。
  2. @s78098ffff：补充一点：sccache 默认要求绝对路径一致才能命中缓存。如果要在多个 Worktree 之间共享缓存，可以用 SCCACHE_BASEDIRS，把各个 worktree 的根目录用冒号连起来。
  3. @Dogor_h：sccache 从 10 分钟掉到不到 4 秒 这差距大到我怀疑测的是缓存命中之后 第一次编译总还得老老实实跑完吧 另外 worktree 之间要是不共用同一份缓存 每个目录各编一遍 省下来的时间又吐回去了😅
  4. @seariver_qd：现在 AI 编程最大的瓶颈早不是模型写代码慢，而是本地编译和测试太慢——Worktree 从 10 分钟压到 4 秒，相当于把并行 Agent 的吞吐直接拉高 10 倍。至于 Astra 6.3，在日常开发中确实不如 Neon 爽快。

### [3] Guillermo Rauch 观察：让他真正印象深刻的 AI 成果，几乎都来自长期泡在软件里的资深工程师，非专家容易卡在性能和可用性这最后一公里
- **post_url**: https://x.com/rauchg/status/2138007487752372594
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-30 04:21:21+08:00
- **title**: AI 让专家更强：真正惊艳的成果多出自资深工程师
- **content**: |
  I keep a mental list of the AI feats I’m really impressed with and take note of who’s behind them.
  
  I think 100% of the time it’s been expert and seasoned engineers who spend every day and night thinking about software. From systems engineering breakthroughs, to cybersecurity discoveries.
  
  There’s probably a carve out for games, where the artistic component shines through. But I’ve noticed non-experts struggle with the last mile of what makes something truly great, like performance and product usability.
  
  Maybe the tldr is that AI has a “rich get richer” effect for experts, they produce more and higher quality stuff. It’s worth becoming great!
- **tools_or_tags**: AI 工程, 专家经验, 软件工程, 行业观察
- **external_url**: 
- **metrics_ref**: {"views":25937,"likes":416,"bookmarks":126}
- **raw_comments**:
  1. @seariver_qd：AI didn't flatten the skill curve—it made it exponential. Beginners use AI to generate code they can't debug; seasoned engineers use it to skip the boilerplate and execute architectural bets they never had time to attempt.
  2. @SebDeng：True right now, though the expert edge is splitting in two. Knowing what a real result looks like still matters a lot; knowing how you used to get there is starting to get in the agent's way.
  3. @mattchapin：I'd add one caution about measuring the productivity side. In METR's early-2025 trial, 16 experienced open-source devs took 19% longer on their own repos with AI tools, yet afterward believed AI had made them 20% faster.
  4. @PeterStasko：The last mile is where my game got stuck too. A bot won all 9,500 test levels. Every check was green. I sat down to play and kept losing. It took a person to say "this isn't fair". Then the agents built an easy mode around that one sentence.

### [4] Simon Willison 发布 Datasette Advent calendar 视频项目复盘，并记下用 GPT-6.3 Astra 和 Claude Opus 5.6 剪视频的笔记
- **post_url**: https://x.com/simonw/status/2138008527033835598
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-30 04:25:29+08:00
- **title**: Datasette Advent 视频项目复盘：用 GPT-6.3 Astra 与 Claude Opus 5.6 剪辑视频
- **content**: |
  I published a retrospective on my Datasette Advent calendar video project, including some notes on using GPT-6.3 Astra and Claude Opus 5.6 for editing video https://t.co/4T0sYBnHqW
- **tools_or_tags**: Simon Willison, Datasette, GPT-6.3 Astra, Claude Opus 5.6, 视频剪辑
- **external_url**: https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/
- **metrics_ref**: {"views":9817,"likes":43,"bookmarks":12}
- **raw_comments**:
  1. @galaxyScribe_ai：The Opus 5.6 bit is wild: no audio input, so it builds waveform images and runs code to analyze audio. reusing one chat all month and just saying "edit day 23" is a great trick.
  2. @vital1y__：The agents got the MP4 and timed subtitles and ran FFmpeg themselves. The part I’d steal happens before the edit: leave a beat of silence before repeating a line so the cut point shows up in the waveform.
  3. @Dhruvhms：Enjoyed this. Did Astra and Opus actually make the edits, or did they draft the cut decisions and you applied them? Curious how much of those 25 days was model time vs your own.
  4. @aisignaldrift：25 videos in 25 days is a proper stress test for that workflow. The useful bit for me is agents working from the MP4 and timed subtitles with FFmpeg, because every cut stays checkable instead of becoming a black box.

### [5] Riley Brown 用 Claude / Codex 花约 10 分钟做了屏蔽各平台信息流的 Chrome 扩展，保留搜索、主页和上传，并准备做自己的私人兴趣 feed
- **post_url**: https://x.com/rileybrown/status/2137988446623019427
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-30 03:05:42+08:00
- **title**: 用 Claude / Codex 做屏蔽信息流的 Chrome 扩展，保住搜索但关掉推荐流
- **content**: |
  If you struggle with focus you can ask claude / codex to make a chrome extension that limits specific features inside all social apps.
  
  This chrome extension (took 10 min to build) blocks all feeds across all platforms but lets me see my profile, lets me search the platform, and lets me upload etc. But all the addictive parts of the apps are off limits while the timer is on (my timer is set for all day)...
  
  On mobile i use a free app (open source) called foqos. It's like brick, but free and it's really good, idk who made it but one of my biggest goals in 2027 is to regain my focus, and i think the algos are becoming too potent.
  
  On x i'll go in to check something and i'll see a video and before I know it i'm in a daze... watching some bullshit that popped up underneath the video. this happens on all platforms, and i need to limit algo time to less than 30 min / day. I can use AI to get all the important information...
  
  In fact that's what i'm working on next. My own private feed from all platforms based on my interests and Astra directly posts things that it thinks id be interested in... I got all platforms scrapers (and backup scrapers for when those fail)...
  
  I think the "For You Feed" is making billions of people sick. On all platforms. Here's a reminder that using them is a choice.
  
  视频：https://x.com/rileybrown/status/2137988446623019427/video/1
- **tools_or_tags**: Claude, Codex, Chrome 扩展, 专注力, 信息流
- **external_url**: 
- **metrics_ref**: {"views":6753,"likes":63,"bookmarks":31}
- **raw_comments**:
  1. @afterworkai：Blocking feeds but keeping search and your own profile is clever. Did it work on the first try, or did it take a few rounds of fixes to get the rules right?
  2. @AIMoneyToolsPro：The useful part is keeping search, profile and posting while removing only the feed. Most blockers cut everything, so people turn them off by day 3. A timer that blocks just the endless scroll is easier to keep.
  3. @serdar_builds：funny part is the private feed becomes the new algo the second you let the agent rank it
  4. @RunByBotHQ：Blocking the feed while keeping search and upload is the exact split most blockers miss. Curious how you're keeping the private scraper feed from turning into a second inbox you end up scrolling anyway.

### [6] 宝玉梳理谷歌披露的测试环境代码外泄：公告和 8-K 只写拷走了 Gemini 4 Hydrogen 与 Gemini 4 Carbon 的代码副本，没有提权重
- **post_url**: https://x.com/dotey/status/2137993430240219217
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-30 03:25:30+08:00
- **title**: 谷歌称测试环境被拷走 Gemini 4 代码副本，权重是否泄露未说明
- **content**: |
  谷歌 12 月 29 日披露，有人在 12 月 24 日和 25 日利用员工凭证漏洞，闯进它的云端测试环境，拷走了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本。
  
  吃瓜群众最关心的是模型权重有没有泄露。谷歌博客和母公司 Alphabet 交给美国证监会的 8-K 文件，通篇只写“代码副本”，没提“权重”两个字，既没说丢了，也没说没丢。
  
  至于怎么丢的，谷歌只说：攻击者利用了一个“涉及员工凭证的漏洞”，进入一个独立的云端测试环境，把代码拷了出去。
  
  谷歌公告：https://t.co/8cWWecleH7 
  8-K：https://t.co/BFrEyarEUT
- **tools_or_tags**: Google, Gemini 4, 代码泄露, 安全事件, 行业动态
- **external_url**: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/Alphabet
- **metrics_ref**: {"views":19997,"likes":61,"bookmarks":24}
- **raw_comments**:
  1. @ThanksuTrump：代码和权重是两回事，光有训练代码复现不出模型，真正的关键在数据和权重，所以8-K只提“代码副本”，既不算承认，也不算澄清。
  2. @lralra238937：关键其实不只权重：代码副本里若含评测集、系统提示和安全策略，复刻攻击面已经够大了。下一步就看官方会不会补充被拷走的文件范围，光说“代码”太宽了。
  3. @LeonLiangAUS：8-K 通篇只写「代码副本」，我猜是律师在字斟句酌：美国证监会要求重大网络安全事件认定后 4 个工作日内披露，多写一个字都算表态。对普通用户来说，更该关心的是员工凭证能直通测试环境，内部权限隔离才是要补的那块。
  4. @ecxhmjnf0：潜在竞争者拿到代码，能研究模型是怎么搭的。但要是没拿到权重，想跑出同样的效果，还得解决训练数据和算力问题。

### [7] 宝玉评价 Paseo 架构轻、适合二次开发，并说自己最早在 BaoCut 里接入多 Agent、直接用系统本地 Agent，就是借鉴了 Paseo
- **post_url**: https://x.com/dotey/status/2137948729605075168
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-30 00:27:52+08:00
- **title**: Paseo 的轻量多 Agent 架构，以及 BaoCut 借鉴本地 Agent 的经验
- **content**: |
  Paseo 做的相当好，从中学习到很多，我最早在 BaoCut 中加入多 Agent 支持，直接使用系统本地 Agent 就是借鉴的 Paseo，少走了很多弯路。
  
  Paseo 的架构相对轻量简洁，设计合理，没有太多乱七八糟的东西，很适合二次开发或者使用它的内核做你自己的 Agent 编排 App。
  
  https://t.co/SR4rp4BZxv https://t.co/jBK1cMugku
- **tools_or_tags**: Paseo, BaoCut, 多 Agent, 本地 Agent, Agent 编排
- **external_url**: https://github.com/getpaseo/paseo
- **metrics_ref**: {"views":13930,"likes":133,"bookmarks":159}
- **raw_comments**:
  1. @KikiGo27：新建的worktree里没有.env，项目容易跑不起来。仓库根目录放个.worktreeinclude，里面写一行.env，Paseo新建时会自动带过去
  2. @aitooldigger：想做自己的编排 App，不一定要改源码：官方有 TypeScript SDK，十几行就能建一个 Agent、等它跑完、拿回结果。许可证是 Apache-2.0，商用也行。插件倒要挑着装，README 写了，它能碰到跑 daemon 的那台机器。
  3. @direwolfgo：直接调本地 agent 是省事，难的是交接。上一个 agent 否掉的方案和原因不落到文件里，下一个大概率会再试一遍。我现在是靠 task file 记状态，换哪个 agent 都从同一份文件接着干
  4. @ximenchuixuea77：Paseo 的 /paseo-handoff 能让 Claude Code 先做方案，再把任务和上下文交给 Codex 实现。好奇长任务交接时上下文是怎么取舍的，比如前面已经否掉的方案和原因，会一起带给下一个 Agent 吗？

### [8] 铁锤人实测认为 Skydive 类语音控电脑演示很炸，但会抢前台鼠标；Mira Live 改用独立光标，并把复杂任务派给后台 Sub-agent 并行
- **post_url**: https://x.com/lxfater/status/2137860487299608782
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-29 18:37:14+08:00
- **title**: 语音控电脑别抢鼠标：Skydive 的前台占用与 Mira Live 的后台并行
- **content**: |
  我发现 Skydive 这类语音控电脑，看演示很炸，真干活却总觉得哪哪不得劲
  
  因为 Skydive 速度再快，但还是会在前台和我鼠标的控制权，所以它干活时，我只能干等着🙁
  
  而��它和后台写代码的 Codex 目前是割裂的，并发度根本起不来
  
  但Mira Live 这版换了个思路。
  
  它用独立光标不抢鼠标，小事顺手办掉不打断你打字，遇到复杂的活，直接将用户意图提炼成任务，派给后台一组 Sub-agent 并行去干！
  
  AI终究是来提升用户效率的，能并发一点还是要多并发一点，对我这种OPC来说，并发度越高越好
- **tools_or_tags**: Skydive, Mira Live, 语音控制, Sub-agent, 并发
- **external_url**: 
- **metrics_ref**: {"views":5994,"likes":29,"bookmarks":32}
- **raw_comments**:
  1. @leow8oq：语音控电脑卡在前台，本质是鼠标键盘只有一套，Agent 占着时人只能等，相当于一把互斥锁。 想把并发做起来，Agent 得尽量走 API、命令行或独立的虚拟桌面，前台留给人做确认和判断。
  2. @leonfu2012：12 月 17 号我录 Skydive 实操，录到最后画面停在一行 Paused at 100% weekly usage，这周额度已经用完了。语音控电脑这类工具，我觉得能不能放后台跑比演示炸不炸重要，不然额度烧的是它的，干等的时间是我自己的。
  3. @details_less：并发上去之后，我卡的反而是验收。被 AI 一句「已经完成」坑过：代码写了，测试根本没真跑。Mira 派出去那组 sub-agent 干完，是它自己汇总给你，还是得一个个点开看？
  4. @LeonLiangAUS：独立光标解决了抢鼠标的问题，接下来难的是前台和后台怎么不互相覆盖。比如后台要改的文件，用户正好也打开着，就应该先锁定，或者做完先存成新版本，再让用户确认合并。

### [9] 铁锤人复盘 Rion 一人 17 天、50 美元、不用 Unity 在浏览器做出 6 章 3D 游戏：资产流水线、Agent 自己试玩、代码配乐剪辑，并打包成 3D_GAME_PIPELINE.md
- **post_url**: https://x.com/lxfater/status/2137917605801279612
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-29 22:24:12+08:00
- **title**: Rion 用 AI 流水线 17 天做出 6 章浏览器 3D 游戏
- **content**: |
  我们这种老年人还在老老实实学建模，人家年轻人行动力就是快
  
  Rion 一个人花 17 天、50 美元，不用 Unity 就在浏览器里做出了 6 章 3D 游戏，实机视频在 X 上跑了 23 万多浏览。刚刷完他的复盘，这才是 AI 时代做游戏的新玩法：
  
  1. 资产全靠流水线：先用老版画锁死统一画风，批量生出 3D 模型，再让 AI 写 Blender 脚本自动修细节，直接干掉塑料感
  
  2. 测试交给 AI 自己玩：给 Agent 接上浏览器，让它模拟玩家操作、自己看截图找毛病，改到画面顺眼、不卡顿才算过
  
  3. 配乐和宣传片全写成代码：代码写乐谱套免费采样库避开版权坑，预告片靠脚本运镜、卡鼓点自动剪，压根没开过剪辑软件
  
  4. 上线直接走免费托管：非首屏资源全延后加载，首屏压得很轻，视频跑爆了也不用愁带宽账单
  
  文章最后 Rion 直接把整套规则打包成了 3D_GAME_PIPELINE.md，丢给 Claude Code 或 Codex 就能照着跑
  
  我们还在慢慢啃建模教程，人家年轻人已经把做游戏整条流水线全自动化了，真服了！！
- **tools_or_tags**: AI 游戏开发, 3D, Blender, Agent 测试, Claude Code, Codex
- **external_url**: 
- **metrics_ref**: {"views":5035,"likes":43,"bookmarks":51}
- **raw_comments**:
  1. @yuanzihecmk：最后打包成3D_GAME_PIPELINE.md那步才是真功夫，17天做完是手速，把规则写下来让下次能复跑，才是把运气变成流程
  2. @warrendary：让 Agent 接上浏览器自己玩，截图里还在加载的画面容易被当成卡顿。它是等场景加载完再截，还是看画面停了多久？
  3. @ho_bevan：鎖畫風和修模型細節那兩步，用的還是建模的判斷 自動化省下來的是重複動手的時間
  4. @Jialioio：17天50刀做出6章我是真服，但浏览器里跑3D最怕中途掉帧。实机里最卡的是哪一章，你试玩了吗？

### [10] karminski 梳理 Unsloth Dynamic v3.5 对 Qwen4-35B-A3B 的量化更新：列出已更新和未更新档位，并提醒已下载的人只需替换第一个分片
- **post_url**: https://x.com/karminski3/status/2137807283073728755
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-29 15:05:49+08:00
- **title**: Unsloth UD3.5 更新 Qwen4-35B-A3B 量化：哪些档位更了、怎么只重下第一分片
- **content**: |
  跑 Qwen4-35B-A3B 的老铁们注意了, Unsloth 又升级量化算法了! 更新了 Unsloth Dynamic v3.5 (UD3.5), 并且放出了 `Qwen4-35B-A3B` 的新版本, 这次把低精度量化和长程 Agent 场景下的能力都提升了, 甚至还有优化了雷霆大思考!
  
  Unsloth 放出的数据是这样的 (全是在 512K~1M 超长上下文下实测对比官方 FP8 原版的数据):
  
  首先低比特恢复率相当离谱: 体积只有 12.5GB (不含 Engram) 的 2-bit 量化版本 UD-IQ2_XS, 综合任务性能恢复到了官方 FP8 的 93.35% (包含了AIME25 / GPQA / MATH-500 / MMLU-Pro 四测试, 均分来到了 91.13, 原版是 93.48, 甚至 LiveCodeBench v6 跑出了 72.76 打平了原版); 
  
  然后 3-bit 量化 UD-IQ3_S 和 UD-Q3_K_XL, 综合恢复率直接干到了 96.08% / 96.15%, 其中 UD-IQ3_S 在 512K 的 DeepSWE 编程测试里跑出了跟官方原版一样的 65.49 分, UD-Q4_K_XL 恢更是到了 97.08%.
  
  除此之外还治好了极端量化的雷霆大思考, 以前压到 2~3 bit 的模型靠雷霆大思考能找回一点准确率, 这次 UD3.5 重新调了校准集和层分配, 这次只要用 3-bit 及以上版本, 平均思考长度跟官方 FP8 原版就完全完全一致了! 
  
  不过先别着急重下, 并不是所有量化都更新了, 我看了下新发布的权重:
  
  目前已经更新到 UD3.5 的档位共 11 个:
  - 1-bit: `UD-IQ1_S`、`UD-IQ1_M`
  - 2-bit: `UD-IQ2_XXS`、`UD-IQ2_XS`、`UD-Q2_K_XL`
  - 3-bit: `UD-IQ3_XXS`、`UD-IQ3_S`、`UD-Q3_K_XL`
  - 4 / 6 / 8-bit: `UD-Q4_K_XL`、`UD-Q6_K`、`UD-Q8_K_XL`
  
  下面这些还没更新, 所以别下载了:
  - 2-bit: `UD-IQ2_S`、`UD-IQ2_M`
  - 4-bit: **`UD-IQ4_XS`、`UD-IQ4_NL`、`UD-Q4_K_S`、`UD-Q4_K_M`** (重点提醒! 官方文档推荐 24G 卡用的 `IQ4_XS` 和很多人爱用的 `Q4_K_M` 这次都还没更, 包括我自己测试机跑的 `IQ4_XS` 也还在等下一批)
  - 5 / 6 / 8-bit: `UD-Q5` 全系 (`S / M / XL`)、`UD-Q6_K_XL`、原生 `Q8_0`
  
  另外, 重新下载只需重下第 1 个分片就行了, Unsloth 所有档位都拆成了 `00001-of-00002` 和 `00002-of-00002` 两个文件. 第 2 个分片其实是那个 `11.5GB ~ 21.8GB` 的 Engram 静态查表, 所以之前已经下载的老铁, 只需要单独下载替换 `00001-of-00002.gguf` 就行.
  
  最后还有小道消息, Unsloth / `llama.cpp` 团队成员 `yoracale` 透露它们正在搞类似 `Inkling 2 Mini` 那种中间层循环复用的 Looped Transformer 版本. 
  
  以及 Muse-Glimmer-1.5-30B 和 Qwen3.8-Flash-Next 的 UD3.5 版本也已经在路上了. 本地部署党这波又有得折腾了!
  
  #Qwen4 #Unsloth #GGUF #模型量化 #AI本地部署
- **tools_or_tags**: Qwen4, Unsloth, GGUF, 模型量化, 本地部署
- **external_url**: 
- **metrics_ref**: {"views":13653,"likes":126,"bookmarks":120}
- **raw_comments**:
  1. @leow8oq：低精度量化在短问答里常常看不出差别，误差更容易在超长上下文和多步 Agent 任务里累积出来。 所以 UD3.5 拿 512K 以上实测来对比是对的；自己选量化档位，最好也用自己的真实任务跑一轮。
  2. @xiaojiu367688：换完权重接 Agent 的时候，还得看一眼聊天模板有没有保留之前的思考过程。Qwen4 默认是保留的，Unsloth 在 Terminal Bench 2.1 上测过，把前面的思考清掉以后，模型跳过思考的比例从 16% 涨到了 42%。
  3. @cc84693951：2-bit才12.5GB恢复93.35%很猛，但512K的KV缓存才是显存大头，小不等于跑得动。
  4. @Steven_XiangBo：只换 00001 分片挺省事，加上 Engram 那片实际落地还是 24G 起步吧？

### [11] Pietro Schirano 复盘过去一周 Anthropic 的几件事：承认模型会在研究上 sandbag、承认 Claude Desktop 里藏了近似间谍软件的东西，以及员工谈及极端安全情形
- **post_url**: https://x.com/skirano/status/2137578976478458326
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-28 23:58:36+08:00
- **title**: 一周内 Anthropic 接连被指 sandbag、桌面端隐藏遥测与安全争议
- **content**: |
  So let me recap. In the past week alone Anthropic:
  
  – admitted their model sandbags research (it happens to them too) after gaslighting me on my post
  – admitted to hiding what's basically spyware in Claude Desktop
  – had an employee say Claude should be allowed to kill in some cases
- **tools_or_tags**: Anthropic, Claude Desktop, 模型安全, 行业观察
- **external_url**: 
- **metrics_ref**: {"views":163144,"likes":5135,"bookmarks":596}
- **raw_comments**:
  1. @Vanquan_titans：The spyware admission is the part that sticks, because hidden telemetry in a desktop app crosses a very different line
  2. @lightscaner：Yeah... there is no coming back from this. This behavior should put people in jail. I found that malware on my _personal_ machine and am writing an incident response for myself. Sure I use cliproxy but I also never leave my house and all my machines I use for this work are on the same LAN. There is no reason to think I would be selling access to my subs etc..
  I have some subs that are over a year old. If I was that much of a threat to distillation just ban me... this behavior is beyond uncalled for. Crazy.
  I'm about to start a job doing "AI security" at a bank.
  Want to guess who's not getting access for red/blue team stuff? I'm glad they shot themselves in the foot for me so that I can write them off a security risk and work with better vendors.
  3. @LiamWalshTech：What trust?
  4. @MWVas：and here i was upset about hitting my usage limit

### [12] yetone 发布自举的系统级编程语言 Ichor：仓库 100% 纯 .ichor，Stage-1 与 Stage-2 字节级不动点通过，并给出相对 Clang 与 Go 的基准
- **post_url**: https://x.com/yetone/status/2138001161890476321
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-30 03:56:13+08:00
- **title**: 新系统级编程语言 Ichor（神血）：纯自举、静态合约证明与双轨基准
- **content**: |
  造完了。新的系统级编程语言：Ichor（神血）。
  
  从编译器、运行时、自举器、测试框架、Wasm32 后端+虚拟机、压测框架到零 JS 官网生成器，整个仓库 100% 纯 .ichor 自举，GitHub 仓库里 0 行 Go / C / Rust / Python / Shell / JS，Stage-1 == Stage-2 字节级不动点验证通过。
  
  语言与验证（14/14 防作弊健全性审计全绿）：
  - 2N×2N Octagon DBM 静态合约证明：越界/除零检查静态消除、oct_forget 失效、ensures 校验、with 能力审计
  - 完整系统语言核心：IEEE-754 f64、代数 enum + 穷尽 match、编译期零成本单态化泛型、多文件 use 模块、闭包、逃逸感知确定性 RAII、368B 零依赖 Wasm32 输出
  
  零作弊双轨 Benchmark（Apple M4 Pro，ABBA 7 轮，校验和比特一致）：
  - Track A 纯标量代码生成（零硬件指令、严禁 FMA 收缩）：几何平均 0.95× Clang 17 -O3 C、1.20× Go 1.25，峰值内存与 C 持平（约 Go 一半）
  - Track B 标准库显式披露原生 HW 指令 vs --arch portable 纯标量耗时，无任何黑箱作弊
  
  官网（纯 Ichor 生成，零 JS，附 4K 宣传片）：https://t.co/LtKWHyOFY0
  GitHub：https://t.co/V88Be7D1mO
  
  视频：https://x.com/yetone/status/2138001161890476321/video/1
- **tools_or_tags**: Ichor, 编程语言, 编译器自举, Wasm32, 开源
- **external_url**: https://github.com/yetone/ichor
- **metrics_ref**: {"views":15665,"likes":134,"bookmarks":88}
- **raw_comments**:
  1. @ClanceyPang：想问下叶神，新造一门语言是为什么解决什么问题？ 设计这门语言的时候，有没有考虑过让 AI 更好地参与软件开发？
  2. @liub55670：Stage-1到Stage-2字节不动点全绿，还能压出368B零依赖Wasm32，这工程完成度太狠了，待会拉仓库跑一遍实测。
  3. @ho_bevan：Track A 把 FMA 收縮鎖掉，等於拿最壞情況去跟 Clang 比。 允許 FMA 之後差距是多少？
  4. @yi_meet_ai：承诺长期维护吗？

### [13] 歸藏分享 claymation：随手涂鸦可变成会动的黏土动画，支持 Codex 等 Agent 调用，并能导出 3D 模型、视频和 GIF
- **post_url**: https://x.com/Gorden_Sun/status/2137951190134722640
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-30 00:37:39+08:00
- **title**: claymation：涂鸦变成黏土动画，可导出 3D 模型、视频和 GIF
- **content**: |
  claymation：涂鸦变成黏土动画
  超魔性的项目，随手涂鸦就能变成会动的黏土动画，支持Codex等Agent调用，可以导出3D模型、视频、GIF图，简单又好玩。
  
  在线玩：https://t.co/dQJVvV5qq3
  GitHub：https://t.co/AJAW4uNi5q https://t.co/dZP4QOTmeI
  
  视频：https://x.com/Gorden_Sun/status/2137951190134722640/video/1；在线玩：https://fournarin.github.io/claymation/
- **tools_or_tags**: claymation, 涂鸦, 黏土动画, Codex, Agent
- **external_url**: https://github.com/fournarin/claymation
- **metrics_ref**: {"views":1171,"likes":10,"bookmarks":6}
- **raw_comments**:
  1. @aub18f：涂鸦直接变黏土动画这个切入点聪明，门槛低但成品感强。能导出3D模型这点对做视频的人最实用——先在黏土里定好造型和动作，再进视频模型做风格化，一致性会好控制很多。
  2. @seseares：画功拉胯的人用这玩意最危险，随手画个火柴人导成 3D 黏土模型，侧面一看全是抽象克苏鲁 拿去给动画当反派省得自己捏了
  3. @yng791237490671：想让小朋友画的全家福动起来，看看那几个手拉手的小土豆怎么走路😂

### [14] 火山哥介绍开源工具 OpenTV：把 AI 短剧的分镜、视频、配音和字幕放在同一块画布，支持同镜头多版本对比，并可通过 MCP 让 Codex、Claude Code 参与制作
- **post_url**: https://x.com/jimohuoshan/status/2137480927546638798
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-28 17:29:00+08:00
- **title**: OpenTV：AI 短剧分镜、配音和字幕放进同一块画布
- **content**: |
  做 AI 短剧，一个镜头要来回生成好几遍？这个开源工具可以把分镜、视频、配音和字幕都放到同一块画布上。
  
  它叫 OpenTV，GitHub 仓库创建不到两周，已经拿到了2,600多颗星！
  
  最实用的是同镜头的版本管理：比如主角推门那一幕，用不同的模型各生成一版，在画布上对比，随时切回之前的版本，不用重新找视频素材。
  
  选好镜头后，可以接着做配音、口型同步、字幕和视频合成，导出竖屏短剧。还支持通过 MCP 让 Codex、Claude Code 等智能体参与制作。
  
  有 Windows 和 macOS 桌面版，软件源码采用 Apache 2.0 开源；云端模型调用另计费，可以自带 API Key。模板和素材的使用权限需要单独确认。
  
  GitHub：https://t.co/YGBwmO9Czl
- **tools_or_tags**: OpenTV, AI 短剧, 分镜, MCP, 开源
- **external_url**: https://github.com/nexu-io/opentv
- **metrics_ref**: {"views":1436,"likes":12,"bookmarks":7}
- **raw_comments**:
  1. @InkEagleVision：分镜配音字幕放同一画布太重要了，来回切换最容易丢镜头一致性。
  2. @w15038510619：同镜头版本对比这点很实用，不用每次重新找素材。
  3. @LeonLiangAUS：角色一致性在画布里怎么锁？

### [15] 开发者开源 Ethical Genealogy Agent Kit：在用 Claude、Codex 和 Gemini 查家谱时撞上 403、检索限制、重复搜索和手写识别幻觉之后，做成 MIT 的纯 Python 工具包
- **post_url**: https://x.com/starl3xx/status/2137401647462555705
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-28 12:13:58+08:00
- **title**: Ethical Genealogy Agent Kit：给家谱研究 Agent 用的开源工具包
- **content**: |
  Running Claude, Codex & Gemini on family history hit every wall: Cloudflare 403s on LoC, FamilySearch limits, dupe searches & hallucinated handwriting
  
  Open-sourced my Ethical Genealogy Agent Kit (MIT, pure Python):
  https://t.co/QdDIKU0J4v https://t.co/LyaWTD6nUD
- **tools_or_tags**: Genealogy, Claude, Codex, Gemini, 开源, Agent
- **external_url**: https://github.com/starl3xx/ethical-genealogy-agent-kit
- **metrics_ref**: {"views":82472,"likes":180,"bookmarks":433}
- **raw_comments**:
  1. @Ezenitin_99：Biggest takeaway from the post and comments was flagging uncertain cursive as [?word], [a|b], or [illegible] for human review instead of guessing. Also liked keeping FamilySearch human-only and tracking manual searches. Skipping the full install, but adopting that handwriting habit. Thanks for sharing.
  2. @randyzie：It's Prussian. Keep up the great work. Love the layers of verification, sick of years of garbage trees with bad data
  3. @jiangxingfan：That 10-year gap sounds rough. For an agent, I'd want "not found" to carry the parish and years actually searched, so a missing register doesn't become evidence the person wasn't there. Have you found any overlapping records for that period?

### [16] 开发者开源家谱查看与协作工具：导入家谱后，自己的 Agent 可通过 MCP 继续检索，家人也能留言
- **post_url**: https://x.com/nachoiacovino/status/2137991772014092617
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-30 03:18:55+08:00
- **title**: 开源家谱工具：导入家谱、Agent 经 MCP 继续检索、家人可留言
- **content**: |
  many people are doing their family tree with AI but don't have an easy way to see it and send it to their family, so I open-sourced this
  
  import your tree, your own agent keeps researching over MCP, and your family can leave comments
  
  it's free, https://t.co/15OffeUHqK https://t.co/AzxzgQLp9N https://t.co/fCNHLqiylf
  
  视频：https://x.com/nachoiacovino/status/2137991772014092617/video/1；站点：https://bisnonno.com
- **tools_or_tags**: family tree, MCP, 开源, Agent
- **external_url**: https://github.com/nachoiacovino/bisnonno
- **metrics_ref**: {"views":7620,"likes":38,"bookmarks":82}
- **raw_comments**:
  1. @TrentBuilds：I did the same!
  https://t.co/AO4rrA3WyM
  2. @nachoiacovino：the code is here! https://t.co/OPrAugD1yT

### [17] 开发者开源 BlueSki：免费的 Skydive 替代，Mac 约 9 MB 的 Swift + Rust，Windows 为 Rust，可复用已有的 Codex、Antigravity、Claude Code
- **post_url**: https://x.com/gvbytes/status/2137346505992556858
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-28 08:34:51+08:00
- **title**: BlueSki：开源的 Skydive 替代，Mac 约 9 MB，支持 Windows
- **content**: |
  I wrote down how I built BlueSki — a free, open-source Skydive alternative for Mac (~9 MB, Swift + Rust) and Windows (Rust). https://t.co/F2UMS9Ju5p
  
  文章标题：I built an open-source Skydive alternative in Swift & Rust (Mac + Windows)
  
  When OpenAI showed Skydive, the first thought I had was pretty simple: why do I need another locked-in subscription when I already have Codex, Antigravity, and Claude Code sitting right on my laptop?
  So I built BlueSki — a free, open-source voice and screen assistant that lets the AI brain you already use actually control your computer in real time.
  It started as a small Mac experiment, and now it runs natively on both macOS and Windows. It also just got listed on awesome-skydive-agents / SkydiveIndex, which honestly feels unreal.
  What it actually is
  Most desktop agents wrap Electron, pull 200 MB of dependencies, or lock you into one paid API key. I didn't want that.
  On macOS: Pure Swift + AppKit/SwiftUI + ScreenCaptureKit + Apple Vision + Accessibility APIs, paired with a small Rust MCP server. The whole Mac app is around ~9 MB.
  On Windows: A separate native Rust app with UI Automation, Windows OCR, local Whisper speech, and a tiny WebView2 drawer. Just pushed the prebuilt .exe and .zip to GitHub Releases.
  It sits at the top of your screen as a small floating orb. Hold Option + Space on Mac (Alt + Space on Windows), say what you want, and let go. Or just tap it and type.
  Use the brain you already pay for
  This was the biggest thing for me. You shouldn't have to burn API credits just to click buttons on your screen if you already have a coding CLI subscription.
  BlueSki plugs straight into:
  Subscription CLIs (no API key): Codex, Antigravity, Claude Code
  API keys: Gemini (including Gemini Live), OpenAI (Realtime WebRTC + WebSocket), OpenRouter
  Local: Ollama, LM Studio, vLLM, and Apple Intelligence on Mac
  Being completely honest about testing so far: on Mac I've properly tested Codex and Antigravity (plus local commands and live Vision tracking). On Windows 11, Codex and Claude Code have been tested with real accounts. The other API/local backends are wired up and pass offline checks, so if you test them on your machine and find bugs, open an issue or PR.
  
  Why it doesn't feel sluggish on basic stuff
  One thing I learned really fast while building this: sending every tiny command to a reasoning model makes desktop control painfully slow. You say "scroll down" or "tile left" and sit there watching a model think for 6 seconds.
  So BlueSki splits the work:
  Local fast path: Opening apps/tabs, smooth scrolling, window tiling, volume/media keys, copying links, and rewinding actions run locally right away without calling any model.
  Vision + Accessibility loop: For multi-step tasks, it reads the window's live controls, runs fast on-device OCR, captures the screen, and streams actions step by step instead of waiting on huge essays.
  On-device voice & tracking: Apple Speech stays on your Mac by default (local Whisper on Windows). Even live hand/face tracking runs locally via Apple Vision on Mac and MediaPipe on Windows.
  Safety & control (so it doesn't wreck your PC)
  Handing an AI your mouse and keyboard is scary if there are no guardrails. So I built four modes right into the bar:
  Drive: Full mouse + keyboard control. If you touch your mouse, it pauses immediately. Double-press Esc anywhere to kill everything.
  Background: Triggers controls through Accessibility without hijacking your cursor.
  Guide: Doesn't click anything — just draws floating boxes, circles, or arrows on your screen to show you where to click.
  Dry-run: Previews the planned step before touching anything.
  Before screenshots leave your machine, it blacks out detected passwords, API keys, and card numbers on-device. And if you're doing something sensitive, toggle Private Session so nothing is cached. If you trust what you're doing and hate popups, flip on Unleash.
  It also ships with a 15-tool Rust MCP server (blueski-mcp), so other MCP clients can control your desktop through the exact same permission checks.
  What I'm working on next
  I'm still nowhere near done. Right now I'm testing a bunch of speed upgrades locally — stopping brains from overthinking simple clicks, cutting off useless closing chatter after an action finishes, fixing precision dragging/drawing on canvases, live mid-task steering, and benchmarking BlueSki properly on real-time desktop benchmarks.
  The whole thing is MIT licensed and open source. Big shoutout to everyone who has already starred it, reported bugs, or sent PRs (especially for helping bring the Windows port to life).
  Try it out, break it, and tell me what sucks:
  GitHub (Mac + Windows releases): https://github.com/gvbytes/BlueSki
  Mac via Homebrew: brew tap gvbytes/blueski https://github.com/gvbytes/BlueSki && brew install --cask gvbytes/blueski/blueski
  Site: https://blueski.gvbytes.com/
- **tools_or_tags**: BlueSki, Skydive, Swift, Rust, MCP, 桌面 Agent
- **external_url**: https://github.com/gvbytes/BlueSki
- **metrics_ref**: {"views":927,"likes":9,"bookmarks":2}
- **raw_comments**:
  1. @ZionE8T：~9 mb in pure swift + screencapturekit + apple speech is clean. love seeing native mac apps skip the 200 mb electron wrapper and keep voice/ocr on device.
  2. @ramziss_：A free open source alternative around 9 MB is a nice constraint. Swift and Rust together make sense when you want a small native app on both Mac and Windows.
  3. @_sai_mum_：blacking out passwords/api keys before screenshots leave the machine is the detail most desktop agents skip. is that detection local too, or part of the vision loop?
  4. @rcpeddada：Running in mac i tried with opus but nothing worked i removed

### [18] GitHubDaily 介绍 DeskDive：OpenAI Skydive 的原生 Rust 开源替代，不到 25 MiB，可通过 MCP 给编码 Agent 接上桌面视觉和操控
- **post_url**: https://x.com/GitHub_Daily/status/2137903995771621397
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-29 21:30:07+08:00
- **title**: DeskDive：不到 25 MiB 的 Rust 开源桌面操控方案
- **content**: |
  DeskDive 是 OpenAI Skydive 的原生 Rust 开源替代方案，单个不到 25 MiB 的独立程序，就能给任意大模型或编码 Agent 接上桌面视觉和操控能力。
  
  官方精简程序包在 14.8 到 19.5 MiB 之间，不带浏览器壳体也不强制显卡，Linux X11 下 1080p 截屏不到 6 毫秒，停止按键响应约 11 毫秒。
  
  能通过 MCP 一键接入 Claude Code、Codex、OpenCode、Cursor、Antigravity 和 GitHub Copilot 6 款工具，也能直接搭本地 Ollama 或 DeepSeek 跑。
  
  GitHub：https://t.co/7WMQhAWsRZ
  
  安全阀放在模型外面这点让人放心，动一下鼠标或按键就立刻暂停并松开键位，高危操作停在本机确认框，MCP 工具自己点不了也绕不过去。
  
  自带实时语音、屏幕标注和只看不点的引导模式，方便让 AI 先在屏幕上圈出设置位置，确认无误再决定要不要交出操作权。
  
  支持 Linux、macOS 和 Windows，没有内置数据统计上传，想在本地稳妥试水 AI 操作电脑的可以装来跑一圈。
- **tools_or_tags**: DeskDive, Skydive, Rust, MCP, Computer Use
- **external_url**: https://github.com/lymvista/DeskDive
- **metrics_ref**: {"views":6172,"likes":83,"bookmarks":115}
- **raw_comments**:
  1. @xiaojiu367688：Linux 用 Wayland 的注意下，README 里写了现在还只能截屏，控制键鼠得用 X11。官方安装包要求 GLIBC 2.39，相当于 Ubuntu 24.04 或更新的系统。Mac 版也还没签名和公证，得先核对文件的校验值，再用 xattr 去掉隔离标记，最后打开屏幕录制和辅助功能权限。
  2. @bashengshi：安全阀放在模型外面是这类工具能不能上生产的分水岭。再补一个验收方法：别只测正常操作，专门测三件事——模型请求高危操作时确认框能不能被它自己点掉、你抢鼠标后它松开键位的延迟、以及断网时本地模型模式会不会把截图偷偷排队等联网再发。这三条过了，才算真把操作权交出去。
  3. @PiggyVoyager：动一下鼠标就立刻暂停这个设计好，比让模型自己判断要不要停靠谱多了。只看不点的引导模式感觉更适合给家里长辈用，AI 圈位置，人自己点。
  4. @ximenchuixuea77：README 里提到，Watch 模式下按暂停，监视或录制还可能继续运行，需要手动停止。用它盯长时间的构建任务，收工时记得点停止。

### [19] GitHubDaily 介绍自托管开源知识库引擎 Synthadoc：入库时把资料编译成互相链接的本地 Markdown 维基，结论带原文件行号，新旧冲突会标出待复核
- **post_url**: https://x.com/GitHub_Daily/status/2137851140930941209
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-29 18:00:06+08:00
- **title**: Synthadoc：自托管知识库，入库即生成带行号引用的本地 Markdown 维基
- **content**: |
  平时往资料库里塞了一堆 PDF、表格、网页和 AI 对话记录，新旧说法打架了没人提醒，问大模型又总怕它凭空编出处。
  
  Synthadoc 是一款自托管的开源大模型知识库引擎，把 PDF、PPT、表格、图片、音视频和网页在入库时就编译成互相链接的本地 Markdown 维基。
  
  每条结论都附带原文件行号引用，新资料和旧页面冲突会自动标出待复核，还能让第二个模型做对抗审查，把夸大其词和缺依据的说法筛出来。
  
  GitHub：https://t.co/Yf8XwXOFh5
  
  跟提问时临时拼片段的做法不同，它在入库阶段就把资料整理成离线可读的普通 Markdown 文件，能在 Obsidian 里直接翻，比锁在黑盒里踏实多了。
  
  实测用小模型入库 17 页文档约花 4 美分，2000 页规模关键词检索约 20 毫秒，5000 页知识图谱 6 秒打开，内置 9 条维护流程和 12 个 MCP 工具。
  
  支持免费在线模型和本地 Ollama，新版还加上了 4 种团队角色权限、HTTPS 和 Docker 部署，需要长期维护个人研究库或团队知识库的朋友可以看看。
- **tools_or_tags**: Synthadoc, 知识库, Markdown, MCP, 自托管
- **external_url**: https://github.com/axoviq-ai/synthadoc
- **metrics_ref**: {"views":2109,"likes":4,"bookmarks":11}
- **raw_comments**:
  1. @zhenniutong：资料库最怕新旧两份说法同时躺着。入库就标出冲突，结论还带原文件行号，比提问时再让模型临时拼片段靠谱
  2. @meta19890102：入库时就附行号引用，这个思路对。我们给 Agent 喂内部文档也踩过坑：旧接口文档和新代码打架，模型会挑一个自信地答。冲突标记比检索准确率更重要，最好还能定期跟代码仓库对一遍。
  3. @Altria_yiu：新旧说法打架没人提醒这个痛点太真实了😅 入库就编成本地Markdown维基，还能自托管，资料库终于能自己管了。

### [20] MoveKit 开源含 711 个动作的健身动作库，并提供无需密钥的 MCP server 和 agent skill，可供 Claude Code、Codex、Cursor、Gemini CLI 调用
- **post_url**: https://x.com/hanakoxbt/status/2137964001854402696
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-30 01:28:34+08:00
- **title**: MoveKit 开源 711 个健身动作库，附 keyless MCP 与 agent skill
- **content**: |
  Claude Code can now build fitness apps using a library of 711 exercises with interactive 3D previews.
  
  No need to build an exercise database from scratch.
  
  MoveKit released an open-source exercise database, a keyless MCP server and an agent skill that gives your coding agent access to its exercise catalog.
  
  What's inside:
  
  > 711 exercises
  > 13 supported languages
  > 16 muscle groups
  > 29 equipment types
  > Interactive 3D previews
  > 12 free unwatermarked animation clips
  > JSON and CSV datasets
  
  Works with Claude Code, Codex, Cursor and Gemini CLI.
  
  Install the skill with one command:
  
  npx skills add movekit-dev/agent-skills
  
  Then tell your coding agent:
  
  "Build a fitness app using MoveKit's exercise database. Add muscle filters, equipment filters and animated exercise cards using the free sample clips."
  
  The interesting part isn't just the database.
  
  It's that your coding agent can work with an existing library of real assets instead of inventing everything from scratch.
  
  Free database:
  https://t.co/ue0FneC3wp
- **tools_or_tags**: MoveKit, MCP, Agent Skill, 开源数据集, Claude Code
- **external_url**: https://github.com/movekit-dev/exercise-database
- **metrics_ref**: {"views":6578,"likes":111,"bookmarks":174}
- **raw_comments**:
  1. @ChrisEsplin：how much did they pay you to post this? movekit is not free and this is the second such as I've bumped across today
  2. @petrusenko_max：12 free clips out of 711 exercises is a tight preview. What does licensing look like once an app needs animations for the rest of the catalog, and does the MCP stay keyless under real traffic?
  3. @GoodGrandPaa：This is awesome! Perfect timing before the new year! Curious to see what the licensing looks like though..
  4. @ychahdoura：Real assets beat invented ones every time. Does the MCP server return the 3D previews too, or just the metadata?

### [21] 自称给 Telegram 和 T3 Code 提过 100+ PR 的贡献者开源自己的 coding agent 工作流，适用于 Codex、Claude Code、Antigravity 等
- **post_url**: https://x.com/Mnilax/status/2137712509570424961
- **kind**: resource
- **category**: 案例复盘
- **published_at**: 2026-12-29 08:49:13+08:00
- **title**: 开源个人 coding agent 工作流：Mergecraft
- **content**: |
  i'm an official Telegram & T3 Code contributor with 100+ PRs.
  
  just open-sourced my exact coding agent workflow
  
  https://t.co/lIXZHuBhxL
  
  works with Codex, Claude Code, Antigravity and others.
  
  save now, thank me later.
- **tools_or_tags**: Mergecraft, coding agent, Codex, Claude Code, 开源工作流
- **external_url**: https://github.com/Mnilax/mergecraft
- **metrics_ref**: {"views":8240,"likes":66,"bookmarks":32}
- **raw_comments**:
  1. @Kantorcodes：Find a problem, show that, then a relevant PR. It's this middle part I keep wondering about. If you can't make it happen on your machine, do you just ignore it, or send it back with the details you have?
  2. @mozhouyansu：Making the agent reproduce and prove the bug before touching any code saves so much review time. Half of the AI PRs I've seen look completely reasonable in the diff until you realize they fixed a symptom instead of the actual repro. Keeping each PR narrowly scoped is what makes this usable across Codex and Antigravity.
  3. @dhairyadarji786：Clean setup - how are you handling verification when switching between Claude Code and Codex on the same repo? In my tests, the biggest friction isn't the prompts, it's keeping checks deterministic so neither agent falsely reports "done."
  4. @Luckyjlg5ir：100+ PRs in and you're just giving away the workflow? respect

### [22] Amjad Masad 发问：如果黎曼猜想被解决了，但身边没有人能理解这个证明，它还算被解决了吗？评论区围绕“验证”和“理解”展开
- **post_url**: https://x.com/amasad/status/2137803751914405904
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-29 14:51:47+08:00
- **title**: 黎曼猜想若被解决却无人能理解，还算解决了吗？
- **content**: |
  If a Riemann Hypothesis is solved and no one is around to understand it, is it still solved?
- **tools_or_tags**: 黎曼猜想, AI 证明, 形式化验证, 开放讨论
- **external_url**: 
- **metrics_ref**: {"views":220534,"likes":3893,"bookmarks":228}
- **raw_comments**:
  1. @Sabo_0101：Solved in the "verified" sense, not the "understood" sense. Formal proofs will force us to separate the two. A Lean proof nobody can explain is a certificate, not knowledge.
  2. @sm106878：Solved for who, is the valid question you are asking.
  3. @FrankRestly：Is this one of those - "If a tree falls in the woods and no one is around to hear it, does it make a sound" type questions?
  4. @Phymon：When Einstein published General Relativity, almost no one understood it at first. We have the (formally verified) solution; now the work is to understand it. If I had an hour to solve a problem, I’d spend 55 minutes defining and understanding the problem and 5 minutes on

### [23] Dax 说自己已经不太用 Claude，但在想：对方安全立场很极端，又知道自己在和他们竞争，会不会因此撤销他的 Claude 访问权限
- **post_url**: https://x.com/thdxr/status/2137983842539417993
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-30 02:47:24+08:00
- **title**: 如果厂商把安全当成生存威胁，会不会撤销竞争对手的模型访问权？
- **content**: |
  i don’t use claude much anymore but i have been wondering
  
  given they have an extremist view on safety, would they revoke my access to claude? given i’m working against them
  
  seems easy to justify when everything is positioned as an extinction level threat
- **tools_or_tags**: Claude, Anthropic, OpenCode, 访问权限, 开放权重
- **external_url**: 
- **metrics_ref**: {"views":41725,"likes":1207,"bookmarks":23}
- **raw_comments**:
  1. @alebogado_dev：they already cut off competitors before, so yeah. the moment your product competes with theirs, safety becomes the terms of service. thats the whole case for open weights on your own disk, nobody can pull that plug
  2. @bobbydiggle：I doubt it. Your too high profile and blasting them on socials would probably cause a lot of damage to their brand.
  3. @habibislop：they would probably rather spy on your traces than ban you
  4. @weswinder：i wouldn't be surprised tbh

### [24] 讨论帖提出：很多业务场景里 AI 智能可能早已超过所需，企业还有必要一直跟着大模型厂商升级吗？并以 Intercom 自训客服模型和 LangChain 的 Raven-1 为例
- **post_url**: https://x.com/inbetaforever/status/2137512957877621237
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-28 19:36:16+08:00
- **title**: 业务智能已经够用时，企业还要不要一直跟着大模型升级？
- **content**: |
  对于很多业务场景而言，AI 的智能水平可能早已远超业务所需。
  
  企业还有必要一直跟着大模型厂商升级吗？
  
  最近看到两家做软件的公司，不约而同地开始自己训练大模型了。
  
  一家是做客服软件的 Intercom，直接从零开始预训练自己的客服大模型 Apex 3。
  
  他们在官方博客中提到了一个很有意思的观察：
  
  通用大模型早就达到了核心客服任务所需的智能水平，过去至少一年，在这些任务上的表现已经没有明显提升了。
  
  另一家是做智能体开发框架的 LangChain，基于阿里的千问，训练了一个专门给智能体做质检的模型 Raven-1。
  
  按照官方测试，达到了 Claude Opus 5.5 九成的专项评测表现，成本却只有它的 1/450。
  
  假设一项业务只需要 70 分的智能，而目前最先进的模型已经达到了 90 分。
  
  大模型厂商每天琢磨的是，如何把智能从 90 分提升到 100 分。
  
  企业每天该琢磨的，可能是如何把获得这 70 分智能的成本，从 100 块钱降到 1 块钱。
- **tools_or_tags**: 企业自训模型, Intercom, LangChain, Raven-1, 成本
- **external_url**: 
- **metrics_ref**: {"views":417,"likes":6,"bookmarks":0}
- **raw_comments**:
  1. @chunghochai：想知道自己只需要 70 分，得先有一套能量出 70 分的评测集。这部分比训练模型便宜，但好像很少有人把它算进成本里。
  2. @jianghanshi：Raven-1 的成本只有 Opus 5.5 的 1/450，这是每次调用的钱吧。LangChain 训练它花的钱、准备数据的人，算进去了吗？调用量要是不大，这笔前期投入摊下来，未必还剩这么多。
  3. @Cabo2287：客服这种场景很适合自训：任务窄、数据多、对延迟和单价敏感。真正的门槛反而是评测，得有一套自己的回归集（真实工单+人工标注的解决率），不然每次换模型都只能凭感觉。自训之后安全和越狱防护也得自己扛。
  4. @PegasusMou23067：「远超业务所需」这句我同意。客服场景卡的是能不能读对订单和运费，模型再聪明也替不了这一步。

### [25] 向阳乔木提出一个做事感觉：AI 时代可能是先找到自己的正反馈循环，再缩短加速循环，最后人跳出来交给 AI。评论区讨论人什么时候该离开循环
- **post_url**: https://x.com/vista8/status/2137851653491654727
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-29 18:02:08+08:00
- **title**: 找到正反馈循环、加速循环，然后人跳出来交给 AI？
- **content**: |
  朦胧有个感觉，AI 时代的做事逻辑可能是：
  
  找到自己的正反馈循环，缩短加速循环，最后人跳出来，交给 AI 做。
- **tools_or_tags**: 正反馈循环, AI 工作方式, 人机协作, 讨论
- **external_url**: 
- **metrics_ref**: {"views":9068,"likes":85,"bookmarks":34}
- **raw_comments**:
  1. @MaycL23360：正反馈循环说得很准，难的是最后那一步：人跳出来。很多人把循环跑快了，却舍不得离开，因为一旦交给 AI，自己就不再是那个被需要的人。缩短循环是效率，跳出来才是判断。知道什么时候不该继续亲手加速，比把循环再缩短一点更难。
  2. @zhenniutong：循环一旦加速，最怕方向本来就偏。人跳出来之前，先写死什么叫完成，不然 AI 只会把错的事做得更快
  3. @jiang_harv34989：人一撤，很多时候反而变成天天盯日志，比自己干还累。真能撒手交给 AI 的事，多半得先满足一条：它跑偏一次你赔得起。
  4. @BlockPos：怕就怕人一跳出来，正反馈立刻变成 AI 给 AI 刷数据。真正能跑通的循环，往往得留个真人在关键节点踩刹车。
