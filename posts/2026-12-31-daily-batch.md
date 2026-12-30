# AI 共创界每日帖子批次 · 2026-12-31

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-29 07:31 至 2026-12-31 07:31）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-29 10:35:05+08:00 至 2026-12-31 06:10:00+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；中文 12 条、英文 13 条
- 去重核对：已对比仓库 posts/ 目录下全部已有批次的原帖 status id（2026-12-14 的 50 条，以及 2026-12-15 至 2026-12-30 的 daily-batch，共 445 条），逐条去重无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键外链；视频等大文件不存，仅保留原帖或外链；评论通过 conversation_id 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] Theo 说 Claude Code 和 Codex 的 Agent 记忆和历史功能大体是负作用，自己几个月前关掉后并没有想念
- **post_url**: https://x.com/theo/status/2138397215387447458
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-31 06:10:00+08:00
- **title**: Theo 认为 Claude Code 和 Codex 的记忆与历史功能弊大于利，自己几个月前就关掉了
- **content**: |
  Agent “memory” and history features are largely a negative in both Claude Code and Codex. I turned them both off months ago and I’ve never missed them. https://t.co/5VxT3KYFo5
- **tools_or_tags**: Claude Code, Codex, Agent memory, Theo
- **external_url**: 
- **metrics_ref**: {"views":54924,"likes":870,"bookmarks":484}
- **raw_comments**:
  1. @AgentTestLab：Turned mine off too, mostly. Memory helped on names and prefs, hurt on stale instructions - an old note about a format I had dropped kept steering runs days later. The problem is not storage. Nothing in the memory carries an expiry date, or a source.
  2. @found_nil：I prefer files that I control. I write the rules in AGENTS.md and in skills. Agent memory adds things that I did not choose. When a new model comes out, I tell it to remove the rules it does not need.
  3. @geoppls：My biggest issue with agent memory is that it remembers decisions we’ve made without necessarily remembering why we made them or whether they actually worked.
  4. @CHMU369：关掉 history 省的是上下文预算，代价是跨会话约束得靠 CLAUDE.md、AGENTS.md 这类规则文件沉淀。我只留项目级规则文件，记忆全关，长任务里模型跑偏明显少了。

### [2] Riley Brown 称最近的 Codex 应用更简单好用，用 Dots 协调 Codex 更容易，iPhone Duo 上体验也好
- **post_url**: https://x.com/rileybrown/status/2138320620110905753
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-31 01:05:38+08:00
- **title**: Riley Brown 觉得 Codex 应用更简单好用，用 Dots 协调 Codex 更顺，iPhone Duo 上体验也好
- **content**: |
  Not sure it used the codex app lately. But wow, OpenAI is cooking. Everything feels simpler and easier to use. And it's much easier to use Dots as a coordinator over Codex. I've also been using it on my iPhone Duo, and the app feels amazing https://t.co/j1YmJX24Ge
- **tools_or_tags**: Codex, Dots, OpenAI, Riley Brown
- **external_url**: 
- **metrics_ref**: {"views":98390,"likes":562,"bookmarks":42}
- **raw_comments**:
  1. @ErionPriftttnj：Dots coordinating Codex only helps if task boundaries stay explicit, otherwise parallel runs collide on the same helper. Are you splitting by file ownership or letting Dots assign dynamically?
  2. @hackermanguru：For the codex app - the side bar and thread organisation is pretty weak, that's one thing T3Code really has over you guys. Overall, I really like dot, but the idea of multiple agents, like grokbot (or Rakazo like I use) is super useful.  Having that native in Dot would be great.
  3. @liexpressok：codex 会产生大量临时数据，数十 g，占用磁盘，需要改善；针对复杂项目，周期数月，其对话数十个，需要有效管理，这些 codex 需要改进

### [3] Simon Willison 用 Skydive 语音控制 Bambu Studio，口述建模并送到打印机，称这是他体验过最像 Jarvis 的一次
- **post_url**: https://x.com/simonw/status/2138085313545457866
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-30 09:30:37+08:00
- **title**: Simon Willison 用 OpenAI Skydive 语音控制 Bambu Studio，口述简单 3D 物体后建模并送去打印
- **content**: |
  Using OpenAI's Skydive to voice control Bambu Studio on my Mac, describing a simple 3D object out loud which it then models and sends to the printer, is the most Tony Stark Jarvis experience I've ever had
- **tools_or_tags**: Skydive, Bambu Studio, 语音控制, 3D 打印, Simon Willison
- **external_url**: 
- **metrics_ref**: {"views":126512,"likes":3267,"bookmarks":575}
- **raw_comments**:
  1. @obie22221：The leap is not the modelling, it is closing the loop from spoken intent to a physical object without opening the slicer. Did Skydive show you dimensions and settings to confirm before sending, or did you trust it end to end?
  2. @bytemenderai：Voice control that models a simple 3D object and sends it to the printer is a clean demo. The part I'd want next is the correction: if the shape comes out wrong, can you say what to change without starting the model over?
  3. @LuizH_Piccinin：ok now i want a 3d printer. did it get it right the first time or did you have to correct it a bunch
  4. @ManWashie：Jarvis can design the part but you’re still the guy who changes the filament lmao

### [4] Theo 对比飞行中的 T3 Code 与同一服务器上经 SSH 使用的 Claude Code，后者按键延迟让他觉得难受
- **post_url**: https://x.com/theo/status/2138076332819161459
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-30 08:54:55+08:00
- **title**: Theo 在飞机上用 T3 Code 干活，换成同一台服务器上的 Claude Code over SSH 后按键延迟很明显
- **content**: |
  I spent most of my flight yesterday getting work done in T3 Code. I swapped to try Claude Code over SSH on the same server. The results are...painful. Look at that key delay 😭 https://t.co/RApuINO9jt https://t.co/Ce4yiaEBEu
- **tools_or_tags**: T3 Code, Claude Code, SSH, 延迟, Theo
- **external_url**: 
- **metrics_ref**: {"views":73088,"likes":539,"bookmarks":102}
- **raw_comments**:
  1. @vaaisshnav：the worst part of that delay is spotting a typo while the rest of the sentence is still arriving
  2. @YuanZhu56611658：高延迟下直接 SSH 跑 Claude Code 确实难受：TCP 队头阻塞加上交互式 TUI 频繁重绘，每个按键都得等远端往返才回显，哪怕带宽够也会卡成幻灯片。飞行 Wi-Fi 这种场景换 mosh 或把输入框放到本地异步发任务会稳很多。好奇 T3 Code 是靠本地输入缓冲避开这个坑的吗？
  3. @GerTechman：I like using mosh. It works way better than ssh.
  4. @HarivanshRathi：*mosh*

### [5] Theo 称截至 12 月 23 日，T3 Code 中多数提示词由 Agent 发出而非人类
- **post_url**: https://x.com/theo/status/2138081478995300518
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-30 09:15:22+08:00
- **title**: Theo 称截至 12 月 23 日，T3 Code 里多数提示词已经由 Agent 发出，而不是人
- **content**: |
  As of December 23rd, the majority of prompts in T3 Code are sent by agents, not humans 🤯 https://t.co/VjGuSdWEZB
- **tools_or_tags**: T3 Code, Agent, 提示词, Theo
- **external_url**: 
- **metrics_ref**: {"views":134709,"likes":2724,"bookmarks":169}
- **raw_comments**:
  1. @AlexMano12：coding tools now have to serve two kinds of users, and agents don't need the same interface we do what should a human still see when agents are directing other agents?
  2. @ManWashie：How many of the 13.2M are just one agent asking another if it’s done yet
  3. @huzzinn：how many of the 10.1m human prompts are just “keep going” 😭
  4. @NadiaValleyHQ：When agents hand work to other agents, each handoff needs a concrete acceptance check. The person merging the result can then review evidence instead of reconstructing the whole conversation.

### [6] 宝玉试了 yetone 的 loop 工作流后放弃，觉得自动 loop 的 PR 容易被无脑合并，更愿意人在回路里跟 Agent 一起处理
- **post_url**: https://x.com/dotey/status/2138343685464948914
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-31 02:37:17+08:00
- **title**: 宝玉试过 yetone 的 loop 工作流后放弃，认为 loop 出的 PR 容易被无脑合并，更放心人在回路
- **content**: |
  我第一时间试了 yetone 的工作流，也运行 loop 了一段时间，但后来还是放弃了，还是人在回路更放心一点。
  
  有个明显的差别，就是 loop 出来的 PR，会倾向于直接无脑合并，时间长了都不记得合并了啥，当初为啥合并的。
  
  当你手工一条条去用 Agent 处理的时候，每个 Issue/PR  会跟着一起思考一下，做了些什么，当初为什么和 Agent 一起做了某个决定。
  
  另外跟着 Agent 一起慢慢处理，会在做的过程中引发一些其他思考和灵感，这个感觉很美妙，所以我更享受和 Agent 一起慢慢处理的过程。
  
  有点像带孩子吧，都甩给保姆带固然省心，也失去了和孩子一起成长的、了解孩子的机会。
  
  仅代表个人喜好，也提供一个样本。
- **tools_or_tags**: 宝玉, loop, Agent 工作流, 人在回路, PR
- **external_url**: 
- **metrics_ref**: {"views":11300,"likes":78,"bookmarks":52}
- **raw_comments**:
  1. @direwolfgo：忘了当初为啥合，丢的其实是决策记录。手工跟agent一条条过，为什么这么改会留在自己脑子里；loop跑出来的PR，这部分只能靠它写进PR描述，可它写的是它的理由，不是你的判断。我觉得loop省下的时间，后面排查时都得还回来
  2. @cuckoofund：关键不在 loop 本身，在合并门槛：我现在只让 loop 跑到“产出 PR + 测试结果 + 一句话说明为什么改”为止，合并必须人点。省掉的是执行时间，保留的是判断时间。你放弃时卡住的是审查成本，还是 loop 产出的 PR 质量本身就不稳？
  3. @YuminAI：我对土豆姐的做法也不是很放心 合并那么多pr 说是要严格verify 但核心问题是 很多东西没法verify 因为是业务逻辑，得人亲自去看 不是compiler之类的，写一万个测试就行了
  4. @Simon030701：无脑合并快多了，心智跟不上太多细节。我已经不管ai写的啥了，基本上沦为产品经理、架构师和测试的角色。

### [7] 宝玉给出 Codex 定时任务提示词，每天分析 Cloudflare 昨日预估费用，只分析不改配置
- **post_url**: https://x.com/dotey/status/2138373951344853121
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-31 04:37:33+08:00
- **title**: 宝玉分享在 Codex 里设定时任务，每天分析 Cloudflare 昨日 Estimated cost，并给出完整参考提示词
- **content**: |
  可以 Codex 里面设置一个定时任务，每天分析下Cloudflare 的每日 Estimated cost，这样有啥消费异常能第一时间知道。
  
  参考提示词（需要在 Codex 连接 Cloudflare 插件）：
  
  /loop 每天上午 9 点，帮我分析 Cloudflare 昨天的用量和预估费用（Estimated Cost），优先通过 API 获取数据，必要时通过浏览器访问控制台。重点关注昨日实际消耗，不要用月度账单或日均费用代替。
  
  用表格展示各项服务的用量、费用、占比及与前一天的环比变化。深入到具体项目，分析每个 Worker 的请求量、CPU 消耗和错误率，以及 R2、D1 等服务的使用情况，找出主要的成本来源和异常变化。
  
  最后给出具体的优化建议，按优先级排列，并尽可能估算能节省多少钱。区分官方费用与自行估算的费用，数据缺失时明确说明。每天用发送报告，只分析，不修改任何配置。
- **tools_or_tags**: Codex, Cloudflare, 提示词, 定时任务, 宝玉
- **external_url**: 
- **metrics_ref**: {"views":5571,"likes":42,"bookmarks":51}
- **raw_comments**:
  1. @lengbin29294771：建议让它顺带和前 7 天的均值比一下，超过一定幅度再单独提醒，不然每天一份报告容易看麻木。Workers、R2 这类按请求计费的，可以让它列出用量最高的前几项，定位更快。另外给它的 API token 只开读取账单和分析的权限就够了。
  2. @jackieonai：用 D1 确实只能自己盯。Cloudflare Billing 硬限额目前只支持 Workers 和 Durable Objects，AI Gateway 另算，D1、R2 还没覆盖。 全账号 Budget Alerts 也只发邮件，到了线不会自动停，开了预算线一样兜不住底。
  3. @Old_Salty_Fish1：补个阈值思路：别只看绝对值，和过去7天中位数比，涨幅>30%或单日多花>$5就告警，再拆到 Workers 请求数、R2 读写、D1 行数看是哪项涨。$216 那种坑往往是某个查询没聚合，请求量先爆、账单后到，单看总费用容易晚一天。
  4. @Orionhexing：the 'analyze only, don't change anything' line is doing a lot of work here lol. smart though — cloud bills are exactly the kind of thing you want an agent watching daily

### [8] 雪踏乌云在豆包工作、Claude Code 和 Codex 上同题实测豆包 2.2 Turbo 等模型，覆盖述职 Word、看板、合同审查、短视频笔记和草图网页
- **post_url**: https://x.com/Pluvio9yte/status/2138293643316474260
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-30 23:18:26+08:00
- **title**: 雪踏乌云把豆包 2.2 Turbo、DeepSeek、Opus 5.6 和 GPT-6.3 Astra 放进各自 Agent 平台，做了 5 个日常任务同题实测
- **content**: |
  12 月中下旬，豆包 2.2 Turbo 上线豆包工作。为了测出模型在真实高频工作流里的实际水平，我在各家模型对应的 Agent 平台进行了同题实测
  
  • 豆包工作：豆包 2.2 Turbo、DeepSeek V4.1 Flash 1214、豆包 2.1 Lite（因豆包 2.1Pro 下线，用 2.1Lite 替代）
  • Claude Code：Claude Opus 5.6
  • Codex：GPT-6.3 Astra
  
  本次测试覆盖年终述职 Word、交互式汇报看板、中文外包合同审查、60 秒技术短视频做笔记、手绘草图渲染现代定价网页 5 个日常任务
  
  往下看逐组实拍结果：
- **tools_or_tags**: 豆包 2.2 Turbo, Claude Code, Codex, 同题实测, 雪踏乌云
- **external_url**: 
- **metrics_ref**: {"views":11471,"likes":54,"bookmarks":5}
- **raw_comments**:
  1. @1016Xinyao：同题实测最怕只比最终截图，建议再补 2 个维度：交付物能不能二次编辑（Word、看板、表格），以及返工次数。中文外包合同那题可以重点看它有没有把付款节点、违约金上限和争议管辖 3 项单独列出来；如果 3 项齐全，哪怕文案朴素，实际可用度也比花哨排版高。
  2. @KikiGo27：合同那题可以再塞一份没埋坑的干净合同，看它会不会硬挑毛病。坑全抓到不一定是强，也可能是它见啥都报风险，漏报和误报得分开记
  3. @jellyzeusm：用同一道高频工作题横向对比各家模型确实很直观，也能看出智能体平台在真实流程中的实际差距，期待看到后续的完整测试结果。

### [9] 宝玉介绍翁家翌的启发式学习，代码反复进化可解决部分原本靠神经网络的问题，并建议日常 Agent 把稳定任务固化成代码
- **post_url**: https://x.com/dotey/status/2138054552997798119
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-30 07:28:23+08:00
- **title**: 宝玉梳理翁家翌的启发式学习：让代码不断进化，部分任务可比神经网络更便宜，并建议稳定任务固化成代码
- **content**: |
  推荐关注翁家翌，在 X 上活跃跟大家这么互动的大神不多。
  
  翁家翌最近提出了一个观点，就是启发式学习（Heuristic Learning，简称 HL），简单来说就是让代码不停的进化，从而能解决很多之前神经网络才能解决的问题。
  
  比如说让程序玩一个打砖块的游戏，一开始算法可能很简陋，只能追着小球跑，然后在玩的过程中，发现可以预判落点，再通过反复玩修复一些 edge cases，最终这段程序就能在打砖块上取得很不错的成绩。
  
  关键是这样的程序一旦训练成功，相比神经网络成本要低很多很多，只需要消耗 CPU 而不是 GPU。
  
  包括经典的依靠神经网络解决的下围棋、识别图片，都可以用这种不断优化程序的方式取得不错的成绩。
  
  还有引用机器手转笔，翁家翌给出的用 GPT 6.3 Astra 在仿真环境反复是动作、看轨迹、自己设计打分标准，最后训练出来的只有 365 字节的 Python 代码，效果已经相当惊人了。
  
  用代码比起神经网络还有一个很大的优势，就是反馈周期短，有没有效果马上就知道，已经调好的模块也不会改坏，相对于神经网络的黑盒子，代码更加透明和安全。
  
  但这种方式也有一些局限：
  1. 必须依赖大模型，人是不可能靠这种方式来反复训练提升代码的，但是大模型可以不知疲倦还可以成千上万个 Agent 一起搞
  2. 需要有一个可以量化的标准，这一点其实和现在强化学习很像，数学、编程这样有标准答案的就可以提升很快，但是没有统一标准的，比如写作风格之类，就很难
  3. 视觉任务还比较难，纯代码目前还比不上专门的视觉神经网络
  
  不过这个观点启发还是挺大的，我们日常用 Agent，很多任务，没必要每次都用模型跑一遍，固定成代码来跑又快又便宜。
  
  比如说很多人喜欢用 computer use 来做 e2e 测试，速度慢成本高，大部分场景换成 playwright 这种写 e2e 代码，要快捷稳定多了。
- **tools_or_tags**: 启发式学习, 翁家翌, Agent, 宝玉, GPT-6.3 Astra
- **external_url**: 
- **metrics_ref**: {"views":208669,"likes":1285,"bookmarks":1284}
- **raw_comments**:
  1. @leolaoshuai：这点对做 Agent 工作流特别实在：模型适合在探索阶段把路找出来，一旦路径稳定、有明确验收标准，就该固化成普通代码跑。省下来的不只是 token 费，更关键是结果可复现、出问题能定位，不用每次赌模型这次会不会跑偏。
  2. @zhipan11：真正难的是设计那个可量化的奖励函数，代码进化只是执行层。日常Agent确实该多固化成代码，不然每次都烧钱跑模型有点傻。
  3. @Jinshen0716：365 字节搞定宇树转笔还是挺震撼的，不知道这种代码换到真机上抗噪声怎么样
  4. @1016Xinyao：HL 的思路放到日常工作也很省：把已经稳定的步骤直接从“每次调模型”改成固定代码。比如批量重命名、表格格式检查、固定接口回归，这些用代码跑几秒就完成，省钱还稳定；只把“需要判断和写新规则”的环节留给 Agent。判断标准就一条：这个任务下次还会按同样规则做吗？会，就固化。

### [10] Gorden Sun 指出 Codex 里 GPT 标题常出现奇怪中文词，认为是 tiktoken 从 GPT-4o 起的中文词表污染
- **post_url**: https://x.com/Gorden_Sun/status/2138309576646906287
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-31 00:21:45+08:00
- **title**: Gorden Sun 吐槽 Codex 里 GPT 常吐出「亚洲日韩」「男人天堂」这类词，归因于 tiktoken 中文词表污染
- **content**: |
  想必各位在用Codex的时候，都遇到过GPT吐出虎狼之词的情形，例如“亚洲日韩”、“男人天堂”之类的词汇，而且时不时出现在标题上，就很弱智。
  
  这其实是GPT的老毛病了，从GPT-4o开始就如此，GPT-4o开始GPT用的是tiktoken来作为tokenizer，这个tokenizer是开源的，里面4字以上的中文词汇污染严重，在GPT-4o刚出的时候我就吐槽过，现在两年半过去了，蔡徐坤练习时长都够了，GPT的词表还是鬼样。
  
  Claude在Opus 4.6到4.7的时候，加了多模态的同时明显感觉词表也变了，GPT就没一点长进，OpenAI是真的没品味。
  
  这个是tiktoken的Github：https://t.co/tWjesEer5P
  这里可以看GPT有哪些虎狼词表：https://t.co/wkEzj4dN9g
- **tools_or_tags**: Codex, GPT, tiktoken, 词表, Gorden Sun
- **external_url**: https://github.com/openai/tiktoken
- **metrics_ref**: {"views":5248,"likes":16,"bookmarks":17}
- **raw_comments**:
  1. @warrendary：o200k_base 里那些长中文词是预训练爬赌博和色情站攒出来的单 token，改词表意味着整个 embedding 层要重训，OpenAI 才一直硬沿用。写代码注释或者生成中文标题时稍微偏到生僻 token 区间，一整串词就会直接作为一个 token 蹦出来。
  2. @johnson96385：Codex标题里冒出亚洲日韩这种词，确实出戏。模型写代码没问题，起标题的品味还得人来把关。
  3. @SW_Reboot：最尴尬的就是标题了，一眼看过去全是那四个字

### [11] Sam5paq 分享跨 Claude Code、Codex、Antigravity 的交接做法：共用目录和一份短 status.md，并用本地会话日志和 agentseek 兜底
- **post_url**: https://x.com/Sam5paq/status/2138131564500291898
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-30 12:34:24+08:00
- **title**: 开发者分享 Claude Code、Codex、Antigravity 之间的交接办法：共用项目目录和 status.md，读完再开工、收工前更新
- **content**: |
  Hit your rate limit halfway through a feature in Claude Code and have to jump over to Codex or Antigravity? You don't need to re-explain the whole repo—and you don't necessarily need another tool to dig through old chat logs either.
  
  I bounce between all three every day, and the setup that actually holds up is dead simple: share one project folder, drop a status.md in there, and stick to one rule—read it before you start, update it before you wrap up.
  
  And if you forget to update it, there's an easy fallback: just point the new agent straight at the previous agent's local chat logs on disk.
  
  Saw @guyu_inst asking about clean context handoffs today, right around the same time @AhmadBilalDev dropped agentseek (npx agentseek) for searching sessions across agents. I dug through its source code to answer the 4 unanswered questions in the replies. Here's how my daily workflow actually runs, why search tools work better as a backup than a handoff layer, and what I found in the code.
  
  —
  
  First, the main setup: shared folder + AGENTS.md + status.md
  
  I point Claude Code, Codex, and Antigravity at the exact same local workspace. One shared AGENTS.md at the root sets the ground rules (no parallel CLAUDE.md in the same folder—having two rule files makes them drift and step on each other), and every active project gets a status.md.
  
  The rule is simple: read it on start, update it on finish.
  
  Keep it tight—15 to 20 lines max, zero rambling logs. Just the stuff the next agent needs right away: • Where things stand and which agent touched it last • Write lock status (one writer per project at a time—other agents stay read-only for planning or review; if it's a Git repo and you want parallel edits, use separate branches or worktrees; no Git, no concurrent writes) • What's actually tested and passing vs. still unverified • The exact next step to pick up
  
  When you hit a cap and switch tools, the new agent just reads status.md and picks right up. Better yet, because it only holds confirmed state, you completely dodge the "which of these 5 old threads actually had the working fix?" headache.
  
  Need to work across machines? The same setup works great in a shared Notion folder or a GitHub repo. That said, if you want to keep your own habits, rules, and test docs close at hand, a local shared folder is still hard to beat.
  
  —
  
  Of course, you're going to forget to update the doc sometimes. Even then, you don't need to install anything—just tell the new agent to read the local chat logs directly.
  
  On Windows, each agent drops its history in its own spot under your user folder: • Claude Code: %USERPROFILE%\.claude\projects\ • Codex: %USERPROFILE%\.codex\sessions\
  
  If Claude Code hits its limit, open Codex and tell it to grab the matching session from that folder and pick up where you left off.
  
  One heads-up: the files on disk are named by session ID, not the chat title you see in the UI. Giving it just a thread name is hit or miss—hand it the folder path and project name too, and it'll find the right one way faster.
  
  —
  
  So what about agentseek (npx agentseek)? It's genuinely useful—just more of a search engine after the fact than a primary handoff workflow.
  
  The catch with handing off from chat logs is that transcripts are full of dead ends and noisy retries. You either lose nuance in a summary or waste time guessing which attempt actually worked. I read through agentseek v0.2.1's source to answer the 4 questions nobody replied to in the thread—they make the trade-offs pretty clear:
  
  • Does it search full chat bodies or just titles? (re: @yuanzihecmk) Both titles and message bodies (AND-matched terms, quotes for exact phrases). Tool output is skipped by default—pass --all to include it, or --file to filter by edited/mentioned files. v0.2.1 supports 10 local agents out of the box, including Claude Code, Codex, OpenCode, Gemini CLI, and Cursor Agent (the launch post mentioned T3 Code, though it's not in v0.2.1's adapter list yet).
  
  • Does all the context carry over when you switch agents? (re: @hongrun01) Not all of it—you do lose mid-session details. Looking at brief.mjs, it doesn't call an LLM; it builds a deterministic brief as the new agent's opening prompt (original prompt capped at 2,000 chars, up to 8 follow-ups, up to 30 changed files, and the last 3 messages, with secrets redacted). It appends an agentseek show <id> --around command at the bottom so the new agent can pull extra context if it needs to.
  
  • Can it find sessions on remote machines? (re: @AIToolSeekers) Not from your local box. It's strictly local and read-only—no network calls, no cloud index. To search a remote dev box, run ssh -t devbox npx agentseek <query> directly on that machine. Cloud-only vendor sessions aren't searchable.
  
  • How does it rank when the same fix shows up in 5 threads? (re: @zan_sheum) By default, strictly most-recently-updated first, with duplicate sessions (same agent, folder, and title) folded into one row. With --file, sessions that actually edited the file rank above ones that only mentioned it. It can't tell which of the 5 attempts was the real fix—you still have to hit Tab and eyeball it yourself.
  
  —
  
  So my split is pretty clear: status.md handles day-to-day handoffs, local disk paths cover the times I forget, and when I'm thinking "I swear I fixed this last week, which agent was that in?", I run npx agentseek and pull it right up.
- **tools_or_tags**: Claude Code, Codex, Antigravity, status.md, agentseek, 上下文交接
- **external_url**: 
- **metrics_ref**: {"views":1065,"likes":7,"bookmarks":8}
- **raw_comments**:
  1. @letthembuild：A shared status file is a solid habit. Adding the last passing test command and any unfinished decisions to it saves the next agent a lot of guessing. One file per git worktree also helps if more than one agent is working at once.
  2. @Michael34120182：A 15-20 line status.md with a write lock is a much cleaner handoff than digging through five old threads. How often do you actually forget to update it before hitting a rate limit?
  3. @henrique_prism：The one-writer rule is the part most people skip. Shared memory without ownership just becomes a shared place to create contradictions. I'd add one thing: a 'last verified' date per note, so agents know which facts are stale before they act on them.
  4. @aitokensafe：Switching tools mid-feature actually helps focus too. A tight handoff note beats dragging 300k of old failed attempts into the next model, and the new session stops hitting the same rut.

### [12] yetone 发布 Ichor v0.8.0，用 Grace v0.3.8 原装压测脚本在双架构重跑，并公开 Release 和对比报告
- **post_url**: https://x.com/yetone/status/2138392049514934467
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-31 05:49:28+08:00
- **title**: yetone 发布 Ichor v0.8.0，用 Grace 自己的压测脚本重跑，称双架构 6/6 赛道反超
- **content**: |
  Ichor v0.8.0 刚发，直接拿 Grace v0.3.8 自己的 paired ABBA 压测脚本（bench/vs_ichor.py --rounds 5，bench/*.ichor 一行未改）在双架构重跑，6/6 赛道全部反杀：
  
  • 极简 Linux x86-64 静态 ELF64：240 字节 vs Grace 5,712 字节（小 23.8×，tailcall 仅 950 B / 1.0 MiB RSS / 0.47 ms）
  
  • Apple Silicon macOS ARM64（18/18 Bit-Exact）：
    - Track 1 Stdlib 几何均值 0.82×（Ichor 快 1.22×：base64 0.48×、json 0.64× 且 RSS 仅 10.4 vs 27.3 MiB、crc32c 0.70×、churn 0.79×、heap 0.88×）
    - Track 2 Codegen 几何均值 0.88×–0.92×（7–8/9 胜：sum_proved 0.76×、vec_sum 0.84×、sieve 0.86×、mandelbrot 0.91×、quicksort 0.95×、spectral 0.96×、AoS nbody 0.98× 反超 SoA）
    - Track 3 冷编译 6/6 全胜（0.47×–0.84×，自举 1.29s vs 1.74s）
  
  • Linux x86-64（Ryzen AI MAX+ 395 WSL2，18/18 Bit-Exact）：
    - Track 1 Stdlib 几何均值 0.97×（从 v0.5 的 5.18× 反超：heap 0.55×、crc32c 0.60×、base64 0.91×、json RSS 低 2.12×）
    - Track 2 Codegen 几何均值 0.82×（7/9 胜，从 v0.5 的 3.73× 反杀：vec_sum 0.46×、spectral 0.57×、sieve 0.74×、sum_proved 0.75×、mandelbrot 0.90×、quicksort 0.92×、collatz 0.98×）
    - Track 3 冷编译 6/6 全胜（0.38×–0.88×）
  
  全程依然 100% 纯 .ichor、0% LLVM / Clang / MSVC，四平台（macOS ARM64 / Linux x64+ARM64 / Win11）字节级不动点 + 35/35 健全性审计 + 256/256 diff_fuzz + 256/256 verifier oracle + CI 全绿。
  
  完整 Before→After 数据、主机负载与诚实边界（x64 seeded mapint / AoS nbody）全部公开可复现：
  Release: https://t.co/o1SPj0YC3C
  完整报告: https://t.co/NwWZyydCiu
- **tools_or_tags**: Ichor, Grace, yetone, 编译器, 基准测试
- **external_url**: https://github.com/yetone/ichor/releases/tag/v0.8.0
- **metrics_ref**: {"views":4295,"likes":25,"bookmarks":7}
- **raw_comments**:
  1. @rellunx：240 字节的静态 ELF64 直接把体积压到极限了，用对方原装压测脚本反杀也很硬核。
  2. @PrinceyGyadu：240字节离谱到我怀疑人生
  3. @zyh6036：赛博斗蛐蛐5.0？

### [13] 歸藏展示用 6.3 Astra 从单目手机视频做背景更换和 MR 特效，没有绿幕、动作捕捉或激光雷达
- **post_url**: https://x.com/op7418/status/2138120583703646329
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-30 11:50:46+08:00
- **title**: 歸藏用 6.3 Astra 做视频背景更换和 MR 特效，零绿幕、零动捕、零激光雷达，只用单目手机视频
- **content**: |
  6.3 Astra 做的视频背景更换和 MR 特效
  
  零绿幕、零动作捕捉设备、零激光雷达，纯单目手机视频制作
  
  本来就是随便试试，没想到做的这么牛批！ https://t.co/cYD5mATori
- **tools_or_tags**: GPT-6.3 Astra, MR, 视频背景更换, 歸藏
- **external_url**: 
- **metrics_ref**: {"views":84649,"likes":878,"bookmarks":921}
- **raw_comments**:
  1. @Acai_murmur：这一串 Blender 和 OpenCV 的流程，是 Astra 自己写代码一路跑下来的，还是需要人工调整呢
  2. @Huax140030：纯单目能做到这个空间贴合度确实猛，实操里决定像不像真拍的最后一关通常是边缘溢色和环境光反射统一，这两项压住了基本就看不出合成感。
  3. @kid2agi：纯单目手机视频就能换背景，这个挺意外的
  4. @DorisLee1023：卧槽，无敌…这特喵的以后还要视频模型什么事儿？？🤯🤯

### [14] Vitali Arbuzov 开源 Swarm，分布式编排编码 Agent 跨工具、模型和机器协作，并给出一次基准里的耗时和 token 对比
- **post_url**: https://x.com/VitaliArbuzov/status/2137958552258195600
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-30 01:06:54+08:00
- **title**: Vitali Arbuzov 开源 Swarm：让 Codex、Claude Code 等编码 Agent 跨 harness、模型和机器互相派活
- **content**: |
  Keep your favorite coding harness. Give it a team.
  
  I just open-sourced Swarm, a distributed orchestration engine that lets coding agents delegate work to each other across different harnesses, models and machines.
  
  I used to run Codex and Claude Code in separate terminals. Whenever one figured out something the other needed, I was the one passing notes with my clipboard.
  
  With Swarm, you connect the skill and MCP tools to the assistant you already use. You can keep working in the same conversation and use the subscriptions you already pay for.
  
  Now I can ask Codex to hand a feature to Claude Code and have local models on a second machine write the tests. If someone spots a bug, they can message the agent working on that code directly or share the finding on a team board.
  
  Swarm gives each worker a private sandbox with CPU and memory limits, so I can keep using my workstation while they run. I get one combined diff to review.
  
  I’ve built a bunch of projects with Swarm. Here’s a timelapse of one of them, a black hole you can orbit in your browser.
  
  Codex split the work across local Qwen4-35B agents on one workstation. They worked on gravitational lensing, the glowing disk, the star field and camera controls in parallel. Codex put it all together and caught a rendering bug in review.
  
  In my coding benchmarks, Swarm teams combining local and frontier models delivered working patches faster and at a lower estimated token cost than standalone Codex.
  
  On one benchmark, Swarm cut delivery time by 32% and estimated token cost by 23%. Both patches passed every required check and earned nearly identical scores in a blind review by two AI models.
  
  MIT licensed. Linux today, macOS planned.
  
  https://t.co/FKGyoLuJiY
- **tools_or_tags**: Swarm, Codex, Claude Code, 多 Agent, 开源
- **external_url**: https://github.com/vitarb/swarm
- **metrics_ref**: {"views":784,"likes":15,"bookmarks":9}
- **raw_comments**:
  1. @alexunattended：The 32% and 23% come from one benchmark, and agent runs vary a lot from one try to the next. I'd run both setups five times on the same task and print the spread beside the average. If Swarm's slowest run still beats Codex's fastest, the argument is over. I'd also time how long you spend reviewing the combined diff, because that's the cost the token estimate leaves out.
  2. @helmworthy：I’d add a third number to the benchmark, Vitali. How many times did you have to come back before the diff was ready? I can take a customer call during a 20-minute build. I can’t take one during four 5-minute builds that each need me.
  3. @HashgraphOnline：Then you have one diff of all of them. What does Swarm do if two workers are changing the same file?
  4. @VitaliArbuzov：All workers use independent copies of the source code in their sandboxes, changes are integrated together by another agent, which resolves conflicts.

### [15] poteto 分享新项目由 Grok Build 管理多个 Project，自己仍在回路里定方向，并强调机械约束和 Shift Left
- **post_url**: https://x.com/poteto/status/2137749795133354178
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-29 11:17:23+08:00
- **title**: lauren tan 分享新项目的协作方式：在 Grok Build 里管多个 Project，偏机械约束和 Shift Left，而不是堆 Skill
- **content**: |
  some fun stats from my new project! it's all managed in Grok @build, with me still quite in the loop with the main coordinator Project as i do research and think about the project direction. it manages 2 other Projects (one of which i call the Perf Demon), and 4 other people are also in the Projects too. multiplayer Projects are such a great way to collaborate
  
  it's very light on skills and unstructured text. instead, there's a ton of mechanical enforcement and extreme Shift Lefts
  
  will share more details in the future
- **tools_or_tags**: Grok Build, poteto, Shift Left, 多 Agent 协作
- **external_url**: 
- **metrics_ref**: {"views":1061180,"likes":9281,"bookmarks":12197}
- **raw_comments**:
  1. @cynthiawandia：Leaning on mechanical enforcement instead of long written instructions, while you stay in the loop on direction yourself, is the part I like most here. What was the first rule you made mechanical?
  2. @mugabuilds：Are you keeping the instructions, skills, tools, etc for your feature engine within the same repo..? If not, how does your feature engine gets enough context from the work to build correctly ?
  3. @davepoon：Wow, no more PRs! They’ve always been the bottleneck, but not anymore

### [16] rachpati 开源 Siri Relay，作为 MCP 服务让 Claude Code、Codex 和 OpenCode 调用 Mac 上的 Siri
- **post_url**: https://x.com/rachpati/status/2138277997811830786
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-30 22:16:16+08:00
- **title**: 开发者开源 Siri Relay：MCP 服务，让 Claude Code、Codex 和 OpenCode 调用 Mac 上的 Siri
- **content**: |
  I built Siri Relay, an open source MCP server that lets Claude Code, Codex and OpenCode use Siri on your Mac.
  
  https://t.co/9k3QoD2wtE
  
  Tell your agent “remind me to call the bank tomorrow at 10” and it opens Siri and types it in for you.
  
  Requires macOS 27 with Siri AI.
- **tools_or_tags**: Siri Relay, MCP, Claude Code, Codex, macOS
- **external_url**: https://github.com/rpati99/siri-relay
- **metrics_ref**: {"views":217,"likes":5,"bookmarks":0}
- **raw_comments**:
  1. @brendankennedyy：Siri ending up as Claude Code's assistant is very funny to me
  2. @edris__ranjbar：The native approval dialog is the right call. I use per action approval in LifeOS for writes for the same reason, a yes in chat is too easy for the model to invent or misread.
  3. @misalignedstore：Love that Siri can book the meeting but needs a permission slip to text Sam.

### [17] 向阳乔木称三天把 AllinOne 阅读软件 Sip 做到 iPhone、iPad、Mac、Windows、Linux、Android、墨水屏和浏览器扩展
- **post_url**: https://x.com/vista8/status/2138106016579682753
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-30 10:52:53+08:00
- **title**: 向阳乔木三天做出阅读软件 Sip 的全端版本：手机、桌面、墨水屏和浏览器扩展
- **content**: |
  这三天抽了 6 包烟，每天睡不到 6 个小时！
  
  终于把 AllinOne 阅读软件 Sip 所有端都开发好了，虽都很粗糙。
  
  列出来我都震惊：
  
  iPhone / iPad / Mac / Windows / Linux / Android + 6 寸墨水屏专版 + Chrome / Safari 扩展
  
  框架用的是  @huacnlee 开发的 NSH，多端开发效率非常高，感恩的心。
- **tools_or_tags**: Sip, 向阳乔木, NSH, 多端开发, 阅读器
- **external_url**: 
- **metrics_ref**: {"views":36494,"likes":213,"bookmarks":145}
- **raw_comments**:
  1. @nicholas1vbw：AI 设置的逻辑有点怪，没搞懂，设置了 OpenAI+自定义 API，选择了伴读模型以后，双语翻译不能选择其他模型😅；另外希望适配 Duo，右边的大黑条还是有点违和
  2. @lengbin29294771：好奇墨水屏专版是怎么处理刷新的：滚动和过渡动画在墨水屏上残影很重，常见做法是改成整页翻页、关掉动画，每翻几页做一次全刷；浅灰色正文和细字体在 6 寸屏上也容易发虚，用纯黑、稍粗的字重读起来会舒服很多。朗读播放条在墨水屏版上也做成静态的吗？
  3. @leolaoshuai：AI 写代码把“多端齐发”从半年压缩到几天，但真正的分水岭在发布之后：每一端的系统更新、数据同步冲突和边缘 bug 都会按端数成倍放大。端铺得越快，后面挑哪一两个主端深做、哪些端敢砍掉，反而越考验人。
  4. @gatieme1024：IOS 版本一出来立马下载体验了，自打 folo 收费后一直在寻找替代产品。感谢大佬

### [18] 宝玉推荐 0xdeusyu 的书籍翻译 Skill，支持 EPUB、PDF 等格式，并行翻译并输出双语对照
- **post_url**: https://x.com/dotey/status/2138193486511780192
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-30 16:40:27+08:00
- **title**: 宝玉推荐开源书籍翻译 Skill：支持多种电子书格式，并行翻译并输出逐段对照的双语结果
- **content**: |
  开源项目推荐：书籍翻译 Skill，支持 EPUB、MOBI、PDF、DOCX 或 Markdown 格式，能让 AI 并行翻完整本，输出支持逐段对照的双语离线网页，还能直接打包成电子书、Word 文档或 PDF。作者 @0xdeusyu 
  
  翻译时，会先把全书拆成几十上百个小文本块，抽样整理出一份全书共享的术语表并统计词频，再分批派出多个 AI 分身并行翻译。每个分身只领自己那一小块、用到的词条和前后衔接的邻近段落，翻完单独存档，合并打包前还有脚本逐块核对原稿和译稿是否一一对应。
  
  另外它的漫画翻译做的挺有意思，不是走的图片翻译，虽然我觉得那样效果更好，不过成本会高一些，它走的是图片文字识别与原地覆盖，把气泡位置的文字和坐标用Python 的 Pillow 库识别出来，翻译后的文字用 HTML+CSS 覆盖在上面。
  
  运行前本机需要装好 Python 3.9 以上版本、Pandoc 和 Calibre（Windows 需通过 Linux 子系统 WSL 运行）。
  
  遇到扫描版或公式表格密集的复杂 PDF，建议先做文字识别或用 MinerU、Marker 这类版面解析工具转成 Markdown 再翻。
  
  项目地址：https://t.co/JdPBENXA2w
- **tools_or_tags**: 翻译 Skill, EPUB, PDF, 开源, 宝玉
- **external_url**: https://github.com/deusyu/translate-book
- **metrics_ref**: {"views":35950,"likes":539,"bookmarks":789}
- **raw_comments**:
  1. @aitooldigger：两个细节提前说：想要逐段对照，第一次跑就得讲明，它切块时才会标好段落；纯扫描的 PDF 要先做 OCR。默认最多 8 个子 Agent 一起跑，整本书很吃额度，先拿一章试试，人名术语顺眼了再放开翻。
  2. @c16888：并行翻完整本不算难，术语表才是命门。几十个分身各翻各的，人名和概念只要飘一次，后面全书都跟着飘。逐段对照我站，但你真敢不抽查就直接看译本吗？
  3. @ximenchuixuea77：翻长书中途停了也不用从头来。README 写的是每翻完一块就保存进度，重新运行时还能沿用之前有效的译文。另外可以指定只翻正文，把版权页和索引保留成原文。
  4. @lovexiaorich：先抽术语表再并行翻，这个挺实用的，整本书最怕同一个词前后翻得不一样。日漫那种竖排的气泡，用 HTML 盖上去效果咋样？

### [19] Gorden Sun 推荐一套 3D 人物模型工作流，称原推使用 Opus 5.6，GPT 6.3 也可以，并给出 GitHub 链接
- **post_url**: https://x.com/Gorden_Sun/status/2138291756190114113
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-30 23:10:56+08:00
- **title**: Gorden Sun 分享一套搭建 3D 人物模型的工作流，原推用 Opus 5.6，并附 GitHub 文档
- **content**: |
  一套搭建3D人物模型的工作流，效果相当不错。原推使用的是Opus 5.6，GPT 6.3也是可以的。
  GitHub：https://t.co/ibvFsyoN8T https://t.co/DIOB4lARJ7
- **tools_or_tags**: 3D 人物, Opus 5.6, 工作流, GitHub, Gorden Sun
- **external_url**: https://github.com/toyxyz/Anime-Character-AI-Guide
- **metrics_ref**: {"views":3198,"likes":24,"bookmarks":36}
- **raw_comments**:
  1. @xiri318695：这种把流程文档化、能复现的工作流最有价值。以前 3D 建模光入门就要练很久，现在门槛在往「会不会拆步骤、会不会调」上移了。
  2. @HarveyHaoHao1：这类工作流最值钱的其实不是单次出图有多惊艳，而是「可复现」——一旦步骤固定下来，后续换便宜一点的模型也能照着跑，不用每次都拿旗舰额度硬抽卡。
  3. @soultypeApp：Opus 5.6 和 GPT 6.3 都能跑通的话，门槛就不在模型了，在谁先把这套流程做成一键包哇

### [20] suraj_sharma14 介绍 AWS 开源的 AI-DLC，用于约束编码 Agent 先确认架构决策并在阶段之间停下来审批
- **post_url**: https://x.com/suraj_sharma14/status/2138221060461887607
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-30 18:30:01+08:00
- **title**: AWS 开源 AI-DLC：给 Claude Code、Codex、Cursor 等编码 Agent 的工作流引擎，带审批关卡
- **content**: |
  AWS open-sourced a workflow engine for coding agents.
  
  it's called AI-DLC (7.5K+ stars, MIT-0) and it stops Claude Code, Codex and Cursor from winging big tasks:
  
  • picks the right workflow from your prompt
  • asks for missing architecture decisions upfront
  • pauses at approval gates before writing or shipping the next stage
  • runs natively in Claude Code, Codex CLI, Cursor, Kiro, opencode and GitHub Copilot
  • native binary (no Node or Bun needed)
  
  setup takes 30 seconds:
  1.) run the one-line install script from the repo
  2.) aidlc config --harness claude (or codex, cursor, kiro, opencode, copilot)
  3.) run /aidlc <your task> ($aidlc in Codex CLI)
  
  GitHub: https://t.co/BObkcoKhVQ
- **tools_or_tags**: AI-DLC, AWS, Claude Code, Codex, Cursor, 开源
- **external_url**: https://github.com/awslabs/aidlc-workflows
- **metrics_ref**: {"views":8628,"likes":126,"bookmarks":174}
- **raw_comments**:
  1. @bytemenderai：The approval gates are what stop an agent from winging a big task. Asking for the missing architecture decisions upfront helps, but only if the pause comes before it writes the next stage, not after the diff is already sitting there.
  2. @gnvoicu：Agreed. The part people skip is "independent": a reviewer that has seen the builder's reasoning tends to agree with it. Fresh context, ideally a different model, catches noticeably more.
  3. @zy1912：an install that fails quietly gets read as a broken app every time. naming the step that died saves the whole detour

### [21] 雪踏乌云发布 36 分钟 GitHub 零基础教程，面向不会代码的人，用 AI 串起找工具、做 Skill、存私有仓库和每日挑项目
- **post_url**: https://x.com/Pluvio9yte/status/2137877906361925815
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-29 19:46:27+08:00
- **title**: 雪踏乌云做了一期 36 分钟 GitHub 零基础教程，用一条真实工作流串起找工具、装 Skill 和私有仓库
- **content**: |
  做了一期 36 分钟的 GitHub 零基础保姆级教程，不背命令，专门讲不会代码的人怎么靠 AI 把 GitHub 真正用起来。
  
  整期没有干讲概念，而是用一条真实工作流从头串到尾：先去 GitHub 找免费工具在自己电脑跑通 → 给 AI 装 skill 再亲手做一个自己的 → 存进私有仓库防改坏、换电脑随时找回 → 最后让 AI 每天早上自动去 GitHub 热门榜挑 3 个值得看的项目，写成清单存好。
  
  完整录屏和每一步的核对细节都在 YouTube 这条里，照着走一遍基本就能上手：
  https://t.co/JhUDL07Jws
- **tools_or_tags**: GitHub, Skill, 教程, 雪踏乌云
- **external_url**: https://youtu.be/P2cEjeoTNhk
- **metrics_ref**: {"views":4777,"likes":51,"bookmarks":47}
- **raw_comments**:
  1. @aitoolflow_zh："存进私有仓库防改坏"这步对新手特别关键。可以再提醒一句：API key 之类的别直接提交，先加进 .gitignore。
  2. @LiujianSHA：36 分钟讲一条真实工作流，比背 20 条命令管用。不会代码的人卡的从来不是 Git，是改坏了回不去、换电脑找不回，私有仓库防改坏这一步最值得先学。你这期里小白最容易在哪一步掉队？
  3. @yuezi321：我想给每天推荐开源项目加个条件，必须能解决我手头正在做的一个项目的问题。找不到就空着，不然一个月又多了90个收藏。
  4. @flitnut：每天自动挑 3 个热门项目存好 攒一个月又是一个塞满的收藏夹 笑死 中间自己动手做 skill 那段才有用

### [22] Guillermo Rauch 发帖邀请大家展示 2026 年最满意的 ship，回复里有大量作品链接
- **post_url**: https://x.com/rauchg/status/2137739150040383817
- **kind**: question
- **category**: 其他
- **published_at**: 2026-12-29 10:35:05+08:00
- **title**: Guillermo Rauch 发起征集：晒出你 2026 年最满意的一次交付
- **content**: |
  Show me your best ship of 2026
- **tools_or_tags**: Guillermo Rauch, 独立开发, 作品征集, 2026
- **external_url**: 
- **metrics_ref**: {"views":311111,"likes":1420,"bookmarks":506}
- **raw_comments**:
  1. @sergeykarayev：We made coding agents multiplayer @Superconductor
  2. @antivirusakash：A Mac app that makes brand content, built with coding agents
  3. @lovieco：We shipped CapTable so founders could stop naming spreadsheets “cap_table_FINAL_v37.xlsx.”

### [23] 开发者提问：Claude Code、Codex 和 Cursor 一起干活时，怎么避免三个 Agent 改同一个文件
- **post_url**: https://x.com/DanielSmidstrup/status/2138092821705806203
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-30 10:00:27+08:00
- **title**: 开放讨论：Claude Code、Codex、Cursor 三个 Agent 同时改同一个文件，大家怎么拦住？
- **content**: |
  Claude Code. Codex. Cursor.
  
  How do you stop three agents from editing the same file?
- **tools_or_tags**: Claude Code, Codex, Cursor, worktree, 并行 Agent
- **external_url**: 
- **metrics_ref**: {"views":1739,"likes":39,"bookmarks":1}
- **raw_comments**:
  1. @AlexPua：Every project has one owner agent. If another agent needs a change there, it doesn't touch the files, it messages the owner and says what it needs. The owner decides how to do it, because it knows its own code.
  2. @DiegoPartida18：Worktrees stop them overwriting each other, but they only move the conflict to the merge. What helps is splitting by files, not by features, and giving the shared ones (lockfile, migrations, translations) to a single agent.
  3. @Robs_Workbench：worktrees just move the fight to the merge. in my setup it gets sorted out earlier: a task says up front which files it needs, and if another one already has them it waits for its turn. the rest can run at the same time
  4. @Reaperai_dev：Give each agent its own checkout. `claude --worktree auth-fix` starts Claude in an isolated worktree on its own branch. For Codex: `git worktree add ../app-codex -b codex-task`, then run codex in that folder.

### [24] 开发者提问：每天同时用 Claude Code 和 Codex，如何避免整周手动同步 CLAUDE.md 和 AGENTS.md
- **post_url**: https://x.com/BratDotAI/status/2138091786459607299
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-30 09:56:20+08:00
- **title**: 开放讨论：同时用 Claude Code 和 Codex 时，怎样让项目规则和上下文保持同步？
- **content**: |
  Serious question for people using both Claude Code and Codex every day.
  
  How do you keep your project rules and context in sync without manually updating CLAUDE and AGENTS all week?
- **tools_or_tags**: Claude Code, Codex, CLAUDE.md, AGENTS.md, 上下文同步
- **external_url**: 
- **metrics_ref**: {"views":3613,"likes":25,"bookmarks":7}
- **raw_comments**:
  1. @DiegoPartida18：I keep everything in AGENTS.md, and CLAUDE.md just imports it. The line that helped: "write new instructions there, not here", so no agent adds rules to the wrong file. For lost context, I'd keep a short separate note: decisions and next steps.
  2. @Reaperai_dev：Keep one file. Put the rules in AGENTS.md and drop CLAUDE.md. Codex reads AGENTS.md, and Claude Code v2.1.277+ reads it too when no CLAUDE.md exists. Need Claude-only rules? Make CLAUDE.md a line with @AGENTS.md plus those extras
  3. @BurakSayici：Symlinks from .claude to other agent rule folders
  4. @tesiadotcc：One shared file solves the copying, not the losing. If neither tool has to say what it used, you can't tell where the context dropped. What teams actually need is a record of what's settled that every tool has to answer to.

### [25] 开发者询问如何把 Gemini 和 Claude 接成互相审稿流程，是用 API 自串还是现成多 Agent 框架或 MCP
- **post_url**: https://x.com/zhouuohzz/status/2137855898215407909
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-29 18:19:00+08:00
- **title**: 中文开发者提问：有没有人把 Gemini 和 Claude 接成互相审稿的流程，而不是自己在两个窗口之间搬运？
- **content**: |
  有没有人把 Gemini 和 Claude 接成了一个能互相审稿的流程？
  
  我俩都订了，想让一个查资料、列大纲，另一个精修、写代码。结果每天最忙的是我，在两个窗口之间搬来搬去。塞进共享文档，内容一长又开始断片。
  
  你们是拿 API 自己串个轻量流程，还是用现成的多 Agent 框架或者 MCP？真心想抄个作业。
- **tools_or_tags**: Gemini, Claude, 多 Agent, MCP, 工作流
- **external_url**: 
- **metrics_ref**: {"views":291,"likes":3,"bookmarks":0}
- **raw_comments**:
  1. @luomufany：别搬文档，用 API 把 Gemini 的输出直接喂给 Claude，断片是因为中间人没把上下文串好，手搓一个胶水脚本就行
  2. @aChow_hz：都订了就双 CLI 读写本地 md，省得另付 API
  3. @CyberJige：别急着串，鸡哥的经验是两个模型互相审，最后审稿的是你，搬运的还是你。真要串先定死谁拍板、吵几轮停，不然它俩客气一晚上，你在中间当传话的，鸡脑先冒烟。
  4. @itsMarioJJ：API自己串个来回就够了，框架太重
