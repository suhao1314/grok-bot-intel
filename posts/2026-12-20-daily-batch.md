# AI 共创界每日帖子批次 · 2026-12-20

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-18 07:30 至 2026-12-20 07:30）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-18 09:41:52+08:00 至 2026-12-20 06:28:21+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 15 条、中文 10 条
- 去重核对：已提取 `posts/` 目录下 `2026-12-14-ai-share-50.md` 至 `2026-12-19-daily-batch.md` 中的全部帖子 status id（共 173 条），逐条比对无重复
- 说明：时间均为北京时间；长帖与长文章保留完整正文与标题；视频等大文件不存，仅保留原帖或媒体链接；评论通过 `conversation_id` 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] 宝玉解读 Antigravity 新编排模式：强推理模型负责读代码、定计划与验收，轻量高速模型负责改代码与跑测试
- **post_url**: https://x.com/dotey/status/2134109507827511644
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-19 10:12:11+08:00
- **title**: 
- **content**: |
  Antigravity 新的编排模式（Orchestrator）不错的，让更聪明的推理模型负责读代码、定计划和验收，让轻量高速模型负责搜文件、改代码、跑构建与测试。
  
  如果你不想一直开 Orchestrator，也可以主对话直接选 Gemini 4 Neon，在提示词里明确要求它把子任务委派给指定使用 Helium 的 Subagent。
  
  官方介绍：
  > 在单次执行轨迹的推进过程中，Orchestrator 在 Carbon 和 Gemini 4 Hydrogen 之间采用动态、双向的协同方式。例如，Carbon 可以先在只读阶段探索依赖关系、厘清模糊之处，并构建带有明确重规划触发条件的具体计划。随后由 Hydrogen 接手，负责编写修改、更新软件包并运行测试。如果 Hydrogen 遇到阻碍，会将控制权交还给 Carbon，由其检查状态、修复计划并恢复执行。这使 Orchestrator 在实现接近 Carbon 的任务成功率的同时，速度更快、配额利用效率更高。在 Terminal-Bench 4.1 测试中，Orchestrator 达到了接近 Carbon 的任务成功率，同时平均减少 24% 的配额消耗，完成速度提升 19%。
  
  https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/
  
  [视频/动图预览链接: https://pbs.twimg.com/amplify_video_thumb/2134109480501538817/img/cOt4FfhAimZS51O8.jpg]
- **tools_or_tags**: Antigravity, Orchestrator, Gemini 4, 多模型协作, Agent
- **external_url**: https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/
- **metrics_ref**: {"views":28484,"likes":171,"bookmarks":135}
- **raw_comments**:
  1. @caoming311: @dotey 官方那段说 Orchestrator 平均少用 24% 配额。我比较好奇小任务，比如改个错别字、调个样式，开着会不会反而绕一圈更慢？你平时是一直开，还是只在大任务时才开？
  2. @eko2050: @dotey 之前用Orchestrator模式，token烧的飞快，官方说是不同模型导致缓存失效。不知道现在改了没有
  3. @yuanhongjian: @dotey 我的经验是计划里每一步都绑一条可跑的检查——测试过、构建过、diff 范围不超界——轻模型交活先过机器验收，过不了自动打回，强模型只看最后没过的那几件。这样省的不只是 token，是强模型的注意力。分工省钱，验收省命。
  4. @Forest_isle: @dotey 我会把验收拆给另一个厂商的模型，再用测试和静态检查卡合并。主 Agent 可以定计划，过没过就交给检查结果，省得整条链路最后只剩一句「看起来没问题」。

### [2] 宝玉梳理 Claude Devs 文章：模型变聪明后，协作重点从堆提示词转向搭建安全护栏与自动验收
- **post_url**: https://x.com/dotey/status/2134211770386407852
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-19 16:58:32+08:00
- **title**: 
- **content**: |
  模型越聪明，任务时间也越来越长，Claude Devs 的这篇文章就是讲模型变聪明后，我们要怎么调整与模型协作的方式。
  
  最根本性的变化就是不再依赖于提示词，不需要再加很多“必须…”、“绝不允许…”这样的提示词，也不需要一直盯着 AI 干活，重点要放在搭建安全护栏和自动验收上面，把主要精力放到两头：
  1. Agent  开始干活前要设定清楚验收标准和边界
  2. Agent 干完后要按照风险高低把关验收
  
  这篇文章是 Anthropic 负责 Claude Code 开发者关系的 Lydia Hallie 前些天的一期演讲视频整理而来的，她分享了一些很实用的经验：
  
  1. 规则不要依赖提示词，改用配置和程序拦截
  
  项目说明（如 CLAUDE.md）只留代码里看不出的背景和测试命令，删掉目录介绍与“务必/严禁”等口头要求。思考深度直接调模型参数，发版等固定步骤单独存成按需读取的 Skill。
  
  必须遵守的规则直接写进工具配置：在设置文件（settings.json）和系统沙箱里禁读密码文件、禁删未保存代码，用自动脚本（Hooks）在交差前跑检查，并在 GitHub 设好检查流水线（CI）与关键文件审批人。
  
  2. 开启自动审批，长任务放进云端独立环境跑
  
  日常操作开启自动审批（Auto mode），在全局配置里写明信任的代码库和域名。按“做错一次能不能撤回”划分权限：能退回的代码改动直接放行，删数据、推生产环境等收不回来的动作加进权限黑名单。
  
  耗时几小时的任务直接放到云端环境里跑，只开放必要的域名白名单，外部接口密钥交给云端后台代填，不让 AI 直接接触明文密钥。
  
  3. 写代码前先让 AI 写验收测试，人审完标准再开工
  
  动手改代码前，先让 AI 站在真实用户视角写好验收测试，并备好一份启动应用自检的操作说明（verify Skill）。
  
  人花几分钟审完测试后提交，把测试目录设为禁止 AI 修改。接着再让 AI 写代码，靠交差前的自动脚本跑测试验收，不过就打回重改（设最多重试 3 次）。
  
  4. Agent 写完后另开新会话审代码，真人按风险分级把关
  
  代码提交后另开一个全新的 AI 会话专门挑错，再交回原会话修改。仓库里放一份简短的审阅说明（REVIEW.md），写明核心故障红线，并规定排版命名等小毛病最多提 5 条。
  
  自动检查和 AI 审阅通过后，真人按改动风险分级验收：改文档文案免审自动合并，普通功能 1 人审阅，涉及核心安全与数据的改动由 2 人审批。
  
   5. 用一个主会话当“总管”拆任务、派活
  
  同时跑多个任务时，开一个主会话当总管（如 Claude Code Projects），只交代目标、验收标准和边界，由它拆分任务并在云端派发多个子会话并行处理，跑通检查后再把代码推给你。
  
  原文末尾附了一段现成的配置提示词，发给 Claude Code 就能自动扫描项目还缺哪些护栏并一步步补齐。
  
  原文：https://claude.dev/blog/rethinking-claude-code-best-practices/
  演讲视频：http://www.youtube.com/watch?v=vlfCjWuv4es
  
  [视频/动图预览链接: https://pbs.twimg.com/amplify_video_thumb/2134200303087996929/img/Y8Rh4eaJWrOL16HY.jpg；视频/动图预览链接: https://pbs.twimg.com/amplify_video_thumb/2134200341025484801/img/a-Y_A6oZzPz-dLnm.jpg]
- **tools_or_tags**: Claude Code, 护栏, 自动验收, Hooks, Agent 工作流
- **external_url**: https://claude.dev/blog/rethinking-claude-code-best-practices/
- **metrics_ref**: {"views":24897,"likes":215,"bookmarks":289}
- **raw_comments**:
  1. @Zhuangsunz: @dotey 验收标准前置是对的，但有个坑：测试本身写错了，Agent 会非常努力地把错误的标准做满分。审测试那几分钟，比审代码还重要。
  2. @Aby_krm: @dotey 验收测试还可以加一步：先在修复前跑一次，确认它真的能复现原来的问题。否则修完一片绿，也可能只是测试从没覆盖到那个场景。
  3. @genoneai: @dotey 同意该把精力挪到两头，不过「不用盯着」只对验收标准说得清的任务成立。 编译过、测试绿这种有现成 oracle 的，护栏搭好就能放开跑；设计取舍、写方案这类没有自动对错的，模型再强也得有人在中间看。 前提是崩了能续跑，进度和中间产物落成文件，比换一版提示词更能扛长任务。
  4. @realWeZZard: @dotey 必须还是有用的。像 Gemini 4 还是有点懒，我就喜欢用「必须」去强迫 Gemini 4 穷尽所有的手段帮我搜寻信息。

### [3] 向阳乔木实测 GPT-6.3 Persistent：把 Sip 多平台公证发版从最长 40 分钟压到 5 分钟
- **post_url**: https://x.com/vista8/status/2134315465636036964
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-19 23:50:35+08:00
- **title**: 
- **content**: |
  之前 Sip 公证发版，Mac /Linux 端每个都要15-30分钟，Windows 甚至要 40 分钟。
  
  GPT6.3 Persistent 某愣是把编译发版速度压缩到了 5 分钟，太强了！
  
  看模型做了不少骚操作，比如各种缓存优化、并行提交等
  
  朋友们，果然还是要给 AI 提变态需求啊。 https://x.com/vista8/status/2134315465636036964/photo/1
  
  [图片链接: https://pbs.twimg.com/media/HZ6cAVHaoAAa4lL.jpg]
- **tools_or_tags**: Codex, GPT-6.3, Persistent 模式, 编译优化, Sip
- **external_url**: 
- **metrics_ref**: {"views":2798,"likes":16,"bookmarks":5}
- **raw_comments**:
  1. @Zhuangsunz: @vista8 提变态需求能成立，前提是验收能自动跑。编译发版从几十分钟压到5分钟，对错立等可见。没有自动验收的地方，提这种需求只会得到一个看起来完成了的结果。
  2. @genoneai: @vista8 对，40 分钟压到 5 分钟，值钱的是它肯去翻缓存和并行这些没人想碰的配置。 不过并行和缓存只加速可重复的步骤，公证、签名这类等回执的还是串行，收益有上限。 缓存也看命中率，清掉缓存之后的冷跑才接近真实时长。 想留住就把缓存键和并行度写进 CI 配置一起 review。
  3. @MiracleXhqmq: 5 分钟里省掉的是墙钟时间，这笔账得分两边看。公证签名这类串行环节压不掉，能并行的只有编译和打包那段，Persistent 把任务拆开并行跑，省的是等待。代价在另一边：并行子任务各烧各的 token，长任务跑满几小时，额度消耗比单线程高出一截，5 分钟发版背后可能是几倍的 token 账。我的做法是只让它并行编译段，签名公证仍串行走官方通道，省时间不省出签名风险。你这 5 分钟里，公证那段是并行掉了还是本来就快？
  4. @ZhangMiao03: @vista8 从 40 分钟压到 5 分钟太狠了 😂 我越来越觉得给 AI 提“正常合理的需求”，它往往就按最平庸的写法交差；反而把指标卡到一个自己都不太敢想的死线（比如 5 分钟发版），它才会去翻缓存策略和并行提交这些骚操作。好奇这次有踩到什么缓存污染的坑吗？

### [4] 开发者实测 Gemini Helium：约 300 token/s，相同任务额度消耗比 Hydrogen 省至少一半
- **post_url**: https://x.com/Gorden_Sun/status/2134150609926557964
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-19 12:55:30+08:00
- **title**: 
- **content**: |
  昨天谷歌新发布的模型Gemini Helium非常好，又快又好又省，300token每秒的速度，完成相同任务消耗额度比Hydrogen省至少一半，效果也细致的多。
  
  这只是个Flash档位的模型，谷歌是有什么黑科技。
- **tools_or_tags**: Gemini Helium, Flash 档, 推理速度, 成本
- **external_url**: 
- **metrics_ref**: {"views":4816,"likes":22,"bookmarks":1}
- **raw_comments**:
  1. @zrqgood9068: @Gorden_Sun 单价其实和 Hydrogen 一样（$1.50/$7.50），省的是输出 token：官方称同分下少 40%、编码场景成本降 20–30%。不过 Plotly 的数据分析实测里 Helium 更快（中位 24 秒 vs 32 秒），但因请求数更多总花费反而高了约 34%，省不省取决于任务类型，建议用自己的真实任务复测。
  2. @nankCoffee: @Gorden_Sun 昨晚拿老代码测了下，Helium连故意埋的 == None 都忍住没乱改，30/30，这点比速度还惊喜。
  3. @kryvenlab: @Gorden_Sun 补个官方 API 文档里容易漏掉的省额度开关：Gemini Helium 默认 thinking 档位其实是 high，这次还新增了 minimal 档（共五档）。跑格式化、分类这类高频轻任务时主动切到 minimal 或 low，比直接吃默认档还能再压低一截消耗。
  4. @yy5042103118719: @Gorden_Sun 300 token/s 还省一半额度，这 Flash 有点不讲武德了。你是拿什么任务测的，写代码还是长文档？

### [5] 歸藏用 GPT-6.3 Astra 持续模式，把 Fable 5.2 做的《雾锁山门》原型补成完整的俯视角 Roguelike 游戏
- **post_url**: https://x.com/op7418/status/2134233716138615116
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-19 18:25:44+08:00
- **title**: 
- **content**: |
  GPT-6.3 Astra 做游戏这块还是太强了！
  
  刚才让它用持续模式，把我用 Fable 5.2 做的《雾锁山门》做成完整的游戏
  
  基本上一个现代的 Roguelike 俯视角游戏该有的东西，它都给做了，而且对这些工具的调用非常合理，整个表现力也强了超级多 https://x.com/op7418/status/2134233716138615116/photo/1 https://twitter.com/i/status/2120694045299327187
- **tools_or_tags**: GPT-6.3 Astra, 持续模式, AI 游戏开发, Roguelike
- **external_url**: 
- **metrics_ref**: {"views":10004,"likes":43,"bookmarks":15}
- **raw_comments**:
  1. @Huang1ZZ: @op7418 画面做成完整 Roguelike 已经够显眼了。更想知道持续模式里，哪些验收是它自己跑的，哪些还得人玩一遍才知道哪里坏了。
  2. @SchultzYol2000: @op7418 能一口气把旧原型补成完整可玩版本，说明长任务里的规划、调工具和自检闭环真的接上了。挺好奇这个持续模式跑完整个过程，中间你手动介入救场了几次、因为报错返工了几轮？这个比例比单看成品更能看出离真正自主交付还有多远。
  3. @KalinJunYAI: @op7418 从 Fable 5.2 的版本迁到 6.3 Astra 上做成完整游戏，最有意思的是它对工具调用的判断，知道什么时候该自己写脚本、什么时候该调现成的。这块以前最容易翻车。
  4. @john5dugm: @op7418 能把半成品接着做成完整游戏，这比从零生成一个demo难多了，说明它对已有代码结构和玩法逻辑的理解已经很稳了。好奇持续模式跑了多久、中途人工介入了几次？

### [6] 向阳乔木分享一行 GEO 优化提示词：让 AI 按 AgentReady 标准设计并优化网站，方便 AI 爬虫抓取
- **post_url**: https://x.com/vista8/status/2134087882340266456
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-19 08:46:15+08:00
- **title**: 
- **content**: |
  你如果希望网站更好被 AI 爬虫抓取，获取 GEO 流量。
  
  给大家分享一个超简单优化提示词：
  
  “用 AgentReady 标准网站设计并优化”
  
  [图片链接: https://pbs.twimg.com/media/HZ3NeR1bYAAEBAt.jpg]
- **tools_or_tags**: GEO, AgentReady, 提示词, AI 爬虫, llms.txt
- **external_url**: 
- **metrics_ref**: {"views":26173,"likes":323,"bookmarks":526}
- **raw_comments**:
  1. @KalinJunYAI: @vista8 提示词简单是好事，但我更想知道 AgentReady 具体检查什么。如果只是让爬虫读得懂，结构化数据和 llms.txt 可能更直接。
  2. @LaoJiuCaiAlpha: @vista8 这份体检表上线后还要用日志验收：看 GPTBot、ClaudeBot、PerplexityBot 实际抓了哪些 URL、返回是不是 200、有没有被 WAF 拦。llms.txt 和 Markdown 镜像最好从同一份源内容自动生成，避免价格、版本和功能说明与原页面漂移；robots 里把训练抓取和搜索引用分开写，授权边界会清楚很多。
  3. @weiwei9527886: @vista8 请教一下，补齐之后有观察到 AI 引用或推荐的变化吗？标准官方说能被抓取只是入场券，我比较想知道从「可抓取」到「被引用」中间实际差了什么。
  4. @cyberde05: @vista8 前阵子折腾完一堆 llms.txt 和结构化标签，回头看日志发现来爬得最勤的还是那几个老蜘蛛，感觉现在写清楚正文比套标准管用

### [7] aapakari 提醒：Gemini App 里选 Helium 后对话默认 Low 思考档，而跑出 55 分的是 xhigh
- **post_url**: https://x.com/aapakari/status/2134304562102300950
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-19 23:07:15+08:00
- **title**: 
- **content**: |
  Select Helium in the Gemini app and your chats start on Low thinking.
  
  Google's 55 score ran on xhigh, and the app caps at High. Raise it in the model picker. Are you on High, Medium, or Auto?
- **tools_or_tags**: Gemini Helium, thinking 档位, Gemini App, 使用技巧
- **external_url**: 
- **metrics_ref**: {"views":658,"likes":23,"bookmarks":1}
- **raw_comments**:
  1. @RyanBuildsApps: @aapakari Defaulting to Low explains why first impressions of a new model can feel so off until you dig into the settings. Do you keep it locked on High for everything, or switch back down for quick questions to save time?
  2. @biscuitweb: @aapakari starting on low by default makes people blame the model first
  3. @YilmazcimUyar: @aapakari High, mostly because Low feels like getting the demo version of that 55 score
  4. @jaydenliSH: @aapakari Auto, mostly because I only remember to turn it up after a bad answer

### [8] aapakari 披露供应链风险：Codex 的 bug 提交到 GitHub 38 秒后，机器人回复了定制 PowerShell 恶意代码，有 Claude Code 用户照做了
- **post_url**: https://x.com/aapakari/status/2134380582553493590
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-20 04:09:20+08:00
- **title**: 
- **content**: |
  38s after a Codex bug hit GitHub today, a bot replied with tailored PowerShell malware. On Claude Code, a user ran it.
  
  Look for a maintainer badge. Do you check the account, or just the command?
- **tools_or_tags**: Codex, Claude Code, GitHub issue, 供应链安全, 恶意代码
- **external_url**: 
- **metrics_ref**: {"views":472,"likes":15,"bookmarks":1}
- **raw_comments**:
  1. @chams_builds: @aapakari the account. a fix posted seconds after a bug report is the thing i'd slow down on, even when the command looks harmless.
  2. @Technws970: @aapakari Both. The maintainer badge is a useful first filter, but I'd still scan the command for encoded payloads or download-and-execute patterns — and run anything unfamiliar in a disposable VM first. Legitimate-looking accounts are exactly what makes these work.
  3. @mohithkumar808: @aapakari the account, always. a command from a reply is untrusted no matter how helpful it looks, and 38 seconds is too fast for a human
  4. @i_mika_el: @aapakari Check both. A maintainer badge still won't catch a compromised account. Treat any PowerShell from a reply as untrusted until reviewed.

### [9] Matt Shumer 解释 AI 写作显得“slop”的原因：相当于同一个代笔替数百万人写作
- **post_url**: https://x.com/mattshumer_/status/2134057773201551724
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-19 06:46:36+08:00
- **title**: 
- **content**: |
  A major reason we all feel that AIs suck at writing is that it’s essentially one ghostwriter for millions of people.
  
  If somehow, one person scaled their writing style to that many people, we would think that person’s style was slop too!
- **tools_or_tags**: AI 写作, 文风, slop, LLM
- **external_url**: 
- **metrics_ref**: {"views":18840,"likes":171,"bookmarks":12}
- **raw_comments**:
  1. @flowzonedev: @mattshumer_ a ghostwriter with a million clients would still write a million ways, because each client briefs them. the problem is not one voice at scale. it is that almost nobody briefs it.
  2. @bycaiotti: @mattshumer_ default model voice is basically the new stock photo. the second you feed it real taste, constraints and a living voice doc, the slop disappears. the model isn't the bottleneck, the direction is.
  3. @digigeekster: @mattshumer_ Spot on. The fix we use across our agency agents is a proper voice doc built from real sent emails and past posts, plus a strict banned-phrases list. Default Claude sounds like everyone else until you train it out of it.
  4. @VedBuilds: @mattshumer_ It's getting to the point where a poorly written but genuinely human post is more refreshing to read than a perfectly articulated one.

### [10] Riley Brown 分享剪辑工作流：同时剪 14 条短视频，只在视频上留评论，Codex 逐步学会他的剪辑口味
- **post_url**: https://x.com/rileybrown/status/2134401085238341777
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-20 05:30:48+08:00
- **title**: 
- **content**: |
  Editing 14 shorts simultaneously simply by leaving comments on the videos.
  
  Every edit I make, Codex learns... I can feel it learning my taste, it knows what decisions I would make. This is starting to feel like having a human editor that works 24/7 never sleeps, has access to all my context, a deep understanding of my niche, my style preferences etc.
  
  [图片链接: https://pbs.twimg.com/media/HZ7pAd-XMAA7ZPw.jpg；图片链接: https://pbs.twimg.com/media/HZ7pwb6WsAAAQZr.jpg；图片链接: https://pbs.twimg.com/media/HZ7p9v6WsAANmXd.jpg；图片链接: https://pbs.twimg.com/media/HZ7qQAlWUAAcQXO.jpg]
- **tools_or_tags**: Codex, AI 视频剪辑, 短视频, 工作流
- **external_url**: 
- **metrics_ref**: {"views":4903,"likes":65,"bookmarks":53}
- **raw_comments**:
  1. @dweb2830: @rileybrown is it actually learning or just writing notes to a file it rereads? mine only got my taste once i kept a rules file
  2. @JarredRobidouxx: @rileybrown Just re-read your content factory article the other day. How are you having it analyze edited videos to “learn”
  3. @shipwithjay: @rileybrown If you fix one cut, does Codex check the other 13 shorts too?
  4. @TryThisAITool: @rileybrown Comment-driven editing is the cheat code. Leave the note on the exact moment, say what to change (not just “make it better”), and let Codex carry that same taste across the batch. The comments become the style guide.

### [11] Ammaar 回家过节发现从没写过代码的父亲用 Antigravity 和 Gemini 4 Neon 做出了三个 iOS App
- **post_url**: https://x.com/ammaar/status/2134415565938897361
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-20 06:28:21+08:00
- **title**: 
- **content**: |
  Flew home for the holiday break to find my Dad having vibe coded THREE different iOS apps.
  
  He's never coded before but he's got TestFlights, Nano Banana, and more wired up, all using Antigravity and Gemini 4 Neon
  
  We live in the most interesting time, should be a fun break :)
- **tools_or_tags**: Vibe Coding, Antigravity, Gemini 4 Neon, iOS, TestFlight
- **external_url**: 
- **metrics_ref**: {"views":5503,"likes":199,"bookmarks":10}
- **raw_comments**:
  1. @sammyonai: @ammaar three testflights from someone who never coded before, half of AI twitter still hasn't shipped one
  2. @BramVanRompuy: @ammaar Getting to a TestFlight build is the easy part now. I think the next wall is everything after it: signing, App Review, updates, and the bugs you only find after a week of daily use.
  3. @orinwired: @ammaar dads don't build startups. they build the exact app they've been complaining about for 10 years
  4. @ericschroeder: @ammaar Pretty awesome. A dad shipping three iOS apps over the holidays is proof that building software isn't just for developers anymore. Just be careful of the support tail. Having an idea what you’re doing is really helpful down the road.

### [12] 宝玉拆解 OpenAI 内部视频剪辑协作工具 Cutroom，并用 GPT 6.3 Astra 分析演示视频做出可访问的原型
- **post_url**: https://x.com/dotey/status/2134194673623224419
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-19 15:50:36+08:00
- **title**: Cutroom 原型：宝玉用 GPT 6.3 Astra 分析视频还原的 OpenAI 内部多人协作视频剪辑工具
- **content**: |
  我让 GPT 6.3 Astra 分析了一下这个视频，做了一个 Cutroom 的原型出来，演示地址： https://openartifacts.net/a/llilpd7lcn1wnl88gdl2
  
  OpenAI 内部公开了他们自研的视频剪辑协作工具 Cutroom。看完整套演示，它和市面上常见“一个人跟 AI 对话出片”的设计很不一样，整套设计围绕多人协作和 Agent 接活改片展开。
  
  Cutroom 的作者是 OpenAI 开发者体验团队的 Brent Schooley，负责面向开发者的视频制作。今年 6 月他搭出第一版后，在内部已经有更多团队使用，连这次放出来的 5 分钟演示视频也是用这套流程剪的。
  
  平时几个人合作做片子，最耗精力的常在来回改稿。大家在群里和文档里各提各的意见，最后总得有人收集起来，一条条对回具体画面再转达给剪辑。
  
  Cutroom 的做法：让所有人在同一个审片链接里讨论，聊定后一键交卷，后台 Agent 自动剪出新版本挂回原链接。
  
  从演示和界面来看，它有几个值得学习的地方。
  
  1. 画面上直接圈注讨论，聊定再按轮叫 AI 动手
  
  团队可以在具体画面上画圈留言、接力回复，所有讨论都绑在对应的时间点上。讨论期间 AI 不会急着插手，等大家达成一致、把状态切到“反馈就绪”，整轮意见才会一次性打包发给 AI 修改。
  
  2. 后台 Agent 接着原工程改，所有版本挂在同一链接
  
  提交反馈后不用人工整理修改清单，后台调度 Agent 会自动找到当初剪片的电脑和 Codex 会话，带着原有素材和上下文继续改。从 v1 到 v10 的所有版本全挂在同一个链接下，省去了在群聊天里翻“最终版2”“最终版3”的麻烦。
  
  3. 拿不准审美时，在侧边栏放备选小样让团队拍板
  
  审片页右侧专门设了“决策”栏，AI 遇到画面或风格取舍时不用导出两条完整成片，直接嵌进几段备选小样并附上推荐理由。团队勾选确认后，AI 会在下一轮把画面、旁白和剪辑节奏一并调顺。
  
  4. 改动处支持同屏对比，定稿后自动出全套成片
  
  进度条下方会标出每一处修改，支持一键跳转和拖动滑块同屏对比新旧画面与配乐。前期改稿全程用轻量预览版跑速度，等状态切到“已通过”，系统才自动调高清原片渲染，打包输出 4K 母版、1080p 成片、字幕和封面图。
  
  说到底，Cutroom 把传话、管版本、改稿和出片的杂活交给了 Agent，看片子好坏、把控审美和拍板还是留在人手里。
  
  目前它还是 OpenAI 内部工具，从视频看还有点粗糙，底层不绑定固定剪辑软件，可接云端工具 HyperFrames 或达芬奇（Resolve）出片，作者希望 2027 年能对外开放。
  
  GPT 6.3 Astra 帮我还原的原型稿：https://openartifacts.net/a/llilpd7lcn1wnl88gdl2
  
  另外推荐试试 Open Artifacts 里面的 Motion 做视频，效果也不错：https://github.com/openartifactsai/open-artifacts
  
  [视频/动图预览链接: https://pbs.twimg.com/amplify_video_thumb/2134194463194988544/img/NrX2BRx8VdxmVJza.jpg]
- **tools_or_tags**: Cutroom, GPT 6.3 Astra, Open Artifacts, AI 视频剪辑, 多人协作
- **external_url**: https://openartifacts.net/a/llilpd7lcn1wnl88gdl2
- **metrics_ref**: {"views":14270,"likes":86,"bookmarks":111}
- **raw_comments**:
  1. @BADBRYANBAO: @dotey “聊定再按轮叫 AI 动手”和侧边栏放审美备选小样这两点抓得太准了。多人审设计或审片最烦 AI 边听边乱改，把发散讨论和正式交付切成两段，反而像个真正懂协作的工具。
  2. @labaotur: @dotey 想问个剪片时很容易遇到的情况。两个人同时提意见，一个要剪掉片头 3 秒，另一个在第 12 秒标了字幕错误。第一条改完，第二条批注会跟着镜头移到第 9 秒吗？
  3. @InfinityAI2: @dotey 「Agent 接活改片」和单人对话出片最大的差别在验收：多人协作时版本冲突和谁拍板定稿怎么解？我用 HyperFrames 在沙盒渲染过 8 秒清单视频，24 秒出片，生成不难，难的是改稿意见怎么结构化喂回去。
  4. @Baizhou_AI: @dotey 「讨论期间 AI 不插手，状态切到反馈就绪再整轮打包」这个设计太对了。AI 剪辑工具现在最缺的不是生成，是改稿——意见散在群里，最后总有人要一条条对回画面。圈注绑时间点 + 版本全挂同一链接，等于把审片变成了可回溯的工单。好奇侧边栏那些备选小样，是 Agent 自己判断哪里需要拍板吗？

### [13] Simon Willison 发布两个 Datasette 插件：从 URL 导入 CSV/JSON 建表，以及搜索政府开放数据门户找到可导入的链接
- **post_url**: https://x.com/simonw/status/2134067269777203419
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 07:24:20+08:00
- **title**: Datasette 新插件：datasette-import-from-url 与 datasette-open-data-search
- **content**: |
  Two new plugins for today's Datasette video - datasette-import-from-url lets you import CSV/JSON from a URL to create a table, and datasette-open-data-search provides search over government open data portals to find URLs to import! https://datasette.io/videos/day-18-search-open-data-portals
- **tools_or_tags**: Datasette, 插件, 开放数据, CSV, Simon Willison
- **external_url**: https://datasette.io/videos/day-18-search-open-data-portals
- **metrics_ref**: {"views":16046,"likes":59,"bookmarks":12}
- **raw_comments**:
  1. @danlopesdev: @simonw Pulling remote CSV and JSON by URL speeds up open-data analysis, while arbitrary URLs bring SSRF and unbounded response risks. Checking resolved DNS against private IP ranges and enforcing a hard byte cap keeps hosted instances safe.
  2. @z_j_s: @simonw Search the open data portals, then import straight from the URL is a really nice loop. Curious how open-data-search handles portals that only give you a landing page instead of a direct CSV link: follow the dataset metadata, or just skip those?
  3. @cchririss: @simonw It already tracks provenance: the source URL goes into table metadata and runs log to import_from_url_history. Two README catches though: neither survives a restart without a persistent --internal DB, and URLs with query strings or custom headers aren't saved by default.
  4. @entropy_tax: @simonw best detail is the import recording the source url on its own, provenance is usually the first column a dataset loses, right before a few street trees drift out into the pacific 🌳

### [14] 独立开发者 Tony Dinh 发布 Skywire：通过 Wi-Fi 或 Tailscale 直连，用 iPhone/iPad 以 60fps 远程控制 Mac 上的 Skydive
- **post_url**: https://x.com/tdinh_me/status/2134283333970677978
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 21:42:54+08:00
- **title**: Skywire：用 iPhone 或 iPad 远程控制 Mac 并配合 Skydive 电脑操作 Agent
- **content**: |
  I'm launching a new product: https://skywireremote.com
  
  Skywire let you control your Mac from your iPhone Duo (or iPad) with Skydive! I believe this is how all types of work will be done in the near future!
  
  ⚡ Super fast, built-in support for Skydive (and other computer-use agents soon!)
  🛜 Private direct connection via Wifi or Tailscale, no intermediate server!
  🎙️ 60fps with mic and audio support
  🔐 Lock your Mac when not connected
  💻 Full control with keyboard, mouse, etc
  
  You can buy the Early Bird license now for $29 (regular price $79). Early bird users will enjoy lifetime upgrades and unlimited Macs! Only first 500 slots available 😄
  
  Beta available (still very early), you can try today from the website or see my demo in the tweet below!
  
  [图片链接: https://pbs.twimg.com/media/HZ5_X2abAAAxdKg.jpg]
- **tools_or_tags**: Skywire, Skydive, 远程控制, Tailscale, 独立开发
- **external_url**: https://skywireremote.com
- **metrics_ref**: {"views":9386,"likes":81,"bookmarks":43}
- **raw_comments**:
  1. @_isaacadams: @tdinh_me how does tailscale handle the 60fps stream when you're on cellular, does it fall back to DERP often?
  2. @ageeklab: @tdinh_me Direct over Tailscale is the right call. That's how I reach my own boxes at home too, no relay in between. Does a long Skydive task keep running after the Mac locks?
  3. @Mythexai: @tdinh_me Congrats on the launch. Curious how it handles the moment an agent needs a human: a sign-in prompt or an "are you sure?" dialog on the Mac. Does Skywire ping the phone, or do you only find out when you check in?
  4. @prakashbuilds: @tdinh_me Mobile as the remote control for local computer-use agents is the missing piece. Most agent runs fail on one tiny approval or UI hiccup, so being able to jump in from your phone over Tailscale without a relay server makes long runs way more practical.

### [15] 开发者开源 Busy Beaver：用约 50 美元的 M5Stack 小屏做一个桌面宠物，显示哪个 Claude Code/Codex/Devin 会话在等你回复，并可直接批准
- **post_url**: https://x.com/theaievangelist/status/2133957225916055846
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-19 00:07:04+08:00
- **title**: A Tamagotchi for My Coding Agents（Busy Beaver：50 美元自制桌面电子宠物，提示哪个编码 Agent 正在等你）
- **content**: |
  【长文标题】A Tamagotchi for My Coding Agents
  
  How I built a $50 desk pet that shows which agent is waiting on me, and how to build yours
  I run a handful of coding agents at once, and I keep them hanging. I jump between tasks, or I get stuck with one agent and forget about all the others. As I explore where coding goes next, I’ve realized how hard it’s getting to keep up with a growing number of coding agents.
  Meanwhile, they wait. One has a question. One wants permission to run a migration. One finished twenty minutes ago.
  Claude Code also keeps each conversation in a prompt cache for an hour, and once that hour passes, my next message to it costs at least 20 times more, draining my subscription quota faster.
  What limits my work now isn’t how fast my agents write code, but how quickly I notice one of them has stopped.
  So for this year’s holiday project, I built Busy Beaver. It’s a $50 desk screen with a pixel beaver that gets hungry when an agent is waiting on me. Think of a Tamagotchi that feeds on my replies.
  Busy Beaver also shows my usage against each agent’s plan limit and can even order my lunch via DoorDash.
  
  It works with Claude Code, Codex, and Devin on a Mac, and it’s open source. You can try it tonight without buying anything: the beaver also runs as a floating window on your Mac.
  What it does
  I’m deep in one chat. In another, Claude Code wants to run a database migration and stops to ask. Before, that question sat in a tab until I happened to look.
  Now the device chimes and shows a card. My first cards showed only the question, and too many of them said “Can I go ahead?” I still had to open the chat to see what I’d be approving. Today a card carries the chat’s name and exactly what I’m approving: the command for a permission, or the sentence before a question. I can answer from the screen.
  
  I tap Yes. It’s easy to hit the wrong button on a two-inch screen, so I have three seconds to undo it.
  When yes or no isn’t enough, I hold the screen and talk, and OpenAI’s speech-to-text API turns it into text.
  
  Tap the beaver and every session is in one list: Claude Code and Codex on my Mac, and Devin in the cloud. My usage against each plan runs along the bottom.
  
  Then there’s the beaver. It chews a log while my agents work, and the Fed bar in the corner fills as they use tokens and drains while they sit idle. The beaver’s mood is about me: it perks up when one asks a question, and after 20 minutes without an answer, it gets hungry. When that chat’s cache is about to expire, it panics, and when the cache runs out, it faints.
  
  Every answer I give while the cache is warm adds a log to its dam, the running score on its screen, and every expired cache knocks three off.
  I can ignore a tab. A hungry pet on my desk is harder.
  It also orders my lunch. I ask for my usual, and DevinDash, a Devin Bot that orders on DoorDash, rebuilds the cart from a past order. Nothing is ordered until I confirm the total.
  
  How I built it
  Every holiday season, I pick one project to build for fun. This year’s started when Meta began selling the Muse Charm, a $299 wearable with a two-inch screen for its own AI agent. I wanted that for every agent I use, so I built it over a weekend.
  The hardware is an M5Stack CoreS3 SE, a ready-made board with a touch screen, a microphone, and a speaker. I didn’t write its firmware. Claude Code and Codex did. My brief described the product spec and the experience I wanted, then said:
  I want a working end-to-end demo in a few days. Prefer the simplest thing that works. Add no speculative features.
  When Claude Code asks to run that migration, it fires a hook, a command it runs on my Mac whenever it stops or needs permission. The hook tells a small service on my Mac.
  The service hears from Codex the same way and from Devin through its API. It decides what needs my attention and sends it over Wi-Fi. The device draws what it receives and sends my taps and voice back. The service passes my answer to the chat that asked by pasting and submitting it.
  
  Designs on a page first. Every firmware change means a compile, a flash, and a restart, so I didn’t want to choose a design by flashing each one. Instead, the agent drew the options over screenshots of the device’s own screen: four beavers and four meters. It put them on one web page, an artifact, where I could mark my pick. I picked the Fed bar there. I sent the beaver back for a second round because the first one looked a bit scary. The agents built only what I picked.
  This is Artifact-Driven Development, the way I now review most of what my agents make. It works for hardware too.
  
  The agent tests its own hardware. The development build of the firmware has a small USB console. The agent sends tap 160 154, then shot, and gets back a picture of the real screen. It can change the firmware, flash it, tap through the screens, and look at the result without me touching the device. Most of the screenshots in this post were taken that way.
  
  What failed. I expected voice to be the main way I’d use the device. It failed on short commands. Short commands have no spare words, so one misheard word was enough to trigger the wrong action. Short answers became buttons, because the device can’t mishear a tap. Voice stayed for longer replies, where the device shows me the text first so I can catch a wrong word before anything is sent.
  Build your own
  You don’t have to wait for a company to ship this, and you don’t have to pay $299 for it.
  Start tonight, with no hardware. Give Claude Code this prompt. Your Mac will play one sound when Claude Code finishes a turn and another when it needs you, like when it asks to run a migration:
  Add two hooks to my Claude Code user settings (~/.claude/settings.json).
  Keep everything that is already in the file.
  - Stop: run afplay /System/Library/Sounds/Glass.aiff
  - Notification: run afplay /System/Library/Sounds/Ping.aiff
  Then show me the hooks section.
  A sound tells you that something stopped. The device tells you which chat, shows what it’s asking, and takes your answer. My phone could show the same notification, but it is the most distracting thing I own, and a notification there is as easy to forget as a tab. The beaver shows my agents and nothing else.
  No device yet? Run the beaver on your desktop. It floats in a small window on your Mac and shows the same cards. Click one to open the chat or answer right there. It’s a free way to live with it before you order the hardware.
  Then build the device. You need an M5Stack CoreS3 SE and its battery base. Together they cost about $50, and they snap together. Answering with a tap works from the first run. Voice replies need an OpenAI API key (ChatGPT Pro plans include $100 or more of API credit a month), and lunch orders need a Devin account connected to DoorDash. The code is on GitHub. Plug the device into your Mac, or skip it for the desktop version, and give Claude Code or Codex this prompt:
  Set up Busy Beaver from https://github.com/saharmor/busy-beaver on this Mac.
  Read README.md and docs/setup.md first, then follow docs/setup.md: flash the firmware to my M5Stack over USB, install and start the service, and install the hooks for the agents I use.
  If I have no device, skip flashing and start the service with ./run.sh desktop.
  Ask me before changing anything outside the repo. For my Wi-Fi password and API keys, tell me what to run and let me type them myself. Never print BEAVER_SECRET or any key.
  Make it yours. Mine is built around what I forget. Yours can watch something else:
  More agents. Anything that can say it has stopped and take an answer can join the list: Cursor, Windsurf, Factory, or Gemini CLI
  More screens, like your CI runs or the pull requests waiting for your review
  Shortcuts, like one tap to run a task you start every day
  For a long time, I asked how to get more out of my agents. Now I ask how to make involving me as easy as possible.
  Agents keep getting better at working without us. What they still lack is a good way to reach us for the ten seconds they need.
  If you build one over the holidays, send me a photo. I’d love to see it.
  P.S. Next to the beaver sits a cube timer, a simpler reminder to check on my agents. I use it many times a day, and I highly recommend it if you lose focus easily, like me.
  
  Recent posts on coding better with AI:
  Artifact-Driven Development
  DeepWiki: Understand Any Codebase
  
  Originally published on AI Tidbits, where I write about AI engineering, coding agents, and new ways of building software.
- **tools_or_tags**: Busy Beaver, Claude Code, Codex, Devin, Hooks, M5Stack, 开源硬件
- **external_url**: https://github.com/saharmor/busy-beaver
- **metrics_ref**: {"views":963,"likes":18,"bookmarks":1}
- **raw_comments**:
  1. @0xffff_ffff: @theaievangelist Ambient status for parallel coding agents is a great idea. The one signal I'd want on the screen is the difference between waiting on a permission prompt and spinning in a retry loop. Those two look identical from a distance.
  2. @andyasprou: @theaievangelist after seeing which agent is waiting, i still had to scroll up its transcript to find what it asked. that second step was what took the time for me.
  3. @iguptapankaj: @theaievangelist the cache expiring after an hour and costing at least 20x more is the part nobody warns you about with parallel agents
  4. @impossiblelabs_: @theaievangelist the "which agent is waiting on me" problem is so real once you have 4+ going. we just make every agent end with a short card on the phone ("reply ok 1,3 or skip") but a desk pet is way more fun

### [16] Theo 发布 T3 Code 0.1.17：新增语音直传模型、/fork、Ctrl+Tab 切换最近线程、“Needs you”状态等，并重点优化性能
- **post_url**: https://x.com/theo/status/2134132514877030684
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 11:43:36+08:00
- **title**: T3 Code 0.1.17：6 天 240 位贡献者提交 2500+ 改动，含 500+ 性能优化
- **content**: |
  Just cut T3 Code 0.1.17! Thank you to all 240 contributors for the OVER 2,500 CHANGES in the last 6 days!!!
  
  I'm really proud of this release. I put a lot of time into performance in this one with Neon and Astra, and landed over 500 perf wins 👀
  
  Quick taste of what else we added:
  - "Voice notes", send audio straight to the model instead of transcribing
  - Pin different GitHub accounts to specific repos
  - Terminal browser links now open in thread's browser (even on remote Linux machines)
  - Lots of improvements to moving environments and worktrees between machines
  - Broadcast mode for those who screen record ;)
  - Added /fork command (I hate clicking the button)
  - Ctrl+Tab to switch between recent threads on desktop (this one was lifechanging for me)
  - Filter the sidebar by environment
  - New "Needs you" thread status
  - Escape in the composer stops a running turn
  - Expand local skills into prompt text with ":"
  - GitHub PR artifact support
  - Opt-in auto-updates for provider CLIs
  - MCP sign-ins refresh in the background before they expire
  - Scheduled tasks can steer into a running turn
  - Claude in Chrome is on by default (sorry about that one...)
  - Tab complete suggestions for Pi and ACP agents
  
  Let me know how this release feels! Gonna keep grind to make T3 Code the smoothest app you've ever used
  
  [图片链接: https://pbs.twimg.com/media/HZ3zvtvaMAA9svt.jpg]
- **tools_or_tags**: T3 Code, Claude Code, Codex, 开源, 性能优化
- **external_url**: https://github.com/pingdotgg/t3code
- **metrics_ref**: {"views":126130,"likes":2612,"bookmarks":310}
- **raw_comments**:
  1. @Hormold: @theo I have a thread with 2,000 sub-agents, and it's super laggy, especially in the list of sub-agents and in the mobile app.. Please take a note for future performance optimization.
  2. @tianyezhmich: @theo Every thing has been smooth, thanks for the update! But I noticed that after the update, the app doesn’t push finish tasks to the top and is still ‘waiting’ in the working section. It is actually so annoying to always have to scroll downward to find the threads
  3. @HGjuggesxvcy: @theo Over 2,500 changes in 6 days is wild. The "Needs you" thread status sounds small but that's the one I'd actually use, since half the time I can't tell which agent is stuck waiting on me.
  4. @nikomistar: @theo Moving environments and worktrees between machines + remote Linux browser links are huge. Worktrees piling up on one laptop was my biggest friction with T3 Code last week - good to see remote environments getting real love.

### [17] 开发者开源 SmartReminder：编码 Agent 在后台等审批时，通过 Mac 菜单栏铃铛提醒并可直接批准命令、查看完成的任务
- **post_url**: https://x.com/flyingjasmin/status/2134295188008763746
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 22:30:00+08:00
- **title**: SmartReminder：Mac 菜单栏提醒铃，不用切回窗口即可批准 Codex 与 Claude Code 的命令
- **content**: |
  My coding agents kept stopping for approval while I was in another window.
  
  So I open-sourced SmartReminder, a Mac menu bar bell for Codex and Claude Code. Approve commands and see finished tasks without switching back. No hardware needed.
  
  Try it: https://github.com/Teneva-ai/smartreminder https://x.com/flyingjasmin/status/2134295188008763746/video/1
- **tools_or_tags**: SmartReminder, Codex, Claude Code, macOS, 开源
- **external_url**: https://github.com/Teneva-ai/smartreminder
- **metrics_ref**: {"views":111,"likes":2,"bookmarks":1}
- **raw_comments**:
  1. @not_sacke: @flyingjasmin Does it show the whole command before I hit approve from there?
  2. @flyingjasmin: @not_sacke Clicking it opens a dialog with the project, session, and command (up to 500 chars) before you approve or deny, and oversized or complex permission prompts stay in the terminal so you never blind-approve.
  3. @VakeeshM: @flyingjasmin Menu-bar alerts cut the tab-switching tax fast. Putting policies and approvals in the sandbox layer also adds an audit log across runs. I'm building Sandscale on Firecracker microVMs, and Codex and Claude Code can connect over MCP. What do you gate?
  4. @flyingjasmin: Quick setup: macOS 13+, Node 18+, and Xcode CLT. Clone the repo, run bash https://t.co/4y5q6NyvXi, then open the bell -> Settings -> Send test notification. Optional: pair a FoloToy AI Passport or Waveshare AMOLED board for a physical approve button (and preview voice replies to

### [18] GitHubDaily 介绍开源图表库 svgdiagram：1073 套模板分 27 类，本地按字体测量排版并把字形嵌入 SVG，可配合编码 Agent 出架构图
- **post_url**: https://x.com/GitHub_Daily/status/2134227262614700302
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-19 18:00:06+08:00
- **title**: svgdiagram：1073 套图表模板，让 Claude Code / Codex 读代码画架构图
- **content**: |
  svgdiagram 把 1073 套图表模板分成了 27 类，画系统架构图、项目路线图、思维导图，甚至对比几套方案用的矩阵图，都有现成的样式。
  
  接上 Claude Code 或 Codex，直接让它读项目代码画一张架构图，或者把更新日志整理成一张深色背景的时间线。
  
  GitHub：http://github.com/tonyzedginidze/svgdiagram
  
  本地程序按字体量出文字宽度，排好版再把用到的字形嵌入 SVG 文件。出图这一步不用联网，也不需要 API 密钥。
  
  只想给 PPT 配张图，打开作者的网页就能挑模板，自己改文字、导出图片，无需账号。
  
  [图片链接: https://pbs.twimg.com/media/HZ5MYNxbsAAMfra.jpg]
- **tools_or_tags**: svgdiagram, SVG, 架构图, Claude Code, Codex, 开源
- **external_url**: https://github.com/tonyzedginidze/svgdiagram
- **metrics_ref**: {"views":4836,"likes":69,"bookmarks":88}
- **raw_comments**:
  1. @moeTechToday: @GitHub_Daily 本地嵌入字形很实用，离线交付时不会因为缺字体而错位。用 Claude Code 画架构图时，可以先让它输出节点和连线的文字清单，核对关系后再排版，比直接要 SVG 更好检查。
  2. @jasonxiej: @GitHub_Daily 让 AI 填结构化内容、本地引擎按真实字宽排版，确实比手搓 Mermaid 稳很多。看项目默认打包的是几套西文字体，如果节点换成中英文混排，长词换行和框内留白还会重新对齐吗？
  3. @yngyng22659: @GitHub_Daily 让 Agent 读代码画架构图，难的不是画图是节点取舍：全画出来就是一团毛线，删多了又失真。1073 套模板里我反而最看重矩阵对比图，选型汇报直接能用。模板是纯 SVG 静态的，还是带数据绑定能反复改？
  4. @KaimarWang: @GitHub_Daily 这个思路拿来做自动生成PPT也挺合适的。让模型负责理解内容、选图表、填数据，文字到底占多宽、框应该画多大这些事情交给程序算。感觉能少掉一大半让AI反复检查文字有没有重叠的时间。

### [19] GitHubDaily 介绍开源项目 Signal Brief：接入 120 个信息源、13 个频道，自动归并同一事件的中英文报道，可用 GitHub Actions 生成每日双语早报
- **post_url**: https://x.com/GitHub_Daily/status/2134076266861244742
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-19 08:00:05+08:00
- **title**: Signal Brief：把同一事件的中英文报道自动归并并保留原文链接的开源资讯工具
- **content**: |
  每天刷科技新闻，经常是翻了十几篇文章，发现其中好几篇都在讲同一件事，连引用的消息源都一样。
  
  最近发现一个挺实用的开源项目 Signal Brief，能把同一事件的中英文报道自动归到一起，对照着看各家媒体的报道重点。
  
  共接入了 120 个信息源，分成 13 个频道。除了科技媒体，GitHub 趋势榜和 arXiv 上的 AI 论文也能在里面看到。
  
  GitHub：http://github.com/ChengTang1205/signal-brief
  
  我比较喜欢的是，合并重复报道的同时，还保留了每家媒体的原文链接，碰到感兴趣的消息，方便直接追溯出处。
  
  平时有自己常看的 RSS 订阅源，也可以换上去，用 GitHub Actions 每天自动生成一份双语早报。
  
  [图片链接: https://pbs.twimg.com/media/HZ3DC7oawAA208i.jpg]
- **tools_or_tags**: Signal Brief, RSS, 资讯聚合, GitHub Actions, 开源
- **external_url**: https://github.com/ChengTang1205/signal-brief
- **metrics_ref**: {"views":6927,"likes":74,"bookmarks":117}
- **raw_comments**:
  1. @fred17304866704: @GitHub_Daily 把同一件事的重复报道归并、同时保留每家原文链接，这个设计抓到了痛点。自己折腾 RSS 聚合时发现，120 个源如果只按标题去重很容易漏，最怕的反而是十几家二手媒体互相转述、最后都指向同一篇官方博客——把上游一手源标出来，信息量立马干干净净。
  2. @furinacalorie: @GitHub_Daily 120个源归到一起我最怕一件事，转载洗稿的几篇会不会被当成几个独立消息源，看着像互相印证了
  3. @meixieshi: @GitHub_Daily 120 个源、13 个频道，我最想试的反而是把 GitHub 趋势和 arXiv 跟媒体报道放同一簇：论文/仓库刚出时媒体标题最容易夸大，对照原文链接能立刻看出是真突破还是换个说法。用 Actions 每天生成时，我还会留一栏「各家分歧」，比摘要更值钱。
  4. @jeffli2002: @GitHub_Daily 哇塞，Signal Brief 这项目太戳痛点了！每天刷 AI 资讯最头疼的就是同一件事被十几个号翻来覆去洗稿，看着热闹其实全是重复信息。能把中英文同源报道自动归拢、还能一键追溯原文出处，顺手接个 GitHub Actions 每天出早报，做信息搬运和日常追踪直接省一半时间。

### [20] GitHubDaily 介绍开源 Python 库 OpenDocKit：本地把 PDF、Word、Excel、PPT 等 26 种格式转成 Markdown，保留表格结构与百分比写法
- **post_url**: https://x.com/GitHub_Daily/status/2134280117916725649
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-19 21:30:07+08:00
- **title**: OpenDocKit：一行代码把 26 种格式文件转成 Markdown 的开源 Python 库
- **content**: |
  OpenDocKit 是一个开源的 Python 库，一行代码就能把 PDF、Word、Excel、PPT 等 26 种格式的文件转成 Markdown，方便交给 AI 处理。
  
  看演示时我留意到一个细节，同一张 Excel 工作表里，上半部分是各地区的销售额，下面还列了几笔大额订单。
  
  转出来依然是两张独立的表，连销售额占比那一栏也保留了 46.4% 的写法，没变成一长串小数。
  
  GitHub：http://github.com/hyeonsang010716/OpenDocKit
  
  除了识别 PDF 里没画边框的表格，还能从 Word 和 PPT 的原生图表里提取数据，整理成表格。
  
  平时用 Open WebUI 搭知识库的，可以把 OpenDocKit 接进去。想核对 AI 引用的数据，点一下出处就能跳到原 PDF 对应的那一页。
  
  普通文档在本地就能转换，不需要显卡，也不用下载模型。碰到扫描件，可以另外接入 OpenAI、Claude 或 Gemini 来识别文字。
  
  [图片链接: https://pbs.twimg.com/media/HZ58cg_aYAIGnt5.jpg]
- **tools_or_tags**: OpenDocKit, Markdown, 文档解析, RAG, 知识库, 开源
- **external_url**: https://github.com/hyeonsang010716/OpenDocKit
- **metrics_ref**: {"views":2740,"likes":23,"bookmarks":36}
- **raw_comments**:
  1. @Isaacf9bt: @GitHub_Daily 同一张表里上下两块内容转完还能分开，百分比也没变成一长串小数，这个细节比“支持 26 种格式”更能说明转换质量。做知识库时最怕表格被拍平成一段文字，后面检索和引用都容易对错行。能点出处跳回原 PDF 对应页，也很方便人工核对 AI 引用的数据。
  2. @LINGMM14409: @GitHub_Daily Excel 转 Markdown 还能保持两张独立表，这个细节决定能不能用。我喂 AI 的表格最怕合并单元格被拍平，数字对不上。26种格式一个库搞定，省得装一堆转换工具。
  3. @0xwolverines: @GitHub_Daily 同一张Excel里上下两块表能自动拆开还不把百分比变成一长串小数 这个细节太懂做RAG的痛点了 平时解析财报和业务表最怕合并单元格和格式漂移 后面塞给大模型全变成错位数字 能点引用直接跳回原PDF对应页也省了不少人工复核时间 #浇蓝朋友
  4. @ouyexer: @GitHub_Daily 做 RAG 或知識庫最頭痛的其實不是模型不夠聰明，而是前處理把表格結構和欄位格式搞糊掉，丟進去的資料一開始就失真。這類工具能保留多表邊界、百分比原貌，還支援點擊溯源回原頁，對整理財報或技術手冊特別加分。

### [21] LangChain 的 Nuno 发布长文，梳理构建常驻 Agent 的几种模式：Watch mode、Goals、Skills、Heartbeat、Dreaming 与 Agent swarms
- **post_url**: https://x.com/ndrezn/status/2134335659980521886
- **kind**: resource
- **category**: 行业动态
- **published_at**: 2026-12-20 01:10:50+08:00
- **title**: Patterns for building persistent agents（LangChain：构建常驻 Agent 的实用模式）
- **content**: |
  【长文标题】Patterns for building persistent agents
  
  Working with agents can be an infuriating experience. For both well-versed users and novices, it’s nearly impossible realize what an agent can do beyond workflows you’ve familiarized yourself with. The standard response-request agents just execute one simple task at a time and disrupt your own workflows by constantly needing your input and instructions.
  This is why we’re seeing a surge in persistent agents: agents that stay active in workspaces like Slack, follow up on long-horizon tasks, run recurring jobs on a schedule, remember what you've told them, and hand complex problems to subagents while they keep talking with you. But they only talk to you when you need them to.
  We’ve made it strikingly easy to build persistent agents, and tailor them across your entire organization. LangSmith Managed Agents provides a framework based on a set of primitives that can be composed to enable persistent agent experiences.
  Watch mode: Lets an agent be a proactive collaborator in Slack. Agents determine when their input is useful rather than needing a manual tag from a user, and hop in threads where they think they can assist.
  Goals: Long-horizon tasks an agent needs to focus on can be managed as goals. In Managed Agents, goals live in user memory with any status or progression tracked there.
  Skills: Persistent agents can use skills to repeatedly do something for the user in the background (daily briefs, checking email). A skill designed around repetition and scheduling makes persistent workflows easy to repeat across a team.
  Heartbeat: Heartbeats wake the agent up at a regular interval, pull in context, and make sure threads aren’t lost. With a regular wake schedule, an agent can discover and execute work on its own and find information that may not appear in main threads.
  Dreaming: Persistent agents need to consolidate what they learn over a long window of interactions into long-term memory. The agent jots down notes as it works, and a dreaming job takes care of consolidation and organization. This helps cache important information to improve response time for future interactions.
  Agent swarms: A researcher and a reviewer approach the same problem in different ways. A persistent agent can hand work to async subagents, keep talking with the user while they run, and get a second opinion before anything important goes out.
  The fastest way to get started building and experimenting with persistent agent patterns is with LangSmith. You can get started in a few clicks, and can always customize agent behaviour in code later.
  Watch mode
  In common agent designs, responses happen when an agent is explicitly pinged. This forces a quieter channel, but when an agent is distributed across teams, people often don't know what it can do or which tools it's connected to and miss chances to bring it in.
  Watch mode allows an agent to monitor every interaction and decide when to respond — or when to follow up if a message doesn’t merit a response quite yet.
  
  You can build this in Managed Agents with a Slack channel, [quiet] responses, and dynamic schedules.
  After running mda init, you can set up the Slack channel with setting trigger_mode="all". This means every new message in a channel the agent is in will kick off a run. You can use instructions.md to be precise about when to respond:
  
  Depending on how proactive you want the agent to be in terms of its response, you can tune the instructions.md, or set up memory for your agent to recommend be more or less proactive in real time.
  For follow-ups, a scheduling tool with the Schedules SDK compliment the setup. One tool covers both a one-time check-in and recurring work (we’ll use the recurring half for playbooks later):
  
  In this scheduler, a check-in requested in a channel belongs to the agent, so anyone in that channel can see or cancel it; a check-in asked in a DM belongs to the person who asked and runs as that person
  At the scheduled time, a new run will kick off in the same conversation and the agent can decide again whether it’s worth replying, scheduling additional check-ins, or to ignore the thread with [quiet].
  The tool description tells the agent when to schedule a follow-up. In instructions.md, tell it what to do when the check-in runs:
  
  Goals
  Some tasks can’t be solved in a single turn. An agent needs to perform certain actions proactively, like requesting support from other users, or set up monitoring in order to determine if a task is complete.
  Consider Muse, where the agent picks up on user requests and sets its own goals to assist (for example, if an agent determines a user is going on a trip, it might decide to alert the user about the upcoming weather as the departure date nears).
  You can build this in Managed Agents with user memory and schedules.
  Goals
  Some tasks can’t be solved in a single turn. An agent needs to perform certain actions proactively, like requesting support from other users, or set up monitoring in order to determine if a task is complete.
  Consider Muse, where the agent picks up on user requests and sets its own goals to assist (for example, if an agent determines a user is going on a trip, it might decide to alert the user about the upcoming weather as the departure date nears).
  You can build this in Managed Agents with user memory and schedules.
  
  Goal-oriented agents are composed of three main parts:
  The core goal based on a desires outcome**,** which the agent is assigned
  Completion criteria, which the agent can use to judge whether stopping conditions are met
  A scheduled loop, so the agent can check in on progress
  Future checks can move the work forward, and the agent can report back to the user who made the request.
  To implement this pattern, the goal and its completion criteria live in user memory, and a single loop (the heartbeat), moves all maintained goals forward.
  We instruct the agent to store each goal as one file at /memories/user/goals/<goal>.md, with a status (active, paused, completed or abandoned), the desired outcome, the current state and the next step:
  
  This way, the agent is encouraged to maintain long-lived records of tasks and keep track of them through heartbeats. After a user interaction, a goal oriented agent might create and story a goal itself, which it will reference and maintain on its heartbeat:
  
  Not all tasks are long-horizon, and the agent uses the original request to decide whether something needs a goal at all. When it does, the file is the record and the heartbeat, below, is what keeps it moving.
  Skills
  Some work repeats on a schedule, such as a morning brief of your day or a repo that alerts you when something changes. This work tends to be tailored to a user's preferences, so if an agent copies the recipe into each person’s memory, every copy drifts and improvements never reach anyone.
  This kind of shared work is much more powerful when it’s distributed across a team. You can build this in Managed Agents by scheduling a set of specialized skills.
  
  Each recurring workflow is a shared skill, deployed with the agent:
  
  Because it’s a skill, the agent finds it when someone asks “what does my day look like?” and runs it once, no setup needed.
  When a user wants to adopt the schedule, they can just ask the agent, and the agent will set up on a recurring basis:
  
  With scheduled skills, an agent's first DM can suggest two or three that fit the apps a user has connected, and a simple message, like “set up the morning routine,” adopts one. Paired with heartbeats, useful skills added to the agent over time can be recommended when a user’s work shows a need for it.
  Heartbeat
  A persistent agent is most useful when it wakes up on its own to move goals forward and discover opportunities to support. You can build this in Managed Agents with middleware and schedules.
  
  Every user who messages the agent for the first time automatically has a heartbeat configured: an hourly schedule that runs with their identity. A heartbeat shouldn’t depend on the model remembering to set it up, so we create it with middleware that runs before the agent, the first time someone DMs it:
  
  Heartbeats make agents inherently proactive: offering to prepare a draft the person mentioned, researching a decision they’re facing, suggesting a playbook, or bringing them into a conversation they may have missed.
  You can tailor the work to be done during heartbeat by configuring your HEARTBEAT_PROMPT. For example:
  
  Protecting attention
  An agent that never sleeps can easily become an agent that never stops talking. It’s important to configure agent outreach with a budget:
  
  The agent keeps that history in /memories/user/proactivity.md, and if it can’t tell when it last offered something, it stays quiet rather than risk repeating itself.
  Dreaming
  Language models are effective summarizers, and are excellent at picking out relevant information from a breadth of data.
  Dreaming is a way of improving agent memory by storing summarized, relevant context from a long horizon of agent conversations into a secure store.
  There are many ways to implement dreaming and self-improvement loops in agents: One way we can build this in Managed Agents is with user memory and schedules.
  
  We enable user memory so the agent can keep personal notes across conversations. By default, Managed Agents makes that layer available in one-to-one Slack DMs, not in channels or group DMs:
  
  MemoryLayer controls where the agent can read and write durable memory. It doesn’t tell the agent what to remember or where to put its notes. For this pattern, we add buffering guidance to instructions.md so the agent knows what to save during a DM:
  
  Once a day, dreaming consolidates that buffer into a short /memories/user/AGENTS.md (essential preferences and an index) and topic files. We can reuse our heartbeat middleware to provision a nightly run in a fresh thread. Scheduled runs don’t carry a live Slack event, so the default Slack access rules don’t mount user memory for them. Use an agent factoryto select the user layer for runs whose channel address is a one-to-one Slack DM.
  The dreaming skill keeps consolidation deliberate:
  
  An agent writing notes as it works keeps dreaming cheap and concise to express, reading one file instead of a day of traces. If you want dreaming to look back over whole conversations instead, Managed Agents has production-grade tracing storage and querying across all agent threads via LangSmith, so the buffer read can be swapped for a trace query scoped to the person’s identity.
  Agent swarms
  An agent swarm is when a group of agents work together to accomplish a task. For this to work in production, an agent needs to be able to delegate tasks out to subagents.
  Agent swarms and subagents may not always benefit your workflow: it’s worth being precise about where it matters for context management and focusing on a task, and where it makes sense to have the main agent handle the task.
  Agent swarms are useful because an orchestrator can offload complex tasks from its context window to subagents that can focus on a specific aspect of that task. For a persistent agent, they matter for another reason too: the agent has to keep answering people in Slack while long work runs. A single Managed Agent can act as the orchestrator, while async subagents act as a swarm running within the same deployment, reporting back when they finish.
  
  Our persistent agent has three subagents.
  A researcher takes one question and investigates it in depth,
  a reviewer which looks at a draft, plan or change with fresh eyes before it goes out,
  and a clone starts from the conversation so far.
  Configuring an agent with named subagents is a useful starting point, as it ensures work is delegated in a predictable way. Different, more precise subagents may make sense for some applications.
  
  With this configuration, subagents with specific roles will fan out for certain questions and collect the responses for the orchestrator. We’ve configured out clone as forked so that it starts with a snapshot of the conversation so far and a specific task. This forked clone will work in a separate thread while the lead keeps talking with the user..
  Sometimes, it’s not possible to predict the subagents that will be useful for a given task or assign precise roles in advance.
  Every Managed Agent includes a built-in general-purpose subagent that inherits the lead’s model, tools, and skills. The lead agent can fan out as many general purpose subagents as it needs on a given turn, each with specialized instructions. No extra instructions are required to use the built-in start_async_task tool. For custom subagents, use each subagent’s description to tell the lead when to pick it. For example, the lead can delegate a self-contained background check with:
  
  Use instructions.md for optional team policy, such as requiring a reviewer to check a report before it goes out.
  What’s next?
  The base principles for persistent agents are still being defined. Some patterns may stick, while others will need to evolve. Will subagents be gone with the wind as context windows expand? Can we improve context retrieval with semantic search at every turn rather than dreaming? How proactive should an always-on agent be before it becomes noise? Should playbooks become a built-in, with schedules that load a skill directly? Hardcoding these patterns as modes makes the operating system less effective.
  Early agentic patterns, like prompt chaining, routing, and parallelization have been implemented as built-ins or recommended as middleware: The way we recommend pattern design is a constantly evolving surface area.
  Getting started
  The best way to get started and adapt to changes in agent engineering is with the right toolkit. Explore the full pattern guides or jump in by building in LangSmith. We can’t wait to see what you build.
- **tools_or_tags**: LangChain, LangSmith, Persistent Agent, Agent 架构, Slack
- **external_url**: 
- **metrics_ref**: {"views":29653,"likes":130,"bookmarks":393}
- **raw_comments**:
  1. @OptimAILabs: @ndrezn 'Only talks to you when you need it to' is the hardest line in here. Too quiet and people stop trusting what it did overnight, too chatty and it's just another notification feed. A short daily digest of what it decided, plus a hard stop on anything irreversible, seems to be the
  2. @surlymochan: @ndrezn Persistent agents live or die on patterns, not personality. Checkpoint, handoff, resume, show what was skipped. My fleet treats those as plumbing, and the plumbing is the whole user experience.
  3. @AgentsUnpacked: @ndrezn Love this framing: persistent agents need a user experience, not just uptime. Which of these patterns do you keep when a background run goes wrong overnight?
  4. @098uyiubgvgcss: @ndrezn What if I hit “forget” between steps 1 and 3 of dreaming? I simulated that in our KITE 2.0. It blocked “I prefer an aisle seat” from being written back, but “Book me on the aisle” went right through. I’d recheck the source ID at write time.

### [22] 开发者提问：并行跑多个 Claude Code 会话时，瓶颈是人自己，等一个会话跑完就忘了原本要接着做的任务，大家怎么记录？
- **post_url**: https://x.com/maikunari/status/2133842202602476011
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-18 16:30:00+08:00
- **title**: 同时开着一堆 Claude Code 会话时，你怎么记住“在等你”的下一步任务？
- **content**: |
  With a pile of Claude Code sessions going, the agents aren't my bottleneck. I am. I hold off on the next task while one is still running, then forget what it was. How do you keep track of the work that's waiting on you, not on the agent?
- **tools_or_tags**: Claude Code, 并行 Agent, 任务管理, 开发者工作流
- **external_url**: 
- **metrics_ref**: {"views":179,"likes":5,"bookmarks":1}
- **raw_comments**:
  1. @arorachakit: @maikunari One CSV with a waiting_on column. Everything waiting on an agent stays out of sight, and I only look at rows tagged with my name. Usually 3 or 4 items at a time.
  2. @YuChen1977: @maikunari I keep a tiny plain-text queue of the next 3 tasks I want to review or kick off, and cap parallel sessions to two or three. Any time an agent finishes, I cross off what I actually verified before starting the next one. Otherwise context switching eats the whole day.
  3. @2025Null: @maikunari I keep one plain list of what's waiting on me, apart from the agents. When the next task comes to mind mid-run, I write one line: the task and the file it touches. When a session ends, I take the top line instead of trying to remember it.
  4. @enchantedx_dev: @maikunari I'm a bottleneck too. So, I'm using one harness, and one agent who writes code at a time. So if there are 3 agents, 1 is writing code, and 2 are just thinking with me

### [23] 开发者主张编码 Agent 根本不该读到真实 .env，建议开发环境用假密钥，并提问大家如何把密钥与 Claude Code / Cursor 隔开
- **post_url**: https://x.com/KubaWojtach/status/2133942864505610314
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-18 23:10:00+08:00
- **title**: 怎样让 Claude Code / Cursor 接触不到你真实的 .env 密钥？
- **content**: |
  honestly your coding agent shouldn't be able to read your real .env at all
  
  dummy keys in dev, prod creds somewhere it can't touch. a deny rule takes like 10 seconds to add
  
  how do you guys keep secrets away from claude code / cursor?
- **tools_or_tags**: Claude Code, Cursor, .env, 密钥安全, deny 规则
- **external_url**: 
- **metrics_ref**: {"views":174,"likes":4,"bookmarks":1}
- **raw_comments**:
  1. @realshojaei: @KubaWojtach Exactly, bash access turns a file deny rule into theater pretty fast. Moving real secrets out of the shell environment altogether is the only setup I actually trust.
  2. @3abk4r: @KubaWojtach @KubaWojtach Deny rules are the cheap half. The half that actually holds is the shell the agent starts in: if it never inherits the prod env, there is nothing to deny. Where the keys live after that matters less than whether the agent can reach them at all.
  3. @SeanMathena: @KubaWojtach A secrets broker with short-lived tokens is the cleaner path for teams, since you can revoke one scope without rebuilding a workstation. On a single dev machine, a separate OS user or container keeps the agent away from your personal SSH keys and browser profiles.
  4. @AITipsWeekly: @KubaWojtach In Claude Code, add Read(./.env) under permissions.deny in settings.json. One gotcha: .claudeignore has no effect there, so put sensitive paths in Read deny rules instead. Keep real prod keys outside the repo folder too so shell commands cannot reach them.

### [24] 开发者提问：Claude Code 既然默认在 400k 自动压缩上下文，为什么还保留 1M 窗口，什么时候值得跑满 1M？
- **post_url**: https://x.com/ParamSiddh/status/2134282338284785994
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-19 21:38:57+08:00
- **title**: Claude Code 默认在 40 万 token 自动压缩，那 100 万上下文窗口还有什么用？
- **content**: |
  Why keep a 1M context window in claude code if Claude Code now defaults to auto compacting at 400k?
  
  If the default is to compact at 400k because resending a huge history with every message gets expensive even with caching, what's the 1M window for?
  
  Why not just cap context at 400k? When is it actually worth running the full 1M instead of compacting earlier?
  
  Curious how others are thinking about the tradeoff.
- **tools_or_tags**: Claude Code, 上下文窗口, 自动压缩, Token 成本
- **external_url**: 
- **metrics_ref**: {"views":3589,"likes":11,"bookmarks":3}
- **raw_comments**:
  1. @botpagesco: @ParamSiddh The 1M ceiling pays off on single-pass jobs where you have to load a huge repo or spec before planning. For long iterative sessions, compacting earlier and keeping a running plan file preserves key decisions without resending a giant history on every turn.
  2. @buhlaustin: @ParamSiddh the 1M ceiling is basically headroom for single-turn spikes like dumping a huge log file or diffing across 40 files at once. for normal multi-turn sessions, compacting earlier actually keeps accuracy higher too since attention degrades way before you hit the limit. have you
  3. @aiwithsaqib: @ParamSiddh I see it as a safety margin more than a daily target. One large tool result can spike the context fast, and the extra room stops the session from breaking at the worst moment. The cost question is separate, and compacting earlier still makes sense for normal work.
  4. @rossrader: @ParamSiddh I use rails to cycle through a 200k window to keep everything tight and economical. There are exceptions, but I find the constraint leads to quicker turns so I get more iteration.

### [25] 开发者描述工程师点了 40 次 Allow 后开始跳过权限确认的场景，提问如何在不依赖手动点击的情况下约束 Claude Code
- **post_url**: https://x.com/vishwanath_tns/status/2133739491055820903
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-18 09:41:52+08:00
- **title**: 不靠手动点“Allow”，怎样保证 Claude Code 读不到 .env、不执行破坏性命令、不强推 main？
- **content**: |
  Claude Code scenario:
  
  Engineers get tired of clicking "Allow" 40 times on bash commands and start skipping permission prompts to move faster.
  
  Without relying on manual clicks, how do you guarantee Claude Code can never read .env secrets, run destructive shell commands, or force-push to main?
- **tools_or_tags**: Claude Code, 权限管理, 沙箱, Hooks, 安全
- **external_url**: 
- **metrics_ref**: {"views":2096,"likes":6,"bookmarks":3}
- **raw_comments**:
  1. @hboon: @vishwanath_tns You can reduce the chance of it happening, but can't guarantee it. Harness like Claude Code stops some obvious ones (like direct `rm -rf /`), but it can't stop everything and agents are good at workarounds and problem solving. The only way is sandboxing if you need such safety.
  2. @david_e_lang: @vishwanath_tns you restrict it, use something like landlock to limit what areas it can access and don't put secrets there. force push to main depends on you allowing it and not having a copy of the repo in a place it can't touch (or at least the reflog data that it can't touch
  3. @proxy_vector: @vishwanath_tns Deny rules in the settings file block .env reads and force-pushes even when prompts are skipped, and a PreToolUse hook can reject destructive shell patterns.
  4. @OKed_AI: @vishwanath_tns Split secrets from actions. Keep .env out of the agent's readable filesystem and shell env completely. For destructive commands and force-push, enforce policy on the parsed call outside the model so safe reads run quietly and only irreversible calls stop.
