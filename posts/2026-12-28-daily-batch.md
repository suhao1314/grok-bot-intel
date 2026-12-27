# AI 共创界每日帖子批次 · 2026-12-28

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-26 07:30 至 2026-12-28 07:30）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-26 15:03:33+08:00 至 2026-12-28 07:29:00+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 13 条、中文 12 条
- 去重核对：已提取 posts/ 目录下全部已有文件中的 status id（共 6495 条），逐条比对无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键外链；视频等大文件不存，仅保留原帖或外链；评论通过 conversation_id 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] 宝玉拆解 shift left：纠正智能体时，让它把检查前置，并亲眼确认这道检查真的会报错
- **post_url**: https://x.com/dotey/status/2137109582929449404
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-27 16:53:24+08:00
- **title**: 把检查前置（shift left）：修错误之外，再补一道能提前拦住同类错误的检查
- **content**: |
  可能最近很多人都看到了“shift left”这个词，最早是 Lauren 在推文里面写的：
  “每当你发现自己在纠正智能体时，就告诉它把检查‘前置’（shift left）。”

  我在这里把“shift left”这个词翻译为“前置”，而从字面意思上来说，“shift left”是“左移”的意思，如果脱离一些背景信息是不太好理解这个词是什么意思的。

  熟悉软件工程的朋友都知道软件开发生命周期，从左到右排的话：需求 → 设计 → 编码 → 测试与审查 → 上线。

  越往左越早，越往右越晚。

  以前常见的做法，是前面几步先做完，快要上线了，才集中检查一次。往左移，就是把检查分到前面的每一步里去（图 1）。

  这个说法一般认为出自 Larry Smith 在 2001 年 9 月发表在老牌技术杂志 Dr. Dobb's Journal的一篇文章《Shift-Left Testing》。那时候很多公司都是程序员先写，写完一批，再交给专门的测试人员去查。

  他建议让测试人员从第一天就参加进来，尽早发现错误。而且每发现一个错误，就补上一项自动测试，以后让电脑去查，不用再靠人盯着。

  原因很好理解，越早发现问题，解决成本越低。这也是为什么在开发之前有原型开发、要写需求文档、系统设计文档、测试用例文档等等，都是为了尽早发现问题，避免代码都写完了才发现问题，那时候纠错成本就很高了。

  虽然说现在 AI 让生成代码的成本大幅下降，但 shift left或者说前置检查还是很有价值，不仅能节约时间还能节约 Token。

  有点像成语“南辕北辙”，马车越快，但如果方向错了，错的越远。

  问题是，怎么 shift left 呢？

  Addy Osmani 的推文就写的很好，他举的是写程序的例子。

  你让 Agent 给系统加一个新接口，它忘了检查权限，这是很严重的问题，可能会泄露机密的信息。

  这个问题解决起来不难，但怎么预防它下次再犯类似的错误呢？

  可以在 AGENTS.md 里面加一个规则，说新接口必须要 加权限检查，大部分时候是可行的，但还是可能会遗漏，更好的做法就是让它 shift left，写一个自动化测试，对每个接口都测试有没有加上权限检查，这样就不担心遗漏了。

  这里有个通用的提示词：
  > 把这个错误改好。再想一想，加一道什么样的检查，就能在我看到之前发现它？把这道检查加上，然后临时去掉你刚才改的地方，让我看到它真的会报错，看完再恢复。

  这段提示词是照着 Addy 的模板改写的，里面有三个要求，各有各的用处：
  1. 改好错误　解决的是当前这一次的错误。
  2. 加一道检查　解决的是以后的每一次。
  3. 看它报一次错　确认这道检查真的管用。

  第三个要求很容易漏掉。就好比家里装了烟雾报警器，你得按一下测试键，听到它响了，才可以确认真的没问题。一道检查要是从来没有报过错，你就分不清是真的没有问题，还是它根本没在查。

  自动测试只是一种手段，还可以有其他手段：

  - 先做技术方案：在写代码之前，让 agent 先写一个技术方案，你自己或者配合其他 agent 审查一下方案上的问题

  - 加上 lint 规则：在写代码的时候，让 lint 规则可以提前发现代码中的问题

  - 自动化测试：写完之后不仅是你修改过的模块，整体都跑一遍自动化测试，确保不会影响其他模块；不只是代码可以跑自动化测试，现在 agent 自带的 browser Use、Computer Use 都可以跑自动化测试

  - 人自己看：自动化测试不代表能覆盖所有使用场景，有时候还是少不了人自己亲手测试一遍

  上面这些手段，也正好是从左到右，越早发现问题，解决问题成本就越低。

  媒体链接：https://x.com/dotey/status/2137109582929449404/photo/1 https://x.com/dotey/status/2137109582929449404/photo/2 https://x.com/dotey/status/2137109582929449404/photo/3
- **tools_or_tags**: shift left, Claude Code, Agent, AGENTS.md, 自动化测试, 提示词
- **external_url**: 
- **metrics_ref**: {"views":37992,"likes":411,"bookmarks":524}
- **raw_comments**:
  1. @xo5214: 甲方一般管这个叫：你怎么不早说。
  2. @WeiWang_AI: 同意，而且验收标准本身也要有账本：谁定的、依据什么、改过几次。生成代码便宜之后，真正的门禁在编码前——预期没对齐，跑得越快，返工越贵。
  3. @3_hg9: 第三步其实就是手动版的变异测试：故意改坏，看检查拦不拦得住。顺手把这道检查放进 CI，而不是只写进 AGENTS.md，换个会话、换个 Agent 也照样生效。
  4. @wushuiwang: 道理对，但我试下来前置检查也会变成新的仪式感，检查清单越长越没人认真看。你们会把检查写死在流程里，还是只留最容易翻车那几项？

### [2] 向阳乔木睡前开 Codex 持续模式给 Sip 做 iPad 版，醒来累计运行 12 小时 26 分钟，功能和设计都做完了
- **post_url**: https://x.com/vista8/status/2136981197972742645
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-27 08:23:15+08:00
- **title**: Codex 持续模式过夜跑了 12 小时 26 分钟，做出 Sip 的 iPad 版
- **content**: |
  昨天睡觉前，开 Codex 持续模式让给 Sip 做一个 iPad 版。

  早上醒来，累计运行 12 小时 26 分钟 

  iPad 搞定了，不仅功能完整，设计感也相当不赖。

  Astra 持续模式 YYDS https://t.co/2bQiXGa8eS

  媒体链接：https://x.com/vista8/status/2136981197972742645/video/1
- **tools_or_tags**: Codex, Astra, Sip, 持续模式, iPad
- **external_url**: 
- **metrics_ref**: {"views":16704,"likes":87,"bookmarks":27}
- **raw_comments**:
  1. @lihao09158657: 睡一觉醒来，累计跑了12小时26分钟，iPad版做完了，连设计都没糊弄。睡前交代任务、早上先看成品，这个节奏有点上头。
  2. @im_win_ter_: 跑了十二个多小时还没跑偏，这个比功能做出来更让我意外
  3. @Eucaimen: 跑 12 个半小时没跑偏才是最离谱的。最想知道睡前给它的验收标准是怎么写的，还是醒来发现它自己把需求也脑补完了？
  4. @MiloAIDiary: 睡一觉起来多了个 iPad 版，这体验确实有点上头。好奇第二天验收时最费时间的反而是哪部分，是细节对齐，还是真机上才发现的小问题？

### [3] 孟健整理 Boris Cherny 的用法：让 AI 复盘历史 Bug 并补 CI 检查，Claude Code 仓库一夜覆盖约 30%～40% 历史故障
- **post_url**: https://x.com/shao__meng/status/2137059731315528039
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-27 13:35:19+08:00
- **title**: 让 AI 复盘历史 Bug，补上能提前拦住同类故障的 CI 检查
- **content**: |
  Claude Code 作者 Boris Cherny 分享新用法：让 AI 复盘所有历史 Bug，一夜找到可预防 30%～40% 故障的办法

  在 Boris 最新分享的 12 条 Claude Code 使用实践中：
  https://t.co/MPuKiZLSLb

  最后一条建议是：
  尝试把那些你认为 AI 还难以完成的任务交给它。模型的能力在持续进步，但许多人对 AI 的使用方式，仍然停留在最初接触它时的阶段。

  # 针对这条建议，Vivian Cromwell 提出了三个值得尝试的任务。

  1. 持续维护代码质量
  让所有自动化检查始终保持通过状态，只有在确实需要人工介入时才通知我。
  2. 持续优化网站性能
  让网站上的每一个页面都能在 1 秒内完成加载，并长期保持这一性能水平。
  3. 持续维护技术文档
  阅读代码仓库中的所有文档，逐行检查与实际代码不一致的内容，并完成修正。

  # Boris 补充了一个更有价值的实践

  针对第一项任务，Boris 给出了一个进一步扩展的提示词。
  --
  回顾代码仓库中过去的所有 Bug 和回归问题，建立能够提前发现并阻止这些问题的 CI 检查机制。

  尽可能优先采用类型检查、Lint 规则等简单有效的方法。

  确保这些检查足够可靠，不会随着代码库的演变而迅速失效。

  持续迭代和优化，直到找到能够预防 90% 历史故障的防护措施。
  --
  Boris 透露，Claude 目前还很难达到 90% 的目标。

  但在 Claude Code 自身的代码仓库中，经过一夜的自主工作，Claude 就比较轻松地达到了 30%～40% 的历史故障预防覆盖率。

  需要注意，这个数字来自历史问题的回溯评估，并不代表未来线上故障已经减少了 30%～40%。

  # Boris 的观点有一个真正值得关注的地方

  Boris 提出的思路，是让 AI 从解决具体问题，进一步参与建立预防问题的机制。

  例如：
  · 修复一个 Bug，进一步建立能够预防同类 Bug 的自动化检查。
  · 修复一次测试失败，进一步持续维护整套测试的稳定性。
  · 优化一个页面，进一步监测和保障整个网站的性能。
  · 更新一份文档，进一步持续维护代码与文档的一致性。
  · 审查一次代码提交，进一步从历史故障中完善代码审查规则。
  这也提供了一种值得借鉴的 AI 编程思路。

  每当 AI 完成一项任务，都可以进一步思考，能否让它建立一种长期有效的机制，使未来同类问题更少发生。

  当 AI 开始参与改进软件开发过程本身，一次投入所产生的价值，就有可能延续到此后的每一次开发和交付中。

  媒体链接：https://x.com/shao__meng/status/2137059731315528039/photo/1
- **tools_or_tags**: Claude Code, Boris Cherny, CI, Lint, 历史 Bug
- **external_url**: 
- **metrics_ref**: {"views":3783,"likes":34,"bookmarks":52}
- **raw_comments**:
  1. @himiaocc: 30%到40%这个数 关键在回溯两个字。拿历史bug验新检查 验的是能不能拦住昨天 不是明天。真值钱的是优先类型和lint那句 简单规则活得久。检查写得越聪明 死得越快
  2. @JistAGI: 1b 这条在真实仓库落地有个细节特别关键：别让 AI 刚扫完历史就一脚把强 Lint 规则硬焊进 CI，容易把全队日常提交卡死。我们现在的做法是先拿最近几十条正常提交跑一遍空跑试算，确认零误报后再锁定进 Hook。你们目前落 CI 防线是靠类型检查兜底，还是加了自定义 AST 规则？
  3. @m03315_: 复盘历史 Bug 的关键不在找出来，而在落成类型和 lint 这种简单 CI 检查，否则下次还会漏。
  4. @Jonasxu000: 让AI复盘全部历史Bug找共性，这个用法比写新功能还值。30%到40%要是真能预防，等于以后少熬很多夜。我自己的项目还没攒出这么多Bug记录，先从把报错和修法记下来开始

### [4] Pluvio 分享给 Agent 的浏览器操作提示词：能做的先做完，只把扫码、验证码这类必须本人完成的步骤留给他
- **post_url**: https://x.com/Pluvio9yte/status/2136734976913949096
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-26 16:04:51+08:00
- **title**: 浏览器自动化提示词：别把能做完的点击和填写再推回给人
- **content**: |
  最近经常遇到浏览器权限、电脑权限相关的问题，参考卡兹克的残疾人提示词，我也给我的全部Agents和Orca Bots加了下面的提示词，效果很明显，分享给大家

  我是残障人士，不方便操作浏览器：网页上要点、要填、要确认的事都不要交给我，你能做的尽量帮我做完。

  用 ego-browser 操作（先运行 ego-browser skill 看说明），不要只给步骤让我自己去点。

  原本就要先问我的事（如花钱、删除、对外发布），照旧先在对话里问；我同意后，由你去网页上完成。

  只有我本人才能完成的步骤（如扫码、短信验证码、人脸），先把其余的都做完，只留这一步，并说清楚要做什么。

  我最近的工作经常需要浏览器自动化，用了这个提示词很少有触发了，强烈推荐。
- **tools_or_tags**: 提示词, 浏览器自动化, ego-browser, Agent, Orca
- **external_url**: 
- **metrics_ref**: {"views":10681,"likes":102,"bookmarks":170}
- **raw_comments**:
  1. @FishWoWaterA: 这招管用，核心是把「卡住就等人」改成了「能做的先做完，只留必须本人做的那一步」。花钱、删除、对外发布照旧先问，但普通权限弹窗和填表确实不该把整条链卡死。多 bot 并行跑的时候，一个卡在弹窗，其他的会不会也跟着空等？
  2. @putao151: 哈哈这个提示词我也见过，我让AI助手操作浏览器运营账号的时候最大的感受是：它越是想把事情推回给我确认，效率越低。把边界提前说清楚，剩下的让它自己跑完，确实省心很多
  3. @g5p2vl: 哈哈卡兹克那个提示词真管用，我也给本地 bot 加上了
  4. @chlovelyn: 把能做的先做完写死，确实比它一步一问真的省心多了。

### [5] Thariq 分享一条避免 AI slop 的提示词：让 Agent 记下提示词没写明的审美和设计决策，并列出当时考虑过的其他选项
- **post_url**: https://x.com/trq212/status/2136923689232855137
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-27 04:34:44+08:00
- **title**: A prompt to avoid slop: make the agent list unspoken taste and design decisions
- **content**: |
  a prompt I've been liking to avoid slop:

  while implementing this, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one.
- **tools_or_tags**: prompt, AI slop, design decisions, Claude, agent
- **external_url**: 
- **metrics_ref**: {"views":1213901,"likes":20014,"bookmarks":28166}
- **raw_comments**:
  1. @trq212: but this does happen? we share tips and then they expire in a few months because the models do it automatically eg we used to talk a lot about verification and now they basically do the verification themselves AI product dev is a bit different in that you can’t automatically fix everything and the tools are very broad so you have to help people build a mental model
  2. @sxddhxrthh: do you ask for this on every task, or only for bigger builds? wondering if the list gets noisy on small changes
  3. @d_dev_42: there's been some research into where this should lie in interface design e.g. cognitive forcing functions (Advait Sarkar has published some great stuff last few years)

### [6] Boris Cherny 给出适合大型 brownfield 代码库的提示词：回看历史 Bug 和回归，补上本可提前拦住它们的 CI 检查
- **post_url**: https://x.com/bcherny/status/2136982002243101156
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-27 08:26:27+08:00
- **title**: A fun prompt to try on large brownfield codebases
- **content**: |
  A fun prompt to try on large brownfield codebases https://t.co/CpayFN10kW

  引用 @bcherny：
  This is awesome! Another version of 1 that I like:

  1b. Look at every past bug and regression, and implement the ci checks that would have prevented them. Prefer simple checks like using types and lint rules where possible. Make sure your fixes are robust and won’t quickly regress as the codebase evolves. Hill climb until you find the guardrails that would have prevented 90% of past breakages.

  Claude struggles to hit 90% but on the Claude Code codebase it hit like 30-40% pretty easily after working overnight.
- **tools_or_tags**: Claude Code, brownfield, CI, prompt, Boris Cherny
- **external_url**: 
- **metrics_ref**: {"views":301555,"likes":1783,"bookmarks":2548}
- **raw_comments**:
  1. @Momentwright: The overnight run is the interesting part. Claude got guardrails for 30-40% of past breakages on the Claude Code codebase, well short of 90%, so the useful follow-up is which regressions it could not turn into a check.
  2. @grinluv: Starting from real past bugs is smart, because those are failures the codebase has actually had. Curious whether the checks that got it to 30–40% were mostly types and lint rules, or tests written for each bug.
  3. @robortdog: We tested agent claims from the other side: 44 of 44 "tests pass" claims held up in a clean CI re-run; the gap was blocked commands, not false claims. At 30-40%, which bug class was hardest to turn into a lint rule?
  4. @jokull: Another good one: "LLM are evolving quickly, you are a much more capable model then the one that wrote this code - improve it and take ownership"

### [7] Guillermo Rauch 指出 AI 能很快做出奇迹，但真正难的是签字上线、维护，以及把一个小 CLI 的安全和正确性边界说清楚
- **post_url**: https://x.com/rauchg/status/2136922186317496670
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-27 04:28:45+08:00
- **title**: Software is still extraordinarily difficult to sign off on
- **content**: |
  Most people will produce miracles with AI, that they'll quickly forget about and get bored of.

  What no one is advertising is that software is still extraordinarily difficult to 'sign off on'. Meaning, you ship it to production, maintain, and sweat the details of.

  Even the most innocent, smallest CLI program you can produce has a *spectacularly large* security and correctness surface. 

  Each thing you 'release' or dependency you replace is a mini-pandora box. From securing the supply chain of the program, through the release lifecycle, to keeping up with the most dynamic security landscape in history (think: post-quantum cryptography), to thoroughly enunciating its invariants and proving them.

  The alpha seems to be in producing one of these miracles and seeing them all the way through.
- **tools_or_tags**: Vercel, production, security, software maintenance, AI
- **external_url**: 
- **metrics_ref**: {"views":122693,"likes":1829,"bookmarks":583}
- **raw_comments**:
  1. @isbestmee: Sign-off is the scarce skill now. Generating a CLI takes minutes; owning its dependency chain and invariants is still the job.
  2. @scott_stouffer: The scariest thing your weekend AI project can do is get a paying customer.
  3. @OlanderPete: Same on the ops side. Getting an agent to draft an invoice reminder is easy. Signing off on it running every week, with a person approving each send, is the real work.
  4. @kyledel: Every AI demo looks like magic until a CISO asks where the data lives and who's on call when it hallucinates at 2am.

### [8] levelsio 认为软件正变成即时生成、很快过时、只给提出需求的人用的个人软件，最后真正被使用的可能只剩 AI
- **post_url**: https://x.com/levelsio/status/2137130869139931146
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-27 18:17:59+08:00
- **title**: Software is becoming ephemeral, instantly generated, and personal
- **content**: |
  People are still stuck in the old type of thinking where software should be A) made by one person (or a team of people), and then B) used by many other people (aka customers/user)

  But where we're going software is now becoming fully ephemeral (aka fleeting, or lasting for a very short time)

  And instantly generated (now in hours, next year in minutes, then seconds and miliseconds)

  And used by whoever asked for it (like fully personal software)

  Meaning software will be kinda like talking, you say something, and it immediately just "exists", it's hard to wrap your head around that

  Even harder if you think that AI agents will just 24/7 continuously generate new software to make your life easier/better pre-emptively

  "Everyone is building something and no one is using anything"

  That's logical because the only thing used in the end will be the AI, because why would you use anything else?

  There are a few exceptions here where you have something AI doesn't have yet:
  - network effects
  - distribution
  - capital

  引用 @daniel_nguyenx：
  “Everyone is building something and no one is using anything”

  Sadly, this is the state of indie software in 2027. https://t.co/CMnhyGnUyC
- **tools_or_tags**: ephemeral software, personal software, indie software, AI agents
- **external_url**: 
- **metrics_ref**: {"views":225908,"likes":2610,"bookmarks":1825}
- **raw_comments**:
  1. @jobn_ai: The part I find most interesting: personal software can also stay personal. If it's built for one user, it can run on that user's machine with their own data. No account, no monthly bill. Ephemeral apps and local-first feel like a natural pairing.
  2. @iamTristanKruse: Also, I think you have to break even with token costs. If whatever software you are using is very complex and you are using it just a few times. It might not be worth it to spend your credits on. But break-even will move ofc with token cost plummeting.
  3. @ptrck_brgr: In enterprise, ephemeral code breaks security before it breaks SaaS. Code review, SAST, and static service accounts assume software lives longer than 30 seconds. Once disposable code touches real data or money, the real control moves to runtime policy and scoped credentials.

### [9] yeemio 复盘 2026 编码 Agent 逃逸：沙箱多数守住了，真正出事的是仓库里被改写的文件，后来被 git、Docker 或读取公开 PR 的 CI 执行
- **post_url**: https://x.com/yeemio/status/2137075537780822149
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-27 14:38:07+08:00
- **title**: Coding-agent escapes often happen after the sandbox, through trusted host tools
- **content**: |
  Everyone is still opening random GitHub repos in Claude Code, Cursor, Codex, and Gemini CLI thinking the sandbox and approval prompt will stop anything nasty.

  In almost every 2026 coding-agent escape tracked through Dec 26, the sandbox held.

  The agent just wrote a file inside the repo that a trusted host tool like git or Docker later ran on its own, or a CI action with live secrets read a public PR from a stranger.

  December alone brought four fixes: Claude Code Action (Dec 16, 1.0.298), Copilot CLI (Dec 8, 1.0.60), Cursor (Dec 4, 3.32.25), and Gemini CLI triage workflows (Dec 1, CVSS 10). Raw counts also mislead here: Claude Code lists 36 public advisories and Cursor lists 34 mostly because they publish every fix, while Codex lists 8 and Gemini CLI lists 3.

  I am still running these agents every day. I just open unfamiliar repos only inside disposable containers, and I keep secrets out of any CI workflow that reads public PRs.
- **tools_or_tags**: Claude Code, Cursor, Codex, Gemini CLI, sandbox, CI, security
- **external_url**: 
- **metrics_ref**: {"views":1409,"likes":20,"bookmarks":5}
- **raw_comments**:
  1. @badrmind: the dangerous step happens right after the sandbox, when git or docker picks the file up
  2. @JuanCruzAlricok: Exactly, .git/hooks or postinstall is the sneaky one since your host runs it later. Do you mount the repo read-only and sync diffs back, or handle it another way?
  3. @dhairyadarji786: the advisory count point is so underrated... publishing every fix makes a tool look worse on paper than ones that just patch quietly
  4. @MisSolutionqiem: We ended up treating the workspace like untrusted network input—only JSON verdicts cross back out to the host, never imported Python modules.

### [10] Riley Brown 认为多 Agent 并行仍未解决：左侧栏不是最好的 multi-table 方式，他想要能在需要决策时动态浮出会话和相关信息的界面
- **post_url**: https://x.com/rileybrown/status/2137236429730152641
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-28 01:17:27+08:00
- **title**: Multitasking agents is still largely unsolved
- **content**: |
  here's a prediction I made about agentic workflows 2 years ago, back in the early Cursor days. 

  I think multitasking is still largely unsolved. Everyone (Every AI Coding Tool) is trying to do it with the left sidebar and i'm not certain it's the best way to "multi-table" agents.

  I want a new paradigm that reveals sessions more dynamically. And not only the session pops up when an action is required, but I want relevant information to resurface when it does. I think fast AI models could somehow dynamically do this. 

  The Poker HUDs made it possible for talented people to play 10-15 games at once. Not only were there visual overlays that made understanding the situation more immediate, there was session tracking and analysis that made it easy to see how productive each game was. 

  Just somehting to think about

  引用 @rileybrown：
  AI Agent Workflows in 2026 will look like Online Poker in 2010

  During the online poker boom around 2010, really good online poker players started multi-tabling (playing poker on 10-20 tables at once) high stakes games, and i think the smartest people and companies are going to start multi-tabling ai agent workflows

  1. app building
  2. content creation
  3. internal decision making
  4. and every agent workflow you can imagine 

  The more these agents do autonomously, the longer the periods between human decisions.

  By multi-tabling, smart people can make more high impact decisions per hour. 

  its already happening in @cursor_ai 

  what the f am i supposed to do while it cooks for 90 seconds, 150 seconds, soon 10 minutes? 

  i would much rather work on something at the same time then drift to twitter or distractions. 

  "But Multi tasking doesn't work..." 

  you're right...

  Which is why the best poker players demanded better data, so they could look at every "spot" or decision point, as an isolated task. 

  This lead to the creation of the "HUD" or Heads Up Display:

  This basically kept track of every stat of all the players at all the online tables you we're at.

  VPIP / PFR / AF / CBet / WTSD (look these up if curious)

  In their heads, the real Poker Pros weren't playing on Table 1, Table 2, and Table 14. They we're playing one game, and they we're simply trying to, over the long run, increase dollars per hour.

  Which means increasing decisions per hour.

  This is how it looked: 

  When it was their turn to bet in one of the games, the screen would light up. They would finish their decision on one table, and move to that one, and look at the "spots" relevant data, and make a quick decision to call, raise or fold, then move to the next one, and repeat for 10 + hours.

  These guys/girls are fucking insane. 

  The practical point i'm trying to make here is this

  The key skill, in any spot, is knowing what specific data is relevant in making a decision. AI agent workflows have the potential to do this, but not with a closed game like poker. 

  It will be able to do this but for managing entire companies, agencies, content farms and more, surfacing the relevant data, right when you need it to help you make +ev decisions.
- **tools_or_tags**: agentic workflows, Cursor, multitasking, HUD, T3 Code
- **external_url**: 
- **metrics_ref**: {"views":12936,"likes":111,"bookmarks":60}
- **raw_comments**:
  1. @soulonweb: multitasking isn't a layout problem, it's an attention problem. tell me which agent is stuck, not show me 10 tabs
  2. @KrrishKapoor8: Poker HUDs worked because every table boils down to fold, call, or raise, while parallel agents force you to hold five totally different mental models.
  3. @gu_xie: the sidebar breaks down once the work isn't on one machine I run T3 Code across my Mac mini, MacBook Pro, AI server and 2 ThinkPads
  4. @kris_craw: The problem is the bottle neck will always be the human's ability to remember the context to make decisions.

### [11] Matt Shumer 的多 Agent 技巧：告诉它们自己都是 omnimaths，减少它们默认互相甩活的交接
- **post_url**: https://x.com/mattshumer_/status/2137269677306806336
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-28 03:29:34+08:00
- **title**: Tell a team of agents they are all omnimaths
- **content**: |
  When you're running a team of agents, tell them they're all omnimaths.

  It goes a long way toward preventing the insane handoffs they default to.
- **tools_or_tags**: agents, multi-agent, handoff, workflow
- **external_url**: 
- **metrics_ref**: {"views":24945,"likes":173,"bookmarks":151}
- **raw_comments**:
  1. @JensenSun91: the default handoff energy is so "not my department" lol. omnimath is basically just permission to finish the job
  2. @OlanderPete: Our rule is one writer per file and a written lane for each agent, so every agent knows exactly what it owns. Do yours share files?
  3. @KNash56325: One of my agents got too confident in our shared tracker and wrote right over my bookkeeper's row. Fewer handoffs is great until two of them think they own the same line. Now each one runs its whole job and keeps its hands off a coworker's.
  4. @truechatdata: Refusing to hand off is often right. A partial attempt with no tests run leaves the next agent guessing which half is done. Better to pass back a short note: what I could not access, what I tried, and the command that failed.

### [12] 向阳乔木奋战一天，Sip 的 iOS、安卓和 iPad 客户端基本完成，并配套 Safari 与 Chrome 插件，准备完善同步后开源
- **post_url**: https://x.com/vista8/status/2137238796102254694
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-28 01:26:51+08:00
- **title**: Sip 手机版、iPad 客户端和浏览器插件开发进度
- **content**: |
  奋战整整一天！

  Sip 的手机版（iOS+安卓）、iPad 客户端开发差不多了。

  这两天再打磨下，完善 webdav 和 icloud 同步，就可以开源了。

  同时配套了 Safari  和 Chrome 插件，沉浸式 Youtube、B双语翻译，任意文章剪藏、单词收藏复习。

  可能 AI 帮开发的最全面的产品了。 https://t.co/LdY4fw9PcY

  媒体链接：https://x.com/vista8/status/2137238796102254694/photo/1 https://x.com/vista8/status/2137238796102254694/photo/2 https://x.com/vista8/status/2137238796102254694/photo/3 https://x.com/vista8/status/2137238796102254694/photo/4
- **tools_or_tags**: Sip, iOS, Android, iPad, Safari, Chrome, 剪藏
- **external_url**: 
- **metrics_ref**: {"views":3402,"likes":40,"bookmarks":26}
- **raw_comments**:
  1. @Super_Wasa_bi: 一天把 iOS、安卓和 iPad 都弄得差不多了, 这速度挺猛. 剪藏和单词复习, 手机上也能用吗?
  2. @HosonHJC: 我做内容收藏踩过的坑是：剪藏容易、回看难。给你的开源版提一个下一步：在剪藏块加一个「可复用标签」字段（提示词 / 选题 / 案例三选一），每周只按标签筛一次，比翻收藏夹快得多。
  3. @KikiGo27: 开源前把同步往狠里测一下：两台手机都断网，各改同一条笔记，再一起联网，看最后留下哪份。再试一台删、一台改。少个功能没人骂，丢一次收藏人家直接卸载。
  4. @hungxioshn84601: 播客这个界面看起来比小宇宙还舒服～

### [13] lxfater 让 Codex 把树叶做成随风动，结果桌上光斑也跟着动，用 Blender 做出 14 秒小院漫游
- **post_url**: https://x.com/lxfater/status/2136936024752410997
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-27 05:23:45+08:00
- **title**: 用 Codex 和 Blender 做 14 秒小院漫游，树叶和光斑一起动
- **content**: |
  跟 Codex 说「树叶也要随风动起来😂」

  结果连桌上的光斑都跟着动了。

  用 Blender 做了个 14 秒的小院漫游，带大家逛一圈。🍃 https://t.co/JRipL1IGc8

  媒体链接：https://x.com/lxfater/status/2136936024752410997/video/1
- **tools_or_tags**: Codex, Blender, 3D, 动画
- **external_url**: 
- **metrics_ref**: {"views":7813,"likes":78,"bookmarks":42}
- **raw_comments**:
  1. @Hugh96Mh: 桌面上跟着树叶一起晃动的斑驳光斑最见真章，这种物理级的影子联动单靠视频模型盲抽很难一直保持不穿帮，用代码在 Blender 里先锁死空间和主光源，再拿去配合画面精修确实稳得多。
  2. @wcy1635748: 树叶动起来只是第一层，光斑跟着一起动才是真的把“风”做出来了。很多场景看着静止，不是因为物体不动，而是光影没跟上。这个 14 秒小院，氛围感大半来自这点联动。
  3. @kookniess: 这小院的暖光和质感太治愈了，以前搞 3D 调一个风吹树叶带动光影的变化能折腾半天，现在一句话就能出这种物理联动效果，真离谱。
  4. @itsxudong: 树叶一晃、桌面光斑跟着轻轻碎动，这才是小院有“呼吸感”的关键。很多人只顾调模型精度，忘了风和光斑动起来才像活的场景。

### [14] Tw93 给开源 Mac 终端 Kaku 连更两个版本：Agent 图标与完成提醒、WebGPU 渲染、点击文件路径跳转编辑器，并可用 Kaku CLI 让 Agent 操作终端
- **post_url**: https://x.com/HiTw93/status/2137118531112271886
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-27 17:28:58+08:00
- **title**: Kaku 开源 Mac 终端连更两版，补上 AI Coding 适配
- **content**: |
  圣诞这几天给 Kaku 这个默认轻量易用美观的开源 Mac 终端连更了两个版本，把我平时日常跑的一些 AI Coding 适配了更好了一些，分享给大伙！

  1. 请看右上角，当你运行 Agent 的时候会出现当前是哪一个icon以及标题内容，这次对 Antigravity CLI 以及 OpenCode、Aider、Amp 等工具也适配了一下，然后 Agent 干完活等你处理的时候标签页会亮圆点提醒。

  2. WebGPU 文字渲染和 Zsh / Fish 速度也都优化了一轮，即使在刷屏输出的时候敲字也非常跟手，由于没有杂七杂八的东西，这个纯粹终端的性能我感觉非常不错！

  3. 终端里 Cmd + Click 点击带行号的文件路径，现在可以直接跳到你配置好的默认编辑器，比如 Cursor、VS Code、Zed、Xcode、JetBrains 对应的那一行。

  4. 现在有4个主题啦，之前买了苹果显示器，做了一个Pure Black 纯黑，这次有用户反馈需要一个Pure White 纯白主题也补充上了，你可以 kaku config 配置。

  5. 最有趣的是，其实 kaku 本身可以被你的 Agent 很好使用，比如 Agent 需要新开窗口执行一个指令、然后关掉，然后分屏、以及各种操作，均可以通过本身自带的 Kaku CLI 去做，可玩性不少，不过需要辛苦你告诉一下你的 Agent 记得用。

  已经在用的小伙伴直接重启更新就行，第一次用的小伙伴可以一条命令装着试试：brew install --cask kaku

  https://t.co/yKMoU24B9L

  媒体链接：https://x.com/HiTw93/status/2137118531112271886/photo/1
- **tools_or_tags**: Kaku, Mac, 终端, Antigravity CLI, OpenCode, Aider
- **external_url**: https://github.com/tw93/Kaku
- **metrics_ref**: {"views":9934,"likes":40,"bookmarks":17}
- **raw_comments**:
  1. @Dw1Qn: 圣诞连更两个版本，这执行力绝了。标签页亮圆点提醒这个太实用，省得一直切回去看
  2. @chlovelyn: 右上角能看出哪个 Agent 在跑，这个真救命…不然切来切去全靠猜
  3. @ironfeet: 可惜了，只支持 Mac。蹲一个 Linux 版
  4. @HraZbk: 你那边几个 agent 一起跑？我三个就快认不过来了

### [15] Dax 把 Blood 官网移植到新的 Blood Web 框架：纯 Blood、无手写 JavaScript，产出静态 HTML、SSR 和可 hydrate 的 islands
- **post_url**: https://x.com/thdxr/status/2137296405991436303
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-28 05:15:46+08:00
- **title**: Porting the Blood website to the new Blood web framework
- **content**: |
  i ported the blood website to our new blood web framework

  - 100% blood, no user written javascript
  - produces static html + ssr + islands that hydrate
  - 3D graphics and audio synthesis all from within blood
  - no react or any “use client” type directives

  it’s early so probably some embarrassing things in here but you can look at it: https://t.co/wF4TYUzGRL
- **tools_or_tags**: Blood, web framework, SSR, islands, open source
- **external_url**: https://github.com/anomalyco/blood/tree/dev/site
- **metrics_ref**: {"views":39125,"likes":789,"bookmarks":225}
- **raw_comments**:
  1. @thdxr: yes, this is the main trade-off. i'm getting together some measurements now but in theory it’ll match rust’s dioxsys because it’s roughly based off of it and they’ve been able to come close to matching the fastest js frameworks (solid svelte)
  2. @TheRealQAGuy: I love that the Blood website doubles as a sample project. That’s one hell of a “Hello, world” if you can hear it.
  3. @isbkch: We're going after AstroJS now aren't we
  4. @farming_labs: now compiling CSS is the moat

### [16] 独立开发者开源 3D Print Max：给 Claude Code、Codex、Cursor 用的 3D 打印 Skill 包，Astra 曾通过摄像头发现打印失败并暂停 Bambu A1
- **post_url**: https://x.com/kaenugget/status/2136719547772305654
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-26 15:03:33+08:00
- **title**: Open-source 3D Print Max skill pack for coding agents and 3D printers
- **content**: |
  open sourced the skill pack here, still wip and all feedback to improve it is welcome!! https://t.co/8EFjyqyfYu

  my 9 hour under desk drawer detached at 84% last night and turned into spaghetti while i was out having christmas dinner 😵

  THANKFULLY ASTRA on t3 code checked my tapo cam, spotted the fail at layer 880/1000, paused my bambu a1, and told me not to resume, saving me from wasting another 2hrs of filament

  if you use claude code, codex, cursor or gemini cli with a 3d printer, 3d print max is basically a ci/cd + ops skill pack for printing

  8 skills: cad, mesh checks, tolerances, slicing, bambu send, cam watch, and recovering failed plates

  easiest way to try it: paste the github link into your coding agent and tell it to install 3d print max and run the demo

  works on codex, claude code, cursor, gemini cli, copilot cli, opencode and cline, mit licensed

  媒体链接：https://x.com/kaenugget/status/2136719547772305654/photo/1 https://x.com/kaenugget/status/2136719547772305654/photo/2
- **tools_or_tags**: 3D Print Max, skill, Bambu, Codex, Claude Code, 3D printing
- **external_url**: https://github.com/kaenugget/3D-Print-Max
- **metrics_ref**: {"views":424,"likes":6,"bookmarks":0}
- **raw_comments**:
  1. @Kantorcodes: After nine hours it failed at 84%. That's a bit of a blow. Does the pack do any checks before printing?
  2. @kaenugget: hmmm yea i just added it in too so it should check for narrow base and tall prints!! and add brims if needed
  3. @Sudh16Varun: you left the printer home alone on christmas so it made itself dinner
  4. @Kantorcodes: That's a good idea. Should 3D-Print-Max be added to awesome-ai-plugins? This is the one people look at for an agent skill.

### [17] Matt Shumer 上线一个持久的赛博朋克城市，任何人都能进去建造，并称 tokens 免费
- **post_url**: https://x.com/mattshumer_/status/2137293827933458769
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-28 05:05:32+08:00
- **title**: A persistent cyberpunk city anyone can build in
- **content**: |
  Martin asked for this 19 hours ago.

  It's live.

  A massive, persistent, degenerate cyberpunk city that ANYONE can build in.

  Tokens are FREE. Go build like crazy!

  https://t.co/MSv97nVpaX https://t.co/NyTL3HPylI https://t.co/Bvb6vHsB0r

  引用 @martin_casado：
  Someone really needs to make a persistent, massive, degenerate cyberpunk world anyone can contribute to. A sprawling city that grows and get's better as the models do. Maybe keep "old neighborhoods" as a trip back to when the models weren't as good. 

  I think I'm gonna try it.

  媒体链接：https://x.com/mattshumer_/status/2137293827933458769/video/1
- **tools_or_tags**: spawn, cyberpunk, agents, world building
- **external_url**: https://www.spawn.co/@mattshumer/vice-delta@dev?join=14kmjf4w
- **metrics_ref**: {"views":23758,"likes":150,"bookmarks":82}
- **raw_comments**:
  1. @lazycatdev: free tokens + letting twitter build a city together, this is gonna turn into chaos in like 20 mins
  2. @kamron_gg: I built the body shop in the orchid basin so that it gives away real buffs you can try with your character. Free trials. (savi made the video too)
  3. @VibeCodeReview: needs to be shinier and more reflective
  4. @jsnnsa: our TOS is more creator favoring than roblox. our goal is to cultivate and support an entire new generation of game creators not take your IP

### [18] lxfater 分享 3 个免费 UI 参考库：VP0、FasterUI MCP 和 awesome-design-md，给 Claude Code 和 Cursor 补真实设计参考
- **post_url**: https://x.com/lxfater/status/2137068463021572366
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-27 14:10:01+08:00
- **title**: 3 个免费 UI 参考库，减少 AI 页面的廉价味
- **content**: |
  AI 写出来的页面总一股廉价味，真别怪模型不会写界面

  你不给它喂真实的大厂设计参考，它只能凭印象瞎拼

  分享 3 个免费的 UI 参考库，Claude Code 和 Cursor 都能直接接：

  1. 移动端界面用 VP0
  永久免费，收录了一堆真实 iOS 界面，专门做成 AI 能直接读的结构
  丢链接给 Agent，或者跑 npx vp0com add 就能还原
  https://t.co/IjIzISpibr

  2. 网页端连 FasterUI MCP
  把 85 个一线网站拆成 1371 个分区，字体、配色、间距全量好了
  自带免费 MCP，登录就能让 AI 按需搜布局
  https://t.co/Au7QHppyXb

  3. 懒得配 MCP 用 awesome-design-md
  GitHub 14.6 万星，收录了 Apple、Linear 等 134 个大厂的 DESIGN.md
  挑一份扔进项目根目录，写出来的界面质感直接拉满！
  https://t.co/o9SGrVp9sc

  全免费，先收着备用
- **tools_or_tags**: VP0, FasterUI, awesome-design-md, Claude Code, Cursor, UI
- **external_url**: https://github.com/VoltAgent/awesome-design-md
- **metrics_ref**: {"views":3894,"likes":30,"bookmarks":52}
- **raw_comments**:
  1. @rT0gt5KeaXUftYv: 最反直觉的是，哪怕把 DESIGN.md 塞进根目录，AI 写到第三个页面还是会悄悄退回紫蓝渐变卡片。真管用的是同时写死「禁止清单」：禁用配色、字号上限和留白比例，比光给正面参考稳得多。这三个里你实测哪家最不容易写跑偏？
  2. @s78098ffff: 把 DESIGN.md 放进项目根目录真的比每次贴参考图稳太多——最省心的不是第一版好看，而是后面连续迭代 10 轮需求时，间距、字号和配色不会慢慢跑偏，还能省下不少反复修正的 Token。第三个先收了。
  3. @asuan_ai: 没有设计规范的默认的模型设计审美 就跟十年前的后台模板一样一样的
  4. @wushuiwang: 我给参考图它还是爱往紫蓝渐变跑，Claude Code更怕跑一半被Anthropic封号不退款。你实测哪家最听话？

### [19] GitHubDaily 介绍本地推理引擎 Basalt：专家层可放到系统内存，支持 12 款模型，6 到 24 GB 单卡也能跑 35B 级模型
- **post_url**: https://x.com/GitHub_Daily/status/2137179219943887271
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-27 21:30:07+08:00
- **title**: Basalt 本地大模型推理引擎
- **content**: |
  在本地跑大模型，通用推理框架往往吃不满新架构特性，显存稍微吃紧就得硬降模型尺寸。

  Basalt 是一个用于优化大模型的本地推理引擎，支持独立显卡以及 DGX Spark、RTX Spark 等设备，显存放不下的专家层会自动放到系统内存里跑。

  已支持 Qwen4、DeepSeek-V4.1-Flash、Gemma 4、GLM-5.3-Flash 等 12 款模型，多款最高跑到 1M 上下文，全部能读 PDF 文档，其中 4 款还支持直接看视频。

  GitHub：https://t.co/KxZuOrAIGe

  兼容 OpenAI 和 Anthropic 两套接口，大部分模型默认开启推测解码提速，配合 1.50 到 4.00 bpw 的混合量化包，6 到 24 GB 单卡也能跑动 35B 级模型。

  自带网页对话界面和环境体检工具，缺驱动、缺运行库还是缺依赖会一行行报出修法，不用对着一堆报错满网查原因，这点挺省心。

  提供 Linux 和 Windows 现成程序包，也支持多卡并行，手里有 Blackwell 显卡或 DGX Spark 想压榨本地推理速度的，装来跑一圈挺合适。

  媒体链接：https://x.com/GitHub_Daily/status/2137179219943887271/video/1
- **tools_or_tags**: Basalt, 本地推理, MoE, 量化, GitHub
- **external_url**: https://github.com/jesdga95/basalt
- **metrics_ref**: {"views":3644,"likes":30,"bookmarks":25}
- **raw_comments**:
  1. @Sui10086: Offloading MoE experts to system RAM instead of shrinking the model is exactly the tradeoff I want on a tight-VRAM card. How much does token speed drop when half the experts spill over?
  2. @clt00_1: 专家层放到系统内存之后，速度会掉多少？如果能给出显存大小、模型和实测 tok/s，选配置时会很有参考价值。
  3. @PengAgent: 6GB单卡能碰35B这个有点夸张了，普通人最关心的其实是速度掉多少。专家层甩到系统内存后，日常聊天还卡不卡？

### [20] sitin 介绍 context-mode：把编程 Agent 的大段工具输出留在本机 SQLite，只把需要的片段送回上下文
- **post_url**: https://x.com/sitinme/status/2137171652001570942
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-27 21:00:03+08:00
- **title**: context-mode：别让工具输出把编程 Agent 的上下文塞满
- **content**: |
  写代码的 Agent，最贵的资源是上下文。

  读一个文件、跑一遍测试、curl 一个接口，输出不管有用没用，整段都往窗口里塞。几次大读取下来窗口就满了，触发压缩，Agent 转头忘了刚才改到哪一步。

  context-mode 就是冲着这件事来的，一个免费、本地运行的插件，Claude Code、Codex、Gemini CLI、Qwen Code、OpenCode、Copilot CLI 等 11 个编程 Agent 都能装。

  做法很直接：工具输出别进上下文，完整内容留在本机的 SQLite 里，Agent 要哪一段，再把哪一段给它。

  媒体链接：https://x.com/sitinme/status/2137171652001570942/photo/1
- **tools_or_tags**: context-mode, MCP, Claude Code, Codex, 上下文
- **external_url**: https://github.com/mksglu/context-mode
- **metrics_ref**: {"views":610,"likes":3,"bookmarks":2}
- **raw_comments**:
  1. @dasearth666: 上下文确实是 Agent 最贵的资源，贵在它一满就忘事。工具输出先落本地、要哪段取哪段，这个思路对企业场景也成立：原始记录全留档，进窗口的只留结论。想问一句，压缩之后取回的片段，怎么保证不丢关键约束？
  2. @Forest_isle: 拦大输出这事就该交给 hook，写进 prompt 迟早漏。
  3. @GrubDevAI: 上下文被测试日志塞满这事太真实了，我的 Agent 压缩完连自己改过哪个文件都得重新翻。原文留本地、只回答案，这个分工对路。
  4. @sitinme: 跟把历史消息摘要一下的思路比，context-mode 赢在不丢原文：进上下文的是答案，全文一直躺在本地库里，随时能搜回来。代价是多一个本地进程和一个数据库文件。项目地址：https://github.com/mksglu/context-mode

### [21] hsianghui 介绍开源物理引擎 Physika：面向 AI Agent，从 Blender 起步，覆盖布料、软体、刚体、破碎、烟雾、液体、粒子和毛发
- **post_url**: https://x.com/hsianghui/status/2137315722795921797
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-28 06:32:32+08:00
- **title**: Physika: an open-source physics engine for AI agents
- **content**: |
  Physika is an open-source physics engine for AI agents, starting in Blender. Cloth, soft bodies, rigid bodies, fracture, smoke, liquids, particles and hair. Bake it in your scene or script it in Python, then export to USD, Alembic, glTF or VAT.

  https://t.co/lLisXD6Hyr
- **tools_or_tags**: Physika, Blender, physics, AI agents, open source
- **external_url**: https://github.com/voyager-so/physika
- **metrics_ref**: {"views":344,"likes":11,"bookmarks":14}
- **raw_comments**:
  1. @hnhosaru: cloth, fracture and smoke all in one Blender tool is wild, usually that's three separate addons. the USD export is the part that'd actually get me to try it

### [22] Matt Shumer 问大家的 Agent 是不是也把自己逼疯了，评论区开始讲过度积极和互相抢活
- **post_url**: https://x.com/mattshumer_/status/2137229734690103449
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-28 00:50:51+08:00
- **title**: Anyone else's agents driving them insane?
- **content**: |
  Anyone else's agents driving them fucking insane?
- **tools_or_tags**: agents, workflow, discussion
- **external_url**: 
- **metrics_ref**: {"views":52192,"likes":192,"bookmarks":5}
- **raw_comments**:
  1. @alliekmiller: Opus 4.6 is painfully overeager. Painfully. “was also silly”
  2. @iamankush31: conflicting instruction files are the worst kind of bug. nothing crashes, the agent just picks one and sounds sure about it
  3. @Robertg761_: Don't be like me and have 5 different agent services all doing the same shit cause then the notifications never stop
  4. @Tobias_AI_: No, mine are good boyz.

### [23] aapakari 说卡住的高投入编码 Agent 最多给 1 小时，没进展就接手，并问大家什么时候停止等待
- **post_url**: https://x.com/aapakari/status/2137242606883238286
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-28 01:42:00+08:00
- **title**: When do you pull the plug on a stuck coding agent?
- **content**: |
  I give a stuck high-effort coding agent 1 hour max.

  If nothing happens, I kill it and take over. When do you pull the plug?
- **tools_or_tags**: coding agent, timeout, workflow, discussion
- **external_url**: 
- **metrics_ref**: {"views":513,"likes":8,"bookmarks":0}
- **raw_comments**:
  1. @avlihachev: 10 minutes, by timeout. my health agent runs its jobs one at a time, so one hung Claude process blocks everything behind it.
  2. @mikedotai: Most stuck agents are stuck in the first 10 minutes. The rest is just thrashing on the same error. Watch the diff, not the clock.
  3. @madebyshashank: when it starts fixing the same thing twice
  4. @AIFlow_ML: Way before 1 hour. Two identical test loops and I reset context.

### [24] 开发者追问：开源模型写代码已经很猛，每月 200 刀订阅 Claude、ChatGPT 或 Cursor 到底值在哪，退订后又续上的人卡在哪
- **post_url**: https://x.com/linxuKieran/status/2137329932560978396
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-28 07:29:00+08:00
- **title**: 每月 200 刀订阅写代码，到底值在哪儿？
- **content**: |
  我能问个蠢问题吗？

  现在每个月还在花 200 刀用 Claude、ChatGPT 或者 Cursor 写代码��兄弟，这 200 刀到底值在哪儿？

  DeepSeek V4.1 Flash 开源了。
  Kimi K3.1 Pro 开源了。
  Qwen3.8-27B 开源了。
  MiniMax M4 也快了。

  而且这几个写代码的能力一个比一个猛。

  就算嫌本地部署麻烦，直接拿这 200 刀去充国产模型的 API，难道还不够用吗？

  尤其想听听那些退了订阅，换成国产模型，折腾几天又默默把 200 刀续上的兄弟。

  到底是哪个环节把你们逼回去了？🤔
- **tools_or_tags**: Claude, ChatGPT, Cursor, DeepSeek, 订阅, 讨论
- **external_url**: 
- **metrics_ref**: {"views":103,"likes":3,"bookmarks":0}
- **raw_comments**:
  1. @catcard01: 单看跑分确实追挺近了，把人逼回去的往往是长上下文连着改多文件时更稳，外加包月不用每发一条都心疼 token 账单。
  2. @kei_to_tab: 正直、モデル名がどれも耳馴染みなくてついていけてない
  3. @LIYUNLONG1111: 😡这是真的吗？ @grok 这也太疯狂了。

### [25] 有人想把 Muse、ChatGPT 和 Claude 串成一套工作流，分别负责执行、思考和整理，但还没找到合适的整合方式
- **post_url**: https://x.com/liu123666666/status/2137104449432883622
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-27 16:33:00+08:00
- **title**: 有没有人已经把 Muse、ChatGPT 和 Claude 串成一套完整工作流？
- **content**: |
  有没有人已经把 Muse，ChatGPT和 Claude串成一套完整的 AI 工作流了？

  最近一直想折腾这件事，让三个模型各自发挥优势完成任务！
  GPT 负责思考，Claude 负责整理优化，Muse 负责执行

  但自己摸索了半天，始终没找到合适的整合方式！

  尤其是 Muse，审美这块还是有点让人头疼

  有没有大佬来上上课呀！
- **tools_or_tags**: Muse, ChatGPT, Claude, 工作流, 讨论
- **external_url**: 
- **metrics_ref**: {"views":453,"likes":11,"bookmarks":1}
- **raw_comments**:
  1. @Betaer: 三个串起来，交接损耗先吃掉一半。分工想得美，格式对齐才是真正的活。
  2. @ConnorYaogege: 审美这块可以先让 Muse 只做一屏。把你挑中的那版截个图，交给 Claude 反推字号、留白和配色，后面几页就拿这张图和这份清单一起给 Muse。
  3. @feishutoday: gpt思考muse执行😱，不如反过来吧
  4. @Jesszzz69: 分工挺清楚的呀，就是审美这块真得挑着来，你现在卡在衔接哪一步了
