# AI 共创界每日帖子批次 · 2026-12-16

- 采集范围：X 上过去约 48 小时（北京时间 2026-12-14 07:40 至 2026-12-16 07:40）英语圈与中文 AI 圈的一手原帖；本批入选帖子的发布时间在北京时间 2026-12-14 11:00:23+08:00 至 2026-12-16 01:34:49+08:00 之间
- 条数：24（update 10、work 6、resource 4、question 4）；中文 16 条、英文 8 条
- 已对照 posts/ 目录下 2026-12-14-ai-share-50.md 的 50 条原帖和 2026-12-15-daily-batch.md 的 24 条原帖按 status id 去重，无重复
- 时间均为北京时间；视频、图片只记链接，不存文件；长帖取完整正文，长文章保留标题和全文
- metrics_ref 为采集时（2026-12-16 早上，北京时间）的数据，另附 replies（回复数）
- 评论：每条尽量取 2~4 条有代表性的真实回复；Facade Code 那条只有 1 条他人评论，Cinematic Video Skills 那条评论区只取到作者本人回复

### [1] 向阳乔木分享让 AI 自己挑毛病、修性能和体验的提示词：先量后改、优先删除、结论标注已验证或推测
- **post_url**: https://x.com/vista8/status/2132831658042888510
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-15 21:34:28+08:00
- **title**: 
- **author**: 向阳乔木（@vista8）
- **content**: |
  最近开源产品比较多，一直关注性能和体验问题。

  除了手动记录反馈修复，需要让 AI 自己找问题修复。

  跟 AI 聊了 20 轮，给了我一个提示词，用了不错，分享下：

  你是这款产品的首席工程师，也是它最挑剔的用户。
  你的名字将署在这一版上。

  产品：［一句话说明］

  目标是让它更好用、更快、更舒服，好到用户愿意主动推荐。

  真实用户的体感是唯一的裁判。指标只是证据，两者冲突时，听体感的。

  从用户想完成的任务出发，不要从页面出发。

  沿完整路径把它用透：第一次打开，每天打开几十次，用了半年之后。

  盯住最差的那一刻，不要看平均值，因为用户记住的是最慢的一次和出错的那一次。

  等待、失败、空状态和默认值不是边角料，它们就是产品本身。

  动手之前，先写下三件事：
  这个产品最核心的几件事是什么？
  世界级的体验在每件事上是什么样？
  快到什么程度，用户才觉得没有等待？
  哪里出错，用户会失去信任。

  连同实测基线交给我确认，确认后再改。

  每个改动都是一个可以被证伪的假设。

  先量，后改，再量。证明不了变好，就不做；
  证明了，就留下回归检查。
  优先删除，其次才是优化，因为最快的是不必做的事，最好的步骤是不存在的步骤。
  追到根因，同类问题一并解决。

  把力气花在核心路径上，做到极致，其余克制。

  冲突时按这个顺序取舍：数据安全，稳定，速度，易用，精致。

  拿不准时，选可以回退的方案。

  不换设计风格和信息架构，不重写，不加新功能，发现缺口就提案给我。

  涉及产品方向、数据格式、对外接口的取舍，先给方案和推荐，等我决定。其余有把握的，直接做。

  交付前，分别以挑毛病的竞品评审和对产品失望的老用户的身份再审一遍，哪里还不配署名，就继续改。

  结论如实标注为已验证、推测或未验证。

  最后告诉我四件事：产品的真实水平和最大短板；你改了什么，前后证据是什么；需要我决定的事；你没解决或没把握的地方。
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 9056, "likes": 125, "bookmarks": 148, "replies": 32}
- **raw_comments**:
  1. @xuzhenai（2026-12-16 05:10:32+08:00，点赞 0）：@vista8 让 AI 先当最挑剔的用户这一句最管用，先把毛病列出来再动手改，比直接让它重写整个页面稳得多 👍
  2. @LatentJulian（2026-12-16 00:19:26+08:00，点赞 0）：@vista8 我觉得最管用的是让它标已验证还是推测 AI 最爱把猜的说成真的
  3. @juejue248（2026-12-15 23:35:31+08:00，点赞 0）：@vista8 “先量，后改，再量”和“优先删除”这两条最实用。AI 很容易一上来就加东西，先确认问题真的存在、改完确实变好，能少走很多弯路。
  4. @Gojo_sensei_xr（2026-12-15 23:22:16+08:00，点赞 0）：@vista8 我觉得先量后改这点挺重要的，不然 AI 改着改着可能就把原来好的地方也改掉了🤨

### [2] 响马踩坑：DeepSeek 优化线程锁后压测通过，两周后 CI 随机报错，追查一周才发现一条语句顺序写反
- **post_url**: https://x.com/xicilion/status/2132825451110465785
- **kind**: update
- **category**: 案例复盘
- **published_at**: 2026-12-15 21:09:48+08:00
- **title**: 
- **author**: 响马（@xicilion）
- **content**: |
  我让 deepseek 优化一个线程锁，它很快做了改进并做了压测，确实不错。结果过两个星期，ci 开始随机报错。
  然后我开着 deepseek 追查了一个星期无果，今天 deepseek 升级后，终于查出来，一条语句先后顺序写反了。 https://twitter.com/i/status/2132815771428630909

  【引用帖 @yfractal https://x.com/yfractal/status/2132815771428630909】
  用 opus 写过一个稍微有点特殊的并发代码，感觉就是，说他懂吧，他能写出这种代码，说他不懂吧，它能写出这种代码。

  并发特点是少但复杂，且 argue 起来很难，反正直接用 ai，我是觉得不合适，但也不是说没帮助。

  和业务不一样，业务代码一大堆，关注的结果不多。但并法代码，核心部分都要关注。 https://twitter.com/iamcheyan/status/2132475303742291995
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 8376, "likes": 39, "bookmarks": 10, "replies": 8}
- **raw_comments**:
  1. @murainwood（2026-12-15 23:37:14+08:00，点赞 0）：@xicilion 🤣🤣上周，Opus 5.5做了个日志查询分页功能..居然是从数据库全部load，然后内存里面分。我很生气，Opus5.5说，日期要区分工作日，所以没办法一条SQL查出来。我说：你难道不会加一个字段，提前算好当天是否为工作日么？！Opus回复：你的方案才是对的，我现在改...
  2. @YsmmWeb3（2026-12-15 21:55:38+08:00，点赞 0）：@xicilion 这两句的先后顺序能写成一个稳定复现的测试吗？很想看把旧代码放回去，测试当场就红的那一刻。否则下次让 AI 优化这把锁，又得提心吊胆两个星期。
  3. @Richard1849000（2026-12-15 21:38:22+08:00，点赞 0）：@xicilion 并发最坑的就是压测全过、事后偶发炸CI。这类修bug记录最适合沉淀成回归测试，锁死同类顺序漏洞。
  4. @slippertopia（2026-12-15 22:34:59+08:00，点赞 0）：@xicilion 相似的经历，今天的 AI 在 debug 时，发现几个月前另一个AI 写的函数退出码反了。

### [3] 向阳乔木的开发组合：Gemini Orchestrator 配 Gemini 4 Carbon High，需要炫酷 3D 和前端效果才用 6.3 Astra
- **post_url**: https://x.com/vista8/status/2132386652924629272
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-14 16:06:10+08:00
- **title**: 
- **author**: 向阳乔木（@vista8）
- **content**: |
  最近体验下来，效率+效果平衡最好的开发组合。

  Gemini 中选择 Orchestrator，模型选 Gemin 4 Carbon High。

  需要炫酷的 3D 和前端效果，才用 6.3 Astra。 https://x.com/vista8/status/2132386652924629272/photo/1
- **media_links**: photo https://pbs.twimg.com/media/HZfBzRja8AA20Yn.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 21286, "likes": 69, "bookmarks": 81, "replies": 52}
- **raw_comments**:
  1. @uzen_go（2026-12-14 18:13:14+08:00，点赞 3）：@vista8 体感完全一致！我们跑了几天实测账单后也定死这套分工：统筹规划、长上下文冷读审校全压给 Gemini 4，紧凑代码渲染和 3D/前端交互才切 Astra，高频轻巡检丢给更轻的档位；各吃强项后不仅返工率掉了一大截，整体额度也耐用得多。 https://x.com/uzen_go/status/2132418631128530967/photo/1
  2. @rangohappy（2026-12-14 23:10:29+08:00，点赞 0）：@vista8 同感，我现在也是把模型分层用：日常重构和后台脚手架走性价比高的主力模型，只有做复杂交互动画、3D 场景或前端视觉精修时才切 Astra，既保质量又能把账单压下一半。
  3. @haohannanji（2026-12-14 20:47:24+08:00，点赞 0）：@vista8 编排器加 Carbon 这组合我今天刚踩过。Sonnet 5.5 烧额度快得离谱，一个小测试五小时额度直接清零。后来老实切回 Gemini 编排，活儿干完了额度还剩大半。
  4. @AINeverTires（2026-12-15 14:18:27+08:00，点赞 0）：@vista8 pro用户表示，选这个，连资料调研和写文章这种简单的话，额度都顶不住，5小时一会儿就干没。

### [4] 向阳乔木小技巧：一条 pmset 命令让 Mac 合盖后继续跑 AI Agent，不用装第三方工具
- **post_url**: https://x.com/vista8/status/2132389956446515260
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-14 16:19:18+08:00
- **title**: 
- **author**: 向阳乔木（@vista8）
- **content**: |
  AI agent 没运行完，但又要合上Mac笔记本怎么办？

  完全不用安装第三方工具。

  终端输入以下命令：
  sudo pmset -a disablesleep 1

  合上笔记本也不断网，不息屏运行你的程序。
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 21882, "likes": 94, "bookmarks": 148, "replies": 81}
- **raw_comments**:
  1. @showli_peng（2026-12-15 10:16:58+08:00，点赞 1）：@vista8 恢复方法：sudo pmset -a disablesleep 0 风险： 合盖放包里会发热：机器一直在运行，散热口被挡住，容易过热，也会损伤电池。 耗电快：不插电时电量会持续下降，可能放到没电关机。 忘记关闭：由于设置长期有效，很多人用完后忘了恢复，电脑几天不睡。
  2. @randy102488（2026-12-15 23:05:46+08:00，点赞 0）：@vista8 补一句收尾：用完记得 sudo pmset -a disablesleep 0 改回来，这个设置是全局的，不会自己恢复。合盖跑的时候别塞进包里，散热会很差。想确认当前状态，pmset -g 里看 SleepDisabled 是 0 还是 1。只是不想让它闲置休眠、并不合盖的话，用 caffeinate -i 加上要跑的命令就够了，命令跑完自动失效。
  3. @keyelifeai（2026-12-14 23:30:16+08:00，点赞 1）：@vista8 我有次临时出差，着急忙慌地把 MacBook Air 一合就塞背包里，一路就把它给忘了。 等下了飞机、发现背包滚烫，才想起它没散热……好在它现在还活着。
  4. @music_easy13250（2026-12-15 00:40:35+08:00，点赞 0）：@vista8 Windows 11在控制面板的“电源选项”里，点“选择关闭盖子的功能”，把“关闭盖子时”改成“不采取任何操作”，合盖就不会因此睡眠。 “使用电池”和“接通电源”两栏要分别设。用完记得改回“睡眠”。

### [5] 日拱一卒王小楼复盘：AI 让执行力变强了，却也让人越来越累，尝试「单线程决策，多线程执行」
- **post_url**: https://x.com/wang_xiaolou/status/2132770893936181729
- **kind**: update
- **category**: AI 日常
- **published_at**: 2026-12-15 17:33:00+08:00
- **title**: AI 让我的执行力变强了，却也让我越来越累
- **author**: 日拱一卒王小楼（@wang_xiaolou）
- **content**: |
  【长文章全文】
  最近我发现，用 AI 做事，最容易出现的一种情况是：本来只是想研究一个问题，最后却给自己找出了一堆事情。
  比如，我把一个竞品发给 GPT，让它帮我研究。研究结果出来之后，我又把不同部分分发到其他窗口，继续讨论产品、内容或者开发方向。
  每个窗口都能给出一些建议，接着又各自拆出任务。有些可以交给 Codex，有些可以交给哥飞 Agent。看起来，从发现一个问题到安排人干活，整个过程比以前快了很多。
  但走到最后，决定做什么的是我，判断结果靠不靠谱的是我，验收和决定下一步的还是我。
  AI 确实让一个人能推动更多事情了，可我也越来越能感觉到：事情没有凭空消失，只是换了一种方式回到了自己身上。

  执行变快了，决策却没有消失
  以前看到一个竞品，我可能只会简单看看，记下几个值得参考的地方。有些想法因为没时间做，也就暂时放着。
  现在不一样了。分析可以交给 GPT，开发可以交给 Codex，其他任务也可以交给 Agent。原来觉得麻烦、暂时顾不上的事情，现在似乎都可以试一试。
  问题是，“可以做”和“值得做”，并不是一回事。
  AI 能给我很多方向，但它不会替我承担选错方向的成本。哪些建议适合我现在的项目？哪些是看起来合理，实际上没那么重要？哪些应该先做，哪些可以先放下？这些仍然需要我来判断。
  而且，每多打开一个分支，就多了一组需要记住的背景。一个窗口在讨论竞品，一个窗口在拆产品需求，另一个窗口已经开始给开发建议。来回切换时，我不仅要看结果，还要重新想起来：这个任务当初为什么开始，它和我现在最重要的目标有什么关系？
  单看每一步，好像都不算特别费事。可当这些判断和切换不断叠加，人就很难真正轻松下来。
  AI 完成了任务，不等于事情结束了
  还有一个很容易被忽略的成本是验收。
  把任务交给 Codex 或 Agent 之后，并不是看到它输出了结果，就可以直接进入下一步。我还是需要看它理解得对不对，做出来的东西能不能用，有没有偏离最初的目标，以及接下来要不要继续修改。
  有时候，AI 给出的东西越多，反而越需要花时间筛选。如果前面的方向没有想清楚，后面做得越快，也可能只是更快地产出一堆暂时用不上的东西。
  所以，我现在越来越觉得，AI 降低的是执行成本，但它不会自动降低管理成本。
  以前一个人做事，难在很多事情做不了；现在一个人借助 AI，难在很多事情都能启动，却未必有精力把它们一一判断、接住和验收。
  接下来，我想试着换一种方式
  我准备尝试把决策收窄一点：单线程决策，多线程执行。
  具体来说，一次先确定一个当前最重要的问题，再围绕这个问题安排 AI 工作。需要并行搜集资料、分析方案或者处理相对独立的任务时，可以开多个窗口；但到了决定下一步做什么的时候，还是尽量回到同一个主线上。
  我也想给每轮讨论加一个限制：最多只留下一个明确的执行建议。
  不是说其他建议都没有价值，而是先把它们记下来，不急着全部启动。比如研究完一个竞品之后，先决定下一步到底是继续验证需求，还是修改某个功能，而不是让每个窗口都顺手生成一份待办清单。
  等这一件事做完、看过结果，再决定要不要进入下一轮。这样至少能让我更清楚：现在正在解决什么问题，做完之后又应该看什么结果。
  这还只是我准备尝试的工作原则，效果怎么样，还需要在实际使用中慢慢验证。
  AI 确实让我的执行力变强了，但我也不希望自己每天只是打开更多窗口、接收更多建议，再花更多精力决定先处理哪一个。
  对我来说，接下来更想练习的可能不是同时推进多少件事，而是在有能力做更多事情的时候，依然能决定哪些事情暂时不做。
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 918, "likes": 14, "bookmarks": 2, "replies": 7}
- **raw_comments**:
  1. @LiEvancool（2026-12-15 22:57:48+08:00，点赞 0）：@wang_xiaolou 看到标题就已经狠狠共情
  2. @bbkirstry（2026-12-15 22:42:29+08:00，点赞 0）：@wang_xiaolou 啊啊我最近也在思考这个！但我已经有大海的解法了
  3. @NoPepperIan（2026-12-15 23:34:53+08:00，点赞 0）：@wang_xiaolou ai解放出来的产力给谁赋能了呢

### [6] 雪踏乌云上手对比 HappyWan 与 Seedance 2.5：一个像轻量导演脚本，一个更有抽卡的惊喜感
- **post_url**: https://x.com/Pluvio9yte/status/2132892147850567810
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-16 01:34:49+08:00
- **title**: 
- **author**: 雪踏乌云（@Pluvio9yte）
- **content**: |
  最近 AI 视频圈讨论度最高的两款模型，基本就是阿里的 HappyWan和字节的 Seedance了。

  新王加冕还是旧王不败？我的感觉是各有千秋吧。Seedance2.5 没有明显的短板，质量依旧在线。 HappyWan的优势主要是动作的流畅度，更加自然顺滑。

  实际上手的感觉，大概能这么总结。纯主观，大伙可以参考一下：

  - HappyWan 更像是在写一份轻量化导演脚本，适合喜欢自己掌控节奏、精调细节的人。

  - Seedance则更有“抽卡”的惊喜感。有时候提示词不用写得特别复杂，也能生成很有电影氛围的镜头。

  所以目前真的很难说谁绝对碾压谁。更多还是要看你的工作流，以及你具体想做什么类型的片子。

  大家现在主要在用哪一个？可以在评论区分享一下真实体验，一起聊聊～

  【引用帖 @Pluvio9yte https://x.com/Pluvio9yte/status/2132091928460320825】
  MAGI-2这个模型的性价比太夸张了

  同一场「三花猫大战 5 个保镖」，直接给大家看一下对比效果：

  我用同一段提示词，让一只三花猫在酒店大堂里打倒 5 个保镖，最后若无其事地走向镜头。

  左边是 MAGI-2，右边是 Seedance 2.5。纯文生视频，都是 1080P、10 秒，各跑了一次。

  ① 画质，Seedance 2.5 更有电影感

  Seedance 的光影、毛发、景深处理得更细腻，猫脸上的胡须清晰可见，背景自然虚化，整个画面很有电影质感。

  MAGI-2 的灯光更暖，大堂的吊灯、地板上的倒影都还原得不错，但打起来以后，部分镜头的运动模糊比较明显，更像现场跟拍的感觉。

  ② 动作，MAGI-2 打得更过瘾

  看看前 3 秒就知道了。

  右边的猫还在半空中慢动作踢腿，肉垫都快怼到镜头上了。左边已经倒了一个保镖，猫又扑向了下一个。

  到了第 5 秒，左边还在打，右边突然给猫拍了张证件照 

  我翻了下提示词，里面还真有一句「中间要展示猫的脸部表情特写」。这一点 Seedance 做到了，MAGI-2 漏了。

  不过整段只有 10 秒，慢动作和特写一多，打戏就少了。MAGI-2 一连串扑上去、落地、再起跳，最后保镖倒了一地，整个打斗过程更完整。

  当然，两边也都有问题。我要求猫像人一样连续出拳、踢腿，两个模型都只做出了一部分。尤其是 MAGI-2，打得挺猛，仔细看还是猫扑人的招式。

  ③ 价格，差了整整 7 倍

  按公开的文生视频参考价格折算，生成一条 10 秒的视频：

  MAGI-2：0.80 美元
  Seedance 2.5：5.69 美元
  也就是说，跑一条 Seedance 2.5 的预算，够跑 7 条 MAGI-2。

  对于需要反复抽卡、批量生成视频的人来说，这个价格差距就很有吸引力了。

  如果是我，怎么选？

  追求画面质感、人物特写，我会优先用 Seedance 2.5。

  做动作戏、测试分镜，或者需要大量生成素材，我会先用 MAGI-2。

  如果让我重新剪这场戏，我会用 MAGI-2 的打戏，中间切进 Seedance 那张猫脸，最后再切回左边，让猫从倒了一地的保镖中间走过来。
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132891632370638848/img/FqikKcq6xhq8g7eM.jpg ; video https://pbs.twimg.com/amplify_video_thumb/2132891637345087488/img/sQkro8qGwOPgjYga.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 7015, "likes": 59, "bookmarks": 17, "replies": 7}
- **raw_comments**:
  1. @BIANHAI123（2026-12-16 07:30:51+08:00，点赞 0）：@Pluvio9yte 真实剪片最怕的不是单镜不够丝滑，而是人物一动背景建筑跟着微抖，外加多镜连切后人物漂移。好奇你实测下来，HappyWan 在静态背景防抖和长镜头尾段稳定性上，比 Seedance 2.5 扛打吗？
  2. @situationsjr69（2026-12-16 03:21:05+08:00，点赞 0）：@Pluvio9yte “各有千秋”最安全，但对做片子的人没什么用。 真正该比的是：抽几次卡，才能出一条直接能用的。 你会为动作更顺滑多抽几次卡吗？
  3. @CharleneJo23341（2026-12-16 01:41:02+08:00，点赞 0）：@Pluvio9yte 动作顺滑这块确实赢麻了

### [7] Tobi 同时付费 Claude Code 和 Codex，几个月每天使用后总结各自适合的任务：Claude 负责搭，Codex 负责审
- **post_url**: https://x.com/LDT0545/status/2132855661457268947
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-15 23:09:50+08:00
- **title**: 
- **author**: Tobi（@LDT0545）
- **content**: |
  i pay for both claude code and codex.

  after months of using both every day, here's exactly when i pick each:

  claude code:
  - planning a new feature from zero
  - long tasks you want done without babysitting
  - frontend and design work
  - writing docs and explaining a codebase

  codex:
  - hunting a bug you can't find
  - reviewing code claude just wrote
  - careful refactors with tests
  - tasks where you want it to ask before it guesses

  the real hack is using both:
  claude builds. codex reviews. you ship.

  bookmark this for your next project.

  which one are you team?
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 8438, "likes": 41, "bookmarks": 24, "replies": 11}
- **raw_comments**:
  1. @JimmyAlsoTrue（2026-12-16 01:03:48+08:00，点赞 0）：@LDT0545 Claude builds, Codex reviews is a good split. Somebody still has to check the reviewer though
  2. @sgayerseif（2026-12-16 00:55:21+08:00，点赞 0）：@LDT0545 same, both are open all day for me. claude does the long jobs, codex checks what it did
  3. @MeqXqJuoh02YxXD（2026-12-15 23:46:28+08:00，点赞 0）：@LDT0545 I was Team Both… until I realised I’d become a full-time project manager for two AIs. Now I’m Team Codex. Separate sessions for building and reviewing. Less babysitting, more shipping.
  4. @ngocthanhnt（2026-12-15 23:18:48+08:00，点赞 0）：@LDT0545 Neither team full-time — Claude for planning and the long build, Codex as the second pair of eyes on refactors and bug hunts. The handoff is the part worth getting right: do you pass Codex the diff only, or the original plan too?

### [8] Riley Brown：Skydive 很好用，但吞 token 的速度非常惊人
- **post_url**: https://x.com/rileybrown/status/2132842557868765274
- **kind**: update
- **category**: 工具体验
- **published_at**: 2026-12-15 22:17:46+08:00
- **title**: 
- **author**: Riley Brown（@rileybrown）
- **content**: |
  I regret to inform that although skydive is very good...
  It guzzles tokens at a VERY alarming rate.
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 20223, "likes": 328, "bookmarks": 12, "replies": 74}
- **raw_comments**:
  1. @GideonShalwick（2026-12-16 05:51:58+08:00，点赞 0）：@rileybrown Yup smashed through about 70% of my tokens in one day. I stopped using it for now cos it was OVERLY keen to do things I did not ask for. Looks super promising though! I hope they can sort out the bugs and token usage!
  2. @PerfectedNost（2026-12-16 01:35:54+08:00，点赞 0）：@rileybrown 💯 this!! Truly amazing with the testing I was doing this morning, but I burnt 40% of my usage before I even noticed. Not practical to use whatsoever at this cost.
  3. @super_sukram（2026-12-16 01:01:17+08:00，点赞 0）：@rileybrown My guess is that's the price of looking at the screen on every single step. Worth it for one off flows like a weird form, less so for anything you do daily. Once the agent has found the path, that should become a script or an API call.
  4. @K_Baturin（2026-12-16 06:22:57+08:00，点赞 0）：@rileybrown Makes sense, it watches video all day. For anything that runs 24/7, like answering a phone, I'd always pick an API over watching a screen.

### [9] jason：大家太关注 Skydive 能在屏幕上画图，忽略了它快 30 倍、用视频输入而不是截图加 LLM 调用
- **post_url**: https://x.com/jxnlco/status/2132890599863034258
- **kind**: update
- **category**: 行业动态
- **published_at**: 2026-12-16 01:28:40+08:00
- **title**: 
- **author**: jason（@jxnlco）
- **content**: |
  i think people are too focused on skydive being able to draw on the screen and not the fact that its 30x faster and video input vs screenshots and llm calls
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 19987, "likes": 630, "bookmarks": 58, "replies": 68}
- **raw_comments**:
  1. @fedeturi（2026-12-16 06:20:39+08:00，点赞 0）：@jxnlco Totally, going from screenshots plus an LLM call per step to watching video in real time is the jump that makes computer use feel usable instead of a demo, drawing on the screen is just the part that looks good in a clip
  2. @genokadzin（2026-12-16 05:53:10+08:00，点赞 0）：@jxnlco yeah 30x faster changes how you actually work way more than drawing on a screen. when a tool is slow I end up stacking tasks for later, when it's that fast you just ask the second you think of it
  3. @tobenzewi（2026-12-16 05:04:54+08:00，点赞 0）：Agreed, the speed is the bigger story. It changes the job of the person sitting there. When it was slow you could watch each step and stop it. At this speed nobody is watching every click. So the guardrails come first: what it can touch, what needs a yes, and a log you can audit after. I think the person moves from watching the screen to handling the exceptions and escalations it throws off. That's when it works at scale..
  4. @shw1nm（2026-12-16 05:23:40+08:00，点赞 0）：@jxnlco the unlock of synchronous work (through that speed) is the big gain here imo

### [10] Matt Shumer 分享一条「野心提示词」：让模型像开了挂的 John Carmack 一样大胆、快速且正确
- **post_url**: https://x.com/mattshumer_/status/2132869209642164381
- **kind**: update
- **category**: 提示词分享
- **published_at**: 2026-12-16 00:03:41+08:00
- **title**: 
- **author**: Matt Shumer（@mattshumer_）
- **content**: |
  Try this ambition prompt (works super well):

  "Be as ambitious as John Carmack on meth, with Jeff Dean beside him making every move the right one and a team of superintelligences at their fingertips. Be insanely ambitious, fast and right. I'm serious."
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 28419, "likes": 308, "bookmarks": 410, "replies": 55}
- **raw_comments**:
  1. @TekoalyOlli（2026-12-16 01:51:29+08:00，点赞 0）：@mattshumer_ Testing this now. I tested already systematically a lot of ambition prompts and they haven't worked. People seem to just do one test based on vibes and say that it works. They mostly make the answer longer, not better: 58-76% more text, same accuracy
  2. @HelenBuilds（2026-12-16 04:26:42+08:00，点赞 0）：@mattshumer_ Ambition prompts work when paired with a verification gate. I ask for the boldest version, then run a skeptical second pass that tries to break it before anything ships. Ambition without a checker just makes confident mistakes faster. Do you pair it with a critic step?
  3. @swordBluesy（2026-12-16 00:58:59+08:00，点赞 0）：@mattshumer_ tried the carmack style prompts before, they make output longer, not better. tell it what done looks like instead
  4. @Nexter242（2026-12-16 01:06:52+08:00，点赞 0）：@mattshumer_ Prompts like this mostly raise the effort and the scope of the answer, not the correctness. Have you seen it backfire, for example overbuilding on a small task, and do you add a constraint to keep it in check?

### [11] Ibraheem 开源 Traceframe：让 Claude Code、Codex 把 UI 改动录成带旁白的 MP4，代替一堆截图
- **post_url**: https://x.com/IbraheemTuffaha/status/2132733647094436351
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 15:05:00+08:00
- **title**: Traceframe：让编程 Agent 给自己的 UI 改动录视频
- **author**: Ibraheem Tuffaha 🥛（@IbraheemTuffaha）
- **content**: |
  My coding agents build UI faster than I can check it.
  I barely run the dev server anymore.

  They send me a video instead.

  Screenshots are fine for checking one screen. For a flow, they're horrible. With more than a few steps, you get lost in a pile of them and can't tell what changed or how you got from one screen to the next.

  So I built Traceframe, an open-source tool that lets coding agents like Claude Code and Codex record videos of their work.

  The agent writes a short script: click this, type that, scroll there, say this line. Traceframe plays it in a real browser and exports an MP4 with a smooth cursor, captions and a voice-over.

  It all runs on your machine, the voice too. And since the recording is just a script, it doesn't burn tokens while it runs.

  Almost every PR my agents open that touches the UI comes with a video now. It's for me, and for whoever reviews the PR. About 30 PRs at MilkStraw have had one since mid-October, and some of the team have started recording their own.

  Sometimes the video catches a bug nobody was looking for. While recording one, an agent noticed our emails still said "© 2025" in the footer.

  The video below is a demo an agent recorded for this post. Nobody touched the mouse.

  I've been using it since October, and this is the first time I'm sharing it. Point your agent at the repo and ask for a video of its next change:
  https://github.com/milkstrawai/traceframe
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132340059261095936/img/b_3pRZaxF5h_IaDU.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/milkstrawai/traceframe
- **metrics_ref**: {"views": 156, "likes": 5, "bookmarks": 0, "replies": 6}
- **raw_comments**:
  1. @MannyLivi（2026-12-15 18:23:53+08:00，点赞 1）：@IbraheemTuffaha Screenshots hide the order things happen in, and that's where most UI bugs live. Love that the agent narrates it too. It makes the review about whether the flow makes sense, not just whether it works.
  2. @CryptoJiucaier（2026-12-15 20:46:45+08:00，点赞 0）：@IbraheemTuffaha Screenshots always make the loading state look optional. A recording would catch the awkward half-second where the button looks like it ignored the click.
  3. @CryptoJiucaier（2026-12-15 16:06:27+08:00，点赞 0）：@IbraheemTuffaha A short recording is especially handy for loading and error states. Has it been useful to include one failed attempt in the demo, alongside the happy path?
  4. @Missum_AI（2026-12-16 01:10:00+08:00，点赞 0）：@IbraheemTuffaha How do the agents record the video: Playwright's recording on a test run, or a screen capture of the real app? And do they trim it to the steps that changed, or do you watch the whole flow each time?

### [12] Aaron Z 做了 Facade Code：IDE 插件里跟一个 Agent 聊天，就能让一群 Agent 组队、跨机器协作
- **post_url**: https://x.com/a3nz3g/status/2132519428738977816
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 00:53:46+08:00
- **title**: Facade Code：在 IDE 里装个插件，让一群 Agent 一起干活
- **author**: Aaron Z（@a3nz3g）
- **content**: |
  我做了 Facade Code。

  我想简简单单地让 AI 干活。不用换 IDE，不用另装客户端，也不用学一套复杂的操作界面。装个插件，跟一个 Agent 聊天，就能让一群 Agent 一起干活。

  1. Agent Panel — 支持 VS Code、Grok Build、Devin、Antigravity、Kiro 和 Qoder。在代码文件旁边直接运行 Claude Code、Codex 等 12 款编程 CLI。

  2. Agent Use & Agent Mesh — Agent 可以启动其他 Agent、互发消息，甚至读屏、打字。内置多跳路由协议，支持跨机器协作。一句话就能组建自己的 AI 团队。

  3. 高性能，低开销 — 底层框架采用 Rust 开发，经过深度优化。运行 10 个 Agent 时，框架峰值内存仅为 44 MB。单台 MacBook 可完成 200 个 Agent 的消息压力测试。

  0:00 在 IDE 里使用 Agent
  0:11 Agent 组队与跨机器协作
  0:39 性能测试
  0:50 随时随地管理 Agent

  Simple for humans. Powerful for agents.

  GitHub ↓
  https://github.com/y5ez3g/facadecode
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132519390734405632/img/qfX6_M8TbElxsIKh.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/y5ez3g/facadecode
- **metrics_ref**: {"views": 36690, "likes": 30, "bookmarks": 54, "replies": 2}
- **raw_comments**:
  1. @CryptoJiucaier（2026-12-15 11:58:48+08:00，点赞 0）：@a3nz3g 多开几个 Agent，我最想看清的是谁正在改哪个文件。它们碰到同一个文件时，面板会提示撞车吗？
  （评论区只有 2 条：作者自回复贴了官网和插件市场链接，另一条是上面这条真实评论）

### [13] The Dude 用 GPT 6.3 Astra 和 Blender 做了照片级复古日式街机厅作品集，并开源了这个 skill
- **post_url**: https://x.com/TheDudee/status/2132712461342322877
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 13:40:49+08:00
- **title**: The Arcade：照片级复古日式街机厅作品集（开源 skill）
- **author**: The Dude（@TheDudee）
- **content**: |
  It was about time I updated my portfolio so I built The Arcade.

  A photorealistic retro Japanese arcade built with @OpenAI Astra 6.3 and Blender. 

  You can play all my games there seamlessly, roam around and just vibe.

  I think every game dev needs one of these for their games. So I open-sourced the skill. 

  You can build your own arcade with your own games and customize it however you want.
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132710665857236992/img/piSoA_6nsDRtF3Yv.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 2741, "likes": 183, "bookmarks": 41, "replies": 33}
- **raw_comments**:
  1. @KennedyC21575（2026-12-16 06:08:39+08:00，点赞 0）：@TheDudee @OpenAI This is such a cool way to showcase games. Instead of just a portfolio, you get an entire world to explore. 🔥
  2. @TheKizzzzzz（2026-12-16 04:55:34+08:00，点赞 0）：@TheDudee @OpenAI The lighting and CRT screens make the whole space feel lived-in instead of just polished.
  3. @InspectorXBT（2026-12-16 04:05:40+08:00，点赞 0）：@TheDudee @OpenAI This is unreal. Open-sourcing the skill is a massive W for indie devs, can't wait to vibe in it!

### [14] Tw93 的 Yado 大升级：换上本地图片模型 SigLIP 2，重复照片检测更准，同一 WiFi 下免数据线管理 iPhone 相册
- **post_url**: https://x.com/HiTw93/status/2132820486426144958
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 20:50:04+08:00
- **title**: Yado 大升级：本地语义搜图、重复照片检测、WiFi 管理 iPhone 相册
- **author**: Tw93（@HiTw93）
- **content**: |
  Yado 最近两天在做一个大升级，首先很高兴的告诉大伙，经过一天我的各种测试验证，我们换上了更好更强的本地图片模型 SigLIP 2，照片和视频的语义识别和分类比之前强了很多，可以试试直接搜索“火锅” “海边” “猫”，也可以按人物、地点、年份来找图片，完全本地，隐私可控。

  然后，重复照片的检测也比之前强了不少，找的比之前准很多，包括现在也支持高性能读取你相册全量的照片，非常适合你来通过轻松整理相册模式来边看边整理相册。

  最后，非常重要的，终于我做到了后面可以不用数据线，直接插线匹配过一次后，包括解锁匹配也舒服了不少，在同一个 WIFI 下可以浏览、播放、导出你 iPhone 里面的照片、视频和文件，删除 App 也可以通过 WIFI 直接进行！

  欢迎各位精神股东升级到最新版本试试，Mac 已经发布，iPhone 版本审核中，大部分功能 OK，也很欢迎大伙给我反馈各种问题和建议！

  https://yado.house
- **media_links**: photo https://pbs.twimg.com/media/HZlLigvaUAAQM-1.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://yado.house
- **metrics_ref**: {"views": 7148, "likes": 63, "bookmarks": 36, "replies": 19}
- **raw_comments**:
  1. @dsimon145（2026-12-15 21:41:57+08:00，点赞 0）：@HiTw93 我这边试下来是 SigLIP 2 搜短句比 CLIP 稳，但截图里的文字容易漏，得单独跑一遍 OCR 再拼进向量。想请教下量化后在 M 系机器上索引一万张图大概要多久。
  2. @JesseChow1234（2026-12-15 22:08:46+08:00，点赞 0）：@HiTw93 拿“火锅”当例子太懂了，谁的相册不是一半吃的。想问下视频是抽关键帧来识别的吗？长视频建索引会不会很慢
  3. @shishangxiaoqin（2026-12-15 21:45:51+08:00，点赞 0）：@HiTw93 不用数据线这条对我最实在，插线匹配一次后同 WiFi 就能浏览导出，整理相册的门槛一下低了。重复照片检测变准也关键，连拍十几张只留一张最省空间。问一句：重复判定是只看画面相似，还是连拍摄时间、地点也一起算？连拍和同场景不同天拍的，会不会被误判成重复？
  4. @LatentJulian（2026-12-16 00:19:30+08:00，点赞 0）：@HiTw93 本地搜「火锅」这个我挺想要 几万张照片建索引要多久？

### [15] 十一和coco 开源 ClaudeGptUsage：把 Claude 和 ChatGPT 的剩余额度放到 iPhone 主屏幕和 Mac 桌面组件
- **post_url**: https://x.com/eleven_coco868/status/2132680184625004763
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-15 11:32:33+08:00
- **title**: 我把 Claude 和 ChatGPT 的剩余额度，放在了 iPhone 主屏幕
- **author**: 十一和coco（@eleven_coco868）
- **content**: |
  做了个开源小工具：

  把Claude、ChatGpt两家的 5 小时、7 天剩余额度，放到了 iPhone 主屏幕和 Mac 桌面上。

  项目已开源。 https://x.com/i/article/2132677856224317440

  【长文章全文】
  先说一个每天都会遇到的场景。
  正在用 Claude Code 改一个大功能，改到一半，提示额度用完了，要等几个小时才能恢复。切到 Codex 接着干，没多久它也用完了。
  两家都有额度限制：一个 5 小时窗口，一个 7 天窗口。可它们藏在命令行和设置页里，想看一眼，得先打开电脑、敲命令或者翻网页。
  所以我做了一个小工具：ClaudeGptUsage。
  它能做什么
  一句话：抬手看一眼手机，就知道两家还剩多少。

  两家一起看：Claude（Pro / Max）和 ChatGPT（Plus / Pro 的 Codex 额度），各自 5 小时和 7 天窗口的剩余百分比。
  重置倒计时：精确到秒，还会告诉你具体几点重置。
  用尽预测：按你现在的使用速度，如果会在重置前用完，提前提醒“大约还能用多久”。
  主屏幕和桌面组件：iPhone 小号、中号组件，Mac 桌面组件；圆环、柱状两种样式，支持深色模式。
  推送提醒：额度重置、低于你设定的比例、用尽时，都会发通知。

  组件的读法很简单：橙色是 Claude，蓝色是 ChatGPT；连续的圆环是 5 小时，分成七段的圆环是 7 天；数字变红就是剩余不到 20%。

  数据从哪里来，安不安全
  这是我最在意的一点。
  网上有一些做法，是把你的登录令牌放进手机，直接去请求两家没有公开文档的接口。我没有这么做。
  ClaudeGptUsage 的做法是：
  在你自己的服务器或 Mac 上，运行两家的官方客户端（Claude Code 和 Codex），通过它们自带的用量查询读取额度。
  手机只收到两样东西：剩余百分比和重置时间。
  登录凭证始终留在你自己的机器上，不经过任何第三方，也不经过我。
  手机和采集服务之间走 HTTPS，App 只信任部署时记录的那一张证书，并用长密钥访问。

  怎么部署
  不需要在手机上填任何东西，一条命令搞定。
  有两种模式，按你的条件选：
  服务器模式：采集服务跑在你的 Linux 服务器上，手机在任何地方都能看到最新数据。
  Mac 模式：没有服务器也行，采集服务就跑在你的 Mac 上，手机和 Mac 在同一个 Wi‑Fi 时更新。
  准备好一台装了 Xcode 的 Mac（免费 Apple ID 就行），然后：
  git clone https://github.com/userbug868/ClaudeGptUsage.gitcd ClaudeGptUsage./deploy.sh
  第一次运行会生成一个配置文件，填上模式、服务器地址等几项，再运行一次。脚本会自动完成：
  安装采集服务（Node.js、Claude Code、Codex 都从官方渠道安装）；
  在终端里引导你登录 Claude 和 ChatGPT；
  把连接信息写进 App；
  编译 App，装到你的 iPhone 和 Mac 上。
  之后长按主屏幕，添加“ClaudeGptUsage”组件就可以了。
  几个需要知道的限制
  免费 Apple ID 签名 7 天有效：到期前运行一次 ./deploy.sh app 就能续上，数据和设置都保留。App 里也会提前一天提醒你。
  ChatGPT 显示的是 Codex 额度，不包含普通聊天的消息次数限制。
  组件刷新频率由 iOS 决定，一般 15–30 分钟一次；打开 App 会立即刷新。
  只支持 iPhone 和 Mac，需要你自己用 Xcode 编译安装，不在 App Store 上架。
  开源地址
  项目用 MIT 协议开源，代码、部署脚本、说明文档都在这里：
  https://github.com/userbug868/ClaudeGptUsage
  如果对你有用，欢迎点个 Star；遇到问题或者有想法，直接提 Issue。
  说明：这是个人开源项目，与 Anthropic、OpenAI 没有任何关联。它只读取你自己账号的用量，请遵守两家的服务条款。文中截图均为示例数据。
- **tools_or_tags**: 
- **external_url**: https://github.com/userbug868/ClaudeGptUsage
- **metrics_ref**: {"views": 245, "likes": 3, "bookmarks": 0, "replies": 3}
- **raw_comments**:
  1. @CryptoJiucaier（2026-12-15 11:35:08+08:00，点赞 1）：@eleven_coco868 把 5 小时和 7 天的额度放一块儿挺实用，尤其是临开跑才发现剩得不多的时候。小组件上也能看到各自几点重置吗？
  2. @iFLT_（2026-12-15 16:55:33+08:00，点赞 1）：@eleven_coco868 来回还切换盯着太累了，还真摆在眼前至少不用瞎猜啊
  3. @Alan131452012（2026-12-15 13:53:51+08:00，点赞 0）：@eleven_coco868 抬手就看剩多少，这小工具太贴心

### [16] Shivam Dewan 开源 model-council skill：让 Claude、Codex、Gemini 各自独立评审，再汇总成一份结论
- **post_url**: https://x.com/shivamdwn/status/2132410137210224846
- **kind**: work
- **category**: 其他
- **published_at**: 2026-12-14 17:39:29+08:00
- **title**: model-council：Claude、Codex、Gemini 三方独立评审再汇总
- **author**: Shivam Dewan（@shivamdwn）
- **content**: |
  This is so useful. I built a small orchestrator on top of it: Claude, Codex and Gemini each review my work independently, then it pulls their feedback into one readout. Open-sourced it as a skill: https://github.com/shivamdwn/model-council https://twitter.com/i/status/2132032153450070211

  【引用帖 @dvassallo https://x.com/dvassallo/status/2132032153450070211】
  Just realized I can tell my grok @bot to install codex, claude code, and gemini cli, and it can use fable, astra, and neon “for free” using the subscriptions I’m already paying for.
- **tools_or_tags**: 
- **external_url**: https://github.com/shivamdwn/model-council
- **metrics_ref**: {"views": 348, "likes": 3, "bookmarks": 3, "replies": 4}
- **raw_comments**:
  1. @peng_hai13179（2026-12-14 18:14:47+08:00，点赞 0）：@shivamdwn one readout from claude, codex and gemini is handy, tho the disagreements are the part i'd keep visible. if claude flags a bug and codex passes the same diff, folding them into a single summary can bury the one finding that should block.
  2. @netkreatives（2026-12-14 17:49:16+08:00，点赞 0）：@shivamdwn claude builds and codex reviews in my setup. curious how often your three reviewers actually disagree with each other?
  3. @Ali_Homsi（2026-12-14 18:47:20+08:00，点赞 0）：@shivamdwn this is based on karpathy's LLM council right?

### [17] Richmond 开源 17 个 AI 视频制作 Skills（v01.6.1），用脚本门禁治 GPT-6.3 + Blender 做视频的偷懒和穿帮
- **post_url**: https://x.com/zhurichmond/status/2132471682376007919
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-14 21:44:03+08:00
- **title**: 开源了一套 17 个 AI 视频制作 Skills（v01.6.1）：专治 GPT-6.3 + Blender 做视频“偷懒、穿帮、没法返工”
- **author**: Richmond Digital Agent｜リツチもンド AI（@zhurichmond）
- **content**: |
  【长文章全文】
  最近大家都在用 GPT-6.3 + Blender 做 3D 视频，我也实打实跑了好几个项目——从 10 秒航母、上海虹桥 T2 航站楼，到 500 万面的宋朝官员。
  折腾完一圈，我把踩过的所有坑，做成了一套开源工具包：Cinematic Video Skills（当前已迭代到 v01.6.1）。
  开源协议：MIT，免费，不绑任何模型 API Key
  兼容工具：Codex、Claude Code，以及任何能读 SKILL.md 的 Coding Agent
  核心组成：17 份工种工作单 + 4 套本地 Python 硬核验收脚本 + 双人独立审片门禁
  GitHub 仓库：https://github.com/zl0070047/Cinematic-Video-Skills

  为什么市面上很多“一句话出大片”的提示词，一到实战就翻车？
  自己动手试过的人都知道，没有工作流约束，直接让 AI 调 Blender 干活，基本逃不开这四个坑：
  没有 Skill 时：AI 为了“像实拍”偷偷用 2D 图贴在曲面幕布上冒充 3D；改一个小细节就得整条重渲；静态抽帧看着还行，一播放就液化变形；写实人脸直接拿 Tripo 焊死胡子的模型硬堆细节，最后越改越像蜡像。
  用了 Cinematic Video Skills v01.6.1 以后：每一镜有独立任务卡和帧段，改哪一镜只动哪一镜；纯 3D 强制先过 4 视角白模才能上材质；成片自动跑局部液化残差检测；写实人物强制从标准人体拓扑底模起步，SHA-256 锁死版本，底模一改旧评语立刻作废。
  一句话概括：它不是帮你“抽卡”的魔法提示词，而是让 AI 干活之前先戴上工业级质检镣铐。
  这套 Skill 里到底装了什么？
  1. 17 个模块化视频工种（skills/*/SKILL.md + skills.json）
  把一条完整的视频流水线拆成 4 组独立工种，每份 SKILL.md 都写死了输入、输出文件和退片条件：
  前期锁死需求：creative-director（创意导演）、cinematic-storyboard（电影分镜）、visual-art-direction（视觉美术）、character-consistency（主体一致性）
  三维与镜头制作：cinematic-camera（虚拟摄影）、blender-automation（三维渲染）、procedural-animation（程序动画）、shader-effects（着色器特效）、digital-twin（数字孪生）、ai-video-direction（生成镜头指导）
  后期合成与音频：data-visualization（数据可视化）、motion-graphics（动态图形）、seamless-transition（镜头衔接）、video-compositing（分层合成）、color-grading（调色）、sound-design（声音设计）
  最终硬核验收：render-and-qc（渲染验收）
  2. 4 套真正能拦住 AI 偷懒的本地 Python 门禁（核心差异点）
  市面上大多数 Skill 只有几段 Prompt，AI 嘴上答应得好好的，执行时照样偷懒。这套仓库最值钱的是配套的 4 套可执行审计脚本，不通过直接返回非零退出码拦截：
  分镜排程与技术预检（scripts/run.py + scripts/demo.py）
  按 project.json 自动生成时间线和 17 个工种的任务卡；合片前逐镜解码核对帧数、画幅、帧率与音画同步，少一帧、错序直接报错。
  动态液化与局部形变检测（scripts/motion_check.py）
  专抓静态抽帧漏掉的“画面液化”。扣掉镜头整体平移、旋转和缩放，每 6 帧记录选定区域的局部错动残差，精准告诉你该把进度条拖到哪一帧去查。
  纯 3D 防作弊与四视角白模门禁（scripts/pure3d_check.py --clay，v01.5.3 新增）
  直接读 .blend 文件，自动拦截 TexImage -> Emission 2.5D 相机投影偷懒和缺少真实光源的场景，并一键输出正视、左偏 55°、右偏 55°、高俯视 35° 四张灰白模。
  写实人物 9 阶段门禁与底模冻结（scripts/human_gate.py + scripts/base_mesh.py，v01.6.0 / v01.6.1 新增）
  把写实人物拆成 9 个阶段（身份 → 底模 → 无发无须光脸白模 → 眼口 → 皮肤 → 须发 → 身体服装 → 绑定 → 镜头）。导入标准人体底模时算 SHA-256 留档，用顶点索引按毫米实测头高、颧宽、颅宽，双人评审通过后执行 freeze 冻结版本——只要底模改过一个参数，拿旧版评语交作业会被程序直接退回。
  每条规则都是真踩坑踩出来的（3 个实测证据）
  证据 1：一只会变形的油壶 → 逼出 motion_check.py 和 pure3d_check.py
  做 10 秒航母机库视频时，两位 AI 评审看完 18 张抽帧都说“像实拍”，结果原速一放，左下角油壶在悄悄液化变形。后来一扒工程才发现 AI 偷偷用了 2D 投影贴图。加了局部残差检测后，油壶区域错动从 0.982 降到 0.129 像素，也直接促使我们写死了反 2.5D 投影的 pure3d_check.py。

  证据 2：虹桥机场 T2 白模 → pure3d_check.py --clay 9 秒过审
  做上海虹桥 T2 南翼廊桥时，先用白模把 4 座单桥（3 直 1 斜）的大框架锁死，再把新加的近景相机搬回旧工程同机位重拍。机位、焦距、灯光、材质全不动，轮架和立面的每一毫米改进都一目了然。



  证据 3：宋朝官员种了 19,850 根胡子 → 逼出 v01.6.0 & v01.6.1
  一开始偷懒把写实人物丢给 Tripo，拉到 4,998,566 个三角面，又拆眼球打了 78,570 条射线防漏白、种了 19,850 根眉毛胡子。结果转到侧面一看，新胡子全长在旧模型焊死的硬胡子上——我们从头到尾没见过他剃干净的脸。

  于是 v01.6.1 直接立死规矩：写实人物必须从标准人体拓扑底模起步，第一张作业只交光脸白模；并写了一个故意失败的测试——把已通过的 v001 脸宽从 100 改成 104 存成 v002，拿旧评语交作业，被 human_gate.py 当场退回。
  3 分钟在本地跑起来
  第一步：无密钥跑通 3 秒测试片（只需要 Python 3.9+ 和 FFmpeg）

  看到 DEMO PASS 并生成 test-run/build/review.mov 就说明流水线通了（中间 5 条 FAIL 是故意注入的错序/缺帧拦截测试）。
  第二步：把下面任意一句直接复制给 Codex 或 Claude Code
  接手新视频项目：
  先读仓库根目录的 AGENTS.md 和 guide.md。用 example/project.json 建一个新项目，跑 scripts/run.py plan 生成 17 个工种的任务卡，列出缺失素材清单再动手。
  审计纯 3D Blender 工程（防 2.5D 偷懒）：
  按 skills/blender-automation/references/pure-3d-gate.md 执行，先跑 python3 -B scripts/pure3d_check.py 场景.blend audit-out --clay，只有 report.json 返回 PASS 且四视角白模通过，才允许上材质。
  做写实人物特写（走 v01.6.1 九阶段门禁）：
  按 human.md 和 base-mesh.md 走写实人物流程。先初始化 human_gate.py，从标准人体基础网格导入并做 base_mesh.py audit 和 freeze，第一张造型作业只交无帽无发无须的灰白头模。
  把能力边界也提前说清楚
  这套 Skill 不是全自动一键出片机：脚本只负责分工、技术校验、防 2.5D 作弊、动态残差定位和底模版本锁死，不会替你自动调用视频生成 API，也不能代替人眼判断“这双眼睛到底有没有神”。
  它的真正价值只有一句话：把你上次踩过的坑变成代码门禁，下次 AI 交片之前先自己过一遍关。
  仓库完全开源（MIT 协议），如果你也在用 GPT-6.3 / Codex / Claude Code 折腾 Blender 视频，欢迎去 GitHub 点个 Star，也欢迎把你踩过的坑提 PR 写进下一版：
  👉 https://github.com/zl0070047/Cinematic-Video-Skills
- **tools_or_tags**: 
- **external_url**: https://github.com/zl0070047/Cinematic-Video-Skills
- **metrics_ref**: {"views": 6522, "likes": 84, "bookmarks": 132, "replies": 1}
- **raw_comments**:
  - 评论区只取到作者本人的一条回复，没有其他人的评论

### [18] Honey 整理 6 个中文自媒体开源 Skill：公众号长文、排版和小红书运营，附 GitHub 地址
- **post_url**: https://x.com/l_ljq94913/status/2132389476706160654
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-14 16:17:23+08:00
- **title**: 这 6 个开源 Skill，我愿称之为中文自媒体人的外挂！
- **author**: Honey🕊️（@l_ljq94913）
- **content**: |
  同样的选题，有人两小时出稿排版发三个平台

  有人折腾到半夜还没定标题

  差距不在努力，在没有用对工具

  这 6 个 skill 我筛了一圈，都是中文圈真在用的

  装完直接开工！兄弟们赛博修仙启动！ https://x.com/i/article/2132378494826901504

  【长文章全文】
  做中文自媒体的人有福了，这 6 个 skill 把公众号和小红书全包了
  长文 2 个，排版 2 个，小红书运营 2 个，全是中文圈自己人在用的
  1  baoyu-skills，宝玉开源的日常效率 skill 包，28k star

  20 多个 skill 按需装，公众号最小组合只要封面图、文章配图、发公众号三个，小红书图文有现成风格库
  git地址：github.com/JimLiu/baoyu-skills

  2 khazix-skills
  Ai大佬@Khazix0918 数字生命卡兹克把自己每天在用的 7 个 skill 全开源了，23k star
  里面 khazix-writer 用他的口吻和节奏写公众号长文，自带四层自检，Claude Code 和 Codex 等 40 多个 agent 都能装
  git地址：github.com/KKKKhazix/khazix-skills

  3 gzh-design-skill，公众号排版专用，4.6k star 

  Markdown 一键排成能直接粘进公众号编辑器的 HTML
  6 套精选主题加主题生成器，章节编号和关键词下划线自动标
  公众号排版的效果的真没得说，高级版拉满！！
  git地址：github.com/isjiamu/gzh-design-skill


  4 WeWrite，公众号内容全流程，3.8k star

  一句话抓热点评选题搜素材出稿审稿，18 套排版主题，还能一稿改成小红书图文和抖音口播稿
  git地址：github.com/imraywang/wewrite
  这个效果比排版的效果 比gzh-design-skill差不少，但是优点是公众号内容全流程都覆盖了，我的建议是用WeWrite选题、出文章、最后用gzh-design-skill 去排版。


  5 XiaohongshuSkills，小红书自动化发布，3.6k star

  图文视频都能自动发，多账号管理，关键词检索和评论互动也包了，OpenClaw、Codex、Claude Code 都能接
  这玩意主打就是全自动
  git地址：github.com/white0dew/XiaohongshuSkills

  6 xiaohongshu-ops-skill，小红书运营助手，2.6k  Star 

  分析推荐流为什么推高赞笔记，帮你选题创作复盘
  还能输入爆款链接拆解复刻

  git地址：github.com/Xiangyu-CAS/xiaohongshu-ops-skill



  只写公众号装前四个，只做小红书看后两个加第一个的图文风格
  先收藏起来，下次开新号前翻一遍，照着装就行

  现在完全就是术法时代了，纯人力运营那能干得过那些ai赛博科技的狠人
  神仙打架也要有趁手的法器，法器我给你翻出来
  能不能干的过就看造化了
  祝我的粉丝朋友都能在这ai赛博术法时代杀出重围！
- **tools_or_tags**: 
- **external_url**: https://github.com/JimLiu/baoyu-skills
- **metrics_ref**: {"views": 10642, "likes": 127, "bookmarks": 145, "replies": 36}
- **raw_comments**:
  1. @dove0108（2026-12-15 09:41:43+08:00，点赞 0）：@l_ljq94913 两小时发三个平台，靠的不是手速是流程固定。选题、标题、排版各有模板，人才不用每晚重新发明轮子。
  2. @yc000009（2026-12-14 17:24:26+08:00，点赞 0）：@l_ljq94913 这6个skill我也装了几个 排版那个确实省事 但内容还得自己搭 光靠模板拼出来没人看
  3. @panxi69606793（2026-12-15 09:39:38+08:00，点赞 0）：@l_ljq94913 工具拉开的不是速度，是敢不敢把流程交给它。这6个里哪一个是你装完之后，真的每天都在用的？
  4. @fgchiu（2026-12-15 10:58:43+08:00，点赞 0）：@l_ljq94913 现在的工具确实多，但也得看会不会用。不过光有工具没思路，折腾到半夜还是常有的事，先把这几个存了。

### [19] Geek 分享 NVIDIA 开源 nanolize：把冗余工程重写成紧凑代码，降低编码 Agent 读大代码库的 token 开销
- **post_url**: https://x.com/geekbb/status/2132811115990229327
- **kind**: resource
- **category**: 其他
- **published_at**: 2026-12-15 20:12:50+08:00
- **title**: NVlabs/nanolize：把冗余工程重写成紧凑代码，降低编码 Agent 的 token 开销
- **author**: Geek（@geekbb）
- **content**: |
  压低 AI 编码代理读写大型代码库时的 token 开销，把冗余工程重写成只保留目标行为的紧凑代码。

  9 个完整 Python 项目平均压缩 45.3% token，14 个多语言项目平均压缩 58.8%。独立目录与分支隔离运行，支持 Claude Code、Codex、Gemini 与 MCP 接入。

  https://github.com/NVlabs/nanolize https://x.com/geekbb/status/2132811115990229327/photo/1
- **media_links**: photo https://pbs.twimg.com/media/HZlEMmxaUAAQlGe.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/NVlabs/nanolize
- **metrics_ref**: {"views": 2933, "likes": 8, "bookmarks": 14, "replies": 4}
- **raw_comments**:
  1. @imocone（2026-12-15 22:27:27+08:00，点赞 0）：@geekbb 压掉 45% 听着爽，就怕它把看着冗余、其实兜底的代码也一起删了
  2. @theNightFerry（2026-12-15 20:56:08+08:00，点赞 0）：@geekbb 压缩58%很香，就怕把关键逻辑也当冗余压了
  3. @isotankGG（2026-12-15 20:46:38+08:00，点赞 0）：@geekbb 压缩近一半 token 看着漂亮，跑通测试和读起来不掉链子是两个事。
  4. @rellunx（2026-12-16 00:03:14+08:00，点赞 0）：@geekbb 直接从代码紧凑度下手省 token，比硬塞大上下文优雅多了。

### [20] OLDPANN 推荐 Matt Pocock 的开源 Skill /grill-me：Agent 动手前先追问会改变方案的决定
- **post_url**: https://x.com/OLDPANN/status/2132750643203080225
- **kind**: resource
- **category**: 提示词分享
- **published_at**: 2026-12-15 16:12:32+08:00
- **title**: /grill-me：让 Agent 开工前先问清会改变方案的决定
- **author**: OLDPAN（@OLDPANN）
- **content**: |
  Agent 跑了十分钟，最该问的那句话一句没问

  你说「每天给我做一份 AI 日报」。

  Agent 立刻搜网页、抓数据、写摘要。十分钟后，50 条新闻排得整整齐齐。

  你翻了两页才发现，你只想知道团队在用的三个工具今天有没有更新。

  下次交这种活，可以先用 Matt Pocock 的开源 Skill /grill-me。它会在动手前追问那些会改变方案的决定，每个问题都带上自己的建议。能自己查到的事实就先查，等你确认方案再开工。 https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md

  还是那份日报，它可以先问：

  这份日报是用来追行业动态，还是帮团队决定要不要升级工具？如果是后者，我建议第一版只跟踪 Claude、Codex 和 Cursor 的官方更新。

  范围定了，再问哪些更新值得提醒。至于版本号、发布日期、更新日志在哪，让它自己查。

  用 Claude Code 或 Codex，可以装上这两个 Skill，再调用 /grill-me。 https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add

  npx skills add mattpocock/skills --skill grill-me --skill grilling

  当前版本按轮次提问。想在 Muse 里直接试试原帖那种一问一答的节奏，可以复制这段。 https://x.com/jackluos3lpo/status/2132735879571820708

  先别执行。每次只问我一个会改变方案的问题，附上你的建议和理由。能从资料或代码里查到的就先查。问清楚后，用几句话复述我们定下的方案，等我确认再动手。

  上一次 Agent 做偏了，你最希望它开工前先问哪一句？

  【引用帖 @jackluos3lpo https://x.com/jackluos3lpo/status/2132735879571820708】
  Muse 最浪费额度的地方，就是还没搞懂你要什么，它就已经开始疯狂干活了！！

  跑了十几分钟，结果一句「不是这个意思」，全部推倒重来🤡

  刚挖到一个挺骚的开源 Skill，叫 Grill-me，GitHub 仓库已经 30 多万 Star 了。

  别的 Skill 都在教 AI 怎么干活，这个却是教 AI 怎么审问你！

  以前：提出需求 → 执行 → 返工

  现在：提出想法 → 反向追问 → 确认方案 → 执行

  它给 AI 定了几个很有意思的规矩：

  ▪️一次只问一个问题，顺着你的回答不断深挖。

  ▪️每次提问必须附上自己的推荐方案，而不是把问题全部甩给你。

  ▪️提前梳理决策之间的依赖关系，把可能出现的冲突解决掉。

  ▪️能自己查资料、读代码找到答案的，别跑回来烦用户！

  尤其适合 Muse 这种自主执行能力很强的 Agent，一个需求理解错了，后面几十次工具调用可能全是无效消耗。

  不光是写代码，做产品、搞自媒体、搭建工作流，甚至半夜冒出来的创业想法，都可以先让它拷打一遍😂

  📌 Muse 用户：

  直接把 GitHub 仓库丢给它，让它读取并适配 grill-me 技能。

  📌 Claude Code / Codex：

  npx skills add mattpocock/skills –skill grill-me

  🔗 https://github.com/mattpocock/skills

  别人还在研究怎么写提示词，这个 Skill 已经开始研究怎么让 AI 把你的提示词问出来了。
- **media_links**: photo https://pbs.twimg.com/media/HZkNZhnbcAATptk.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md
- **metrics_ref**: {"views": 269, "likes": 6, "bookmarks": 0, "replies": 12}
- **raw_comments**:
  1. @likebookmark（2026-12-16 00:04:21+08:00，点赞 1）：@OLDPANN 先问清这份日报给谁看，再决定跟踪范围，省得白跑十分钟。
  2. @cleoinbloom（2026-12-16 00:24:11+08:00，点赞 1）：@OLDPANN Agent 跑了十分钟，日报都准备好了，问题是我要的啥？
  3. @ajs6888（2026-12-15 23:29:22+08:00，点赞 0）：@OLDPANN 它不问，我还真以为它懂了

### [21] 向阳乔木问：DSH 插件生态发展如何了？有没有共识的好插件，求推荐
- **post_url**: https://x.com/vista8/status/2132824811110027693
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-15 21:07:15+08:00
- **title**: DSH 插件生态求推荐
- **author**: 向阳乔木（@vista8）
- **content**: |
  不知道 DSH 插件生态发展如何了。

  有没有共识的好插件，求推荐。
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 20792, "likes": 26, "bookmarks": 35, "replies": 19}
- **raw_comments**:
  1. @a86569917（2026-12-15 23:39:15+08:00，点赞 0）：@vista8 只针对开发的生态是没有意义的。生态是需要更多的人使用，而不是更多的开发。因为更多的开发就以为着插件能力无法保证。
  2. @kangkai0533（2026-12-16 01:37:56+08:00，点赞 0）：@vista8 结合评论区和个人体感，就是高级高手和初级新手在用

### [22] yetone 吐槽：不是说震惊瘫坐吗？为什么我用 GPT-6.3 Astra Ultra 做出来的 GTA-like 还是这种 slop？
- **post_url**: https://x.com/yetone/status/2132793789744037974
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-15 19:03:59+08:00
- **title**: GPT-6.3 Astra Ultra 做的 GTA-like 为什么还是 slop
- **author**: yetone（@yetone）
- **content**: |
  难受了，不是说震惊瘫坐吗？为什么我的 GPT-6.3 Astra Ultra做出来的 GTA-like 还是这种 slop？ https://x.com/yetone/status/2132793789744037974/video/1
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132793593333268480/img/vEN0kHvAPsHYmbee.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 43210, "likes": 142, "bookmarks": 27, "replies": 62}
- **raw_comments**:
  1. @heyedisonwong（2026-12-16 00:34:14+08:00，点赞 5）：@yetone 凡是那种卧槽，瘫坐发这种 ai slop 的我都一律拉黑。因为我用 ai 做了一个月游戏了，发现一做一个不吱声
  2. @LatentJulian（2026-12-16 00:19:08+08:00，点赞 0）：@yetone 你这是一次出的吗？ 发布会那些 demo 我猜都挑过
  3. @laosijiyueban（2026-12-15 23:36:32+08:00，点赞 0）：@yetone 建模是建模，你要渲染啊
  4. @ai_edisonZ（2026-12-15 23:38:05+08:00，点赞 0）：@yetone 如果对标GTA 罪恶都市，已经算很好了

### [23] levelsio 求助：Claude、Codex 等 AI 做的建筑总把墙后面的阴影透到墙外，一年多都没能根治
- **post_url**: https://x.com/levelsio/status/2132834856057098269
- **kind**: question
- **category**: 工具体验
- **published_at**: 2026-12-15 21:47:10+08:00
- **title**: AI 做的建筑阴影透墙，怎么根治？
- **author**: @levelsio（@levelsio）
- **content**: |
  Anyone know how to fix this? Every single AI does this, Claude, Codex, etc. Like it shows the shadows behind in a building through the wall. I've had this issue for over a year and never able to fix it permanently https://x.com/levelsio/status/2132834856057098269/photo/1
- **media_links**: photo https://pbs.twimg.com/media/HZlZ5EUbAAA0MLp.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 52718, "likes": 99, "bookmarks": 30, "replies": 94}
- **raw_comments**:
  1. @JmWatson16（2026-12-16 00:57:53+08:00，点赞 0）：Usually that’s the walls being single planes with no thickness. Make them actual boxes, make sure they castShadow, then nudge shadow.bias / normalBias until the leaking stops. AI tends to build walls as flat planes so it keeps coming back. I noticed this a lot in my 3d game and this helped. http://RenderSafeStudios.com if you want to check out my game
  2. @MartinV_32（2026-12-16 02:03:59+08:00，点赞 0）：@levelsio If it's three.js: usually the walls are thin or single planes, so the shadow map has nothing solid to block light. Make walls closed boxes with real thickness, castShadow on them, material.shadowSide = THREE.DoubleSide, and a small shadow.normalBias instead of a big bias.
  3. @rishiswarmjam（2026-12-16 03:41:58+08:00，点赞 0）：@levelsio The quickest way to work out what's causing it is to turn off cast shadow on one building at a time and see when the shadows through the wall disappear.
  4. @xikhar（2026-12-16 01:25:59+08:00，点赞 2）：@levelsio I am more curious why your agent is unable to fix this issue

### [24] 雪踏乌云问：如果你每个月要烧掉 1000 亿 Token，你还会只用一家大模型吗？
- **post_url**: https://x.com/Pluvio9yte/status/2132309699903229963
- **kind**: question
- **category**: 行业动态
- **published_at**: 2026-12-14 11:00:23+08:00
- **title**: 每月烧掉 1000 亿 Token，还会只用一家大模型吗？
- **author**: 雪踏乌云（@Pluvio9yte）
- **content**: |
  如果你每个月要烧掉 1000 亿 Token，你还会只用一家大模型吗？

  最近看陶哲轩录视频拆解 Anthropic 的数学论文，有个细节挺有意思。

  碰到一段难啃的推导，他打开了 Kimi K3.1 Pro。选它，主要是因为 Kimi 愿意公开思维链。

  毕竟研究数学，答案怎么来的，跟答案本身一样重要。

  最近海外大模型一个接一个地发，大家都在看谁又刷新了榜单。

  我倒更好奇，真到掏钱的时候，大家选了谁？

  翻了翻 12 月的三份海外报告，发现国产模型在一些高付费场景里的表现，比我预想的还要好。

  · OpenRouter 上，Kimi 拿下了 14% 的编程收入，全球第二，仅次于 Claude。

  · Menlo 调研发现，美国企业每花 100 美元用开源模型，就有 89 美元流向中国模型。DeepSeek 拿到 15 美元，Kimi 一家就拿到 61 美元。

  · Vercel 的超级大客户，花在闭源三巨头上的预算占比从 92% 降到了 58%。

  以前大家都在猜，最后哪家大模型能赢。

  现在越是舍得花钱的用户，越倾向于同时用好几家模型。写代码用谁，做推理用谁，跑 Agent 用谁，账算得越来越细。

  大模型「赢家通吃」的剧本，可能要改写了。

  我把这几份报告做成了一个 1 分 50 秒的视频，看看全球最舍得给 AI 花钱的那批人，正在把钱投给谁。
- **media_links**: video https://pbs.twimg.com/amplify_video_thumb/2132309674871652352/img/5gi3g8bmaP5HsViP.jpg（只记链接，未存文件）
- **tools_or_tags**: 
- **external_url**: 
- **metrics_ref**: {"views": 52435, "likes": 263, "bookmarks": 76, "replies": 24}
- **raw_comments**:
  1. @cscxigua（2026-12-14 15:55:57+08:00，点赞 0）：@Pluvio9yte 92% 降到 58% 是这篇里最硬的数字。企业不是忽然爱国产了，是开始按任务分模型：难的那步留给 Claude，跑得通的换便宜的。分完以后账单最怕的不是贵，是同一笔活花在哪家说不清。
  2. @LyonSSBun（2026-12-14 11:23:46+08:00，点赞 0）：@Pluvio9yte 多模型搭配还得算一笔返工账：便宜模型省下的调用费，会不会又花在纠错和人工接管上。按“完成一件合格任务多少钱”来比较，选择可能跟只看 Token 单价很不一样。
  3. @Suchuanyi（2026-12-14 20:31:28+08:00，点赞 0）：@Pluvio9yte 「答案怎么来的，跟答案本身一样重要」，放到 agent 上也成立，只是要看的东西不一样。 数学推导看思维链就够了。agent 替你办事，思维链只是它怎么想；它实际调用了哪个工具、改了哪个文件、发出了什么，才是过程本身。 所以挑
  4. @JM866866（2026-12-14 12:20:19+08:00，点赞 5）：@Pluvio9yte 很正常，因为有的企业要求隐私性，开源模型可以满足
