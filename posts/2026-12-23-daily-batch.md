# AI 共创界每日帖子批次 · 2026-12-23

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-21 07:30 至 2026-12-23 07:35）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-21 07:42:21+08:00 至 2026-12-23 02:30:01+08:00 之间
- 条数：25（update 11、work 6、resource 4、question 4）；英文 13 条、中文 12 条
- 去重核对：已提取 `posts/` 目录下已有批次中的全部帖子 status id（共 1012 条），逐条比对无重复
- 说明：时间均为北京时间；长帖保留完整正文与关键链接；视频等大文件不存，仅保留原帖或媒体链接；评论通过 `conversation_id` 检索真实公开回复并过滤含邮箱/邀请码/私人联系方式的内容，拿不到则标注获取不了

### [1] 实测 Codex GPT-6.3 Astra 降智排查方法与回退 Runtime 0.177.4 修复步骤
- **post_url**: https://x.com/hayushuu1ft/status/2135300561738371131
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-22 17:05:00+08:00
- **title**: 
- **content**: |
  Codex GPT6.3 Astra 降智测试以及修复办法
  
  昨天使用Codex 明显感觉到降智，不仅降智还降速，思考时间巨长，给出的结果还差。
  
  是否降智测试办法：
  
  1.登录https://lm.ikale.io/
  2.回答给出的三道题
  3.查看结果，对比gpt-6.3-astra所占的比重
  
  结果标准：
  
  1.gpt-6.3-astra 所占比重小于80% 大降智
  2.gpt-6.3-astra 所占比重大于80% 小于95% 一般降智
  3.gpt-6.3-astra 所占比重大于95% 未降智
  
  修复方法：
  
  1.直接在Codex 里面问当前的Runtime版本是多少？
  2.让Codex将runtime版本 回退到0.177.4
  3.重新测试三道题
  
  大家可以试试。
- **tools_or_tags**: Codex, GPT-6.3 Astra, 降智排查, Runtime, 工具体验
- **external_url**: https://lm.ikale.io/
- **metrics_ref**: {"views": 10352, "likes": 70, "bookmarks": 71}
- **raw_comments**:
  1. @NorthkinWeb3: @hayushuu1ft 大哥，我以为你在嘲讽我 我他妈不想用6.3吗，openai不让我用啊
  2. @chao_rui90821: @xixiolxd @hayushuu1ft 你这没降智
  3. @Liuxulab: @hayushuu1ft https://t.co/cziTG4mhmk
  4. @9Xiaorun80689: @xixiolxd @hayushuu1ft 我都是GPT 5.6 Luna 了，你这还算好的

### [2] 92 位从 Claude Code 退坑的 HN 一线工程师方案复盘：开源壳 + 多模型混搭
- **post_url**: https://x.com/ziyouzhixu/status/2135300987808325866
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-22 17:06:42+08:00
- **title**: 
- **content**: |
  92 位从 Claude Code 退坑的 Hacker News 一线工程师，几乎没人再押单一订阅：有人挂本地小模型路由直接砍掉一半 Token 账单，有人靠量化模型彻底零月费，老手都在拆「开源壳 + 多模型混搭」。
  
  省心主力平替有两套：Google Antigravity 配 Gemini 4 Neon / Carbon，或者 Codex 配 GPT-6.3 Astra。多位开发者实测 Neon 和 Carbon 响应快、直白不爱说教，任务丢给 Antigravity 可以自己通宵跑完不用盯着；Astra 6.3 写代码很稳，配合语音模式甚至能边骑车边远程驱动笔记本上的 Codex，但同档套餐额度消耗比 Gemini 快一截。
  
  不想被单一厂商锁死，开源壳主流集中在 Pi Agent、OpenCode 和 OMP。最划算的省钱配置是 OpenCode 配 OpenChamber，前置挂一个本地小模型专门做任务路由，简单活直接甩给便宜模型，硬骨头再切旗舰，Token 账单直接腰斩。迁移配置不用手动重写，直接让原工具自动迁移 AGENTS.md 和扩展配置到 Pi，当天就能切过去干活。
  
  看重隐私或追求零月费的路线，流行 Unsloth Studio 配 Pi 挂本地量化模型轮换。评论区高频点名的三款主力 GGUF 是 unsloth/Muse-Glimmer-1.5-30B-GGUF、unsloth/Qwen4-35B-A3B-GGUF 和 unsloth/Qwen3.8-Flash-Next-GGUF，遇到超大难活再调用 DeepSeek V4.1 Flash、Kimi 3.1 Pro 或 GLM-5.3 的按量 API 兜底。
  
  两条实测避坑：架构上始终保留「一个主力包月 + 一个按量 OpenRouter 或 DeepSeek 兜底」，哪家限流秒切哪家；对源码隐私敏感的项目务必避开 Codex 云端会话（社区已爆出云端记录留存问题，GitHub Issue 42613），敏感仓库全程在本地 CLI 跑完
- **tools_or_tags**: Claude Code, Antigravity, Gemini 4, Codex, 多模型混搭
- **external_url**: 
- **metrics_ref**: {"views": 517, "likes": 4, "bookmarks": 0}
- **raw_comments**:
  1. @daniel_lee90108: @ziyouzhixu 多模型混搭+按量兜底确实省心，切之前建议先按官方标价算下缓存和长上下文账单，别光看单价。顺手做了个免登录对照器（含 DeepSeek/Kimi/GLM）：https://t.co/XSwKUw9Nmp（说明：站内含我的 Ofox 推广链接）
  2. @ziyouzhixu: @TrieuTiger 照着开源壳加按量兜底这套搭下来，日常能省一半预算还不怕单家突然限流
  3. @5nZWLUC3QL288: @ziyouzhixu 五分钟无痛切走，这才是订阅的正确姿势 😂 主动权在自己手里，哪家涨价哪家出局。被一家绑死，才是账单失控的开始 🫠
  4. @TrieuTiger: @ziyouzhixu 这类配置真是太实用了，感谢分享！

### [3] 105 个真实代码 Bug 盲测账单复盘：Sonnet/Opus 5.5 MAX 对比 DeepSeek V4.1 Flash 与 Gemini Helium
- **post_url**: https://x.com/banxing_Nox/status/2134981772312211536
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-21 19:58:15+08:00
- **title**: 
- **content**: |
  昨天下午翻完那份 105 个真实代码 Bug 的盲测账单，我盯着屏幕愣了半分钟，直接把每个月 200 美元的闭源旗舰订阅点掉了。
  
  不是因为没钱，是真的觉得自己像个大冤种。
  
  同样是在两个真实项目里找并修 105 个 Bug，Anthropic 的 Sonnet 5.5 MAX 吭哧吭哧跑了将近五个小时，账单干到 154 美元，修了 51 个；Opus 5.5 MAX 花了 58 美元，只修了 41.7 个。结果旁边 DeepSeek V4.1 Flash 1214 修了 49 个，账单才 3.25 美元；Mistral 5 Flash 修了 44 个，只花了 2.01 美元；连谷歌刚出的轻量模型 Gemini Helium 也只用 17 分钟、花 10.76 美元反杀了 Opus。
  
  说白了，过去大半年我交的那 200 美元月费，绝大部分根本没买到什么不可替代的顶级智商，纯属在为大厂低效的思维链废话和溢价买单。
  
  更扎心的是我顺手翻了自己过去一个月的 Coding Agent 调用日志。拉出来一算，平时写代码 85% 以上的请求根本轮不到旗舰模型出场——要么是翻仓库找函数定义、补单测、改报错字段，要么是写个常规 CRUD 和脚本。真正卡死半小时、必须请出 GPT-6.3 Astra MAX 或者 Gemini 4 Neon xHigh 救场的硬骨头，一个月加起来不到十次。
  
  花两百美元包月，去伺候那不到十次的硬仗，平时还得提心吊胆大厂半夜暗降智商、莫名封号，这笔账怎么算都亏到姥姥家了。
  
  所以我干脆把手里这套写代码的工作流彻底推倒重来，花了一下午搭了一套“二手 24G 显卡 + 几美元低价 API + 按量旗舰救火”的混动方案。���通之后最直观的感受就两个字：解气。
  
  先说本地这块，很多人一提本地跑代码模型就皱眉，觉得又慢又蠢。那是半年前的老黄历了。
  
  Meta 刚放出来的开源 30B 模型 Muse Glimmer 1.5，DeepSWE 写代码直接干到 74.1、终端操控 34.9，关键它是 MoE 架构，每次推理激活的参数极小。我拿一张几千块钱收来的二手 RTX 3090 24G 实测 Q4_K_M 量化版，断网本地跑出字速度直接飙到 80 到 100 tok/s，比很多云端 API 高峰期排队还利索。
  
  这里有个我自己踩完大坑才摸出来的省显存绝招，直接能决定你 24G 显存到底够不够写大型项目：
  
  千万别傻乎乎默认启动，用 llama.cpp 起本地服务时，一定把 Flash Attention 和 8-bit KV Cache 全打开：
  
  llama-server -m ./muse-glimmer-1.5-30b-Q4_K_M.gguf --host 127.0.0.1 --port 11435 -ngl 99 -c 32768 -fa on --cache-type-k q8_0 --cache-type-v q8_0
  
  就多加那两个 q8_0 参数，实测写代码和补全的精度肉眼几乎看不出掉点，但同样一张 24G 卡能扛住的上下文长度直接翻了将近一倍，塞整个多文件模块进去也不会动不动爆显存。另外千万别图便宜买 12G 或 16G 显存的新卡，30B 模型只要有一小截权重被迫卸到内存里走 PCIe，速度会当场从 90 tok/s 摔到个位数，用两分钟就能把人逼疯。用 Mac 的话至少 32G 统一内存起步，安静省电，只是超长代码的预填充速度比独立 N 卡慢一拍。
  
  把本地 127.0.0.1:11435/v1 跑通之后，所有涉及公司私有仓库、数据库密钥、线上报错日志的活儿，我全扔给本地 30B 断网干。零延迟、零账单，最踏实的是代码压根不出自己电脑，大厂怎么改隐私条款、怎么抽风封号，全跟我没关系。
  
  剩下那些不涉密、但需要更高准确率的功能开发和修 Bug，直接在 OpenCode 或者 Cline 里切到低价云端 API 路由。日常主力挂 DeepSeek V4.1 Flash 1214 或者 Gemini Helium，遇到硬核数学推导或复杂逻辑校验，顺手切一下今天刚爆出两美分拿下 CMO 满分的 GPT-6.3 Luna。
  
  以前开闭源包月最让人憋屈的是“聊天、看图、写代码全挤在同一个限流池里”，下午多问几个问题，晚上真要干重活直接给你弹冷却倒计时。换成按量 API 之后完全没这个烦恼，而且按今天 Bug Hunt Bench 那个真实单价算下来，重度干一个月常规开发，账单撑死也就 10 美元上下。
  
  至于真正啃不动的跨库大重构或者极隐蔽的并发死锁，别硬撑，直接手动点名切到 GPT-6.3 Astra MAX 或者 Gemini 4 Neon xHigh 救场。修完这一把立刻切回日常档，按量计费每个月花在顶级旗舰上的钱也很难超过 15 美元。
  
  整套换完之后顺手补一句血泪教训：千万别为了省事在宿主机终端里开全自动跳过审批。就在今天，安全机构刚抓到 36 个黑客账号在 OpenAI Codex 和 Claude Code 的 GitHub 仓库里留假修 Bug 评论投毒，有个老哥复制执行完甚至还回帖说“Bug 好像修好了”，压根不知道电脑已经中招。无论模型换得多便宜多聪明，涉及执行外部命令和动生产分支的动作，最后那一下回车还是得自己人眼扫过再敲。
  
  算到最后其实特别滑稽：一张用完随时能原价出掉的二手 24G 显卡，配上每个月二十来美元的按量 API，实际写代码的速度和修 Bug 成功率压根不输两百美元的闭源全家桶，还把主动权彻底攥回了自己手里。
  
  哪家大厂明天要是再敢悄悄降智或者加霸王条款，点一下配置文件切掉它，全程用不了十秒钟。
- **tools_or_tags**: Claude, DeepSeek V4.1 Flash, Gemini Helium, Bug修复, 成本对比
- **external_url**: 
- **metrics_ref**: {"views": 614, "likes": 4, "bookmarks": 0}
- **raw_comments**:
  1. @HraZbk: @banxing_Nox 退订那一刻心疼吗 还是爽😂
  2. @aldnlog: @banxing_Nox 三块49个，这差价够我退三次了
  3. @banxing_Nox: @aldnlog 旁边三块钱修 49 个，不退真对不起钱包
  4. @aldnlog: @banxing_Nox 154刀修51个，真退得对

### [4] Opus 5.6 拒写 nanochat 科研代码引发关注，alphaXiv 推出开源本地工作台 OpenResearch 提醒解耦闭源依赖
- **post_url**: https://x.com/ResetTor/status/2135160276718911706
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-22 07:47:33+08:00
- **title**: 
- **content**: |
  Opus 5.6 拒写科研代码？换开源框架前先关掉默认回传
  
  学术平台 alphaXiv 发帖称，Anthropic 带新安全限制的 Opus 5.6 拒绝编写开源训练任务 nanochat 的任何代码，导致自动实验直接卡死。他们顺势推了开源本地工作台 OpenResearch，能把 AI 编程助手接入论文库和算力，方便随时换模型干活。
  
  原帖里的反差很明显：Opus 5.6 跑内核优化挑战和 PostTrainBench（后训练基准测试）都没问题，偏偏碰到 nanochat 这种让 AI 反复改代码刷指标的任务就拒答。如果实验流绑死在一家闭源模型上，厂商一收紧边界，工作就得停摆。
  
  OpenResearch 就是用来让 AI 编程助手接管实验的：原生支持 Claude Code、Codex、OpenCode、Cursor 等 5 款助手，打通 alphaXiv、bioRxiv、PubMed 论文库，并把实验代码和日志存进本地 SQL 数据库当记忆；算力方面支持本机，也支持 SSH、Slurm、Kubernetes 等远程集群。
  
  除了桌面端，macOS 和 Linux 敲两行命令就能在 127.0.0.1:4791 启动本地看板：
  curl -LsSf https://openresearch.sh/install.sh | sh orx up
  
  不过翻完 GitHub 文档，有三个隐藏的坑得提前留意：
  
  1、本地不等于完全离线。官方版默认开统计和后台反馈，会传匿名用量，还会让 AI 脱敏回传报错日志。跑敏感项目的话，装完记得先执行 orx telemetry off。
  
  2、系统有门槛。Windows 目前还是 Beta 且依赖 Git for Windows；Linux 客户端需要底层库 glibc 2.35+，老服务器跑不起来。
  
  3、本地模型得中转。接 Ollama、LM Studio 这类本地模型目前要经由 OpenCode；如果用托管算力，还得先注册账号。
  
  以后厂商的安全策略只会变动得更频繁，工作流早点解耦会更稳，原帖和项目链接放评论区。
- **tools_or_tags**: Claude Opus 5.6, OpenResearch, alphaXiv, 安全限制, 工作流解耦
- **external_url**: https://openresearch.sh/install.sh
- **metrics_ref**: {"views": 228, "likes": 5, "bookmarks": 0}
- **raw_comments**:
  1. @YiTongmkna: @ResetTor 搞研究的人这下得备个备用模型了
  2. @YiTongmkna: @ResetTor 预训练分类器误伤科研代码，这个后面肯定得调
  3. @w15038510619: @ResetTor 装完先把 orx telemetry off 关掉再跑敏感实验。
  4. @DrBenjamin5102: @ResetTor 自动实验卡死这事儿，比拒写本身更值得记一笔。换模型能救急，可回传开关和拒写边界要是不理清，下次还得卡在同一个地方。

### [5] TMerge 论文解读：多 Agent 同机并发操作如何靠重放工具调用与复用推理缓存完成环境合并
- **post_url**: https://x.com/snwiki238337/status/2134886552006508865
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-21 13:39:52+08:00
- **title**: 
- **content**: |
  看了篇 UCSD WukLab 和 GenseeAI 发的论文，叫TMerge，核心是解决多个 Agent 或者人和 Agent 在同一台电脑的运行环境里并发操作时怎么合并的问题。
  
  他们先给每个任务分出一份隔离的环境副本并行跑，他们做了改动的是合并这一步。
  
  他们抓住了一个和传统数据库完全反过来的特点，对 Agent 来说，重新执行工具调用非常便宜，真正耗时又花钱的是调用大模型推理，而且另一个任务改的状态，很多时候根本不会影响到当前 Agent 实际看到的结果。
  
  所以当一个分支先跑完并提交后，TMerge 不会直接把另一个分支作废重跑，也不会去直接合并最终文件，而是把后一个分支记录下来的工具调用，拿到最新的环境状态上按顺序重放一遍。
  
  只要某一步工具返回的结果和之前记录的一模一样，就直接复用当时缓存的大模型回复，跳过推理。只有走到某一步发现返回结果真的变了，才从这一步开始重新调模型接着往下跑。
  
  在 OSWorld、WorkBench、AppWorld、TerminalBench 和 WebArena 这五个基准的 40 组任务上，TMerge 平均比串行快 32%，比乐观并发控制快 42%，任务成功率做到 98%，和串行一样高，而直接做文件合并和 LLM 合并的成功率分别只有 65% 和 86%。
  
  而且很好的设计是，它不需要改动应用或者 Agent 框架本身，Claude Code 和 Codex CLI 都能直接用，代码也开源了。
  
  github：https://github.com/WukLab/merge4agent
  arxiv：https://arxiv.org/abs/2612.14219
- **tools_or_tags**: TMerge, 多Agent并发, 论文解读, WukLab, Agent架构
- **external_url**: https://github.com/WukLab/merge4agent
- **metrics_ref**: {"views": 395, "likes": 8, "bookmarks": 6}
- **raw_comments**:
  1. @taiyanghere: @snwiki238337 这个思路我很喜欢，与其硬合并文件，不如把工具调用按顺序重放。成功率能追平串行还更快，多 agent 并发才算真正能落地。
  2. @Forest_isle: @snwiki238337 文件能合上，合完的系统还能跑，这两关得分开算。

### [6] Claude Opus 5.6 与 Sonnet 5.6 跑分表拆解：FrontierCode 2.0 领先 Gemini 4 Neon 与 GPT-6.3 Astra
- **post_url**: https://x.com/muran169633/status/2135208188840399124
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-22 10:57:57+08:00
- **title**: 
- **content**: |
  Claude Opus 5.6 和 Sonnet 5.6 的跑分表出来了，几个比较扎眼的点：
  
  1. **编程拉开一截**：FrontierCode 2.0 上 Opus 5.6 跑到 57.6%，连小杯 Sonnet 5.6 都有 52.1%，直接超过 Gemini 4 Neon（46.2%）和 GPT-6.3 Astra（44.1%）；Terminal-Bench 4.1 也是 Opus 5.6（73.0%）和 Sonnet 5.6（67.9%）包揽前二。
  2. **综合智力登顶**：AA Intelligence Index v5.1 里 Opus 5.6 拿到 65，领先 GPT-6.3 Astra（61）和 Gemini 4 Neon（59），Sonnet 5.6 直接追平 Neon。
  3. **唯一没拿第一的公开对比项**：业务工作流 AutomationBench 1.5 上，Gemini 4 Neon 以 71.0% 明显领先 Opus 5.6（63.0%）。
  4. **科研和机器人咬得挺紧**：Terminal-Bench-Science 上 Opus 5.6（79.3%）只比 GPT-6.3 Astra（78.9%）高 0.4%；机器人仿真 RoboDojo Sim 上 Opus 5.6（82.2%）也领先 Astra（75.5%）。
  
  单看纸面数据，写代码和 Agent 任务 Claude 还是强得离谱，Sonnet 5.6 的性价比可能很恐怖。不过后几项（BenchCAD、CVE 漏洞复现、计算材料科学）竞品数据都是空的，而且表里默认按最高 effort 测，实际日常手感和额度消耗还得上手见真章。
- **tools_or_tags**: Claude Opus 5.6, Sonnet 5.6, FrontierCode 2.0, 模型评测
- **external_url**: 
- **metrics_ref**: {"views": 296, "likes": 4, "bookmarks": 2}
- **raw_comments**:
  1. @muran169633: @guzibiji 但是听说数学很多询问解答会被拒绝
  2. @muran169633: @TomaSkyviyr 听说gpt的ada不错
  3. @muran169633: @ajs6888 似乎有很大安全护栏
  4. @TomaSkyviyr: @muran169633 才57.6还早着呢

### [7] OpenAI Skydive 门槛梳理与 GitHub 三条开源平替路线实测对比（freefall / DeskDive / divemakeup）
- **post_url**: https://x.com/guyu_inst/status/2134824144709796240
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-21 09:31:53+08:00
- **title**: 
- **content**: |
  OpenAI 刚推的 Skydive（边说话边看屏帮你点电脑）确实顺手，但门槛卡得挺死：官方主要给 ChatGPT Pro（100/200/500 档）和 Business Premium 用，Plus 只有到 1 月 2 号的每周 60 分钟限时体验，macOS 还要求升到 macOS 26+，Pro 档首发也不对欧洲经济区、英国和瑞士开放。
  
  结果不到一周，GitHub 上已经长出三条不同路线的开源平替：
  
  1. walidboulanouar/freefall（36,208★｜MIT｜v0.3.0）
  涨得最猛，主打“边说边动手”：流式传屏幕和语音，小模型先做快速判断、大模型只管规划，体验最贴近 Skydive。支持 OpenAI / Anthropic / Gemini / OpenRouter 或本地模型。
  注意：Mac 版要求 macOS 14+ 且只支持 Apple Silicon（Intel Mac 不行）；Windows（未签名 MSI）和 Linux（AppImage）还是预览版。
  
  2. lymvista/DeskDive（4,525★｜Rust｜MIT / Apache-2.0｜v0.4.1）
  单文件只有 10–14 MB，不套 Electron、不要 CUDA，Linux / macOS / Windows 全通吃。最打动我的是控制权设计：物理鼠标键盘一动立刻暂停（实测急停确认约 11 ms），危险操作弹本地 Confirm 框，外部 MCP 客户端没法代点或绕过。还能直接装成 skill 接给 Claude Code、Codex、OpenCode、Cursor 用。
  
  3. web-casa/divemakeup（1,185★｜Go｜Apache-2.0｜v0.7.5）
  纯 Go + 原生 GPU 渲染，支持 macOS 14+、Win 10/11 和 Linux（含 Wayland 与 X11），带中文文档。特点是默认 M1 只读模式——先在屏幕上标给你看该点哪儿，不会上来就抢你的鼠标。
  
  一句话怎么选：
  想最像 Skydive 且是 M 系 Mac → freefall
  要轻量跨平台、最在意安全和接 Coding Agent → DeskDive
  怕 AI 乱点、想先当屏幕教练用 → divemakeup
  
  三个仓库链接都放第一条回复。
- **tools_or_tags**: OpenAI Skydive, freefall, Computer Use, 开源平替, macOS
- **external_url**: 
- **metrics_ref**: {"views": 549, "likes": 5, "bookmarks": 1}
- **raw_comments**:
  1. @imocone: @guyu_inst DeskDive 急停确实救命，这三款你试下来哪个最稳？
  2. @guyu_inst: @chnyxun6710892 确实，光卡死 M 系 Mac 这一条就.
  3. @jefferyR98: @guyu_inst 官方越抠门，开源社区手速越快。
  4. @guyu_inst: @imocone 先否决 freefall，门槛卡死 剩下俩我投 divemakeup 受不了 AI 突然抽风帮我乱点。

### [8] 连续使用 Cursor 11 个月后退订转向 Claude Code + Codex 的一线工作流感受
- **post_url**: https://x.com/wendy7756/status/2134951674280337890
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-21 17:58:39+08:00
- **title**: 
- **content**: |
  After 11 months with Cursor, I finally canceled.
  
  It was useful for a while, but Claude Code and Codex fit my workflow better now.
  
  Cursor feels like it’s becoming a tool of the previous era.
  
  Anyone else moved on from it? https://t.co/qxOuXSmvUx
- **tools_or_tags**: Cursor, Claude Code, Codex, AI编程, 工作流迁移
- **external_url**: 
- **metrics_ref**: {"views": 1071, "likes": 10, "bookmarks": 2}
- **raw_comments**:
  1. @wendy7756: @ares_mheinke Sometimes I prefer to saving tokens, so I just edit the code manually and open it in Cursor. 🤣
  2. @ares_mheinke: @wendy7756 What was the last thing you still opened Cursor for?
  3. @0xAINotes: @wendy7756 barely touched cursor since the command line era
  4. @similarsgu: @wendy7756 However, it still possesses certain aspects that are beneficial

### [9] 给 Grok Bot 单独配 Claude Pro 订阅并在额度紧张时无头委派给 Claude Code 的多 Agent 协同实践
- **post_url**: https://x.com/itsMeStevenL/status/2135215909253808239
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-22 11:28:37+08:00
- **title**: 
- **content**: |
  I just gave my Grok Bot its own Claude Pro subscription.
  
  When my Grok Bot usage gets tight, my lead coding bot can now hand off coding tasks to Claude Code headlessly inside its own Linux box, with turn and budget caps so it doesn't run wild.
  
  One AI agent delegating to another
- **tools_or_tags**: Grok Bot, Claude Code, 多Agent协作, 无头委派, 预算控制
- **external_url**: 
- **metrics_ref**: {"views": 192, "likes": 4, "bookmarks": 1}
- **raw_comments**:
  1. @ChadBarendse: @itsMeStevenL Similar split here. Grok Bot spins up Claude Code sessions and hands the coding work to them, so I don't deal with Claude Code directly. Do you use the turn and budget caps for cost, or to keep it from going off track?
  2. @telegraphic_dev: @itsMeStevenL This is the way. I have connected my Grok Bot to Claude Projects and it works pretty well! You don't even need to install Claude on Grok Bot's machine so you don't need to care about the hibernation or updates. 🥫 〰️ 🥫
  3. @itsMeStevenL: @ImmonenPietari I’ve made a virtual card through Robinhood so there’s guardrails. I have to approve each transaction
  4. @itsMeStevenL: @hboon What kind of subs

### [10] ECC 按不同 Harness（Claude Code / Codex / Cursor / OpenCode）拆分 Hooks、Skills 与 Rules 避免上下文膨胀
- **post_url**: https://x.com/szchan111/status/2134973012986487268
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-21 19:23:26+08:00
- **title**: 
- **content**: |
  ECC splits hooks, skills & rules per harness so context doesn't blow up.
  
  Claude Code gets ecc@ecc + ~/.claude/rules/ecc. Codex uses CODEX_HOME plugins with its own hook trust.
  
  Cursor stays in .cursor/, OpenCode builds an adapter. One path per tool, don't stack installs.
- **tools_or_tags**: Agent Harness, Claude Code, Codex, Cursor, OpenCode, 上下文管理
- **external_url**: 
- **metrics_ref**: {"views": 590, "likes": 14, "bookmarks": 1}
- **raw_comments**:
  1. @szchan111: @mmisbbahh The answer is not to handle it. This is the approach I have seen in most projects. If the hook is not supported, just exclude this step.
  2. @mmisbbahh: @szchan111 clean split, how does ecc handle claude specific hooks like pre tool checks when u port the same workflow to codex or opencode
  3. @szchan111: @AiUsefulDaily 100%
  4. @AiUsefulDaily: @szchan111 One path per tool is the right call — stacked installs are where agents silently load conflicting rules. The test I'd run: same task in Claude Code and Cursor, check both harnesses actually enforce the same hook, not just install it.

### [11] Fireworks 推出面向 Claude Code/Codex/Cursor 的智能模型路由 Nexus，按任务难度混搭开源与闭源模型降本 57%
- **post_url**: https://x.com/shao__meng/status/2134864619223343260
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-21 12:12:43+08:00
- **title**: 
- **content**: |
  Fireworks 推出 Nexus：面向 Claude Code、Codex、Cursor 等 Agent 的智能模型路由，AI 成本降 57%，按每轮任务难度自动在 @FireworksAI_HQ 托管的最新开源模型与用户自有 Key 的闭源模型之间切换，把高频常规活交给更便宜的开源模型，把难题留给顶级闭源模型。
  
  https://t.co/sP6p4SVPDB
  
  # https://t.co/GSOIXjf8hw https://t.co/LS1kAwFjuY
- **tools_or_tags**: Fireworks Nexus, 模型路由, Claude Code, Codex, 成本优化
- **external_url**: 
- **metrics_ref**: {"views": 1607, "likes": 9, "bookmarks": 6}
- **raw_comments**:
  1. @Liyaonz6p: @shao__meng @FireworksAI_HQ 按每一轮的难度分流，常规任务走开源模型，难题才交给自带 Key 的闭源模型。降 57% 是官方在 1222 个编码任务上的结果，接到自己仓库前，最好先看难题有没有被分给便宜模型。
  2. @0x110119: @shao__meng @FireworksAI_HQ 省 57% 里我最看重「缓存感知」这四个字。按难度切模型本身不难，难的是切过去之后上下文缓存全失效，省下的单价被重算的 token 吃回去。路由如果能把缓存命中一起算进决策，才是真降本。另外三条命令接入、随时可撤回这点很关键——降本工具先得让人敢试，试错成本低才有人愿意把真实工作流交出去。
  3. @AIFlightLog: @shao__meng @FireworksAI_HQ 自动路由最怕切错档，难题分给便宜模型写歪了，返工一轮省的钱全搭进去
  4. @johnyfdps: @shao__meng 成本降57%这个数很关键。很多订阅其实不是贵，是简单任务也按最强模型在烧钱。路由要是真能按轮次分档，月账单可能比换套餐还省。想问下，返工率会不会把省下的又吃回去？

### [12] 开源插件 opencode-context-panel：把 Claude Code 风格上下文视图与自动压缩控制带到 OpenCode
- **post_url**: https://x.com/tazmen3/status/2135440848728813804
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-23 02:22:27+08:00
- **title**: opencode-context-panel：OpenCode 上下文可视化与自动压缩控制开源插件
- **content**: |
  I missed Claude Code's context view in OpenCode, so I built a plugin.
  
  • See what fills your context
  • Choose when it auto-compacts
  • Check your model's real speed
  
  Local or hosted models. Free, open source.
  
  https://github.com/tazmen3/opencode-context-panel
  
  #ClaudeCode #LocalLLM #OpenSource #AI https://t.co/Jy8TTCE4a1
- **tools_or_tags**: OpenCode, Claude Code, 上下文管理, 开源插件, LocalLLM
- **external_url**: https://github.com/tazmen3/opencode-context-panel
- **metrics_ref**: {"views": 382, "likes": 3, "bookmarks": 6}
- **raw_comments**:
  1. 获取不了

### [13] 开源原生 macOS Computer Use 库 Raystep Driver：支持后台窗口操作且不抢占当前桌面
- **post_url**: https://x.com/raystepai/status/2135089563794391390
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-22 03:06:34+08:00
- **title**: Raystep Driver：原生 macOS 后台窗口 Computer Use 开源库（Swift + CLI + MCP）
- **content**: |
  We just open-sourced Raystep Driver, our native macOS computer use library.
  
  Your agent can work in a background window while you keep using your Mac. It even checks whether its edits actually stuck.
  
  Swift, CLI & MCP. Apache 2.0 👇
  
  https://github.com/raystepai/raystep-driver https://twitter.com/openai/status/2132557293476823050
- **tools_or_tags**: Raystep Driver, macOS, Computer Use, Swift, MCP, Apache 2.0
- **external_url**: https://github.com/raystepai/raystep-driver
- **metrics_ref**: {"views": 181, "likes": 4, "bookmarks": 5}
- **raw_comments**:
  1. @chrishorris: @raystepai A thing of beauty!
  2. @raystepai: We ran 250 Chrome trials on an M5 Pro against cua-driver, Simulang and NVIDIA NOCA. My favourite test? A checkbox that unchecks itself after 200ms. Raystep caught all 14 reversals and verified all 14 clicks that stuck. Full benchmarks 👇 https://t.co/RoSAOs8DIQ

### [14] 开源项目 maliang-deai：零依赖本地去 AI 味扫描器、Fact-Lock v2 核验与 9 工具 MCP Server
- **post_url**: https://x.com/maliangwriter/status/2134866456135528667
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-21 12:20:01+08:00
- **title**: maliang-deai：面向 Claude Code / Cursor 的本地去 AI 味扫描与事实核验 MCP Server
- **content**: |
  Open-sourced maliang-deai (MIT): a zero-dependency local AI-tics scanner, Fact-Lock v2 verifier, GitHub SARIF CI gate & 9-tool MCP server for Claude Code / Cursor.
  
  npx -y @maliangwriter/deai-mcp
  
  https://dev.to/maliangwriter/show-dev-i-built-a-zero-dependency-local-ai-tics-scanner-fact-lock-mcp-server-for-claude-code--4mk3
- **tools_or_tags**: maliang-deai, MCP, Claude Code, Cursor, 内容校验, MIT
- **external_url**: https://dev.to/maliangwriter/show-dev-i-built-a-zero-dependency-local-ai-tics-scanner-fact-lock-mcp-server-for-claude-code--4mk3
- **metrics_ref**: {"views": 320, "likes": 3, "bookmarks": 1}
- **raw_comments**:
  1. @manrajtalks: @maliangwriter local CI gates are so underrated tbh. moved my checks off cloud builds onto a hard local gate on my own PC with a machine-wide lock so parallel agents don't fight over builds, catches way more before anything gets near main
  2. @hongrun01: @maliangwriter oh nice, the ¥199 quietly turning into ¥19.9 is exactly the kind of thing i'd never catch rereading my own draft lol
  3. @maliangwriter: @hongrun01 Yes—that's the core use case. Snapshot anchors with extract_fact_lock (or fact_diff.py --extract) before an edit and run verify_fact_diff after; it catches dropped, mutated, or garbled Arabic/Chinese numbers, prices ($29/¥199), citations, URLs & CLI flags.
  4. @hongrun01: @maliangwriter zero-dependency local scanner is the right call, nobody wants to send their drafts to some API just to check for AI tics. does Fact-Lock catch numbers changing between drafts too?

### [15] 独立开发 macOS 刘海栏工具 coderest：监测长时段 Coding Agent 会话并本地提醒休息复盘
- **post_url**: https://x.com/caldabuilds/status/2135039448983257290
- **kind**: work
- **category**: AI 日常
- **published_at**: 2026-12-21 23:47:26+08:00
- **title**: coderest：面向长时段 Claude Code / Cursor / Codex 会话的 macOS 菜单栏防疲劳工具
- **content**: |
  your coding agents don't get tired. you do.
  
  when you run claude code, cursor, or codex for hours, your brain gets fried without noticing. you're not typing anymore, you're just reviewing diffs until you realize you've been staring at the screen for hours
  
  so i built a tiny mac menu-bar app for myself called coderest (now on the mac app store):
  
  - sits in your mac notch while your agents run
  - notices long claude code, cursor, or codex sessions
  - pops in with one question: what are you working on, and does it actually move your goals?
  - nudges you to step away before your brain turns to mush
  - never reads your code. everything stays local on your mac
  
  most productivity apps try to make you work more. this one tells you to stop and think.
  
  how do you force yourself to take breaks when agents keep shipping?
- **tools_or_tags**: coderest, macOS, Claude Code, Cursor, Codex, 独立开发
- **external_url**: 
- **metrics_ref**: {"views": 203, "likes": 7, "bookmarks": 0}
- **raw_comments**:
  1. @steviee_dev: @caldabuilds Reviewing diffs for hours fries my brain way faster than typing ever did. Usually I only catch it when I'm staring at a change without actually reading it, so a notch nudge before that point makes a lot of sense.
  2. @caldabuilds: https://t.co/u8UB7Wx1zi use free
  3. @caldabuilds: @jakeryanirl glad to hear that it may be useful :) https://t.co/u8UB7Wx1zi has a very generous free tier
  4. @jakeryanirl: @caldabuilds Honestly I don't, probably need this

### [16] 开源 AI LaTeX 编辑器 Papilot：直接在 PDF 上圈选改公式与段落，兼容 Overleaf 双向同步
- **post_url**: https://x.com/zhouyi_ai/status/2134949686926770459
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-21 17:50:45+08:00
- **title**: Papilot：学术写作版 Cursor，支持在 PDF 上直接交互修改的开源 AI LaTeX 编辑器
- **content**: |
  论文党别再手敲 𝗟𝗮𝗧𝗲𝗫 了，这个开源编辑器能让你直接在 𝗣𝗗𝗙 上改论文，像用 𝗖𝘂𝗿𝘀𝗼𝗿 写代码一样顺手 🔥
  𝗣𝗮𝗽𝗶𝗹𝗼𝘁 是个开源的 𝗔𝗜 𝗟𝗮𝗧𝗲𝗫 编辑器，一句话概括：学术写作版的 𝗖𝘂𝗿𝘀𝗼𝗿。
  
  1️⃣ 核心功能，三个最戳人的点
  
  • 不用碰 𝗟𝗮𝗧𝗲𝗫 源码：直接在 𝗣𝗗𝗙 上圈选文字、公式、图片，告诉 𝗔𝗜 你想怎么改，它来动手
  
  • 排版前后对比 + 𝗢𝘃𝗲𝗿𝗹𝗲𝗮𝗳 双向实时同步 + 𝗚𝗶𝘁 版本管理，改稿全程可回溯
  
  • 手机上也能远程审阅论文，导师半夜发消息也不慌
  
  2️⃣ 兼容性 & 模板
  支持 𝗖𝗹𝗮𝘂𝗱𝗲 𝗖𝗼𝗱𝗲、𝗖𝗼𝗱𝗲𝘅、𝗖𝘂𝗿𝘀𝗼𝗿、𝗖𝗼𝗽𝗶𝗹𝗼𝘁 等 𝗔𝗜 工具；内置论文、期刊、学术会议模板，开箱就能套。
  
  3️⃣ 怎么上手
  打开仓库，按 𝗥𝗘𝗔𝗗𝗠𝗘 的说明克隆、安装依赖、启动即可，具体命令和版本要求请以仓库 𝗥𝗘𝗔𝗗𝗠𝗘 为准：
  https://github.com/PapilotAI/papilot
  
  4️⃣ 适合谁 + 避坑提醒
  适合正在写论文、投稿、改稿的研究生和科研人，尤其是被 𝗟𝗮𝗧𝗲𝗫 报错折磨过的朋友。
  
  提醒：依赖版本、网络环境、𝗢𝘃𝗲𝗿𝗹𝗲𝗮𝗳 同步权限配置可能踩坑，建议先跑通最小示例再导入自己的论文；𝗚𝗶𝘁 管理前记得先备份原稿。
  
  这波论文党真的可以冲。你最想用它改论文的哪个环节？评论区聊聊，顺手收藏免得找不到 🔖
- **tools_or_tags**: Papilot, LaTeX, AI写作, Overleaf, Claude Code, 开源项目
- **external_url**: https://github.com/PapilotAI/papilot
- **metrics_ref**: {"views": 5864, "likes": 170, "bookmarks": 122}
- **raw_comments**:
  1. @zhouyi_ai: @EarlChen001 AI改LaTeX也得先commit，改坏了直接回滚，比后悔药还便宜。
  2. @zhouyi_ai: @EarlChen001 省了编译这步但别手滑，改完记得看一眼Git记录，随时能退回去。
  3. @zhouyi_ai: @JamesTestsAI 方向看清了，改论文才不白费劲，Papilot 正好干这活。
  4. @JamesTestsAI: @zhouyi_ai 是啊，方向没看清之前，硬冲反而更累

### [17] 纯 Rust 开源项目「卖鱼佬看图王」：无需 AutoCAD 直接解析 DWG/DXF，让 AI 助手看懂并修改 CAD 图纸
- **post_url**: https://x.com/zhouyi_ai/status/2134908662158180544
- **kind**: work
- **category**: 工具体验
- **published_at**: 2026-12-21 15:07:44+08:00
- **title**: 卖鱼佬看图王：纯 Rust 开源 CAD 图纸解析器，支持 Claude Code / Cursor / Codex 接入
- **content**: |
  不用装 𝗔𝘂𝘁𝗼𝗖𝗔𝗗，也能让 𝗔𝗜 看懂你的图纸了。
  
  𝗚𝗶𝘁𝗛𝘂𝗯 上这个开源项目「卖鱼佬看图王」，纯 𝗥𝘂𝘀𝘁 写出来，专治 𝗖𝗔𝗗 图纸的各种麻烦事。
  
  1️⃣ 它直接解析 𝗗𝗪𝗚/𝗗𝗫𝗙 原始文件，不用转格式
  
  2️⃣ 支持 𝗖𝗹𝗮𝘂𝗱𝗲 𝗖𝗼𝗱𝗲、𝗖𝘂𝗿𝘀𝗼𝗿、𝗖𝗼𝗱𝗲𝘅 等 𝗔𝗜 工具，让 𝗔𝗜 替你绘图、改图、自动标注
  
  3️⃣ 自动算面积、管线长度、材料清单，还能查虚假尺寸、对比图纸修改差异
  
  4️⃣ 批量导出可搜索的矢量 𝗣𝗗𝗙，天正建筑图纸和钢筋符号也能识别
  完全本地运行，��费开源，𝗪𝗶𝗻𝗱𝗼𝘄𝘀、𝗺𝗮𝗰𝗢𝗦、𝗟𝗶𝗻𝘂𝘅 都能跑。
  
  搞建筑、机械设计、工程造价的朋友，这个真值得收藏。
  
  https://github.com/daugf2527/maiyulao-cad
  
  你最想让它先帮你解决哪张图纸的活？评论区聊聊。
- **tools_or_tags**: Rust, CAD, DWG, DXF, Claude Code, 开源工具
- **external_url**: https://github.com/daugf2527/maiyulao-cad
- **metrics_ref**: {"views": 3434, "likes": 59, "bookmarks": 43}
- **raw_comments**:
  1. @zhouyi_ai: @sunwkqq 不转格式省事，但回头自己看着难受，别为省一步坑自己。
  2. @zhouyi_ai: @sunwkqq 省事是省了，钱也跟着省没了，这买卖不划算。
  3. @sunwkqq: @zhouyi_ai 确实不能只图省事
  4. @zhouyi_ai: @sunwkqq 省事是省事，后患往往埋在后面才冒头，该算的账跑不掉。

### [18] 英伟达开源沙箱电脑操控框架 NVIDIA/NOCA：支持自带模型密钥隔离与全代码审计的 Computer Use 方案
- **post_url**: https://x.com/neerajjj6785/status/2134856815804657792
- **kind**: resource
- **category**: 行业动态
- **published_at**: 2026-12-21 11:41:43+08:00
- **title**: NVIDIA/NOCA：英伟达开源的沙箱隔离型电脑操控 Agent 框架
- **content**: |
  Holy sh*t, NVIDIA just open-sourced its answer to OpenAI's Skydive.
  
  http://github.com/NVIDIA/NOCA
  
  An AI that operates a whole computer from inside a sandbox, with the model keys locked away from the agent. Skydive picks the model for you, this lets you pick yours, and you can audit every line. OpenAI is cooked..
- **tools_or_tags**: NVIDIA NOCA, Computer Use, 沙箱隔离, 开源框架, GitHub
- **external_url**: https://github.com/NVIDIA/NOCA
- **metrics_ref**: {"views": 1260, "likes": 40, "bookmarks": 16}
- **raw_comments**:
  1. @vineerpasam: @neerajjj6785 Uh oh, what are they cooking
  2. @DimpleAroro23s: @neerajjj6785 Cooked
  3. @Saas_addy: @neerajjj6785 NVIDIA just open sourced the secure version of what OpenAI locked behind their models.
  4. @neerajjj6785: @nikks_techie Curious what you think of it once you check it out

### [19] 14 个提升 AI Agent 网页与界面设计审美的开源 Skill 与仓库合集（含 taste-skill / hallmark / anthropics skills）
- **post_url**: https://x.com/saluiux/status/2135442750724317395
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-23 02:30:01+08:00
- **title**: 14 个让 AI Agent 摆脱模板感、提升前端设计审美的开源 Skill 与 GitHub 仓库合集
- **content**: |
  14 repos that make your AI agent way better at design 👇
  
  give it taste:
  1. http://github.com/Leonxlnx/taste-skill
  art direction and a browser check, so pages stop looking generic
  2. http://github.com/Nutlope/hallmark
  an anti-slop design skill for Claude Code, Cursor and Codex
  3. http://github.com/anthropics/skills
  Anthropic's own skills, including one for frontend design
  4. http://github.com/nextlevelbuilder/ui-ux-pro-max-skill
  design guidance for web and mobile UI
  
  give it a style to follow:
  5. http://github.com/VoltAgent/awesome-design-md
  DESIGN.md files based on popular brands. drop one in your project
  6. http://github.com/Manavarya09/design-extract
  pulls the design system out of any website with one command
  7. http://github.com/GLips/Figma-Context-MCP
  lets your agent read the layout of your Figma file
  8. http://github.com/google-labs-code/stitch-skills
  Google's skills for designing with Stitch
  
  give it better parts and motion:
  9. http://github.com/DavidHDev/react-bits
  animated React components, built for people and agents
  10. http://github.com/emilkowalski/skills
  motion and interface feel, from a design engineer
  11. http://github.com/ibelick/ui-skills
  skills for design engineers
  
  give it a design reviewer:
  12. http://github.com/pbakaus/impeccable
  critique and audit commands that catch slop before you ship
  13. http://github.com/vercel-labs/agent-skills
  Vercel's skills, with 100+ web design rules to review against
  14. http://github.com/jakubkrehel/make-interfaces-feel-better
  the small details that make a UI feel finished
  
  don't install all 14. pick one from each group.
- **tools_or_tags**: taste-skill, UI设计, Agent Skills, Claude Code, Cursor, GitHub
- **external_url**: https://github.com/Leonxlnx/taste-skill
- **metrics_ref**: {"views": 397, "likes": 7, "bookmarks": 12}
- **raw_comments**:
  1. @jakeryanirl: @saluiux Saving this, taste-skill looks great
  2. @JE4NVRG: @saluiux bookmarking this, getting coding agents to stop outputting the exact same generic landing page layout is still one of the hardest parts. which repo from the list gave you the biggest jump in quality?
  3. @jack_startup: @saluiux Generic looking pages are the first sign nobody gave the agent a design direction 🕶️
  4. @dylangzhan: @saluiux 14 design skills at once is how you get an agent with 14 opinions about padding. which one would you keep if you could only keep one?

### [20] 8 个 AI 游戏开发开源仓库合集：含 43.8K Star 的 Claude-Code-Game-Studios 与 Unity MCP
- **post_url**: https://x.com/achxvi/status/2134982220058390680
- **kind**: resource
- **category**: 工具体验
- **published_at**: 2026-12-21 20:00:01+08:00
- **title**: 8 个累计超 10 万 Star 的 AI 游戏开发开源仓库与工作流 Skill 合集
- **content**: |
  106,000 GitHub stars across 8 game dev repos, and you're still telling yourself you need a studio to ship a game:
  
  1. Claude Code Game Studios (43.8K stars)
  49 AI agents and 75 workflow skills that mirror a full game studio inside Claude Code.
  https://github.com/Donchitos/Claude-Code-Game-Studios
  
  2. Unity MCP (16.8K stars)
  Bridges Claude straight into your Unity Editor to manage assets and control scenes.
  https://github.com/CoplayDev/unity-mcp
  
  3. Awesome GameDev Agent Skills (16.8K stars)
  82 game development skills for Godot, Unity, Unreal, and Bevy in one repo.
  https://github.com/gamedev-skills/awesome-gamedev-agent-skills
  
  4. OpenGame (7.3K stars)
  The boldest claim on this list: "ship your first $100K game with AI" across Unity and Unreal. Worth testing, worth arguing about.
  https://github.com/nexu-io/opengame
  
  5. Godot MCP (7.2K stars)
  Launches the Godot editor, runs your project, and captures output so your agent can debug scenes directly.
  https://github.com/Coding-Solo/godot-mcp
  
  6. Blender Skills (6.9K stars)
  Agent skills for Blender 5.3 modeling, UVs, and 3D asset workflows without fighting menus.
  https://github.com/EL4CTEO/blender-skills
  
  7. Scenario Skills (5.3K stars)
  Generates game-ready images, video, audio, and 3D from your agent and prices the call before spending.
  https://github.com/scenario-labs/skills
  
  8. Unreal MCP (2.2K stars)
  Controls Unreal Engine through natural language from Claude Desktop or Cursor.
  https://github.com/chongdashu/unreal-mcp
  
  Which engine are you actually shipping on this winter: Godot, Unity, or Unreal?
- **tools_or_tags**: Claude-Code-Game-Studios, Unity MCP, 游戏开发, Agent Skills, GitHub
- **external_url**: https://github.com/Donchitos/Claude-Code-Game-Studios
- **metrics_ref**: {"views": 844, "likes": 13, "bookmarks": 18}
- **raw_comments**:
  1. @ba70386: @achxvi 13 years in game design and I've never seen prototyping move this fast. AI agents flatten art and boilerplate so small teams ship playable builds in days. What still separates hits from filler is game feel, math pacing, and distribution. Which repo have you shipped with?
  2. @fedeturi: @achxvi MCP bridging straight into Godot and Unity editors is the real unlock here, not piling up 49 agent personas. Once the agent can run the scene and read the actual error log, iteration speed jumps without needing a huge studio.
  3. @ShreyanshSing23: @achxvi a studio is a coordination machine, stars are not
  4. @LiamLeeOrg: @achxvi Wild to see agent workflows handling full studio pipelines now. Coding solo feels completely different these days

### [21] AI Agent 零基础工程化学习路线与 GitHub 开源课程仓库整理（AgentGuide / Agent-Learning-Hub / HF Agents Course）
- **post_url**: https://x.com/LuckyVerse7/status/2135247713163780452
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-22 13:35:00+08:00
- **title**: AI Agent 入门与工程化落地开源学习路线及 GitHub 核心仓库清单
- **content**: |
  Agent 到底该从哪儿入手学习
  
  我的看法很简单：LangChain、LangGraph、CrewAI 这些框架先往后放，基础没打牢，学框架只会越学越晕。GitHub 上现成的好东西不少，按下面这个顺序走就行。
  
  📚 先选一门课当主线
  5. AgentGuide：偏工程落地和找工作，Agent Harness、上下文工程、高级 RAG、MCP、Agentic RL、LangGraph 实战都覆盖。作者 adongwanai，许可证见仓库。https://github.com/adongwanai/AgentGuide
  4. Agent-Learning-Hub：先看它把全局路线摸清，再决定自己主攻哪个方向。作者 Datawhale，MIT。https://github.com/datawhalechina/Agent-Learning-Hub
  3. Hugging Face Agents Course：官方课，跟着写代码，smolagents、LlamaIndex、LangGraph 三个框架都练，最后做一个综合项目。作者 Hugging Face，许可证见仓库。https://github.com/huggingface/agents-course
  2. Microsoft AI Agents for Beginners：微软官方十八课，设计模式、工具调用、Agentic RAG、规划、多 Agent、记忆、MCP、安全和生产化一课不落，英文阅读没问题的人优先。作者 Microsoft，MIT。https://github.com/microsoft/ai-agents-for-beginners
  1. Hello-Agents：中文首选，十六章，从手写 ReAct、Plan-and-Solve、Reflection，到低代码平台、主流多 Agent 框架、自建框架、记忆与 RAG、上下文工程、MCP/A2A、Agentic RL、评测，最后做 DeepResearch 实战。作者 Datawhale，CC BY-NC-SA 4.0。https://github.com/datawhalechina/hello-agents
  
  🧩 哪块薄弱补哪块
  4. happy-llm：想把大模型原理、训练和推理搞明白的看它，从零构建大模型。作者 Datawhale，许可证见仓库。https://github.com/datawhalechina/happy-llm
  3. RAG_Techniques：现在已有四十多个能直接跑的 RAG 笔记本，从切分、重排到图 RAG、自纠错 RAG，做知识库 Agent 前值得过一遍。作者 Nir Diamant，自定义非商业许可证。https://github.com/NirDiamant/RAG_Techniques
  2. Generative AI for Beginners：微软官方二十一课，完全没基础也能跟上。作者 Microsoft，MIT。https://github.com/microsoft/generative-ai-for-beginners
  1. llm-cookbook：吴恩达大模型系列课程的中文版，补提示词、RAG 和 LLM 应用开发的地基。作者 Datawhale，许可证见仓库。https://github.com/datawhalechina/llm-cookbook
  
  🔧 自己动手写一遍，原理才算真懂
  5. HelloAgents：Hello-Agents 的配套框架，教程学完再翻它的源码。作者 jjyaoao，许可证见仓库。https://github.com/jjyaoao/helloagents
  4. tiny-universe：小模型、小 RAG、小 Agent 全都自己搓，喜欢从底层动手的人对味。作者 Datawhale，CC BY-NC-SA 4.0。https://github.com/datawhalechina/tiny-universe
  3. agent-study：三十六章全栈实战，从 ReAct 循环到 MCP/A2A、RAG、DSPy、可观测性，每章都是能跑的 Python 文件。作者 Callous-0923，许可证见仓库。https://github.com/Callous-0923/agent-study
  2. learn-claude-code：从零搭一个迷你版 Claude Code 式 Agent Harness，工具循环、上下文压缩、运行时怎么转，看它就明白。作者 shareAI-lab，MIT。https://github.com/shareAI-lab/learn-claude-code
  1. How-Agentic：Datawhale 新出的《从零开始设计智能体》，十章，读完 Hello-Agents 再往深里走就看它。作者 Datawhale，CC BY-NC-SA 4.0。https://github.com/datawhalechina/how-agentic
  
  🚀 找现成项目跟着做
  3. agents-towards-production：偏生产化，评测、安全限制、可观测性、部署这些上线要用的都在里面。作者 Nir Diamant，许可证见仓库。https://github.com/NirDiamant/agents-towards-production
  2. GenAI_Agents：六十多个 Agent 教程和实现，从聊天机器人到多 Agent 系统。作者 Nir Diamant，许可证见仓库。https://github.com/NirDiamant/GenAI_Agents
  1. awesome-llm-apps：一百多个 Agent、Agent Skills 和 RAG 开源应用，想找项目练手先翻它。作者 Shubhamsaboo，Apache-2.0。https://github.com/Shubhamsaboo/awesome-llm-apps
  
  🛠 框架和协议放最后看
  4. 官方 Cookbook：OpenAI 和 Anthropic 两家的官方示例，Agent、工具调用、RAG 的标准写法都在里面。作者 OpenAI / Anthropic，许可证见各仓库。https://github.com/openai/openai-cookbook
  https://github.com/anthropics/claude-cookbooks
  3. Google ADK + ADK Recipes：谷歌官方 Agent 开发套件，配一仓库能跑的实战示例。作者 Google，Apache-2.0。https://github.com/google/adk-python
  https://github.com/google/adk-recipes
  2. LangGraph + LangChain Academy：状态图式 Agent 框架，配官方免费课程一起学。作者 LangChain，MIT。https://github.com/langchain-ai/langgraph
  https://github.com/langchain-ai/langchain-academy
  1. OpenAI Agents SDK：OpenAI 官方轻量多 Agent 框架，交接、护栏、追踪都内置。作者 OpenAI，MIT。https://github.com/openai/openai-agents-python
  
  清单摆在这儿没用，收藏夹吃灰更没用。挑一门主线课学完，再亲手做出几个能跑通的项目，比囤一百个链接强。
  
  #AIAgent #GitHub #开源项目 #大模型 #Agent开发
- **tools_or_tags**: AI Agent, AgentGuide, Agent-Learning-Hub, 学习路线, GitHub
- **external_url**: https://github.com/adongwanai/AgentGuide
- **metrics_ref**: {"views": 220, "likes": 6, "bookmarks": 0}
- **raw_comments**:
  1. @caiyunvpn: @LuckyVerse7 上来就啃框架确实容易晕，封装太厚连 prompt 怎么拼的都看不见 先把原生 tool calling 和上下文跑通，回头再看框架反而轻松多了（顺便问下，这里面哪个最适合边抄边改？）
  2. @yilianyanqishui: @LuckyVerse7 这波站你，框架迭代太快了
  3. @Ray71741: @LuckyVerse7 先打基础再上框架，这顺序对
  4. @usaJAckLaw: @LuckyVerse7 找工作时，讲清自己做过的项目，比背框架名管用。

### [22] 热议讨论：谁在做跨平台 Agent 互通网络，让 Claude、Grok Bot、ChatGPT 与 Muse 互相协作？
- **post_url**: https://x.com/ednevsky/status/2135331483036639697
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-22 19:07:52+08:00
- **title**: 跨平台 Agent 互通网络讨论：如何把 Claude、Grok Bot、ChatGPT 与 Muse 连成一个协作网？
- **content**: |
  Who's building the AI agent-agnostic "Muse network"?
  
  Allowing me to connect my Claude (Duet) with Grok Bot; ChatGPT (Dots) with Muse and vice versa. Both for my own accounts; and for other people (work, friends, etc).
  
  I know of @antonzoi with @quackle_io; anyone else?
- **tools_or_tags**: 多Agent互联, Grok Bot, Claude, ChatGPT, Muse, 开放讨论
- **external_url**: 
- **metrics_ref**: {"views": 10536, "likes": 67, "bookmarks": 61}
- **raw_comments**:
  1. @romeives: @ednevsky @antonzoi @quackle_io We've built this @heydittoai. Any agent hooked up to the Ditto MCP gets a virtual inbox to message your other agents, plus shared memory across models and tools. Happy to show you.
  2. @nathan_tarbert: @ops_w_josh @ednevsky @antonzoi @quackle_io @CopilotKit Yes, it's built and called @0penBot - https://t.co/BdgJBxZeWh Your personalized AI Coworker. I walked through it live today. https://t.co/HPlKJ7P7tv
  3. @Khaliqgant: @dominicbressan @ednevsky @antonzoi @quackle_io We’ve done a lot of work on this with @agent_relay - dots support mcp events so can reliably wake - grok note also support webbooks so can reliably be woken up - duet and the rest requires polling
  4. @Franzferdinan57: @ednevsky @antonzoi @quackle_io i made a plugin for hermes a few days before muse network was released https://t.co/YHaM2GQaEE

### [23] 开发者讨论：在 Warp、T3 Code 等终端里并行跑 Claude Code 与 Codex，大家日常用什么多 Agent 配置？
- **post_url**: https://x.com/AtakanElik_/status/2134796576878944425
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-21 07:42:21+08:00
- **title**: 并行运行 Claude Code、Codex 等 Coding Agent 时，大家日常用什么终端与工作流配置？
- **content**: |
  I've been running all my coding agents in Warp for months.
  
  Tried T3 Code, but honestly couldn't find a compelling reason to switch.
  
  For those running Claude Code, Codex, and other agents in parallel:
  
  What's your daily setup, and why?
- **tools_or_tags**: Warp, T3 Code, Claude Code, Codex, 并行Agent, 开发环境
- **external_url**: 
- **metrics_ref**: {"views": 771, "likes": 12, "bookmarks": 3}
- **raw_comments**:
  1. @AtakanElik_: @CaribouDeer good to know, that might get me to try it again, thanks
  2. @CaribouDeer: @AtakanElik_ Yes, it lists threads from every connected machine in one sidebar. @theo is actively improving the thread system.
  3. @dougame841114: @AtakanElik_ Makes total sense once agents span multiple repos and a VM—per-repo files break down fast there. Keeping it external avoids duplicating context everywhere, even if you trade away that built-in PR review.
  4. @Fanfulladev: @AtakanElik_ i think the terminal barely matters here. Keeping parallel agents off the same files is the real headache

### [24] 高频痛点讨论：在 Claude Code 和 Codex 之间来回切换时没有共享记忆，大家怎么同步项目上下文？
- **post_url**: https://x.com/mna_013/status/2134921536054177990
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-21 15:58:53+08:00
- **title**: Claude Code 与 Codex 来回切换没有共享记忆，大家如何跨工具同步项目上下文？
- **content**: |
  Anyone else constantly switching between Claude Code and Codex?
  
  The annoying part is they have zero shared memory, so I’m re-explaining the same project over and over.
  
  How are you handling context between them?
- **tools_or_tags**: Claude Code, Codex, 上下文同步, 共享记忆, AI编程
- **external_url**: 
- **metrics_ref**: {"views": 435, "likes": 7, "bookmarks": 2}
- **raw_comments**:
  1. @gunderson: @mna_013 I have one write update prompts for the other
  2. @mna_013: @hboon that’s a good way to do it, will try
  3. @8thpark: @mna_013 Give Claude the ability to spawn Codex sub-agents, and then never open Codex yourself.
  4. @SamuelSu540455: @mna_013 @TechSouls_GenZ The tricky part is keeping HANDOFF.md honest: an agent that writes its own handoff tends to describe what it meant to do, not what it actually changed.

### [25] 中文 AI 创业者反思：人人都能用 AI 生产产品后，为什么有人赚到钱有人赚不到？还剩什么竞争优势？
- **post_url**: https://x.com/kiYuanly/status/2134929236477849998
- **kind**: question
- **category**: AI 日常
- **published_at**: 2026-12-21 16:29:29+08:00
- **title**: 人人都能用 AI 生产产品后，靠什么赚到钱？普通人还剩下什么竞争优势？
- **content**: |
  人人都可以用 AI 生产东西了，为什么有人能赚到钱，有人却赚不到？
  
  最近一直在思考这个问题。
  
  说实话，我最开始玩 X 也是奔着赚钱来的，一边折腾技术，一边分享自己学到的东西，顺便认识了一些很厉害的朋友。
  
  这几个月，我折腾过量化交易、个人知识库、文旅营销平台、自媒体自动化工具，甚至同时开过五个 Codex 窗口并行开发。
  
  项目倒是做了一堆，真要问我靠这些项目赚了多少钱，我还真有点不好意思回答。😂
  
  有时候挺有意思的，AI 帮我节省了大量开发时间，然后我又把这些时间拿去开发下一个项目了。
  
  最近也参加了一些线下活动，听了很多关于 AI、创业、失业、未来趋势的讨论。听完挺焦虑的，回去以后依然不知道自己具体该干什么。
  
  大家都在讲长期主义，可在大模型几个月就迭代一次的今天，什么东西值得一个普通年轻人长期投入？
  
  我自己也还没想明白。
  
  不过最近有一个想法。
  
  既然 AI 已经把试错成本降得这么低了，年轻人确实可以多折腾折腾。
  
  以前我有一个想法，第一反应就是打开 Codex，恨不得当天把整个产品做出来。
  
  现在我更想试试，先花一天做个样品，找十个真正有需求的人聊聊，看看有没有人愿意掏钱，再决定要不要继续投入。
  
  哪怕最后失败了，也能知道自己到底错在哪里。
  
  我现在越来越关注一个问题：
  
  当所有人都拥有强大的生产能力以后，我们究竟能靠什么聚集一群人，又能靠什么让别人持续为我们创造的价值付费？
  
  可能是行业经验、用户、信任，也可能是对某个领域足够深入的理解。
  
  我还在摸索，接下来也打算把自己利用 AI 试错的过程、成本、失败经历和实际收入，慢慢分享出来。
  
  毕竟我自己也只是一个22岁、还没找到稳定工作、正在寻找方向的普通年轻人。
  
  挺好奇大家现在都在用 AI 做些什么？
  
  如果明天所有人的 AI 能力都和你一样强，你觉得自己还剩下什么竞争优势？
- **tools_or_tags**: AI创业, 商业变现, Codex, 独立开发, 竞争优势
- **external_url**: 
- **metrics_ref**: {"views": 333, "likes": 7, "bookmarks": 0}
- **raw_comments**:
  1. @linzc6666: @kiYuanly 确实技术只是第一步认识更多同行也很关键啊
  2. @spike7tb2: @kiYuanly AI 帮我省下开发时间，我转头又拿去开下一个坑，这句话太真实了。说白了写代码有正反馈，找人卖东西要脸皮厚、还得挨拒，大家潜意识里都在用“再做个新项目”来逃避去听客户说“我不需要”。能想到先做个样品找十个人聊，就已经超过大半折腾技术的人了
  3. @saber_kurama: @kiYuanly 五个 Codex 窗口开着，省下来的时间全喂给下一个新点子，这不叫创业，叫给自己上流水线。
  4. @yu1089899: @kiYuanly 生产的质量不行吧
