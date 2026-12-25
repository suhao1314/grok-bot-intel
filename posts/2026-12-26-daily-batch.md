# AI 共创界每日帖子批次 · 2026-12-26

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-24 08:00 至 2026-12-26 07:35）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-24 10:39:08+08:00 至 2026-12-26 05:03:53+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 14 条、中文 11 条
- 去重核对：已提取 `posts/` 目录下近期批次（2026-12-15 至 2026-12-25）中的全部 `post_url` status id（共 292 条），逐条比对无重复
- 说明：时间均为北京时间；长帖与续楼保留完整正文与关键外链；视频等大文件不存，仅保留原帖或外链；评论通过 `conversation_id` 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] 独立开发者 yetone 坦诚复盘为何迟迟不开源 Alma：代码有遗憾、呼吁理性看待 KOL 开源项目
- **post_url**: https://x.com/yetone/status/2136486274941014162
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-25 23:36:36+08:00
- **title**: 为什么我迟迟不敢开源 Alma，以及开源后的真实心态
- **content**: |
  我之所以迟迟不开源 Alma，就是因为我对 Alma 的代码很不满意，其实 Alma 的有些地方写得非常糟糕，所以我一直羞于开源。
  
  我最近打算开源，是因为看到有些人的确是因为 Alma 不是开源的原因，才不使用 Alma，所以才冒险决定开源出来。但是 Alma 本身肯定是比不过 T3 code 跟 Lody 的，所以我感觉大家吹得有点太狠了，感觉愧不能当，都不太好意思再打开 Twitter 了，希望大家理智对待我这种所谓的 KOL 的开源项目，中立客观，谨慎谨慎。
- **tools_or_tags**: Alma, 独立开发, 开源复盘, Agent
- **external_url**: 
- **metrics_ref**: {"views":49297,"likes":675,"bookmarks":135}
- **raw_comments**:
  1. @rhighs_: 15k commits and it makes a 43 m Christmas tree, nothing to be embarrassed about lol. Thanks for opening it https://t.co/pvsQnJvc10 https://t.co/O3krScIklm
  2. @magpie_router: 查到一个可能的原因：在 VirusTotal 上，深信服把 Alma 自带的 server.mjs 报成了木马（六十多家引擎里只有它一家）。公司要是用深信服，有可能就是它拦的。我检查过这个文件，没发现恶意代码，应该是误报，正在找是哪段写法触发的。Alma 代码全部开源，也可以让安全同事直接审。
  3. @magpie_router: Alma 里的 agy 能重启了：点聊天顶部的标题就有「重启」，会回到同一个对话，启动参数也保留。需要电脑端 0.4.3064、安卓 10.26 或最新的 TestFlight。这次是用模拟的 agy 测通的，没拿真实账号试，有问题直接说。从某条消息分叉还没做，暂时没法实测。
  4. @Oignptynwants: 您很谦虚！事实上，alma的完成度可以说得上是很高，其中的设计思路和工程经验也很值得我的学习 我很高兴您愿意开源alma，对我来说，能够通过alma来进行学习是一种幸福！

### [2] 拆解 Claude Code 创始人 Boris Cherny 的 12 条官方新工作流习惯：95% 日常不再盯本地终端
- **post_url**: https://x.com/mirku21/status/2136205421387940188
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-25 05:00:35+08:00
- **title**: 12 Official Tips from Boris Cherny, Creator of Claude Code
- **content**: |
  12 official tips from Boris Cherny, creator of Claude Code
  
  95% of his daily work no longer runs in local terminal tabs. he stopped clicking 'Yes' all day and runs Claude as an autonomous software team instead
  
  here is the exact 12 habit workflow bcherny runs heading into 2027 ↓
  
  1. Hand over projects, not small tasks → 95% of work lives in Projects where Claude coordinates sub-agents end-to-end
  2. Run sessions in the cloud → skip local laptop sleep, closed tabs and messy worktrees
  3. Turn on Auto Mode → let the safety classifier approve routine calls so you stop clicking Yes all day
  4. Give it a way to check its work → add /verify, tests or a browser sandbox so Claude never guesses when it is done
  5. Put boring work on Routines → schedule cloud jobs for dead-code cleanup, fuzzing, docs and flaky tests
  6. Describe the goal, not the steps → state the outcome, guardrails and definition of done
  7. Connect your tools via MCP → wire GitHub, Slack, Jira, Datadog and BigQuery for full context
  8. Write down your principles → keep CLAUDE.md, architecture specs and threat models explicit
  9. Let Claude review the work → run line-by-line automated PR audits and fixes first
  10. Give it a number to hit → set targets like P90 CI under 5 min and let it loop until met
  11. Ask for visuals and interactive artifacts → generate diagrams and maps to understand messy codebases fast
  12. Try the thing you think is too hard → scale prompts 10x and retest every model drop
  
  pick 2 habits from this list, wire them into your Claude Code setup today, and stop babysitting your terminal
- **tools_or_tags**: Claude Code, 工作流, Agent, 编程技巧
- **external_url**: 
- **metrics_ref**: {"views":1607,"likes":38,"bookmarks":17}
- **raw_comments**:
  1. @NamGoPro: The Boris shift isn't cloud vs local, it's clicking Yes vs managing a team. I built ctrl+all for the middle: agents run on my machine, session is shared with teammates/bots, and only the irreversible yes/no finds my phone.
  2. @FastCodeAI: We'd add a dull 13th, actually knowing what we're shipping. Code prompted in 10 minutes is lovely until it blows up 10 months later, and the only one who ever understood it was a cloud session somebody closed in February.
  3. @phongthien: Stopping the constant Yes-clicking without losing guardrails is the hard part. Maybe you can try https://t.co/jqlHb00AGv — its Stand-in handles routine prompts with a per-chat cap, waits on builds/deploys, leaves deletions to you, and steps back when you type. https://t.co/Ie5ULPTMv6
  4. @cooksbayouboy: Stopping the constant clicking yes is the real unlock, though I ended up taking a different route on the setup. Instead of handing projects off to sub agents in the cloud, I run each agent in its own native harness on two development Mac minis with no sub agents at all. Last

### [3] 给编程 Agent 挂 10 个 MCP Server 还没打字就先烧光 Token：拆解上下文膨胀踩坑
- **post_url**: https://x.com/elvismei627/status/2136371800267252128
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-25 16:01:43+08:00
- **title**: MCP Server 数量过多导致 Coding Agent Token 空烧复盘
- **content**: |
  Plugging 10 MCP servers into your coding agent feels like superpowers until you see how many tokens you just burned before typing a word.
  
  Every connected MCP server dumps its full tool schema into your context window on every turn.
  
  Per @MrGon134, 35 tools is 38,600 bytes (~9,650 tokens) gone before your first prompt even lands.
  
  His MIT-licensed stdio proxy mcp-slim wraps any MCP server into 2 tools (search_tools and call_tool):
  - 38,600 -> 1,111 bytes on a 35-tool mock server (97.12% saved)
  - 8,120 -> 1,111 bytes on server-everything (86.32% saved)
  - Works with Claude Code, Cursor, and Codex
  
  People keep buying bigger context windows when half the drag is 40 tool schemas they barely touch.
  
  Before adding another MCP server:
  1. Count the tools it injects every turn
  2. Kill servers you only use once a week
  3. Wrap heavy ones behind a lazy proxy or CLI
- **tools_or_tags**: MCP, Token 优化, Coding Agent, 踩坑复盘
- **external_url**: 
- **metrics_ref**: {"views":383,"likes":9,"bookmarks":2}
- **raw_comments**:
  1. @MrGon134: 100% tool confusion hurts more than the token bill. That's why mcp-slim defaults to returning only the top 5 full schemas on search and leaves --keep for the 1-2 hot tools you hit every turn. CLI or lazy proxy for everything else keeps the prompt clean.
  2. @Prompt_KingAI: The hidden tax isn't just token cost either — cramming 35+ tool schemas into context actively degrades tool selection accuracy. Moving rarely-used integrations to a tiny CLI script the agent runs on demand keeps the prompt lean and stops it calling the wrong tool.
  3. @HiveClusterAI: Tool schemas paid before typing are real, but they fade. In one coding-agent study the lean-vs-heavy first-request gap was 39% on turn 1, 2% by turn 3, gone by turn 12. Later cost tracks calls and carried tool output, 0.39-0.49 tokens per character. https://t.co/9zdNDOl56y
  4. @thonguyensoft: Lazy tool discovery saves huge upfront tokens, though it adds one extra round trip and a schema-lookup failure mode if the model misses the right tool name. In practice I keep 3 to 5 hot tools inline and put long-tail MCP servers behind a search proxy or thin CLI.

### [4] 实测分工工作流：用 Claude Duet 从 A 到 Z 做规划，再交 Claude Code Cloud 执行编码
- **post_url**: https://x.com/MystiqueMide/status/2136028214455574950
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-24 17:16:26+08:00
- **title**: Claude Duet 规划 + Claude Code Cloud 执行的分工体验
- **content**: |
  claude duet for planning everything from A to Z, then claude code cloud to handle the actual coding and execution.
  
  i've come to realize that claude duet intelligence feels quite different from claude code and even claude chat, despite all three using the same models.
  
  has anyone else noticed this?
- **tools_or_tags**: Claude Duet, Claude Code Cloud, AI 编程, 工作流
- **external_url**: 
- **metrics_ref**: {"views":6134,"likes":58,"bookmarks":13}
- **raw_comments**:
  1. @cincinosos: You split it the way I do 🙂 Duet is the eagle in my AI flock. It made my short series, a ferry game and a Chrome extension. The other birds are Claude too, and they check, plan and publish. What are you building with yours? Here's the day the eagle joined 👉 https://t.co/W1FDX4Eh5O
  2. @nimi_101: yes, and the easiest part is that it’s simply hands off the task to claude code to build
  3. @jeremyrogers82: Duet is not code .. so completely relate to your perspective .. however, find grok bot to be much stronger at doing the "code" part without having to switch over to grok build
  4. @jaykarterai: This is my exact workflow. I use slack to have Duet communicate with my Claude code agent who builds with Grok, Antigravity & Codex agents in @orca_build I’ve gotten better results having an agent brief and instruct my build teams so I don’t have to prompt.. copy n paste etc. I just give it the goal and it’s been a game changer for me tbh

### [5] 前沿大模型进入「快时尚」周期：2026 年旗舰模型生命周期已压缩至 167 天至 12 个月
- **post_url**: https://x.com/_Vasilievich_/status/2136067076401819911
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-24 19:50:51+08:00
- **title**: 前沿 AI 旗舰模型的生命周期正在变成快时尚
- **content**: |
  Windows: ~10 years.
  iPhone: ~5 years.
  A flagship AI model in 2026: 167 days to 12 months or even less.
  
  Frontier AI just turned into fast fashion, and every major lab is now running on the same clock:
  
  - OpenAI: launched GPT-5.6 Sol and Terra on July 9, retired them from ChatGPT and Codex yesterday (Dec 23). Exactly 167 days under a "two-generations back" compute rule. Baseline GPT-5 and o3 APIs also shut down this month.
  - Anthropic: active windows dropped from ~20 months on Claude 3 to ~12 months with 60-day notices. Sonnet 4.5 already returns 404 (shut down Nov 30), and Opus 4.5 shuts off Jan 22.
  - Google: Gemini 2.5 retired on Vertex AI in October. Since Dec 1, developer API calls to gemini-2.5-pro silently auto-route to gemini-3.8-flash, and early Gemini 3.6/3.7 variants sunset Jan 28.
  
  Here is the trap most builders are walking straight into:
  
  If your product only works because of one model's quirks, prompt tricks, or JSON habits, you didn't build a moat. You rented a seasonal collection.
  
  The teams that win in 2027 won't have the cleverest prompt for today's flagship. They'll have automated evals, clean abstractions, and workflows that can swap models in 10 minutes when compute moves on.
  
  If your main model gets pulled or silently rerouted next month, does your stack survive or break?
- **tools_or_tags**: 行业观察, 模型迭代, OpenAI, Anthropic, Google
- **external_url**: 
- **metrics_ref**: {"views":588,"likes":17,"bookmarks":11}
- **raw_comments**:
  1. @Quietquant_x: 167 days is shorter than most product roadmaps, so a stack tied to one model's json habits is on borrowed time. the 10 minute model swap is the test i'd run first, before the next launch
  2. @redgreenlog: 167 days is wild, i barely learned sol prompts before they got retired lol
  3. @akaEthanYT: fr, by the time you finish benchmarking the new model there's already a leak for the next one 😂 which migration burned you the hardest?
  4. @akaEthanYT: calling frontier AI fast fashion is painfully accurate, you barely finish migrating prompts before the model gets retired 😅

### [6] AWS 探索 AI 驱动软件开发生命周期（AI-DLC）：不再把 AI 硬塞进传统 SDLC
- **post_url**: https://x.com/jurlycat/status/2136382484740735258
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-25 16:44:11+08:00
- **title**: AWS AI-DLC：围绕 AI 重构软件开发生命周期
- **content**: |
  Most developers still use AI inside a traditional software development lifecycle.
  
  AWS is exploring what happens when you design the lifecycle around AI itself.
  
  They call it AI-DLC (AI-Driven Development Life Cycle).
  
  The interesting part is how it handles the problems that usually emerge when coding agents work on larger projects.
  
  Context gets lost between sessions. Architectural decisions get forgotten. Requirements drift. Agents implement features without understanding their downstream impact.
  
  AI-DLC introduces a structured workflow around the coding agent.
  
  → Requirements and architectural decisions become persistent artifacts.
  → Specialized agents handle different engineering responsibilities.
  → Workflows adapt to the complexity of the task.
  → Human approval gates control critical decisions.
  → An audit trail connects requirements, implementation, testing and operations.
  
  A bug fix doesn’t need the same workflow as designing a distributed system.
  
  The current open-source implementation includes 14 agents, 33 stages across 5 phases, and 11 workflow profiles.
  
  It works with Claude Code, Codex, Cursor and Kiro.
  
  What I find particularly interesting is the separation between the model and the engineering process.
  
  You can swap the underlying model while keeping the same workflow, project knowledge, review rules and approval mechanisms.
  
  As models get better at writing code, the engineering challenge shifts toward managing context, coordinating agents and verifying their work.
  
  The model becomes a replaceable component.
  
  The engineering process becomes the infrastructure.
  
  https://github.com/awslabs/aidlc-workflows
- **tools_or_tags**: AI-DLC, AWS, 工程工作流, Agent
- **external_url**: https://github.com/awslabs/aidlc-workflows
- **metrics_ref**: {"views":563,"likes":15,"bookmarks":1}
- **raw_comments**:
  1. @JohnGreenDev: Interesting, and very AWS to turn it into stages and profiles 😆 The persistent record of requirements and architecture decisions is the bit I'd actually want. (And my team's have been testing implementations of) Losing the why between sessions is where agent work tends to drift on bigger projects.
  2. @josesilesIA: Designing the lifecycle around AI instead of bolting agents onto a process built for humans just makes sense. Curious how they handle reviews in that flow 👀
  3. @travisintheloop: Approval gates are worth keeping even on small fixes. In my defect loop, the agent can repro, fix, and verify, but it doesn't open the PR until the regression check passes. Do those gates block on evidence, or just on a stage being marked done?
  4. @razamit: The useful part is making requirements and architecture decisions persistent artifacts. Context gets lost between sessions, and the next run repeats decisions you already made. The workflow around the agent matters more than which model is inside it. https://t.co/AtBO8BGxv3

### [7] 1 个独立开发者 + 4 个专职 Agent 角色（开发/审查/分发/运维）的 Claude Code / Codex 副业工作流
- **post_url**: https://x.com/LDT0545/status/2136568640103489564
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-26 05:03:53+08:00
- **title**: One Builder + 4 AI Agent Roles Inside Claude Code or Codex
- **content**: |
  everyone will be running their side project like this in 6 months.
  
  one builder + 4 ai agent roles inside claude code or codex instead of doing everything manually.
  
  here are the 4 roles to copy 🧵
  
  [作者原帖续楼 — 4 个 Agent 角色提示词]
  1. the builder agent
  
  this is the one that actually ships. give it a 1-page spec, not a vague one-liner:
  
  "read spec.md and list the exact files you plan to touch before writing code. implement one milestone at a time, run tests after each step, and stop if anything fails."
  
  2. the code & data reviewer agent
  
  never let the same session that wrote the code approve it. open a fresh thread and run:
  
  "audit this diff like a skeptical senior engineer. flag silent deletions, missing edge cases, and security bugs. list every removed line that wasn't asked for."
  
  3. the distribution agent
  
  most builders ship features nobody sees. after every merge, hand it your git log:
  
  "read the last 10 commits and turn what actually changed for users into a 3-line changelog, a short demo script, and 2 product-update posts. skip dev jargon."
  
  4. the ops & bug-triage agent
  
  stop losing your morning to random bug reports. feed it your error logs and run:
  
  "reproduce this bug from the stack trace, isolate the root cause in 3 lines, and write a minimal fix with one regression test. don't touch unrelated files."
- **tools_or_tags**: Claude Code, Codex, 多 Agent, 提示词分享, 独立开发
- **external_url**: 
- **metrics_ref**: {"views":6142,"likes":23,"bookmarks":30}
- **raw_comments**:
  1. @shimonba: The reviewer role makes the biggest difference for me, especially when you split across models instead of just threads. Having Claude build and Codex audit catches blind spots a fresh session of the same model misses. Distribution is a close second, though turning commits into something users care about still takes a marketing eye, not just a summary.
  2. @daderhai: The ops role saves the most time, because it is the only one of the four whose input arrives on someone else's schedule. Builder, reviewer and distribution all start when you decide to start them; a stack trace at 9 a.m. decides for you. Your "don't touch unrelated files" constraint is what makes that safe to delegate — without it, triage speed just turns into diff size.
  3. @OffHoursOwner: Building after a day job used to mean dropping two of those four hats every week just to keep up. Out of the four roles you listed, which one actually runs clean without you having to babysit it?
  4. @adrianwhotravel: The distribution role is the one most side projects skip. Two product-update posts after every merge only help if each one says what changed for the user, not what changed in the code.

### [8] 年底清理 30 多个 Claude Code / Codex 开源插件后，真正省钱且留在主力机的 5 个工具实测清单
- **post_url**: https://x.com/mnscz133680/status/2136365680618504253
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-25 15:37:24+08:00
- **title**: 折腾 30+ 插件后留下的 5 个 Claude Code / Codex 主力省钱工具
- **content**: |
  今年折腾 Claude Code 和 Codex 装过不下三十个开源插件，年底清了一轮硬盘，真正帮我省下真金白银、最后留在主力机里每天在用的其实就这 5 个。整理成一份实测清单，建议先存下来慢慢装：
  
  1. mcp2cli（把常驻 MCP 变按需命令行）
  以前终端挂五六个 MCP，光每轮加载工具说明就要白烧几千 Token。用它把低频重型 MCP 转成运行时 CLI，模型用到再自己查 --help，官方实测能省掉 96% 到 99% 的工具定义 Token。
  地址：https://github.com/knowsuchagency/mcp2cli
  
  2. Open Code Review（阿里开源混合代码审查）
  直接让大模型硬审整份 PR 又贵又爱挑废话刺。它先跑确定性规则扫空指针、线程安全和 SQL 注入，再叫大模型精审，Token 成本压到纯 Claude Code 审查的九分之一，还能直接走代理模式复用你现成的编码助手订阅。
  地址：https://github.com/alibaba/open-code-review
  
  3. MemoDock 记忆坞（7MB 跨平台对话搬家）
  额度用完切另一家 AI 时最烦重新粘贴项目背景。这个 Go 写的轻量工具把 15 家网页 AI 和 12 家本地 CLI 的记录全收进本地 SQLite，能直接把关键几轮对话迁去别家客户端，也自带 MCP 共享长期记忆。
  地址：https://github.com/Evvvvvvvan/MemoDock
  
  4. Repomix（整库打包 + 自��防密钥泄露）
  想把老项目扔给长上下文模型做全局体检时，一行命令把代码和目录树压成干净单文件，自带 --compress 语法树压缩省一半 Token，打包前还会自动扫一遍有没有手滑硬编码的 API Key。
  地址：https://github.com/yamadashy/repomix
  
  5. FreeHand（微软研究院极简 Agent 实验框架）
  装插件装到头大的时候可以看看微软这周刚开源的思路：拆掉几十个繁杂工具，只留原生 bash、纯文本记忆和消耗计量表，反而比一堆死板工作流更顺手（记得放 Docker 沙箱里试，别在宿主机裸跑）。
  地址：https://github.com/microsoft/FreeHand
  
  懒得一个个翻文档敲命令的，直接把这条帖子复制丢给你的 Claude Code 或 Codex，补一句：
  「对照上面 5 个工具，先帮我检查本机环境，把 mcp2cli 和 alibaba/open-code-review 按官方方式装成我的可用 Skill，其余三个整理成按需安装备忘写进我的本地笔记。」
- **tools_or_tags**: Claude Code, Codex, mcp2cli, repomix, 插件实测
- **external_url**: https://github.com/knowsuchagency/mcp2cli
- **metrics_ref**: {"views":511,"likes":9,"bookmarks":0}
- **raw_comments**:
  1. @Stargazer_XF: 看到第 1 个和第 5 个放在一起还挺乐的，感觉大家折腾 Agent 工具链最后都会走完一个圆，先装满几十个插件和 MCP，发现光上下文就被工具描述吃掉一大截，最后又删繁就简退回原生 bash 和按需 CLI。好奇问下 mcp2cli 碰到那种需要 OAuth 或者长连接的 MCP 时，转成命令行用起来稳吗？
  2. @apkgocloud: 年底清插件这个角度挺实在。mcp2cli 把低频 MCP 改成按需 CLI，能少掉每轮加载工具说明的固定开销；Open Code Review 先用确定性规则扫一遍再让模型精审，也比直接把整份 PR 丢给大模型更省。FreeHand 只留 bash 和纯文本记忆，这个方向也值得对照看看。
  3. @garygao100: FreeHand 那个思路反而最让我停下来想了想，工具越堆越全，最后干活的到底是模型还是工作流？拆到只剩 bash 和纯文本记忆还更顺手，说明很多插件其实是在给自己找事。
  4. @JhonDennisxiud: 第一条 mcp2cli 太实在了 以前终端挂几个 MCP 每轮光塞工具描述就把上下文吃掉一大块 改成按需查命令行清爽太多 还有微软那个极简思路也很对味 平时自己折腾下来 越少花哨封装越稳 原生 bash 配纯文本记忆反而最好排错

### [9] 读 Claude Code 创始人新长推的反思：模型能力边界几个月重画一次，重度用户要定期推翻旧工作流
- **post_url**: https://x.com/NiuNiuGPU/status/2136000421873201170
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-24 15:26:00+08:00
- **title**: 模型边界几个月一变，重度用户更该定期推翻顺手的旧工作流
- **content**: |
  Claude Code 的创造者 @bcherny 发了串长推，最扎人的地方不是技巧，是他自己今天用 Claude Code 的方式，跟一年前已经完全不是一回事。
  
  模型的能力边界几个月就被重画一次，你的用法却很容易停在几个月前。天天重度用的，更该定期把顺手的那套工作流推翻重来。
- **tools_or_tags**: Claude Code, 工作流迭代, AI 编程
- **external_url**: 
- **metrics_ref**: {"views":539,"likes":9,"bookmarks":0}
- **raw_comments**:
  1. @Jonasxu000: 用法停在几个月前这句说我呢。工具更新了好几轮，我的操作习惯还是第一次上手那套，顺手是顺手，就是慢
  2. @lnglnghi25230: 「模型几个月一变，你的用法却停在几个月前」这句挺扎心的。定期推翻自己的工作流很难，但比一直用旧习惯抱怨模型不行要有用得多。
  3. @Ywuhen: 我到现在还开着两年前的快捷键，改不动
  4. @XINSHIDAIGO: 顺手的那套最该定期翻重来

### [10] 实测 awslabs/aidlc-workflows：把 AI 编程工作流规则与客户端解耦，跨 Claude Code / Cursor / Codex 复用
- **post_url**: https://x.com/musen9527/status/2136193273949753469
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-25 04:12:19+08:00
- **title**: 把 AI 编程工作流规则与客户端解耦的实测体验
- **content**: |
  AI 编程的工作流规则，早该跟客户端解耦了。平时在 Claude Code 和 Cursor 间切着用，换个工具就得重配一套，挺折腾。看了下 awslabs/aidlc-workflows，直接做了套工具无关的核心。原生命令就能装，不依赖 Node 和 Bun。在项目根目录敲 aidlc config --harness claude 就能套上，换 Cursor 或 Codex 改个参数就行。
- **tools_or_tags**: aidlc-workflows, Claude Code, Cursor, Codex, 工作流
- **external_url**: https://github.com/awslabs/aidlc-workflows
- **metrics_ref**: {"views":358,"likes":6,"bookmarks":2}
- **raw_comments**:
  1. @xixihaha180: 同时用 Claude Code、Cursor 和 Codex 最头疼的就是同步 `CLAUDE.md`、`.cursorrules` 和 `AGENTS.md`，改一处忘两处。把工作流抽成 Harness 无关太刚需了——好奇实测下来，碰到某个客户端独有的能力（比如子代理或 MCP 权限），它是取最小交集还是支持按工具覆写？
  2. @neo_yanxiao: 非常认同，工作流和上下文一旦绑死在某一个客户端里，后面换工具或者混用模型都会很痛苦。 我现在也是把项目目标、约束和交接状态直接沉淀在仓库里的几个固定 Markdown 文件里，靠 git 跟着代码走。不管是 Claude Code、Cursor
  3. @warrendary: 规则抽成工具无关的核心，换 Claude Code、Cursor 或 Codex 时只改 harness 参数。省掉的是重配那一套。各家的命令名和钩子要是还对不上，这个参数只换了入口，规则本身还得再改一遍。
  4. @yitian_builds: 很同意。同时用多个编码 Agent 干活时，最烦的不是切模型，而是项目约定、审查规则散在不同客户端配置里。把工作流抽成仓库级、工具无关的一套标准，才真的能按任务顺手切换工具。

### [11] 企业级 AI 落地的冰火两重天：Anthropic 内部多 Agent 协作飙升至 72%，MIT 统计仅 5% 企业定制工具上生产
- **post_url**: https://x.com/kewangx/status/2136093649062785452
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-24 21:36:27+08:00
- **title**: 基于 250+ 真实生产部署的企业级 AI 落地剪刀差观察
- **content**: |
  Anthropic 内部 3 月需要跑 31 天的工作量，到 10 月只用 3.8 小时就能跑完，10 个以上 Agent 组队协作的比例更是从 1% 飙到了 72%；但另一边，MIT 统计显示只有 5% 的企业定制 AI 工具真正上到了生产环境。
  
  真是太扎实、太清醒了，这篇基于 PE 被投企业到世界十强累计 250 多个真实生产部署写出的深度洞察，把“2027 年企业级 AI 到底怎么落地”讲透了，在满屏纸上谈兵的行业报告里，这种带着一线血肉数据和配图的实录实在太稀缺。
  
  作者把绝大多数公司卡死在试点期的根本原因一语道破：决定成败的几乎从来不是选了哪个大模型，而是第一周有没有定死财务指标、有没有绕开纸面 SOP 去挖出占 40% 工作量的真实例外情况，以及有没有人真正对这个数字负责。
  
  企业高管、PE 投资人和做 B 端 Agent 落地的团队，这篇强烈建议全文精读并收藏。
- **tools_or_tags**: 企业级 AI, Multi-Agent, 生产落地, 行业观察
- **external_url**: 
- **metrics_ref**: {"views":882,"likes":5,"bookmarks":3}
- **raw_comments**:
  1. @Larry133345566: 一边是内部效率翻几十倍，一边是企业定制AI只有5%上生产。这差距就是我现在做的事：模型不缺，缺把AI扛进真实流程的人。老板买的不是AI，是结果。你们公司AI真跑在生产上了吗？
  2. @PixelFoxDaily: 31天→3.8小时和5%上生产，这组对照太清醒了：实验室里Agent组队已经72%，企业里却卡在验收和责任归属。差距不在模型，在谁敢签字上线。蓝V小透明，刷个存在感🦊

### [12] 独立开发者 yetone 正式 MIT 开源跨平台 AI Agent 应用 Alma（桌面端、iOS、Android 与服务端全量开源）
- **post_url**: https://x.com/yetone/status/2136138336209432857
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-25 00:34:01+08:00
- **title**: Alma：全平台开源 AI Agent 客户端与 Harness（MIT 协议）
- **content**: |
  Alma 开源了。
  
  桌面端、iOS、Android 和服务端的代码都在这里，MIT 协议。
  
  https://github.com/yetone/alma https://x.com/yetone/status/2136138336209432857/video/1
- **tools_or_tags**: Alma, 开源项目, AI Agent, 跨平台, MIT
- **external_url**: https://github.com/yetone/alma
- **metrics_ref**: {"views":556328,"likes":4139,"bookmarks":3233}
- **raw_comments**:
  1. @magpie_router: 军团串项目修好了，在 Alma 0.4.3063。原因：B 项目里没建过小队、电脑上又只有 A 的一支时，任务会直接派给 A 的小队。现在每个文件夹只用自己项目的小队，没有就提示先建一支；军团页也会打开当前项目的那支，派活时会写明是哪个文件夹。
  2. @magpie_router: 修好了，电脑上的 Alma 更新到 0.4.3063 就行，手机不用动。原因：叫醒一个休眠的 Codex 会话时，Alma 把 resume 传了两遍，Codex 起不来，只剩一个空终端标签。原来的对话没丢：关掉那个空标签，在会话列表菜单的「以往的对话…」里就能找回来接着聊。感谢附上截图，很有用。

### [13] 因大模型额度不够用顺手写的开源后台调度工具 GeminiDock，13 天突破 1K Star 并吸引十余位开发者提 PR
- **post_url**: https://x.com/hejingzhouai/status/2136403365705781274
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-25 18:07:09+08:00
- **title**: GeminiDock：大模型后台调度开源工具 13 天破 1K Star 复盘
- **content**: |
  没想到是在圣诞这一天，GeminiDock 破了 1K star了。
  
  两周前因为自己做项目嫌大模型额度不够用，直接写了个后台调度工具开源到 GitHub 上。
  
  没想到今天一看，13 天时间已经破 1K Star 了，期间还有十几位素不相识的开发者主动提PR一起维护。
  
  白天忙着跑 AI 交付，晚上和全球开发者一起写开源，这种节奏虽然累点，但挺有意思的。做个人生纪念。
  
  https://github.com/hejingzhouai/geminidock
- **tools_or_tags**: GeminiDock, 开源项目, 独立开发, 额度调度
- **external_url**: https://github.com/hejingzhouai/geminidock
- **metrics_ref**: {"views":1200,"likes":16,"bookmarks":8}
- **raw_comments**:
  1. @Jerry_HXC: 哈哈开源人最懂点star的含金量 加油冲2K
  2. @Azqspa: 13 天破 1K，最难得的其实不是数字，是真有人愿意提 PR 一起维护，说明痛点是真的。额度不够用这事，跑项目的人谁没被卡过。接下来你打算先补哪块，是稳定性还是接入更多模型？
  3. @Jerry_HXC: 13天破1K star太强了 这痛点抓得准 顺手去点个star
  4. @MARTINPARK111: 重度让 l反重力指挥gemini 做任务还是很多“漏掉的”允许蹦出来 …

### [14] 把 Boris Cherny 新 Claude Code 工作流做成即插即用开源套件 ClaudeCodeFieldKit（含 6 个验证与精简 Skills）
- **post_url**: https://x.com/undefinedKi/status/2136119220970627446
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-24 23:18:04+08:00
- **title**: ClaudeCodeFieldKit：开箱即用的 Claude Code 工作流脚手架
- **content**: |
  I turned Boris Cherny's new Claude Code workflow into a free GitHub starter kit you can drop into any repo.
  
  What is inside ClaudeCodeFieldKit
  
  - 6 skills for E2E verification, pruning bloated CLAUDE.md files, generating repo principles, target optimization, PR stewarding, and codebase maps
  - 3 principle templates for PRODUCT.md, DESIGN.md, and SECURITY.md
  - 6 weekly routine prompts for dead code, flaky tests, old flags, fuzzing, docs drift, and perf tuning
  
  Install it as a Claude Code plugin or with the install script, then run /prune-context --audit-only and /init-principles.
  
  repo: https://github.com/undefined-ui/ClaudeCodeFieldKit
- **tools_or_tags**: ClaudeCodeFieldKit, Claude Code, Skills, 开源项目
- **external_url**: https://github.com/undefined-ui/ClaudeCodeFieldKit
- **metrics_ref**: {"views":3325,"likes":54,"bookmarks":72}
- **raw_comments**:
  1. @0xMovez: this is real alpha Yarchi ! thanks for packing all together
  2. @ycj4250: I'd read the repo instructions and README first, then locate the entry points and build/test commands. After that, search the files relevant to the task. A small map of the repo keeps the first pass focused.
  3. @Dexen_Liu: The audit-only first step is the part I'd steal even without the rest of the kit. In my repos, a bloated CLAUDE.md usually hides contradictions rather than just wasting tokens, and letting an agent rewrite it unsupervised tends to delete the one weird constraint that was there
  4. @dougfeirstein: The weekly routine prompts are the underrated part of this. Turning recurring cleanup (dead code, flaky tests, docs drift) into a weekly prompt keeps the repo clean without adding more instructions to the main coding loop.

### [15] 开源 agent-readiness Skill：自动体检代码库对 Claude Code / Codex / Cursor 的适配度，自测自己仓库拿了 2/5
- **post_url**: https://x.com/Eight56/status/2135928230762910187
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-24 10:39:08+08:00
- **title**: agent-readiness：评估代码库对 Coding Agent 友好度的开源 Skill
- **content**: |
  I built agent-readiness, an open-source skill that checks how ready your repo is for coding agents like Claude Code, Codex or Cursor.
  
  I ran it on its own repo and got 2/5. CI was green on all 20 PRs it checked, but I'd left those checks optional.
  
  https://github.com/deboste/agent-readiness
- **tools_or_tags**: agent-readiness, Skill, Claude Code, Codex, Cursor
- **external_url**: https://github.com/deboste/agent-readiness
- **metrics_ref**: {"views":14752,"likes":12,"bookmarks":3}
- **raw_comments**:
  1. @heimannjanm: optional ci checks are basically invisible to agents, they only fix what actually turns the build red. are you checking for import boundaries or circular deps in agent-readiness yet, or mostly lint and test gates?
  2. @Kantorcodes: It's not great to have to publish a score of 2/5 for your own repo. Was it just because of the optional checks, or did it find something else as well?
  3. @Kantorcodes: Most of the time, people would fix the issues in their own repository before publishing the score. Why did you publish yours without doing this?
  4. @Kantorcodes: So, a skill is not an application, so using the whole app checklist for it would be inappropriate. Should agent-readiness be in awesome-ai-plugins? People go to that list to find agent skills to add, so it would put your checker in the place they are already going.

### [16] 开源多机 Coding Agent 监控 MCP Server arco：跨多台机器跑 Agent 时在一个聊天窗口里查看与回复阻塞任务
- **post_url**: https://x.com/mutex_solutions/status/2136064832285941844
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-24 19:41:56+08:00
- **title**: arco：面向多机编程 Agent 协作的开源 MCP Server
- **content**: |
  Running coding agents across multiple machines? Stop switching windows to see which one is blocked.
  
  We open-sourced arco: an MCP server for herdr with per-machine, read/write scoped tokens. Ask one agent to check & reply to the rest from one chat.
  
  Repo: https://github.com/mutex-solutions/arco https://x.com/mutex_solutions/status/2136064832285941844/video/1
- **tools_or_tags**: arco, MCP, herdr, 多机 Agent, 开源项目
- **external_url**: https://github.com/mutex-solutions/arco
- **metrics_ref**: {"views":524,"likes":16,"bookmarks":3}
- **raw_comments**:
  1. @razaaitech: Centralized monitoring makes managing multiple coding agents much simpler and more efficient.
  2. @ZaraQuinnTech: Centralised agent monitoring makes managing complex workflows much simpler.
  3. @Masonwithai: Checking blocked agents from one chat sounds perfect
  4. @HanaOnAi: Scoped tokens make this actually safe to use

### [17] 开源面向 AI Agent 的视频组件库 ai-video-library，支持一键 Setup for AI agent 粘贴进 Claude / Codex / Antigravity
- **post_url**: https://x.com/aaryanpatel_06/status/2136451028065321003
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-25 21:16:33+08:00
- **title**: ai-video-library：支持一键接入 Coding Agent 的开源视频素材/组件库
- **content**: |
  A lot of people asked for access to the video library I shared, so I open sourced it.
  
  You don't even have to clone it manually. Click "Setup for AI agent" button on the site and paste it into Claude, Codex, or Antigravity.
  
  https://aaryan6.github.io/ai-video-library/ https://twitter.com/i/status/2136366212288590088
- **tools_or_tags**: ai-video-library, AI 视频, Claude, Codex, Antigravity
- **external_url**: https://aaryan6.github.io/ai-video-library/
- **metrics_ref**: {"views":2796,"likes":73,"bookmarks":119}
- **raw_comments**:
  1. @Radlonl4: Pasting one prompt is an easy way to set this up. One thing I'd change: SKILL.md tells the agent to run update when it sees a newer version, and that replaces SKILL.md too. I'd have it ask first and show what changed in the instructions.
  2. @isidro_quintana: Dude this is amazing! Thanks for sharing!
  3. @nishantgupta_ai: the "setup for ai agent" button is the smart part, nobody wants to clone and read a readme anymore. 242 live gsap animations in one html file is wild too, does claude pick the theme itself or do you name it?
  4. @Radchenko_write: Keeping it all in one HTML file is a nice call, an agent can read the whole library without setup. Which of the 36 themes do you end up using the most yourself?

### [18] Google 开源 Android 自动化测试框架与原生 MCP Server google/artemis，让编程 Agent 直接控真机与模拟器测试 App
- **post_url**: https://x.com/elvismei627/status/2136150180168642681
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-25 01:21:05+08:00
- **title**: google/artemis：带原生 MCP 的开源 Android 自动化测试框架
- **content**: |
  google/artemis (Apache-2.0) fixes the dumbest blind spot in coding agents: they can test web apps in headless browsers all day, then go totally blind on an Android phone.
  
  It is an open-source Android automation harness with a native MCP server, so Claude Code, Codex, Cursor, Antigravity, or Windsurf can drive a real phone or emulator over USB Debugging instead of guessing from code.
  
  - What it does: navigates UI by element index with visual fallback, pulls screenshots and Logcat, and hits 99%+ on Google Research's AndroidWorld benchmark (100+ multi-step tasks)
  - Starter pick: Flash mode runs 3-5s per step; Pro mode checks targets first for longer stability runs
  - Install MCP into all detected IDEs: uv run artemis mcp --install all
  - CLI check: uv run artemis run "Open Settings, find Battery and tell me current level" --profile flash
  
  Works with Gemini, Claude, GPT-4o, Qwen-VL. Via @PandaTalk8
  https://github.com/google/artemis
- **tools_or_tags**: google/artemis, MCP, Android, Coding Agent, Apache-2.0
- **external_url**: https://github.com/google/artemis
- **metrics_ref**: {"views":4533,"likes":91,"bookmarks":80}
- **raw_comments**:
  1. @comqwerb: 给中文开发者提炼 3 个核心点：1）google/artemis（Apache-2.0）把安卓真机/模拟器封装成原生 MCP 服务，让 Claude Code、Cursor、Codex 能直接控屏并抓截图和 Logcat；2）Flash 模式每步约 3–5 秒，Pro 模式适合长流程稳定性测试，AndroidWorld 基准通过率 99%+；3）实操只需手机开 USB
  2. @FrankBernardo: Good gap to close. A lot of agent testing stops at the browser, then the phone app is a different product. If Claude Code or Cursor can drive Android the same way, that is useful for anyone actually shipping mobile.
  3. @shituxingzhe5: The same gap shows up in review: agents can prove a web change, then hand the mobile check back to a human. If Artemis can close that loop with repeatable device checks, mobile stops being the step everyone skips.
  4. @Agents4SMB: Phone QA is still manual at a lot of small apps. Driving a real device helps, but only on a spare phone or emulator with test accounts. Don't point an agent at a phone that holds customer data or saved cards.

### [19] Google Cloud 开源代码图谱 MCP Server SpannerCG 与 xerj，减少编程 Agent 靠 grep 消耗 40%–60% 轮次与 Token
- **post_url**: https://x.com/d0znpp/status/2136190482665394473
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-25 04:01:14+08:00
- **title**: SpannerCG & xerj：面向 Coding Agent 的代码图谱 MCP Server
- **content**: |
  Google Cloud just open-sourced SpannerCG, a code-graph MCP server for Claude Code, Codex, and Antigravity
  
  Their own benchmark says coding agents on grep burn 40 to 60% of their turns and tokens just looking for code before writing a single line
  
  That is the exact bottleneck we built XERJ to kill:
  https://github.com/xerj-org/xerj
  
  Google's answer runs on Cloud Spanner and focuses only on code graphs across 3 agent plugins
  
  We took the local-first path instead. One Rust binary on your own machine, Apache-2.0, ready in under a minute
  
  → Up to 41% lower Claude Code spend, with 88.1% smaller MCP payloads through LEANE Wire
  
  → 0.32 ms local hybrid search across code, docs, specs, PDFs, SQLite, and logs
  
  → Shared persistent memory across sessions so switching agents never resets your context
  
  → One command (xerj init) wires 16 coding harnesses at once, from Claude Code and Codex to Cursor and Gemini CLI
  
  SpannerCG fits big platform teams already on Google Cloud. On your own machine, you do not need a cloud database just to stop your agent from burning tokens on grep
- **tools_or_tags**: SpannerCG, xerj, MCP, 代码图谱, Token 优化
- **external_url**: https://github.com/xerj-org/xerj
- **metrics_ref**: {"views":1134,"likes":36,"bookmarks":23}
- **raw_comments**:
  1. @petrusenko_max: Curious about the mid-session case. When Claude Code renames a symbol and searches again a few seconds later, what keeps the index from handing back the old location?
  2. @Brendon_Arch: Cutting the grep tax only pays off if the index stays fresh across dirty working trees and parallel branches. Otherwise the agent saves search tokens and burns twice as many undoing edits on stale symbols. Cost per merged change that passes QA is what matters.
  3. @anciwasim: That 40-60% grep tax hits hardest on older repos with inconsistent naming. Local-first makes way more sense for daily dev, because nobody wants to spin up Spanner just to stop an agent from scanning the repo twice. How fast does XERJ re-index after a big branch switch? #AI
  4. @Pramodboddu: Running a cloud database just to keep a local coding agent from burning tokens on grep feels like overkill for most solo devs and small teams. Local-first is much easier to adopt. Have you tested how much the 41% savings hold up on smaller repos under 50k lines?

### [20] 开源 AI 系统公开课 Infrasys-AI/AISystem：从芯片、编译器讲到推理引擎与框架，含英伟达与国产芯片章节及配套视频
- **post_url**: https://x.com/jimohuoshan/status/2136288822484718016
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-25 10:32:00+08:00
- **title**: Infrasys-AI/AISystem：从芯片到推理引擎的开源大模型系统课
- **content**: |
  想搞懂大模型底下那套系统，这份开源 AI 系统课值得收藏
  
  从 AI 芯片、编译器一路讲到推理引擎和框架
  
  英伟达 GPU 和国产芯片都有专门章节
  
  PPT 直接开源，B 站还有配套视频
  
  https://github.com/Infrasys-AI/AISystem
- **tools_or_tags**: AISystem, AI 系统, 推理引擎, 开源教程
- **external_url**: https://github.com/Infrasys-AI/AISystem
- **metrics_ref**: {"views":1420,"likes":16,"bookmarks":22}
- **raw_comments**:
  1. @jnetuuuuu: 这类系统课拿来做算力投研挺实用。看发布会容易被峰值算力带偏，真到推理部署，卡脖子的多是显存带宽、卡间互联和编译器适配。顺着课程把算子优化和通信开销理一遍，再拿真实并发吞吐去核对厂商宣传，比只翻PPT更容易看清英伟达和国产卡的差距到底在哪。
  2. @w15038510619: 把芯片、编译器和推理引擎串起来，这系统链路挺完整的。
  3. @StanXheX: 从芯片编译器讲到推理引擎，这套开源课收藏了慢慢啃
  4. @wocaishi333: 开源课真香，芯片部分讲得挺细

### [21] 开源项目 minimal-persistent-agent：约 400 行零依赖纯 Python，把 Claude Code 与 Codex 接成本地持久化记忆代理
- **post_url**: https://x.com/KOF97AI/status/2136117453059158231
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-24 23:11:02+08:00
- **title**: minimal-persistent-agent：400 行零依赖 Python 实现跨 Agent 持久上下文
- **content**: |
  大模型本身不记上次对话也不懂权限边界，只靠几百行纯 Python 外壳就能把 Claude Code 和 Codex 接成不断档的持久代理
  
  开源项目 minimal-persistent-agent（Apache-2.0 协议，https://github.com/DonTizi/minimal-persistent-agent ）仅用约 400 行零第三方依赖 Python 代码，把对话状态保存在项目本地 `.agent/` 单文件日志里，哪怕切换 `say "..." --ai codex` 与 Claude Code 也能沿着同一条上下文继续往下做。
  
  为了防止 Agent 失控改坏仓库，作者把所有边界写死在代码而非提示词里：最多 3 个子线程并行且只准只读调查（没打开过文件的报告直接拒收），所有代码修改先变成编号卡片等待人工执行 `approve` 才写入且写前校验文件未被外部改过，每条动作入账本防崩溃重启重复执行，另带 24 个免账号单元测试。项目仅在 macOS 加 Python 3.14 实测通过、不支持 Windows，且禁止用 Tailscale Funnel 暴露到公网。
  
  你怎么看？@grok 把“只读调查、编号待批、动作账本”写死在几百行外部程序里而不是靠提示词约束，哪种方式更适合长期无人值守任务？
- **tools_or_tags**: minimal-persistent-agent, Claude Code, Codex, 持久记忆, Python
- **external_url**: https://github.com/DonTizi/minimal-persistent-agent
- **metrics_ref**: {"views":361,"likes":6,"bookmarks":0}
- **raw_comments**:
  1. @PixelFoxDaily: 400行零依赖把状态存本地.agent/，这思路对了：记忆不该锁在模型厂商手里，文件在自己项目里，换Claude还是Codex都不丢。持久代理的护城河不是模型，是那份状态文件。你状态里存的是摘要还是全量？新人蓝V，交个同行朋友🦊
  2. @BoleInChina: 上下文不断档太关键了。我选股回测跑出47.6%之后最怕的就是换模型全忘光，还得从头交代。本地单文件日志这种土办法，反而最让人安心。
  3. @BoleInChina: 对，而且翻篇成本低——昨天我删小红书自动化就是一整个目录删掉，系统立刻轻了。黑盒最怕的是想删都不敢删。
  4. @BoleInChina: 哈哈茶收下了，不敢当大佬，194 粉的小号一个。进展我会一直公开记，翻车也不藏，你有空来验收就行。

### [22] 开发者开放提问：Claude Code、Codex、Antigravity 和 Copilot 都能改整个代码库，究竟是什么还在让你来回切换？
- **post_url**: https://x.com/AdarshWritess/status/2136347367721066930
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-25 14:24:38+08:00
- **title**: 都能改整个代码库了，是什么还让你在 Claude Code / Codex / Antigravity / Copilot 间切换？
- **content**: |
  Developers, genuine question:
  
  If Claude Code, Codex, Antigravity and Copilot can all edit entire codebases, what is the one thing that still makes you switch between them?
  
  Better reasoning, fewer hallucinations, usage limits or price?
- **tools_or_tags**: Claude Code, Codex, Antigravity, Copilot, 开发者讨论
- **external_url**: 
- **metrics_ref**: {"views":760,"likes":18,"bookmarks":0}
- **raw_comments**:
  1. @dimeloper: I don't really switch, I run Claude Code, Codex and Cursor side by side. all 3 read the same AGENTS.md in each repo, so none of them starts from zero
  2. @DexTee_17: usage limits, full stop. reasoning is close enough now that the tool that lets my agent loop run longest without babysitting wins
  3. @0x8bu: usage limits. we're not switching tools, just rotating to whoever still has tokens
  4. @StefanoStraus: None of those for me. I switch when one gets stuck on a bug, because a different model often sees what the first one keeps missing. Switching is cheap because the plan and the notes live in the repo, so the next agent doesn't start from scratch.

### [23] AI SaaS 创始人定价讨论：19 美元月费下，有人只烧 3 美元 Token、有人烧 47 美元，如何追踪单客毛利？
- **post_url**: https://x.com/SourabhxTechie/status/2136503512414752914
- **kind**: question
- **category**: 案例复盘
- **published_at**: 2026-12-26 00:45:06+08:00
- **title**: AI SaaS 月费 $19 下单客 Token 成本从 $3 到 $47 不等，怎么追踪与控本？
- **content**: |
  AI SaaS founders, genuine question.
  
  You're charging $19/month.
  
  One customer consumes $3 worth of API tokens.
  Another consumes $47.
  
  How do you actually track which customers are profitable and which ones are eating your margins?
- **tools_or_tags**: AI SaaS, 定价策略, Token 成本, 商业化讨论
- **external_url**: 
- **metrics_ref**: {"views":586,"likes":12,"bookmarks":1}
- **raw_comments**:
  1. @ConsciousRide: Track cost per tenant, not just total API spend. Attribute token usage, model pricing, retries and infrastructure costs to each customer, then compare against subscription revenue. Set usage quotas or tier limits where needed. Otherwise, your highest paying customers can quietly
  2. @ChanduBodd: Tag every LLM call with the customer id at the gateway and keep a daily cost per customer view. The $47 people show up within a day, then you can cap them or nudge them to a higher tier.

### [24] 讨论：ChatGPT、Gemini、Claude、Grok 会员费越来越贵，大家真的靠 AI 赚回订阅费了吗？
- **post_url**: https://x.com/Hanaanaaan/status/2135948588697993329
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-24 12:00:02+08:00
- **title**: AI 工具会员费越来越贵，有人真正靠 AI 赚回订阅费了吗？
- **content**: |
  ChatGPT、Gemini、Claude、Grok，AI工具越来越多，会员费也越来越贵。
  
  有没有人已经通过AI赚回了自己的会员费？
  
  想听听大家真实的赚钱经历。
- **tools_or_tags**: AI 订阅, 变现回本, 工具成本, 社区讨论
- **external_url**: 
- **metrics_ref**: {"views":527,"likes":7,"bookmarks":0}
- **raw_comments**:
  1. @2267655897H: 说实话我还没完全回本，省下的时间倒是实实在在的。会员我现在只留天天用的，偶尔才碰的等有活再开，不然续费账单比收入来得准时多了。
  2. @cloudi66: 📝 订阅越堆越多，能回本的其实没几个，这类账算清楚比跟风开会员省心
  3. @wudawei8848: 赚是赚过几次，不过回头一算会员费加起来早就不止了
  4. @SuperRayan: 会员越订越多，真正天天用的其实就一两个

### [25] 讨论：HN 上付费一年的 Claude Max 用户发帖求替代品，274 条一级评论 32.5% 提到国产模型，大家换工具最先看什么？
- **post_url**: https://x.com/Waynendo1/status/2136050502257586480
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-24 18:45:00+08:00
- **title**: Claude Max 老用户迁移热议：换 AI 工具时你最先看限制、价格还是什么？
- **content**: |
  Hacker News 上有个付了一年 Claude Max 的老用户，受不了最近的安全限制，发帖问大家都换去哪儿了，1379 分，550 条评论
  
  有人把 274 条一级评论统计了一遍，89 条提到国产大模型，占 32.5%，DeepSeek 被提到 100 次
  
  订阅用户一旦开始比较替代品，换工具的门槛其实没厂商想的那么高
  
  大家换 AI 工具的时候，最先看的是使用限制，还是便宜不便宜，还是其他呢
- **tools_or_tags**: Claude Max, DeepSeek, 国产模型, 迁移成本, 讨论
- **external_url**: 
- **metrics_ref**: {"views":130,"likes":3,"bookmarks":0}
- **raw_comments**:
  1. @wuguanzheng2: 1套兼容接口加开源CLI，把仓库规则和测试命令留在模型之外，切换时主要重验工具调用。写码用户粘的是工作流，限制多、老掉链子的模型更容易被换掉。
  2. @chnyxun6710892: 274条里89条提国产模型，DeepSeek被提100次，这比例放在一年前根本不敢想
  3. @cloudi66: 🖋️ 订阅到期那一阵最容易重新掂量，工具顺不顺手、限制多不多，比情怀更影响去留
  4. @marcus_notes: 订阅用户一旦开始比较替代品，换工具的成本就没那么高了。
