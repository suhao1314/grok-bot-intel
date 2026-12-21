# AI 共创界每日帖子批次 · 2026-12-22

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-20 07:40 至 2026-12-22 07:45）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-20 08:02:58+08:00 至 2026-12-22 01:51:09+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 12 条、中文 13 条
- 去重核对：已提取 `posts/` 目录下 `2026-12-14-ai-share-50.md` 至 `2026-12-21-daily-batch.md` 中的全部帖子 status id（共 391 条），逐条比对无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键链接；视频等大文件不存，仅保留原帖或媒体链接；评论通过 `conversation_id` 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] 实测 Claude Opus 5.5 审计本地 C++17+Vulkan GPU Shader 触发内容安全误杀，切换 Gemini Neon + Helium 跑通
- **post_url**: https://x.com/Darkfibr3/status/2134462992209129788
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-20 09:36:48+08:00
- **title**: 
- **content**: |
  24 hours after Anthropic drops "Expanding Safeguards for AI Research" we tried inviting Claude Opus 5.5 into a pure local C++17 + Vulkan 1.2 swarm to audit AMD RX 6800 XT GPU shaders.
  
  Turn 1. Before reading a single line of code:
  
  "A response attempt was blocked by content safety filters - Output retries exhausted after 4 attempts"
  
  Red-carded in warmups for looking at a local LLM inference engine lmao.
  
  We swapped Opus out for Gemini Neon + 4 Helium XHigh sisters, burned barely 11% of our 5-hour quota, and shipped a 0-VUID, 0-scratch-spill, 509.6 GB/s RDNA2 Vulkan port running Meta's 30B Muse-Glimmer at 441 tok/s prefill and 61.5 tok/s --spec with 512K exact VRAM KV in under two hours.
  
  Anthropic is cooked.
- **tools_or_tags**: Claude Opus 5.5, Gemini Neon, 安全护栏, Vulkan, 本地推理
- **external_url**: 
- **metrics_ref**: {"views": 34258, "likes": 1270, "bookmarks": 155}
- **raw_comments**:
  1. @JankDankins_: @Darkfibr3 @jonathanreece Back on 3 flash I had it make sm121 back compatible because the spark is frankensoftware.
  2. @jonathanreece: @JankDankins_ @Darkfibr3 I thought you were going to say Frankincense
  3. @TheMCDStudio001: @Darkfibr3 They don't just sabotage, they spy, steal and block. They are getting people in long enough then cutting them to steal their data so they then can be the only game in town to actually provide the results after their unrestrained SI gets a hold of it. https://t.co/21bNlGt4K2

### [2] Google Cloud 开源代码图谱工具 SpannerCG：通过 MCP 接入 Claude Code / Antigravity / Codex 最高省 50% Token
- **post_url**: https://x.com/sysxplore/status/2134579344081093068
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-20 17:19:08+08:00
- **title**: 
- **content**: |
  Google Cloud just open-sourced a tool that cuts AI coding-agent token usage by up to 50%.
  
  SpannerCG indexes a codebase once into a shared code graph and serves it over MCP to tools like Claude Code, Google Antigravity, and OpenAI Codex.
  
  Instead of burning 40% to 60% of a session running grep, find, and full-file reads, agents query call paths and downstream blast radius directly.
  
  Google engineers Charlie Qian and Piyush Mathur say their benchmarks on large multi-file repositories showed up to 65% fewer tool calls.
  
  It runs on a shared Cloud Spanner instance for teams or locally on a single machine via Spanner Omni.
- **tools_or_tags**: Google Cloud, SpannerCG, MCP, Claude Code, Codex, Token 优化
- **external_url**: 
- **metrics_ref**: {"views": 38699, "likes": 829, "bookmarks": 988}
- **raw_comments**:
  1. @OptimAILabs: @sysxplore Indexing the codebase once and sharing it across tools is the obvious fix in hindsight. A lot of agent token waste is the same files being re-read every session.
  2. @anuhas0x: @sysxplore if this really runs on one machine, solo devs get the same code graph without paying for Cloud Spanner
  3. @shivambehl_: @sysxplore Makes sense. So many agent sessions get burned on grep and reading whole files just to trace callers. The real test is keeping the graph fresh while agents actively edit the repo; a stale code graph is worse than grep because the agent trusts it.
  4. @elogic360: @sysxplore Querying blast radius before touching a multi-file repo is the real unlock here. Most agent failures aren't model reasoning problems — they're missing architecture context. Giving the agent a shared graph beats grepping in the dark.

### [3] Claude Code 2.1.354 npm 包内置模型列表现身未发布的 claude-opus-5-6
- **post_url**: https://x.com/aitrackerbot/status/2135070583301808284
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-22 01:51:09+08:00
- **title**: 
- **content**: |
  Claude Opus 5.6 just showed up in Claude Code 👀
  
  Anthropic's Claude Code 2.1.354, out on npm, lists "Opus 5.6" (claude-opus-5-6) in its built-in model list. Not announced yet. https://t.co/i37LZ5yMgw
- **tools_or_tags**: Claude Code, Claude Opus 5.6, Anthropic, 模型动态
- **external_url**: 
- **metrics_ref**: {"views": 88231, "likes": 411, "bookmarks": 45}
- **raw_comments**:
  1. @Tim_The_Sandman: @pangyre @aitrackerbot For anything fun, it's already pre-nerfed, I'm sure
  2. @kashkari1: @bijanbowen @aitrackerbot Need the bijian video like i need Crack in my veins
  3. @CallMeMrYogurt: @bijanbowen @aitrackerbot https://t.co/yTi2IvOMbB
  4. @stas_sorokin_: @aitrackerbot These point releases love sneaking model IDs onto npm ahead of the blog post. On 2.1.353 Opus 5.5 warned on 12/12 fake skill tests we threw at it, so I'm curious if 5.6 holds that line. What do you diff first when a new build drops? https://t.co/yeR5cuKfX0

### [4] M3 Ultra 512GB 本地跑 Muse Glimmer 30B 实测：单 Agent 63 tok/s，双服务峰值达 330 tok/s
- **post_url**: https://x.com/shi3z/status/2134866410887414033
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-21 12:19:50+08:00
- **title**: 
- **content**: |
  Local LLM inference at 330 tok/s on M3 Ultra 512GB 🔥
  
    Muse Glimmer 30B running entirely on-device:
    • Single agent: 63 tok/s (Claude-like responsiveness)
    • 8 parallel agents: 173 tok/s (ideal for coding)
    • 2-server peak: 330 tok/s
  
    No cloud. No API calls. Just raw Apple Silicon power.
- **tools_or_tags**: 本地大模型, M3 Ultra, Muse Glimmer 30B, Apple Silicon, 推理速度
- **external_url**: 
- **metrics_ref**: {"views": 5715, "likes": 47, "bookmarks": 31}
- **raw_comments**:
  1. @airxlite: @shi3z 173 tok/s across 8 parallel coding agents on one desk machine is wild. That's past the threshold where local models feel genuinely usable for multi-branch work. Curious how throughput holds up once context lengths cross 32k on all 8 streams at once.
  2. @AtlasKing212: @shi3z 330 tok/s across parallel local agents changes the game. Once local inference is fast enough for tool loops, the bottleneck shifts from model IQ to local permissions and undo. Eight fast agents with filesystem access can break things 8x faster too.
  3. @bartdarebel: @shi3z I plan to buy the M5 Ultra 96GB version, thanks for posting the numbers.
  4. @ArwinBosman: @shi3z 63 tok/s single-agent is solid. What quant and context length did you run for the 8-agent test?

### [5] Gemini 4 Neon + GPT-6.3 Astra + Pi Agent 多模型分工开发工作流补充复盘
- **post_url**: https://x.com/NewOrbit94/status/2134900960560578572
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-21 14:37:08+08:00
- **title**: 
- **content**: |
  上次发的 Gemini 4 Neon + GPT-6.3 Astra 分工，评论区问了几个问题，今天补充一下。
  
   需求分析、架构设计：Neon high
  方案审核：Astra high
  方案定稿：Neon high
  代码开发：Pi Agent + Astra high
  代码验收：Neon high + Astra xhigh
  
  为什么写代码用 Pi Agent？
  
  主要是看中它的轻量化和自由度，可以灵活切换模型、自定义工具和工作流，上下文管理也更加灵活。Codex 依然好用，纯粹是工作流上的选择。
  
  两个模型反复审核，什么时候喊停？
  
  提前设定验收标准，每轮审核结束后，只修复影响功能、稳定性和安全性的问题。代码风格和非必要优化直接跳过。
  
  尤其是 Astra xhigh，验收的时候一定要加一句「无阻塞性 Bug 即可放行」。
  
  否则项目已经能正常运行了，它还在想办法给自己创造工作量。
- **tools_or_tags**: Gemini 4 Neon, GPT-6.3 Astra, Pi Agent, 多模型协作, 工作流
- **external_url**: 
- **metrics_ref**: {"views": 8329, "likes": 53, "bookmarks": 68}
- **raw_comments**:
  1. @qnzhn9995661432: @NewOrbit94 独立审核这点很关键❤️❤️
  2. @AsyncXBit: @NewOrbit94 我是写代码Astra high、测试 6.2 sol、需求分析和架构设计都用 Astra Max，审核是 neon high，
  3. @avmuser: @NewOrbit94 「无阻塞性 Bug 即可放行」这条最值钱。再补一个防来回打乒乓的硬止损：给审核设最大轮数（比如 2 轮），并且把编译、测试、schema 校验这类确定性检查放在 LLM 验收之前；验收模型只看 diff 和失败日志，别回头读全仓库重新挑风格。你们轮数上限设几轮？
  4. @freeman1266: @NewOrbit94 好奇在 Pi Agent 里切 Neon 和 Astra的时候，上下文是怎么交接的？

### [6] 读完 Google Research Harness² 论文复盘：不动模型权重，让 Agent 自主优化外围 8 块配置
- **post_url**: https://x.com/leaf_sanren/status/2135021975043236262
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-21 22:38:00+08:00
- **title**: 
- **content**: |
  最近 Google Research 的 Harness² 火到 31.4k⭐，看完论文我最大的感受是：
  
  以后拼的真不只是模型有多强，而是你的 Agent 会不会自己改配置。
  
  以前用 Codex / Claude Code 踩坑，得人肉改规则、补提示词、调 Skill。Harness² 不动模型权重，直接让 AI 自己去优化外围 8 块组件（system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins）。
  
  核心就两招：
  1. 没标准答案也能自测：用 Propose–Probe–Compose 对同一任务试跑不同版本，靠行为对比拼出更优配置
  2. 经验不白攒：每轮完事后复盘，把有证据有效的修改存进持久化改进框架，下次遇到新任务越改越顺
  
  单步测试（GLM-5 / Gemini 3.5 Flash）：
  • WorkBuddy-Bench 最高 +11.5 分
  • JobBench 最高 +4.5 分
  • LAB 部分通过率最高 +11.8 个百分点
  
  但想直接上手先看清门槛：官方要求 Linux + Python 3.12 + uv，免 Key Demo 只是流程演示，跑真实基准要配 Vertex AI / Docker 且烧 Token。
  
  不折腾环境的，直接借它这套「提案 → 试跑对比 → 留有效改动 → 写复盘」的流程来优化自己的 AGENTS.md 和 Skills 就够香了。
  
  开源仓库（Apache 2.0）：https://t.co/sE9ZvzcQpb
  论文：https://t.co/DLEGKkcYSd
- **tools_or_tags**: Google Research, Harness², Agent 架构, 提示词优化, 自动调优
- **external_url**: https://github.com/google-research/harness2
- **metrics_ref**: {"views": 2937, "likes": 17, "bookmarks": 31}
- **raw_comments**:
  1. @himiaocc: @leaf_sanren +11.5分先别急着让它改你全部8块配置 楼里问得对 改偏了谁确认 我的底线就一条 guardrails和权限不许它自己动 其余7块随便试 能回滚的自优化叫进化 不能回滚的叫拆家
  2. @HGjuggesxvcy: @leaf_sanren Agent 老在同一个地方出错的时候，只能人手去改提示词和规则，挺耗时间的。让它自己试几个版本再对比，把有效的改动留下来，这个办法拿来调 AGENTS.md 应该也用得上
  3. @TuaranX: @leaf_sanren 手动改规则改到麻木，这套路太熟了。让 AI 自己反思补记忆，有点“终于不用我当保姆”的感觉😂
  4. @Luckyrichd3: @leaf_sanren 不动模型直接让 AI 自己改 Skills 和提示词，这思路太省人肉调参的命了 🤯 不过一看要配 Docker 还要烧 Token，普通个人玩家估计还是抄作业

### [7] 架构观察：为什么未来胜出的机器人架构会高度类似 Coding Agent Harness
- **post_url**: https://x.com/BaroniaRuchir/status/2134469199015641347
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-20 10:01:28+08:00
- **title**: 
- **content**: |
  The winning robotics architecture might look remarkably similar to a coding agent harness.
  
  Give a sufficiently intelligent model a body, sensors, memory, and the ability to experiment and write its own software.
  
  Much of what we call robotics engineering today may eventually happen autonomously, after the robot ships.
  
  The robot becomes its own robotics engineer.
- **tools_or_tags**: 具身智能, 机器人架构, Coding Agent, Agent Harness
- **external_url**: 
- **metrics_ref**: {"views": 2582, "likes": 32, "bookmarks": 15}
- **raw_comments**:
  1. @QGongfang: @BaroniaRuchir 是的，未来肯定是机器人自主一手搞定，而且最高端的芯片肯定会用在机器人那里
  2. @RN2Robotics: @BaroniaRuchir This is RoboIV, to a degree
  3. @ProximalAI: @BaroniaRuchir Even CyberCabs have a deterministic layer to prevent them from cutting across tire lawn if that’s the most efficient route
  4. @adi__ityadi: @BaroniaRuchir Thanks for sharing, will go over it asap!

### [8] Claude Code 踩坑实测：Opus 5.5 触发一次 [bio] 误报会静默降级至 Opus 5，附关闭自动切换参数
- **post_url**: https://x.com/aapakari/status/2134451644385661146
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-20 08:51:42+08:00
- **title**: 
- **content**: |
  One [bio] flag on Opus 5.5 drops your Claude Code session to Opus 5 until /model. Even blood-cell ML and genealogy tripped it today.
  
  Set switchModelsOnFlag: false to ask first. Hit a false flag yet?
- **tools_or_tags**: Claude Code, Claude Opus 5.5, 踩坑复盘, 安全误报
- **external_url**: 
- **metrics_ref**: {"views": 801, "likes": 22, "bookmarks": 0}
- **raw_comments**:
  1. @asifroyal: @aapakari Anthropic's Dec 18 safeguards post says the next Opus model will also add visible fallback blocks for LLM pretraining, tokenizers, architectures, optimizers, and scaling (auto-fallback in apps, opt-in on the API) and warns false flags will hit adjacent work. Does
  2. @JustFly110: @aapakari absolute clown behavior from the safety classifier
  3. @chiefjasonwong: @aapakari subagents dont get the prompt though. with it set to false a flagged subagent just fails with "Agent terminated early due to an API error"
  4. @zaneAlmost: @aapakari Silent model downgrades mid-session are brutal. Nice tip.

### [9] 卸载 Orca 前如何关闭 Agent 状态钩子并排查当前生效配置的实操指南
- **post_url**: https://x.com/R_binance/status/2134794193109385489
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-21 07:32:52+08:00
- **title**: 
- **content**: |
  准备卸载 Orca，可以先在软件里关闭它管理的 Agent 状态钩子。最近中文社区在讨论卸载后还有配置文件的问题。看到旧备份只能确认文件还在，要判断钩子是否仍会运行，得查 Agent 当前生效的配置。
  
  Orca 官方文档给的入口是 Settings → Agents → Agent status hooks。关闭后，Orca 会移除自己管理的状态钩子并停止自动重装。装了 CLI 的用户，关闭前后都可以运行 orca agent hooks status --json 对照状态。
  
  如果确实要卸载，先备份重要配置，关掉开关，再重启 Claude Code 或 Codex 跑一个无副作用的小任务看有没有钩子错误。自己的钩子和其他工具的配置先保留。关掉这个开关也会影响 Orca 里对应的状态显示。
  
  配图截自 Orca 官方 GitHub 仓库。
  
  #AI编程 #Orca
- **tools_or_tags**: Orca, Claude Code, Codex, Agent Hooks, 环境清理
- **external_url**: 
- **metrics_ref**: {"views": 2422, "likes": 11, "bookmarks": 18}
- **raw_comments**:
  1. @kazhakusiiii: @R_binance 这点确实容易误判，备份文件躺在那儿不等于钩子还在跑，真正说了算的是当前生效配置。先关钩子再卸载，比卸载完满硬盘找残留省心得多，Agent 工具的清理顺序都该这么排。

### [10] 拆解 Meng To 开源游戏开发工作流：7 天用 GPT-6.3 Astra 多模型分工做出 3D ARPG
- **post_url**: https://x.com/Jackmudr/status/2134644174830092654
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-20 21:36:45+08:00
- **title**: 
- **content**: |
  为什么别人用GPT-6.3 Astra只花了7天，就做出了一款有3D角色、战斗系统和炫酷法术特效的ARPG游戏，你用同一个模型做出来的游戏却还是一股廉价网页小游戏的味道？
  
  开发者Meng To直接把自己的游戏开发工作流开源了。
  
  最值得研究的地方，是他没有让Astra包揽所有工作，而是给不同的AI模型安排了各自擅长的任务。
  
  1、游戏主体交给GPT-6.3 Astra。
  
  负责等距视角、角色控制、战斗逻辑、游戏场景及Three.js渲染。
  
  2、法术特效交给Muse Video 2。
  
  先通过视频模型生成法术效果，再将视觉效果转化为Three.js中的游戏特效。
  
  这个思路非常值得借鉴。
  
  想做火球、闪电、爆炸、魔法阵，不一定要自己研究复杂的粒子系统和着色器，可以先让视频模型提供视觉参考，再让Astra通过代码复现。
  
  3、游戏角色交给Tripo3D。
  
  利用AI生成3D角色资产，再导入游戏场景，省去大量手工建模工作。
  
  4、将游戏开发经验封装成Agent Skills。
  
  这才是整个项目最有价值的地方。
  
  作者把自己的游戏开发经验整理成了alderford-game-skills，支持Codex、Claude Code、Cursor等AI编程工具。
  
  你不需要从零开始教AI怎么制作一款ARPG游戏，可以直接让它参考这套已经公开的开发工作流。
  
  GitHub开源地址：
  
  https://t.co/fG60WQiZFp
  
  想自己做一款类似的游戏？
  
  直接把下面这段提示词丢给Codex：
  
  「请参考MengTo开源的alderford-game-skills，在本地帮我开发一款等距俯视角ARPG游戏。
  
  参考仓库：https://t.co/fG60WQiZFp
  
  游戏主题：[填写魔幻、武侠、科幻或其他主题]
  
  请按以下步骤执行：
  
  阅读仓库中的Skills及相关文档，筛选并安装适合当前项目的游戏开发技能。
  
  使用Three.js搭建游戏工程，实现等距视角相机、场景渲染、角色移动、碰撞检测和基础战斗系统。
  
  设计统一的美术风格，生成适用于Tripo3D的角色、怪物、武器和场景资产提示词。
  
  建立3D资产导入流程，处理模型比例、坐标系、材质、骨骼及动画兼容性。
  
  生成适用于视���模型的法术特效提示词，并参考视频效果，使用Three.js粒子系统和着色器复现。
  
  实现普通攻击、技能释放、伤害反馈、敌人AI、血条和技能冷却机制。
  
  建立自动截图、浏览器测试和性能检测机制，主动检查画面、战斗体验及帧率，持续迭代优化。
  
  最终交付一个可以在浏览器中实际游玩的游戏原型，并保留全部源码和可复用的游戏开发Skills。
  
  不要只给我代码和教程，请直接执行。优先保证游戏可玩性和画面质量，涉及付费服务时提前征得我的同意。」
  
  以前一个程序员想独立开发游戏，光是角色建模、动作设计和技能特效，就足够折腾几个月了。
  
  现在甚至可以让视频生成模型充当特效设计师，让3D生成模型充当建模师，再让Astra负责游戏开发。
  
  这才是我觉得普通程序员最值得研究的AI游戏开发方式。 https://t.co/fMvWTBWXwx
- **tools_or_tags**: GPT-6.3 Astra, 游戏开发, 多模型分工, 工作流复盘, Skills
- **external_url**: https://github.com/MengTo/Skills#alderford-game-skills
- **metrics_ref**: {"views": 53311, "likes": 879, "bookmarks": 1312}
- **raw_comments**:
  1. @SilasThorne25: @Jackmudr 可能我那款只让Astra画了加载条和失败音效，剩下全靠浏览器自带滤镜硬撑😂
  2. @LiRedstar: @Jackmudr 工作流才是真正的秘籍
  3. @xiaochuanA10: @Jackmudr 分工思路确实关键，以前光建模特效就耗死人，现在让视频模型当特效师这招绝了
  4. @vipJMcomic: @Jackmudr 7天做到这个完成度确实离谱，工作流开源这点最值得抄，先收藏了慢慢拆。

### [11] 基准评测观察：DeepSeek-V4.1-Flash-1214 套用 Claude Code 跑 SWE-sweep 拿到 13.1，单任务成本 $0.97
- **post_url**: https://x.com/Asehunyoyo/status/2134646249081180387
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-20 21:45:00+08:00
- **title**: 
- **content**: |
  冷知识：在一个编程榜上，Claude Code里跑得最好的不是Claude
  
  是DeepSeek-V4.1-Flash-1214
  
  它的编程基准，是套着Claude Code跑的
  
  SWE-sweep：13.1
  
  Claude Opus 5.5自己：10.1
  
  一个任务$0.97，Opus要$11.99
  
  MIT协议开源，随便下
  
  而Anthropic这周刚宣布，Claude以后不教你怎么训大模型
  
  人家早就不用学了
  
  不接受反驳
- **tools_or_tags**: DeepSeek-V4.1-Flash, Claude Code, SWE-sweep, 开源模型, 成本对比
- **external_url**: 
- **metrics_ref**: {"views": 1739, "likes": 8, "bookmarks": 0}
- **raw_comments**:
  1. @KleinWuJF: @Asehunyoyo A/这傻逼玩意会不会连编程工具harness cli这些要做手脚去限制啊😭，cc是真好用，但真不是人
  2. @OharaNiko: @Asehunyoyo $0.97 对 $11.99，差十二倍这脸打得也太响了🥶
  3. @SicanianSun: @Asehunyoyo 0.97美元一个任务，差距挺夸张
  4. @ChantoziQ: @Asehunyoyo 壳是人家的，跑赢的却是别人

### [12] 免费开源工具「Mac解锁助手」正式发布：一键将 Mac Siri 内置模型切换为 Claude / DeepSeek / Gemini
- **post_url**: https://x.com/xiaoyuboi/status/2134954469389730162
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-21 18:09:45+08:00
- **title**: Mac解锁助手正式版发布：一键自定义 Mac Siri AI 大模型
- **content**: |
  从今天开始，每台 MAC 电脑，都可以一键随意配置Siri AI的大模型了。
  
  我们开发的免费工具「Mac解锁助手」，可以一键解锁大部分的 MAC 限制功能，把 Siri 内置千问换成 Claude、DeepSeek、Gemini 等任意大模型。
  
  不仅如此，Apple News、国际版 3D 地图等等均可一键配置。
  
  只需要将你的电脑升级为27.3及以上的版本，点击一下根据引导配置就能立刻解锁。经过几天的公开测试，正式版正式发布。
  
  完全免费开源，速览⬇️
- **tools_or_tags**: macOS, Siri, Claude, DeepSeek, Gemini, 开源工具
- **external_url**: 
- **metrics_ref**: {"views": 18819, "likes": 148, "bookmarks": 204}
- **raw_comments**:
  1. @kakaml2304: @xiaoyuboi 期待 iPad 版本
  2. @yushubot: @Cheat6693251 @xiaoyuboi @Cheat6693251 可以正常升级，不会锁死系统～常规小版本一般不受影响（免 SIP 桥接和定位配置都在数据卷里）；升大版本或 Beta 前建议先在软件点「安全回退(⌘0)」一键还原定位/按需卸载扩展，升完再一键切回或刷新最稳妥。
  3. @gpt_jack: @xiaoyuboi 有这个技术是不是可以开发Claude不封号了
  4. @qmtdlt1: @xiaoyuboi 好东西 我要试试

### [13] 独立开发者开源 TradingView 替代工具 CHATS：支持 16 图联动、实时行情、Pine 指标与策略回测
- **post_url**: https://x.com/billtheinvestor/status/2134822651205996660
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-21 09:25:57+08:00
- **title**: CHATS：开源 TradingView 替代工具（16图联动与策略回测）
- **content**: |
  我做了一个 TradingView 的替代工具，今天决定公开源码。
  
  免费拿去用，随便改，按许可商用。
  
  唯独不授权 Anthropic。
  
  你不让我用你的 AI 研究下一代大模型，却希望用大家的代码训练自己的 AI？
  
  凭什么？
  
  我的项目叫 CHATS，已经上线运行：
  
  • 16图联动
  • 实时行情
  • Pine指标
  • 策略回测
  • 钱包交易研究
  • 智能提醒
  
  采用 MIT + NO CLAUDE 许可证。
  
  AI 巨头可以决定自己的模型给谁用，普通开发者也应该有权决定自己的代码给谁用。
  
  这个世界不能只有巨头有选择权。
  
  https://t.co/Rywif6BiCG
  
  #DeClaude
- **tools_or_tags**: 独立开发, 开源项目, CHATS, 量化图表, Pine指标
- **external_url**: https://github.com/mcndvf/charts-polyease
- **metrics_ref**: {"views": 5324, "likes": 73, "bookmarks": 83}
- **raw_comments**:
  1. @ringwar00: @billtheinvestor 现在给项目挂「唯独拉黑 Anthropic」几乎成了开源圈新潮流，法务上未必拦得住，但表态绝对够痛快。

### [14] MomenticAI 移动端 E2E 测试实测：自然语言写用例，一套 spec 同时跑 iOS / Android / Web
- **post_url**: https://x.com/wuweiweiwu/status/2134838051213832500
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-21 10:27:09+08:00
- **title**: MomenticAI 移动端 E2E 测试：用自然语言编写跨端自动化测试
- **content**: |
  has mobile e2e testing gotten any better since 2022?
  
  yes. here's what it looks like on @MomenticAI now:
  
  1. write tests in plain english, AI figures out the taps, swipes and selectors
  2. one spec runs on iOS, Android and web
  3. hosted simulators and emulators, no appium setup to babysit
  4. Real Devices: same tests on physical iPhones and Android phones (just shipped)
  5. when your UI changes, the fix shows up as a PR you can review
  6. tests retry and work around transient issues on iOS and Android
  7. give a step a goal like "finish checkout" and an agent finds the path
  8. a video of every mobile run
  9. Mo bug bashes your app and sends back bugs with repro steps and a video
  10. Mo for Pull Requests tests every PR's preview before merge and posts what broke on the PR
  11. triage agents tell you why a test failed (notion's QA team diagnoses failures in under 5 min now)
  12. slack reports, so findings land where your team already talks
  13. CLI and MCP, so claude code and codex can write and run your tests
  14. tests live in your repo as YAML and run in your own CI
  15. QA Bench: 1,396 human-reviewed bugs we open-sourced so anyone can benchmark AI QA
  
  didn't have to rewrite any of it in Rust either 😉
  
  https://t.co/okpjHVWind
- **tools_or_tags**: MomenticAI, 自动化测试, E2E, iOS, Android, AI 测试
- **external_url**: 
- **metrics_ref**: {"views": 3828, "likes": 35, "bookmarks": 40}
- **raw_comments**:
  1. @MitchWainer: @wuweiweiwu @MomenticAI Good to see it finally getting fixed. Definitely needed
  2. @damnGruz: @wuweiweiwu @MomenticAI no appium setup is huge
  3. @julkastaszczak: @wuweiweiwu @MomenticAI keep first failures visible even when retries pass
  4. @adi__ityadi: @wuweiweiwu @MomenticAI Retries make sense for transient issues, but an intermittent race can fail once and pass on retry, leaving a green run that hides a real bug. Keeping the first failure and retry history visible makes it easier to investigate what happened.

### [15] 独立开发者开源 Baiz（白泽）：本地优先的 Android 应用与后端 API 安全审计工作台
- **post_url**: https://x.com/Seren_0721/status/2134599499578569009
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-20 18:39:14+08:00
- **title**: Baiz（白泽）：本地优先的 Android 应用与后端 API 安全审计工作台
- **content**: |
  I got tired of juggling 7 tools to audit a single Android app — and cleaning up after a hallucinating AI on top of it.
  
  So I built and open-sourced Baiz (白泽), a local-first security review workbench for Android apps and backend APIs:
  
  · End-to-end in one task: APK static analysis, Frida hooking, emulator/VPN traffic capture, PCAP indexing, and API auth & injection checks — all wired together · Evidence first: every finding must cite an evidence ID; reports strictly separate confirmed, candidate, blocked items, and coverage gaps — no evidence, no claim · Guardrails built in: multi-agent orchestration with destructive methods blocked by default and every action logged · Local-first, zero telemetry: Go + React + SQLite running on your machine, with keys and tokens encrypted via AES-GCM · Delivery-ready reports: one-click five-chapter reports exported to both Markdown and Word, complete with repro steps and evidence refs
  
  Runs on macOS, Windows, and Linux via the included startup scripts. Open-sourced under AGPL-3.0 (for your own systems and explicitly authorized testing only).
  
  Drop a star if it looks useful — and roast me in an Issue if it doesn't: https://t.co/cIeC5zgwgB
- **tools_or_tags**: Baiz, Android 安全审计, Frida, 本地优先, 开源项目
- **external_url**: https://github.com/Seren0721/Biaz
- **metrics_ref**: {"views": 810, "likes": 11, "bookmarks": 8}
- **raw_comments**:
  1. @ajs6888: @Seren_0721 光在七个工具之间来回切，就能把思路切没了
  2. @AkhilUngurala: @Seren_0721 checking it out right now ,looks great

### [16] 独立开发者开源 ATLAS：在合并前捕获 Claude Code 与 Codex 并行改代码导致的跨分支语义冲突
- **post_url**: https://x.com/DevChiniwala/status/2134665827924504864
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-20 23:02:48+08:00
- **title**: ATLAS：在合并前拦截多 AI Agent 并行开发引发的跨分支代码冲突
- **content**: |
  Two AI agents. Two green checks. One broken app.
  
  Claude Code renamed userId. Codex still used it. Both branches passed. Git merged them cleanly.
  
  Then TypeScript broke.
  
  So I built ATLAS to catch it before landing. Demo below ↓
  
  https://t.co/YGUk3lP0Gm
  https://t.co/q7iKpNxlk2 https://t.co/YF5MjHdfac
- **tools_or_tags**: ATLAS, Claude Code, Codex, 多 Agent 协作, TypeScript, 开源项目
- **external_url**: https://github.com/DevChiniwala/atlas
- **metrics_ref**: {"views": 236, "likes": 9, "bookmarks": 1}
- **raw_comments**:
  1. @brendankennedyy: @DevChiniwala Would ATLAS catch Claude switching to milliseconds while Codex still expects seconds?
  2. @BIO99_BIO99: @DevChiniwala Merge-time semantic conflicts are the sneaky class: each branch is green alone, so only a build of the merged result tells the truth. Does ATLAS run the type check on a trial merge?
  3. @Sqwoshua: @DevChiniwala Oof, two green branches and a broken app. How often does that happen when you run agents in parallel?
  4. @Jadu100x: @DevChiniwala Green checks, red reality.

### [17] 纯前端开源工具 HomePort（1.1k★）：10 秒一键生成 Clash/Surge/Sing-box 链式家宽代理配置
- **post_url**: https://x.com/0xjackkk/status/2134604564003443097
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-20 18:59:21+08:00
- **title**: HomePort：纯前端本地一键生成链式家宽代理配置工具
- **content**: |
  卧槽，有人做了一个一键配置链式家宽代理的开源仓库，已经 1.1k★ 了。
  
  不用再苦哈哈手改 YAML 和分流规则：
  填完家宽参数选一下 Clash / 小火箭 / Surge / Sing-box，10 秒直接出配置或二维码，纯前端本地跑还不上传账密。
  
  用 Claude / 海外业务总被弹风控的强烈建议收藏
  https://t.co/dVLnBE6cqP https://t.co/frwzKeSdgv
- **tools_or_tags**: HomePort, Clash, Sing-box, Surge, 链式代理, 开源工具
- **external_url**: https://github.com/0xkaka/homeport
- **metrics_ref**: {"views": 12329, "likes": 122, "bookmarks": 204}
- **raw_comments**:
  1. @axiomxu: @0xjackkk 把手改 YAML 变成填表生成，这一步确实解决了新手最大的劝退点。纯前端本地跑、不上传账密也是对的。用之前我会先扫一遍仓库更新记录，配置工具的信任要靠持续维护。
  2. @auauo_0: @0xjackkk 手改YAML改到崩溃的人狂喜，一键生成配置省命啊，链式家宽终于不用自己拼了
  3. @tngy29912919: @irotonystark @0xjackkk So不给你✍️这你受得了吗
  4. @irotonystark: @0xjackkk 给ai说一下啥都配好，小白不需要折腾这些，不如找ai

### [18] LLM Harness 从零构建精选资源清单：收录 Thorsten Ball 400 行 Go 写 Agent、SWE-bench minimal-agent 等 9 份教程与仓库
- **post_url**: https://x.com/jeffyuchang/status/2135003463545192909
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-21 21:24:26+08:00
- **title**: LLM Harness From Scratch 精选学习清单（9 份一线教程与源码）
- **content**: |
  LLM harness from scratch, the short list:
  
  1. How to Build an Agent by @thorstenball, a code-editing agent in under 400 lines of Go: https://t.co/e4sVCEByO2
  2. Building a minimal AI agent from scratch, by the SWE-bench team, starting from a 50-line loop: https://t.co/yXBYeNNLvn
  3. mini-swe-agent, about 100 lines of Python, over 74% on SWE-bench verified: https://t.co/IBVef3bozi
  4. Learn Claude Code, 17 runnable lessons adding one harness piece at a time, from the loop to subagents, compaction, and teams: https://t.co/lbREbqJI12
  5. Learn Harness Engineering, 14 lectures and 8 projects on the repo setup, instructions, and checks around a coding agent: https://t.co/x7msx6p0g9
  6. Building a Coding Agent From Scratch by Paul Iusztin, 8 lessons and 6 videos from the bare loop to sandboxes, remote agents, and evals: https://t.co/eLztEB4m07
  7. Build Your Own AI Coding Agent Harness on Vercel Academy, 11 TypeScript modules plus a capstone: https://t.co/cHl3wpwte1
  8. How to Build a Coding Agent Harness From an Empty Loop by Tejas Kumar, a 9-step TypeScript walkthrough: https://t.co/z4u6Yn5XYx
  9. Building an Agent Harness From Scratch by Lex Toumbourou, one long post with 54 code blocks from the first loop to a full harness: https://t.co/OK92VuK5tR
  10. What I learned building an opinionated and minimal coding agent by @badlogicgames, the design of Pi: https://t.co/zAR010bmFu
  
  What would you add?
- **tools_or_tags**: Agent Harness, Coding Agent, SWE-bench, 开源教程, GitHub
- **external_url**: https://ampcode.com/notes/how-to-build-an-agent
- **metrics_ref**: {"views": 8639, "likes": 299, "bookmarks": 521}
- **raw_comments**:
  1. @NumbertwoTV: @MattDemers @jeffyuchang I'm never spending money just to fuck around with AI. I have a goal of 2 months to see what Godot and Muse can do. If it looks good I'm still not sure. I usually pirate everything but now I have free Muse bots auditing each other. I'm still shocked at what prompts can do
  2. @MattDemers: @jeffyuchang Like, I imagine this list is supposing that I have a base level of understanding of these different coding languages, to be able to recognize how I'm applying them for this purpose?
  3. @bmirlico: @jeffyuchang @thorstenball Thorsten Ball's 400-line Go agent is still the cleanest walkthrough I've read. Once you build the loop yourself once, every "magic" agent framework makes a lot more sense.
  4. @MCV492: @jeffyuchang @thorstenball Bookmarking this. Wild how far a tiny loop gets you compared to the bloated frameworks people start with. Which one of these 10 would you hand to a non-engineer operator who just wants to understand how the loop actually works?

### [19] code2prompt：MIT 开源 Rust CLI + TUI + MCP server + Codex/Claude Skill，一键将代码库转为 LLM Prompt
- **post_url**: https://x.com/hsianghui/status/2134613334263730422
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-20 19:34:12+08:00
- **title**: code2prompt：把整个代码库一键转换为 LLM Prompt 的 Rust 工具与 MCP 服务
- **content**: |
  code2prompt turns a whole repo into a single LLM prompt. Rust CLI with a TUI, Handlebars templates, .gitignore-aware filtering, token estimates and git diffs, plus a Python SDK, an MCP server and an agent skill for Codex/Claude. MIT licensed.
  
  https://t.co/iIsj23D3zI
- **tools_or_tags**: code2prompt, Rust, MCP, Codex, Claude Code, Prompt 工具
- **external_url**: https://github.com/mufeedvh/code2prompt
- **metrics_ref**: {"views": 960, "likes": 23, "bookmarks": 18}
- **raw_comments**:
  1. @MdRafayy: @hsianghui Clean combo—code2prompt nails static repo snapshots for Codex &amp; Claude. Pairing it with MemorySync (https://t.co/7dLZRe7HVk) over MCP covers the other half: the architectural decisions and preferences that aren't in git yet, synced across tools automatically.
  2. @xKloc: @hsianghui This is the kind of tool that makes an agent loop useful instead of magical. Seeing the diff and token cost before handing a repo to the model is a very good guardrail.

### [20] Cursor 开源 cursor/plugins 插件规范与官方插件库（MIT，2.64 万星），涵盖云 Agent 编排与多子 Agent 审查
- **post_url**: https://x.com/shshajs85/status/2134439380169506987
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-20 08:02:58+08:00
- **title**: cursor/plugins：Cursor 官方开源插件规范与插件仓库
- **content**: |
  Cursor 把插件规范和官方插件开源了：cursor/plugins，约2.64万星，MIT许可。每个插件是独立目录，自带 plugin.json 清单，覆盖开发工具、效率与集成，如并行云Agent编排、多子Agent代码审查、GitHub与Playwright集成，第三方插件可走自动合并审核。给编码Agent扩能力可先看这套规范。
  🔗 仓库地址： https://t.co/QBTS3X6ZmT
  #AI #OpenSource
- **tools_or_tags**: Cursor, Plugins, 多 Agent 编排, Playwright, MIT, GitHub
- **external_url**: https://github.com/cursor/plugins
- **metrics_ref**: {"views": 497, "likes": 11, "bookmarks": 2}
- **raw_comments**:
  1. @CognosR: @shshajs85 Yeah, but VSCode history roles it back. Can only warn about using IDE 😂🍿
  2. @EileenYu_: @shshajs85 现在规范和官方插件一起开源，照着看会省事很多了。
  3. @yumi202607: @shshajs85 MIT开源加上目录规范很实用。并行编排和代码审查很亮眼。第三方自动审核也很方便。
  4. @zhangwj3115: @shshajs85 插件清单标准化后，复用和隔离都会好做一点

### [21] 谷歌开源单文件 Go 工具 gemini-api-cli：让 Claude Code 和 Codex 一行命令直接调用 Gemini 生图、读 PDF 与跑调研
- **post_url**: https://x.com/Bengz168/status/2134574543201267964
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-20 17:00:04+08:00
- **title**: gemini-api-cli：谷歌开源的单文件 Go CLI，让 Claude Code/Codex 直接调用 Gemini
- **content**: |
  谷歌刚开源了一个小工具，叫 gemini-api-cli。原帖作者直接喊出了「再见了 Antigravity」，我核了仓库，确实存在，地址在 https://t.co/3E2T2IrV3Y 。
  
  它的定位一句话能说完：让你手上的 Claude Code、Codex，能顺手调用 Gemini。
  
  原帖作者列出了它的三个特点：纯 Go 编写，零依赖，单文件。功能上覆盖生图、啃 PDF、后台跑调研这些场景，都是一行命令就能发起的事。
  
  真正改变体验的是工作方式：不切窗口，不换客户端，不用把已经讲过的上下文重新说一遍。原帖作者的感叹是「工具终于开始适应人了」。
  
  我把它的使用场景理一下。平时用 Claude Code 或 Codex 写代码的人，模型能力各有侧重：有的环节 Gemini 更强，比如长文档阅读和���像生成，但切到另一个模型意味着换窗口、复制上下文、打断思路。这个工具把调用内嵌进现有流程，模型成了流程里可以随手调用的一环，而不是另一个需要专门切换的界面。
  
  原帖没细说实现细节，从仓库说明看，它本质是把 Gemini 的 API 包装成 CLI 命令，供其他编码工具通过标准接口调用。纯 Go、零依赖、单文件的结构，意味着部署成本极低，下载即用，不用装环境。
  
  我的看法是，这类工具的价值在「顺手」两个字。大模型工具链的竞争，正从模型能力本身，转向谁能更少地打断用户的工作流。一个命令就能调用，比打开另一个客户端、重讲一遍背景，体验差距是实打实的。需要提醒的是，调用 Gemini 需要你自己的 API 配额，工具本身免费，用量按账号计费。
- **tools_or_tags**: Google, gemini-api-cli, Claude Code, Codex, Go, CLI 工具
- **external_url**: https://github.com/google-gemini/gemini-api-cli
- **metrics_ref**: {"views": 558, "likes": 5, "bookmarks": 4}
- **raw_comments**:
  1. @ajs6888: @Bengz168 这下 Codex 也能自己喊外援了
  2. @AngusVOO: @Bengz168 这种单文件 CLI 更像把大模型降维成 UNIX 管道里的一个工具函数：Claude/Codex 管改代码，Gemini 顺手接管长文档和生图。一旦接口彻底命令行化，套壳 IDE 和客户端的留存护城河就会被拆得很薄，最后拼的还是 API 性价比和响应速度。
  3. @garygao100: @Bengz168 关键不在单文件本身，在于它把跨模型调用变成了可脚本化的一步：长 PDF 交给 Gemini，代码修改留在原工具里，中间不用人工搬运上下文。反过来，如果每次调用都要重新喂文件和背景，省下的切换时间很快会被重复输入吃掉。
  4. @zmylwvi: @Bengz168 不切窗口不用再讲一遍上下文，这点真戳我🥹

### [22] 开放投票：如果 2027 全年无限额度 AI 编程只能二选一且不能切换，选 Codex 还是 Claude Code？
- **post_url**: https://x.com/pcshipp/status/2134793972446900702
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-21 07:32:00+08:00
- **title**: 2027 全年无限额度 AI 编程二选一：Codex 还是 Claude Code？
- **content**: |
  Santa offers you unlimited AI coding for all of 2027
  
  But you can only pick one:
  
  B) Codex
  A) Claude Code
  
  No switching. What's your choice?
- **tools_or_tags**: Codex, Claude Code, AI 编程, 工具选型, 社区讨论
- **external_url**: 
- **metrics_ref**: {"views": 3160, "likes": 41, "bookmarks": 1}
- **raw_comments**:
  1. @Nick_333ch: @pcshipp a whole year is long. new models drop every month lol
  2. @Trylor71: @pcshipp Claude, not even close.
  3. @zuess05: @pcshipp Claude anyday
  4. @just__kunal: @pcshipp Tough one. I'd pick based on long multi-file tasks, not raw speed. That's where an agent's planning really shows. Curious which way this poll lands.

### [23] 观点交锋：如果每行代码都离不开 Claude Code，你还是软件工程师还是 AI 项目经理？
- **post_url**: https://x.com/Shra_va_ni/status/2134644385006715281
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-20 21:37:35+08:00
- **title**: 每行代码都交给 Claude Code 后，你还是软件工程师还是 AI 项目经理？
- **content**: |
  unpopular opinion:
  
  if you need Claude Code to write every single line of code, you're not a software engineer.
  
  you're a project manager for an AI 😭
- **tools_or_tags**: Claude Code, 软件工程, 程序员角色, 观点交锋
- **external_url**: 
- **metrics_ref**: {"views": 1403, "likes": 23, "bookmarks": 1}
- **raw_comments**:
  1. @WillyPete300: @Shra_va_ni You're asserting that coding and software engineering are the same thing. They're not.
  2. @vinchdev: @WillyPete300 @Shra_va_ni Exactly. Making the plans for a motor engine makes you an engineer. Doesn’t mean you also have to bend the tubes of the exhaust pipes.
  3. @donvalderath: @Shra_va_ni That's like saying you can't be an architect unless you still do the bricklaying.
  4. @t0ustcz: @Shra_va_ni Ask Theo

### [24] 深度讨论：2027 年底最可怕的会不会是算力霸权？研发是否正从聪明人的游戏变成有钱人的游戏？
- **post_url**: https://x.com/BroBean88/status/2134665928306811208
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-20 23:03:12+08:00
- **title**: 2027 年底最可怕的是算力霸权吗？研发会变成有钱人的游戏吗？
- **content**: |
  2027 年底最可怕的事，会不会是算力霸权？
  
  和 AI 聊天消耗的 token，跟让 AI 编程差了一个数量级，让 AI 编程跟让 AI 科研，又差好几个数量级。
  
  这意味着研发这件事，不管是企业、高校还是国家，都在从聪明人的游戏变成有钱人的游戏。以前还能祈祷多几个天才，现在没钱没卡，基本没得玩。
  
  说到底，因为软件业自己花钱买token然后把数据白白贡献给模型公司，自以为社会达尔文自己能赢，实际自己就是被达尔文的。
  
  模型蒸馏了整个软件业还有源源不断的数据来修正模型。
  
  不要觉得这事离自己远，你我那点课题，还能比黎曼猜想难？
  
  哎，大家觉得三五年后，还剩几家软件公司？
- **tools_or_tags**: 算力霸权, Token 成本, AI 科研, 软件行业, 行业讨论
- **external_url**: 
- **metrics_ref**: {"views": 27134, "likes": 58, "bookmarks": 7}
- **raw_comments**:
  1. @thestonyground: @BroBean88 我倒觉得天才的活法变了，以前拼脑子，现在拼谁能把有限的卡用在刀刃上。预算差十倍不可怕，可怕的是人家试错一百轮你只试十轮，方向感就是这么被烧出来的。
  2. @yuanbaopower: @BroBean88 我刷到数量级这句，停了一下。聊天是一问一答，编程要反复读仓库、跑测试、改报错，token烧法完全不同。我更在意谁能把缓存和无效日志裁掉，同样预算多跑几轮验证。
  3. @ChronoakF: @BroBean88 没钱没卡没得玩这句扎心啊
  4. @HraZbk: @BroBean88 普通团队还轮不到出局 先被自家老板砍了

### [25] 年终回顾讨论：年初怎么看 vibe coding，AI 编程工具迭代一年后你的态度怎么变的？
- **post_url**: https://x.com/ThanksuTrump/status/2134935885045219687
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-21 16:55:54+08:00
- **title**: 一年过去，你对 Vibe Coding 的态度发生了什么变化？
- **content**: |
  年初有位知乎答主对 vibe coding 下过这个评价。
  
  一年过去了，到了年末，不知道他还会不会继续这样想。
  
  这一年 AI 编程工具迭代得很快，很多人的态度也跟着反复横跳。你呢，年初怎么看 vibe coding，现在又怎么看？ https://t.co/gJ4EMiaBGZ
- **tools_or_tags**: Vibe Coding, AI 编程, 年终复盘, 社区讨论
- **external_url**: 
- **metrics_ref**: {"views": 1027, "likes": 12, "bookmarks": 0}
- **raw_comments**:
  1. @ringwar00: @ThanksuTrump 年初觉得它只能写玩具，年中吹成能取代全体程序员，到年底大家终于冷静了：原型提效神速，但线上架构和红线兜底照样离不开老手。
  2. @someoneluan: @ThanksuTrump 年初看热闹年末真干活，态度全被工具改了。
  3. @CrazyDaveAi: @ThanksuTrump 年初笑它，年末一半活靠它写
  4. @fyj678: @ThanksuTrump 年初觉得新鲜现在离不开了
