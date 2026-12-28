# AI 共创界每日帖子批次 · 2026-12-29

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-27 07:30 至 2026-12-29 07:33）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-27 10:03:08+08:00 至 2026-12-29 06:56:13+08:00 之间
- 条数：22（update 10、work 5、resource 4、question 3）
- 去重核对：已对比仓库 posts/ 目录下近期批次（2026-12-25 至 2026-12-28 共 102 条 status id），逐条去重无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键外链；视频等大文件不存，仅保留原帖或外链；评论通过 conversation_id 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] 宝玉拆解影视飓风用 MCP 自动化操作 AE/Blender：复用旧技能效率高，但仍属路径依赖
- **post_url**: https://x.com/dotey/status/2137618016510570693
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-29 02:33:44+08:00
- **title**: 用 MCP 操控 AE/Blender 仍是旧时代路径依赖，Agent 原生工作流长什么样？
- **content**: |
  影视飓风 Tim 说公司用 MCP 来自动化操作 AE 和 Blender 制作动效，这肯定比人操作 AE 更高效，但也属于旧时代的路径依赖，加速的主要是人操作软件的那部分。Tim 自己的说法也是“用智能体来加速复杂的参数调整”。
  
  好处是可以复用现有的特效和技能，但缺点是路径太绕，Agent 的效率要打折扣。
  
  AE 和 Blender 这样的软件（特指 GUI 界面部分），都是设计给人用的，因为人更熟悉和习惯图形化界面，通过鼠标点击键盘输入。
  
  但对于 Agent 来说不是这样，它操作图形化界面相对是低效的，因为需要通过多模态画面了解当前界面，精准找到要操作的位置，再去操作。即使现在 Computer Use 已经取得了相当大的进步，但依然是低效的。
  
  MCP 比 Computer Use 要好一些，它不需要看着屏幕找按钮，通常是把指令发到软件里面去执行。软件开着也有它的作用，人可以随时预览效果，看到不对的地方马上反馈，还可以自己动手微调。
  
  但这些作用都是对人来说的。对 Agent 来说，界面它用不上，做出来的东西又存在软件的工程里，想知道现在改成什么样了，得再发一条指令去问。而人需要的预览、反馈和微调，也不一定非要在 AE 或者 Blender 里面才能做。
  
  那么 Agent 最习惯的是什么方式呢？命令行和代码，因为模型最熟悉的成本最低的方式还是文本交互。
  
  命令行的输入和输出都只要文本就够了，不过很多时候光靠命令行还无法满足复杂的场景，这时候就需要借助代码，把工作流用代码编排起来，让它可以完成相对复杂的任务。
  
  以 Blender 为例，它本身就带了一套 Python 接口，按官方文档的说法，能用按钮改的设置，都可以用 Python 来改。GitHub 上有个第三方的 Blender MCP，里面有个工具叫 execute_blender_code，做的事情就是把 Agent 写好的 Python 代码，发到正开着的 Blender 里去执行。
  
  也就是说，绕了一圈，最后跑的还是代码。
  
  那为什么不直接写代码呢？
  
  不得不说 3Blue1Brown 是很超前的，他那些数学动画，用的就是作者自己写的 Python 动画引擎 Manim。只是以前要自己写代码，对大部分人来说门槛太高了，还不如在 AE 里拖关键帧来得快。现在写代码的换成了 Agent，这个门槛就低了很多。
  
  现在剪辑用代码来做也挺成熟的，实话讲在 Opus 5.5 之前我都没想到还可以这么做，但现在你让 Agent 剪辑个视频，都不需要专门的 Skill，直接告诉它你想怎么剪，它就能做的不错。
  
  所以我觉得未来的视频编辑会是这样的：人说清楚想要什么，Agent 去写代码、渲染，自己先抽几帧检查一遍，人只要看编辑好的结果，哪里不满意就说哪里，Agent 改完再出一版。
- **tools_or_tags**: MCP, AE, Blender, Agent 工作流, 视频剪辑
- **external_url**: 
- **metrics_ref**: {"views":17373,"likes":160,"bookmarks":157}
- **raw_comments**:
  1. @ruqi_zheng：这个观点再深入想一下，就会发现，不光是ui。硬件和软件的设计都是为了方便人类操作控制的。包括外设，例鼠标和键盘。这一切都会慢慢改变。人们也会习惯新的方式，通过agent沟通控制一切。就像现在没人会用3.5寸软盘一样
  2. @ThanksuTrump：剪的难点不在剪，在改。代码剪现在缺的是版本 diff，播放器加标记看不出一版动过哪几刀，把 EDL/OTIO 落成能对比的文本才是关键。
  3. @suwakopro：相信明年这个时候，成本已经下来了，想想去年这个时候claude code刚出来没多久，也很贵，也没那么多人用，现在已经很普及了。就和现在的skydive一样。

### [2] 向阳乔木实测离线语音合成模型 NeuTTS：生成速度约为 M5 的 10 倍，音质不错且开源
- **post_url**: https://x.com/vista8/status/2137571187857469549
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-28 23:27:39+08:00
- **title**: 离线语音合成模型 NeuTTS 实测：纯本地高速生成
- **content**: |
  实测了一下，太牛逼了，这个离线语音合成模型 NeuTTS。
  
  NeuTTS 的生成速度约为 M5 的 10 倍！
  
  合成的音质也不差，果然 X 上多交流是王道。
  
  开源地址如下，不过HF登录同意授权才能用权重。
  
  https://huggingface.co/neuphonic/neutts-mini-1 https://twitter.com/wilkinsonylx6/status/2137566002888208402
- **tools_or_tags**: NeuTTS, TTS, 离线语音合成, HuggingFace, 本地模型
- **external_url**: https://huggingface.co/neuphonic/neutts-mini-1
- **metrics_ref**: {"views":16015,"likes":285,"bookmarks":440}
- **raw_comments**:
  1. @WosenTools：补几条模型卡上的信息：下载约 80MB，纯 CPU 就能跑，不需要 GPU 和 PyTorch，Apple 设备还能走 Neural Engine；支持中文在内 9 种语言，带逐词时间戳，做字幕高亮可以直接用。要接进产品的话注意，主模型是 NeuTTS Open License 1.1，不是 Apache，商用前先看条款。另外官方说唯一官网是 https://t.co/Q2FEFVcYTc，https://t.co/oUoRBudoP7 这类不是他们的，下载认准 HF 上的 neuphonic。
  2. @Runfor0x：替想用的查了下：要中文得选 NeuTTS Mini 1，支持 9 种语言，自带三个中文声音。老的 Air 版只有英文。 商用看年收入，100 万美元以下可以直接用，到了这个数要找他们买授权。
  3. @MAgrsUi5yA87837：乔木老师，这个 10 倍是在什么设备、多少字文本上测的？如果方便补一下实时率（生成耗时/音频时长）和首字延迟，别人就能按同一条件复现了。长文本连续合成时速度还稳不稳？

### [3] 向阳乔木避坑提醒：Tailscale 自带 DNS 可能影响其他 AI 工具联网，建议只管内网解析
- **post_url**: https://x.com/vista8/status/2137534224928538933
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-28 21:00:47+08:00
- **title**: Tailscale DNS 冲突排查：避免影响 AI 工具网络访问
- **content**: |
  Tailscale 自带的 DNS 有可能会影响你的其他 AI 工具的网络访问。
  
  让它只负责内网设备的 DNS 解析，其他交给专业魔法工具。
- **tools_or_tags**: Tailscale, DNS, 网络配置, AI 工具, 避坑
- **external_url**: 
- **metrics_ref**: {"views":8529,"likes":47,"bookmarks":69}
- **raw_comments**:
  1. @Palm2World：阿里云轻量级服务器就会遇到，taiscale的节点内网网段和服务器的云内网服务重叠 全部走tailscale的dns 服务器访问云内网服务就异常
  2. @shengyusi_SYS：可以试试我的全平台P2P内网穿透/端口转发工具https://t.co/0wCrBFsDtq ，用localhost访问远程服务，桌面端+移动端+cli，不占用VPN（可以同时使用），不用公网IP，不用买域名，不用搭服务器，不用注册，也不用把服务暴露到公网
  3. @Crazybiaobiao：老哥，看你的情况你应该是安装了tailscale客户端+ficlash是么？ 现在ficlash自带tailscale，你用自带的就行呀。

### [4] 实测 Flova Koda 直连本机 Blender 写代码渲染，不会 AE 也能跑出纪录片风 3D 动效
- **post_url**: https://x.com/lxfater/status/2137484262441930942
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-28 17:42:15+08:00
- **title**: Flova Koda + 本机 Blender 写代码渲染 3D 动效实测
- **content**: |
  我一直想自己做一条纪录片风格的竖屏视频，但一直不擅长 AE，人家那种 3D 动效实在做不出来
  
  前几天试了下 Flova Koda，本来没抱太大希望，结果它直接连上我本机 Blender 写代码渲染，以前得靠 AE 搓半天的 3D 动效居然真跑出来了
  
  当然，1 比 1 复刻就不算原创，所以我干脆拿乔布斯被赶出苹果的故事，自己从头做了一条原创 3D 纪录片
  
  我直接再软件里面把一个片子的音乐，画面设计全做了：
  
  音乐我是用，软件里面的ElevenLabs 配旁白、配三种 BGM，
  画面就用参考片让它逐帧拆灯光运镜和卡点，确认方案后调本机 Blender渲染
  
  当然也不是一次性就成片，我看到哪帧别扭，直接使用他的帧修改功能，直接框出来说人话改，改完直接前后对比，我就靠这个不断打磨运镜做出满意的效果的
  
  可能是它里面内置了满血版 Opus 5.6，出来成片效果很不错了
  
  我把成品和完整制作教程都在下面视频里，需要的可以看看👇
- **tools_or_tags**: Flova Koda, Blender, 3D 动效, 视频制作, Agent
- **external_url**: 
- **metrics_ref**: {"views":7267,"likes":34,"bookmarks":27}
- **raw_comments**:
  1. @MinLiBuilds：竟然还有这种玩法。 用 koda 接 Blender。
  2. @wocaishi333：Blender 和 Flova Koda 的组合有点东西
  3. @s78098ffff：最关键的是它直接连本机 Blender 写代码渲染——3D 动效变成能改参数重跑的脚本，不用在 AE 时间线上手搓关键帧。好奇渲染是在你本机 GPU 跑完，还是它生成的 Blender Python 脚本你也能拿出来自己调？

### [5] 上海交大从 Anthropic 开源的黎曼猜想 Lean 证明提取 4139 个定理，构造出 8058 条带思考过程的 SFT 数据
- **post_url**: https://x.com/Gorden_Sun/status/2137500103833235600
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-28 18:45:12+08:00
- **title**: Anthropic 黎曼猜想 Lean 证明催生 8058 条高质量形式化推理数据集
- **content**: |
  Anthropic，听我说，谢谢你
  
  Anthropic开源的黎曼猜想的Lean证明源码，是高质量的数据宝藏。上海交大的团队从这个代码库里提取了4139个定理，然后将这些定理改成了4782道证明题，再让DeepSeek V4.1 Flash等模型解题，最终整理出8058条带着思考过程和标准答案的示范数据。
  
  使用这些数据训练Qwen3.8-27B，能力提升显著，在 miniF2F测试集上答四次的成功率从39.34%涨到了70.49%，在ProofNet大学教材题上的成功率也从8.60%涨到了22.04%。
  
  论文：https://arxiv.org/abs/2612.32252
  数据集：https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT
- **tools_or_tags**: Anthropic, Lean, DeepSeek V4.1 Flash, 形式化证明, 数据集
- **external_url**: https://arxiv.org/abs/2612.32252
- **metrics_ref**: {"views":11538,"likes":80,"bookmarks":58}
- **raw_comments**:
  1. @qiao381268：谢啥啊，那Anthropic内部岂不是有着大量的高质量数据，他们想训练个小一点的模型出来会很容易啊
  2. @leow8oq：形式化证明语料最稀缺的价值，在于 Lean 编译器能低成本判断每一步推理是否成立。 只要验证环节实现确定性自动化，高质量推理数据就能摆脱人工标注瓶颈，靠算力持续扩增。
  3. @wjj1987：本来就是，但是训练出牛逼的小模型会让贵的大模型卖不出去，Anthropic 显然没有那么心善

### [6] 一线开发者总结 AI Agent 渐进式学习路线：别一上来啃 LangChain，按六阶段打牢基础
- **post_url**: https://x.com/nwnuyhs/status/2137058498227622245
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-27 13:30:25+08:00
- **title**: AI Agent 开发由浅入深知识体系（六个阶段）
- **content**: |
  假如你现在开始学习AI Agent开发，不要急着研究LangChain，也不要一上来就搭建多智能体系统。
  
  建议按照以下知识体系，由浅入深地学习：
  
  第一阶段：大模型基础
  Token、Embedding、Transformer、上下文窗口、结构化输出、模型推理、Prompt Engineering。
  
  第二阶段：智能体核心原理
  Agent Loop、任务规划、工具调用、环境反馈、ReAct、状态管理、错误重试。
  
  第三阶段：工具调用与协议
  Function Calling、Tool Use、MCP、A2A、Agent Skills、API集成。
  
  第四阶段：记忆与知识系统
  短期记忆、长期记忆、向量数据库、RAG、混合检索、Rerank、上下文工程（Context Engineering）。
  
  第五阶段：智能体架构
  Planning、Reflection、Workflow、任务分解、多智能体协作、Human-in-the-Loop。
  
  第六阶段：Agent开发框架
  OpenAI Agents SDK、LangGraph、Google ADK、PydanticAI、AutoGen、CrewAI。
  
  不需要全部掌握，选择一个框架深入学习即可。
  
  第七阶段：工程化与安全
  模型路由、异步任务、沙箱隔离、权限管理、Prompt Injection防护、可观测性、Agent评估、Token成本控制。
  
  第八阶段：项目实战
  从零开发一个能够联网搜索、读取文件、调用工具、保存记忆，并根据执行结果调整计划的AI Agent。
  
  不要把Agent简单理解为大模型加几个工具。
  
  真正的Agent系统，需要形成一个完整的执行闭环：
  
  感知 → 规划 → 执行 → 反馈 → 调整
  
  大模型提供推理能力，工具提供执行能力，记忆提供上下文，规划机制决定行动路径，安全机制约束行为边界。
  
  大模型开发的核心是智能，而Agent开发的核心是如何将智能转化为可靠的行动。
  
  #AI #Agent #AI智能体 #MCP #VibeCoding
- **tools_or_tags**: AI Agent, 上下文工程, MCP, RAG, 学习路线
- **external_url**: 
- **metrics_ref**: {"views":3739,"likes":68,"bookmarks":68}
- **raw_comments**:
  1. @xgm919：这路线看着挺清楚哈哈 我之前就是急着上手搭 工具一调用失败就不知道卡哪了 你自己现在走到第几阶段了 中间有没有哪一步特别容易劝退
  2. @Niu17863Wu：这条路线对刚入门的人非常友好。很多人一上来就被重型编排框架的抽象层绕晕了，真到了生产环境，决定 Agent 能不能稳定跑完任务的，往往不是多花哨的多智能体拓扑，而是结构化输出的约束、工具失败后的回退机制，以及上下文窗口里到底塞了多少无用噪声。
  3. @balance0014：顺序排得很实在，先把单轮工具调用和上下文工程吃透，再碰多智能体少踩一半坑

### [7] 常开 Mac mini + Tailscale 跑 T3 Code、Claude Code、Codex 与 Obsidian，比云端 Agent 平台更顺手
- **post_url**: https://x.com/hannes_2p/status/2137198670437097712
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-27 22:47:24+08:00
- **title**: Mac mini + Tailscale 自建全天候本地 Agent 工作站体验
- **content**: |
  An always-on Mac mini over Tailscale has done more for my daily workflow than any cloud agent platform.
  
  It runs T3 Code, Claude Code, Codex, and a daily job syncing my company-wide Obsidian vault so I can kick off coding tasks or check things right from my phone.
  
  Cheap, dead simple, and I own the box. Anyone else running a Mac mini as their AI server? What do you actually run on it?
- **tools_or_tags**: Mac mini, Tailscale, Claude Code, Codex, Obsidian
- **external_url**: 
- **metrics_ref**: {"views":26180,"likes":160,"bookmarks":174}
- **raw_comments**:
  1. @AndreasDuess：Workers + D1, no R2 so far. Agents read and write, over MCP, each signed in as the person they work for. Facts are append-only and pages keep every version, so anything an agent gets wrong can be traced and corrected.
  2. @yel_420：Massively overpriced for that sort of job.
  3. @ifritovdev：tbh an always-on mac mini over tailscale beats most cloud agent platforms. cheap, no vendor lock, you own the files. toss tmux on it and you're golden

### [8] Ethan Mollick 让 Astra 核查 32 张 Gartner 曲线（1061 个数据点）对比招聘与 HN 热度，未找到一条完整炒作周期
- **post_url**: https://x.com/emollick/status/2137568257704165653
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-28 23:16:01+08:00
- **title**: 用 Astra 实证核查 32 张 Gartner AI 炒作周期曲线
- **content**: |
  Gartner put out this very weird Hype Cycle for AI.
  
  So I asked Astra to see if the Hype Cycle is real. It dug up 32 Gartner charts (1,061 dots!) & compared them to Hacker News coverage & UK job ads. Little pattern.
  
  And in 32 Hype Cycles, it couldn’t find a single complete cycle
- **tools_or_tags**: Astra, Gartner, 数据分析, 实证研究, AI 趋势
- **external_url**: 
- **metrics_ref**: {"views":45391,"likes":424,"bookmarks":151}
- **raw_comments**:
  1. @MAgrsUi5yA87837：有个方法问题：同一项技术跨年改名或拆成子项时，Astra 是怎么对齐 1061 个点的？如果实体匹配靠名称相似度，改名本身就会制造“周期走不完”。能公开匹配规则或抽样核对结果吗？
  2. @awais_khawar：1,061 dots, zero complete cycles. The chart persists because buyers need a stage to point at, not because the stages predict.
  3. @createdream01：The Hype Cycle works better as a storytelling device than a forecast. A useful test: if a framework can't be checked against real adoption data like job ads or usage, treat it as a vibe map, not a timeline.

### [9] 单台 Mac 并行跑 4 套 AI Harness 第二个月踩坑复盘：窗口消失、isTrusted 陷阱、规则截断与焦点抢占
- **post_url**: https://x.com/168888888888888/status/2137006336114299043
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-27 10:03:08+08:00
- **title**: Month Two with ego lite: 4 Real Failure Modes and the L0–L5 Stack Running My Mac
- **content**: |
  Week 1 with ego lite feels like magic. Month 2 running 4 AI harnesses on one Mac hit 4 bugs no setup guide mentions: vanishing windows, isTrusted traps, truncated rules, and stolen focus.
  
  My L0–L5 stack & postmortems: https://x.com/i/article/2137003842344824832
  
  [附：原帖长文摘录]
  Week 1 with ego lite (ego-browser) feels like cheating.
  Your agents inherit real browser sessions without fighting login walls every run. Background TaskSpace isolation stops them from hijacking your cursor. Running multi-step JavaScript scripts in one round beats screenshot-and-click Computer Use on both speed and token cost.
  Then Month 2 hits.
  I spent 15 years as a game designer before going solo as an indie Apple developer. Most days I'm simultaneously building and maintaining a macOS utility (Aion, shipped on Setapp), a local-first iOS expense and life tracker (OneJot), and half a dozen open-source agent tools — all on one Mac with Antigravity, Claude Code, Codex, and DeepSeek Harness running side-by-side.
  Once you push multi-agent automation past toy demos into daily production, the honeymoon ends quickly:
  My own active browser window kept vanishing into thin air mid-read.
  A web bac...
- **tools_or_tags**: AI Harness, macOS, 故障复盘, 多 Agent, 工程实践
- **external_url**: https://x.com/i/article/2137003842344824832
- **metrics_ref**: {"views":2435,"likes":16,"bookmarks":3}
- **raw_comments**:
  1. @Aute_citro：Love this feedback! We'll fix the first two issues ASAP. So glad to have users like you. Thanks for taking the time to write this ❤️
  2. @nmmanas：Thanks, that makes sense. My command checker already runs before each command, so I think the file claims could sit next to it.
  3. @CyrusTreadway94：Ah yes, the classic "it just works" experience until week 2 hits. Nothing like debugging phantom windows at 2am.

### [10] DHH 观察：传统垃圾邮件没杀死冷邮件，但 AI 自动化外联几乎肯定会彻底摧毁它
- **post_url**: https://x.com/dhh/status/2137558894000181671
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-28 22:38:48+08:00
- **title**: AI 自动化外联正在杀死冷邮件
- **content**: |
  Spam couldn't kill the cold email, but AI almost certainly will. My screener is now nothing but automated beggars and outreach. Probably just going to close it off. Reach me on X or through a warm intro.
- **tools_or_tags**: DHH, AI 外联, 邮件筛选, 行业观察
- **external_url**: 
- **metrics_ref**: {"views":123799,"likes":2456,"bookmarks":190}
- **raw_comments**:
  1. @batalanus：😁😁😁 Nice sales pitch…
  2. @jonnypop00：I’m now tier 3 support for my inbox.
  3. @vvkey_dreamer：Funny how AI made the cold email nearly free to write and the warm intro worth more than ever. Same tool, opposite effect on each end.

### [11] LangChain 创始人 Harrison Chase 开源 Claude Code/Codex Wrapped，用 raven-1 生成编程 Agent 年度报告
- **post_url**: https://x.com/hwchase17/status/2137589463870308460
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-29 00:40:17+08:00
- **title**: Claude Code/Codex Wrapped（agent-trace-analyzer）
- **content**: |
  🎄Claude Code/Codex Wrapped🎄
  
  Fun little holiday hack project
  
  Use raven-1 (on @OpenRouter) to help produce a "wrapped" report of your coding agent usage
  
  Prompt to run it in codex/claude code:
  
  > Install the skills from here and run agent wrapped: https://github.com/hwchase17/agent-trace-analyzer
- **tools_or_tags**: Claude Code, Codex, OpenRouter, raven-1, 开源项目
- **external_url**: https://github.com/hwchase17/agent-trace-analyzer
- **metrics_ref**: {"views":9600,"likes":64,"bookmarks":26}
- **raw_comments**:
  1. @josephkjordan_：My frustration score is absolutely 100/100
  2. @RetroCoderX：Banger. running this immediately, if my frustration score isn't 90+ I don't trust it 😂
  3. @WieBitWorlds：Fun little look at what coding agents actually did. We’re testing several frontier models in an isolated 3D environment with almost no instructions. Interesting to see how they behave without a script.

### [12] Ethan Mollick 让 Claude 构思并实现的互动网页小游戏「Worlds inside things」，附在线试玩地址
- **post_url**: https://x.com/emollick/status/2137347908483883359
- **kind**: work
- **category**: AI 日常
- **published_at**: 2026-12-28 08:40:26+08:00
- **title**: Worlds inside things — Claude 构思并实现的交互式网页小玩具
- **content**: |
  I asked Claude to find and execute an idea for a new game/toy, and after a little back and forth it came up with "Worlds inside things," which is adorable and a fun way to spend four or five minutes (though it may slow your computer to a crawl) https://play-worlds-inside-things.netlify.app/
- **tools_or_tags**: Claude, 网页游戏, 创意 Demo, Vibe Coding
- **external_url**: https://play-worlds-inside-things.netlify.app/
- **metrics_ref**: {"views":29211,"likes":186,"bookmarks":61}
- **raw_comments**:
  1. @dennis_geelen：I think businesses underestimate the value of playing with new technology without a predetermined business objective. Sometimes it's the seemingly pointless experiments that reveal the most interesting practical applications. That's been my experience (and it's so much fun).
  2. @ANovelMatter：Put a human's birth and death in the same frame and he appears very small. Witness him folding a fitted sheet and he seems very large.
  3. @TheMonadsGonads：Checked inside the hardware wallet. Turns out the angels built a whole town in there and set the clock tower to block 982,030. #MonadVerse #MonadRemix https://t.co/KSxlEk3bd4

### [13] 独立开发者发布 Crewd：用注册表 + CLI 让整个团队锁定同一套编程 Agent 配置版本
- **post_url**: https://x.com/m0agh/status/2137144871572156628
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-27 19:13:38+08:00
- **title**: Crewd — 团队共享的版本锁定编程 Agent 配置注册表与 CLI
- **content**: |
  Building https://crewd.dev: a registry + CLI so a whole team runs the same version-pinned coding agent setup (Claude Code, Cursor, Codex, Gemini). No signup.
  
  Looking for ~10 teams sharing a repo with agents to try it and tell me what breaks. Reply or DM me.
- **tools_or_tags**: Crewd, Claude Code, Cursor, Codex, Gemini, CLI
- **external_url**: https://crewd.dev
- **metrics_ref**: {"views":608,"likes":20,"bookmarks":2}
- **raw_comments**:
  1. @BTC_Perksia：Pinned versions save team drift
  2. @tkhudson：Agent config drift is real. Treating the setup like a lockfile just makes sense. Gave you a follow, glad to connect.
  3. @khalidmkhatib：Love this, Morteza. "Works on my machine" is quietly turning into "works with my agent setup."

### [14] 独立开发者分享 VouchPing：把可用性监控和 AI Evals 放进 Remote MCP，免 SDK 在 Claude Code/Cursor 里盯线上 Agent
- **post_url**: https://x.com/alopezari/status/2137508422790603209
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-28 19:18:15+08:00
- **title**: VouchPing — 通过 Remote MCP 在 Claude Code/Cursor 中监控线上 AI Agent
- **content**: |
  Uptime monitors only check HTTP 200.
  AI evals want an SDK, extra infra, and manual runs.
  
  Wrote up how I'm combining the best of both in VouchPing, and why I put the whole monitoring loop behind Remote MCP for Claude Code and Cursor: https://x.com/i/article/2137506821338251264
  
  [附：原帖长文摘录]
  I've been building VouchPing, and the short version of what it tries to do is combine the best parts of uptime monitors and AI evals without the annoying parts of either.
  
  Uptime monitors are great because they run on a schedule from the outside with zero code changes, but they stop at HTTP 200. Eval frameworks actually test agent behavior, but they usually run on demand, need separate eval infrastructure, and expect you to wire an SDK into your agent code.
  
  VouchPing sits in the middle: point it at a live HTTP or SSE endpoint (n8n, LangGraph, OpenAI-compatible, or custom REST) with no SDK, run scheduled behavioral checks against it, and now manage the whole loop straight from Claude Code or Cursor over Remote MCP.
  
  What "HTTP 200" misses in production
  
  With a traditional API, HTTP 200 usually means the endpoint worked. With an AI agent, HTTP 200 only means the server answered.
  
  An n8n w...
- **tools_or_tags**: VouchPing, Remote MCP, AI Evals, Claude Code, Cursor
- **external_url**: https://x.com/i/article/2137506821338251264
- **metrics_ref**: {"views":597,"likes":9,"bookmarks":0}
- **raw_comments**:
  1. @AIexperto：100% — especially when an upstream SaaS silently renames a JSON field and the agent starts burning retries without ever throwing a 500.
  2. @Quantradin：Fair, the trace just repeats what the tool said. I'd put a dumb check in front of the LLM though: if the body has an error field, fail it. Save the model for the ones that look fine and aren't.
  3. @VardhanMaxer：A 200 response tells you nothing about whether the AI answer was good. Checking the real output is the smart move.

### [15] 开发者开源 bot-team-planner Skill：通过 Obsidian 持久化每一次需求边界决策，防止 AI Agent 健忘越界
- **post_url**: https://x.com/toim22/status/2137365318779494883
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-28 09:49:36+08:00
- **title**: bot-team-planner — 结合 Obsidian 记住项目边界与审批决策的开源 Agent Skill
- **content**: |
  Your AI agents forget what you decided.
  
  You say "no WhatsApp bot in v1". Three days later, one of them is building a WhatsApp bot.
  
  I got tired of it, so I built a skill and open-sourced it.
  
  It's called bot-team-planner. It works with your own AI, and it connects 3 pieces:
  
  1. THE SKILL PLANS. Your AI interviews you: goal, scope, budget, risk. It suggests the answers. You approve.
  
  2. OBSIDIAN REMEMBERS. Every decision becomes a note: what's in, what's out, who approved it and when.
  
  3. @OpenBot_ RUNS THE BOTS. They read those notes before they work.
  
  In the video, I ask a bot for something outside the plan.
  
  It doesn't build it. It names the exact note that says no, and asks for my approval.
  
  THE PLAN WINS. NOT THE LAST MESSAGE.
  
  It also keeps the team small. My old AI "project manager" burned $243 worth of tokens just managing other agents. That was 66% of everything I measured on that project.
  
  So the skill refuses every bot you don't need, and tells you why.
  
  Free. MIT. 6 languages. Bring your own AI.
  
  To install, tell your AI:
  "Install the skill from https://github.com/toim22/bot-team-planner"
  
  You decide. Your bots remember.
- **tools_or_tags**: Agent Skills, Obsidian, 开源项目, 多 Agent 协作, 记忆管理
- **external_url**: https://github.com/toim22/bot-team-planner
- **metrics_ref**: {"views":523,"likes":6,"bookmarks":8}
- **raw_comments**:
  1. @0xNTTheshy：the real bug is decision state living in chat scrollback instead of an enforced spec file
  2. @ShipsAI："You decide. Your bots remember" is the whole game. One of my readiness checks is exactly this: declines remembered, not re-offered. An agent that re-pitches what you already rejected isn't autonomous, it's amnesiac.

### [16] 宝玉分享 Open Artifacts 播客视频精华摘要模板与提示词，配合 Antigravity + Gemini Neon 生成摘要与全文
- **post_url**: https://x.com/dotey/status/2137684072419696924
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-29 06:56:13+08:00
- **title**: Open Artifacts 播客精华摘要插件与实用提示词模板
- **content**: |
  如果你更喜欢看文字版的播客视频摘要，可以试试用 Open Artifacts 的播客精华摘要模板，安装 Open Artifacts 插件后，输入下面的提示词，把占位符的内容替换为 YouTube URL 就可以，配合 Antigravity + Gemini Neon 效果最佳。
  
  默认会生成一份精华摘要和一份精华文稿，前者是总结，后者是完整全文。
  
  会自动对视频内容截图放在正文中，尤其是 Slides，基本都会抓下来，还可以配合着画一些信息图。
  
  参考提示词：
  /open-artifacts podcast-digest@open-artifacts 【Video URL, subtitle or transcript】 Output language: Simplified Chinese
  
  Open Artifacts 插件：https://github.com/openartifactsai/open-artifacts
  示例文档：https://openartifacts.net/a/uj2w7yixx8j8oax53vf4#c0f1beb6-5acb
- **tools_or_tags**: Open Artifacts, Antigravity, Gemini Neon, 提示词, 播客摘要
- **external_url**: https://github.com/openartifactsai/open-artifacts
- **metrics_ref**: {"views":3201,"likes":25,"bookmarks":41}
- **raw_comments**:
  1. @seseares：我现在看两小时播客基本全靠文字摘要加 PPT 截图撑着，真坐下来听完感觉像加了一场义务班 抓关键帧配图这个思路确实省命
  2. @jinhuanxuwei：模板好用。我这边是录音转写完自动出摘要，省的不是打字，是回头翻录音找那一句话的时间。你们摘要里留时间戳吗？
  3. @Super_Wasa_bi：连 Slides 都能自动截下来, 比纯文字摘要好用多了. 一小时的视频大概要跑多久?

### [17] Datawhale 开源免费实战手册 How-Agentic《从零开始设计智能体》，含配套源码、中英文 PDF 与 6 个进阶项目
- **post_url**: https://x.com/fishjar/status/2137358419044737441
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-28 09:22:11+08:00
- **title**: How-Agentic《从零开始设计智能体》免费开源实战手册
- **content**: |
  会调用大模型 API，不等于会开发 AI Agent。
  
  真正难的，是怎么让 AI 持续执行任务、调用工具、管理上下文、记住用户偏好，甚至在任务中断后继续干活。
  
  继 Hello-Agents 之后，又有了一本免费实战手册：How-Agentic《从零开始设计智能体》。
  
  前四章围绕同一个 Python 旅行助手逐步升级：
  
  ① Agent Loop：从零实现模型调用、工具执行与结果反馈。
  ② Agent Harness：接入 MCP、Skills，处理工具管理与执行异常。
  ③ 上下文工程：实现 Token 预算、上下文压缩、历史回读，理解 KV Cache 和前缀缓存。
  ④ 知识与记忆：实现 RAG 混合检索、重排序与跨会话持久记忆。
  
  进阶部分还有六个完整实战项目：个人记忆助手、多 Agent 视频制作、自进化智能体小镇、强化学习售后助手、具身机器人，以及支持沙盒隔离、断点恢复和并发调度的 Agent 工作台。
  
  全书提供配套源码、拆解实验、中英文 PDF，以及社区制作的在线交互演示。
  
  项目地址：
  https://github.com/datawhalechina/how-agentic
- **tools_or_tags**: Datawhale, How-Agentic, AI Agent, 开源教程, MCP, RAG
- **external_url**: https://github.com/datawhalechina/how-agentic
- **metrics_ref**: {"views":646,"likes":11,"bookmarks":6}
- **raw_comments**:
  1. @freeman1266：Agent的开发也是用 AI 吧，不过原理还是得学
  2. @Dhixoskxnai：会调 API 顶多算打了个招呼，能记住上次干到哪儿才是真开始折腾了
  3. @lwz_guisu：说到点子上了。调 API 只是入口，难的是长任务不跑偏、工具调用可控、上下文不爆、断了还能续。用同一个旅行助手逐章升级的写法，对新手比堆概念友好太多了。

### [18] Google 官方开源 google/skills 仓库，提供数百个面向 Google 技术栈的 AI 编程 Agent Skills
- **post_url**: https://x.com/SCR01111/status/2137420784016789507
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-28 13:30:00+08:00
- **title**: google/skills — Google 官方开源 AI 编程 Agent Skills 仓库
- **content**: |
  Google just released an official GitHub repo with hundreds of skills to make AI coding agents better at Google technologies.
  
  Repo: https://github.com/google/skills
  
  It's called google/skills, and it gives AI agents task-specific instructions for working with Google products and Google Cloud.
  
  Here's what you'll find:
  
  - Infrastructure: GKE, Cloud Storage, Compute Engine
  - AI & ML: Gemini, Vertex AI, model tuning, RAG
  - Security: IAM, Cloud Armor, security configurations
  - Databases: BigQuery, Cloud SQL, Spanner
  - Developer tools: CI/CD, Terraform, Cloud Build
  - App development: Firebase, Cloud Run and APIs
  
  How to install:
  
  1. Run npx skills add google/skills
  2. Select the skills you need.
  3. Choose your coding agent.
  4. Install them globally or for a specific project.
  
  It supports Claude Code, Codex and other compatible agents, with additional integration options for Antigravity.
  
  My suggestion: Don't install everything. Start with 2–3 skills relevant to your daily workflow.
  
  Why make your AI agent guess Google Cloud configurations when you can give it Google's own task-specific guidance?
- **tools_or_tags**: Google, Agent Skills, GitHub, Claude Code, Codex, Cursor
- **external_url**: https://github.com/google/skills
- **metrics_ref**: {"views":938,"likes":20,"bookmarks":15}
- **raw_comments**:
  1. @ryluvh3r：Skills that tell an agent how a product actually works beat a longer generic prompt. The real test is whether it stops guessing the API.
  2. @navigateaitools：Hundreds of skills sounds great until you ask what it costs in context. Does the agent only load the description until it needs one, or everything up front?
  3. @swordenium：The list already includes IAM. Curious whether those skills actually push least-privilege service accounts, or mostly how to configure the product. I work in Spring Boot + GCP, and access scoping is where I'd trust an agent least. Writing the code is the easy part.

### [19] Apache-2.0 开源纯 Rust 逆向工程引擎 Zword：直接给 AI Agent 返回函数、调用链与伪代码，自带 MCP Server
- **post_url**: https://x.com/hsianghui/status/2137178000269668613
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-27 21:25:16+08:00
- **title**: Zword — 面向 AI Agent 的开源 Rust 逆向工程引擎与 MCP Server
- **content**: |
  Zword is a reverse-engineering engine for AI agents. Point an agent at a binary and it returns functions, callers, typed pseudocode and the bytes behind each answer. Self-contained Rust, plus an MCP server for Claude Code, Cursor and Codex. Apache-2.0.
  
  https://github.com/sai2fast/zword
- **tools_or_tags**: Zword, Rust, MCP, 逆向工程, Claude Code, Cursor, Codex
- **external_url**: https://github.com/sai2fast/zword
- **metrics_ref**: {"views":1167,"likes":17,"bookmarks":20}
- **raw_comments**:
  1. @theKaiWood：How big a binary can it index before typed pseudocode blows past MCP context limits?
  2. @jakeryanirl：Love that it ships with an MCP server
  3. @itscamilox：Returning the bytes behind each answer is the right call. Agents hallucinate most when decompiled pseudocode is the only evidence, and grounding every claim in addresses makes the output auditable. How does it handle stripped binaries?

### [20] Ethan Mollick 发问：AI 编程时因上下文与局部吸引子陷入「修 A 坏 B、修 B 坏 A」死循环，该叫什么名字？
- **post_url**: https://x.com/emollick/status/2137344989386379377
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-28 08:28:50+08:00
- **title**: AI 编程陷入「修 A 坏 B、修 B 坏 A」无限循环，这种现象该怎么命名与破解？
- **content**: |
  So what is the term for the moment where, due to some combination of context windows, local attractors, & AI ability you end up looping infinitely where asking the model to fix A breaks B and asking the model to fix B breaks A? (It is rarer than it used to be, but still happens)
- **tools_or_tags**: AI 编程, 上下文窗口, 回归死循环, 开发者讨论
- **external_url**: 
- **metrics_ref**: {"views":34650,"likes":219,"bookmarks":29}
- **raw_comments**:
  1. @FriMikAnik：I have no term, but work in another way. Use /boost or /teamwork in Antigravity. Similar in other tools. Don't just swap models
  2. @AntonioJBergo：I'd call it a regression loop. I paired two checks in CRBRO, my memory tool. I changed a fictional ferry time from 08:00 to 09:00 and reloaded the index. The same search had to find 09:00 and miss 08:00. Deleting everything would pass the second check alone. https://t.co/aXQWocIWJQ
  3. @tomiezhang：It's a missing-judge problem. Each turn the model sees one failure, never A and B together. Pin both as failing tests before asking for the next fix, and the loop becomes a constraint it can actually see. Does it still loop for you once both are written down as tests?

### [21] 中文社区热议：假如 OpenAI 开源 GPT-6.3 Astra，本地离线跑需要什么配置？还要几年普通游戏 PC 能跑？
- **post_url**: https://x.com/MMaxFan/status/2137424339972825572
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-28 13:44:08+08:00
- **title**: 如果 GPT-6.3 Astra 开源，本地离线运行需要什么硬件配置？
- **content**: |
  我能问个蠢蠢的 AI 问题吗？
  
  假如 OpenAI 把 GPT-6.3 Astra 开源了，现在想在本地离线跑起来，需要一台什么配置的电脑？
  
  内存到底得按 256GB 算，还是得按 TB 算？显卡又得用几张？
  
  更好奇的是，还要过多少年，我们才能用一台普通的游戏 PC，离线运行今天这种水平的大模型？
- **tools_or_tags**: GPT-6.3 Astra, 本地部署, 显存硬件, 开源模型, 社区讨论
- **external_url**: 
- **metrics_ref**: {"views":37132,"likes":109,"bookmarks":19}
- **raw_comments**:
  1. @manuuu1000000：Non si può sapere se siano necessari centinaia di GB o diversi TB di RAM e VRAM senza conoscere il numero di parametri, l’architettura, la quantizzazione e il peso effettivo del modello. Qualsiasi stima, senza queste informazioni, sarebbe puramente speculativa.
  2. @BernardoSLw5i8：quais as especificações de hardware você estima necessárias para instanciar um GPT 6.3 Astra?
  3. @lujunnanm：内存我觉得得按TB算，256GB怕是不够

### [22] 逆风观点引发热议：刚搭完一组 AI Agent 团队的开发者称，写死严格规则几乎没用，让系统快速恢复才是关键
- **post_url**: https://x.com/DariaWithAI/status/2137087585507758498
- **kind**: question
- **category**: 案例复盘
- **published_at**: 2026-12-27 15:26:00+08:00
- **title**: 多 Agent 系统靠写死严格规则还是靠快速恢复机制？
- **content**: |
  Unpopular opinion from someone who just built a team of AI agents: strict rules barely do anything. 
  
  Make the system recover fast instead
- **tools_or_tags**: AI Agent, 多智能体, 工程架构, 容错恢复, 观点交锋
- **external_url**: 
- **metrics_ref**: {"views":1144,"likes":25,"bookmarks":1}
- **raw_comments**:
  1. @mervynxx：This could be a thread. How?
  2. @LinaLops0：The system is everything on the ai agents
  3. @JulienCoulaud：hard to recover fast from an email that already went out
