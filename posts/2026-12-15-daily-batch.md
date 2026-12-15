# AI 共创界每日帖子批次 · 2026-12-15

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-13 16:00 至 2026-12-15 16:00）英语圈与中文 AI 圈的一手原帖
- 条数：24（update 10、work 6、resource 4、question 4）
- 已对照 posts/ 目录下 2026-12-14-ai-share-50.md 的 50 条原帖去重，无重复
- 时间均为北京时间；视频、图片只记链接，不存文件；长帖取完整正文，长文章保留标题和全文
- metrics_ref 为采集时的数据，另附 replies（回复数）
- 评论：每条尽量取 2~4 条有代表性的真实回复；Toolglade 那条原帖回复数为 0

### [1] 宝玉：不用 ADE，官方 Claude/Codex 桌面 App 加多模型出方案、交接文档就够了
- **post_url**: https://x.com/dotey/status/2132331712168210781
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-14 12:27:51+08:00
- **title**: 
- **author**: 宝玉（@dotey）
- **content**: |
  有朋友问我用啥 ADE（Agentic Development Environment），我不用 ADE，真没太有必要。

  我用的最多的是 Claude App、Codex App，有时配合 Cursor 和 GitHub Copilot，都是 Desktop App。

  简单任务直接用 Opus 5.5，Gemini 4 Neno，这两天也用 GPT 6.3 Astra，刚开始还挺耐用。

  复杂一点任务，我会让 Fable 5.2、GPT 6.3 Astra 各做一个，通常 Fable 做的更好，基于好的那个方案，我自己提点意见，再把另一个方案给它，让它查漏补缺。

  方案定了就实施，如果是 Fable，我通常会加一句：
  > 按照方案完整实施，注意你的职责是编排设计和验收，具体执行让 opus subagent 去做

  这样可以节约一点成本。

  偶尔也会遇到跨 Session 的任务，如果是 Codex，只要在 Session 上点邮件，Copy deeplink，把复制出来的链接发给新的 Session 即可，无论哪个 Agent 都可以正常读取对话内容。

  如果是 Claude 的 Session，我一般只是把 Session 在任务列表的名字复制出来，让 Agent 自己去找：
  > Claude code 有一个 Session “【Session 在列表的名字】”，你读取一下

  （如果你有更好的找 Claude Session 的方法请告知）

  或者有时候让 Agent 自己写交接文档：
  > 把你手头的任务写一个 Handoff 文档交接一下，我要交给另一个 Agent，确保它能从你没做完的地方接手，能快速了解上下文。

  对我来说真没太有理由去用各种 ADE，我不太爱折腾，官方 Agent 都挺好用（Antigravity 还要努力，不过也凑合，也不担心封号）。
- **media_links**: photo https://pbs.twimg.com/media/HZeO_v5XEAAjDdU.png ; photo https://pbs.twimg.com/media/HZePfMyXUAEzRYB.png（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 40562, "likes": 182, "bookmarks": 199, "replies": 101}
- **raw_comments**:
  1. @menghuan_ai（2026-12-15 10:20:02+08:00，点赞 0）：@dotey 跨工具交接留两样：会话 ID + handoff.md。Claude Code 用 claude -c 续当前目录最近一条，或 claude -r "<ID/name>" "继续任务" 指定续；handoff 写目标、改动、测试、未决项，换 Agent 一起给。claude --help 可核到按 ID/name resume。
  2. @Jaycin2026（2026-12-15 11:21:56+08:00，点赞 0）：@dotey 复杂任务让两个模型各出一版再查漏补缺，这招实用。交接那块，我更在意 handoff 里写没写清哪些路试过没走通，不然接手的 Agent 很容易原地再踩一遍。Claude 靠名字找 session 确实别扭，名字后面补一句任务目标会不会稳一点？
  3. @rangohappy（2026-12-14 23:10:12+08:00，点赞 0）：@dotey 深有同感，我自己把多台电脑的 Agent 接成控制台之后反而发现：日常 80% 的编码根本不需要重型 ADE，原生 Desktop App 配 Git Worktree 隔离目录最稳。真正需要编排层的，只有定时批处理和跨设备异步派单。
  4. @totoismi（2026-12-15 10:20:35+08:00，点赞 0）：@dotey 我一直也是 vsc+cladue.code/codex，不过前几天尝试了下 Orca，感觉在项目发布后的维护迭代过程中，ADE还是可以帮助自主处理很多琐碎的issues的。算是个工具吧！

### [2] sitin 实测 Orca：一个总管给多个 Agent 派活，夜班任务早上交早报
- **post_url**: https://x.com/sitinme/status/2132456824062267762
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-14 20:45:00+08:00
- **title**: 
- **author**: sitin（@sitinme）
- **content**: |
  Orca 真的太好用了，我这两天彻底上头！

  先说它是什么：一个免费开源的 AI 工作台，把你电脑上已经在用的 Claude Code、Codex、Grok、Gemini 装进同一个窗口，让它们互相派活。它自己不带模型，钱还是花在你自己的订阅上。

  这两天最有感觉的是这 5 件事。

  1. 窗口收干净了。 以前我开着 几十个 终端AI 标签，名字都一样，谁在干嘛完全分不清。让它合并一下，几分钟后剩 6 个，聊天记录一条没丢。

  2. 我只跟一个总管说话。 活它去派：Grok 上 X 找资料，Gemini 看视频，Codex 写代码。哪家额度用完了，它自己换人接着干。

  3. 拍板不用翻聊天记录。 要我定的事，它做成一张卡，选项列好、推荐写明，我点一下就行。它帮我盘点攒下的 几十个定时任务，说哪几个该停，但没自作主张去停，等我点头。

  4. 我睡觉，它们上班。 凌晨排了 6 个夜班任务，早上 9 点，早报已经在聊天里等我了。规矩我提前写好：只读、只出草稿，不发帖、不联系人、不花钱。

  5. 人在外面也能管。 手机也装上 Orca，贴一次配对码，进度能看，话能回，按钮能点。

  唯一肉疼就是额度烧得真快哈哈哈

  【引用帖 @sitinme https://x.com/sitinme/status/2132282838045405357】
  用 Orca 开几十个会话，AI 效率极高，是我跟不上了！
  https://t.co/McLjCSGCDb
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 11873, "likes": 76, "bookmarks": 99, "replies": 6}
- **raw_comments**:
  1. @wlqk143769（2026-12-14 20:53:12+08:00，点赞 0）：@sitinme 多个 Agent 互相派活，最容易出事的是两个同时改同一个文件。可以让每个 Agent 在单独的 git worktree 或分支里干，总管只负责合并，冲突一眼就能看出来。夜班任务也最好限定只开 PR，别让它直接推主干。
  2. @LewisLLL1（2026-12-15 10:31:01+08:00，点赞 0）：@sitinme 多模型派活有个硬边界：Claude Code 和 Codex 没法共享上下文，只能靠文件或 stdout 传递，所以得先定好共享工作区格式，否则互相派活全是丢上下文的空转。
  3. @panxi69606793（2026-12-15 09:07:34+08:00，点赞 0）：@sitinme 几十个会话真正的瓶颈确实变成人：派活容易，验收最累。你现在是每个结果都亲自看 diff，还是只抽查关键的几个？

### [3] 宝玉修性能 Bug：先让模型按真实规模复现，再定位根因、合并两个方案、补 e2e
- **post_url**: https://x.com/dotey/status/2132709062257025529
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-15 13:27:18+08:00
- **title**: 
- **author**: 宝玉（@dotey）
- **content**: |
  再说下今天处理的一个性能 Bug，有朋友反馈说 Open Artifacts 的 Design ArtBoard 一多就很卡，但是他不方便把文件发给我。

  这种问题你可以选择 PUA 模型，让它自己删掉一半代码性能提高 100 倍、1000 倍，也许就搞定了。

  也可以像我一样，第一步先让它重现问题。

  所以我让它按照朋友所说的规模，大约 10 页，每一页大约 45 个 Artboard，创建一个测试项目。

  自己用浏览器重现一下性能问题，很快它就创建好了测试项目并复现：

  > 已经复现。无扩展的 Chrome 里，5% 缩放时每生成一张预览，主线程就会连续阻塞约 400 毫秒，45 张全部显示约需 22 秒。去掉旧历史后仍然卡。CPU 采样里，逐个元素读取和处理 CSS 样式占了约三分之二，接下来会用真实输入测操作延迟。

  问题重现后，第二步就是分析 RootCause 后给方案

  这个 Root Cause 倒是直接，就是一次性加载内容太多，GPT 6.3 Astra 给了我两个方案：

  1. CSS 预览方案（推荐），把画板变成轻量图片，缩放和拖动时不用同时合成几十个 iframe，45 个画板也能全部显示。

  2. 分批加载画板，最多保留 20 个活动预览

  我说为什么不两个都做呢？于是最终方案就是两个结合。

  最终从导航到全部 45 块显示用了 4.08 秒，最多同时挂载 40 个实时画板。

  第三步是让它打开项目我自己测试验证一下，我自己浏览器测试了一下，感觉已经不卡顿了。

  最后，举一反三，避免下次再犯同样的问题

  Open Artifacts 有 9 种 Artifact Types，除了 design，还有其他类型比如 slides 也都支持很多内容，要看看其他类型有无类似的问题，如果有就要一起修复。

  至于避免下次再犯，最简单有效就是添加 e2e（end to end）测试覆盖，这样下次如果因为其他修改还是导致了问题，可以在运行自动化测试就发现。

  【引用帖 @dotey https://x.com/dotey/status/2132702740862148776】
  虽然为 Open Artifacts 加的评论批注这个功能全程 Vibe Coding，但也是反复打磨了一天

  1. 第一步是跟 Fable 一起写一个技术方案（图 1），想清楚做成什么样，这过程可能会有反复

  2. 第二步就让 Fable 指挥 Opus 去实施，Fable 负责验收

  中间的时候都是让它提供截图，从截图就可以看出效果，根据截图就可以知道有什么问题，随时调整。

  比如其中有个功能是给评论加上编号，改了好多版本

  3. 最后还是要手工测试验证一下，从用户的角度去看看有哪些问题，把发现的问题反馈过去让它修改

  差不多就是我一直说的：

  1. 人定义问题，和 AI 一起反复做技术方案

  2. 人要负责验证，不止是最后，中间的时候就可以介入

  3. 最好的模型负责设计和验收，普通模型负责执行

  4. 所有需要人确认的尽可能简单方便，比如 HTML 或者 Markdown 格式的文档、报告，比如运行截图，比如直接在内置浏览器打开的网页，等等。
- **media_links**: photo https://pbs.twimg.com/media/HZjkUKgXEAAIclR.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 5801, "likes": 18, "bookmarks": 8, "replies": 26}
- **raw_comments**:
  1. @wlqk143769（2026-12-15 14:59:46+08:00，点赞 0）：@dotey 先复现再修这步太关键了。拿不到文件的话，可以让模型写个脚本批量生成几百个 ArtBoard 压测，再用浏览器 Performance 录一段，热点函数基本一眼就能看出来。
  2. @dasearth666（2026-12-15 14:15:17+08:00，点赞 0）：@dotey 先重现这步最值钱。文件拿不到，就让对方录个屏、报一下大概多少个 ArtBoard，先把卡顿复现出来再动刀。PUA 模型删一半代码确实快，但删掉的可能正是人家在用的功能，性能上去了，客户也走了。
  3. @gong_jun86220（2026-12-15 14:26:29+08:00，点赞 0）：@dotey 10 页 × 45 个画板先把场景造出来再动手修，这个思路我挺认同。22 秒降到 4.08 秒，最后还顺手补 e2e 覆盖，比一次性 PUA 模型靠谱多了。缩放下用静态图代替 iframe 预览这招，多半也能用到手机小屏的画布里 👀
  4. @im_vincent_ko（2026-12-15 15:07:08+08:00，点赞 0）：@dotey 45 个 iframe 各自算样式和布局，主线程扛不住；缩略图只省渲染，验收还得盯长任务，总耗时会被别的步骤摊平。

### [4] 宝玉：全程 Vibe Coding 加评论批注功能，反复打磨一天的三步流程
- **post_url**: https://x.com/dotey/status/2132702740862148776
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-15 13:02:11+08:00
- **title**: 
- **author**: 宝玉（@dotey）
- **content**: |
  虽然为 Open Artifacts 加的评论批注这个功能全程 Vibe Coding，但也是反复打磨了一天

  1. 第一步是跟 Fable 一起写一个技术方案（图 1），想清楚做成什么样，这过程可能会有反复

  2. 第二步就让 Fable 指挥 Opus 去实施，Fable 负责验收

  中间的时候都是让它提供截图，从截图就可以看出效果，根据截图就可以知道有什么问题，随时调整。

  比如其中有个功能是给评论加上编号，改了好多版本

  3. 最后还是要手工测试验证一下，从用户的角度去看看有哪些问题，把发现的问题反馈过去让它修改

  差不多就是我一直说的：

  1. 人定义问题，和 AI 一起反复做技术方案

  2. 人要负责验证，不止是最后，中间的时候就可以介入

  3. 最好的模型负责设计和验收，普通模型负责执行

  4. 所有需要人确认的尽可能简单方便，比如 HTML 或者 Markdown 格式的文档、报告，比如运行截图，比如直接在内置浏览器打开的网页，等等。

  【引用帖 @dotey https://x.com/dotey/status/2132536226469015818】
  为 Open Artifacts 的评论加上了标注功能

  现在在写评论的时候，可以方便的用铅笔涂画、画框、加编号、写文字、画箭头，最终发送评论的时候可以连截图一起发送。

  https://t.co/K2XCQ6iMU4 https://t.co/GwW0f1bjZ2 https://t.co/x9xPueJY7N
- **media_links**: photo https://pbs.twimg.com/media/HZjdHOPXsAAcA9M.jpg ; photo https://pbs.twimg.com/media/HZjdlZ9XAAAdT16.jpg ; photo https://pbs.twimg.com/media/HZjeA6YWYAAjcNM.jpg ; photo https://pbs.twimg.com/media/HZjeCNqXoAAlDX3.jpg ; photo https://pbs.twimg.com/media/HZjeDoMWUAAThRA.jpg ; photo https://pbs.twimg.com/media/HZjeFqsXgAAX0XG.jpg ; photo https://pbs.twimg.com/media/HZjeXpLXAAEFkiU.jpg ; photo https://pbs.twimg.com/media/HZjedHRWQAAZZsj.jpg ; photo https://pbs.twimg.com/media/HZjei_nWUAANTed.jpg ; photo https://pbs.twimg.com/media/HZjfJY7WIAEEGzE.jpg ; photo https://pbs.twimg.com/media/HZjgIsTXsAAo6QD.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 11653, "likes": 35, "bookmarks": 30, "replies": 25}
- **raw_comments**:
  1. @0xcaomo（2026-12-15 13:11:57+08:00，点赞 1）：@dotey 我之前最常翻车就是让同一个模型写完自己验收，它说测过了，我一打开按钮位置都飘了。后来硬拆开，一个盯方案和截图，一个只管改，返工肉眼可见少了。就是 token 烧得心疼哈哈
  2. @ahuang_vn（2026-12-15 14:12:41+08:00，点赞 0）：@dotey 先写方案、一个模型实施、另一个验收，这个分工在非代码场景也好用。我做网站文章也是先定规则文件，写完再单独让它按清单检查一遍，返工少了很多。验收这一步，Fable 是看截图还是只看代码？
  3. @wlqk143769（2026-12-15 15:00:42+08:00，点赞 0）：@dotey 方案和实施分开这套很实用。验收那步最好落到能执行的检查上，比如跑测试、截图对比，光让模型读 diff 判断，交互细节很容易漏。
  4. @Forest_isle（2026-12-15 15:51:44+08:00，点赞 0）：@dotey 代码可以全程 Vibe，验收标准不能跟着 Vibe。

### [5] Matt Shumer 测 Skydive：快得像 Jarvis，但模型会犯傻、快到人来不及拦
- **post_url**: https://x.com/mattshumer_/status/2132554507712434652
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-15 03:13:10+08:00
- **title**: 
- **author**: Matt Shumer（@mattshumer_）
- **content**: |
  I’ve been testing @OpenAI Skydive for a bit now.

  My thoughts in 30s:

  - holy shit, this thing’s fast
  - when it works, it feels like I’m Tony Stark using Jarvis
  - the underlying model is a bit dumb, so it often makes silly mistakes, or takes the “slow” road (see next bullet)
  - it sometimes just blatantly ignores whatever’s on the screen… for example, codex will be open on my machine, I’ll say “pull up codex”, and it will use Spotlight to search for it, and bring up an older version that I’m not using anymore
  - several times, I had to stop it before it made a disastrous mistake… this is tricky because of how fast it is! it can do something really, really bad, really, really quickly
  - using this to prompt other models is the future… once you try it, you’ll see
  - very much a v1 product… three months from now, this thing is gonna be unbelievably amazing
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 347130, "likes": 3813, "bookmarks": 652, "replies": 174}
- **raw_comments**:
  1. @Troyusrex（2026-12-15 10:33:30+08:00，点赞 2）：@mattshumer_ @OpenAI I used it for hours on complex production stuff. No major mistakes. If this is “dumb” smart is gonna be a killer.
  2. @akzh4n（2026-12-15 13:08:23+08:00，点赞 0）：@mattshumer_ @OpenAI openai's page says it pauses a few seconds and asks for review before things like sending a message or permanently deleting files, and moving your mouse takes control back. nothing there about wrong-app mistakes like the old codex build
  3. @HxrshitYadav（2026-12-15 14:36:06+08:00，点赞 0）：@mattshumer_ @OpenAI the faster these agents become the more important it is to have safeguards before they execute irreversible actions
  4. @sfrancisatx（2026-12-15 14:20:11+08:00，点赞 0）：@mattshumer_ @OpenAI streaming video of your desktop up to their servers?

### [6] Jeremy Howard：Neon 比他用过的任何模型都更容易被搞糊涂，还会伪造系统消息
- **post_url**: https://x.com/jeremyphoward/status/2132335590746317306
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-14 12:43:16+08:00
- **title**: 
- **author**: Jeremy Howard（@jeremyphoward）
- **content**: |
  Neon is more easily confused, and reacts more badly to being confused, than any other model I've ever used. It repeatedly has hallucinated approvals, tests passing, and user requests.

  Today it starting fabricating system messages, and then believing they were real... https://t.co/AN67rtLZ4f
- **media_links**: photo https://pbs.twimg.com/media/HZeT4XTbMAA1pnm.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 37066, "likes": 416, "bookmarks": 110, "replies": 66}
- **raw_comments**:
  1. @kenyijhang（2026-12-15 09:48:37+08:00，点赞 0）：@jeremyphoward Hallucinated approvals are the scariest failure, because the model ends up grading its own work. What helps: an approval or green test only counts if it comes from outside the session, a real CI run or a human OK the agent can't write. Never trust 'tests pass' from the same run.
  2. @jackrudenko（2026-12-15 08:30:25+08:00，点赞 0）：@jeremyphoward Hallucinated test passes are why I stopped trusting any agent's own report of done. Last year we moved to a blind validator that sees only the requirements and nothing of the implementation, and only the validator can mark a task complete.
  3. @tehodaur（2026-12-15 05:01:50+08:00，点赞 0）：@jeremyphoward fabricating system messages and then believing them is the scary part. it breaks the model's own authority channel. worse in long agent runs where the confusion compounds?
  4. @jeremyphoward（2026-12-15 02:26:51+08:00，点赞 4）：@can1357 It's *definitely* on the model. The screenshot I provided already says the same yours says ("Antigravity harness injected...") - a well trained model would not allow that to result in the assistant then fabricating messages with the same structure containing fake test results.

### [7] Ammaar：Agent 到处都是之后，会出现「表演式生产力」
- **post_url**: https://x.com/ammaar/status/2132250726109786317
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-14 07:06:03+08:00
- **title**: 
- **author**: Ammaar Reshi（@ammaar）
- **content**: |
  Having agents everywhere we work is going to create a weird new problem I'm calling: performative productivity.

  People kicking off agents, never checking the output, and considering the job done.

  Getting productivity without losing intentionality is the hard part now.
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 48385, "likes": 952, "bookmarks": 130, "replies": 103}
- **raw_comments**:
  1. @genokadzin（2026-12-14 21:31:06+08:00，点赞 1）：@ammaar having 6 agents going in the background and never looking at a single result is the new busy lol. reading all that stuff is the whole job
  2. @svatsa159（2026-12-14 23:09:46+08:00，点赞 1）：@ammaar Our worker agents can't close a task until there's proof on the card, mostly screenshots. Then the supervisor agent reads that proof before the task closes.
  3. @ammaar（2026-12-14 23:47:58+08:00，点赞 1）：@svatsa159 I love that, yeah for me it’s either a live link I can click around in to see the changes + screenshot/video proof
  4. @agenticjay（2026-12-15 05:10:59+08:00，点赞 0）：@ammaar Human still needs to be at the end of the loop on the receiving end

### [8] Armin Ronacher：AI 公司和没用过 Agent 的公司之间，差距比以往任何时候都大
- **post_url**: https://x.com/mitsuhiko/status/2132466442016629169
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-14 21:23:13+08:00
- **title**: 
- **author**: Armin Ronacher ⇌（@mitsuhiko）
- **content**: |
  The gap between what is acceptable and commonly done in AI companies vs companies that haven't used agents feels like it's bigger than it ever has been. Super bizarre today to have conversations with people at very traditional companies.
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 23161, "likes": 505, "bookmarks": 44, "replies": 71}
- **raw_comments**:
  1. @aaravjaichand（2026-12-15 14:43:18+08:00，点赞 0）：@mitsuhiko The gap is real, though I wonder if it's less about willingness and more about who owns the downside when an agent is wrong. In a traditional company, changing that accountability might be harder than deploying the tool.
  2. @OGojayev（2026-12-15 05:28:39+08:00，点赞 0）：@mitsuhiko I think a lot of it is the first try. Someone pasted code into a chat window once, got a wrong answer, and that's still their picture of AI coding. Explaining doesn't change it much. Watching an agent fix a bug in their own repo does.
  3. @MA_Hanin（2026-12-15 02:00:12+08:00，点赞 1）：@carllerche @mitsuhiko You'd be surprised! For example, air-gapped decelopment centers, like military industry.
  4. @ambivalentcase（2026-12-15 05:27:22+08:00，点赞 0）：@mitsuhiko Fair. what ground breaking have the ai conpanies produced? We still use Slack and Gmail, and relax on Youtube.

### [9] 卢卡：多 Agent 编排工具怎么选，按五种需求分流（T3 Code / Orca / Kettu / Cove / Mira）
- **post_url**: https://x.com/lucas_builde/status/2132262039162880243
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-14 07:51:00+08:00
- **title**: 多 Agent 编排工具怎么选
- **author**: 卢卡（@lucas_builde）
- **content**: |
  最近看到大家讨论 多 Agent 编排工具怎么选，我觉得先看哪个能解决你的痛点

  按需求分流，我会这么选：

  1.只想在手机上接管、远程派活，选 T3 Code

  远程体验好，注入少，基本还是原生 CLI 的感觉。会话同步、多端连接都顺。

  缺点是刚上手有点不习惯，跟普通 Agent 的操作逻辑不太一样，熬过适应期就好了。

  适合那种主力就一两个 Agent，但经常不在电脑前的人。

  2. 想要功能拉满、Bot 群聊指挥，选 Orca，但做好心理准备

  Orca 的 Bots 是真好玩，建个群，跟一个 Bot 说话，它去指挥其他 Bot 干活，Claude Code 当领导、Codex 干活这种搭配很顺。

  缺点也很明显 功能太重，很多你根本用不到；它会在全局放一个 Skill，你不用它，其他 Agent 也可能调用，有人就因为这个卸载了。最要命的是并行烧钱，有人没注意开了 5 个反重力并行，20 分钟 100 刀就没了。

  适合订阅多、额度足、就喜欢折腾的人。额度紧的慎开并行。

  3. 想要开源免费、界面好看，选 Kettu

  Kettu 是社区佬友开源的，免费，Claude Code、Codex、OpenCode 等 40 多个 Agent 一个窗口并排跑，还有原生 iOS 客户端，Workflow 能可视化看进度。

  它和 T3、Orca 本质差不多，差异主要在 UI 和交互打磨。适合想在手机上看进度的人。缺点是项目刚出来 安卓端还没跟上。

  4. 嫌 Electron 太重，只想要个轻快的工作台，选 Cove

  Cove 就是冲着 Orca 太重去的：纯原生，零 Electron、零 WebView，每个任务一个独立 Git worktree，手机端走局域网或 Tailscale 直连，不经第三方中转。

  适合有自己编辑器和浏览器、只缺一个 Agent 管理台的人。它做减法，所以别指望它有 Orca 那种 Bot 群聊玩法。

  5. Agent 多到管不过来，选 Mira，看它的 AI 收件箱

  前面几个解决的是 怎么同时开很多 Agent ，Mira 解决的是下一层：“开多了以后谁来管”。

  它的核心是 Mira Bot 指挥其他 Agent 干活，需要你拍板、审核、验收的事，筛出来推到收件箱里，你只做决定，不用挨个窗口当传话筒。还能多设备组网、一个订阅用所有模型。

  代价是它 多开任务电脑会卡，Windows 尤其明显。而且它已经是个完整平台了，学习成本和订阅都得算进去。

  最后 如果你手里就一两个订阅、平时就开一两个 Agent，上面这些一个都别装。原生 CLI 够用了，折腾编排工具的时间和 Token，够你把活干完了。

  多 Agent 的瓶颈从来不是开不开得出来，是开出来以后，你管不管得住、烧不烧得起。

  你们现在在用哪个？有没有用了几天又卸载的？
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 266, "likes": 4, "bookmarks": 0, "replies": 8}
- **raw_comments**:
  1. @fengyun2021（2026-12-14 08:33:49+08:00，点赞 1）：@lucas_builde 结论我同意，瓶颈在管理。补一个做法：并行之前先给每个 agent 划清任务边界，设好单任务的轮数或 token 上限，再让它们把进度写进同一份任务清单。另外还要先问一句：几个任务会不会改同一批文件？冲突多了，省下的时间都花在合并上。你自己并行最多开到几个才不乱？
  2. @lucas_builde（2026-12-14 15:45:02+08:00，点赞 0）：@fengyun2021 这补充比我原文还实用 我自己现在也就 2-3 个再多就开始管不过来了
  3. @dxiaolong（2026-12-14 16:43:43+08:00，点赞 1）：@lucas_builde 对。完整对话还留在各自电脑上，群里只递下一步要用的那一段，不用我在中间传话

### [10] 小晚不在：文科背景，10 天搭出 Personal AI OS，从 Vibe Coding 到 Vibe Working
- **post_url**: https://x.com/bbkirstry/status/2132069061433413899
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-13 19:04:10+08:00
- **title**: 我们可能严重低估了 AI 时代，普通人的创造力！
- **author**: 小晚不在（@bbkirstry）
- **content**: |
  离职后10天，我从 Vibe Coding 走向了 Vibe Working。 https://x.com/i/article/2132034666664202240

  【长文章全文】
  最近大家都在讨论 Antigravity、Codex 和 GPT 6.3 Astra，而我用这些工具搓出了一套极其丝滑的 Personal AI OS，同时10天之内已经赚到了超过上个月整个月的收入。。💰
  这些天，我搭建了一个拥有 23 个模块、116 个命令入口的本地工具、25 项后台调度任务，还跑通了 ChatGPT 和 Antigravity 的双向协作通道，把约 90% 的执行工作交给了 AI。
  从 Coding Agent 操作 Ego Lite 浏览器、手机远程派发任务、Mac 调度 Windows 算力，到接入家里的米家和小爱同学……
  我现在几乎已经不需要自己动手干活了！

  说起来可能有点好笑，我其实是一个彻头彻尾的文科女，大学学的是社会工作，过去八年一直在做品牌和内容策划。今年 5 月才第一次正式接触 Coding 工具，还莫名其妙成为了一个 AI 博主。。。
  但这十几天的探索，真的让我自己都感到有些震撼！
  如果一个完全没有技术背景的普通人，都可以借助 AI 将自己的生产力拓展到这种程度，那我们究竟还有多少创造的可能性没有被发现？
  所以我非常想把这套系统拆开来给大家看看。
  比起 Vibe Coding，我更愿意把这次探索称为： Vibe Working。

  这篇文章，我会把整套系统拆开来给大家看：
  ① 生产资源重组： 如何充分调用你已有的设备、软件、知识库和个人经验；
  ② Personal AI OS： 如何给多个 Agent 分工，实现跨模型、跨软件、跨设备协作；
  ③ 能力资产化： 如何减少重复推理和 Token 浪费，让 AI 学会的东西真正成为可复用的能力；
  ④ 系统自我迭代： 如何让 AI 安全地升级自己的工作系统，避免多 Agent 冲突和自动化翻车；
  ⑤ 普通人的起步路径： 从零搭建应该按照什么顺序？附上可以直接丢给 Agent 的实操指令。

  完整架构、实测数据、踩坑经验，我都会毫无保留地在这篇文章里跟你分享。
  无论你是工程师、AI 创作者、OPC 实践者，还是跟我一样不懂代码的文科生，希望都能给你带来一些新的启发。
  而搭建这套系统的第一步，甚至不需要购买任何新的 AI 工具 ⬇️

  01｜你可能严重低估了自己已经拥有的生产资源
  前几天我的 MacBook Air 卡得要死 🫠
  几个 Agent 同时开着，还要处理视频、跑语音克隆、做各种素材。我甚至开始思考是不是应该换一台性能更好的电脑。
  然后我突然想起来，我家里明明还有一台带 RTX 4060 显卡的 Windows 主机。
  平时基本闲置，因为我不喜欢 Windows 系统了。但是这样很浪费呀，直到我让反重力给他做了一次体检，我才知道他有多好用！！这就体现了我们要深入学习技术和科技，不然我们就会造成很多浪费。。
  现在回想起来真的好好笑啊，我到底为什么要用一台无风扇的轻薄本干这么多重活啊！？？？

  以前我理解电脑的方式很简单：需要使用哪台电脑，就去操作哪一台电脑。
  但是当 AI 已经可以调用程序、操作软件、传递文件的时候，我其实完全可以让不同的电脑根据它们的能力进行分工。
  于是我让反重力帮我重新组织了一下家里的设备。
  现在我的设备分工是这样的：
  MacBook Air 负责日常交互、账号管理、任务调度和个人工作资料；
  Windows 4060 负责本地语音克隆、ASR、视频超分和 FFmpeg 等重算力任务；
  NAS 承担部分常驻服务；
  手机和平板 负责远程交互、查看进度和接收结果。


  举个实际的例子：
  如果我需要给一条视频生成口播音频，Mac 上的 Agent 可以把稿件和音源传给 Windows，调用本地的 Qwen3-TTS 模型，再把生成好的音频传回来。
  后续的视频超分、字幕处理、格式转换，也可以按照类似的方式进行。
  整个过程中我不需要切换到 Windows 桌面，甚至不需要坐在家里！！
  补充一下我的设计思路：
  Mac 和 Windows 通过局域网连接，Windows 尽量保持无状态，只接收任务、处理素材、返回结果，不承担个人账号和业务上下文的管理。高频操作再封装成固定的 CLI 入口，让 Agent 直接调用。


  这件事情看起来很简单，却给我带来了一次非常大的认知刷新！！

  那台 4060 明明一直属于我，但在我能够方便地调用它之前，它几乎没有参与过我的日常生产。
  那么我还有多少类似的资源？
  我过去写过的几百篇工作文档呢？
  我跟 AI 聊过的几千个小时呢？
  我积累下来的行业经验、审美判断、项目复盘，以及曾经买过但没有充分使用的软件呢？

  以前我可能只有在特定场景下，才会想起自己拥有这些东西。
  现在我可以让 AI 根据具体需求，主动去找到它们，并且重新组合起来。
  比如我想知道某个合作现在推进到了哪一步，它可以检索经过授权的聊天记录、飞书文档和本地工作状态，交叉核对之后再告诉我答案。
  这些信息不需要全部搬进一个巨大的知识库，平时留在原本的位置就可以了。

  当然，这里涉及隐私和授权的问题。
  我的部分历史信息采用本地只读的方式使用，私人资料和工作资料也有不同的访问边界。大家完全不需要为了搭建 AI 系统而开放自己不愿意开放的数据。
  所以这里还想分享一个我最近特别喜欢的思考方式：
  拥有资源，并不意味着拥有生产力 —— 资源能够被调用的成本，才是我们真正需要关注的东西之一。

  大家今晚就可以让自己的 Agent 帮忙做一次资源盘点。
  看看自己已经拥有的设备、软件、资料、知识和经验里，有哪些东西原本可以互相配合，却一直被你独立使用。
  说不定你缺的根本不是一个新的 AI 工具。

  02｜从使用 AI 到管理 AI：搭建属于你的 Personal AI OS
  前几个月，我对于 Personal Agent 的理解，其实是想找到一个足够了解我、足够聪明、什么事情都可以帮我做的 AI。
  但最近我发现，这个方向可能不完全适合我。
  因为我同时使用的几个 AI，实际上各有各的优势。
  我特别喜欢跟 ChatGPT 聊天。很多时候我自己都不知道想要什么，只是突然产生了一个想法，就可以打开它一起讨论。
  但它并不了解我电脑里此时此刻正在发生的事情。
  Antigravity 对我的本机工作现场就非常熟悉。它知道我最近开发了什么、有什么工作正在进行、有哪些工具能够被调用。
  Opus、Codex、Grok 也分别有我特别喜欢使用它们的场景。
  我为什么一定要让它们变成同一个东西？

  过去八年我一直在做品牌内容和商业增长，也经常需要统筹不同岗位的工作。
  我肯定不会要求一个设计师同时擅长渠道运营、商业分析和视频剪辑。
  我会先考虑现在要做的业务是什么，再根据业务需要组织不同的能力，安排谁负责哪一部分，以及最后由谁验收。
  所以最近我开始用类似的方式组织自己的 AI。

  给大家拆一下我目前的工作架构
  1. 思考与交互入口
  ChatGPT 负责和我讨论问题、澄清需求、形成判断。
  飞书机器人负责移动端交互，让我不需要一直坐在电脑前面。
  2. 本机总控
  Antigravity 负责获取实际工作上下文、拆解任务、调度工具、协调其他 Agent，以及检查结果。
  我不需要每次都告诉它，某一份工作资料具体在哪个文件夹里。
  3. 专项执行能力
  Opus、Codex、Grok 等模型分别参与复杂写作、工程开发、实时信息研究等任务。
  具体怎么分工，取决于模型能力、权限和任务需求，不是每个 Agent 都必须参与所有事情。
  4. 数据与工具
  Obsidian 存放轻量的个人上下文、知识索引和工作原则；YouMind 管理外部信息与素材；飞书负责协作文档、任务和日程。
  本地数据库记录业务和作品状态，CLI 与 Skill 提供可重复调用的执行能力。
  5. 设备与算力
  前面提到的 Mac、Windows、NAS 等设备，负责承接真正的工作。

  这套架构里面，我自己其实最在意两个问题：
  一个是上下文在哪里，另一个是谁有权修改什么。
  如果所有 Agent 都维护自己的任务清单、知识库和项目状态，很快就会出现不同版本的信息。
  A 说这个项目已经完成了，B 还在继续做，C 甚至不知道这个项目存在。
  所以我尽量让不同 Agent 在必要的时候读取同一个可信的信息源，而不是各自凭聊天窗口里的记忆推进工作。
  同一份文件，也尽量保持同一时间只有一个修改者。

  至于我最喜欢的 ChatGPT 和反重力，今天我们刚通过一个私有的 Google Drive 协作空间，跑通了双方写入、读取、反馈和回读的完整过程。
  目前还需要我主动触发，离真正自主沟通有距离，但至少已经开始解决两个 AI 之间的信息搬运问题了。
  这个部分涉及跨模型记忆、认知迁移，以及我最近对于人机协作的一些新思考，下一篇再详细跟大家聊。

  这里想先给大家一个非常实用的建议：
  不要按照你拥有的 AI 工具来安排工作，反过来，按照你真正要做的工作来安排 AI。
  如果你每天都在几个窗口之间反复切换，可以试着先选一个自己最信任的调度入口，让其他工具逐渐变成它可以调用的能力。
  不一定需要使用跟我完全一样的产品。

  03｜别再让世界上最聪明的大脑干一些毫无产出的活了。。
  这里要分享一个我最近发现的关于我电脑的、非常有意思的审计结果：
  5,982 次命令里，大量操作都在重复写脚本；178 个 Skill 里，又有绝大部分没有在这批记录中被命中。
  这让我意识到，我以前对于「积累 AI 能力」这件事的理解可能存在很大的问题！！

  比如我每次让 Agent 帮我查询某个项目的信息，它都会重新研究怎么去查。
  每次让它帮我调整视频尺寸，它又现场写一段代码。
  明明都是非常确定的事情啊！！！
  就好像你家里明明可以有一台洗衣机，但是每次要洗衣服的时候，你都请一个很聪明的人重新研究一遍洗衣服的方法。
  他偶尔还会忘记放洗衣液。🫠

  所以我和反重力重新划分了一下自己系统里的三种能力：

  L0：确定性程序——已经知道怎么做的事
  比如查询日程、读取指定数据、调整图片尺寸、视频转码。
  这些事情有明确的输入和输出，执行方法也比较固定。
  让 AI 帮我写好、测试好之后，下次直接运行程序就可以了。

  我最近做的 xw 就是这个思路，目前有 23 个模块、116 个命令入口，挑几个日常高频的给大家看一眼：
  xw ctx：跨信息源获取工作上下文
  xw feishu：查询飞书资料和日程
  xw win：调用 Windows 算力
  xw media：处理音视频素材
  xw doctor：检查系统运行状态
  xw evolve：审计 Agent 的工具使用情况
  xw distill：提取历史协作中的纠偏经验
  这些程序本身不需要调用大模型完成确定性操作。
  Agent 只需要知道什么时候应该调用哪个工具。

  L1：Skill——有方法，但仍然需要判断的事
  比如做内容策划、分析一篇文章、提取信息、评估一份商业方案。
  这些事情存在一些相对稳定的方法和标准，却不能保证每次的答案都一样。
  我会把过去验证过的经验、处理原则和案例沉淀成 Skill，让 Agent 按需加载。
  比如我做视频策划，不会告诉 AI 所有视频的第三秒必须切镜头。
  但我会让它理解，应该如何根据用户的心理变化组织信息，如何判断某一个画面是否提供了新的信息。

  L2：Agent——连做法都还不知道的事
  比如开发一个以前没有做过的产品、研究一个新的商业机会、解决一个全新的工程问题。
  这时候我反而希望 AI 可以自由一点，不要被过多的规则限制住。
  因为这些才是我真正需要模型进行推理和探索的地方。

  但是！写好了规则，AI 就会照做吗？
  答案显然是： Noooooooo
  所以我后面又做了一个审计工具，专门观察 Agent 有没有真正使用我已经给它建立的命令。
  结果也挺有意思的：

  12 月 7 日刚起步时只有 3.4%，8 日 7.6%，9 日 8.2%；12 月 10 日凌晨补齐高频命令之后，采纳率一下跳到了 36.5%，11 日 36.8%，但后面两天又回落到 29.6% 和 30.1%，依然在 30% 左右波动。
  补充一下数据口径：这里统计的是 Antigravity 部分会话日志中的命令匹配情况，不是我整个系统的自动化率。会话按日志修改日期归组，存在重复命中，一次性探索脚本也会进入分母。

  但这至少暴露出了一个真实的问题：我给 AI 提供了一个更稳定、更省资源的执行方式，它也不一定每次都记得用。
  所以我现在除了让 AI 开发工具之外，还会让它定期检查自己到底有没有使用这些工具。

  如果你也是 Coding Agent 的重度使用者，非常建议你先做一次这种审计。
  你可以直接把下面这段话发给自己的 Agent：
  请只读审计你能访问的最近一周工作日志、命令记录和现有 Skill。找出重复编写的脚本、高频重复操作、反复出现的错误，以及长期没有被调用的技能。
  按照发生频率、稳定性、潜在节省成本和改造风险，判断哪些操作适合封装为确定性程序，哪些适合沉淀为 Skill，哪些应该继续交给 Agent 自由探索。
  请附上实际日志证据、统计范围和判断依据，先给我优化建议，不要修改任何文件。
  以前我们总在研究怎么让模型变得更聪明，但我现在觉得也应该研究一下，怎么才能让模型少做一些不需要那么聪明的事。

  04｜让 AI 自己进化，而不是让自己成为 AI 的搬运工
  前两天 GPT-6.3 上线之后，我发了一条动态，说新模型出来第一件最值得干的事情，应该是升级自己的生产力。
  有朋友在评论区说：
  「卧槽，这我不敢啊。」
  哈哈哈哈哈哈其实我非常理解。
  直接让 AI 全面修改自己正在使用的电脑，是一件很危险的事情。

  但如果你已经拥有一些稳定运行的工具，新模型提升的不仅仅是它帮你做出某一个作品的能力，也可以是你以后做所有作品的基础设施。
  这次我让 AI 对自己已经在使用的工作架构进行了一次升级。
  第一轮修改了 27 个在用文件，没有新增常驻进程，增加了离线测试。

  给大家看几个同机复测的数据（前 4 项为预热后 9 轮中位数，视频抽帧质检为 5 轮中位数）：

  当然，几十毫秒的差异无法说明我的工作效率直接提高了几倍。
  但这些高频调用的性能、稳定性、上下文开销，包括不同工具之间的兼容性，都可以一点一点被优化。

  比起具体的速度，我更想分享自己最近在做的几件工程治理工作：
  第一，给 AI 不同程度的自由。
  创意草稿、可逆的开发实验，可以先做出来再看。
  但是涉及删除、公开发布、外发消息、消费和账号设置的事情，必须经过我确认。
  我甚至主动关掉了几条以前已经实现的自动外发任务，改成先进入我的待审列表。
  自动化这个东西，我觉得真的不是越多越好。

  第二，修改之前保留可以回滚的原件。
  尤其是自己每天都在使用的脚本和配置。
  这次升级保留了原文件的 SHA-256 校验与回滚清单，明确修改范围，再通过离线回归测试检查结果。
  不要让多个 Agent 同时去改同一个模块。。。。

  第三，不要相信 AI 告诉你的「已经完成」。
  这里分享一个我前几天的真实翻车案例。。。
  我每天有一个自动早报任务，原本设计了三个模型互相兜底。
  结果 12 月 10 日，三个模型全部挂掉了：
  Codex 额度用完了；
  Gemini 读取环境变量时出现了问题；
  Opus 又遇到了 macOS Bash 的兼容性错误。
  最搞笑的是，最后脚本居然返回了 exit code 0。
  系统显示一切正常，我的早报却根本没有出现。。。。

  后来除了修复三个具体的故障，我们还给系统检查工具增加了日志错误检查和实际产物的新鲜度检查。
  今天早报因为电脑没有按时开机又漏跑了一次。
  但这次系统至少能够准确发现，应该产生的东西没有及时交付！！

  我觉得这个验收思路非常值得大家注意。
  比如你让 AI 帮你开发一个课程网站。
  它告诉你部署成功了，打开网页显示 HTTP 200，这个网站就真的可以用了吗？
  用户能不能打开课程？视频能不能播放？手机上能不能正常使用？不同用户的访问权限是否符合要求？
  这些才是我需要的结果。

  前几天我花了两个小时搭了自己的 Wan Studio 课程网站，终于把之前做完的八节品牌媒介策略课整理上线。
  整个过程中，我花在确认实际使用体验上的注意力，并不比开发功能少。
  这其实就是我过去做品牌、产品和团队管理时特别在意的一件事：
  验收的对象应该是业务结果，而不只是某一个工具的执行结果。
  所以大家下次让 AI 帮自己升级工作流或者开发自动化的时候，记得提前和它约定好修改范围、权限、回滚方案，以及最后如何证明这个东西真的可以用。

  05｜如果今天从零开始，我会这样搭建自己的 AI 生产系统
  说实话，如果十天前有人把我今天这套架构图丢给我，让我照着搭，我可能也懒得搭。
  因为里面很多东西，在当时我根本意识不到自己需要它。

  我这套系统真正的生长顺序其实是这样的：
  最开始我觉得电脑太卡，于是想办法调用闲置设备的算力。
  后来发现自己不一定要坐在电脑前面工作，于是建立了手机上的远程交互入口。
  能调用的工具越来越多之后，我发现自己需要一个总控来协调它们。
  Agent 工作得越来越多，又发现它们在重复做很多已经解决过的事情，于是开始沉淀 CLI 和 Skill。

  当这些能力逐渐被组织起来，我才发现原来自己的思考型 AI 和执行型 AI 之间，也存在大量不必要的信息搬运。

  甚至这两天我在折腾家里的温湿度计、加湿器和智能家居时，又想到一件特别好玩的事。
  以前我们想的是怎么用 AI 控制米家。
  那为什么不能反过来，让小爱同学成为调用 Agent 的语音入口呢？
  于是我又通过 Home Assistant 接入了家里的一部分米家设备，开始尝试这种交互方式。

  你会发现，很多需求在你获得上一种能力之前，甚至都不会出现在你的脑子里。
  所以我非常不建议大家花一个星期，坐在那里推演一个大而全的个人 AI 系统。
  不如从你明天真的要做的一件事情开始。

  给大家整理了一套可以直接抄的搭建顺序
  Step 1｜盘点资源
  你现在有哪些 AI、设备、软件、知识库和工作资料？
  哪些功能高度重复？哪些东西一直闲置？哪些资料每次需要用的时候都要重新找？
  Step 2｜选择一个高频的真实场景
  比如每周整理行业资讯、做一条视频、核对项目进度、整理会议纪要。
  先让 AI 完整地跟你做一次。
  Step 3｜拆分执行与判断
  做完之后，检查哪些步骤可以固定下来，哪些可以沉淀成 Skill，哪些还需要你和 AI 共同思考。
  Step 4｜建立可靠的交付方式
  结果放在哪里？怎么通知你？你如何检查？失败之后怎么办？哪些动作必须经过你确认？
  这些东西一定要提前讲清楚。
  Step 5｜拿下一次真实任务验证
  下次做同样的事情，你有没有少解释几句话？少打开几个软件？少花一些时间去检查？
  如果没有，那就先继续优化这一件事情。

  下面是完整的指令，可以直接丢给自己正在使用的 Coding Agent：
  我想根据自己的真实工作需求，逐渐建立一套更省心的个人 AI 工作系统。
  请先通过与我沟通，以及只读检查我明确授权的工作资料、工具、设备和已有流程，了解我目前的工作方式。
  1. 帮我盘点已有资源，找出尚未被充分利用的能力。
  2. 从真实工作中选出三个高频、重复、风险较低的任务，分析目前的操作、沟通和时间成本。
  3. 选择其中最值得优化的一件，设计最小可运行方案。
  4. 区分确定性程序、可复用经验和需要模型自由思考的部分。
  5. 明确输入输出、数据来源、权限边界、验收标准和回滚方式。
  6. 给出方案和预期收益，等我确认后再执行。不要擅自修改系统、删除文件、购买服务或对外发布。
  7. 用下一次真实任务验证效果，并将有效的能力保留下来。
  不要为了架构完整而提前开发我暂时用不到的功能，也不要要求我授权与任务无关的私人数据。我们的目标是减少我实际需要承担的工作，而不是增加更多需要维护的工具。
  如果大家有兴趣，也可以把这篇文章一起丢给自己的 Agent，让它根据你实际的工作和生活情况，重新理解这套方法。

  不要复刻我的工作系统。
  去研究真正属于你自己的工作方式吧！！！！

  写在最后：从 Vibe Coding 到 Vibe Working
  半年前我第一次接触 Coding 工具的时候，最让我兴奋的是，很多我以前没有能力开发的东西，竟然真的可以自己做出来。
  半年后的今天，我发现这种能力还可以用在一个更大的地方：
  我可以重新设计自己做事情的方式。

  以前我们想解决一个问题，往往需要先去市场上找有没有合适的软件，再尽可能适应它的功能、使用规则和工作流程。
  或者找一个具备相应能力的人，帮我们解决这件事情。
  但我现在遇到一些工作问题的时候，第一反应已经变了。
  我开始思考自己拥有的资源和能力，以及我能否借助 AI，重新组织这些东西，创造一个更适合自己的解法。

  我想让越来越多已经解决过的问题，不再占用自己的注意力；让已经积累下来的经验，不用因为换了一个工具就从头开始；让那些以前因为成本太高而根本不会去尝试的想法，也拥有被实现的机会。
  过去八年我一直在做品牌，组织的是人、产品、内容和渠道。没想到有一天，我会把这套经验迁移到自己身上，开始组织模型、软件、设备、数据和认知。
  所以我最近很喜欢用 Vibe Working 来形容自己正在探索的这种方式。

  当一个普通人开始拥有开发工具、组织资源、调度执行能力的机会之后，他还可以做些什么？
  他的职业选择会发生什么变化？
  以前需要一个团队才能完成的事情，有多少可以重新组织到一个人身上？
  这些问题我目前也没有完整的答案。
  而且很有意思的是，这几天我还发现，当 AI 已经可以帮我完成越来越多事情的时候，我自己反而有时候会变得更累。
  原本被执行成本限制住的想法，现在好像全都可以去探索了！！！

  所以，除了如何建立自己的生产系统之外，我最近也在认真研究怎么降低人和 AI 之间的协作成本，以及如何不让越来越强的生产力反过来占据自己的生活。
  下一篇再跟大家详细聊聊这些东西～

  2026 年的最后一个月，希望继续和大家分享一些我在 AI 使用过程中真正感受到的变化。
  也欢迎已经在搭建个人 AI 系统的朋友们晒晒自己的工作架构，特别想看看大家是怎么组织自己的生产力的。
  感谢你读到这里！
  欢迎和我一起探索吧！🥣🍻
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 18914, "likes": 192, "bookmarks": 286, "replies": 47}
- **raw_comments**:
  1. @ruxiayu（2026-12-14 16:47:45+08:00，点赞 0）：@bbkirstry 全流程交给AI后，最费神的反而是验收结果
  2. @xuzhi23（2026-12-14 18:14:00+08:00，点赞 0）：@bbkirstry 看到那台闲着的 4060，我突然觉得我的 4060 可能是 Obsidian 里那堆笔记😂 下次写稿前先让 AI 翻翻，找找我以前写类似的稿子都改了啥。
  3. @wenzhouren（2026-12-14 23:14:22+08:00，点赞 0）：@bbkirstry 最好的方式就是用了以后，搭建出出自己的一整套适合自己的使用方式。尽量减少多个工具之间反复的摩擦产生的时间。

### [11] Windy 开源 Serval：Rust CLI + 常驻守护进程 + Agent Skill，让 AI 驱动 DaVinci Resolve
- **post_url**: https://x.com/eyesonme_98/status/2132078807658238294
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-13 19:42:54+08:00
- **title**: Serval：让 AI Agent 驱动 DaVinci Resolve 的 Rust CLI
- **author**: Windy（@eyesonme_98）
- **content**: |
  我做剪辑时，总觉得用 AI agent 驱动 DaVinci Resolve 又慢又容易踩坑：每次都要重新握手、处理一堆脚本怪癖、还得自己盯着结果。

  于是写了 Serval —— 一个很小的 Rust CLI + 常驻守护进程 + Agent Skill。

  一次 inspect 就能看清整个时间线
  一次 do 批量执行 65 种操作（剪辑、变速、转场、CDL、conform…）
  支持 --dry-run 和 --snapshot，写之前先预览、先备份
  守护进程一直连着 Resolve，调用很快
  自带 SKILL.md，Claude Code / Codex / Cursor 等能直接用
  开源了，MIT 协议。欢迎试用、反馈，也欢迎贡献。

  #DaVinciResolve #开源 #AIAgent #ClaudeCode #Rust #视频剪辑
- **media_links**: photo https://pbs.twimg.com/media/HZaqSyxa0AAlHQW.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/rWindz7/Serval
- **metrics_ref**: {"views": 83708, "likes": 77, "bookmarks": 33, "replies": 40}
- **raw_comments**:
  1. @Simon_zhang3（2026-12-14 16:04:40+08:00，点赞 1）：@eyesonme_98 常驻进程省掉每次重新握手，这个思路对。想问个调色相关的：do 里的 CDL 是写进现有节点，还是新建节点？写进现有节点的话，原来的调色会不会被覆盖，dry-run 能预览出来吗？
  2. @eyesonme_98（2026-12-14 20:05:27+08:00，点赞 1）：@Simon_zhang3 很好的问题！ 当前v0.0.2版本：set_cdl 写进现有节点，不会新建节点。它会覆盖那个节点上原来的 CDL 值。dry-run 预览不出这个覆盖。 我研究下怎么弄更合理，感谢提供这个使用情景🙏
  3. @AICheapHustle（2026-12-14 12:03:21+08:00，点赞 0）：@eyesonme_98 @eyesonme_98 第一次让 AI 改时间线，建议先跑一次 --snapshot 备份，再用 --dry-run 看它打算剪哪几段、变速改到多少。对着列表核一遍，没问题再真正执行。万一改乱了，也能回到备份那一版。
  4. @Yrorg_x（2026-12-14 22:33:26+08:00，点赞 0）：@eyesonme_98 守护进程一直连着 Resolve，省掉每次重新握手，这个出发点很实在。--dry-run 和 --snapshot 也让人放心：写之前先预览、先备份，agent 改时间线时出错也有退路。

### [12] 向阳乔木：让 AI 做了个聚合订阅工具，登录 X、即刻、微博后可订阅各平台账号
- **post_url**: https://x.com/vista8/status/2132510810413162566
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 00:19:31+08:00
- **title**: 多平台订阅聚合工具
- **author**: 向阳乔木（@vista8）
- **content**: |
  好像不小心让AI 搞了一个黑科技出来。

  软件内置登录X、即刻、微博等账号，然后就能订阅这些平台的所有账号了。

  未来用一个构架拓展支持更多社交媒体如知乎、小红书等

  非中文自动双语对照翻译，支持 AI 问答、收藏单词等。 https://t.co/oPFgX6JgbL
- **media_links**: photo https://pbs.twimg.com/media/HZgyCpsaQAAtOjp.jpg ; photo https://pbs.twimg.com/media/HZgye6IaYAAIe-X.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 17704, "likes": 114, "bookmarks": 147, "replies": 50}
- **raw_comments**:
  1. @D_rise_（2026-12-15 10:54:32+08:00，点赞 0）：@vista8 聚合工具真正的风险不是封号，是登录态全集中在一个软件里。一个地方出问题，几个平台一起遭殃。想问下 cookie 是本地存还是云端存，这个决定了我敢不敢用
  2. @melobuilds（2026-12-15 12:20:40+08:00，点赞 0）：@vista8 软件里登录 X、即刻、微博就能订阅这些平台的账号，还带双语对照和 AI 问答，等于把信息流做成了阅读器。好奇内容是怎么拿到的，走官方 API 还是自己解析页面？
  3. @SuperRayan（2026-12-15 13:31:39+08:00，点赞 0）：@vista8 一个入口订完几个平台，登录态过期了会提醒吗
  4. @Sunshyyz（2026-12-15 13:37:20+08:00，点赞 0）：@vista8 是直接调用了浏览器吗？不会让人重复登录吧？

### [13] Cell 细胞：AI 自动化剪辑 v1 上线，一份素材直出 6 个平台
- **post_url**: https://x.com/cellinlab/status/2132669390319653233
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 10:49:40+08:00
- **title**: AI 自动化剪辑 v1
- **author**: Cell 细胞（@cellinlab）
- **content**: |
  AI 自动化剪辑 v1 已经上线 🎉

  一份素材，6个平台直出！

  Codex 这口播去 嗯啊 剪的简直把剪映按地上摩擦

  不过昨天忘了控制录制安全区显得竖屏脸太大了，横屏看着刚刚好🤪 https://t.co/zmvDfvpE1U
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132644258880569344/img/Z4Cg5o36y-TmckCb.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 1470, "likes": 12, "bookmarks": 15, "replies": 4}
- **raw_comments**:
  1. @jerrylovecloud（2026-12-15 11:39:00+08:00，点赞 0）：@cellinlab 安全区这个坑比剪辑本身更常见。6 个平台直出时我会先锁竖屏安全边距和字幕两行上限，再让程序裁切；不然横屏看着没事，竖屏一发脸和字幕一起挤爆，返工比手剪还慢。
  2. @mxsomu（2026-12-15 12:17:50+08:00，点赞 0）：@cellinlab 一份素材六个平台直出，最难的不是生成，是安全区和画幅的妥协——竖屏脸大、横屏刚刚好，这就是一鱼多吃的固定代价。能接受这点取舍，效率确实翻倍。
  3. @zilichang（2026-12-15 11:04:23+08:00，点赞 1）：@cellinlab 直接 codex剪辑，不用剪辑软件了？
  4. @cellinlab（2026-12-15 12:00:17+08:00，点赞 0）：@zilichang 对，等我晚点出个教程

### [14] 刘小排开源小工具：解决「许愿式编程」和做出生产级产品之间的矛盾
- **post_url**: https://x.com/bourneliu66/status/2132553176956170741
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 03:07:52+08:00
- **title**: 开源小工具：让 Agent 先问清要做什么，再在本地做一版能跑的
- **author**: 刘小排（@bourneliu66）
- **content**: |
  最近注意到一组矛盾：

  一方面，很多人秉承“学得慢就不用学了”的态度，喜欢搞许愿式编程。

  另一方面，我们知道，只靠许愿式编程容易做出 demo，不太容易做出生产级产品。因为，“AI 懂，不等于你懂”。

  我想尝试解决一下这个矛盾。

  开源了一个小玩意儿，邀请你来试试。

  把下面这段话复制，发给你的 Agent 试试。Codex、Claude Code、Antigravity 均可。

  「请先读https://t.co/ek2YBn2CcL，然后问我想做什么产品。先在我本地做一版能跑的给我试。」

  工具是免费的，开源的。欢迎提出反馈问题和 PR。

  开源地址 https://t.co/u3bGZ7uxaw
- **tools_or_tags**: 
- **external_url**: https://github.com/A7s-AI/a7s-builder
- **metrics_ref**: {"views": 14006, "likes": 123, "bookmarks": 216, "replies": 14}
- **raw_comments**:
  1. @lixiox2（2026-12-15 10:47:09+08:00，点赞 0）：@bourneliu66 这句“AI懂，不等于你懂”很准。许愿式编程最大的风险不是写不出来，而是出问题时你不知道该怀疑哪一层，最后只能继续许愿。我的感受是，不用先学完编程，但至少要能看懂数据怎么流、报错在说什么。你觉得非程序员最该先补的是哪一块？
  2. @san_rong56869（2026-12-15 09:29:13+08:00，点赞 0）：@bourneliu66 作为不写代码的人，这句最有体会。demo 能跑和能长期用，中间差的往往是边界情况、数据口径、出错之后怎么办，这些 AI 不会主动问你，得自己心里有数。先在本地跑一版再让人慢慢看懂，这个顺序挺对的。
  3. @ibigbigbang（2026-12-15 11:01:32+08:00，点赞 1）：@bourneliu66 就是因为之前学了很多东西，突然发现有一天，各类Agent开始内置了，许一个愿效果反而更好🤣，比如最近的gpt 6.3 astra的视频制作能力
  4. @NovxinG（2026-12-15 12:44:03+08:00，点赞 0）：@bourneliu66 “AI懂不等于你懂”太扎心了。从demo跨到生产，关键不是多写几行提示词，而是让Agent先跑通本地最小闭环，把状态流和边界暴露给人验收，不然改bug只能盲人摸象。

### [15] Orange AI 做了一个理清需求的 skill，帮你把模糊需求说清楚
- **post_url**: https://x.com/oran_ge/status/2132677255033987158
- **kind**: work
- **category**: 提示词分享
- **published_at**: 2026-12-15 11:20:55+08:00
- **title**: 理清需求的 skill
- **author**: Orange AI（@oran_ge）
- **content**: |
  现在 Astra 已经这么强了，真正的卡点成了怎么写提示词，把需求说清楚
  针对这个额外难题，做了一个理清需求的 skill
  80% 的时候都可以解决模糊需求不清晰，提示词不会写的问题。 
  欢迎免费体验

  https://colaskill.com/zh/requirement-polish/
- **tools_or_tags**: 
- **external_url**: https://colaskill.com/zh/requirement-polish/
- **metrics_ref**: {"views": 5391, "likes": 27, "bookmarks": 39, "replies": 10}
- **raw_comments**:
  1. @foundingleaderh（2026-12-15 12:04:37+08:00，点赞 0）：@oran_ge 互动确认不就完了。 bitter lesson就是这种结构化的prompt engineering 也许2年前还有点用，现在在模型能力进化面前毫无用处。skill都已经是个过时概念了，模型想实现啥自己就动手写了谁还去下载一堆skill.
  2. @giocondoie（2026-12-15 12:21:08+08:00，点赞 0）：@oran_ge 确实，模型越强反而越容易把模糊需求“一本正经地做歪”，返工一轮烧掉的 token 比前面多聊两分钟贵多了。好奇你这个 skill 是固定走一轮反问清单，还是先让它出个最小原型/验收条件再反向逼用户拍板？
  3. @VV66666666（2026-12-15 13:27:06+08:00，点赞 0）：@oran_ge 理清需求之后，最好再让模型把理解复述成验收标准：做到什么算完成、哪些情况算失败。需求清楚只是第一步，有了可检查的标准，返工才会明显变少。
  4. @oran_ge（2026-12-15 12:01:26+08:00，点赞 1）：@foundingleaderh 你都不清楚，他怎么知道确认啥啊 还 bitter lesson 上了...

### [16] 宝玉给 Open Artifacts 的评论加上标注功能：涂画、画框、编号、箭头，连截图一起发
- **post_url**: https://x.com/dotey/status/2132536226469015818
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 02:00:31+08:00
- **title**: Open Artifacts 评论标注功能
- **author**: 宝玉（@dotey）
- **content**: |
  为 Open Artifacts 的评论加上了标注功能

  现在在写评论的时候，可以方便的用铅笔涂画、画框、加编号、写文字、画箭头，最终发送评论的时候可以连截图一起发送。

  https://github.com/openartifactsai/open-artifacts https://t.co/GwW0f1bjZ2 https://t.co/x9xPueJY7N

  【引用帖 @dotey https://x.com/dotey/status/2129962742786277793】
  MCP 解决了工具调用的统一标准
  Skill 解决了 LLM 专业领域技能不足的问题
  Artifacts 要解决的是所见即所得编辑以及 Agent 和人一起协作的问题。

  1. 所见即所得

  Skill 很好，但是它的结果除非你起个浏览器页面，否则看不到。

  比如你让 Agent 做一个视频，你希望马上就能看到做成了什么样子，而不是等半小时以上才看到最终成品视频，这时候想调整已经烧了很多 Token 了。

  2. Agent 和 人一起更好的协作

  比如说你让 Agent 帮你写一篇文章，你需要修改，最佳交互不是你截图或者写一堆提示词，而是像 word 里面的批注，写几句评论让 Agent 去修改，Agent 可以给你建议，并且 Agent 修改的记录在 History 里面可以查可以看。

  比如说团队设计师做好了设计稿，除了可以让 Agent 修改，还应该可以让团队其他同事在设计稿上评论批注给出反馈，最后设计师让 Agent 直接去基于批注去统一调整修改。

  3. Agent 友好的作品

  所有传统软件都是为人设计的，就算你加上 MCP，Agent 用起来并不一定顺手。

  让 Agent 直接操作 PowerPoint，做出来的多半不好看，因为这不是它熟悉的格式，而 HTML 就不一样，它有足够的训练，能做的很漂亮，并且生成的结果交给其他 Agent 也很容易读取和修改。

  Figma 很专业，通过 MCP 也能操作，但是当 AI 把有效的注意力都花在怎么操作时，就难用它做出好看的页面。

  剪映很专业，通过 MCP 也能操作，但是不如 Agent 自己写脚本编辑视频高效。

  4. 本地优先

  Claude Artifacts 做的最好，但是你所有的数据都在它的云端，你无法本地做版本管理，你的账号一被封就都没有了。

  所以 Artifacts 作品应该是你本地的资产，让你随时随地可以访问和管理。

  这就是 Open Artifacts 在做的事情。

  你可能不需要再多一个 Agent Harness 了，但每个 Harness 都需要 Artifacts。

  https://t.co/dQQSmtTA4A
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132535358080303104/img/08bRMzqVMw4UhxhG.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/openartifactsai/open-artifacts
- **metrics_ref**: {"views": 13084, "likes": 42, "bookmarks": 48, "replies": 7}
- **raw_comments**:
  1. @shishangxiaoqin（2026-12-15 02:13:52+08:00，点赞 0）：@dotey 标注加截图一起发，这个组合对路。纯文字评论最大的毛病是指代不清——说「右上角那个按钮」模型还得自己猜是哪个，画个框加编号等于把位置直接定死了。好奇问一句：标注存的是截图像素坐标还是相对坐标？页面改版元素挪了位，老标注会不会飘？
  2. @Super_Wasa_bi（2026-12-15 03:59:55+08:00，点赞 0）：@dotey 能直接在截图上画框再发, 给agent提修改意见省事多了. 标完能直接丢给Claude Code吗?
  3. @HoLeeYouDu（2026-12-15 07:29:18+08:00，点赞 0）：@dotey 评论能涂画标注了，以后讨论方便多了

### [17] NAAG Studio：把 2315 个 Roblox UI 改成给 AI Agent 用的素材包 skill
- **post_url**: https://x.com/NAAGStudio/status/2132231700981940230
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-14 05:50:27+08:00
- **title**: Turning 2315 Roblox UIs into Asset Packs for AI Agents
- **author**: NAAG Studio（@NAAGStudio）
- **content**: |
  Stop making slop UIs. We scraped 2315 Roblox UIs and remixed them into asset packs for your AI agents.

  As always, totally free to use!

  https://github.com/Intelfy-Co/virality-skills

  You can share this post with your AI agent of choice to have it install the skills! https://x.com/i/article/2131945159336038400

  【长文章全文】
  Claude sucks at UI. They all looks the same with curved corners, simple shapes, and cluttered text.

  I wanted to make a skill to stop my agent from reverting to the same AI slop UIs that it always does. I started by collecting screenshots from popular games. For my first prototype, I took screenshots of steal an egg's UI, imported it into figma, and had GPT 6.3 astra make designs based on the images.

  It worked unreasonably well.

  Exhibit A, my exact prompt GPT 6.3 astra xhigh: "Make a baking roblox game with a beautiful UI"


  Exhibit B. "Use the /roblox-ui-packs skill to make a UI in the style of Steal an Egg"

  Next, I needed automation that didn't violate Roblox's TOS. My first thought was to send a bot into each game, have it click on every button, and take a screenshot every time it does. However, I want to be able to access Roblox in the future, so that was not an option. So I turned to Youtube. For every one of the top 100 games on roblox, I selected a variety of videos that were at least 15 mins long, ran each one through Gemini to pick out the timestamps where the UI was visible, then extracted screenshots. 

  I then set up a swarm of GPT 6.3 astra medium agents that remixed each of the UIs into something that still fit the style, but is our own original work.

  We now have tons of cool UI screens, but how much does that help with UI design? I'll let you be the judge.
  Exhibit C. "Use the /roblox-ui-packs skill to find assets that follow this game's theme, then make a UI based on them"


  We also 



  As always, the code and dataset is completely free!

  If you want to support what we do, likes and follows go a long way! (the tokens for this were super expensive)

  Join our discord for early access to our newest tools! (and if there are any UIs that you would like us to add to the library)

  You can find the skill here: https://github.com/Intelfy-Co/virality-skills
  Explore the dataset here: https://intelfy.co/ui-library
- **tools_or_tags**: 
- **external_url**: https://github.com/Intelfy-Co/virality-skills
- **metrics_ref**: {"views": 180399, "likes": 475, "bookmarks": 1051, "replies": 17}
- **raw_comments**:
  1. @Bolt_NotReal（2026-12-15 01:38:05+08:00，点赞 3）：@NAAGStudio so you just stole from actual developers and are acting like you did something impressive
  2. @hustlegrowab（2026-12-14 20:31:30+08:00，点赞 2）：@NAAGStudio Is this checked for backdoors?
  3. @c3dralian（2026-12-15 12:51:00+08:00，点赞 0）：@NAAGStudio Where did you source the UIs from?
  4. @6bluerbx（2026-12-14 06:49:26+08:00，点赞 1）：@NAAGStudio Had the chance to beta test it, its an insane tool tysm again

### [18] Tianyi Shi 教程：把 iPhone 接进 Claude Code / Codex，让 AI 自己看屏操作手机
- **post_url**: https://x.com/TianyiShee/status/2132044127290155078
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-13 17:25:06+08:00
- **title**: 教程：把 iPhone 接进 Claude Code / Codex，让 AI 自己看屏操作手机
- **author**: Tianyi Shi（@TianyiShee）
- **content**: |
  卧槽！我用ai直接控制Iphone？？？ wtf https://x.com/i/article/2132041262542770176

  【长文章全文】
  这几天折腾了一件事：用免费开源工具把 iPhone 接进了电脑上的 AI，让它直接帮我操作手机。
  测完之后挺意外的。我只给它说了一句 给抖音所有有火花的续火花 ，手机就一直放在桌边，我一下没碰。它自己打开抖音、翻消息列表、把今天没续的挨个点进去续完，最后还退回了列表页。
  续完火花我顺手又让它打开 X，后来我想着把，那他是不是可以就是搜点赞过千的 AI 教程，总结了一波爆款写法——你现在看的这篇文章，初稿也是它写的。
  整套东西用的全是免费开源工具。下面按我自己走通的顺序，把实测效果、还能干嘛、需要准备什么和搭建步骤都记一遍，想跟着折腾的照着搭就行。
  先看个实测：抖音自动续火花

  指令就前面那一句话，它实际跑起来是这么个过程：
  它先打开抖音切到消息页，截一张图，用 OCR 把整个消息列表的文字读出来，再直接看截图里火花的颜色——灰色代表今天还没续，彩色代表已经续过了。一共 3 个带火花的聊天，彩色的那个直接跳过，灰色的挨个点进去，找到聊天框上方的「续火花」按钮点一下。
  中间有个挺有意思的地方：其中一个聊天没有「续火花」按钮，它没有卡死，自己切到输入框打了一个 🔥 发出去，全部弄完再退回消息列表。
  几分钟就搞定了。跟以前按键精灵那种写死坐标的脚本不一样，它是每走一步都先看一眼屏幕再决定怎么点，碰上页面里少个按钮，也能自己换种方式绕过去。
  除了续火花，还能拿来干嘛
  道理其实挺直白：只要是人能在手机上靠看屏幕、点击、滑动、打字完成的事，AI 基本都能照着做，区别主要在你把指令说得清不清楚。

  平时很多 App 压根只有手机版，也不开放任何接口，以前想自动化找不到入口，只能自己手点。接通之后，就等于让 AI 照着你平时用手机的方式直接去点。
  目前我实际跑通的有这几件：
  抖音自动续火花
  在 X 上搜爆款内容、扒写法、给自己写推文
  微信发消息：比如你要忙自己的工作，直接可以让他来操作你的微信（因为全程都是投屏来看信息，不会有封号风险！！）
  打开指定 App、点按钮、按 Home 键这些基础操作
  社交媒体这块还有不少顺手就能接的，比如让它把评论区和私信读一遍，按你的语气写好回复草稿，你点头了再发；每天打开创作者中心截后台图，把播放、点赞、涨粉汇总成表；或者每天看看几个对标账号发了什么，整理成一段摘要。
  聊天相关的也能分担一部分：按名单给人发消息（节日问候、通知）、未读消息堆太多时让它读完汇总成一段摘要、盯群里出现关键词时提醒你。
  日常琐事同样适用，比如各种 App 每日签到，点外卖、打车前先帮你比一圈价列出来选，或者去那些只有手机版的 App 里查数据。
  如果你做内容创作或者自己写 App，也有能派上用场的地方。iPhoneMirror 本身就支持录屏和推流（RTMP / SRT / WHIP），还能把干净的手机画面交给 OBS 采集，录手机端教程、做直播都方便；自己开发 App 的话，可以让它把核心流程跑一遍，每个页面截图做回归对比，多台机型同时跑。
  至于电商这块——多店铺客服、商品上架、订单巡检、记录竞品价格——更适合多台手机同时跑，后面单独说。
  也有它干不了的。我试过让它玩一局四国暗棋，进房间、开局都没问题，但每步只有 15 秒，它截图、看图、想下一步的节奏跟不上，直接超时了。这种要秒级反应的实时游戏，他还是操作不了，不过后续如果本地大模型应该速度是还可以的。
  背后是怎么串起来的

  整套结构就三层：
  最上面是 AI Agent，负责看屏幕、判断下一步、发出操作。我用的是 Claude Code，但不绑定任何一家，Codex、Gemini CLI 都行，只要能跑命令或者接 MCP 就能用。
  中间是 iPhoneMirror，一个免费开源的 Windows 投屏工具。它能把手机画面投到电脑上，也提供「反控」（用电脑操作手机），同时自带本地 HTTP API、Python SDK 和 MCP，方便程序和 AI 直接调用。
  最底下就是用数据线连在电脑上的 iPhone，一台电脑可以同时连多台。
  跑任务时，AI 做的动作其实挺固定：先截一张手机屏幕，用 OCR 把上面的文字和位置读出来；对照你的目标判断下一步该点哪里；再通过 iPhoneMirror 执行点击、滑动、输入文字或启动 App；操作完再截图确认一下结果，一轮一轮往下推，直到做完。

  速度：从几分钟到几秒
  刚接上的时候其实很慢。让它给好友发条微信，找人、确认聊天窗口、试出怎么打字，来回折腾了好几分钟。慢不在电脑和手机之间的连接——一次点击传到手机只要 0.1 秒左右——而在 AI 每一步都要截图、看图、想下一步。
  后来做了两件事，速度一下就上来了：
  一是接上 Windows 自带的中文文字识别。识别一屏文字只要 0.1 到 0.2 秒，本地跑、不联网，AI 不用每步都看整张图，直接拿到「哪几个字在哪」就能点。
  二是把常用流程写成一条命令。比如发微信：打开微信、找到联系人、核对聊天窗口标题对不对、输入、确认、发送，打包成一条，标题对不上就直接中止，不会发错人。
  实测下来：
  识别一屏文字：之前 AI 读图好几秒 → 现在 0.1–0.2 秒
  打开微信进入某人聊天：之前 几分钟 → 现在 4.4 秒
  联系人要搜索才找得到：之前 — → 现在 约 10 秒
  发一条中文消息（含核对）：之前 — → 现在 约 8 秒
  顺带回答两个被问到的问题：
  换 Mac 会不会更快？ 基本不会。苹果自带的「iPhone 镜像」是给人用的，AI 操作还是得截屏看图，瓶颈没变。
  WebDriverAgent（WDA）是不是最快？ 也不是。它强在能直接读出界面上每个按钮的文字和位置，但点击要经过苹果的测试框架转一道，比直连慢好几倍，还要签名，免费 Apple ID 签的 7 天就过期。我的做法是直连负责点、本地 OCR 负责找，WDA 留着以后遇到纯图标、长页面时再补。
  动手前先备齐这些
  硬件上，需要一台 Windows 10 / 11 的 64 位电脑（暂不支持 ARM 版 Windows），一台 iPhone，还有一根能传数据的线——别用只能充电的那种。想连多台手机的话，还得准备一个带供电的 USB 集线器。
  iPhone 系统方面，iOS 17.4 及以上才能用 USB 触控控制，这是 AI 自动操作走的那条路。只投屏看画面的话，系统要求没这么高。我自己的手机是 iOS 27.0.1，用起来没问题。
  软件要准备三样：
  iPhoneMirror：GitHub 搜 RayrenSX/iPhoneMirror，免费开源。自动化相关功能建议用最新的预览版，我用的是 v1.8.5-pre7。
  Python 3.10 或更新版本：装它的 SDK 和 MCP 要用。
  一个 AI Agent：Claude Code、Codex、Gemini CLI 任选，需要你有对应的订阅或 API 额度。
  花费方面，工具本身全部免费，唯一要花钱的就是 AI Agent 的订阅或调用费用。
  一步步搭起来
  1. 装 iPhoneMirror，先把屏幕投上来
  从 GitHub 的发布页下载 iPhoneMirror 安装包。安装包没有商业签名，Windows 可能弹「已保护你的电脑」，点「更多信息」→「仍要运行」就行——前提是你确实是从官方发布页下的。
  第一次启动会弹出设置向导，跟着选连接方式、检查驱动、绑定设备。用数据线连上手机并解锁，手机弹出「要信任此电脑吗」时点「信任」。回到软件，在「投屏来源」里选中你的手机，点「开始投屏」。电脑上能看到手机画面，这一步就算好了。
  驱动记得用它自带的驱动管理器安装，不要用 Zadig 替换 Apple 的驱动，不然很容易连不上。
  2. 开启反控，让电脑能点手机
  能投屏不代表就能点，反控要单独开一下。手机上先做两件事：
  打开辅助触控：设置 → 辅助功能 → 触控 → 辅助触控。
  打开开发者模式：设置 → 隐私与安全性 → 开发者模式，打开后手机会重启。如果在这里找不到这个开关，先用数据线把手机连上电脑、让 iPhoneMirror 识别一次，开关一般就会出现。
  重启完回到 iPhoneMirror，按提示准备好「开发者镜像」并完成设备绑定。然后用鼠标在投屏窗口里点一下试试，手机有反应就说明反控通了。
  想用无线控制的话，注意一定要先用 USB 完成一次反控初始化，不然会报 wireless_remote_pairing_required。不过让 AI 操作，还是插着线最稳。
  3. 打开自动化 API
  这个开关藏在关于页里：进 iPhoneMirror 的「关于」页，连续点击版本号 5 次，就会出现「开发者工具」。
  点进「自动化 API」，启用服务，点「应用」。默认地址是 http://127.0.0.1:17890，只在本机监听，外网访问不到。顺手把 API 密钥复制存好，不要发给任何人，也不要贴到网上。
  想确认接口有没有通，在浏览器打开 http://127.0.0.1:17890/api/docs，能看到接口说明页就对了。
  4. 把 AI Agent 接上
  有两种接法，挑一种顺手的就行。
  方式 A：直接接 MCP（最省事）
  Python SDK 要从源码装，所以除了第 1 步的安装包，还要把 iPhoneMirror 的源码下载到本地（git clone，或者在 GitHub 页面点 Download ZIP）。在源码目录里装带 MCP 的 SDK：
  python -m pip install -e "./sdk/python[mcp]"
  然后在你的 Agent 里添加一个 stdio 类型的 MCP 服务，命令填 iphonemirror-mcp，再设置两个环境变量：
  IPHONEMIRROR_API_URL = http://127.0.0.1:17890
  IPHONEMIRROR_API_KEY = 你的密钥
  以 Claude Code 为例，一行命令就能加上：
  claude mcp add --transport stdio iphonemirror --env IPHONEMIRROR_API_URL=http://127.0.0.1:17890 --env IPHONEMIRROR_API_KEY=你的密钥 -- iphonemirror-mcp
  其他 Agent 在各自的 MCP 配置里填同样的命令和环境变量就行。如果提示找不到 iphonemirror-mcp，多半是 Python 的 Scripts 目录不在 PATH 里，把命令换成 python -m iphonemirror.mcp_server 也一样。
  走 MCP 的话，AI 是直接看截图判断的；前面说的本地 OCR 是我在方式 B 里自己加的。
  方式 B：自己包一层命令行
  我自己是用 Python SDK 包了个小命令行，把截图、OCR、按文字点击、滑动、输入、启动 App 都做成单条命令，只要 Agent 能跑终端命令就能直接调。比如我自己封装的这几条：
  phone launch 某个 App
  phone ocr（读出屏幕上所有文字和位置）
  phone tap-text 续火花（找到这几个字直接点）
  这些不是官方命令。不会写也没关系，直接让你的 Agent 照着 SDK 文档帮你写一个；OCR 用 Windows 自带的中文识别就行，不用另外装识别软件。
  5. 给 AI 写一份使用说明
  很多人装完就直接开用，其实先在 Agent 的规则文件里（比如 Claude Code 的 CLAUDE.md）立几条规矩，用起来稳得多。至少把下面这些写进去：
  平时怎么调用（用 MCP 还是跑哪条命令）
  能用文字识别找到的，就别靠猜坐标
  付款、转账、发消息、删除这类不可逆操作，必须先问我
  控制失效时先重新准备一下连接
  写好放着，后面直接发指令就行，不用每次重新交代。
  6. 一句话下指令
  到这步就能直接使唤它了，比如：
  「给抖音所有有火花的续火花」
  「打开 X，搜点赞过千的 AI 教程，总结一下爆款写法」
  「看看小红书后台这周的数据，整理成表」
  剩下的交给它自己跑：打开 App、截图识别、判断、操作、再截图确认。
  我踩过的坑
  发中文、发表情会弹「允许粘贴」：文字是经手机剪贴板输进去的，微信每次都会问。在手机「设置 → App → 微信 → 从其他 App 粘贴」里改成「允许」就不弹了。
  手机重启后开发者镜像会失效：重新准备一次连接就能自动挂上，不用手动折腾。
  文字识别认不出单个数字和纯图标：比如聊天里单独的「7」，关键步骤还是要截图确认。
  坐标是按竖屏校准的：横屏或换一台手机要重新校准。
  界面里手动关掉了控制：接口会显示不可用，重新准备一次就好。
  下一步打算试的：一台电脑挂多台 iPhone

  iPhoneMirror 支持同时连多台设备，每台都是独立会话、独立窗口。AI 通过设备 ID 区分它们，可以分别下指令。
  我下一步准备拿来跑电商，打算分四台机子各管一摊：
  1 号机：店铺客服，扫未读消息，按话术回复常见问题
  2 号机：商品上架，图文按模板填好，人工确认后发布
  3 号机：订单巡检，定时截图对账，有异常单就提醒我
  4 号机：盯竞品价格，每天记录，有变动就推送
  先说清楚，这部分我还在搭，还没实测。后面踩的坑会如实发出来。
  这个方案还是有几个局限性哈
  用下来有几个局限也提前说一下：
  它确实会点错。弹窗、广告、App 改版都会干扰截图识别，重要流程一定要加一步确认。
  付款、转账、发消息、删除这类不可逆的事，我全部设成先问我再做，建议你也这么干。
  速度比人手慢，实时游戏这种更是跟不上。图的是你不用一直守在旁边。
  你最想让 AI 替你在手机上点哪个 App？评论区告诉我，下一篇就测它。
  工具地址：github.com/RayrenSX/iPhoneMirror
- **tools_or_tags**: 
- **external_url**: https://github.com/RayrenSX/iPhoneMirror
- **metrics_ref**: {"views": 188721, "likes": 267, "bookmarks": 322, "replies": 48}
- **raw_comments**:
  1. @TD_bbboys258（2026-12-14 13:56:30+08:00，点赞 0）：@TianyiShee 风险有点大啊
  2. @0z_Dustin136（2026-12-14 14:28:33+08:00，点赞 0）：@TianyiShee 微信哪天自动开始群发消息就刺激了
  3. @Moxue_bnb（2026-12-15 10:33:10+08:00，点赞 0）：@TianyiShee 我也试过让它自动回消息直接给朋友看傻了

### [19] Toolglade 实测：12 个把 Claude Code 变成视频工作室的 GitHub 仓库
- **post_url**: https://x.com/Toolglade/status/2132524342881743005
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-15 01:13:18+08:00
- **title**: 12 GitHub Repos That Turn Claude Code Into a Video Studio (I ran them)
- **author**: Toolglade（@Toolglade）
- **content**: |
  12 GitHub repos that turn Claude Code into a video studio.

  I ran 4 of them for real: install lines, the prompts I used, the results and the catch for each 👇

  Bookmark it for your next video 🔖 https://x.com/i/article/2132519272463360000

  【长文章全文】
  Video in code, editing, explainers, 3D, voice, captions, beat sync and export. What each one does, the install line, the prompt I used, the real result, and the catch. Checked Dec 14, 2026.
  You don't need After Effects or Premiere to make a good short video anymore. You need a coding agent and the right repos. Here are 12, one per job, all free to start and all updated this year. I ran four of them on a normal Windows PC this week; their real output is below.
  The pipeline
  Break down a video you like (rea-video).
  Build the scenes in code (HyperFrames or Remotion, plus three.js, Blender, GSAP or Manim).
  Voice the script (Kokoro).
  Caption it from the voice (faster-whisper).
  Cut on the beat (librosa).
  Export (FFmpeg).
  Or skip 2–5 and let video-use edit your raw footage.
  Rules that save hours
  Time drives everything. Every frame should be a function of time, so the agent can render any frame alone and check it.
  Fix on stills first. Ask for 4–6 still frames, fix framing and text there, then render the full video.
  Press play yourself. An agent that checks stills can miss a frozen or stuttering video.
  The 12
  1. HyperFrames: write HTML, get an MP4
  github.com/heygen-com/hyperframes · 103k stars · Apache-2.0
  An open-source framework by HeyGen: HTML/CSS/JS in, deterministic MP4 out, built to be driven by Claude Code, Codex or Cursor.
  Install: npx hyperframes init my-video, then npx hyperframes render (agent skills: npx skills add heygen-com/hyperframes)
  Prompt I used: "Make a 9:16 video: rank these video repos by GitHub stars, kinetic title, animated bar chart."
  Result: one HTML file, rendered to MP4 in 54 seconds. Its built-in check even flagged text sitting under the TikTok and Shorts buttons.



  One-prompt test: in an empty project, without the HyperFrames skill installed, I gave Claude Code one line: "Make a 10-second vertical (9:16) intro video titled '12 GitHub repos for making video from code' with kinetic titles, then render it to MP4." I didn't type anything else; I only approved its permission prompts. It read the CLI docs, wrote the animation, ran the check (0 errors), looked at its own frames, fixed two problems it found (letters clipped at the bottom, a title running to the edge) and rendered. 3 min 15 s. The result has no sound and some text sits under the app buttons, which it told me itself.
  Catch: needs Node 22.19+ and FFmpeg. init installs its agent skills globally unless you add --skip-skills. The CLI is free; the Studio app and sharing use a HeyGen account.
  2. Remotion: videos in React
  github.com/remotion-dev/remotion · 79.4k stars · Remotion License
  Make videos programmatically with React. Pairs with remotion-dev/skills, the official agent skills.
  Install: npx create-video@latest (add skills: npx remotion skills add)
  Prompt: "Build a 20 s animated bar-chart race from this CSV, 1080×1920."


  Catch: free (commercial too) for individuals and companies of up to 3 employees; bigger companies need a paid Company License.
  3. video-use: raw clips in, finished edit out
  github.com/browser-use/video-use · 32.3k stars · MIT
  Drop footage in a folder, chat with Claude Code, get final.mp4: it cuts filler words, colour grades and burns subtitles.
  Install: clone it into your Claude skills folder, uv sync, install ffmpeg, add ELEVENLABS_API_KEY to .env (full steps in the README).
  Prompt: "Cut my 12-minute talking-head take into a 60 s Short, remove ums, add 2-word captions."



  Catch: needs a paid ElevenLabs API key for transcription, so your audio goes to ElevenLabs. Instructions are macOS-first.
  4. Manim: maths and explainer animation
  github.com/ManimCommunity/manim · 44k stars · MIT
  The community-maintained Python framework for mathematical animations.
  Install: pip install manim (or uv pip install manim), then manim -qh scene.py MyScene
  Prompt I used: "Animate how $1,000 grows at 7% a year for 10 years, with the value counting up."
  Result: one Python file, a 4.6 s 1080×1920 clip. The curve ends at $1,967, about double.



  Catch: equations need LaTeX installed (text-only scenes like this one don't). It conflicts with 3b1b's original ManimGL; don't install both.
  5. Three.js: 3D shots from a web page
  github.com/mrdoob/three.js · 121k stars · MIT
  The biggest 3D library on the web (WebGL and WebGPU).
  Install: npm install three, then import * as THREE from 'three';
  Prompt: "A slow 3D camera orbit around an exploded phone, labelled layer by layer, rendered to frames."



  Catch: a library, not a video tool. Pair it with HyperFrames, Remotion or a frame-capture script to get an MP4.
  6. Blender MCP: Claude drives Blender
  github.com/ahujasid/mcp-for-blender · 38.9k stars · GPL-3.0
  Lets any LLM control a live Blender: build scenes, run Python, render.
  Install: claude mcp add blender uvx mcp-for-blender, then start the add-on's server in Blender.
  The brief: "Build a cosy isometric video creator studio in Blender."
  Result: Claude (driving Blender through MCP, with me watching and steering) built it in a live Blender over about 10 steps (room, desk, screens, creator gear, lights), checking the camera view after each one. The recorded build is about 80 seconds of screen time; the final 3.5 s push-in is 105 frames in EEVEE at about 7 s a frame on our PC. The monitors and wall art show our own renders from this post. It's simple geometry (boxes, cylinders, spheres), not a pro model, but the light does a lot.



  Catch: renamed from blender-mcp. Anonymous telemetry is on by default (DISABLE_TELEMETRY=true). It runs arbitrary Python in Blender: save your work first.
  7. GSAP: kinetic type and motion
  github.com/greensock/GSAP · 32.2k stars · GSAP Standard License
  "100% free, including every plugin." The standard for web motion. (The HyperFrames clip above is animated with GSAP.)
  Install: npm install gsap
  Prompt: "Kinetic-type intro: split this headline into words, stagger them in on the beat, morph the logo."



  Catch: not an OSI license; read gsap.com/standard-license before using it in a product. In video renderers, drive it by time (seek), not real-time playback.
  8. Kokoro-FastAPI: a natural voice, no GPU
  github.com/remsky/Kokoro-FastAPI · 5.8k stars · Apache-2.0
  Runs the Kokoro-82M voice model as an OpenAI-compatible speech API with a web UI and word timestamps.
  Install: docker run -p 8880:8880 ghcr.io/remsky/kokoro-fastapi-cpu:latest
  Prompt: "Voice this 45 s script with af_heart, return word timestamps, and sync the captions to them."



  Catch: needs Docker. It's the maintained way to run Kokoro as a server (the original repo hasn't been updated since Aug 2025).
  9. faster-whisper: captions from the voiceover
  github.com/SYSTRAN/faster-whisper · 27.5k stars · MIT
  Whisper "up to 4 times faster" with less memory.
  Install: pip install faster-whisper
  Prompt I used: "Voice this line, then time every word and burn in captions that follow the voice."
  Result: the small.en model on CPU timed all 11 words of a 3.9 s Kokoro line; the captions follow the voice word by word.



  Catch: GPU needs CUDA 12 + cuDNN 9; CPU works with int8 (that's what we used). Need speaker labels? m-bain/whisperX.
  More on it: toolglade.com/tool/faster-whisper
  10. librosa: cut on the beat
  github.com/librosa/librosa · 10k stars · ISC
  Python audio and music analysis: beats, tempo, onsets.
  Install: pip install librosa
  Prompt: "Find the beats in this track and cut every scene change on a beat."



  Catch: analysis only, no rendering. No GPU needed.
  11. rea-video: reverse-engineer a video you like
  github.com/JuneYaooo/rea-video · 19k stars · Apache-2.0
  Breaks down any video shot by shot (filmed, AI-generated or coded) into a VIDEO.md with how to remake it.
  Install: claude plugin marketplace add JuneYaooo/rea-video, then claude plugin install rea-video@rea-video
  Prompt: "Break down this reel shot by shot and tell me which shots were coded."



  Catch: needs ffmpeg and Python 3.10+. Tools-only mode is free and offline; an optional Gemini key costs money. Its own README warns: don't reuse other people's footage.
  12. FFmpeg: the final export
  github.com/FFmpeg/FFmpeg · 69.4k stars · LGPL/GPL
  Every video pipeline ends here: encode, mix, burn captions, resize. (Every clip in this post went through it.)
  Install: a build from ffmpeg.org (Windows: winget; Mac: brew).
  Prompt: "Mix voice and music to −14 LUFS, burn the captions, and export H.264 at 1080×1920."



  Catch: GitHub is a read-only mirror. Measure loudness on the final file, after the AAC encode.
  Three starter stacks
  Talking-head creator: video-use + faster-whisper + FFmpeg.
  Explainer channel: Manim or HyperFrames + Kokoro + faster-whisper + FFmpeg.
  Launch films: Remotion or HyperFrames + GSAP + three.js + librosa + FFmpeg.
  What to check before you install any video repo
  License. Remotion and GSAP are free with conditions. Read them if you work for a company.
  Paid keys. video-use needs ElevenLabs; rea-video's AI mode needs Gemini. Know before you start.
  Last push. Three famous video repos missed this list because they stopped being maintained.
  GPU. Everything we ran worked on a normal PC with no special setup. Whisper and Blender go faster with a GPU.
  All of this runs through Claude Code. What it can do, its plans and the latest updates: toolglade.com/tool/claude-code
  What's in your video stack that I missed?
- **tools_or_tags**: 
- **external_url**: https://github.com/heygen-com/hyperframes
- **metrics_ref**: {"views": 241, "likes": 4, "bookmarks": 1, "replies": 0}
- **raw_comments**:
  - 原帖没有评论

### [20] 方格Fango：拆解 Agent Harness，一个 Agent 到底是怎么跑起来的
- **post_url**: https://x.com/zhrichard196220/status/2132091823548178433
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-13 20:34:37+08:00
- **title**: 一个 Agent 到底是怎么跑起来的？拆解 Agent Harness
- **author**: 方格Fango（@zhrichard196220）
- **content**: |
  花了几天时间打磨了这篇文章，希望能帮助大家真正理解 Agent Harness

  一个  Agent 的核心运行逻辑只有十几行代码。但从一个能跑的 Demo 到真正可用的 Agent 产品，还有很多工程细节值得探讨 https://x.com/i/article/2132084071438381056

  【长文章全文】
  在传统软件开发中，程序的执行逻辑通常由开发者提前定义。函数的调用时机和返回结果由我们编写的代码来控制。
  而在 Agent 开发中，我们开始将一部分决策权交给大模型。
  开发者提供一组工具和必要的上下文，模型根据用户的需求以及当前掌握的信息，决定下一步应该做什么。
  这种变化带来了一个值得思考的问题：
  当我们把一部分决策权交给大模型之后，传统的软件工程架构需要发生哪些变化？
  哪些逻辑应该交给模型，哪些逻辑仍然应该由程序控制？
  要理解这个问题，我们需要了解 Agent Harness。
  从工程实现的角度，我们可以将 Agent 的组成概括为：
  Agent = Model + Harness
  Model：Agent 的决策核心，负责理解任务、推理和选择下一步行动。
  Harness：Agent 系统中围绕模型构建的运行与管理机制，负责组织上下文、调用模型、执行工具，以及控制整个 Agent 的运行过程。
  如果不使用任何 Agent 开发框架，只通过大模型 API 实现一个最简单的 Agent，核心运行逻辑只有十几行：

  我们将上下文和工具定义提供给模型，模型根据当前掌握的信息决定下一步行动。
  如果模型请求调用工具，程序就负责执行工具，将执行结果追加到消息历史中，再次调用模型。
  这个过程不断重复，直到模型不再请求调用工具。
  这就是最基础的 Agent Loop，即 Harness 的核心运行机制。
  这段代码已经体现了 Agent 最基本的运行机制，但距离一个真正可用的 Agent 产品，还有不少工程问题需要解决。
  接下来，我们先通过一个具体的案例，理解 Agent Loop 的完整执行过程，再逐步分析模型调用、工具执行、循环控制以及用户交互中的工程问题，看看一个基础的 Agent Harness 是如何构建起来的。
  一、一次完整的 Agent Loop 是如何运行的？
  假设我们正在开发一个购物助手，它能够帮助用户查询订单和物流信息。
  为此，我们已经在程序中实现了两个函数：

  现在，用户向购物助手发送了一条消息：
  帮我查一下昨天买的耳机什么时候能送到。
  接下来，我们按照前面伪代码中的执行顺序，看看 Agent 是如何处理这个任务的。
  1. 准备工具，发起第一次模型调用
  在传统的软件开发中，如果我们想查询订单，可以直接在代码中调用已经实现的函数：

  什么时候调用这个函数、传入什么参数，都是由我们编写的程序决定的。
  但在这个购物助手中，我们希望由模型根据用户的需求，决定接下来应该调用哪个函数。
  这里就出现了一个问题：模型怎么知道我们的程序中有哪些函数，又怎么知道应该如何使用它们？
  为了解决这个问题，我们需要为这些函数提供对应的工具定义（Tool Definition）。
  一份工具定义主要描述三类信息：
  名称：这个工具叫什么，例如 search_orders。
  用途：这个工具能够做什么，例如根据商品名称和购买日期查询订单。
  参数：使用这个工具需要提供哪些信息，以及这些信息的格式。
  工具定义相当于一份给模型的函数使用说明。模型能够看到这份说明，但并不能直接访问或执行我们程序中的函数。
  因此，一个由程序提供的工具通常包含两个部分：

  准备好工具之后，Harness 就可以发起第一次模型调用。
  回到前面的伪代码：

  此时，我们提供给模型的信息主要包括：
  系统提示词：告诉模型它是一个购物助手，需要帮助用户查询订单和物流信息。
  工具定义：告诉模型它可以使用订单查询和物流查询两个工具。
  消息历史：此时只有用户刚刚发送的消息。
  模型根据这些信息，判断自己接下来应该做什么。
  2. 处理模型响应，执行工具
  用户想知道耳机什么时候能够送到，但目前模型既不知道用户的订单信息，也不知道对应的物流单号。
  因此，模型可能先生成一个订单查询请求。
  下面是一个简化后的模型响应：

  模型选择了订单查询工具，并根据用户的自然语言需求生成了对应的调用参数。
  注意，这只是模型生成的一份结构化请求。到这一步为止，订单查询实际上还没有发生。
  接下来，Harness 会处理模型返回的响应，对应伪代码中的这几行：

  Harness 根据工具名称找到对应的函数实现，校验参数和权限，再执行实际的查询操作。
  假设查询订单后，工具返回了这样的结果：

  Harness 将查询结果加入消息历史，并保留它与对应工具调用请求之间的关联，供下一次模型调用使用。
  从模型生成调用请求，到 Harness 执行工具，再到结果反馈，这就是 Tool Calling（工具调用）的基本过程。

  与传统的软件开发相比，函数本身的实现方式并没有发生太大的变化。真正发生变化的是函数调用的决策权。
  模型负责决定调用什么工具以及传入什么参数，Harness 负责判断这些请求能否执行，并将它们转化为实际操作。
  3. 进入下一轮，直到循环结束
  完成订单查询之后，用户的任务实际上还没有完成。
  我们虽然拿到了物流单号，但仍然不知道耳机什么时候能够送到。
  此时，程序重新回到 while 循环的开头：

  与第一次调用不同的是，这一次模型能够看到更多的信息：
  用户最初提出的需求。
  模型之前生成的订单查询请求。
  订单查询工具返回的结果。
  模型从订单查询结果中获得了物流单号，于是生成新的工具调用请求：

  Harness 按照相同的方式执行工具，并将物流查询结果加入消息历史。
  假设物流工具返回：

  程序再次进入下一轮循环，发起第三次模型调用。
  这一次，模型判断已经获得了足够的信息，可以直接回答用户：
  您昨天购买的耳机已经发货，目前正在运输中，预计明天送达。
  由于模型没有再生成工具调用请求，程序结束循环，返回结果。
  我们现在可以回顾一下这次任务的完整执行过程：

  虽然用户只发送了一条消息，但 Harness 在背后完成了三次模型调用和两次工具执行。
  在这个过程中，开发者并没有提前规定模型必须先查询订单，再查询物流。模型根据当前掌握的信息决定下一步行动，并在获得工具结果之后继续决策。
  这种通过思考、行动和观察不断推进任务的方式，就是我们熟悉的 ReAct（Reasoning + Acting）模式。Agent Loop 则是实现这种运行方式的程序机制。
  在循环过程中，上下文发生了什么变化？
  如果我们从数据的角度观察刚才的执行过程，会发现整个 Agent Loop 一直在维护一份不断增长的消息历史。

  在这个基础实现中，系统提示词和工具定义保持稳定，而消息历史随着 Agent 的运行不断增长。
  这些在任务执行过程中积累下来的交互记录，也可以称为 Agent 的运行轨迹（Trajectory）。
  模型之所以能够接着上一步继续工作，是因为 Harness 在下一次调用时，为它提供了此前的执行信息。
  在实际系统中，消息历史不一定会被完整地传入模型。随着任务变长，Harness 还可能对历史进行筛选、压缩和重新组织。这属于上下文工程需要解决的问题。
  到这里，我们已经完整地执行了一次最小 Agent Loop。
  整个过程中，Harness 反复完成了四件事：构造上下文、调用模型、执行工具、记录结果。模型则根据每一轮获得的信息，决定接下来是继续调用工具，还是直接回答用户。
  不过，刚才的案例有一个前提：每一次模型调用都正常完成，每一次工具执行都成功，模型也能够在合适的时机结束任务。
  在真实的工程场景中，这些条件并不总是能够满足。
  二、从最小 Agent Loop 到可靠的运行机制
  文章开头的伪代码将很多复杂的工程逻辑简化成了几行代码。
  但如果我们真正去实现这段代码，就会发现其中有一些问题需要解决：
  调用模型时，如何处理模型正在生成的响应？如何判断工具调用请求是否完整？
  执行工具时，如果模型同时请求多个工具，应该如何安排执行顺序？工具执行失败了又该怎么办？
  结束循环时，如何避免 Agent 无限运行？如何确认用户的任务确实已经完成？
  接下来我们就沿着 Agent Loop 的执行过程，逐步完善这些逻辑。
  1. 调用模型：如何处理流式响应？
  首先来看调用模型的这行代码：

  在之前的购物助手案例中，我们假设模型会直接返回一个完整的 JSON 对象，Harness 拿到这个对象之后，再判断是否需要执行工具。
  如果采用非流式接口，这样的处理方式是比较直观的：等待模型生成完成，拿到完整响应，然后继续执行下面的代码。
  但对于面向用户的 Agent 产品，我们往往希望在模型生成内容的同时，就能够将已有的内容展示给用户，而不是让用户一直等待。
  这就是我们使用流式响应（Streaming）的原因。
  流式响应不仅可以用来传输模型生成的文本，也可以用来传输工具调用的名称和参数。
  假设我们为 Agent 提供了一个发送邮件的工具 send_email，它需要接收三个参数：收件人、邮件标题和邮件正文。
  模型生成工具调用请求的过程中，Harness 可能陆续收到以下信息：

  前端可以利用这些增量信息，实时展示 Agent 正在准备的邮件内容。
  但对于 Harness 来说，这里还存在一个问题：
  我们什么时候才能真正执行 send_email？
  假设模型在生成邮件正文的过程中达到了输出长度限制，或者网络连接意外中断，Harness 此时拿到的可能只是一个不完整的工具调用请求。
  如果没有判断请求是否完整就直接执行，就可能产生错误，甚至将一封不完整的邮件发送出去。
  因此，Harness 需要根据模型 API 的响应事件和结束状态，判断工具调用是否已经完整生成。
  对于一次响应中包含多个工具调用的情况，还需要分别维护每个调用的生成状态。
  至于是否需要等待整轮模型响应结束，则取决于模型 API 的协议和 Harness 的执行策略。如果能够可靠确认某个工具请求已经完整生成，并且满足安全执行条件，也可以提前启调用该工具。
  这样，原本的一行模型调用代码，实际上就需要处理流式数据接收、参数拼装、响应状态判断等逻辑。
  生成完整的工具请求，就可以直接执行了吗？
  假设模型已经完整生成了一封邮件，但收件人的邮箱地址不合法，或者模型请求发送一封用户尚未确认的邮件。
  此时，模型响应虽然是完整的，工具调用也不一定能够被允许执行。
  因此，在处理完模型响应之后，Harness 还需要对工具请求进行校验：
  工具是否存在，参数是否符合定义。
  当前用户是否拥有对应的操作权限。
  该操作是否需要额外的用户确认。
  XCIMG02
  从架构上看，这里涉及两个相对独立的模块：
  模型响应处理模块：负责接收模型输出，将流式数据组装成完整的调用请求。
  工具执行模块：负责校验调用请求、检查权限，并在满足执行条件之后进行实际操作。
  现有的 SDK 可以帮助我们完成很多模型响应处理工作，但工具的执行条件和权限规则，仍然需要开发者结合业务场景进行设计。
  2. 执行工具：如何处理多个工具调用？
  现在，假设 Harness 已经获得了完整、合法的工具调用请求，我们就可以进入 Agent Loop 的下一个环节：

  在之前的购物助手案例中，模型每次只请求调用一个工具：第一次查询订单，第二次查询物流。
  但模型也可以在一次响应中生成多个工具调用请求。
  例如，用户提出这样的需求：
  帮我查一下北京、上海和广州明天的天气。
  假设我们提供了一个天气查询工具，模型可能在同一次响应中生成三个调用请求：

  此时，Harness 可以依次执行这三个工具，也可以同时发起三个查询请求。
  由于三个城市的天气查询彼此独立，在没有其他并发限制的情况下，并行执行可以缩短整个任务的执行时间。
  但并不是所有工具都能够这样执行。
  工具调用之间存在数据依赖怎么办？
  例如前面的购物助手案例。
  模型之所以没有在第一次响应中同时发起两次工具调用，是因为物流查询需要使用订单查询结果中的物流单号。
  在获得订单信息之前，模型并不知道这个参数是什么。
  我们可以对比一下两个任务：

  不过，数据依赖只是影响工具执行方式的因素之一。
  没有数据依赖，就一定能够并行执行吗？
  假设我们正在开发一个 Coding Agent，模型在一次响应中请求修改同一个文件中的两个位置。
  虽然两次修改所需的参数都已经确定，但如果两个工具同时读取并写入同一个文件，就可能产生文件覆盖或者写入冲突。
  因此，Harness 在决定工具的执行方式时，不仅需要考虑数据依赖，还需要考虑操作的目标资源、并发限制，以及可能产生的副作用。

  我们可以看到，这里涉及两个不同层面的决策：
  模型负责决定需要执行哪些操作，Harness 负责决定这些操作如何被调度和执行。
  模型不需要知道我们底层使用了线程池、任务队列还是资源锁。这些可以由开发者根据实际的工具特性和业务规则来设计。
  3. 结果反馈：如何让 Agent 从错误中恢复？
  上一小节我们解决了工具应该如何执行的问题。工具执行之后，Harness 还需要将执行结果返回给模型，让模型继续判断下一步应该做什么。
  对应最初 Agent Loop 中的这两行代码：

  在之前的购物助手案例中，每次工具调用都成功返回了结果，模型也因此获得了推进任务所需要的信息。
  但如果其中一次工具调用失败了呢？我们应该直接结束整个 Agent Loop，还是让模型继续尝试完成任务？
  假设我们开发了一个能够搜索和阅读网页的 Agent，用户希望它总结一篇网络文章，并提供了文章的标题和链接。
  模型首先请求调用网页读取工具，但工具执行时发现原网页已经失效。
  如果程序没有捕获这个异常，导致整个 Agent Loop 退出，那么任务就会在这里中断。
  但仔细分析一下用户的需求：用户的目标是获得这篇文章的摘要，而打开原始链接只是实现这个目标的一种方式。
  即使原链接无法访问，我们仍然可以根据文章标题进行搜索，尝试找到其他可访问的来源。
  一次工具调用失败不代表整个任务无法完成。
  那么谁来决定接下来应该怎么做？
  回顾前文，我们已经将任务执行路径的决策权交给了模型。模型可以根据工具执行结果，决定下一步应该调用哪个工具。
  但模型本身并不会执行工具，也无法自动感知工具执行过程中发生的异常。
  如果 Harness 没有将错误信息返回给模型，模型就不知道刚才的操作为什么失败。
  因此 Harness 可以将错误信息作为工具结果加入消息历史，再发起下一次模型调用。
  这样模型不仅能够看到用户的原始需求，还能够知道刚才尝试了什么操作，以及这个操作为什么失败，在此基础上就有机会调整原来的执行策略。
  一次可能的网页搜索执行过程如下：

  这与前文购物助手的执行机制其实是一样的：模型根据工具返回的信息决定下一步行动。区别在于这一次工具返回的不是预期的数据，而是错误信息。
  因此对于 Agent 来说，工具执行失败同样是一种环境反馈。
  既然模型需要根据错误信息决定下一步行动，那么 Harness 提供什么样的错误信息，就会直接影响模型的判断。
  例如，同样是网页读取失败，可能是网页已经被删除，也可能是网页需要登录才能访问。
  这两种情况显然需要不同的处理方式。

  如果工具只返回一句“执行失败”，模型就缺少判断失败原因所需要的信息，可能无法找到合适的解决方案，甚至重复执行相同的错误操作。
  所以，在设计 Agent 的工具时，除了定义成功情况下的返回结果，我们还需要考虑失败情况下应该向模型提供哪些信息。
  这些信息应该足以帮助模型理解发生了什么，以及是否存在其他可行的执行路径，同时避免暴露不必要的内部数据或敏感信息。
  哪些错误应该由程序处理，哪些应该交给模型？
  并不是所有错误都需要返回给模型。判断的关键在于：恢复这个错误，是否需要重新理解任务、调整执行策略？
  例如，模型 API 出现临时网络故障，Harness 可以在满足重试条件时直接重新发起请求。而前面提到的网页不存在，则需要模型结合用户的需求寻找其他信息来源。

  对于支付、订单创建等会改变业务状态的操作，还需要考虑重试的安全性。
  例如，支付接口返回超时并不代表扣款失败。Harness 或底层业务服务需要核实实际支付状态，并通过幂等机制避免重复扣款。
  传统软件工程中的异常处理、重试和幂等机制仍然需要保留。
  我们交给模型的是任务执行策略的调整，而不是整个系统的异常处理。
  4. 控制循环：Agent 应该在什么时候结束？
  通过错误恢复机制，即使某一次工具调用失败，Agent 也可以尝试通过其他方式继续完成任务。
  但这种灵活性也带来了一个新的问题：
  如果模型一直认为自己还有其他办法可以尝试，那么 Agent 应该在什么时候停止？
  回到最初的 Agent Loop，我们的退出条件非常简单：

  只要模型继续请求调用工具，Agent 就会继续运行；如果模型正常生成回复且不再请求调用工具，Agent 就会退出循环。
  但这种设计实际上很大程度上将“是否继续执行任务“的决策交给了模型。
  我们无法保证模型总是能够在合适的时机做出正确判断，因此需要处理两种情况：Agent 一直无法结束，以及 Agent 过早结束。
  如何避免 Agent 陷入无限循环？
  继续使用前面网页搜索的例子。
  假设用户想要查找的文章已经被彻底删除，Agent 尝试了很多种搜索方式，却始终无法找到原文。
  模型可能不断修改搜索关键词，持续调用搜索工具。
  由于每次搜索都会产生新的工具结果，而模型仍然认为自己可以继续尝试，最初的 while 循环就没有明确的理由停止。
  为了解决这个问题，我们可以在 Harness 中增加运行预算：
  最大模型调用次数。
  最大工具调用次数。
  最大运行时间。
  Token 或费用预算。
  这些限制由程序负责维护和执行，而不是仅仅通过提示词要求模型遵守。
  当运行达到预算限制时，Harness 可以停止或暂停当前任务，将已有的执行结果以及未完成的工作反馈给用户。
  Agent 停止运行，任务就完成了吗？
  除了运行时间过长，Agent 也可能出现相反的问题：任务还没有完成，模型却已经决定结束。
  假设用户让 Coding Agent 修复一个 Bug。
  模型修改完代码之后，直接回复：
  Bug 已经修复。
  由于这次响应没有包含工具调用请求，按照我们最初的 Agent Loop，程序就会直接结束。
  但代码是否真的修复了？相关测试是否能够通过？这些都还没有得到验证。
  为了解决这个问题，我们可以在循环退出之前增加一个结果验证环节。例如，当模型认为代码已经修复时，Harness 自动运行相关测试。如果测试通过，则允许结束任务；如果测试失败，则将失败信息加入上下文，让模型在运行预算内继续修复。
  当然，并不是所有任务都具有可以通过程序自动判断的完成标准。
  是否需要验证、如何验证，需要根据业务场景进行设计。
  例如：邮件发送任务可以检查邮件服务的返回状态，代码修改任务可以运行测试，数据分析任务可以校验关键计算结果。
  这里需要区分两个概念：
  运行终止描述的是 Agent 是否还在工作。
  任务完成描述的是用户的目标是否已经实现。
  Agent 可以因为任务完成而停止，也可以因为预算耗尽、发生异常或用户取消而停止。
  因此，程序不应该简单地将所有运行结束的情况都标记为任务成功。
  到这里，我们已经对最初的 Agent Loop 进行了几次改造。
  模型响应不再被简单地视为一个完整对象，工具执行不再只是直接调用函数，循环结束也不再完全依赖模型是否返回工具调用请求。
  这些变化没有改变 Agent Loop 最基本的运行方式，但让它能够处理更加复杂的实际工程场景。
  三、从基础 Agent 到 Agent 产品
  目前为止，我们已经能够实现一个具备基础运行控制能力的 Agent。
  假设现在我们将这个 Agent 部署到服务端，并为它开发一个界面。
  用户在界面上发送任务，服务端开始运行 Agent Loop，直到任务结束之后，再将最终结果返回给前端。
  这样的实现对于简单任务可能已经足够了。
  但如果用户让 Agent 完成一次深度调研，或者修改一个复杂的代码项目，整个任务可能持续几分钟甚至更长时间。
  在这段时间里，用户可能想知道 Agent 正在做什么、任务进行到了哪一步，也可能希望修改需求或者直接停止任务。
  这些问题已经超出了最初的模型调用和工具执行逻辑。
  接下来，我们需要为 Agent 增加与外部应用和用户持续交互的能力。
  1. 运行事件：如何让用户知道 Agent 正在做什么？
  在前面讨论流式响应时，我们已经提到，可以将模型正在生成的文本和工具参数实时展示给用户。
  对于普通的 AI 聊天应用，仅仅转发模型的流式响应，通常就能够实现基础的实时展示。
  但 Agent 与普通聊天应用存在一个区别：一次 Agent 运行包含了多次模型调用和工具执行。
  例如，当 Agent 正在执行网络搜索时，本轮模型调用已经结束，不再输出 Token，但整个 Agent 仍然在工作。
  如果我们只是将模型的流式响应转发给前端，用户就无法知道这段时间里程序正在做什么。
  由于模型调用、工具执行和循环控制都由 Harness 负责，Harness 自然也知道 Agent 当前正在执行什么操作。
  因此，我们可以在 Agent Loop 的关键节点触发相应的事件，并通过 SSE、WebSocket 等方式传递给前端。例如，当搜索工具开始执行时，界面展示“正在搜索资料”；当工具执行结束时，再展示搜索结果等等。
  XCIMG03
  通过这种事件机制，Harness 可以将模型的生成过程和工具的执行过程统一暴露给外部应用。Harness 负责 Agent 的运行，客户端负责信息的展示。 同一套 Harness 也因此能够服务于 Web、CLI、IDE 等不同的产品形态。
  2. 消息调度：如何让用户参与正在进行的任务？
  通过事件机制，用户已经能够看到 Agent 的运行过程。但如果用户在观察过程中发现 Agent 的执行方向不符合预期，希望修改当前任务，又该怎么办？
  假设我们正在使用一个旅行规划 Agent，让它制定一份日本五日游计划。在 Agent 查询机票和酒店的过程中，用户突然发送了一条新消息：
  等一下，预算改成 5000 元以内。
  在最初的 Agent Loop 中，用户消息是在循环开始之前加入消息历史的。循环开始之后，新增的信息主要来自模型响应和工具执行结果，并没有专门处理用户新消息的逻辑。
  我们需要考虑的是：这条新消息应该在什么时候进入模型的上下文？
  回顾模型调用的过程：

  对于常规的大模型 API，一旦请求已经发出，本轮输入的上下文就已经确定了。即使我们此时修改程序中的消息历史，也无法改变模型正在处理的请求。
  因此，一种实现方式是由 Harness 将运行期间收到的新消息暂时放入消息队列，在合适的时机取出，再加入消息历史，让模型在后续调用中感知这些变化。
  不过，用户在 Agent 运行期间发送消息，并不一定是为了修改当前任务。
  例如，用户也可能提出这样的需求：
  做完旅行计划之后，再帮我整理一份行李清单。
  这两条消息的处理时机显然不同：修改预算需要尽快影响当前任务，而整理行李清单则应该在当前任务结束之后再执行。
  由此，我们可以设计两种不同的消息调度机制：Steering 和 Follow-up。
  Steering：调整当前任务
  Steering 的作用是在 Agent 运行过程中引入新的指令，改变当前任务的执行方向。
  例如，Agent 正在查询酒店时，Harness 收到了用户修改预算的消息。它可以在当前操作结束后、下一次模型调用之前，将这条消息加入上下文。
  模型在下一轮调用时，既能够看到此前已经查询到的机票和酒店信息，也能够看到用户新的预算要求，因此可以在已有工作成果的基础上调整旅行方案，而不必重新开始整个任务。
  需要注意的是，Steering 并不意味着立即中断正在执行的工具。它主要解决的是新指令如何影响模型后续决策的问题。
  Follow-up：追加后续任务
  如果用户希望在旅行计划完成之后再整理行李清单，那么 Harness 可以先将这条消息保存在 Follow-up 队列中，不让它干扰当前任务。
  当旅行计划生成完成，当前 Agent Loop 准备退出时，Harness 再检查是否存在等待处理的后续消息。如果有，就将它加入上下文，继续调用模型。
  XCIMG04
  我们可以对比一下两种消息的处理方式：

  在产品设计中，我们可以让用户通过不同的发送方式，主动选择如何处理这条消息。
  消息调度机制的加入，实际上改变了 Agent Loop 中的两个关键环节：上下文的构造和循环的退出条件。
  在构造上下文时，Harness 需要检查是否有新的 Steering 消息；在准备退出循环时，Harness 还需要检查是否存在尚未处理的用户消息。
  因此，即使模型已经不再请求调用工具，只要还有等待处理的消息，Agent 就可能需要继续运行。
  3. 运行取消：如何让正在运行的 Agent 停下来？
  通过 Steering 和 Follow-up，用户已经能够在 Agent 运行过程中修改或追加任务。
  但还有一种交互需求不能简单地通过向模型发送消息来解决：停止当前运行。
  假设 Agent 正在执行一次耗时较长的搜索，用户发现自己不再需要这份报告，于是点击了停止按钮。
  如果我们将“停止当前任务”作为一条普通消息加入 Steering 队列，那么 Agent 仍然需要等到合适的消息处理时机，再调用模型，由模型决定是否继续执行。
  这显然不是我们想要的行为。
  用户点击停止按钮，表达的是一个明确的程序控制指令，而不是一个需要模型理解和规划的任务。
  因此，Harness 应当直接处理取消请求：
  停止发起新的模型调用和工具操作。
  将取消信号传递给正在进行的模型请求以及支持取消的工具。
  在运行停止后，更新 Agent 的运行状态并通知客户端。
  整个过程不需要模型参与决策。
  停止是否意味着撤销之前的操作？
  假设 Agent 已经发送了一封邮件，随后用户点击停止按钮。
  Harness 可以停止接下来的工作，但已经发送的邮件不会因此消失。同样，即使取消了本地对某个外部请求的等待，外部服务也可能继续执行该操作。
  因此，对于会改变业务状态的工具，我们还需要根据具体业务设计回滚或补偿机制。
  取消运行负责停止后续操作，撤销和回滚负责处理已经发生的变化。 这两种能力应该分别设计。
  四、写在最后
  从最初的十几行代码出发，我们逐步完善了 Agent Loop 的运行机制，并为它增加了与用户持续交互的能力。
  回到文章开头的问题：当我们将一部分决策权交给模型之后，哪些逻辑仍然应该由程序控制？
  模型擅长根据上下文理解任务、选择行动，并根据环境反馈调整执行策略。而 Harness 则需要确保这些行动在合理的权限、资源和运行规则下被执行。
  能通过确定性代码可靠解决的问题，优先交给代码；需要理解上下文、处理不确定性和进行动态决策的问题，再交给模型。
  理解这个职责边界，是设计 Agent Harness 的基础。
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 5758, "likes": 90, "bookmarks": 94, "replies": 8}
- **raw_comments**:
  1. @bitmeowAI（2026-12-14 12:15:21+08:00，点赞 0）：@zhrichard196220 把运行终止和任务完成分开这点最容易被忽略——预算耗尽也报成功，后面排查会很痛苦；我会在 Harness 里给每种停止原因留明确状态。
  2. @mxf2nd（2026-12-13 21:23:24+08:00，点赞 0）：@zhrichard196220 核心逻辑十几行这句是对的，但「从 Demo 到产品」多出来的那几千行，基本都在处理模型不肯承认的那件事：它不知道自己做错了。所以 harness 的重心不是编排，是让每一步都有可观测的中间状态和能回滚的边界——这也是为什么自研 harness 最后都长成了一个小型运行时。
  3. @AIToolHunterCN（2026-12-14 09:01:18+08:00，点赞 0）：@zhrichard196220 决策权交出去之后，工程重点确实变了：以前写的是控制流，现在写的是边界——工具能碰什么、输出怎么裁剪、哪一步必须停下来问人。Harness 说到底不是框架，是把模型的不确定性关进笼子的那圈栏杆。
  4. @ResetTor（2026-12-14 08:52:15+08:00，点赞 0）：@zhrichard196220 核心循环十几行确实能跑通 Demo，但上生产真正卡脖子的是上下文压缩、工具报错兜底和权限隔离。这几块没做扎实，换再强的模型照样翻车。

### [21] Theo：2026 会被记住为「我们不再读代码」的一年
- **post_url**: https://x.com/theo/status/2132299041488949516
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-14 10:18:02+08:00
- **title**: 2026 will be remembered as the year we stopped reading code
- **author**: Theo - t3.gg（@theo）
- **content**: |
  2026 will be remembered as the year we stopped reading code
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 210696, "likes": 8201, "bookmarks": 305, "replies": 387}
- **raw_comments**:
  1. @AtlasKing212（2026-12-15 07:45:13+08:00，点赞 0）：@theo Stopped reading code, maybe. Stopped reviewing changes, no. The skill shifts from reading every line to checking intent: what did it touch, what could it reach, can I revert it in one click. Nobody remembers 2,000 lines. Everyone remembers the one change that broke prod.
  2. @8figureARR（2026-12-15 07:39:23+08:00，点赞 0）：@theo 2025 -> i stopped writing code 2026 -> i stopped reading code 2027 -> i stop thinking
  3. @brunopikler（2026-12-15 08:37:26+08:00，点赞 0）：@theo We stopped reading code. The code didn't stop shipping. Bold strategy.
  4. @leostotchflow（2026-12-15 12:52:46+08:00，点赞 0）：@rustytensor @theo Your comment was about reading code as a requirement to verify quality and “know what you are shipping”. My Suggestion to use e2e tests as a way to verify ai generated code does not contradict manual testing needs.

### [22] Riley Brown 问：谁在做界面更简单、支持用 ChatGPT/Claude/Gemini 登录的 t3code？
- **post_url**: https://x.com/rileybrown/status/2132612465137524907
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-15 07:03:28+08:00
- **title**: Who is building the t3code but a more simplified UI?
- **author**: Riley Brown（@rileybrown）
- **content**: |
  Who is building the t3code but a more simplified UI? With Sign in with ChatGPT, Claude, Gemini etc
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 41191, "likes": 227, "bookmarks": 94, "replies": 132}
- **raw_comments**:
  1. @WesleyWawu（2026-12-15 12:48:02+08:00，点赞 1）：@rileybrown A simpler UI helps, but I'd care more about switching between ChatGPT, Claude and Gemini without rebuilding the session. Sign-in is the easy part.
  2. @shipandspread（2026-12-15 15:36:31+08:00，点赞 0）：@WesleyWawu @rileybrown this. session portability is the real moat, sign in is table stakes. if ur context dies every time u switch models ppl just stay on one and never come back
  3. @shipandspread（2026-12-15 15:35:35+08:00，点赞 0）：@rileybrown the sign in w ChatGPT/Claude part is the whole unlock. most non devs bounce the second they see "paste ur API key". whoever ships that w one chat box and zero settings screens wins the normie market fr
  4. @KovrinLab（2026-12-15 14:39:49+08:00，点赞 0）：@rileybrown sign in with your existing subscription is the key part. most non devs won't touch API keys. a simple version of that would open coding agents to a lot of creators.

### [23] 宝玉转发 Astra 做的类王者荣耀开源网页游戏，问：20 分钟能开发出来吗？你愿意玩吗？
- **post_url**: https://x.com/dotey/status/2132683442626142254
- **kind**: question
- **category**: 其他
- **published_at**: 2026-12-15 11:45:30+08:00
- **title**: GPT 6.3 Astra 开发的类王者荣耀开源网页游戏
- **author**: 宝玉（@dotey）
- **content**: |
  一个 GPT 6.3 Astra 开发的类似于王者荣耀的开源网页游戏

  项目地址：https://github.com/kevintngo/starglade-astra
  在线试玩地址：https://kevintngo.github.io/starglade-astra/

  问题来了：
  这个游戏 20 分钟能开发出来吗？
  你愿意玩这游戏吗？ https://t.co/XapRG1aeuF

  【引用帖 https://x.com/i/status/2132577679430037902】
  GPT-6.3 Astra + three.js + fal

  Battle arena game, playable in your browser on desktop and mobile https://t.co/sTJFj6mHZx
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 22594, "likes": 93, "bookmarks": 94, "replies": 52}
- **raw_comments**:
  1. @jaywcjlove（2026-12-15 14:54:50+08:00，点赞 1）：@dotey 20 分钟够呛，至少 1小时 😂
  2. @wlqk143769（2026-12-15 15:03:14+08:00，点赞 0）：@dotey 20 分钟出个能玩的原型我信，单机打 bot 问题不大。真难的是多人联机，帧同步还是状态同步、延迟补偿这些，才是工作量大头。
  3. @0x110119（2026-12-15 14:17:10+08:00，点赞 0）：@dotey 20 分钟做出能玩的竞技场，难的已经不是开发，是玩法和数值调优。代码便宜了，判断一款游戏好不好玩反而成了稀缺能力。
  4. @lmf_PPG（2026-12-15 15:25:50+08:00，点赞 0）：@dotey 20分钟搓出个能跑的架子确实牛逼，但真让我天天开网页玩这个还是算了，没匹配没手感的图啥

### [24] 怎样判断该放弃一个 AI 编程会话、重开一个新的？
- **post_url**: https://x.com/anisvahora786/status/2132393086701752581
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-14 16:31:44+08:00
- **title**: How do you decide when to abandon an AI coding session?
- **author**: Anis Vahora（@anisvahora786）
- **content**: |
  How do you guys decide when to abandon an AI coding session and start a fresh one?

  Sometimes fixing the same issue for another 20 minutes feels less productive than opening a new session with a clean prompt.

  Has anyone figured out a reliable way to know when the context is doing more harm than good?
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 469, "likes": 7, "bookmarks": 0, "replies": 6}
- **raw_comments**:
  1. @ivan_richter（2026-12-14 16:59:47+08:00，点赞 2）：@anisvahora786 Once it starts completely ignoring whatever you wanted it to do outside the scope of the original prompt. It starts only caring about the first and last prompt it got, completely ignoring whatever happened during the session.
  2. @Ismail_Founder（2026-12-14 17:55:48+08:00，点赞 1）：@anisvahora786 My rule is if the AI starts repeating the same fixes or breaking things it already fixed, I start a fresh session with a summary of the issue and what we've tried so far.
  3. @anisvahora786（2026-12-14 18:18:21+08:00，点赞 1）：@Ismail_Founder I’ve noticed this too. Do you also switch models when that happens, or does a fresh session with the same model usually solve it for you?
  4. @confid_sh（2026-12-14 22:23:52+08:00，点赞 0）：I usually drop the session once the same error survives two tries and the model starts inventing paths that do not exist. A fresh window plus a short recap of the actual goal beats another twenty minutes of confident wrong answers. The context stops helping the moment it keeps the early wrong assumption alive.
