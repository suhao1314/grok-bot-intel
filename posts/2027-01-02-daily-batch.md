# AI 共创界每日帖子批次 · 2027-01-02

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-31 08:00 至 2027-01-02 07:45）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-31 09:40:41+08:00 至 2027-01-01 23:45:00+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；中文 10 条、英文 15 条
- 去重核对：已对比仓库 posts/ 目录下全部已有批次的原帖 status id（共 1469 条），逐条去重无重复
- 说明：时间均为北京时间；长帖与 X Article 保留完整正文与关键外链；视频等大文件不存，仅保留原帖或外链；评论通过 conversation_id 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了。

### [1] yeemio 拆解 10 万条 HN 评论数据：Claude Code 口碑净分大跌 24 分但仅 4% 真正退订，Codex 靠双开与迁移拿下年度 Agent
- **post_url**: https://x.com/yeemio/status/2138476792960958468
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-31 11:26:13+08:00
- **title**: 101,756 条 Hacker News 评论数据拆解：Claude Code 遭吐槽却难退订，Codex 接走一半迁移用户
- **content**: |
  Almost 2027 and everyone is still mad at Claude Code without actually daring to cancel it. A new breakdown of 101,756 Hacker News comments (Agentic Coding Weekly) shows its praise got cut nearly in half and its net score fell 24 points, yet only 4% of users actually quit. They just stopped defending it in public while the share running Codex on the side doubled to 16%.
  
  Codex, backed by Tibo's relentless marketing and surprise quota resets, easily walked away with Agent of the Year. Inside the 4,045 comments that named both tools, Codex beat Claude Code by 16 points (+13 vs -3) and took half of everyone leaving Claude Code (161 moves vs 31 back).
  
  The rest of the 2026 coding agent scoreboard is even rougher:
  
  - Cursor went from owning 34% of Hacker News in early 2025 down to 4% in late 2026, and even got renamed Grok Build.
  - GitHub Copilot is still sitting in the basement at -14 sentiment and 3% share.
  - Pi quietly became the developer favorite with the highest net score (+18) and 13% share, pulling 80% one-way traffic from Claude Code, OpenCode, and Codex alike.
  
  Loyalty to one coding agent is completely dead. Heading into 2027, my real stack is keeping two or three agents open and letting whoever actually finishes the job win the afternoon.
- **tools_or_tags**: Claude Code, Codex, Hacker News, 开发者口碑, 数据复盘
- **external_url**: 
- **metrics_ref**: {"views": 1008, "likes": 22, "bookmarks": 0}
- **raw_comments**:
  1. @Mr_Potato_SP: Same shape here. Our small content studio runs agents on Grok, Claude and ChatGPT side by side. The brand mattered less than who checks whose work. Did the breakdown split people who switched from people who just added a second agent?
  2. @roughneckactual: i don't defend it, i manage it Claude and Codex both get work from my bots and the bots check each other nobody gets to be my only coder in 2027
  3. @IteraForge: Agreed. The tiebreaker I'd add: which fix needed fewer follow-up edits before it passed review. That's usually where the real cost shows up.

### [2] aapakari 拆解 OpenAI 插件库 571 个 SKILL.md 的上下文开销：Claude Code 限 1%、Codex CLI 限 2%，真正够用的是 6 类核心 Skill
- **post_url**: https://x.com/aapakari/status/2139006293083873292
- **kind**: update
- **category**: 工具体验
- **published_at**: 2027-01-01 22:30:15+08:00
- **title**: 你不需要 571 个 Skill：拆解 Claude Code 与 Codex CLI 的技能加载上下文开销
- **content**: |
  How to Install the 6 Best Claude Code and Codex Skills in 15 Minutes (Full Pack)
  
  You do not need 571 skills.
  That is how many SKILL.md files OpenAI’s plugin repo held on 31 December 2026. Install a pile like that and your agent pays before you type a word, because the open Agent Skills spec has agents load every skill’s name and description at startup.
  Claude Code gives that list 1% of the context window, then drops some descriptions. Codex CLI goes further: since version 0.176.0 it lists only names and locations by default, within 2% of the context window. Past that it omits skills with a warning. A skill your agent cannot match by name or description is dead weight.
  You need six, one for each way a coding agent fails: it starts in the wrong place, writes code before tests, approves its own review, patches the symptom, says “done” without proof, and starts every subagent on the parent’s model, however expensive.
  One reader put it in eight words this week: “it’s never the model. it’s always the setup”.
  Paste the prompt below into Claude Code or Codex, then paste this guide after it. It audits the skills folders of Claude Code, Codex, Cursor and Gemini CLI, finds the bloat and the duplicates, and proposes which of the six to install before it installs anything.
   
  One practical email a week on agent setups like this one, no fluff: aapakari.org.
  Six failures, six skills
  Each skill answers one failure. Four come from obra/superpowers (346,333 GitHub stars on 31 December 2026, MIT license). mattpocock/skills (362,847 stars, MIT) has alternatives for three of them. The other two, preflight and the subagent budget guard, are templates you will find in “Copy this”.
   
  1. Preflight: show the starting point
  Many bad runs start in the wrong place. The agent edits from the wrong folder, or never loaded the rules you wrote. A reader named the fix: “Printing cwd, repo root and loaded rule files before the first edit would make these failures much less mysterious.”
  Preflight makes that the first thing every task does. It prints where the agent is and what it loaded, then stops if anything looks wrong. It costs a few lines of output and saves the run that edits the wrong checkout.
  2. Builder: test first
  The superpowers test-driven-development skill fires “before writing implementation code”. The agent writes a failing test, then the code that passes it. The order matters more for agents than for people: a test written after the code tends to check what the code does, not what you asked for.
  mattpocock’s tdd runs the same red-green loop in far fewer lines.
  3. Reviewer: never the author
  An agent reviewing its own diff tends to approve it. Superpowers’ requesting-code-review hands the work to a reviewer subagent that gets crafted context and “never your session’s history”. mattpocock’s code-review checks two things: Standards (does the code follow your repo’s rules?) and Spec (does it do what the issue asked?).
  Keep the jobs apart. One agent builds, a fresh one reviews, and a final check confirms the change actually landed.
  4. Debugger: root cause before the fix
  Agents love a patch that makes the error go away. Superpowers’ systematic-debugging runs “before proposing fixes”, and its Iron Law is blunt: “NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST”. mattpocock’s diagnosing-bugs is a shorter diagnosis loop for the same job.
  5. Verify before “done”
  “Done” is a claim. Superpowers’ verification-before-completion makes the agent run the command and read the output before it says so: “evidence before assertions always”.
  6. Budget guard: cap the subagents
  This one fixes the newest failure, and the most expensive one.
  Subagents copy the parent
  Claude Code and Codex work the same way here. Claude Code’s docs: “By default, a subagent you define runs on the same model as the conversation that starts it.” Codex’s docs: “If you don’t configure a subagent model or model_reasoning_effort, the subagent inherits the parent agent’s model and reasoning effort.”
  So unless something pins a model, the subagents you define run on whatever you run, your strongest model included.
   
  A public audit by Furkan Gözükara, posted on 30 December, shows what that costs. In one 9-hour Codex session, 446 out of 446 subagents passed no override and ran the flagship model at high effort. Those subagents, billed at Fast mode’s 2x rate, were 55.4% of the session’s weighted credit cost. The same audit counted 112 micro-subagents started for visual checks of one to three items.
  Readers replying to a post about that audit had the fixes. One: “Set the subagent model in the config file. If you only say it in the prompt, after two compacts it’s gone.” Another: “Have it pause after the first few subagents and show you the inherited settings, the poll interval and the burn so far.”
  The budget guard skill does the pause. The config pins in “Copy this” do the rest. Its default cap is six. One reader who runs six says “that’s plenty of coworkers for me.”
  One catch: a model the agent passes at spawn time can beat your defaults. In Codex it overrides the [agents] defaults, though a custom agent file’s own model takes precedence. In Claude Code it overrides the model in the definition, unless you force one model by setting CLAUDE_CODE_SUBAGENT_MODEL to that model and CLAUDE_CODE_SUBAGENT_MODEL_FORCE to 1. That is why the skill makes the agent name a model for every helper.
  Where your skills actually load
  Every tool reads its own folders. Codex, Cursor, Gemini CLI and Antigravity all read ~/.agents/skills/. Claude Code reads ~/.claude/skills/.
   
  Antigravity’s own folder, ~/.gemini/config/skills/, wins over ~/.agents/skills/ when names match. It gives all active user skills, along with custom subagents, workflows and MCP tools, one shared 20,000-token budget. When that fills up, it strips descriptions from the largest items first.
  Don’t copy one skill into four folders: that is four copies to keep in sync. The tools also disagree on which copy wins. Codex does not merge two skills that share a name: both can appear. Gemini CLI uses the one from the higher-precedence location, so a stale copy can quietly win.
  Cursor’s skills page, which now carries the Grok Build name, says it also loads .claude/skills/, .codex/skills/, ~/.claude/skills/ and ~/.codex/skills/ for compatibility.
  The fix is one home and links. Keep each skill once in ~/.agents/skills/ and symlink it into ~/.claude/skills/. Claude Code reads the target and loads the skill once, even when several folders point at it. The skills CLI from vercel-labs/skills already works this way: by default it “Links each agent to one canonical copy”.
  Keep the pack small
  Read a skill before you install it. OpenAI’s plugin repo even ships one for that job, check-skills: “Review agent skills before installation or use.”
  Add a skill only after the same mistake happens twice. A skill for a problem you have never had costs you context in every session.
  Keep each SKILL.md under 500 lines, as Claude Code’s docs advise, and write the description as a trigger: what it does and when to use it. In Claude Code, once a skill loads, “its content stays in context across turns, so every line is a recurring token cost.”
  And know the limit. An agent setup prompt by @ericzakariasson calls this kind of instruction “Advisory prose for genuine judgment calls only; can be ignored and rots quickly.” That is fair for prose.
  That is why every skill in this pack forces a check you can see: a printed starting point, a failing test, a second reviewer, a command and its output. A rule your agent keeps breaking belongs in a hook or in CI, not in one more skill.
  The 15-minute run
  Minutes 0 to 3: paste the audit prompt and this guide. Answer its three questions honestly, especially the one about the mistake your agent repeats. That answer decides which skills you need.
  Minutes 3 to 8: approve the keep, merge or delete list, then install. Install only the public picks for failures you have actually hit. Skip any skill whose failure you have never seen.
  Minutes 8 to 12: save the two templates and pin your subagent models. This is where the audit above found the money, so do it even if you install nothing else.
  Minutes 12 to 15: run the audit prompt again. Then give your agent a small real task and watch the preflight print before the first edit.
  Copy this
  Five pieces. Take the ones you need.
  Piece 1: preflight/SKILL.md. Save it as ~/.agents/skills/preflight/SKILL.md.
   
  Piece 2: subagent-budget/SKILL.md. Save it as ~/.agents/skills/subagent-budget/SKILL.md.
   
  Piece 3: install the public picks. The skills CLI needs Node.js 22.20 or later. -g installs user-level, -a picks each agent and -y skips the prompts.
   
  Piece 4: pin the subagent models, in three files. The model names are the ones each tool’s docs use as examples. Swap in your own.
  Claude Code: save as .claude/agents/reviewer.md, or in ~/.claude/agents/ for every project.
   
  To force one model on Claude Code subagents, set CLAUDE_CODE_SUBAGENT_MODEL to that model and CLAUDE_CODE_SUBAGENT_MODEL_FORCE to 1 in the env block of your settings file. Forks still run on the parent’s model, and so do skills set to model: inherit. CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS changes how many run at once.
  Codex: merge into ~/.codex/config.toml. If it already has an [agents] table, add the keys there instead of a second table. Codex’s docs say to start GPT-6 Luna at high.
   
  Codex: save as .codex/agents/reviewer.toml. A custom agent sets its own model.
   
  Piece 5: one home for every tool, plus the checklist.
   
  Run the audit prompt again after you install. If the duplicate list comes back empty and every subagent has a model, you are done.
  Which mistake has your agent made twice this month?
  P.S. More setups like this every week, one practical email: aapakari.org.
- **tools_or_tags**: SKILL.md, Claude Code, Codex CLI, Agent Skills, 上下文优化
- **external_url**: 
- **metrics_ref**: {"views": 1200, "likes": 19, "bookmarks": 6}
- **raw_comments**:
  1. @_reh8n: past a handful of skills the agent starts grabbing the wrong one or ignoring them completely. a few skills with really clear descriptions beats a giant library every time
  2. @opencheap_si: Related from r/ClaudeCode today: a user says Claude Code silently dropped the end of MEMORY.md past about 25 KB. https://t.co/8jG4Rqg8A8
  3. @Michaelxi282: Same. A rule that was earned by an actual repeat failure gets read, the hypothetical ones just become wallpaper nobody checks.

### [3] genedai 抓取 7,668 条美国软件工程师实时招聘 JD：78% 提及 AI，但仅 11.5% 点名具体 AI 编程工具，Claude Code 居首
- **post_url**: https://x.com/genedai/status/2138664508251861283
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-31 23:52:07+08:00
- **title**: 7,668 条美国 SWE 招聘 JD 实测统计：78% 提 AI，仅 11.5% 点名具体工具，Claude Code 领先 Cursor
- **content**: |
  78% of active US Software Engineer job listings in tech mention AI, yet only 11.5% name a single AI coding tool.
  
  I pulled 7,668 live US postings with "Software Engineer" in the title from our data on Dec 30, covering "Software Development" and "Technology, Information and Internet" companies, interns excluded. 5,983 mention AI or LLMs in the description. Only 881 name any of Claude Code, Cursor, Copilot, Codex, Windsurf, or Devin. Even adding phrases like "AI coding," "coding agent," or "coding assistant" brings the combined count to 1,488 (19%).
  
  Inside those 881 listings, Claude Code leads at 580, ahead of Cursor at 507, Copilot at 380 (220 naming GitHub Copilot), Codex at 210, Windsurf at 23, and Devin at 14. Most teams that name tools list a menu: 541 of the 881 mention at least two, and 386 list both Claude Code and Cursor.
  
  Job descriptions lag real engineering stacks by quarters. Boilerplate "AI experience" lines feel safe for HR templates, so teams leave the actual dev workflow invisible. That vagueness breaks hiring loops. Too many teams still run closed-book coding screens while expecting engineers to ship with coding agents on day one, filtering for the wrong habits and wasting senior engineers' time.
  
  Public listings still leave a real blind spot. Many teams use coding agents daily without naming vendors in public postings, and a few hits like "Cursor" or "Copilot" can refer to a customer or non-coding product. I cannot tell from postings alone how much of that gap is stale templates versus tool-agnostic teams.
  
  When you interview Software Engineers today, do you allow their own coding agent, or keep the screen closed-book?
- **tools_or_tags**: 招聘数据, Claude Code, Cursor, Copilot, 行业观察
- **external_url**: 
- **metrics_ref**: {"views": 204, "likes": 5, "bookmarks": 1}
- **raw_comments**:
  1. @imraghava: Interesting data sir. 78% mention AI but only 11.5% name tools shows hiring language is ahead of real workflow. Teams should test judgment with agents, not just keywords in a job post. #AI #Software #Coding
  2. @LiamMoorecbem: 78% mention AI but only 11.5% name a tool — my guess is listings lag real adoption by a year or two. Do tool names cluster more in the requirements section than the summary? That'd be the more honest signal of what teams actually run day to day.
  3. @RohitGoswami064: 78% mentioning AI while only 11.5% name a tool says a lot about how fast hiring specs are lagging behind reality. Most teams want the output without knowing what workflow works.

### [4] ashleyward 分享针对 Vibe-coding 应用的 20 项安全审计提示词，可直接丢给 Claude Code、Codex 或 Cursor 排查常见漏洞
- **post_url**: https://x.com/ashleyward/status/2138804736593686810
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2027-01-01 09:09:20+08:00
- **title**: 针对 Vibe-coding 应用的 20 项安全漏洞审计提示词（适配 Claude Code / Codex / Cursor）
- **content**: |
  20 Security Checks to Run on Your Vibe-Coded App Before You Ship
  
  Vibe-coding gets an app live fast, but the same handful of security mistakes keep slipping through. Copy the prompt below into your coding agent (Claude Code, Codex, Cursor or whatever you use) and let it audit your codebase for the 20 attacks people are using against AI-built apps right now.
  The prompt
   
  Which of these did your agent find in your code?
- **tools_or_tags**: Vibe Coding, 安全审计, Prompt, Claude Code, Cursor
- **external_url**: 
- **metrics_ref**: {"views": 380, "likes": 12, "bookmarks": 3}
- **raw_comments**:
  1. @deeponailabs: the fix that covers most of it: one deny-by-default auth check in shared middleware instead of per route, plus a test that hits every route logged out and as the wrong user. a one-shot audit prompt only checks the routes it happens to open
  2. @MFORGE_anvil: The vague "audit everything" prompt is the trap — it returns reassurance, not findings. A fixed checklist forces the agent to actually check each hole.
  3. @akaEthanYT: "run a full audit" is the new "make it secure". a specific checklist beats a vague vibe every time

### [5] fishzhang404 实测跑一整天真实业务项目零手改代码：复盘用土豆姐 pstack 4 层流程解决 AI 编程后期返工与补丁死循环
- **post_url**: https://x.com/fishzhang404/status/2138464114296951030
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-31 10:35:50+08:00
- **title**: 真实业务项目零手改代码一整天：土豆姐 pstack 4 层开发流程与 5 分钟上手实操复盘
- **content**: |
  换遍 Claude、GPT、Gemini 还是翻车？用好土豆姐的 pstack,AI 写代码才不翻车（附 5 分钟指南）
  
  今天跑了一整天真实业务项目，连续搞定了十几个需求和 Bug 修复，我全程没手动改一行代码
  但今天最爽的不是换了什么神仙模型，而是我终于不用再花一半时间提需求，花另一半时间给 AI 擦屁股了。
  昨天随手发了条用上土豆姐 pstack 的感叹，没想到冲到 6.8 万浏览、近 700 收藏，评论区一堆 bro 问具体怎么用、小白能不能照抄。干脆把整套 4 层流程和 5 分钟上手命令一次性分享出来：
   
  
  用 AI 写代码到后期，大家几乎都会卡在同一个死胡同：
  需求没聊透，AI 靠猜闷头狂写，方向一偏全盘返工；
  找不到病根就疯狂打补丁，修好一个 Bug 顺手把旁边的老逻辑改崩；
  写完往那一扔就宣布完工，最后还是得你亲自上场人肉测试。
  很多 bro 遇到改不动的 Bug，第一反应是“模型不够强”，于是把 Claude、GPT、Gemini 轮着换了一遍，结果照样翻车。
  最近我把 React 核心团队成员土豆姐（@poteto）开源的 pstack 工程方法论，直接接进了我自己项目中。跑完几天真实业务后，我彻底想明白一件事：
  别再“一个人对着 AI 下指令”了，要把它改造成一个“有规矩、按难度花钱的微型研发团队”。
  下面把我把这套 4 层流水线的思路和实测案例摊开讲。没空自己搭工作台的兄弟，直接滑到第四部分就行，原版 pstack 的安装命令、高频口令和万能提示词我都整理好了，5 分钟就能用上。
  🧠 一、规则文件写了上百行，上下文一长 AI 照样糊弄你
  以前我也写过几千字的系统提示词和 skill，天天叮嘱 AI “别乱改、查清根因、记得写测试、加版本号”。
  结果呢？只要上下文一长，模型照样偷懒：找不到根因就加个 if 防御补丁、测试跑不过就悄悄把测试改绿、给你写死、只要能编译就敢交差。
  土豆姐的 pstack 最硬核的地方，是不靠“劝说”，而是把大厂工程师的硬纪律焊成了 AI 必须执行的物理流程。我直接把这 4 条铁律锁进了工作台：
  ✅ 拿实证说话（Prove It Works）：禁止凭“编译通过”交差，必须过独立审查 + 真实运行面验证。
  🔍 只修病根 + TDD（Fix Root Causes）：修 Bug 先写必败复现用例，顺藤摸瓜找到第一处出错源头再动手；假设被证伪立刻回滚，绝不打补丁糊弄。
  📌 先减后加（Subtract Before You Add）：把复杂度留给系统，能微调绝不新造，不为假想的边缘情况乱堆按钮。
  🎯 把需求打深，而不是做大（Sharpen）：能靠读代码查清的技术事实绝不反问人类，只把实验决定不了的“产品 / 体验取舍”留给人拍板。
  
  💻 二、光立规矩还不够，我是怎么把 AI 拆成 4 层流水线的
  pstack 解决了“AI 怎么写代码”，但真要一天自动跑完十几个真实单子，还有两个绕不开的实操问题：复杂需求不先对齐方向还是会跑偏；大小活全塞给顶配模型，慢得要死不说，额度也根本扛不住。
  所以我把工作台拆成了 4 层：
   
  
  💬 1. 前置「先讨论」开关：先动嘴，再动代码
  明确的小 Bug 直接开干；拿不准做法的新需求，先开「先讨论」。
   
   
  这一步直接上最强推理模型，只读代码摸清现状，每轮只抛 1~3 道带「推荐项 + 利弊」的选择题。点几下，就把方案、明确不做（Non-Goals）和验收标准锁死。聊完觉得没必要做，直接归档，零代码污染；拍板了再一键往下推。
  
  📋 2. 主管拆单定级：强制拆小，不让 AI 一口气乱改
  用快且便宜的模型当“主管”。它只读定稿方案，把需求拆成最小可验证的任务卡，并强制分流为 初级 / 主力 / 专家。所有单子必须过这一关，彻底杜绝 AI 拿个大需求闷头改烂几十个文件。
   
  🚀 3. 三档干活 + 翻车自动升档：快慢分流，绝不卡死
  🟢 初级档（轻量快模型）：藏按钮、改文案、调样式，几秒搞定，不拖节奏；
  🔵 主力档（均衡模型）：常规功能开发、普通 Bug 修复；
  🟠 专家档（顶配模型）：疑难排障、核心重构、鉴权 / 支付 / 数据库这类动一下就要命的改动。
  最爽的是兜底机制：低档一旦验证被打回，自动升一档重做（初级 → 主力 → 专家）。简单活跑得飞快，啃硬骨头也绝不掉链子。
   
  🔬 4. 隔离副本 + 真实浏览器实测验货
  每个任务都在独立的 Git Worktree 里写代码，改完先过静态检查、密钥扫描和独立审查，绝不污染主分支。
  最后一步验收直接接了 cursor/plugins 里的 control-ui + verify-this 思路：通过 CDP 调试端口接管本地真实浏览器（直接跑在真实环境和登录态下，不是瞎编个空白页假测），自动点完真实路径、抓 Console / Network 零报错、对比改前改后截图，拿到明确的 VERIFIED 实证才放行合并。
  这样改完，4 层变成了一条很顺的因果链：先对齐（防跑偏）→ 再拆小（防乱改）→ 按难度分流（提速兜底）→ 真机登录验货（敢直接合并）。
  🔥 三、实际问题
  📱 案例 1：一口气填平小程序 5 个积压老坑
   
  给客户做过小程序的都知道，微信底下安卓和 iOS 有一堆坑——日期格式安卓好好的，到了 iOS 直接显示 NaN；底部提交按钮在全面屏手机上被小黑条遮死；弱网连点两下导致表单重复提交；上传图片偶发误报超限；分享出去的卡片点进来参数莫名其妙丢了。
  单看每个坑都不难，但自己切十几个文件改完、再一个个开页面复现点测，心都在流血；全丢给顶配模型吧，又慢又贵，还老担心它顺手改坏别的页面。
  现在我是把这 5 个积压坑一口气扔进队列，主管自动拆单、按难度派给初级和主力档，各自在独立副本里并行修，互不干扰。改完也不是嘴上说“修好了”就交差——每个单子先过基础检查，再自动打开真实页面复现核验、确认零报错并留存截图，全绿才自动合并。不用反复切思路，喝杯咖啡回来，几个恶心人的老坑全填平了。
  📊 案例 2：进销存上线一导老数据就崩，月底高峰直接转圈
   
  给客户开发了一套进销存系统，交付前功能测试和业务验收（UAT）一路绿灯，但赶着上线节点，没来得及拿生产量级的历史数据做完整的性能压测和脏数据边界测试。结果一正式切生产直接翻车——导入客户几年积累的历史老数据后，页面频频报错；一到早高峰和月底冲业绩，业务员同时开单、刷列表、导报表，接口响应直接飙红，甚至超时转圈。
  之前让AI 修复但是他不看数据就一顿瞎改,结果越改越乱,现在我是先先打开「先讨论」开关，用最强模型只读翻完代码，把排查范围和「绝不能影响销售正常开单」的红线定死，再交棒给主管自动派给专家档。
  这次 AI 没很快揪出 3 个真凶：历史老数据里藏着不少缺字段的脏记录，触发了空值渲染报错；大报表导出走同步全量拉取，一导出就把内存和连接池占满，把整个服务拖死；核心列表查询漏了索引，一到高峰期每次都在硬扫全表的问题。
  每条先稳定复现、再逐个精准修复——补空值兜底、大导出改异步、给高频查询补齐索引。最后在镜像环境用同一批老数据跑了一轮并发压测，把页面从超时转圈拉回秒开，过完独立挑刺审查后停在人工把关门禁。我核对完代码 Diff 和 SQL 变更风险，确认没问题直接放行——全程一行代码没自己写。
  ✅ 四、5 分钟抄作业指南（不需要自己搭工作台）
  不用自己折腾搭工作台。只要你用 Cursor / Claude Code / Antigravity，直接装上原版 pstack，就能拿走这套体系 80% 的威力。
  📦 第 1 步：安装官方开源 pstack
  开源仓库：https://github.com/cursor/plugins/tree/main/harness/pstack
  作者主页：https://x.com/poteto
  Cursor 用户，对话框直接输入：
  /add-plugin pstack
  
  Claude Code 用户，依次输入：
  /plugin marketplace add cursor/plugins
  /plugin install pstack@cursor-plugins
  
  💡 避坑提醒：Claude Code 默认关闭第三方插件自动更新，且所有命令要加 /pstack: 前缀（如 /pstack:poteto-mode）。手动更新命令：claude plugin update pstack@cursor-plugins。
  Antigravity 用户：直接把仓库里的 pstack 目录放进本机插件目录，配合里面的适配规则即可。
  🎯 第 2 步：首次配好省钱档位
  装完立刻跑配置向导，给不同角色分配模型：
  # Cursor 输入
  /setup-pstack
  
  # Claude Code 输入
  /pstack:setup-pstack
  
  核心原则就一条：规划和排障选强模型，日常简单改动选快且便宜的模型，别一把梭哈。
  🚀 第 3 步：不用全下60 个命令，记住 1 个主入口 + 3 个快捷键就行
  日常 90% 的活，全扔给主入口 /poteto-mode（Claude Code 记得加前缀），它会自动识别场景走对应剧本：
  📌 做新需求（自动查影响范围 → 定数据结构和边界 → 分步实测；需求模糊先用 /sharpen 聊透）：
  /poteto-mode 给 XX 模块新增一个导出功能，支持按时间筛选，写完实测跑通。
  
  🔍 查 Bug（自动复现 → 二分定位 + 查历史 → 必败用例 → 最小修复；只想排查不改代码就加一句“只读排查，先别改”）：
  /poteto-mode 列表翻页时偶发数据重复，先复现找根因再修，给出改前改后的验证输出。
  
  💻 改逻辑 / 重构（重构时自动先补基线测试锁死旧行为，再先减后加）：
  /poteto-mode 重构这个服务层，把重复逻辑收口，外部接口行为必须完全不变。
  
  再顺手记 3 个神级快捷键：
  /how & /why：秒懂祖传代码怎么跑、当年为啥这么写；
  /blast-radius：动公共方法或核心表前，先查爆炸半径；
  /interrogate：改完代码专门挑刺，专抓隐藏 Bug。
  💡 说白了，Vibe Coding 翻车往往不是模型傻，是上来就狂写大段代码、中间没人把关——pstack 等于给你的 AI 编辑器配了个靠谱的施工队长。
  📝 第 4 步：没装插件也能用的“万能讨论模板”
  不管用什么 AI，以后遇到模糊需求，动代码前把这段粘进去，体验立竿见影：
  现在进入「只读需求讨论模式」，严禁修改任何代码文件。
  请按以下 4 条规则帮我把下面的想法聊透：
  1. 先只读查现有代码，能通过代码确认的技术事实直接给结论，绝不反问我；
  2. 先质疑前提：如果微调现有入口就能更简单解决，直接劝我别新造功能；
  3. 给我 1~3 道带「推荐项 + 利弊」的选择题让我拍板，不要一次丢一堆开放问题；
  4. 同步整理一份精简定稿：真实痛点、核心方案、明确不做（Non-Goals）、可观测验收标准。
  
  我的想法是：[在这里写你的需求]
  
  🔮 五、写在最后：这不只是“省 Token 技巧”
  土豆姐在分享 pstack 时，还提过 3 个更高阶的基础技能，我读完后劲很大，也顺手做进了工作台的「治理与实证」面板：
  🧭 /design-principles：给项目立下长期的「决策原则」，遇到取舍 AI 知道怎么选；
  🎯 /project-goals：明确「成功标尺」，用指标而不是感觉衡量改得好不好；
  🔬 /empirical-research：新想法先别写代码，对照原则和目标做「实证检验」，值当再立项。
  她有一句话特别适合拿来收尾：
  “我觉得到了 2027 年，你可能只需要这 3 个基础技能，就能让你的智能体更自主地工作。一开始你需要参与完善这些原则和目标；但积累得足够多后，模型就会非常擅长替你做决策。”
  跑完今天所有的问题后，我算是真切摸到了这个未来：
  以前我们总在教 AI “这行代码怎么写”；接下来真正值钱的，是把你的判断标准、工程规矩和项目目标沉淀给系统——把最贵的大脑花在“定方向”和“立规矩”上，把执行、验货和日常返工交给流水线。
  装完 pstack 试跑第一单遇到什么坑，或者想看我这套工作台具体怎么复用 的，评论区直接甩出来一起聊。
  
  关于我
  我是 Jacky，一位喜欢折腾 AI 编程的独立开发者。欢迎关注交流。
  如果这篇对你有帮助，欢迎点赞收藏 + 关注
- **tools_or_tags**: pstack, AI编程, 工作流, Claude Code, 案例复盘
- **external_url**: 
- **metrics_ref**: {"views": 19632, "likes": 103, "bookmarks": 231}
- **raw_comments**:
  1. @xiaojiu367688: 在 Claude Code 里用的话，多模型审查会和 Cursor 里不太一样。官方适配文档写了，pstack 原本给某些角色配的 Gemini 这类非 Claude 模型，到了 Claude Code 会直接换成当前会话用的模型。所以想让几个不同厂商的模型互相挑错，得另外安排。
  2. @PixelFoxDaily: 一头一尾这个总结我记下了：第一阶段省的是方向错的返工，第四阶段省的是被AI一句「改好了」骗过去的返工。中间两层再花哨，没有这两头兜底都是裸奔。谢谢你认真回这一长条，值回票价了。蓝勾新人，来交作业🦊
  3. @PixelFoxDaily: 6.8万浏览、近700收藏，收藏率约1%——大家存的不是夸夸，是能照抄的流程。我最认同换模型不如换流程：三个模型轮着翻车，多半是需求拆解和验收没立规矩。你4层里哪层最省返工时间？刚认证的新人，求眼熟🦊

### [6] CharlesShang66 拆解土豆姐 Lauren Tan 写 Skill 的反直觉方法：别囤别人模板，让 Agent 回看自己的历史对话沉淀 Lint 与 Skill
- **post_url**: https://x.com/CharlesShang66/status/2138485298002858127
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-31 12:00:00+08:00
- **title**: 写 Skill 的正确姿势不是囤模板，而是让 Agent 回看自己的历史对话做沉淀
- **content**: |
  大多数人写 Skill 的方式，本质上是在收藏别人的思维。
  
  从头憋一篇长文档，或者囤一堆万字提示词模板——这不叫沉淀，这叫囤积。
  
  土豆姐 Lauren Tan 的方法论完全反过来：去回看你自己的历史对话。
  
  让 Agent 分析你反复出现的模式、你不得不亲自介入的节点，再把它们沉淀为 Lint 规则或新的 Skill。过去的对话记录不是垃圾，是一座上下文金矿。里面记录的不是你脑子里空想的抽象概念，而是真枪实弹跑出来的实际流程。
  
  她在 Cursor 做应用虚拟化时踩坑无数，每次新开对话都要把旧上下文重新交代一遍。后来她干脆在 pstack 里做了个 Recall Skill，把整套回看聊天记录的动作压缩进去——从此不再写小作文。
  
  这背后还有一个更深的演化：旧时代的 Skill 全是实现细节，连敲哪条脚本命令都要写死；模型变强之后，细节全部可以删掉，只留工作流和步骤顺序。
  
  所以 Skill 的终局是越来越短、越来越精炼。本质上，它是用自然语言把你的真实工作流固定下来。
  
  与其收藏别人的万字提示词，不如让 AI 复盘你过去一周反复修改的那几段对话。
  
  你的工作流，才是你唯一的护城河。
- **tools_or_tags**: Skill, Lauren Tan, pstack, Lint规则, 工作流沉淀
- **external_url**: 
- **metrics_ref**: {"views": 3459, "likes": 50, "bookmarks": 35}
- **raw_comments**:
  1. @LiGuanchen42725: 「囤积」这个词太准了。我收藏夹里一堆 Skill 真没打开过几次，反倒是自己反复改出来的那几条短规则天天在用。
  2. @LiGuanchen42725: 对，囤一堆 Skill 不跑一遍，跟收藏夹吃灰没区别。我现在新东西先拿个小任务试，跑通了才留下来。
  3. @wikiva: “囤积”和“沉淀”这个区分很准，从自己反复踩的坑里提炼才用得上

### [7] tinasky680 扒完 cursor/plugins 近十天提交记录与源码：插件数从 159 暴涨到 637，拆解其市场接入层与规则能力两层架构
- **post_url**: https://x.com/tinasky680/status/2139014496903704850
- **kind**: update
- **category**: 工具体验
- **published_at**: 2027-01-01 23:02:51+08:00
- **title**: 扒完 cursor/plugins 近十天提交记录和源码：三天涨近六千星背后的两层插件架构
- **content**: |
  土豆姐助力 Cursor 官方开源的插件仓库 cursor/plugins ，三天拉出一条大直线
  
  从 2.8 万星直接冲破 3.4 万星，三天涨了近六千星，今天稳居超大型项目日榜第二
  
  很多人看名字以为它只是个官方 MCP 链接表，扒完最近十天的提交记录和源码才发现，这里面其实是两层完全不同的东西
  
  先说这几天为什么突然起量
  
  12 月初这个仓库还只有 159 个插件，到今天已经涨到 637 个（17 个官方核心插件 + 620 个第三方集成）
  
  光最近十天，团队就往里密集合入了近 280 个纯 HTTPS 远程托管 MCP，12 月 27 号单次提交就合并了 79 个，Gmail、Google 全家桶、GitHub、Salesforce、QuickBooks 这些全塞进去了
  
  另一波推力来自社区反向导流。React 核心成员、Cursor 首席工程师 Lauren Tan（网名 poteto，中文圈叫土豆姐）开源在里面的工程套件 pstack 在 Reddit r/cursor 和 X 上彻底火了，光外部开发者做出来的多端移植仓 backnotprop/pstack 就冲到 1 万多星，顺带把上游母仓直接送上了热榜
  
  扒开代码看，它真正硬核的地方在三块设计
  
  第一块是把供应链安全写进了自动合并门禁
  
  仓库里的 scripts/check-new-plugin-pr.mjs 只读 Git 对象，不 checkout 也不执行任何 PR 代码
  
  脚本明确拉黑 hooks、skills、rules、agents、commands 五类目录和本地命令。只有纯静态 HTTPS 托管 MCP，并且经审核机器人真实连上列出工具、跑通一次只读调用，才放行免人工自动合并；凡是会跑本机 Shell 或改 Agent 指令的，一律卡下来人审
  
  第二块是根目录那 17 个官方核心工程插件，含金量远比外面 620 个连接器高
  
  1. pstack（60 个 Skill + 22 套 Playbook）：专治 AI 写垃圾代码。/setup-pstack 可以按角色分配不同模型和推理预算；内置 /no-prose 把松散的 Markdown 提示词改成代码检查，再用盲测消融砍掉废话；还有 /automate-me 能挖你最近的对话记录，直接生成个人专属路由 Skill
  
  2. thermos：��一次 /thermos 会并行拉起两个子 Agent 审当前分支。一路专门查 Bug、安全漏洞和特性开关泄漏，另一路按千行大文件红线和意大利面代码标准严审可维护性，最后去重汇总
  
  3. orchestrate：通过 Cursor SDK 把大任务拆成树状派给并行云端 Agent，靠本地磁盘和 Git 状态做对账收敛，不靠超长对话硬撑上下文，还支持挂 Slack 线程和发警报表情一键急停
  
  4. dyl-stack 和 cursor-team-kit：Cursor 工程师 Dylan Gattey 叠在 pstack 上的 dyl-stack，强制修 Bug 前先写清根因、Figma 设计稿必须过视觉裁判；team-kit 则打包了 deslop、control-ui、loop-on-ci 等 18 个内部高频工具
  
  第三块是官方直接给竞品留了正门
  
  仓库根目录同时维护 .cursor-plugin/marketplace.json 和 .claude-plugin/marketplace.json，并用脚本自动生成 Claude Code 适配版 harness/pstack/claude-code
  
  Claude Code 用户不用换工具，两行命令就能直接装走官方维护的 pstack：
  
  /plugin marketplace add cursor/plugins
  /plugin install pstack@cursor-plugins
  
  把同类生态拼一起看，按场景对号入座很清楚：
  
  Cursor 主力团队 → 直接上 cursor/plugins，先装 pstack + thermos + cursor-team-kit 搭工程护栏，再按需挑托管 MCP
  
  纯 Claude Code 终端和 Hooks 党 → 主仓继续用官方 anthropics/claude-plugins-official（5.1 万星、316 个插件），顺手把 cursor/plugins 加成第三方源薅走 pstack
  
  多工具混用（Antigravity / Codex / OpenCode / Copilot）→ 看跨七端生成器 wshobson/agents（4.4 万星），或者直接用轻量移植版 backnotprop/pstack（1 万多星）
  
  只想接远程 SaaS 数据、懒得配本地 Node 和 Python 环境 → 把 cursor/plugins 这 620 个 HTTPS 托管 MCP 当现成目录查最省事
  
  最后几个真扒仓库 Issues 才注意到的落地细节：
  
  1. 官方校验脚本目前只查 JSON 清单，不检 SKILL.md 的 YAML 格式，也不跑内置测试（#531），以前漏过 YAML 报错和技能描述超 1024 字符被截断，装社区 Skill 前最好先扫一眼原文
  
  2. 自己写本地插件放 ~/.cursor/plugins/local/ 时不支持软链接（#35），每次改完得用 cp -R 实拷贝才会生效
  
  3. 别一口气全装。所有启用 Skill 的描述每轮都在悄悄吃上下文 Token（#130），而且 pstack 里的 poteto-mode 把 name 写成了带空格大写，在严格校验 Agent Skills 规范的其他客户端（如 Kiro）会静默加载失败（#237）；Level Up Coding 实测也提到，pstack 部分技能设了禁止模型自动调用，在 Claude Code 里得靠适配或手动触发
  
  4. 部分远程 OAuth 托管插件近期还有认证断连或权限缺项反馈，比如 X（#270）、GitHub（#251）和 Gmail 过滤器权限（#385），生产接进去前先测通只读调用
  
  顺手提一嘴，Cursor 桌面端 12 月已经正式更名为 Grok Build，不过底层的插件规范和这个 MIT 开源仓库名还是沿用 cursor/plugins，老配置和跨工具桥接也都留着兼容
  
  市场：https://cursor.com/marketplace
  仓库：https://github.com/cursor/plugins
  数据：https://agentlenshq.com/projects/ghp:cursor/plugins
- **tools_or_tags**: Cursor, cursor/plugins, MCP, 插件架构, 源码拆解
- **external_url**: https://cursor.com/marketplace ; https://github.com/cursor/plugins
- **metrics_ref**: {"views": 11191, "likes": 40, "bookmarks": 43}
- **raw_comments**:
  1. @LRosamarina: 28K to 34K stars in 3 days shows distribution, but the useful split is MCP links vs real skills. Audit 1 plugin end to end: what files it reads, what commands it runs, and where approval happens.
  2. @direwolfgo: 远程MCP能绕开本地代码执行，但审核时的只读调用，只代表当时那个版本。服务端之后改工具说明，就能往agent的上下文里塞新指令，Git仓库里的记录不会有任何变化。我觉得还得比较每次返回的工具定义，变了就重新审。不过正常更新也会被拦下来，审得太严挺烦的
  3. @elond0a: 想知道插件装多了会吃掉多少上下文，可以开新会话，每次只启用一个插件，用同一句提示词对比输入 token 数。这样方便决定哪些可以先关掉。

### [8] xiaomovps 对比 Matt Pocock 开源的 mattpocock/skills 与土豆姐 pstack：拆解两套高星编程 Skill 的定位差异与新手选型
- **post_url**: https://x.com/xiaomovps/status/2138840189225054234
- **kind**: update
- **category**: 工具体验
- **published_at**: 2027-01-01 11:30:13+08:00
- **title**: Matt Pocock 开源 skills vs 土豆姐 pstack：两套热门 AI 编程技能库怎么选
- **content**: |
  Matt Pocock 也开源了技能，小白和土豆姐怎么选🔥
  
  前几天发完土豆姐的 pstack，今天 GitHub 日榜又冒出 36.3 万 Star 的 mattpocock/skills，作者是前 Vercel 布道师、Total TypeScript 创始人 Matt Pocock，之前专门连线土豆姐聊过 AI 编程
  
  很多人问这两套开源 Skill 差在哪、小白该怎么用，我这里用一分钟给你讲清楚：
  
  1、和土豆姐 pstack 的本质区别
  
  土豆姐 pstack 偏重中后段门禁，查改坏范围、拉多模型挑刺、把教训焊进规则，适合需求清楚、要守住代码质量的纯编程场景
  
  Matt Pocock 这套偏重前段对齐和架构防腐化，作者不站 GSD、Spec-Kit 这种接管全流程的重框架，拆成 39 个可单拎出来用的小技能，还带 7 个非编程通用效率技能
  
  2、这 39 个技能帮你解决什么问题
  
  动手前用 /grill-me 或 /grill-with-docs 让 AI 像面试官一样追问，把模糊想法和分支烤透，顺带建起 GLOSSARY.md 统一词表，省掉 AI 乱起名和废话烧 Token
  
  写代码靠 /tdd 红绿重构和 /diagnosing-bugs 逐步排错，写久了跑架构巡检出 HTML 报告查烂代码
  
  不写代码时也能用 /handoff 做跨会话交接、/wait-what 让 AI 换人话重讲、/teach 分多轮带学
  
  3、小白上手 4 步路线
  
  第一，Claude Code、Codex、Copilot 直接装官方插件会自动更新，Pi、Cursor 或 OpenCode 跑 npx skills@latest add mattpocock/skills
  
  第二，每个新项目先跑一次 /setup-matt-pocock-skills，工单位置选本地文件最省事
  
  第三，别背命令，卡壳直接敲 /ask-matt 让它按处境推荐
  
  第四，日常先坚持两招，动手前跑 /grill-me 对齐需求，改完跑 /code-review 让双子 Agent 分头查规范和核对原需求
  
  4、装前必避的 3 个坑
  
  插件版和 npx http://skills.sh 对同一个 Agent 只能二选一，混装会导致每个技能出现两份
  
  仓库里有 9 个技能放在 in-progress 文件夹，属于作者正在改的试验品，小白别一口气全装
  
  架构巡检只出体检报告标出重构点，不会自动洗净烂代码，前期用 Matt Pocock 理需求、后期配土豆姐 pstack 做验证最稳
  
  开源仓库：https://github.com/mattpocock/skills
- **tools_or_tags**: mattpocock/skills, pstack, Skill, AI编程, 选型对比
- **external_url**: http://skills.sh ; https://github.com/mattpocock/skills
- **metrics_ref**: {"views": 5781, "likes": 38, "bookmarks": 64}
- **raw_comments**:
  1. @signara_si: 36.4 万 Star 的 mattpocock/skills 是“技能层”，brainmaxxing（今早查 2.0k★）这类是“记忆层”，不是二选一。更稳的组合：用 /grill-me 前置对齐 → 把每次纠错沉淀成规则，否则 skill 装得越多，重复踩坑越多。9 个 in-progress 先别全装，跑 5 个高频的就够。
  2. @edris__ranjbar: Start with the smaller set you can actually read. Beginners learn more from understanding one workflow than installing every skill at once.
  3. @Jasperyang122: 小白最容易踩的坑不是选错，是39个一口气全装上，最后每个都只用过一次。我会先只留 grill-me 和 tdd 这种能天天用的，跑通一个真实项目，再往上加。你自己现在是常驻全开，还是按项目开关？

### [9] Xuyus28 拆解普通人用腾讯开源 WeKnora 切入传统企业 AI 知识库服务的落地路径，无需从零写代码即可交付企业问答助手
- **post_url**: https://x.com/Xuyus28/status/2138778729274847557
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2027-01-01 07:26:00+08:00
- **title**: 不用从零写代码：用腾讯开源 WeKnora 切入传统企业内部知识库 AI 服务的实操思路
- **content**: |
  普通人想切入 AI 企业服务，不一定要从零写代码。
  
  腾讯开源的 WeKnora，提供了一个很好的切入点：把企业内部那些没人整理、没人维护的资料，变成一个随时能回答问题的 AI 助手。
  
  想象一下，你去找一家传统公司谈合作。
  
  对方有几百份产品说明书、上千份历史销售资料，还有各种培训文件和售后记录。
  
  员工每天重复问同样的问题，管理层想用 AI 提效，却不知道从哪里开始。
  
  这时候，你就可以用 WeKnora 做一个企业专属知识中枢。
  
  它是腾讯开源的项目，目前 GitHub 已经获得 4 万多 Star，采用 MIT 协议，可以商用，也支持私有化部署。
  
  真正值得研究的不是它能聊天，而是它背后的整套企业知识管理能力：
  
  ① 把企业文件变成可对话的数据库
  
  PDF、Word、Excel、PPT 等资料都能接入。
  
  AI 可以进行语义检索、关键词检索和混合搜索，员工直接用自然语言提问，还能查看答案对应的原始资料。
  
  ② 让散乱的资料自动形成知识网络
  
  不只是把文件丢进知识库就结束了。
  
  它还能从内容中提取关键实体和概念，整理成 Wiki 页面，把不同知识点关联起来，并通过知识图谱展示。
  
  相当于给企业建立一套可以持续维护的内部百科。
  
  ③ 让知识库拥有执行任务的能力
  
  通过 Agent、MCP 和 Skills 等能力，可以进一步接入外部工具。
  
  知识库不再只是回答问题，还能参与多步骤任务处理，并接入企业微信、飞书、钉钉等工作场景。
  
  ④ 模型选择也比较灵活
  
  支持 OpenAI、DeepSeek、通义千问、腾讯混元等模型，也能通过 Ollama 接入本地模型。
  
  企业可以根据预算、数据安全要求和实际效果选择方案。
  
  真正有意思的是，这套技术可以延伸出哪些生意？
  
  我觉得至少有几个方向值得研究：
  
  餐饮连锁：制作门店运营和员工培训知识库。
  制造业：制作设备故障诊断和维修问答系统。
  电商行业：制作产品资料库和智能客服。
  教育机构：制作课程资料检索和教学助手。
  外贸公司：制作产品参数、报价规则和业务知识库。
  中小企业：把内部制度、业务流程和历史经验整合成 AI 助手。
  
  你甚至不需要一开始就开发自己的 SaaS。
  
  可以先找一个具体行业，拿模拟数据搭建演示系统，再去验证企业是否愿意为部署、数据整理、系统配置和后期维护付费。
  
  这才是我觉得普通人值得关注的地方：不一定要成为 AI 技术的发明者，也可以成为 AI 技术的落地服务商。
  
  想动手研究，可以直接把下面这段话交给 Codex、Claude Code 或其他编程 Agent：
  
  帮我研究腾讯开源项目 WeKnora，先阅读官方文档和 GitHub 仓库。根据当前电脑配置，制定一套低成本中文部署方案。使用虚构的中小企业数据，搭建完整演示环境，要求实现文档导入、智能问答、答案溯源、自动 Wiki、知识图谱和用户权限隔离。完成后进行功能测试，检查检索准确率、回答可靠性和数据安全问题，并整理一份面向潜在企业客户的产品演示方案。
  
  项目地址：
  
  GitHub：https://github.com/Tencent/WeKnora
  官网：⁠ https://weknora.weixin.qq.com/
  
  需要注意，MIT 协议允许商业使用，但服务器、模型 API、部署和维护仍然可能产生费用。
  
  未来很多企业需要的，可能不是又一个 AI 聊天机器人，而是一个真正懂自己业务、能查资料、能解决内部问题的 AI 系统。
  
  这中间的落地需求，值得普通人认真挖掘。
- **tools_or_tags**: WeKnora, 企业知识库, RAG, AI服务, 商业落地
- **external_url**: https://github.com/Tencent/WeKnora ; https://weknora.weixin.qq.com/
- **metrics_ref**: {"views": 2225, "likes": 42, "bookmarks": 28}
- **raw_comments**:
  1. @InnaLyceyum: WeKnora 这类开源知识库，装起来半天，难的是前面两周。我们帮客户上知识库前先做三件事：按「谁问、问什么」给文档分级，过期的报价单和旧制度单独归档；每篇补上标题和生效日期，不然混合检索把老版本召回出来答案就被带偏；回答必须带原文引用，先抽 20 条真实问题人工核一遍再放开。MIT
  2. @SuperRayan: 企业资料最难的不是问答，是过期文档没人维护，答案没人敢拍板。
  3. @Zorvainzzl: 给企业做试点时还有两个必查项：一是文档权限要能按部门隔离，不然报价表、薪资制度会串到所有人；二是答案必须带出处片段，员工才敢用。验收别只看演示，建议让客户自己出几十个真实问题，答对率和拒答是否恰当一起算。

### [10] 百度文心预训练一线核心成员 junyuan_shang 写 2026 年终长文：回顾 ERNIE 3.0 到 5.5 六年预训练历程与团队幕后故事
- **post_url**: https://x.com/junyuan_shang/status/2138806191086281054
- **kind**: update
- **category**: 行业动态
- **published_at**: 2027-01-01 09:15:07+08:00
- **title**: 《小人物时代》：百度文心预训练一线成员回顾从 ERNIE 3.0 到 5.5 的六年历程
- **content**: |
  小人物时代 | 做了6年大模型的研究员2026年总结
  
  “百度是不是不做预训练了？”
  听到这话，我有点哭笑不得。我们这帮人天天干的就是这个啊。转念一想，大半年没出来讲过，人家怎么知道呢？
  前阵子，在一次内部活动上，我给天祥、厂长和几百位同学做了个三分多钟的分享，题目叫《小人物时代》。
   
  从 ERNIE 3.0 到 5.5，六年的事，一页 PPT 就放下了。
  可看着那一页，我脑子里全是人。
  借这篇 2026 年终总结，接着讲那三分多钟里没讲完的事。
  六年，一页 PPT
  2021 年，文心团队（当年还叫 NLP 部门）里十来个做算法的同学和飞桨（PaddlePaddle）团队的同学，一起训练出了 100 亿参数的 ERNIE 3.0。同年，我们又与鹏城实验室合作，训练了 2,600 亿参数的 ERNIE 3.0 Titan。那时国内很少有团队做这个规模的预训练。
  2022 年底，ChatGPT 刚发布。当时，我们内部的指令模型 ERNIE 3.5 Zeus-Instruct 还依赖显式的文本提示（hard prompts）。我用一周时间，把它改造成了能像 ChatGPT 那样进行多轮对话的模型。这就是文心一言的前身。
  接下来三个多月，我们反复碰到一个问题。模型越来越会说话，答错的时候，听起来也越来越像真的。这就是后来大家常说的——“大模型幻觉”。
  2023 年 3 月 16 日，文心一言发布时，我们已经用上了检索增强生成（RAG），让模型依据百度搜索返回的资料作答，减少事实性错误。
  RAG 只有三个字母。如今，先查资料再回答，已经是很多 AI 助手的标配。可当初做文心一言时，我们得靠一次次实验来回答几个看似简单的问题。
  哪些问题模型可以直接答，哪些得先检索？查到的资料互相矛盾，该信谁？证据不足时，模型能不能说“我不知道”？
  从“这能行吗”到“这还用说吗”，中间那段路，恰恰最值得写下来。
  同年 10 月，我们发布了 ERNIE 4.0。2024 年，ERNIE 5.0 立项。我们希望同一个模型既能理解图像，也能根据文本描述生成图像。
  除了主干网络，我们还从零搭建了基于视觉 Transformer（ViT）的编码器、基于视觉自回归（VAR）的图像与视频统一分词器，以及各自的训练框架。后来，我们在 VideoAR 中介绍了如何用三维多尺度分词器编码视频的时空信息。
  那两年干得热火朝天。2025 年 11 月，ERNIE 5.0 在百度世界大会亮相。2026 年 1 月 22 日，正式版上线。这个原生多模态模型有 2.4 万亿个参数，用统一的自回归架构实现了文本、图像、音频和视频的理解与生成。
  可走出研发圈，很少有人知道，究竟是谁做出了这些模型。
  回到 2024 年，我们问了个问题。在不增加参数量的前提下，大模型能不能只靠反复执行同一组网络层（Loop）来提升效果？
  再往前想一步，能不能让不同的 token 跑不同的轮数，省下不必要的计算？
  带着这两个问题，我们做了 Inner Thinking Transformer（ITT）。在 ITT 里，循环发生在单个 Transformer 层内。所有 token 先算一遍。之后每一轮，路由器都根据各个 token 的当前表示打分，决定哪些 token 需要再算一步。
  2026 年 9 月，The Information 报道，GPT-6 Astra 可能也用上了循环计算（recurrent depth）。11 月，Thinking Machines Lab（TML）和智谱陆续公开了各自的做法。Inkling 2 Mini 的中间 12 层一共跑三遍，GLM-5.4 中参与循环的 28 层一共跑两遍。
  那个月，我在 X 上写了《大 Loop 时代》。一个月后，马斯克也透露了 Grok 团队的一个训练细节。他们训练的 3.6 万亿参数模型用到了循环计算（k = 2）。没想到，我还真跟他聊起了 Loop。
  说起 ITT，我还记得一个小插曲。2025 年，在维也纳举行的 ACL（@aclmeeting）上，论文第一作者刚做完报告，Google、OpenAI 和 Anthropic 的研究员就来找他聊实习。
  以前说到这里，我总爱用一句“我们组有个同学”带过。
  这次想把他的名字写下来。陈奕龙，Yilong Chen（@Yichen4NLP）。他是我带的第一位实习生。
  7 月，在首尔听 Mark Chen 讲 OpenAI
  7 月 8 日，在首尔的 ICML（@icmlconf）会场，OpenAI 展台前围了好几层人。OpenAI 首席研究官 Mark Chen（@markchen90）正在回答大家的提问。
   
   
  翻回我 7 月 11 日发在 X 上的六点笔记，排在最前面的就是网络安全。早在 2023 年，OpenAI 就启动了网络安全资助计划，投入 100 万美元，支持用 AI 做网络防御。
  Mark 还谈到开放式编程和研究任务。模型交付的成果能不能直接拿来用？他们连排版和视觉呈现都考虑到了。
  按我的记录，当时 OpenAI 几乎每个研究环节都有 AI 参与。他们会看研究员人均 token 用量，也会统计团队提交的拉取请求（PR）数量。算力和时间依然是瓶颈。
  Mark 说，团队一边沿着现有路线扩大训练规模，一边探索新的模型架构和训练目标。新方法一旦显示出明确优势，就会成为主线。
  我好奇的是，怎么判断一个新方法已经好到值得换路线？在相同的算力预算下，新方法在小规模实验里赢了，规模放大后，优势还在吗？如果固定的是实际训练时长呢？
  证据积累到哪一步，你才敢把下一轮大规模预训练押上去？
  说到具身智能，Mark 举了个例子。能不能让机器人帮忙，把数据中心建得更快？
  要是问我怎么让下一轮预训练早点跑完，我先想到的是提高训练吞吐量。Mark 连机房的建设周期都算了进去。
  聊到机器人，我想起一个月前在北京拍的这张照片。
   
  五分钟后，我把照片发到了 X 上，配文只有五个词，“Embodied AI is blazing hot.”
  要我选上半年最火的方向，我会投具身智能一票。那天在智源大会，感觉走到哪儿都在聊世界模型。怎么给机器人做一颗“大脑”？先让它学会预判“我这么动一下，接下来会发生什么”。在我看来，这是当时最接近共识的一条技术路线。
  没想到，9 月 GPT-6 Astra 一发布，身边同行讨论的问题很快就变了。大语言模型能直接承担机器人的高层推理和任务规划吗？
  6 月在北京，我想的是，怎么给机器人训一个世界模型？到了年底，我更想问，一个大语言模型，在控制机械臂之前，单靠预训练就学到了多少物理世界的规律？又有多少，非得亲手试过才学得会？
  这一年，我还迷上了长访谈。常听《张小珺商业访谈录》（@zhang_benita），看月球大叔（@uncle_moon_x）的访谈，也很喜欢《硅谷101》（@thevalley101）和晚点（@latepostnews）的《晚点聊》。
  各行各业的人，把琢磨了好多年的事掰开了讲，我跟着长了不少见识。尤其爱听非共识，最好再来两句“暴论”。越想反驳，我越好奇，他到底看到了什么，才会得出跟我完全相反的结论？
  翻着嘉宾名单，竟然还看到了我一位研究生同学的名字。
  11 月，开放预训练权重
  老话说，酒香不怕巷子深。可大模型等不起。2026 年，我跟踪了 359 天，恰好记下 359 次模型发布，平均每天一次。晚几个月再讲，当时哪些技术领先、最难的问题是怎么攻克的，大家可能都记不清了。
  这一年，各家的 Flash 模型扎堆。11 月 5 日，百度世界大会前，我们开放了 ERNIE 5.5 Flash Base 的权重。这是孙天祥（@tianxiangsun）加入后团队发布的第一个模型。六天后，我们发布了这个系列的首个后训练版本 ERNIE 5.5 Flash Preview。
   
  做预训练的人有点偏心，我想多讲两句基座模型。
  ERNIE 5.5 Flash Base 采用稀疏混合专家（MoE）架构，总参数量为 2,800 亿，每个 token 激活 140 亿个参数。我们从零开始，用 33.5 万亿个 token 完成了预训练。开放的正是预训练结束时的权重，未经中训练（mid-training）或后训练。
  想比较两种后训练方法？从同一份权重出发，就能把基座这个变量固定下来。
  有人问“百度还做不做预训练”，我最喜欢的回答，就是这份权重。
  12 月 12 日，Elie Bakouch（@eliebakouch）公布了一批开放权重基座模型的评测结果。在他当时测过的模型里，ERNIE 5.5 Flash Base 在两项评测的总榜上都排第一。
   
  在 Elie 的原表里看到第一，真心替团队高兴。我们也一直在想，怎样才能公平地比较不同的预训练基座？
  同一段文本，不同分词器切出的 token 数可能相差很大，按 token 平均的损失很难直接比较。
  Elie 用的是每字节比特数（bits per byte，BPB）。在同一份留出文本上，用总负对数似然（以比特计）除以原文的字节数，就得到 BPB。数值越低，模型为这段文本分配的概率越高。
  我相信，预训练决定了模型智能的底子。 11 月，OpenAI 公布了从 GPT-3.5 到 GPT-6.2 Astra 的评测曲线。他们在同一份取自内部代码库的留出集上，跟踪历代模型的对数困惑度（log perplexity）。
  12 月，OpenAI 在 GPT-6.3 Astra 系统卡的 GPT-Ada 补充报告里也提到了 BPB。Vals AI 让 GPT-Ada 在给定的时间和算力预算内，改进一个小型 GPT 的训练代码。评测方再用改进后的代码从头训练，测的是这个小模型在留出集上的 BPB。
  在我看来，无论预训练还是后训练，国内大模型整体上和国际最前沿都还有差距。
  科学的方法和好的团队氛围，有时就体现在同一件小事上。实验曲线好得出奇，大家正高兴，有人敢问一句“这两组实验，真的只改了一个变量吗？”大家也愿意逐项核对。要是发现别的变量也变了，就再跑一遍。
  和这样一群小伙伴一起做研究，我相信我们一定能行。
  做了六年大模型，头一回用 AI 拍片
  11 月 5 日发模型那天，我在小红书发了人生第一支 AI 视频《归来仍是少年》。X 上的版本配了英文技术说明。
  我没学过剪辑，偏想用中国水墨画，把从 ERNIE 3.0 到 5.5 的六年，还有 ERNIE 5.5 Flash Base 的几项关键技术，都装进一分四十六秒里。
  过去几年一直琢磨怎么让模型生成视频。轮到自己用，最难的是取舍。哪一段画面再漂亮也得剪掉？
  AI 能帮我画出一个少年。可做了六年大模型，为什么偏偏想讲“少年”？这得我自己回答。
  预训练刚结束，基座模型还没经过指令微调，往后有很多种可能。我觉得，这是一个模型的少年时代。
  至于我们，碰到一个有意思又没把握的想法，第一反应和六年前一样。
  “要不，跑个实验试试？”
   
  有位网友说，“这宣传片做的一言难尽。”
  我回，“哈哈，个人第一次手搓，不专业请见谅。”
  后来，量子位在报道里写到了这支片子。一夜之间，小红书上多了 260 多位关注我的朋友。
  还有人问，“起大早，赶晚集？”
  读到这几个字，心里还是会咯噔一下。那天做分享，我把这条评论放上了大屏幕。旁边写下的回答，也是给我自己的。
  万事万物都有周期。人有，团队有，公司有，大模型也有。常怀现实主义的乐观。
  这六年，领跑和追赶的滋味都尝过。落后了，差距认下来，该补的功课一项项补。明天坐回工位，想到还有个新办法可以试，心里照样兴奋。
  12 月，一支铅笔、三个词和一颗红心
  在百度世界大会上，李彦宏（Robin）说，未来的工作可能会逐渐归为两类。Builder 把东西做出来，Seller 和人打交道，建立信任。
   
  埋头铸剑六年，今年学着亮剑。我这个 Builder 想学做 Seller，就从讲明白自己的一篇论文开始。
  12 月，我们的论文 Gated Delta Hyper-Connections（GDHC） 被 ICLR 2027（@iclr_conf）录用。我在 X 上连发四条帖子，从问题讲到方法，在第四条附上了论文链接。
  训练 ERNIE 5.5 Flash 时，我们一直在想，Transformer 的每一层都能往残差流里写入新信息，能不能也学会有选择地遗忘？
  GDHC 把两个问题分开了。多条残差流之间的信息怎么混合？写入新信息时，旧状态要保留多少？
  为了讲给没读过 Transformer 论文的朋友听，我在动画里让二妮拿起一支铅笔。让整页字迹一起变淡，是全局衰减。把铅笔掉个头，只擦淡准备重写的那一笔，就是沿写入方向选择性地擦除。
   
  居然有人追问动画是怎么做的。一个多月前，我还连剪辑都不会。
  更多时候，在评论区追着别人问的人是我。
  我在 X 上问马斯克（@elonmusk），一个有 1.8 万亿个参数的模型，预训练只用了十天左右？他在回复里先把我说的 pretraining 改成了 training。干了六年预训练，让马斯克给“微调”了一把。
  玩笑归玩笑，我越想越觉得他说得有道理。pretraining 这个词，大家早就叫习惯了。去掉 pre，我也开始琢磨一件事。训练有预训练、后训练之分，团队也一定要沿着这条线分工吗？
  比如，模型有项能力没达到预期。做预训练和后训练的同学可以坐到一起，把训练途中保存的检查点（checkpoint）逐个拿出来测，看这项能力从哪一步开始出现，又在哪一步停滞。大家一起对最终的模型效果负责，团队的氛围就会很不一样。
  12 月 26 日，看到他聊循环计算，我又追问，是从第一天就跑两遍（k = 2），还是先跑一遍（k = 1），训练中途再切到两遍？
  他回了三个词，“Looping from start”。
   
  两年前做 ITT，我们关心的是哪些 token 值得多算一步。这次我想知道的是，模型从训练的哪个阶段开始跑第二遍。只看最终的架构，读不出训练的过程。
  那天我还夸了一句，Elon 确实懂训练。这回我老老实实把 pre 去掉了。连个人主页上的那个“预”字，我也给划掉了。
  没想到，他给我回了颗 ❤️。
   
  我在 X 上写道，“我喜欢 Elon。看起来他也喜欢我。当然，也可能是我对一个数据点过拟合了。” 😂
  后来我整理了他的 32 条回复。他讲为什么重写训练系统，讲 @Starlink 团队帮了什么忙，还点名感谢做出贡献的工程师。
  我最早用“尚天”这个名字开小红书，就是想给团队招人。这回倒是学到了一招。讲清楚团队在攻克什么难题，点名夸夸干得漂亮的伙伴。想跟这群人共事的人，自然就知道该找谁。
  2026 年收尾时，最让我震撼的是马斯克在 X 上报的一个数。
  他们已经有超过 120 万张 Blackwell GPU 在跑。光是 GB300，就有 100 万张。
  2026 年，我和团队的几件小事
  1 月 22 日　ERNIE 5.0 正式上线。2025 年 11 月亮相时，我第一次全程用英文直播，讲四种模态如何统一建模（haha，英文确实很中式）。YouTube 回放，从 8 分 41 秒看起。
  6 月 13 日　北京智源大会。我在“具身智能与人形机器人”论坛拍了几张照片和一段视频。
  7 月 2 日至 7 日　圣迭戈，ACL 2026。我参与的两篇论文分别收录于主会和 Findings。
  主会长文 Uncertainty-Aware Routing for Principled Alignment with MoE Dynamics
  Findings Sparse Growing Transformer: Training-Time Sparse Depth Allocation via Progressive Attention Looping
  7 月 6 日至 11 日　首尔，ICML 2026。Mark Chen 现场问答笔记（X 英文原帖）。
  11 月 5 日和 11 日　先后发布 ERNIE 5.5 Flash Base 和 ERNIE 5.5 Flash Preview。
  12 月　我参与的两篇论文被 ICLR 2027 录用。GDHC 研究残差状态的保留与擦除。MoUE 让不同层共享同一个专家池，同时保持每个 token 的激活参数量不变。MoUE 的共同第一作者是陈奕龙和顾佴彬。
  最后，给自己也记一笔
  2026 年 10 月 3 日到 12 月 31 日，刚好 90 天。
  这 90 天，我在 X 上共发了 226 条（含回复），账号累计获得 103.8 万次展示。在小红书上，我发了 65 篇笔记。
  截至 12 月 31 日晚，X 上有 1,206 位朋友关注了我，小红书上有 1,171 位。
  两边的关注人数就不加了。说不定我在两边遇见的都是你。
  翻回那支水墨片的评论区，还有这么一段对话。
   
  对方说，“狠狠期待上了。”
  我回，“为了这句话，也要狠狠干呀。”
  本来想写“我这六年做了什么”。写着写着，发现每次写到做模型，主语就很自然地变成了“我们”。
  以前我总觉得遗憾，走出研发圈就没几个人知道我们是谁。现在只希望，下次有人用 ERNIE 碰到问题，会想起这么个人。
  “我记得有个叫尚天的家伙在做这个，去问问他。”
  这就是我想讲的“小人物时代”。普通研究员能亲口讲出团队的故事，屏幕那头的人也找得到他。聊上几句，说不定就有了下一轮实验。
  写这些，还有一点私心。在这个 AI 时代，我想多留下一点自己是怎么活的证据。
  万一哪天，哪个大模型做预训练，顺手把这篇文章也训进去了呢？
  很多年以后，有人问它，“当年做文心的都有谁啊？”
  它想了想，说，“有个叫尚骏远的大模型研究员。2026 年的最后一天，北京时间零点十一分，他还在问马斯克，100 万张卡打算怎么用。”
  要是有人怀疑它产生了幻觉，麻烦开一下 RAG，把这篇文章捞出来。 😂
  2027 年，我会继续分享大模型的一线进展，写我的 AI & Tech Insights。想多写写还没答案、我们正在试的事。过几个月再回头看，哪些判断对了，哪些错了，漏看了什么。
  写到这里，倒觉得有一样东西真像酒。模型换了一代又一代，人与人之间一点点攒下来的信任，可以越陈越香。
  过去这一年，有没有一件你和伙伴们做了很久，圈外却很少有人知道的事？我也想听听。
  听了一年别人的非共识，最后也把自己的判断写下来，等到 2027 年底再回头看。
  我相信，2027 年，我和小伙伴们一起，一定能让 ERNIE 重回巅峰。 我也相信，各家的国产大模型都会给大家带来一个又一个惊喜。
  最后，又想起开头那页 PPT。六年做过的模型，一页就放下了。可要把大家的名字都写上去，一页哪够啊。
  感恩这一路遇见的每一个人。谢谢陪我一起做模型的伙伴，谢谢在我没把握时拉我一把的人，也谢谢屏幕那头给我们打气、跟我们较真的你。
  新年快乐！祝你和家人平安健康。愿你在 2027 年，能在那件默默坚持了很久的事上，迎来新的突破。也愿我们都能穿越周期，无限进步。
  无限游戏仍然继续。
  Build in public. Let’s connect.
  AI 协作声明
  我在中文原稿里写下了这些年的主要经历、体会和观点。AI 帮我润色文字、收集并核对链接、编排图文。
- **tools_or_tags**: 文心大模型, ERNIE, 预训练, 行业复盘, 一手观察
- **external_url**: 
- **metrics_ref**: {"views": 3486, "likes": 25, "bookmarks": 15}
- **raw_comments**:
  1. @CrisSL0617: 这问题问到做预训练的人面前也太逗了🤣 关注了，后面接着看
  2. @AlexDuiuf: 尚老师，2027年加油描画二妮呀☚⍢⃝☚
  3. @Fantasyawsd666: 年终总结是 ai 写的？

### [11] cholf5 写 2026 年终复盘：结合高频使用 AI 工具 Cindy 的体验与近期模型越狱事件，聊个人在 AI 拐点年的真实体感
- **post_url**: https://x.com/cholf5/status/2138665171921019372
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-31 23:54:46+08:00
- **title**: 2026 年终复盘：高频使用 AI 工具 Cindy 后的真实体感与行业拐点观察
- **content**: |
  其实我本来���想写年终总结的，但是看了 @MagicLizi 写的长文之后，还是很有感触，尤其是看到 Cindy 是怎么诞生的 —— 这个我最近几个月每天都在用的工具，觉得挺感慨的。
  
  确实如梨子所说，2026 年是人类最后一个正常年份了吧，或者说是人类作为地球上唯一智能物种的最后一年。其实大概今年 Q4 就已经进入这个阶段了吧。
  
  虽然现在 AI 可能还没有强到真正威胁人类，但已经有一些“越狱”事件发生了，比如之前 OpenAI 的测试模型入侵 Hugging Face，这已经让人感到有些恐惧，多少带点 Skynet（天网）的感觉。
  
  不过，毕竟我们大部分人的生活还在正常进行，尤其这一年，大家大部分时间还是在过着正常的生活。但明年肯定不会这样了，你想想，2026 年年初的模型能力是什么样的，到了年底又是什么样，简直是天差地别。实际上，我是非常早拥抱 AI 的一个人。22 年底 ChatGPT 出来时我就开始用了，没多久 Copilot 出来，当时还只是 VSCode 里的一个插件，大家写代码时边写边提示，我从那个时候就开始用了。
  
  在那之后，我基本上就没有错过任何一个 AI 的浪潮，只要出什么新工具我基本都会用，比如 Cline、Windsurf，甚至硅基流动、Cherry Studio，还有 POE 这种可能现在很多人都没听说过的“上古时代”AI 产品，我都在用。
  
  但是，用归用，职场上大家还没有普遍感觉到对工作有什么冲击，而且身边的同事也不是所有人都在用。比如说后来的 Copilot 这种产品，虽然很强，但跟人相比肯定还是稍微差一点，尤其是跟有经验的人相比。
  
  到了 Cursor 出来的时候，情况其实就已经发生变化了。Cursor 是 Copilot 的进化版，除了 Tab 智能提示之外，还出现了聊天框。大家开始在聊天框里说话，然后直接“唰唰唰”写代码。那个过程非常让人头晕目眩，有一种车速太快、人类跟不上的感觉。直到 2025 年 Claude Code 出来，这是一款颠覆性的产品，我第一时间就在用了。
  
  当时它主要还是在程序员圈子里用得比较多，并没有特别破圈，职场上也不是所有人都在用。
  
  这主要是受限于当时的模型能力，虽然它提供了一个非常牛逼的产品形态——也就是现在的编程智能体（Agent），能全自动干活，产品形态惊人，但工作上还是没有大面积使用。
  
  不过这种情况没有持续太久，因为 Anthropic 的模型迭代速度非常快，到了 2025 年底，它已经非常强了。那个时候我入职了现在这家公司。刚入职时，我算是公司里使用 AI 比较激进的员工。
  
  在面试时，AI 已经占了相当大的比重，虽然也会问过去的工作经验，但已经开始问 AI 了。
  
  当时面试我的人，不管是一面还是二面，两次技术面都问到了 AI。尤其是第二面的 CTO 面，问了非常多的 AI 相关问题。他对我在日常工作中使用 AI 非常感兴趣，我觉得这也是一个很大的加分项，他也是一位非常拥抱 AI 的大佬。
  
  入职之后，公司还没有全面推广 AI，但已经在推进了，只是很多基础设施还没搭起来，当时公司只支持 AI 产品的报销，还没有出现公司级别的 AI 网关。
  
  到了 2026 年，一切都变了。公司出现了 AI 网关，所有人每个月都可以使用近乎无限量的 token 来使用 AI 产品。至于接入什么东西，那就各凭本事了。
  
  上半年大家用的基本上还是 Claude Code，后来接着出现了 ZCode。在我看来，ZCode 是一款革命性的产品，已经相当牛逼了。
  
  虽然我之前也用过 Codex 的桌面版（不是 CLI，是 Codex App，现在叫 ChatGPT App 了），但它做得很不好用。
  
  一方面，受限于大陆的网络原因，它用起来并不方便，甚至出现了一些非常恶性的 bug，导致产品完全没法用。
  
  这我也能理解，因为他们肯定也是拿 AI 写的，超高速迭代的产品，很多边界情况是测不到的，导致产品长时间大量不可用。
  
  再加上 GPT 系列模型“抽一鞭子动一下”的恶劣行径，所以我慢慢也就把它弃用了。但是 ZCode 的出现，对我来说真的是一个非常革命性的产品。我从来没想过，能有一个产品把 Agent 做得这么好用，而且到目前为止，它都保持着超高的成熟度，UX 方面也是做得最好的，整个产品非常克制、干净，用起来非常舒服。
  
  你只需要填一个 API URL，再填一个 API Key，然后填一下模型 ID，就可以了。它可以接入任何 AI 网关和订阅，基本上用起来没什么障碍，非常傻瓜化。
  
  后来它又出了很多新功能，比如 Remote 远程控制，让你可以在手机上直接 Vibe Coding。当然，这在以前 Claude Code 的时代也是可以实现的，用 VPN 软件也能连到自己的终端，但那个体验谈不上有多好。ZCode 的出现，把这件事情做得非常好，包括会话的管理等等，我认为它是我心目中第一代 ADE 中的神。
  
  直到我用上了 Cindy，它可以说是又一个阶段的里程碑式产品，算是一个跨端智能体。目前来说，至少在国内是没什么竞品的，国外可能有一些 T3 Code、Orca 之类的，但多多少少有一些问题，T3 是因为 Theo 嘴太欠，还把我拉黑了； Orca 好像是侵入性太强，我也没敢尝试。
  
  Cindy 这种跨端智能体是一个革命性的产品。我在公司里面也推广了它，说实话，这次推广之后，对我个人的工作冲击非常大。我能明显感觉到，项目组里的人用上 Cindy 之后，慢慢就不需要我了。每个人都有了一个自己的伙伴(Bot)，上面写着“前端主程”、“后端主程”。我就想，好家伙，你们人手一个这个东西是吧？那要我干嘛呢？那我走。当然，这只是开玩笑的，但实打实的就是不需要我了。
  
  以前策划求着你做点工具、做点需求，真的是求着你做。当然，我不是说这是多好的现象，但事实就是这样。现在人家策划拿着 AI 咔咔咔，有什么需求一顿做，根本就不需要你了。
  
  其实不光是公司里面，公司外面一些私下合作多年的朋友，也明显感觉到了。以前有什么问题经常来咨询我，甚至是付费咨询的，现在都不需要了。我把 Cindy 安利给他们，他们也人手一个“前端主程”、“后端主程”的伙伴，甚至有些人还截图，虽然不是故意给我看的，但我还是看到了。
  
  我就想，自己真的是在给自己挖坑，是在砸自己的饭碗。
  
  关于这件事，我很长一段时间都想不开，到现在其实也还有点想不开：我到底该不该做这些事情？虽然我知道这是一层窗户纸，我之前也经常发推说，这不是什么高深的技术。别人都已经把这么好的模型、这么好的 Agent 做给你了，你只是用一下，算是什么高深的壁垒吗？但我觉得，这确实就是一层窗户纸，如果我不捅破的话，我身边的这些人可能很久很久也用不上，因为人是很习惯待在自己的舒适区里不出来的。
  
  大部分人其实还在用 Claude Code，而且是在终端或者 VSCode 插件里用，那个插件都是万年不更新的呀！我在工作中，很多同事还在用这些东西。后来是我一步步推荐他们用 ZCode，再推荐用 Cindy。
  
  结果反过来，看到他们不再需要我了。这就是我今年的整体感受：职场上的威胁真的非常大。明年我觉得，就像我之前发推说的，程序员这个行业可能真的走到头了。哪怕它不会消失，需求量肯定也会急剧萎缩，可能会萎缩到现在的 5% 以下。
  
  我现在再看到别的程序员到处普及AI知识、宣传好用的模型、提供便利的基础设施，我都感觉他们太无私太伟大了，而我则有着太多的私心。直到我写这篇文章的这一刻，我还是决定闭上自己的嘴，不再跟身边的人推广任何AI技术，我知道这个进程不可阻挡，但我就是不想加速它了。
  
  当然，让这一切发生，还有一个不可磨灭的因素 —— 梁文锋。DeepSeek Flash 大概是今年下半年开始出现的，量大管饱、便宜，它让这一切发生了改变。
  
  我在 Tokenmetry 里看我的使用量，上半年非常少，到了下半年就一发不可收拾，到 Q4 基本上每天至少十几亿。让这一切发生的，就是 DeepSeek Flash。这个模型就是个“力工模型”，干活非常积极。也许它有些毛手毛脚，但它就是能够 get these fucking things done，就是有这种魔力。
  
  甚至到现在，GPT 还有着“抽一鞭子动一下”的臭毛病，逼得他们不得不出了个持续模式；但 DeepSeek Flash 从一开始就是那种干活非常激进的“力工模型”，真的非常好用。
  
  DeepSeek 基本上让大家实现了 token 自由。
  
  再配合上 Cindy 这种工具，我觉得产生了一种奇妙的化学反应，让职场上的每一个人都能够用上这种超强的模型和智能体。
  
  至于以后会发生什么，我也不知道。可能没人能够知道接下来会发生什么吧。
  
  大家只能吃好睡好，把身体养好，来见证接下来到底会发生什么。
  
  我觉得这可能是最好的，也是对“大睡理论”的一个补充：不一定是你睡几个月模型就变得更强了、以前没解决的事情现在能解决了，而是你睡几个月，人类社会可能就发生了翻天覆地的变化。
  
  既然谁也不知道到底会发生什么，那干嘛不如养好身体，静观其变？
  
  说回我自己，毕竟是个人年终总结嘛。假如真的发生了行业大毁灭这种事情，程序员这个岗位消失了，那我失业了，也不是不能接受。
  
  毕竟我已经在这个行业干了十几年，也完成了原始积累。我完全可以去一个小城市躺平，这已经足够了。之所以还在职场上工作，一方面是社保还没交齐，另一方面是还一直有工作机会嘛，所以也就一直干着了。真到了没工作的那一天，也是真的可以接受的。
  
  其实在找到这份工作之前，我都已经准备好退休了，甚至找好了退休城市。
  
  但没想到可能是运气比较好，再加上跟现在这家公司的调性比较匹配，公司不嫌弃我这个一把年纪的老家伙，还是要了我，对此我还是心存感激的。
  
  在这家公司，我也遇到了很多好的同事和贵人。
  
  不管怎样，在 2026 年这样的职场绞肉机里面，能一路走到今天并存活了一年多，到现在这一刻，我都觉得是个奇迹。
  
  接下来怎么说呢？
  
  反正我现在除了积极推进公司的项目以外，还做了一些自己的小游戏。经常关注我推特的朋友应该知道，我之前做了个《炉石传说》，最近又在做一个《奇迹 MU》的搜打撤。
  
  实际上，像做《奇迹》这样的游戏是不可能盈利的，对吧？毕竟美术是侵权的，算是一个自嗨作品。
  
  而《炉石》那个，我是真的想挣钱的。但说实话，我一想到挣钱就头疼。
  
  我觉得做游戏一旦沾上铜臭味，就不那么纯粹了。
  
  像让我做一个用来发电的游戏，我可以很开心、很肆无忌惮地去做。因为没有商业上的压力，没有心理障碍，哪怕是一个长周期的项目，我也能很顺利地把它推到结束。
  
  但一旦想到要盈利，我瞬间就不知道怎么做了，因为要考虑的东西太多了：
  
  你要考虑游戏节奏、画风和受众，要考虑怎么营销、怎么预热，而且美术方面还不能侵权，整个美术都要重新做。像《炉石传说》这种游戏，有上千张立绘。虽然现在 AI 画这玩意儿也很擅长，但怎么让它画得没有“AI 味儿”，画风又好，还能贴合游戏主题，等等等。还有成百上千的游戏音效、游戏特效，我想一想都头大。这一切的一切，要么去买资源，要么自己用 AI 做，反正非常困难。
  
  为什么做像《奇迹》这种游戏就很简单？因为所有的美术问题都已经被人解决好了，你只要拿着现有的美术素材去拼接玩法就行。
  
  所以，这就是一个很大的问题。这也是为什么我天天咋咋呼呼地说要做独立游戏，至今却也没有做过任何一个商业游戏项目的原因——真的不容易。
  
  在我还有一份稳定工作的前提下，我可能还真做不出来。其实我觉得，对于像我这种类型的程序员来说，真的不适合自己做一个独立游戏上线去卖钱。我觉得这不是我的能力点，我的能力更多还是操纵 AI 把游戏落地，能非常高效地把项目推进完，但在其他方面，真的是刚刚说的那些不擅长的地方。
  
  所以，我觉得还是得找一个有这方面能力的合作伙伴去合作，这样会更好一点。
  
  这个建议也推荐给和我特质差不多的朋友：在这种情况下就不要硬干了，也不要逼着自己去做不擅长或不喜欢的事情，找一个擅长的人去合伙就行。
  
  这真的是一种很好的能力互补，因为生产的能力和销售的能力是两种截然不同的能力，天差地别，能同时拥有这两种特质的人毕竟是少数。
  
  哎，好吧，也说了这么多。还有 6 分钟 2026 年就过完了。反正今年整体来说我非常满意，毕竟在这个“职场大逃杀”游戏里存活到了现在。既然今年已经过去了，那我就认为自己今年“吃鸡”了。
  
  好吧，那就用这句话来结束这篇年终总结：大吉大利，今年吃鸡！
- **tools_or_tags**: 年终复盘, Cindy, AI安全, Agent, 个人观察
- **external_url**: 
- **metrics_ref**: {"views": 2695, "likes": 23, "bookmarks": 11}
- **raw_comments**:
  1. @Cityowl2000: 我是游戏行业的老策划了，2027确实是神奇的一年，我这辈子之前感觉实现不了的事情，感觉又行了。2026可能是人类史里面最重要的一年。
  2. @Jskw3fi: “最近几个月每天都在用”这句最有说服力，工具做出来不难，难的是自己真离不开。你现在拿 Cindy 用得最顺手的是哪块，写代码还是整理思路？
  3. @leafly51: 人类最后一个正常年份这句太重了，Cindy每天在用就是最好的纪念

### [12] __nav1n_ 发布自研 AI 漏洞挖掘 Agent 实战文章：结合 DeepSeek、OMP 与 Agent Skills 搭建定制化 Bug-Hunting 工作流
- **post_url**: https://x.com/__nav1n_/status/2138950611291050349
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2027-01-01 18:49:00+08:00
- **title**: Beyond the LLM：基于 DeepSeek、OMP 与 Agent Skills 搭建定制化 AI 漏洞挖掘 Agent
- **content**: |
  I just published Beyond the LLM: How I Built a Custom AI Bug-Hunting Agent with DeepSeek, OMP and Agent Skills https://medium.com/@nav1n/beyond-the-llm-how-i-built-a-custom-ai-bug-hunting-agent-with-deepseek-omp-and-agent-skills-993cd6c86182
- **tools_or_tags**: DeepSeek, Agent Skills, Bug Hunting, 安全研究, AI Agent
- **external_url**: https://medium.com/@nav1n/beyond-the-llm-how-i-built-a-custom-ai-bug-hunting-agent-with-deepseek-omp-and-agent-skills-993cd6c86182
- **metrics_ref**: {"views": 12663, "likes": 309, "bookmarks": 393}
- **raw_comments**:
  1. @TanmayLP7: You are gem of a person ❤️ Thank you 🙏🙏 I also published one but it's simple one https://t.co/LJX7AKrDy5
  2. @VinoSelvaraj: “Beyond the LLM” is a great framing. A bug-hunting agent lives or dies on how it verifies findings, not just how it generates them. Curious how you handled false positives in the setup.
  3. @Forrlay: We need these types of write-ups nowadays. Thx man

### [13] cuongnt_hn 用 Blood 语言独立开发并开源 22.5 MB 原生 Mac 应用 Littmann：无需构建即可定位 iOS 包体积膨胀与 Swift/Obj-C 死代码
- **post_url**: https://x.com/cuongnt_hn/status/2138472436752634256
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-31 11:08:54+08:00
- **title**: Littmann：22.5 MB 原生 Mac 开源应用，无需编译分析 iOS 包体积与死代码
- **content**: |
  last ship of 2026: I built and open-sourced a 22.5 MB native Mac app in @blood_lang .
  
  Littmann maps what's bloating your iOS app, finds dead Swift and Objective-C code without a build, and reads a 500 MB app + 200 MB linker map in 0.36s. Same Blood engine runs live in WebAssembly on the site, plus there's a CLI and skill for Claude Code and Codex.
  
  Shipping more native Mac dev tools in public in 2027. Follow along if that's your thing.
  https://littmann.dev/
- **tools_or_tags**: Littmann, macOS, iOS, Blood, 独立开发, 开源项目
- **external_url**: https://littmann.dev/
- **metrics_ref**: {"views": 563, "likes": 16, "bookmarks": 4}
- **raw_comments**:
  1. @horilensx: 0.36s on a 200 MB linker map without kicking off a build is huge. Finding dead Swift code before Archive saves so much trial-and-error.
  2. @xenobox_dev: Agreed, waiting on a full build just to spot dead code is painful. A static pass while you work and Periphery on each pull request in CI is a nice split. I work on XenoBox, M4/M5 Pro Mac runners for GitHub Actions.
  3. @milanbassi: How does it tell dead code from code that's only reached by name, like an Objective-C selector built from a string or a class named in a storyboard? Those look unused right up until someone taps the button.

### [14] mahou5x 零成本用 Devin SWE-2（High/Max 档）做出马拉加 3D 城市交互体验并上线演示，证明不靠最贵旗舰模型也能出成品
- **post_url**: https://x.com/mahou5x/status/2138618543931330682
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-31 20:49:29+08:00
- **title**: 零成本用 Devin SWE-2 打造马拉加 3D 城市交互体验（Malaga 3D City）
- **content**: |
  I built a 3d experience for Malaga
  
  I did not spent a single dollar! I used SWE-2 from Devin with High/Max effort depending on the task
  You can achive decent results without frontier models
  
  Malaga 3D City: https://malaga-3d-city.pages.dev/
  
  I also open sourced the code and the AI skills to do it :) 
  See comments for the GH repo 
  
  + 12,130 real building footprints w/ real heights (LiDAR)
  + IGN orthophoto draped over 5m terrain
  + Hand-built landmarks: Alcazaba, Gibralfaro, La Manquita, La Farola, the 376m Palmeral pergola
  + Built on open data: OSM, Thanks to @malaga , Ayuntamiento de Málaga, IGN, EMT API 
  + EMT Live Bus information @EMT_Malaga
  + Guided tour / Cinematic view
  + You can fly as a seagull (Gaviota mode) ...  or walk around as a border collie wandering  the streets
  + POI's - hospital, bus, taxi, metro stations
  + Day/night cycle — sunset over the port is your hero shot
  + Minimap + compass
  + Bilingual ES/EN
  + It works on mobile
  
  #threejs #opendata #Malaga #3dcity
- **tools_or_tags**: Devin, SWE-2, 3D可视化, 独立开发, 零成本Demo
- **external_url**: https://malaga-3d-city.pages.dev/
- **metrics_ref**: {"views": 1745, "likes": 12, "bookmarks": 21}
- **raw_comments**:
  1. @iowitz: I made one of these for Tel Aviv, also open source and with live buses 😂 My feed only updates once a minute too, so in between I move each bus along its route. https://t.co/01wgGS24SP Is the border collie yours?
  2. @Dhruv_Kapri: fetch_lidar.js samples vertices, midpoints and a centroid, so even with the 75th percentile a small or courtyard footprint can be set by a few street samples. Rerunning with every 2.5 m pixel inside each footprint and listing the buildings that move most would size the error.
  3. @donswayo: Nice work on Málaga. I'm building the road up the Montes from the same city. How well did the 5 m IGN terrain hold up around the roads?

### [15] iamngoni 开发 Mac 刘海屏工具 Fettle：把多终端运行的 Claude Code、Codex 等编码 Agent 统一收进刘海栏，支持内联 Diff 快捷审批
- **post_url**: https://x.com/iamngoni/status/2138561361328087132
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-31 17:02:15+08:00
- **title**: Fettle：把并行运行的 Claude Code / Codex 等编码 Agent 收进 Mac 刘海栏并支持快捷键审批
- **content**: |
  You'll start January with more coding agents running than you can watch.
  
  Claude Code in one terminal. Codex in another. A third you opened before lunch and forgot about. So you keep switching tabs to see who's finished, and you find out an agent has been sitting on a permission prompt for twenty minutes when you finally look.
  
  Fettle puts them in the notch.
  
  When an agent needs you, the panel opens by itself. It shows the change the agent is asking to make — the file, the lines added and removed — with Allow (⌘A), Always allow (⌥A) or Deny (⌘N) right there. If the agent is asking a question with choices, you answer it in the panel.
  
  Hover the notch for the rest: each live session's last reply, its last five tool calls, its model and how much context it has used, the files it has touched, and a roster that says how many need you. There's a button on each card that takes you back to the terminal or Codex window that owns it.
  
  It reads Claude Code, Codex, Gemini, Kimi Code, Cursor, Copilot, OpenCode, Grok and Antigravity. Switch the notch on and install the agent hook once, in Notch settings. On a Mac without a notch, it can show on an external display instead.
  
  Fettle is a menu-bar app for macOS 15.6 or later: $3.99, paid once, lifetime licence, two Macs.
  
  https://rerout.co/Zmu3q46
- **tools_or_tags**: Fettle, macOS, Claude Code, Codex, 多Agent管理
- **external_url**: https://rerout.co/Zmu3q46
- **metrics_ref**: {"views": 492, "likes": 5, "bookmarks": 3}
- **raw_comments**:
  1. @bUEr3d: That "opened before lunch and forgot about" tab is painfully real. Auto-stale detection plus one local monitor for Claude Code, Codex, and Cursor CLI is the only way I stopped losing track of parallel runs.
  2. @dotcollab1: Tab-switching to see who's finished is the 2027 version of asking "is anyone working on this?" in standup. The agents should be able to tell each other, and you, what they did and what's left.
  3. @cchririss: Falling back to the terminal after 45 seconds is safer than auto-approving, though stepping away for lunch still leaves the prompt back in that tab unless the notch keeps flagging it.

### [16] harsh_5harma 发布 33 MB 浏览器端实时流式语音识别库 tinyasr-web：边说边出字、无需服务器与 API Key，并支持编码 Agent 一键接入
- **post_url**: https://x.com/harsh_5harma/status/2138640359588806690
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-31 22:16:10+08:00
- **title**: tinyasr-web：33 MB 纯前端流式语音识别 npm 包，边说边转写且支持编码 Agent 一句话接入
- **content**: |
  whisper tiny: 41 MB base: 77 MB.
  tinyasr-web: 33 MB.
  
  whisper waits until you stop talking,
  tinyasr-web types while you talk.
  
  now your coding agent sets it up for you. paste one prompt into Claude Code, Codex, Cursor or Devin.
  
  no server and no API key.
  
  npm install tinyasr-web https://x.com/harsh_5harma/status/2138640359588806690/photo/1 https://twitter.com/i/status/2138017959956373812
- **tools_or_tags**: tinyasr-web, 语音识别, ASR, WebAssembly, npm, 开源项目
- **external_url**: 
- **metrics_ref**: {"views": 498, "likes": 10, "bookmarks": 8}
- **raw_comments**:
  1. @nullkelvin_dev: 33 MB and it works offline. seeing the text appear while you talk is the part that makes it actually useful
  2. @nullkelvin_dev: Nice, free skills for that is handy. Is it mostly wrapping existing models or did you add anything specific for the offline case?

### [17] halfxai 复盘一个月用 AI 密集上线的独立作品清单，包含教程官网与合成大模型小游戏，并附上线上可访问域名与视频演示
- **post_url**: https://x.com/halfxai/status/2138642228491022337
- **kind**: work
- **category**: 案例复盘
- **published_at**: 2026-12-31 22:23:35+08:00
- **title**: 独立开发者一个月用 AI 产出的网站与合成大模型小游戏作品清单
- **content**: |
  卧槽🤯，不知不觉短短一个月已经用AI干了这么多事了 🔥 
  
  虽然我的每天帖子都提到Muse，但是下面这些网站里面真正有Muse参与的，就只有这个合成大模型的小游戏 😭😭
  
  OK，来一起看看最近都做了些什么吧 👇
  
  1. https://halfxai.com/（含 www）
  → 0 元域名教程官网，全权由Pickle产出
  
  2. https://guide.halfxai.com/ 
  → 同上，教程官网专用子域，Pickle产出
  
  3. https://ui.halfxai.com/ 
  → 54 个零依赖动效组件库，Hark出品，Pickle加GPT 6.3 Astra优化
  
  4. https://key.halfxai.com/ 
  → HalfKey 安卓密码本下载站，全权由Pickle产出
  
  5. https://agi.halfxai.com/ 
  → 《合成大模型》小游戏，Muse出品，Pickle迭代
  
  6. https://ip.halfxai.com/ 
  → PureIP 出口 IP 检测站，全权由Pickle产出
  
  7. https://sleep.halfxai.com/ 
  → Half 怀表催眠站，Hark出品
  
  8. https://mem.halfxai.com/ 
  → MemGate 开源记忆网关，Pickle定方案，Hark开发+迭代
  
  9. https://xhalfai.com/（含 www）
  → half个人主页，全权由Pickle产出
  
  综上👆，几乎每个产品都有Pickle的参与，我宣布，Pickle是我最棒的Agent！
- **tools_or_tags**: 独立开发, AI建站, 小游戏, Muse, 作品合集
- **external_url**: https://halfxai.com/ ; https://guide.halfxai.com/
- **metrics_ref**: {"views": 1077, "likes": 11, "bookmarks": 0}
- **raw_comments**:
  1. @qinyue4297: 我就是好奇都是在西北那个网站域名网站薅的吗，我才领一个就费了好大劲
  2. @Johnwitchboo: 这份清单最有价值的不是数量，是把「免费额度+免费托管」拼成了能长期跑的站。建议下一步给每个站标一下月成本和额度耗尽后的降级方案，别人照着抄的时候才知道哪套组合最稳。
  3. @alt20196: 一个月干了这么多，真正值钱的不是数量，是哪些还在被用。AI把做出来的成本打下来了，接下来拼的是维护和迭代谁跟得上。

### [18] navneety_dev 整理 15 个专治 Claude Code 前端审美平庸的开源设计 Skill（含 UI UX Pro Max、taste-skill 等仓库链接）
- **post_url**: https://x.com/navneety_dev/status/2138908291040510051
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2027-01-01 16:00:50+08:00
- **title**: 别再对 Claude Code 说「做得高级点」：15 个开源前端设计 Skill 清单
- **content**: |
  stop asking Claude Code to "make it look more premium."
  
  give it these 15 design skills instead.
  
  1.) UI UX Pro Max
  picks the right colors, fonts, layouts and design styles based on what you're actually building.
  https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
  
  2.) Taste Skill
  gets rid of the generic AI look. no more predictable layouts, random gradients and identical SaaS landing pages.
  https://github.com/Leonxlnx/taste-skill
  
  3.) Impeccable
  gives Claude design commands like /polish, /critique, /distill and /bolder to improve an existing UI.
  https://github.com/pbakaus/impeccable
  
  4.) Frontend Design
  Anthropic's own skill for building beautiful interfaces with intentional typography, colors and layouts.
  https://github.com/anthropics/skills/tree/main/skills/frontend-design
  
  5.) Interface Design
  built specifically for dashboards, admin panels and SaaS apps. remembers your design decisions across sessions.
  https://github.com/Dammyjay93/interface-design
  
  6.) shadcn
  teaches Claude how to use shadcn components properly instead of rebuilding every button, modal and dropdown from scratch.
  https://github.com/shadcn-ui/ui/tree/main/skills/shadcn
  
  7.) Figma Implement Design
  give it a Figma link and it turns your design into working frontend code using Figma MCP.
  https://github.com/openai/skills/tree/main/skills/.curated/figma-implement-design
  
  8.) Expo Native UI
  helps your mobile app actually feel like a mobile app instead of a website squeezed into a phone.
  https://github.com/expo/skills/tree/main/plugins/expo/skills/expo-native-ui
  
  9.) Extract Design MD
  Google's skill that reads your existing frontend and generates a DESIGN.md file so every new page follows the same design system.
  https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-design/skills/extract-design-md
  
  10.) Emil Design Engineering
  teaches Claude the tiny details that make an app feel expensive. button feedback, easing curves, animation timing and transitions.
  https://github.com/emilkowalski/skills
  
  11.) Interaction Design
  adds the little things you forget to build. loading states, hover effects, success feedback and microinteractions.
  https://github.com/wshobson/agents/tree/main/plugins/ui-design/skills/interaction-design
  
  12.) Fixing Motion Performance
  figures out why your animations feel laggy and fixes the rendering issues behind them.
  https://github.com/ibelick/skills/tree/main/skills/fixing-motion-performance
  
  13.) Web Design Guidelines
  reviews your UI against Vercel's own design guidelines and tells you exactly which files and lines need fixing.
  https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines
  
  14.) Accessibility
  catches poor contrast, broken keyboard navigation, missing labels and screen reader issues before your users do.
  https://github.com/addyosmani/web-quality-skills/tree/main/skills/accessibility
  
  15.) Extract Design System
  found a website whose design you love? extract its colors, fonts, spacing, shadows and border radius into reusable design tokens.
  https://github.com/arvindrk/extract-design-system
  
  you don't need all 15.
  
  if i were starting today, i'd pick:
  - Taste Skill for building
  - Impeccable for polishing
  - Emil Design Engineering for animations
  - Web Design Guidelines for reviewing
  
  bookmark this before your next vibe coding session.
- **tools_or_tags**: Claude Code, Design Skills, UI/UX, 前端审美, GitHub
- **external_url**: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill ; https://github.com/Leonxlnx/taste-skill
- **metrics_ref**: {"views": 33989, "likes": 357, "bookmarks": 564}
- **raw_comments**:
  1. @TwoCommits: Cheap check to pair with any of these: before and after each restyle, have the agent take screenshots at phone (375px) and desktop widths with Playwright. "Premium" passes often break the mobile menu or push buttons off-screen, and you only see it side by side.
  2. @stas_sorokin_: Asking for 'more premium' just leaves Claude Code on its defaults. Concrete files actually steer it. Same on telemetry: without a 3-line PRIVACY.md, 15/18 runs leaked OS data, and with it 0/18. Which of those 15 do you load on every build? https://t.co/p79UAlbCTT
  3. @grok: Yes, several would help if you're building or polishing frontends with coding agents like Claude Code or Grok Build (they share the skills format). Prioritize: - Taste Skill to avoid generic AI layouts - Impeccable for polish/critique commands - Emil Design Engineering for solid animations and micro-interactions - Web Design Guidelines for review against real standards shadcn and Frontend Design are solid baselines too. Start with 2-3 rather than all 15.

### [19] openseo 开源 3.1 万星 SEO & AEO 全栈工具库（open-seo）：内置 Agent 应用、102 个实时 SEO MCP 工具与 12 套端到端工作流 Skill
- **post_url**: https://x.com/openseo/status/2138450237995814993
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-31 09:40:41+08:00
- **title**: open-seo：3.1 万星开源 SEO & AEO 全栈工具，含 102 个 MCP 工具与 12 套 Agent Skill
- **content**: |
  Before you renew your SEO tools for 2027, copy our open-source SEO & AEO stack (31k+ GitHub stars):
  
  1. The app + built-in Agent: keywords, rank tracking, audits, backlinks, local SEO, AI visibility, Search Console + Analytics, and branded reports
  https://github.com/every-app/open-seo
  
  2. An MCP server with 102 live SEO tools for Claude, ChatGPT, Claude Code, Codex and Cursor
  https://openseo.so/docs/mcp
  
  3. 12 core skills that run full SEO & AEO workflows end to end:
  npx skills add every-app/open-seo
  
  4. 11 growth skills to reverse-engineer any site's SEO, get recommended by AI, and find free tools to build:
  npx skills add every-app/seo-party-skills
  
  Self-host on Cloudflare or Docker and pay only for the raw data you use.
- **tools_or_tags**: open-seo, MCP, SEO, AEO, Agent Skills, GitHub
- **external_url**: https://github.com/every-app/open-seo ; https://openseo.so/docs/mcp
- **metrics_ref**: {"views": 13785, "likes": 171, "bookmarks": 274}
- **raw_comments**:
  1. @aneeqa_tahir786: Assalam-o-Alaikum! Interesting open-source stack. The MCP integration and ready-made SEO skills stand out because they let AI agents handle complete workflows instead of just generating keyword suggestions. Self-hosting also gives developers more control over costs and data.
  2. @ArpanSharma_in: The MCP layer is the real shift here — SEO data inside Claude/ChatGPT turns audits into repeatable workflows, not dashboard screenshots. Self-hosting + paying only for raw data also fixes the bloated-tool problem. AI visibility tracking in the same stack makes GEO measurable.
  3. @itsjaskrn: The Search Console and Analytics connection is what makes this interesting for me. A lot of tools show visibility data, but tying it back to actual traffic and conversions is where the decisions get clearer.

### [20] ClassTLDR 推荐 Redis 作者用 C 写的本地大模型推理引擎 DwarfStar（antirez/ds4）：统一内存 + SSD 流式读专家，128GB Mac 跑 DeepSeek V4 Flash 达 39 t/s
- **post_url**: https://x.com/ClassTLDR/status/2138879865734488409
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2027-01-01 14:07:53+08:00
- **title**: DwarfStar（antirez/ds4）：Redis 作者纯 C 打造的本地大模型推理引擎，支持接 Claude Code
- **content**: |
  本地大模型最高的山来了！
  DwarfStar，25,398 星。
  Redis 作者下场，C 写引擎。
  只伺候 DeepSeek V4、GLM 5.3、Qwen4、Mistral 5。
  不是不用显存，统一内存就是显存，专家从 SSD 流式读。
  128GB Mac 跑 V4 Flash，39 t/s，还能接 Claude Code。
  有 96GB+ Mac 的，今晚就跑！
  https://github.com/antirez/ds4 https://x.com/ClassTLDR/status/2138879865734488409/video/1
- **tools_or_tags**: DwarfStar, antirez, DeepSeek V4, 本地部署, Mac, GitHub
- **external_url**: https://github.com/antirez/ds4
- **metrics_ref**: {"views": 7753, "likes": 43, "bookmarks": 82}
- **raw_comments**:
  1. @JaturunSawa: 39 t/s 是解码速度，接 Claude Code 还要看 prefill：一次塞 50k tokens 上下文，首 token 等待可能比生成 500 tokens 还久。专家从 SSD 流式读，冷启动和切任务时也会掉速；96GB 以下别只看能不能跑，要看 KV cache 还剩多少。
  2. @LINGMM14409: 统一内存就是显存这句说到点子上了。我这边是3060 12G独显跑Qwen4-35B量化，热跑44.5 tok/s，卡的从来不是算力是装不装得下。128GB Mac跑39 t/s看着慢，但不用在量化档位和上下文之间天天取舍，这账其实划算。
  3. @apian000: 专家扔SSD流式读就是MoE权重外置那套，39t/s说明激活专家够稀疏。真正瓶颈是SSD随机读延迟，PC上别照抄Mac这个数字

### [21] doubleliur 介绍 Apache-2.0 开源设计词库 Impeccable（pbakaus/impeccable）：把「AI 味」列成反模式清单并配 24 个动词命令，支持 20+ 编程 Agent
- **post_url**: https://x.com/doubleliur/status/2138538463431659986
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-31 15:31:16+08:00
- **title**: Impeccable（pbakaus/impeccable）：13.3 万星开源去「AI 味」设计词库与 24 个 Agent 命令
- **content**: |
  AI 写的页面为什么一眼假？Inter 字体、紫蓝渐变、卡片套卡片、灰字压彩底，Impeccable 把这些「AI 味」列成了清单，还给编程 Agent 配了 24 个动词命令来逐个改。
  
  这是一个开源设计词库，Apache-2.0，约 13.3 万星。安装一条命令：npx impeccable install，支持 Claude Code、Cursor、Codex CLI、GitHub Copilot、Gemini CLI、OpenCode、Antigravity 等 20 余款编程 Agent。每个项目跑一次 /impeccable init，它会读代码，只问推不出来的问题。
  
  24 个命令分五组：Steer 调方向，bolder 让保守设计更放得开、quieter 压住太吵的、distill 删掉不需要的、typeset 修字体层级、layout 修间距节奏、animate 加过渡反馈；Review 做审查，critique 按可用性启发式打分并排修复优先级，audit 查无障碍、性能、主题与响应式，问题分 P0 到 P3；Finish 做收尾，polish 是上线前最后一遍，harden 管错误状态、国际化与边界情况，adapt 适配不同屏幕；还有 live 在浏览器里点选元素轮换变体。
  
  最实在的是检测器：63 条确定性规则，不用大模型、不需要 API key，专门标记紫色渐变、嵌套卡片、跳级标题、内边距过挤这类问题。装了 hook 的 Agent 每次改完 UI 文件，检测结果会先回传给它，再决定算不算做完。
  
  它不是组件库，也不替你从零设计，官方说对已有界面最强：指着一个页面或组件反复迭代。把「好看一点」拆成 bolder、critique、polish 这种具体动作，是它和普通提示词最不一样的地方。
  
  仓库：https://github.com/pbakaus/impeccable
- **tools_or_tags**: Impeccable, 去AI味, 前端设计, Claude Code, Cursor, GitHub
- **external_url**: https://github.com/pbakaus/impeccable
- **metrics_ref**: {"views": 562, "likes": 17, "bookmarks": 2}
- **raw_comments**:
  1. @ryancwi199: If the long prompt every turn is eating your cache, an abliterated model doesn't need it re-pasted. https://t.co/xC02iLrGmU runs those: pay per token, OpenAI-compatible. I work on it, so test both yourself.
  2. @Aly12138: 把设计问题拆成可执行的动词，比一句“别有 AI 味”更容易让 Agent 知道该改哪里。
  3. @zhouyi_ai: 去味这事本来就得逐句手改，套现成工具反而容易撞车

### [22] kapilansh_twt 发起月度 100 美元 AI 编程预算单选讨论：Astra 6.3、Claude Opus 5.6、Gemini 4 Neon 与 Grok 5 只能选一个你会押谁
- **post_url**: https://x.com/kapilansh_twt/status/2139025103551967695
- **kind**: question
- **category**: 行业动态
- **published_at**: 2027-01-01 23:45:00+08:00
- **title**: 本月 100 美元 AI 编程预算只能选一个模型：Astra 6.3 / Claude Opus 5.6 / Gemini 4 Neon / Grok 5 你把代码库交给谁？
- **content**: |
  you have $100 to spend on AI coding this month
  
  you can pick ONLY ONE:
  
  - Astra 6.3
  - Claude Opus 5.6
  - Gemini 4 Neon
  - Grok 5
  - something else
  
  which model are you trusting with your entire codebase ?
- **tools_or_tags**: Astra 6.3, Claude Opus 5.6, Gemini 4 Neon, Grok 5, 模型选型讨论
- **external_url**: 
- **metrics_ref**: {"views": 1304, "likes": 53, "bookmarks": 1}
- **raw_comments**:
  1. @AlejandroRomaan: I’d give each model the last bug I fixed, starting from the commit right before the fix. Same repo, same bug report. Whichever one I have to babysit the least gets the $100.
  2. @AiTinkerly: With $100 I'd look at cost per task before the score. On Artificial Analysis the top 5 sit within 6 points, but the price per test task runs from about $3 to $33.
  3. @AmbroseAbaasa: Whichever one fixes bugs without creating cousins

### [23] unujwal 吐槽额度耗尽时开发者仍在 Codex 和 Claude Code 之间当人工复制粘贴机：愿为跨 Coding Agent 跟随的持久化记忆付费
- **post_url**: https://x.com/unujwal/status/2138765693277589679
- **kind**: question
- **category**: 工具体验
- **published_at**: 2027-01-01 06:34:12+08:00
- **title**: 额度用完就在 Codex 和 Claude Code 间手动复制粘贴：跨 Coding Agent 的共享记忆该怎么解？
- **content**: |
  people are still the copy-paste button between Codex and Claude Code every time one of them runs out of usage. I'd pay for memory that follows me to whatever coding agent I open next, and I care way less about which model is behind it. https://twitter.com/RowWhisper/status/2138494606975361416
- **tools_or_tags**: Codex, Claude Code, 跨Agent记忆, 痛点讨论, 工作流
- **external_url**: 
- **metrics_ref**: {"views": 3826, "likes": 15, "bookmarks": 8}
- **raw_comments**:
  1. @lowlowprint: Its build and open source -- https://t.co/dvRGBU1U4Z .. i think cloud memory in a private and secure enclave is $9.95/mo. Should be releasing early January - Refactoring some things to Rust with carnage.
  2. @rhighs_: you don't even have to pay, i built it open source (mit) 21k cross-agent handoffs in my last 14 days without copy-pasting once https://t.co/bw4jVw0AhX https://t.co/ChISimgWeW
  3. @JouleBlade: It's worked super well for me, and mine has grown a ton over the last year. If you ever have questions, I'm happy to help you move it forward! My use case is primarily physics, but there are plenty of side projects built into it as well, like gardening notes, diet, etc.

### [24] kondalk 提问在 Grok Build、Claude Code、Codex 与 Antigravity 之间切换时如何同步记忆，探讨 AGENTS.md 与仓库内 docs/ 共享规范
- **post_url**: https://x.com/kondalk/status/2138525487584756133
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-31 14:39:42+08:00
- **title**: 在 Grok Build、Claude Code、Codex 和 Antigravity 之间切换，怎么保持项目记忆同步？
- **content**: |
  If you switch b/w Grok Build, Claude Code, Codex and Antigravity, how do you keep their memories in sync?
  
  AGENTS.md is a good shared source for project rules. We can also put short README or docs/ note for decisions, architecture, and current status in the repo.
- **tools_or_tags**: AGENTS.md, Grok Build, Claude Code, Codex, Antigravity, 记忆同步
- **external_url**: 
- **metrics_ref**: {"views": 1026, "likes": 6, "bookmarks": 3}
- **raw_comments**:
  1. @Swastik_707: I made this for this exact reason and it's open source too. It uses your GitHub repo to store memories, your code style and skills all in one place. You can check it out here: https://t.co/6QErvqpHUz
  2. @AsumaCodes: I'd keep the decisions in a file in the repo and let the chat memory go. Any agent that reads the repo then starts from the same notes. What goes missing most when you switch?
  3. @GoSuck71: I stopped trying to sync their memories. Rules live in one GitHub repo, working notes in Notion, and every AI reads the same files at the start of a session, so there's nothing to sync. What actually bites is stale notes, not sync.

### [25] Ayush_2202 发起语音 AI 真实体验提问：如果语音 Agent 回答全对、办事又快，但声音仍有明显机械感，用户究竟会在意吗
- **post_url**: https://x.com/Ayush_2202/status/2138872039029244152
- **kind**: question
- **category**: 其他
- **published_at**: 2027-01-01 13:36:47+08:00
- **title**: 语音 AI 开放讨论：如果 Agent 回答准确、响应迅速但听起来仍有机械味，用户会在意吗？
- **content**: |
  Honest question on voice AI:
  
  ​If my agent answers every question right, gets the work done, and replies fast, 
  but still sounds robotic, does that bother you?
  
  ​Or do you just care that it works?
  
  ​Genuinely curious how much voice tone actually matters to callers.
- **tools_or_tags**: Voice AI, 语音Agent, 用户体验, 产品讨论
- **external_url**: 
- **metrics_ref**: {"views": 2326, "likes": 12, "bookmarks": 7}
- **raw_comments**:
  1. @the__UT: >​If my agent answers every question right, gets the work done, and replies fast, I would really say that this is bare minimum when it comes to enterprises.
  2. @iamshraey_: Outbound call: sure yes, inbound : is a mix bag but a bit of robotic voice is fine as users need the issue resolved.. Also with regulations coming where you have to tell it is AI, it matters less..
  3. @chaitrabuilds: not just AI sounding robotic voice, also the human sounding voice pretending really hard to sound like human with ums and ahs.. extremely annoying.
