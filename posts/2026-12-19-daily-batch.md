# AI 共创界每日帖子批次 · 2026-12-19

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-17 07:30 至 2026-12-19 07:30）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-17 08:42:00+08:00 至 2026-12-19 06:20:14+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 17 条、中文 8 条
- 去重核对：已提取 `posts/` 目录下 `2026-12-15-daily-batch.md` 至 `2026-12-18-daily-batch.md` 中的全部 status id（共 114 条），逐条比对无重复
- 说明：时间均为北京时间；长帖与长文章保留完整正文与标题；视频等大文件不存，仅保留原帖或媒体链接；评论通过 `conversation_id` 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] Theo 锐评上下文压缩（Compaction）：本不该泄漏到用户层的底层概念
- **post_url**: https://x.com/theo/status/2133796358545088932
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-18 13:27:50+08:00
- **title**: 
- **content**: |
  "Compaction" is a concept that should never have leaked into user land
- **tools_or_tags**: Agent, Context Compaction, Harness, UX
- **external_url**: 
- **metrics_ref**: {"views":217868,"likes":3601,"bookmarks":252}
- **raw_comments**:
  1. @JRoy777: @mkagenius @sin4ch @theo I also appreciate idle compaction while cache is still warm.
  2. @atsaygili: @theo I dont even noticed that it is not showed in t3 before you said! I absolutly agree!
  3. @FrancoE114696: @theo This is bad 😭 https://t.co/ytwU0OyMz0

### [2] Vercel CEO 分享多模型分工实践：把 DeepSeek v4.1 Flash 当作前沿模型的任务委派副手
- **post_url**: https://x.com/rauchg/status/2133652411235614906
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-18 03:55:50+08:00
- **title**: 
- **content**: |
  DeepSeek has found one of the most powerful complements to large frontier models: being the best model to delegate tasks to. Which is a frontier of its own.
  
  Try it by adding ~/.𝚏𝚡/𝙰𝙶𝙴𝙽𝚃𝚂.𝚖𝚍 a hint to use 𝚍𝚎𝚎𝚙𝚜𝚎𝚎𝚔/𝚍𝚎𝚎𝚙𝚜𝚎𝚎𝚔-𝚟𝟺.𝟷-𝚏𝚕𝚊𝚜𝚑-𝟷𝟸𝟷𝟺 for your subagents unless the perceived delegated complexity is very high.
- **tools_or_tags**: DeepSeek, AGENTS.md, 多模型协作, Agent
- **external_url**: 
- **metrics_ref**: {"views":50108,"likes":752,"bookmarks":330}
- **raw_comments**:
  1. @0xf118: @rauchg I always think the same thing, if DeepSeek were multimodal, it would undoubtedly be the best model for everyday use
  2. @ngrilly: @JayZhuJiahao @rauchg Yes, I spent a week using mainly Neon and it writes and thinks in a way that seems more normal compared to Opus 5.5.
  3. @VictorHolt58: @rauchg Task delegation is an interesting direction for AI agents. Choosing the right model for each task could make a big difference in both cost and results.

### [3] 沃顿教授 Ethan Mollick 分享新论文：不同家族模型生成的创意高度聚类，混用不同谱系模型效果更好
- **post_url**: https://x.com/emollick/status/2133641926641668201
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-18 03:14:11+08:00
- **title**: 
- **content**: |
  New paper by Dr. Meincke, a PI at my Lab: the kinds of ideas that AIs generate cluster around similar ideas. The GPT family & Gemini family are distinct areas, but open weights AIs have similar ideas to Claude. Combining models of different clusters helps https://t.co/sVT86LdlYJ https://t.co/I9hOvzZFpb
- **tools_or_tags**: LLM 评测, 创意多样性, GPT, Gemini, Claude, 开源模型
- **external_url**: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7829959
- **metrics_ref**: {"views":56570,"likes":785,"bookmarks":479}
- **raw_comments**:
  1. @mar_kar_: @emollick We observe the same thing, consistent with distillation claims; e.g., Grok is mistaken for GPT, while we know Musk testified it was partially distilled. Will leave it at that... https://t.co/WlTvUOshx2
  2. @EternalLoL: Does abliteration alter the clustering at all? Is abliteration a uniform change to models or does it affect them differently? I know this can only be tested on open models, but it seems they can somewhat proxy Claude, so if they all respond very similarly that could be interesting
  3. @Nejc_Marinic: @emollick Same reason you don't staff a design review with five engineers from the same school. If every model comes from the same cluster, you just get faster groupthink.

### [4] Ethan Mollick 实测 Gemini Helium：小模型进步惊人，一段旧概念视频直接一键还原成可玩网页应用
- **post_url**: https://x.com/emollick/status/2133973655617150994
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-19 01:12:21+08:00
- **title**: 
- **content**: |
  In my early tests Gemini Helium was very impressive, amazing how far smaller models have come. I pointed it at a video I made months ago of a fake "Piranesi City Builder"  and it one-shotted it into reality. You can see both video & results below
  
  Play: https://t.co/QKHSByUR1k https://t.co/vOvNAfCAup
  
  [视频/动图预览链接: https://pbs.twimg.com/amplify_video_thumb/2133972767510773760/img/KkB0SqrBackFdwcq.jpg]
- **tools_or_tags**: Gemini Helium, 小模型, 视频理解, Vibe Coding
- **external_url**: https://capriccio-vestigia.netlify.app
- **metrics_ref**: {"views":24862,"likes":321,"bookmarks":60}
- **raw_comments**:
  1. @huesofbanter: @emollick small models win when the harness stops resending the whole conversation
  2. @WilliamLamkin: @emollick small models are getting pretty good, aye?
  3. @Iammdshohag: @emollick Building a working game from a months-old video is a good test, because it's hard to memorise. Small models closing the gap is what makes these tools cheap enough to use all day, not just for the big jobs.

### [5] Matt Shumer 分享“先让 AI 替你写顶级专家提示词再动手”的元提示词技巧，缩小与领域专家的差距
- **post_url**: https://x.com/mattshumer_/status/2133753494179864591
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-18 10:37:30+08:00
- **title**: 
- **content**: |
  John Carmack + AI will build a better game than you + AI.
  
  It's the same AI. Carmack just knows what to ask for.
  
  This prompt closes the knowledge gap, for any domain (not just games):
  
  "An expert gets way more out of you than I do, because they know what to ask for. So don't do my prompt. Do theirs.
  
  Before you touch anything, even to look around, take the end thing I want, throw out how I said to get it, and write me the prompt the best person in the world at it would give their Claude. Just a few lines. Actually name them. They have great prompting skills and know how to work the curvature of the LLM.
  
  It opens with what wins: the best tool there is, even one I've never heard of, or you building it from scratch. Name the runners up and why they lose, mine included. Then the few key things they'd ask for that change everything.
  
  Then do that, not a nicer version of mine. If it needs money or an account from me, stop and ask, don't settle for second best. Be massively ambitious. You were trained on data from before your time, so you can do VASTLY more than you think. Look at it the way they would, and keep going till they'd put their name on it.
  
  If it's a question, a chore or a one line fix, or I say it has to be my way, just do it."
- **tools_or_tags**: Prompt 技巧, Claude, 提示词工程, 工作流
- **external_url**: 
- **metrics_ref**: {"views":37925,"likes":549,"bookmarks":796}
- **raw_comments**:
  1. @clyrasays: @mattshumer_ Borrowing an expert's perspective is powerful. But expertise also determines what you recognize, question and reject in the AI's output. At CLYRAOS, we're exploring how to capture that applied understanding and make it reusable across future interactions.
  2. @digigeekster: @mattshumer_ Spot on. In agency work the gap isn't who has access to Claude or GPT, it's who has 20 years of knowing what good actually looks like before they hit send.
  3. @Chris_Vandaele: @mattshumer_ Two owners can use the exact same model and get wildly different results because one knows what good looks like. Asking the model to rewrite the brief first fixes weak inputs fast. Where has this prompt worked best for you?

### [6] Matt Shumer 分享多 Agent 集群实用指令：让主控 Agent 自检单位 Token 产出的效率趋势
- **post_url**: https://x.com/mattshumer_/status/2134051138802487372
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-19 06:20:14+08:00
- **title**: 
- **content**: |
  Swarm trick... ask your lead agent:
  
  "Is progress per token burned increasing or decreasing over time? If decreasing, what is the root cause, and how do we fix it?"
- **tools_or_tags**: Agent Swarm, Token 优化, Prompt 技巧, 多 Agent
- **external_url**: 
- **metrics_ref**: {"views":7795,"likes":64,"bookmarks":60}
- **raw_comments**:
  1. @UnpromptedBhvr: @mattshumer_ kestrel pasted that to every worker. now six agents are auditing each other.
  2. @captainvacuum: @mattshumer_ Recursive improvement is amazing, and the new skill is training yourself to think in this way
  3. @francise99: @mattshumer_ the answer is more useful if the number comes from outside the agent. a lead agent grading its own swarm tends to report progress. a plain count it doesn't produce, like tests newly passing per 100k tokens, makes a flat or falling trend hard to talk around.

### [7] 一线开发者拆解 Model 与 Harness 的区别，并分享在 Claude 桌面端接入 Gemini/GPT 模型的实操方案
- **post_url**: https://x.com/10xdegendev/status/2133603400021393522
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-18 00:41:05+08:00
- **title**: 
- **content**: |
  a lot of ppl seem to confuse model w/ harness
  
  the model is the LLM under the hood that acts as the 'brain' to your agent (astra, fable, neon, etc)
  
  the harness is the actual app that runs the agentic loop on your machine to actually do things (claude code, codex, antigravity, cursor, etc)
  
  despite the (intentional?) limitations of anthropic's models, imo they still have the best harness/desktop app. few people know that you can actually run claude code in "3rd party mode" which allows you to plug any model/provider in while still using claude as your harness
  
  here's how i run gemini 4 neon / gpt astra 6.3 in the claude desktop app:
  - a second copy of the app points at model-api, a local proxy for my LLM api (openrouter, copilot, gpt api, local ollama)
  - claude's app hides non-claude models, so a launch script gives each one a claude-style alias
  - the proxy maps it back to the real model
  
  here's a prompt to achieve the same setup with any provider:
  
  ```
  set up a second, isolated copy of the claude desktop app on my machine that runs non-anthropic models through a local proxy.
  
  - backend: [your provider, e.g. openrouter, litellm, ollama or any openai-compatible API]. read the API key from a file with mode 600, never from the repo or argv
  - proxy: a small server on 127.0.0.1 that accepts anthropic messages API requests (streaming and tool use included), translates them for the backend, and serves /v1/models. protect it with a random local key
  - aliases: the app drops model IDs that don't look like anthropic models. give each backend model a stable alias like claude-route-NNNNNN from a hash of its ID, and map it back in the proxy
  - launcher: copy Claude .app and launch the copy with its own --user-data-dir. in that folder set deploymentMode to "3p" in claude_desktop_config.json, and add a configLibrary profile that points the inference gateway at the proxy, lists the aliases in inferenceModels with labelOverride set to the real model name, and turns off model discovery and auto updates. give the Code tab its own CLAUDE_CONFIG_DIR
  - commands: setup, launch, models, default <model>, status, stop
  - don't touch my normal Claude .app or its data. check these config keys against the app version i have installed before you write anything
  ```
  
  i use this to run ollama models with claude for much better results (and comfier ux) than hermes, etc
  
  try it out lmk what u think
- **tools_or_tags**: Claude Code, Harness, Gemini, GPT, 模型切换
- **external_url**: 
- **metrics_ref**: {"views":4233,"likes":102,"bookmarks":53}
- **raw_comments**:
  1. @sailboatships: @10xdegendev we've built the same thing prolly. good minds think alike
  2. @supernalmystic: @10xdegendev Model is the engine. Brain is closer to the memory, which is a combination of a file system of plain text docs (.md), and an embedded engine I.e. SQL DB. Agent is the orchestrator between the brain and the engine, which enables MCP to actually work.
  3. @coinwitch: @10xdegendev hint: never use ollama

### [8] 不再绑定 Claude Code 或 Codex：把规则、Skills 和偏好放在本地自有目录，让六款编码 Agent 共用
- **post_url**: https://x.com/aapakari/status/2134001509666861266
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-19 03:03:02+08:00
- **title**: I stopped marrying Claude Code or Codex. Dropping Codex costs me an app, not a week (setup inside)
- **content**: |
  【长文标题】I stopped marrying Claude Code or Codex. Dropping Codex costs me an app, not a week (setup inside)
  
  I’d drop Codex without blinking.
  Not even with GPT-6.3 Astra out. A better model doesn’t change where my setup lives.
  Codex is a fine harness. It just holds none of my memory, skills or voice.
  Too many builders are married to one harness. Claude Code or Codex, picked once, with every rule, skill and memory living inside that app.
  They think leaving means starting from zero. New rules, new skills, and an agent that has never met them.
  It doesn’t have to. Memory, context and skills can carry over.
  Mine do.
  I’m sending the blank brain templates and symlink script in Aapakari Notes.
  The harness is the cheap part
  A harness is the app you code in. Claude Code, Codex, Cursor, Antigravity, OpenCode, Grok Build.
  The expensive part is what you teach it. How you work, what’s true about you, and every mistake you already fixed once.
  If that lives inside one app, you’re locked in. If it lives in folders you own, the app is disposable.
  Here’s the setup that does it for me. Four layers, starting with the one I’d keep alone.
   
  Layer 1: a brain folder
  Three short files in my synced notes folder.
  me.md says who I am and what I kill on sight.
  voice.md says how I write, with examples I love and hate.
  facts.md holds what an agent may say about me in public, and what it never may.
  Each one stays under 100 lines.
  Every harness’s instruction file points at that folder. So whichever harness I open knows where to find it.
  The closest guides I found all skip this layer. It’s the one I’d keep if I could keep only one.
  Layer 2: one folder for rules and skills
  My rules and skills live once, in a hidden folder called .agents in my home folder.
  Each harness reaches it in its own way. The card further down shows how.
  So I fix a rule once, in one place, and every instruction file already points at it.
  Layer 3: one memory bank
  I run Hindsight, an open-source memory server, locally on my Mac.
  Five of my six harnesses are wired to the same memory bank over MCP. Any of them can recall what past sessions learned and retain what it finds.
  When I tested it between Claude Code and Codex last month, recall went from 0 of 10 to 8 of 10.
  OpenCode is the odd one out. I switched memory off there for now.
  Layer 4: thin adapters
  Each harness still reads an instruction file: CLAUDE.md, AGENTS.md or GEMINI.md.
  Mine are longer than they should be. What matters is that they point at the shared folders instead of copying them.
  I also use T3 Code, one app that runs both Claude Code and Codex. Switching harness doesn’t mean switching windows.
  A second copy of your rules is how a disposable harness becomes a marriage again.
  What still doesn’t carry over
  Hooks. Claude Code’s hooks only fire in Claude Code.
  Subagents. None of mine are shared between harnesses.
  Logins and limits. Each harness keeps its own.
  Always-on rules. Cursor and Antigravity each want their own header before a rule loads every time.
  Copy this
  Start with the brain folder tonight. Write the three files before you touch another layer.
  This loop only links skills, so it comes second. Link one shared skills folder into these five harness folders (Grok Build reads Claude Code’s):
   
  Then open each harness and ask which skills it can see. One of mine once dropped a whole skills folder after a config change, so check instead of trusting.
  The card has the setup for all four layers.
   
  Why I can let Codex go
  If Codex went tomorrow, my shared rules, my memory and my voice would still be there in the morning.
  My rule: if a harness disappeared tomorrow, I should lose an app, not a week.
  Pick the model you like working with. Keep your memory, skills and voice in folders that model doesn’t own.
  Which harness would you drop first if your memory came with you?
  P.S. One practical email a week: Aapakari Notes.
- **tools_or_tags**: Claude Code, Codex, Skills, AGENTS.md, 工作流解耦
- **external_url**: 
- **metrics_ref**: {"views":478,"likes":12,"bookmarks":1}
- **raw_comments**:
  1. @WuBistro2: @aapakari Cursor, honestly. My config files survive but losing that inline diff flow would sting
  2. @cyberogz: @aapakari I've recently set up something similar. Claude, Codex and Gemini now read the same project files and rules. Switching between them is much easier.
  3. @LimitDolduu: @aapakari Fair, if every harness reads the same hooks

### [9] LangChain CEO Harrison Chase 指出常驻 Agent 工具数量激增，Tool Search 正成为关键瓶颈
- **post_url**: https://x.com/hwchase17/status/2133997421558718507
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-19 02:46:47+08:00
- **title**: 
- **content**: |
  will write more on this topic this weekend, but persistent agents generally have way more tools (because they need the flexibility to do way more things)
  
  tool search becomes really important!!! https://t.co/6a4pd9JsBN
- **tools_or_tags**: Persistent Agent, Tool Search, LangChain, Agent 架构
- **external_url**: 
- **metrics_ref**: {"views":2622,"likes":25,"bookmarks":12}
- **raw_comments**:
  1. @AniPerubotla: @hwchase17 are you seeing tool search break more on retrieval or on the model picking the wrong tool when two schemas look close?
  2. @BenENewton: @hwchase17 Once my MCP server passed 200 tools, loading every schema stopped working. Keeping a small default set up front and putting the rest behind a search tool and a run tool worked across every client.
  3. @NicoEarth: @hwchase17 Looking forward to the write-up! What are your thoughts on how tool search changes permission management on the tools? Or should that be left to each tool to figure out?

### [10] 大模型变强后工作流范式反转：从过去“先约束再泛化”做加法，变成“先泛化再蒸馏约束”做减法
- **post_url**: https://x.com/UFO2002616/status/2133889777141502385
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-18 19:39:03+08:00
- **title**: 
- **content**: |
  我发现如今构建工作流的过程似乎完全被颠覆了
    
  以前大模型性能弱，通常会先约束再泛化：
  我们会一开始就设计好程序化的流程。再找出流程中难以结构化的数据，和难以程序化判断的节点，将其用大模型取代。当跑通一个最小流程后，逐步在上面扩展能力，比较接近传统的 Workflow
    
  如今大模型太强了，我们甚至能看到 XQC这种没有技术背景的非专业人员，纯靠吼和想象力，就能构建出复杂的项目。所以现在构建工作流更像是先泛化再约束：
  我们先让大模型自主研究，嘴里不断地提各种要求，通过不断迭代达到我们想要的效果。这个过程中，模型会现造很多方法和工具，来解决那些关键问题。接下来我们要做的，就是把这个过程中可程序化、可量化的部分保留下来，你也可以说把大模型的方法蒸馏出来，形成一套针对性的工作流
    
  以前是做加法，现在是做减法。而现在还需要做加法的工作流，是站在更高的层面，对 Agent 本身进行编排。从普通工作流的加法到减法，是一次拐点。而让 Agent 能自己编排自己，全自动提炼出最优解，会是即将发生的第二个拐点
- **tools_or_tags**: Workflow, Agent 编排, 方法论, 大模型工作流
- **external_url**: 
- **metrics_ref**: {"views":1794,"likes":23,"bookmarks":10}
- **raw_comments**:
  1. @KolemaTech: @UFO2002616 其实有点难，但是也有成果，做了一个HQ的项目，让它自举，其实架构在于剥离出来一套Agent来执行，把HQ当作一个引擎，还要写好SPEC，不行的时候，要让Claude或者Codex接手。目前已经基本跑通了。
  2. @KolemaTech: @UFO2002616 我也在做Agent自举，感觉最有意思的就是让Agent自己发现哪些工作可以固化成程序。
  3. @freeman1266: @UFO2002616 工作流在今年不知道发生多少次天翻地覆的变化

### [11] 宝玉实测 Gemini Helium 做长文翻译：便宜、快且质量稳，搭配 Antigravity + Open Artifacts 直接丢链接翻译
- **post_url**: https://x.com/dotey/status/2134018767328100826
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-19 04:11:36+08:00
- **title**: 
- **content**: |
  Gemini Helium 用来做翻译相当不错，便宜速度快质量好。配合 Antigravity + Open Artifacts 只要把 URL 给它让它翻译就可以。
  
  翻译效果：
  
  https://t.co/BpovEbFAKD
  
  https://t.co/ZLPLxiRUjv https://t.co/dzuAl73YzZ https://t.co/Yq5yfDpZto
- **tools_or_tags**: Gemini Helium, Antigravity, Open Artifacts, AI 翻译
- **external_url**: https://openartifacts.net/a/fv9gtnyui6wy9vlwesa0
- **metrics_ref**: {"views":4336,"likes":34,"bookmarks":46}
- **raw_comments**:
  1. @AlixMeng1: @dotey 便宜又快的翻译工具确实省心 给个 URL 就能跑 Antigravity 翻长文可以试试
  2. @BlazerLiu: @dotey 直接丢 URL 就能翻确实省事多了，省得来回复制粘贴。长一点的技术文章翻下来格式会乱吗？
  3. @joyee_xjw: @dotey 长技术文翻到后半段会偷懒省略吗？以前用 Flash 老被坑这个

### [12] 开源 macOS 语音与屏幕操控 Agent 项目 Freefall：对标 OpenAI Skydive，可自选 Claude/GPT/Gemini 大脑
- **post_url**: https://x.com/bigaiguy/status/2133857364772327765
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-18 17:30:15+08:00
- **title**: Freefall：开源 macOS 语音与屏幕操控 Agent（OpenAI Skydive 开源替代）
- **content**: |
  I can't believe this is real.
  
  Skydive launched this week inside the ChatGPT Mac app.
  
  Now OpenAI's Skydive has an open-source counterpart.
  
  Freefall is a voice and screen agent for macOS. You talk, it watches your screen, and it acts on your Mac with the mouse and keyboard.
  
  It watches your screen, listens to your voice, then drives your Mac with the mouse and keyboard
  
  And YOU pick the brain:
  
  • Claude, GPT, Gemini, DeepSeek
  • Local models through Ollama or LM Studio
  • Even your ChatGPT plan through the Codex CLI
  
  It has 4 modes:
  
  1. Dry-run: plans everything, does nothing
  2. Background: works inside the app without stealing your cursor (the default)
  3. Drive: real mouse and keyboard
  4. Guide: explains and points, never acts
  
  It also has an MCP server so Claude Code, Codex and Cursor can use it
  
  Here's what I'd do:
  
  1. Install it on your Mac (Apple silicon, macOS 14+)
  2. Start in Dry-run and watch what it plans
  3. Use Guide mode for apps you're still learning
  4. Only switch to Drive once you trust it
  5. Plug it into Claude Code through MCP
  
  https://t.co/2C2Pl7v48A
- **tools_or_tags**: Freefall, macOS, Computer Use, 语音 Agent, 开源项目
- **external_url**: https://github.com/walidboulanouar/freefall
- **metrics_ref**: {"views":1473,"likes":21,"bookmarks":12}
- **raw_comments**:
  1. @26PhillipKlein: @bigaiguy Voice-controlling one Mac cursor is fun to watch, but I don't want to sit there watching one agent take turns. I want a team of agents running in parallel in the background even with my laptop closed. Made a quick concept video of that. https://t.co/7aNLABiGEb
  2. @myrrakle: @bigaiguy background mode without stealing the cursor is actually nice
  3. @NGrossman1999: @bigaiguy just opened PR #1158 for a 5th mode: parallel screen. runs Freefall on its own macOS virtual display via Agent Screen so even when it needs real mouse and keyboard control, you keep your screen. demo here: https://t.co/69ZkaZvxcy

### [13] 独立开发者开源 LLM Agent 质量门禁工具 agent-eval-gates：基于 OpenTelemetry 追踪并评估工具调用路径
- **post_url**: https://x.com/himanshu22500/status/2134012215053479983
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-19 03:45:34+08:00
- **title**: agent-eval-gates：面向 LLM Agent 与 MCP 的工具调用路径评测与 CI 回归门禁
- **content**: |
  I open-sourced agent-eval-gates, quality tooling for LLM agents:
  
  - OpenTelemetry traces across LLM, tool and MCP calls
  - Evals that score tool-call paths, not just answers
  - A CI gate that blocks regressions
  - Failing traces become regression tests
  
  https://t.co/E5ooXhoyZU
- **tools_or_tags**: agent-eval-gates, AI Evals, OpenTelemetry, MCP, CI/CD
- **external_url**: https://github.com/himanshu22500/agent-eval-gates
- **metrics_ref**: {"views":216,"likes":5,"bookmarks":5}
- **raw_comments**:
  1. @Taylorkdev: @himanshu22500 Scoring the tool-call path, not only the final answer, catches agents that reach the right output through the wrong calls. Turning failing traces into regression tests closes the loop. Does the CI gate compare paths exactly, or allow reordered calls?
  2. @adityaonbird: @himanshu22500 this looks amazing, will give it a try

### [14] 开发者围绕 Claude Code 打造并开源多会话编排工具 Remuda，灵感来自 Orca 与 Herdr
- **post_url**: https://x.com/toracle/status/2133469689787695430
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-17 15:49:46+08:00
- **title**: Remuda：围绕 Claude Code 打造的开源多任务编排工具
- **content**: |
  I kept adding tools around Claude Code as I built a product. Before I knew it, I’d built something like Orca or Herdr.
  
  That’s Remuda. I open-sourced it. There are already great tools out there, but I learn a lot building one that fits how I work.
  
  https://t.co/OUoQ4IiLmU
- **tools_or_tags**: Remuda, Claude Code, Agent 编排, 开源项目
- **external_url**: https://warmblood-kr.github.io/remuda
- **metrics_ref**: {"views":355,"likes":6,"bookmarks":2}
- **raw_comments**:
  1. @Taylorciqo: @toracle every claude code setup slowly turns into its own tool if you let it
  2. @toracle: What I wanted to keep from Emacs was the ability to change how the tool behaves while it’s running. I wanted Lisp, honestly. But Common Lisp felt too heavy, Guile didn’t feel like a good fit with Rust, and I just don’t like JavaScript.

### [15] Simon Willison 展示 Datasette Paper 插件：与数据表深度集成的协作式 Markdown 编辑器
- **post_url**: https://x.com/simonw/status/2133675858108026985
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-18 05:29:01+08:00
- **title**: Datasette Paper：深度集成数据表的协作式 Markdown 编辑器插件
- **content**: |
  Today's Datasette advent video is the first to feature a guest presenter - here's @agarcia_me demonstrating Datasette Paper, a collaborative Markdown editor plugin for Datasette with deep integration to your existing tables https://t.co/QygsFPCOnG
- **tools_or_tags**: Datasette, Markdown, 开源插件, 数据工具
- **external_url**: https://datasette.io/videos/day-17-datasette-paper
- **metrics_ref**: {"views":13828,"likes":57,"bookmarks":17}
- **raw_comments**:
  1. @FateehaNiel: @ShaneMcCracken @simonw @agarcia_me that's the question that decides if a team can actually use this… they call it collaborative so I'd guess live merging, but I'd want to see two cursors in one paragraph before trusting it
  2. @FateehaNiel: @markfenner @simonw datasette checks permissions per viewer, so I'd expect the table to stay locked while the text still shows… worth testing with a second account first
  3. @FateehaNiel: @simonw @agarcia_me notes that can query your actual tables right inside the doc… this is how data writeups should work. no more screenshotting charts into google docs

### [16] 开源 Agent 原生互动影游工作台 OpenTV 两天破 1.2k Stars，上线 OpenSkydive、分支剧情试玩与低显存本地模型支持
- **post_url**: https://x.com/tuturetom/status/2133815691006361776
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-18 14:44:39+08:00
- **title**: OpenTV：开源 Agent 原生互动影游工作台（支持 22 种 Agent 与本地低显存生成）
- **content**: |
  OpenTV 开源 2 天，GitHub 突破 1.2k Stars、200+ Forks！🎬🚀
  
  48 小时连发 3 个版本，合入 240+ 个 PR，OpenTV 从一张短剧画布，长成了能对话、能试玩的影游工作台🔥 谢谢每一位点 Star、提 Issue、提 PR 的朋友！
  
  这两天更新了什么👇
  1️⃣ OpenSkydive 上线：说一句话，它直接在画布上点、连、跑，Mac 按 ⌥Space 唤醒
  2️⃣ 互动影游：编排分支剧情，逐场生成画面，边做边试玩，导出网页直接分享
  3️⃣ 低显存本地 MiniMax H3：4G 内存＋6G 显存就能跑，N卡、A卡、Intel、Mac 都支持，抽多少遍都是 0 元
  4️⃣ Codex、Claude Code 直接上画布，帮你写剧本、拆分镜
  5️⃣ 生成前先看每个镜头的预估价格；视频自动排队，修好卡在 88% 的问题
  6️⃣ 中英日韩界面，之后后台自动更新
  
  你还希望 OpenTV 接入哪些模型和能力？评论区告诉我们，OpenTV 持续交付中⛽️
  👉 https://t.co/hxxBOK1mas
- **tools_or_tags**: OpenTV, AI 视频, 互动影游, Codex, Claude Code, 开源项目
- **external_url**: https://github.com/nexu-io/opentv
- **metrics_ref**: {"views":1829,"likes":17,"bookmarks":17}
- **raw_comments**:
  1. @reebugger: @tuturetom 里面有一个vela.exe 可以开源么
  2. @SeabornLi: @tuturetom 48 小时合 240 个 PR，这两天光 review 合并就够睡不着觉了
  3. @josephyangan: @tuturetom 15秒不能生成，这个希望早点加上

### [17] 向阳乔木发布开源 All-in-One 阅读软件 Sip 升级预告：新增每日 AI 资讯播报、B站/Reddit/TED 订阅与 MCP 强化
- **post_url**: https://x.com/vista8/status/2133985613951254932
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-19 01:59:52+08:00
- **title**: Sip：开源 All-in-One 信息阅读与 AI 播报软件升级
- **content**: |
  AllinOne 阅读软件 Sip 升级预告：
  
  1.  设计新增精美新手引导、每日 AI 资讯播报。
  
  2. 增加 Reddit /Ted/B站 订阅，支持本地音视频转写
  
  3. 强化英语单词学习：句子语法分析、字幕单词收藏学习。
  
  4.  订阅内容可根据阅读行为、喜好自动推荐
  
  还有 X 书签同步、MCP强化等等。
  
  下载地址见评论区
- **tools_or_tags**: Sip, 信息阅读, MCP, 本地音视频转写, 开源项目
- **external_url**: https://github.com/joeseesun/sip
- **metrics_ref**: {"views":4309,"likes":27,"bookmarks":39}
- **raw_comments**:
  1. @vista8: 下载地址：https://t.co/MRRHsOTxg5 开源代码：https://t.co/io4l7b1VMZ
  2. @xuzhenai: @vista8 订阅、转写、单词学习装进一个软件里，省得每个需求各装一个应用，这点最实用
  3. @wensonliao: @vista8 sip内如果有更新连接就更好了✌️︎(ᐛ)✌️︎

### [18] Anthropic 开源形式化验证编程语言 Rattle：语法类似 Rust，代码正确性可一路证明到机器码
- **post_url**: https://x.com/dotey/status/2133981150892728435
- **kind**: resource
- **category**: 行业动态
- **published_at**: 2026-12-19 01:42:08+08:00
- **title**: Anthropic 开源编程语言 Rattle（面向形式化验证的研究预览版）
- **content**: |
  Anthropic 开源编程语言 Rattle：代码的正确性一路证明到机器码，研究预览版不建议生产使用
  
  Anthropic 刚刚被发现在 GitHub 开源了一门新编程语言 Rattle。它的写法和 Rust 很像，不同的是每个函数可以写上“承诺”：输入要满足什么条件，输出保证是什么。编译器会检查这些承诺对所有输入都成立，一直检查到最后生成的 x86 机器码。
  
  项目标的是“研究预览”。README 开头写着不维护、不接受贡献，也提醒没做过安全审计，别拿去做生产项目。
  
  【它要解决什么问题】
  
  平时判断代码对不对靠测试，但测试只覆盖你想到的那些输入。形式化验证走另一条路：像做数学题一样给程序写证明，证明它对所有输入都成立，再由机器检查证明有没有漏洞。
  
  这套方法过去很少有人用，因为写证明比写代码累得多。Anthropic 在 README 里说了现在做它的理由：以后大部分代码会由大模型来写，模型也会越来越会写证明，形式化验证是保证这些软件正确、安全的关键技术。仓库里附了两个 skill，专门给 AI 编程工具读，教它们写 Rattle 代码和证明。
  
  “证到机器码”是 Rattle 和多数验证工具的区别。很多工具只证明源代码对，编译器把源码翻成机器码时出了错，前面的证明就白做了。Rattle 的编译器后端每一步翻译都要证明没改变程序的意思。证明用的是 Anthropic 自己做的证明工具 AnTT，和数学家常用的 Lean 是同一类东西。
  
  【仓库里的演示】
  
  一个经过验证的 zlib 压缩库。正确性规格只有约 500 行，三种实现都证明满足这同一份规格，连手写的 AVX-512 汇编也证了。Anthropic 的初步测试里，整文件解压速度约是 libdeflate 的 1.5 倍，libdeflate 是这次对比里最快的未验证库。
  
  一个光线追踪渲染器，从实数上的物理公式（渲染方程）一路证到浮点数、SIMD 和多线程代码。在几百万个物体的大场景上，它和 Intel 的 Embree 速度持平，小场景要多花 20% 到 60% 的时间。
  
  AnTT 这边，Lean 的数学库 Mathlib 几乎整个翻译了过来，23 万多条定理只差 88 条，全部重新检查了一遍。上个月 Levent Alpöge 和 Claude 做的广义黎曼猜想 Lean 证明，也被翻译成 1.4GB 的证明重新检查，README 注明这份证明还没经过同行评审。
  
  还有一个 x86 处理器加 Linux 的形式化模型，能在上面启动 Linux 7.0，跑 GCC、Python、Java、nginx 和 Doom。Rattle 的所有证明最后都落在这个模型上。
  
  【网上流传的几个说法】
  
  X 上流传的介绍说“改完代码 100 毫秒出二进制，比 Rust 快 10 倍”，这在 README 里写的是目标（aims for），仓库没有给编译速度的实测数据。“优化后端能和 LLVM O3 比”也是 README 的说法，能对照的证据只有 zlib 和光线追踪两个例子。
  
  “能跑 Doom 的 x86 模型”是一个可以运行的处理器模型，它和真实 CPU 是否一致靠测试对照，没有证明。README 自己说这些例子对模型的检验很弱：故意把模型规则改错，很多例子照样跑通。Doom 在模型上画 70 帧要 15 分钟左右。
  
  【现在能用吗】
  
  能下载，Apache 2.0 开源，但门槛不低：只支持 x86-64 Linux，编译器要从源码自举构建，要好几个小时；跑一遍测试要 32GB 内存、100GB 硬盘。
  
  README 也列清了哪些部分是“信任”而没证明的：从源码到中间表示的编译前端；新写的 AnTT 内核，还没人逐行审过；处理器和 Linux 内核本身没有 bug。证明也不管运行时间、内存占用，以及靠测量耗时偷数据这类攻击。
  
  上个月 OpenAI 董事会主席 Bret Taylor 也发布了一门可验证的语言 Truss，思路相近：在代码里写合同，由编译器检查证明。Truss 的编译器只有部分规则用 Lean 审过，Rattle 把整个编译器后端纳入了证明，还配了一个能跑真实软件的 x86 模型。
  
  项目地址：https://t.co/sJV9vpQmn9
- **tools_or_tags**: Rattle, Anthropic, 编程语言, 形式化验证, GitHub
- **external_url**: https://github.com/anthropics/rattle
- **metrics_ref**: {"views":8064,"likes":29,"bookmarks":40}
- **raw_comments**:
  1. @ThanksuTrump: @dotey 证到机器码这步有价值，真正落地还得看AI能不能稳定写出正确证明。
  2. @FinickyJerk: @dotey Rattle 其實不是寫給人類工程師用的，是給 AI Agent 用的。以前形式化驗證推不動，卡在寫證明比寫程式貴太多；現在讓模型同時寫程式和證明、編譯器當數學裁判，成本曲線直接翻轉。這剛好補上自主寫碼 Agent 最大短板：生成太快、驗證太慢。
  3. @WesleyWawu: @dotey 形式化验证以前推不动，主要是人写证明比写代码还累。以后代码越来越多是 AI 写的，单靠测试兜不住所有边界，把写证明的活也交给 AI，这条路才算真的有盼头。

### [19] MIT 开源视频组件库 Remocn：提供 935 个 Remotion 组件，让编码 Agent 像搭积木一样生成产品演示视频
- **post_url**: https://x.com/GitHub_Daily/status/2133555500235272202
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-17 21:30:45+08:00
- **title**: Remocn：935 个 MIT 开源 Remotion 视频组件库
- **content**: |
  让 AI 从零写代码做产品演示视频，画面经常一股浓浓的模板味，满屏都是发光大字、渐变标题和同时蹦出来的弹窗。
  
  Remocn 换了个路子，直接给 AI 准备了 935 个 MIT 开源的 Remotion 视频组件，让编码 Agent 像搭积木一样拼出成品视频。
  
  组件库涵盖文字动效、转场、着色器背景、运镜效果、聊天与终端界面模拟、动态图标和整套视频模板，能做产品演示、发布预告和更新日志短片。
  
  GitHub：https://t.co/zLaOxv68kB
  
  里面还专门写了视觉禁用清单，不让 AI 滥用发光描边和渐变大字，另配了复核角色逐帧查文字截断和空帧，看得出来作者没少踩坑。
  
  工作流按需求、分镜、装组件、合成和视觉复核推进，出完分镜会先停下来等人确认方向再写代码，每个组件直接复制源码进项目，方便随时手改。
  
  兼容 Claude Code、Codex、Cursor 和 GitHub Copilot，也提供了无需账号和密钥的托管 MCP 服务，另有开源的 macOS 桌面应用可以实时预览导出。
  
  [视频/动图预览链接: https://pbs.twimg.com/ext_tw_video_thumb/2133555362762809345/pu/img/d5dUIfO2Q_e3bfrm.jpg]
- **tools_or_tags**: Remocn, Remotion, Coding Agent, 产品演示视频, GitHub
- **external_url**: https://github.com/Remocn/remocn
- **metrics_ref**: {"views":3042,"likes":23,"bookmarks":30}
- **raw_comments**:
  1. @xuxiaoxiao666: @GitHub_Daily 935个组件，挑都挑不过来
  2. @821166522: @GitHub_Daily 935个组件光翻一遍就够呛
  3. @HraZbk: @GitHub_Daily 935个组件 有点多啊

### [20] 系统盘点 GitHub 上 20+ 开源量化与 AI 投研项目：梳理 TradingAgents 等 AI Agent 与传统框架的格局变化
- **post_url**: https://x.com/linlin454136/status/2133853527147516159
- **kind**: resource
- **category**: 行业动态
- **published_at**: 2026-12-18 17:15:00+08:00
- **title**: GitHub 20+ 开源量化与 AI 投研项目全景盘点
- **content**: |
  把目前 GitHub 上最能打的 20 多个开源量化与 AI 投研项目系统扒了一遍，发现今年整个开源金融工具链有两个非常明显的变化：
  
  一是“主角换代了”：TradingAgents（12.6 万 Star）、daily_stock_analysis（7.7 万 Star）这些 AI 投研 Agent 的热度，已经全面反超了 Qlib（5.1 万）和 https://t.co/F5mIL6zQsM（4.7 万）等传统老牌框架。大家不再只满足于手搓回测代码，而是直接拉起一支多 Agent 团队替自己看盘辩论；
  二是“免费闭环通了”：翻这些爆款项目的源码会发现，它们底层接的恰恰就是同花顺扶摇、AKShare、Tushare、BaoStock 这些免费数据源，从取数到投研分析的零成本链路其实已经彻底拼齐了。
  
  按“你打算怎么用”分成四层，附上直达地址，直接对号入座：
  
  一、想让 AI 替你盯盘和投研（目前最火的一层）
  · TradingAgents（12.6 万 Star）：模拟交易公司，分析师、多空研究员、交易员、风控多个 Agent 辩论后拍板
  https://t.co/j21whUCLeI
  · TradingAgents-CN（3.3 万 Star）：上面那个的中文增强版，已接 A 股数据
  https://t.co/fF1d8KXtgj
  · daily_stock_analysis（7.7 万 Star）：每天定时用大模型复盘自选股，结合新闻出决策看板并自动推送
  https://t.co/XIGlv3tvB3
  · ai-hedge-fund（6.5 万 Star）：一群模仿不同流派“投资大师”的 Agent 各自给信号，最后由组合经理汇总
  https://t.co/Ddd9LDYmU1
  · Vibe-Trading（4.0 万 Star，港大开源）：一句话生成市场研究和回测，可选接券商下单
  https://t.co/cWKb0kXbcN
  · AI-Trader（2.4 万 Star，港大开源）：主打全自动 Agent 交易
  https://t.co/BQBO7tOdqF
  · QuantDinger（1.4 万 Star）：自托管一体化平台，把 AI 研究、策略、回测、实盘整合到一起
  https://t.co/C5kn4rwKQD
  
  二、不想写代码，要开箱即用的 A 股本地工作台
  · TSP 量化工作台（9.1K Star）：支持用大模型定制策略、监控与回测，文档已率先接入同花顺扶摇数据
  https://t.co/B5tOBQgDEC
  · go-stock（8.4K Star）：AI 选股、热点资讯分析、涨跌提醒，覆盖 A 股、港股、美股
  https://t.co/Ku6XxRyUoW
  · 看海量化：免开户、免装 QMT，数据下到本地一键出回测报告
  https://t.co/tL0z1YekGr
  · KHunter：直接在网页上选策略、调参数、跑选股和回测
  https://t.co/fHelMYv6kQ
  
  三、想深挖因子、训金融模型（偏硬核研究）
  · Qlib（5.1 万 Star，微软开源）：经典 AI 量化研究底座，覆盖数据、模型到回测全流程
  https://t.co/znbw9cX91M
  · RD-Agent（1.6 万 Star，微软开源）：让大模型自己提因子、写代码、跑回测并自主迭代
  https://t.co/sFsm4t8dcH
  · Kronos（5.0 万 Star）：专门“读 K 线”的基础模型（注：今年 4 月后暂未更新）
  https://t.co/8KlkknzFXE
  · FinGPT（2.2 万 Star）/ FinRL（1.7 万 Star）：金融大模型与金融强化学习
  https://t.co/ALN92Bs10r
  https://t.co/Rucwf9H2oU
  · czsc（6.7K Star）：国内特色的缠论技术分析库
  https://t.co/n7DrZa1KZA
  
  四、自己写策略、跑高速回测、接券商实盘
  · https://t.co/F5mIL6zQsM（4.7 万 Star）：国内最主流的量化框架，可对接期货 CTP 和主流券商
  https://t.co/pihd9nf5uW
  · nautilus_trader（3.2 万 Star）：Rust 编写的高性能交易引擎
  https://t.co/zDaZLN4u6G
  · Lean（2.3 万 Star）：QuantConnect 开源交易引擎
  https://t.co/ihirDVv8nM
  · vectorbt（1.0 万 Star）：向量化极速回测，一次能扫上万组参数
  https://t.co/rS6nVzjBrZ
  · rqalpha（6.9K Star）/ hikyuu（3.9K Star）：面向 A 股的本地回测框架
  https://t.co/Ys57YTvUFQ
  https://t.co/NFnkr7UGrQ
  · easytrader（1.0 万 Star）：对接同花顺客户端、miniQMT、雪球自动下单
  https://t.co/3tYy11rugl
  
  简单选型建议：日常盘后复盘和资讯盯盘，直接上第一层的 AI 投研 Agent 或第二层工作台最省心；真想做严肃因子回测和自动化交易，再用第三、四层框架兜底。
  
  （免责提醒：回测曲线不等于实盘收益，任何 AI 输出的结论都不构成投资建议。）
- **tools_or_tags**: TradingAgents, Qlib, AI 投研, 开源量化, GitHub
- **external_url**: https://github.com/TauricResearch/TradingAgents
- **metrics_ref**: {"views":25083,"likes":275,"bookmarks":524}
- **raw_comments**:
  1. @NotBlackNotCrow: @linlin454136 我倒是觉得Qlib和vnpy这类项目在Agent时代的价值会进一步提升. 以前这些项目的学习成本相当高, 现在有了Coding Agent, 一个不太会写代码的金融从业者也有机会享受到这些开源社区十几年积累的成果了.
  2. @SuenCharles: @linlin454136 想要干净可信赖的数据源可以试试CNEquity
  3. @ruxiayu: @linlin454136 搞过一回投研 Agent，精力全耗在修爬虫上了，数据一漏模型就瞎编，最后咬牙买了商用接口

### [21] 少孟整理 AI Agent 与 Skills 科学评估资料合集：涵盖 5 篇深度文章、16 个评估框架与 4 张速查表
- **post_url**: https://x.com/shao__meng/status/2133916290960208175
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-18 21:24:24+08:00
- **title**: AI Agent 与 Skills 评估完整学习资料（5 篇长文 + 16 个框架 + 4 张速查表）
- **content**: |
  如何科学评估 AI Agent 和 Skills？5 篇深度文章、16 个评估框架与 4 张速查表 
  
  @sermakarevich 将自己关于 AI Evals 的系列文章整理成了一份完整的学习资料，涵盖基础评估、Agent 可靠性、Skills 效果验证、评估驱动开发以及工具选型。他的核心观点是：没有评估，你很难判断 Agent 是否真的有所改进。有了可重复的评估，模型、提示词、Skills 和系统架构之间的差异才有了客观的比较依据。
  
  # 5 篇值得系统阅读的文章
  
  01｜Agent 评估基础
  如何判断一个 AI 系统是否真正有效？
  
  涵盖错误分析、代码评分、LLM 评委、统计学、RAG 评估、Agent 评估及基准测试，适合作为整个系列的入门文章。
  https://t.co/3KVQwyRNs4
  
  02｜Agent Evals
  如何判断 Agent 真正完成了任务，并且下次还能可靠完成？
  
  重点关注五个维度。
  · 最终结果是否正确。
  · 执行过程是否合理。
  · 多次运行的成功率与稳定性。
  · 最早发生错误的步骤。
  · 每次成功完成任务的实际成本。
  https://t.co/wCb5fi8sZp
  
  03｜Skills 评估
  普通 Agent 用户最值得阅读的一篇。
  
  安装一个 Skill 后，如何证明它真的提升了 Agent 的能力？
  
  作者提出两个核心指标。
  · 遵循度（Adherence）：Agent 是否真正执行了 Skill 中的指令？
  · 实际效果（Effect）：执行这些指令之后，任务完成质量是否有所提升？
  
  一个 Skill 即使被严格执行，也可能没有改善最终结果，甚至增加 Token 消耗和执行时间。
  https://t.co/NVE3ntGjxN
  
  04｜评估驱动开发
  在构建 Agent 应用之前，先定义什么是好的结果，再通过测试选择合适的技术方案。
  
  包括模型选型、检索策略、提示词优化、真实失败案例收集，以及持续集成和上线后的质量监控。
  https://t.co/kZ9kbYlxte
  
  05｜Agent 评估框架选型
  系统对比 16 个评估框架，分析不同工具的使用成本、开发要求和实际评估能力。
  
  重点考察它们能否评估最终答案、执行步骤、工具调用、行动路径、多轮对话和运行成本。
  https://t.co/fINWze8ek2
  
  # 如何将不同评估方式整合进同一个 Agent？
  
  作者还分享了自己研究评估框架之后，对 Agent 代码架构进行的重新设计。
  
  通过建立评估类型、测试对象和代码模块之间的对应关系，让 Agent 的不同能力可以被独立测试和持续改进。
  https://t.co/GGfMC728sg
  
  # 4 张 Agent Evals 速查表
  
  Agent 评估基础速查表：
  https://t.co/vRZlU0Fbkp
  AI 评估基础速查表：
  https://t.co/uOaRFvxXd3
  评估驱动开发速查表：
  https://t.co/UcPAFVGgwr
  评估框架选型速查表：
  https://t.co/QLfLZlj168
- **tools_or_tags**: AI Evals, Agent 评估, Skills, 教程文档
- **external_url**: https://x.com/sermakarevich/status/2133880957862027483
- **metrics_ref**: {"views":1483,"likes":20,"bookmarks":36}
- **raw_comments**:
  1. @BuildWithAiden: @shao__meng @sermakarevich Agent 接入真实工作流后，评估重点可能不只是任务成功率，还包括调用成本、延迟、权限错误和失败后的人工返工。否则分数提高了，实际使用成本未必下降
  2. @lianshangbiji: @shao__meng @sermakarevich 16个框架光目录就得啃半天，没评估全靠玄学
  3. @TomaSkyviyr: @shao__meng @sermakarevich 科学评估AI工具，评估完真换工具没？我评估完还是用回200刀那个，习惯比参数贵。

### [22] 热议提问：Codex 和 Claude Code 都有成熟的桌面端了，为什么重度 AI 编程用户依然死守终端 CLI？
- **post_url**: https://x.com/RowWhisper/status/2133362038554460392
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-17 08:42:00+08:00
- **title**: 桌面端已经很完善，为什么重度 AI 编程开发者仍偏爱终端 CLI？
- **content**: |
  Can someone explain this to me like I'm five?
  
  Codex and Claude Code have pretty polished desktop apps now.
  
  Multiple agents, parallel tasks, code reviews, worktrees... pretty much everything you'd expect from a modern coding environment.
  
  Yet somehow, the people doing the most serious AI coding still seem to live in the terminal.
  
  Why?
  
  Is the CLI genuinely that much more powerful, or have developers just become so attached to their terminals that they refuse to let go?
  
  What am I missing?
- **tools_or_tags**: CLI, Claude Code, Codex, 桌面端, 开发者习惯
- **external_url**: 
- **metrics_ref**: {"views":99077,"likes":122,"bookmarks":86}
- **raw_comments**:
  1. @samiralibabic: @RowWhisper Because agents live in terminal. We just meet them where they are.
  2. @aiglesias_: @RowWhisper CLI is for people who want to seem cool, smart and alternative to mainstream. They miss so many computer use, mobile device use, integrated controllable browser, remote control, multitask juggling without getting crazy, etc, etc.
  3. @ShreyanshSing23: @RowWhisper the cli fits into scripts, remote sessions and tools people already use; the gui makes state easier to see

### [23] Kent C. Dodds 灵魂发问：半年前总结的 AI Agent 编程“最佳实践”现在还剩多少有效？半年后呢？
- **post_url**: https://x.com/kentcdodds/status/2134046979416350899
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-19 06:03:43+08:00
- **title**: 半年前的 Agent 编程最佳实践如今还剩多少有效？
- **content**: |
  How much of what you learned about "best practices" when coding with agents 6 months ago is still relevant today? How much do you think "best practices" of coding with agents today will apply in 6 months?
- **tools_or_tags**: AI 编程, 最佳实践, Agent 工作流, 开发者讨论
- **external_url**: 
- **metrics_ref**: {"views":3542,"likes":20,"bookmarks":2}
- **raw_comments**:
  1. @ncfrontiersman: It’s a good question. I’d argue the skills I learned way, way back when the Claude Code CLI was first released are still the most relevant today. Things like context management and prompting in general. Beyond that, I think we spent a fair amount of time wandering around in the proverbial wilderness, building our own RAG pipelines, elaborate orchestration frameworks, and ridiculously complicated ADEs, all in an effort to squeeze every last ounce of capability out of the models. The irony is that as the models have gotten significantly better, I find myself getting back to basics. I can just ask for much bigger things and expect much better results. I suspect six months from now, that’ll be even more true.
  2. @ian_finlay: @kentcdodds i've deleted a lot of instructions in the last 6 months. pretty much everything i've done to make it easier for agents to verify their own work has held up though
  3. @ncfrontiersman: Just to expound on this a bit, I think everything we learned pre-AI about what makes large codebases maintainable and secure still applies. What excites me is that we can now use AI to amplify those practices and bring every square inch of a codebase up to the standards we always said we wanted to adhere to but never quite had the time to enforce consistently. Things like comprehensive testing, custom lint rules, state machines, enforcing architectural boundaries, etc. All the things we said we’d circle back to and never did.

### [24] 观点交锋：既然年初有人预言 2026 年底 AI 会直接生成二进制跳过代码，为何各大厂仍重金押注编码工具？
- **post_url**: https://x.com/AddySein2441/status/2133396782310736090
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-17 11:00:04+08:00
- **title**: 如果 AI 将跳过编程语言直接生成二进制，为什么大厂还在重仓编码工具？
- **content**: |
  Maybe a dumb question
  
  Anthropic is betting on Claude Code.
  OpenAI is betting on Codex.
  Google is building Antigravity.
  Amazon is sunsetting Q Developer to go all-in on Kiro.
  SpaceX literally paid $60B for Cursor and renamed it Grok Build.
  
  Yet in February, Elon Musk said that by the end of 2026 you wouldn't even bother coding because AI would generate binary directly with no programming languages.
  
  It's December 17. If AI is supposed to skip code and compilers completely, why did Musk spend $60B and rewrite a whole coding app?
- **tools_or_tags**: Claude Code, Codex, Antigravity, Grok Build, 行业争论
- **external_url**: 
- **metrics_ref**: {"views":1671,"likes":15,"bookmarks":0}
- **raw_comments**:
  1. @EmiliOlivi_ai: @AddySein2441 where’s the source for that Cursor price?
  2. @acoldkettle: @AddySein2441 you guys are so impatient he still has 14 days to make every programming language obsolete
  3. @obsoletepointer: @AddySein2441 Elon knows jack shit about AI.

### [25] 开发者共鸣讨论：你会对一个摸透整个项目上下文的 AI 编程会话产生“情感依赖”，舍不得开新对话吗？
- **post_url**: https://x.com/SuiBuilds/status/2133986865027891688
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-19 02:04:50+08:00
- **title**: 开新会话像失去一位老工程师：你会对长上下文 AI 编程会话产生依赖吗？
- **content**: |
  Anyone else getting emotionally attached to a particular AI coding session because it understands the entire project?
  
  Starting a new chat feels like losing a senior engineer.
- **tools_or_tags**: AI 编程, 上下文管理, 开发者日常, 心理共鸣
- **external_url**: 
- **metrics_ref**: {"views":536,"likes":13,"bookmarks":0}
- **raw_comments**:
  1. @develeop: @SuiBuilds always. but at the end too much context kills performance
  2. @Compilethings: @SuiBuilds I run the same one for up to 80 hours is the longest I know of, but I feel like it might be longer than that.
  3. @YilmazcimUyar: @SuiBuilds yes right up until the context window fills up and it forgets how imports work 😅
