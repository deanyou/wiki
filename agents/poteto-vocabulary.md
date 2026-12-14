---
layout: default
title: poteto 词汇：你能说出的，才是能要到的
parent: Agent 工具链
nav_order: 2
---

# poteto 词汇：你能说出的，才是能要到的

> English version: [Poteto Vocabulary: What You Can Say Is What You Can Ask For](../en/agents/poteto-vocabulary.md)

一句话原理：**词就是想象力的天花板**。你手里有多少词、概念、心智模型，你就能把愿景描述得多清楚，也就能向 agent 要到多少东西。词给准了，AI 不用猜；只给模糊的描述，它多半写出一个最普通的默认版本。

> know more words/concepts/mental models = you can describe your vision more clearly — @poteto，2026-12-14

## 每天怎么学

每天 3 个，39 个词 13 天一轮；一轮结束从头再来。每个词三件套：英文原词 + 一句大白话 + 一句能直接粘进提示词的用法。

## 第一份清单：12 个精确工程词

来源：@poteto 2026-12-12 的帖子，配文 “You can only ask for what you can imagine.” 大白话参考 Mingjian Shao 的整理。

### 游戏手感

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **coyote time**（土狼时间） | 角色刚走出平台边缘的零点几秒内按跳，仍然算跳成功。玩家觉得“我明明按了”，这个设计就是让那一下算数。 | `跳跃加 100ms coyote time` |
| **hitstop**（打击停顿） | 打中敌人的瞬间，动作停顿几帧，让人感觉“这一下真重”。 | `命中时加 3 帧 hitstop` |
| **impact frame**（冲击帧） | 打中的那一两帧用闪白、剪影或粗描边夸张地画出来，常见于动画和动作游戏。 | `暴击加 impact frame` |

### 交互体验

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **perceived latency**（感知延迟） | 用户“觉得”等了多久。实际耗时一样，先显示骨架屏或明确的进度条，人会觉得更快。 | `用骨架屏降低这个页面的 perceived latency` |
| **optimistic UI**（乐观 UI） | 点赞后爱心马上变红，不等服务器回话；服务器失败了再改回来，并提示用户。 | `点赞改成 optimistic UI，失败时回滚并提示` |
| **graceful degradation**（优雅降级） | 某个部件坏了，整体照样能用，只是差一点。比如图片加载失败就显示文字。 | `图片服务挂了要 graceful degradation` |
| **progressive disclosure**（渐进披露） | 先只给最常用的按钮，“高级选项”收起来，需要时再展开。 | `设置页做 progressive disclosure` |
| **information scent**（信息气味） | 像小狗闻着味道找骨头，按钮和链接的文字要让人猜得到点进去是什么。 | `检查导航的 information scent` |

### 系统保证与逻辑陷阱

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **liveness**（活性） | 该发生的事迟早会发生，系统不会永远卡在原地。比如排队的任务最后都轮得到。 | `证明这个调度器满足 liveness：每个排队任务最终都会执行` |
| **deadlock freedom**（无死锁） | 两个人各拿一只筷子，都等对方先给，结果谁也吃不上饭，这就是死锁。无死锁就是保证这种互相干等永远不会出现。 | `证明这个加锁顺序满足 deadlock freedom` |
| **linearizability**（线性一致性） | 很多人同时读写同一个数据，每次操作都像在开始到完成之间的某一瞬间一次做完，而且顺序和真实时间一致。一次写完成之后才开始的读，一定读到新值或更新的值，不会读到旧值。 | `这个键值存储要 linearizable` |
| **vacuously true**（空真） | “我所有的独角兽都是粉色的”，因为根本没有独角兽，这句话在逻辑上算对。放到测试里，就是断言对一个空列表“全部通过”，其实什么都没测。 | `检查有没有 vacuously true 的测试` |

## 第二份清单：吼给 swarm 的 29 个词

来源：@poteto 2026-12-13 的 rageprompt（“some words to yell at the swarm”）。coyote time 在第一份清单里已有，这里不再重复，实得 28 个新词。

### 射击手感

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **favor the shooter**（偏向射手） | 命中判定有歧义时算射手命中。开枪的人总觉得“该中”，判定就往他那边偏一点。 | `命中判定 favor the shooter，边缘命中也算中` |
| **bullet magnetism**（子弹吸附） | 子弹轻微偏向目标。瞄得差不多就能中，手感比真实弹道更顺。 | `给子弹加轻微 bullet magnetism` |
| **hit confirmation**（命中确认） | 命中后立刻给清楚的反馈：音效、伤害数字、闪光。没有反馈的命中，玩家不知道自己打中了。 | `命中确认要立刻给反馈` |

### 移动手感

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **air strafing**（空中转向） | 人在空中还能改方向。跳起来之后不是一条死抛物线，手感顺不顺就看这个。 | `空中转向 air strafing 要跟得上手感` |
| **momentum preservation**（动量保留） | 跳跃、落地、转弯时不无故丢速度。速度是玩家挣来的，别一落地就清零。 | `落地保留 momentum，别把速度清零` |
| **input buffering**（输入缓冲） | 提前按的键先存起来，等当前动作结束再执行。玩家提前半拍按跳，不该被吞掉。 | `输入提前 100ms 也要进 input buffering` |

### 世界可读性

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **silhouette readability**（剪影可读性） | 只看轮廓就能一眼分清敌我、认出是什么。远处一团黑影，玩家要能立刻判断。 | `敌人剪影 readability：远处也要一眼分清敌我` |
| **sightlines**（视线） | 关键路径上的视线通不通透。掩体不该挡住玩家最需要看的地方。 | `检查主路的 sightlines，别让掩体挡住关键视线` |
| **visual weenies**（视觉小点心） | 远景里吸引眼球的小东西，勾着玩家往那个方向走。没有它，玩家不知道该去哪。 | `沿路放 visual weenies 引导方向` |
| **the 40 second rule**（40 秒规则） | 开放世界里每 40 秒要有新东西看，否则玩家就觉得无聊、开始走神。 | `按 the 40 second rule 检查：每 40 秒有没有新东西` |

### 系统深度

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **systemic interactions**（系统互咬） | 火、油、电、水这些系统互相作用，生出设计时没写死的意外玩法。深度就藏在系统咬合处。 | `让火、油、电能 systemic interactions 互相咬合` |
| **AI director**（AI 导演） | 按玩家当前状态动态调节奏与难度：玩家顺了就加压，玩家惨了就放水。 | `加一个 AI director，按玩家状态调难度` |
| **loot gradient**（掉落梯度） | 战利品由差到好有层次。一上来就给最好的，后面就没盼头了。 | `掉落按 loot gradient 分层，别一上来就给最好的` |
| **variable ratio rewards**（变比奖励） | 随机次数后才给奖励，像老虎机。不知道哪一下会中，人才会一直拉下去。 | `稀有掉落用 variable ratio rewards，别固定次数` |
| **pity timer**（保底计时） | 久不出好东西就提高概率。运气再差的人也有个底，不会一直空手。 | `加 pity timer，连续不出就提高出率` |
| **economy sink**（经济回收） | 把多余货币消耗掉，防止通胀。只进不出的经济迟早崩。 | `加 economy sink，把多余货币收回来` |
| **encumbrance**（负重） | 背得多就走得慢、做不了别的。负重要有真实代价，否则人人都是移动仓库。 | `负重 encumbrance 要有真实代价` |
| **rubber banding**（橡皮筋） | 落后者得助力、领先者受限，像橡皮筋一样把比分咬住。对局不一边倒才好看。 | `落后方加 rubber banding，别让对局一边倒` |
| **oneshot protection**（防秒杀） | 满血不会被一击秒。玩家连反应机会都没有的死法，只会让人关游戏。 | `加 oneshot protection，满血不被一击秒` |

### 沉浸感

| 词 | 大白话 | 怎么用 |
|---|---|---|
| **sound occlusion**（声音遮挡） | 墙后的声音被闷住、变小。枪声不该像在耳边一样响。 | `墙后的枪声要 sound occlusion，别像在耳边` |
| **audio prioritization**（音频优先） | 重要声音盖过次要声音。爆炸声优先于脚步声，耳朵也要分主次。 | `爆炸声优先于脚步声，audio prioritization` |
| **audio ducking**（音频闪避） | 关键时刻压低背景音。播语音、放剧情时，音乐要自觉让路。 | `播语音时 audio ducking，把背景音乐压下去` |
| **diegetic UI**（剧情内界面） | 界面长在世界里，不是浮在屏幕上。血量显示在角色身上，比屏幕角落的血条更真。 | `血量做成 diegetic UI，长在角色身上` |
| **active ragdolls**（活动布娃娃） | 倒地、尸体有真实物理反应。别像木板一样直挺挺地倒下去。 | `倒地用 active ragdolls，别像木板一样直挺挺` |
| **weight transfer**（重量转移） | 动作的重心跟着身体走。转向、刹车时重量要有转移感，不然像在飘。 | `转向时 weight transfer 要跟上，别飘` |
| **drift forgiveness**（漂移宽容） | 漂移容错大一点，别一碰就失控。宽容半秒，手感就从“难用”变“好玩”。 | `漂移 drift forgiveness 放宽半秒` |
| **invisible tutorial**（无形教学） | 新手引导藏在玩法里，不弹教程。玩家学会了，却没意识到有人教过他。 | `新手引导 invisible tutorial，别弹说明书` |

## 来源

- @poteto 2026-12-12 “12 个精确工程词”帖（大白话参考 Mingjian Shao 的整理，mjshao.fun）
- @poteto 2026-12-13 rageprompt 原文（29 词）
- @poteto 2026-12-14 “i was being genuine btw”帖
- coyote time 在两份清单中都出现，去重后共 39 个词。
