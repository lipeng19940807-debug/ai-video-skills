---
name: ai-video-shot-design
description: Use when designing, reviewing, or optimizing AI video shots, shot lists, action previs, camera movement, shot-to-shot continuity, keyframes, first/last-frame locks, five-color action arrows, transformation/evolution shots, storyboard execution sheets, or one-pass generation strategy.
---

# AI Video Shot Design

## Output Language

默认用简体中文输出。分镜字段名、风险说明、操作步骤、提示词说明、验收清单都优先中文。**所有可复制到视频生成工具的镜头提示词、负向提示词、首帧/末帧描述默认全部用中文**。可以保留少量必要术语或缩写，如 shot、dolly in、orbit、first frame、last frame、HUD，但要用中文解释。给用户看的最终分镜和提示词不要整段英文，除非用户明确要求英文或目标工具强制要求英文。

## 提示词语言硬规则

- 正向提示词、负向提示词、动作执行提示词，默认中文。
- 不要自动输出英文提示词模板。
- 如工具需要英文，先保留中文主版本，再附英文备用版，并说明原因。

## Core Principle

AI 分镜不是画面列表，而是生成执行图。它的目标不是“描述精彩画面”，而是降低生成失败率、减少试错成本，并保证镜头之间能连续。

对 AI 视频来说，一个好镜头应当是：

```text
一个清晰主体 + 一个可执行动作 + 一个镜头行为 + 一个连续性方案
```

对 AI 动画来说，一个好分镜段落还必须是一个**镜头组**，而不是孤立镜头的堆叠：

```text
远景交代环境 → 中景拍人物动作 → 近景/特写强化情绪或关键细节 →
遮挡镜头增加氛围和层次 → 主观镜头增加代入感
```

分镜不是把剧情切成几张图，而是用一组镜头依次控制环境、动作、情绪、氛围和代入感。AI 直接生成的多格分镜通常只有画面相似性，没有导演调度；必须重新赋予每格镜头任务后才能作为执行分镜使用。

## When to Use

Use this skill before `storyboard-director` when the user needs a shot plan that is likely to generate cleanly. Use `storyboard-director` after this skill when turning the shot plan into a visual all-in-one reference board.

Use this skill for:

- 从剧本拆分 AI 可执行分镜。
- 优化“一条过”概率和生成成本。
- 处理镜头割裂、动作跳变、角色姿态瞬移、光照漂移。
- 设计首帧、末帧、关键帧、动作箭头和镜头运动。
- 变身、进化、动作、多人互动等高风险镜头拆解。

## External Guidance Distilled

- Runway：提示词要直接、视觉化，围绕“镜头运动 + 场景”组织；图生视频时重点描述想要的运动，不要重复描述整张输入图。
- Kling 图生视频：核心公式是“主体 + 运动”；动作要简单、符合物理规律，不要和输入图姿态强冲突。
- Adobe Firefly：首帧和尾帧可以锚定视频开始与结束；相机运动和参考视频可用于指导平移、缩放、俯仰和运动路径。
- Google Veo：有效提示词通常分开写主体、动作、场景、机位、镜头、光影、情绪节奏和音频。

## Prompt Control Before Writing

写镜头提示词前，先判断：哪些信息已经由参考图、首尾帧、角色卡、场景卡锁定；哪些信息必须由文字补充。

图生视频优先原则：

```text
图像锁内容，文字写运动和时间。
不要重复描述整张输入图。
```

如果参考图已经清楚给出主体、服装、场景、构图、光影和风格，Prompt 只写：

- 这个 clip 的一个主动作。
- 镜头运动的起点、终点、速度和焦点。
- 必须保持的视觉锚点。
- 用时间戳法写出的蓄力、爆发、停顿、余韵。
- 禁止变化和负向约束。

如果没有参考图，才用主体、景别、动作、场景、镜头视角、构图、镜头运动等维度补全画面。

### 五维扫描

每个镜头先快速扫描：

| 维度 | 要判断什么 | 处理 |
|---|---|---|
| 主体与物理动势 | 人物、姿态、道具、动作方向是否清楚 | 已清楚就只写保持；不清楚才补充。 |
| 环境与情绪光影 | 场景、空间、光源、色调是否清楚 | 已清楚就避免重写；不清楚才补。 |
| 摄影机调度 | 镜头怎么动是否清楚 | 通常需要重点写。 |
| 时间轴与状态演变 | 动作如何分阶段发生 | 用时间戳法写。 |
| 美学介质 | 风格是否已由图像锁定 | 已锁定不要再堆风格词。 |

### 具体性原则

把抽象效果翻译成可见证据。不要只写“紧张、悲伤、压迫、电影感”；写表情、身体、道具、光线、环境和时间变化。

```text
不要写：角色很紧张。
要写：角色手指微微颤抖，呼吸变重，眼睛盯着门缝，冷蓝屏幕光在脸上一闪一灭。
```

## 视频 Prompt 台词 / 旁白规则

视频执行版的 Prompt 必须包含 `台词/旁白` 字段，并且台词/旁白必须标明当前 clip 内部时间点。台词应在生成视频时写入，用于指导画面节奏、表情、停顿和镜头情绪；最终干净配音仍可后期用 HyperFrames / TTS / 人声配音制作。

注意：除非用户明确要字幕，否则要写明“不要把台词显示成屏幕文字，不要生成乱码字幕”。

## Shot Design Workflow

```text
1. 明确场景目的
2. 按动作阶段拆分，不按等长时间硬切
3. 先组织镜头组：环境、动作、情绪、氛围、代入感各由哪个镜头承担
4. 把每个阶段改成一个可执行镜头
5. 标注风险等级
6. 对 L3+ 动作镜头先做动作分镜草图 / 箭头说明
7. 整合所有分镜到一张清晰故事板图
8. 写首帧 / 末帧锁定
9. 写延续要素 / 演进要素
10. 写动作箭头和镜头参数
11. 决定参考图与生成策略
12. 写 AI 提示词和验收清单
```

## Shot Group Grammar

当一个段落包含 3 个以上镜头，或用户要做“真实生活感、动画分镜、AI 动画、短片段落、追逐、行进、对峙、情绪戏”时，先写镜头组，再写单镜头。

### 镜头组五段式

| 镜头功能 | 典型景别 / 机位 | 任务 |
|---|---|---|
| 远景交代环境 | 全景、远景、俯视、道路/街区/森林建立镜头 | 说明角色在哪里、路线怎样、空间关系是什么 |
| 中景拍人物动作 | 中景、跟拍、肩后、侧面 | 让观众看清角色正在做什么，动作从哪里到哪里 |
| 近景 / 特写强化情绪 | 脸部近景、手部、道具、危险点、反应镜头 | 强化表情、意图、恐惧、犹豫、发现、冲击 |
| 遮挡镜头增加氛围 | 前景树枝、门框、人群、烟尘、车窗、雨、货架 | 增加层次、窥视感、压迫感，或遮挡高风险动作变化 |
| 主观镜头增加代入感 | POV、视线方向、角色看到的目标、镜头轻微手持 | 让观众进入角色视角，理解目标、危险或路线 |

不是每组都必须五个镜头齐全，但不能只有“大全景 + 大全景 + 大全景”。如果画面信息平，优先补近景、遮挡镜头或 POV。

### 镜头组字段

每个镜头组先写：

```markdown
## 镜头组 G{N} · {段落名}

- 镜头组目标：
- 观众信息增量：
- 情绪曲线：
- 空间轴线：
- 连续性锚点：
- 组内镜头顺序：
  1. 远景 / 环境：
  2. 中景 / 动作：
  3. 近景或特写 / 情绪：
  4. 遮挡 / 氛围：
  5. POV / 代入：
```

每个镜头必须回答：

- **镜头任务**：这个镜头负责交代环境、动作、情绪、氛围、代入感，还是结果。
- **观众注意力**：观众此刻应该看哪里。
- **信息增量**：相比上一镜头，多知道了什么。
- **情绪变化**：紧张、松弛、惊讶、压迫、孤独、决心如何变化。
- **承接关系**：它如何接上一镜头，如何把观众带到下一镜头。

### AI 生成风险控制

- AI 生成的“分镜拼图”默认不可直接使用；先检查每格是否有镜头任务，没有就重排或补写。
- 生活化行进镜头也要用镜头组：例如骑车穿森林，不能只写“骑车前进”，应拆成道路远景、骑车中景、车灯/手部特写、树枝遮挡、骑手 POV。
- 动作复杂时，镜头组优先解决观众理解；五色箭头再解决动作执行。
- 镜头组里的每个镜头仍遵守 One-Task Rule：一个镜头只承担一个主要动作或一个主要信息揭示。

## Storyboard Delivery Pack

复杂动作、武将出场、打斗、变身、能量流、快速运镜等镜头，不要只交一段提示词。必须交付一套能直接喂给 AI 视频工具的四件套：

1. **整合故事板图**：把各个分镜整合在一张图里；每个分镜画面尽量清晰，编号明确，能看出镜头顺序、画面衔接和首尾帧关系。
2. **动作草图 / 箭头图**：复杂动作必须补动作草图。用箭头表达身体移动、武器轨迹、能量流动、力度方向、镜头运动、人物移动、重心转移、光线和烟尘方向。
3. **配套提示词**：故事板图和动作草图必须配套可直接复制的提示词。提示词要把箭头翻译成自然语言，写清主体、动作、镜头、连续性、首尾帧、负向约束。
4. **相关图片资产**：列出并准备角色卡、场景卡、道具/兵器图、首帧、尾帧、上一段尾帧、故事板行等参考资产。没有资产时先补资产，不要直接生成复杂视频。

判断标准：如果另一个 AI 视频工具只拿到这四件套，也应该能理解要生成什么、动作如何发生、镜头如何运动、哪些元素不能变。

## Action Storyboard Sheet Method

复杂动作镜头不要先追求画面精美。先追求“动作、重心、镜头、光线、特效讲清楚”。粗糙铅笔稿、Pencil/Excalidraw 草图、漫画动作分镜表都可以作为执行参考。

当镜头属于 L3+，尤其是打斗、变身、飞踢、反弹子弹、舌头攻击、御柱飞行、起身定格等动作，优先做一张“动作执行图”：

```text
粗略画面即可
→ 标注身体运动
→ 标注镜头运动
→ 标注重心 / 构图
→ 标注光线
→ 标注烟尘 / 血墨 / 火星 / 能量等元素
→ 再翻译成 AI 视频提示词
```

如果项目库内已有动作分镜模板，优先复用既有的整图模板和单镜头模板，保持项目字段、标注体系与交付格式一致。

### Five-Color Arrow System

用于动作草图、故事板或文字分镜。即使没有实际画箭头，也要把这些方向写进 `Action arrows` 字段。

| 颜色 | 用途 | 写入提示词 时转译为 |
|---|---|---|
| 红色 | 身体动作、肢体轨迹、转身、踢腿、道具挥动 | `身体从 A 到 B`、`腿部弧线`、`手臂向前刺出` |
| 蓝色 | 摄像机运动、推拉、俯仰、环绕、跟拍 | `镜头低角度推近`、`镜头拉远升高`、`手持轻微震动` |
| 绿色 | 重心轴线、构图焦点、负空间、视线引导 | `重心后移`、`身体轴线倾斜`、`焦点在鞋底` |
| 橙色 | 光线方向、主光、逆光、轮廓光、反光 | `左上主光`、`背后冷月轮廓光` |
| 黄色 | 风、尘、火星、血墨、冲击波、衣袍运动、能量效果 | `火星沿对角线飞出`、`血墨遮挡身体`、`烟尘上卷` |

### Cinematic Camera Patterns

#### AI 漫剧 20 个基础运镜库

用于避免 AI 视频像 PPT。写提示词时不要只写“电影感”“镜头感”“动感”，必须拆成：

```text
机位/景别 + 镜头运动方向 + 主体动作 + 背景变化 + 情绪目的 + 末帧状态
```

选型优先级：

- 环境交代：低升俯视、高空俯冲、后拉展景、横摇扫描、垂直升降。
- 追逐/奔跑：贴身跟移、地面仰推、贴地滑轨、掠过式摇移、手持模拟。
- 对峙/压迫：斜角旋转、环绕凝视、骤停定帧、倒置视角。
- 情绪/细节：渐进特写、微距晃动、滑动变焦、透过前景。
- 场景转换：远景速推、后拉展景、前景遮挡转场。

| 运镜 | 适用 | 写入提示词时转译为 |
|---|---|---|
| 低升俯视 | 建立空间、人物渺小 | 镜头从脚边低机位匀速升高，最后从高处俯看环境与人物比例 |
| 贴身跟移 | 奔跑、逃亡、追逐 | 镜头与主体同速前进，主体居中清晰，背景快速流动并轻微运动模糊 |
| 环绕凝视 | 登场、困境、被包围 | 以角色为中心缓慢环绕 20-60 度，略带俯仰，突出环境包裹感 |
| 斜角旋转 | 对峙、不安、失衡 | 画面轻微倾斜约 15-30 度，边旋转边推进，制造紧张感 |
| 地面仰推 | 高楼、巨物、压迫感 | 镜头贴近地面低角度向前推进，建筑/巨物向上延伸压迫主体 |
| 高空俯冲 | 坠落、临场刺激 | 镜头从高空快速向目标俯冲，加入轻微晃动和速度线，但末帧要稳定 |
| 滑动变焦 | 透视变化、心理冲击 | 镜头推近或拉远，同时改变焦距；主体大小基本不变，背景压缩或展开 |
| 渐进特写 | 情绪、道具、关键线索 | 从全身/中景缓慢推到面部、手部或物品细节，背景逐渐虚化 |
| 后拉展景 | 揭示世界观、孤独感 | 镜头从人物中景缓慢后拉，逐渐露出道路、建筑、山谷或战场全貌 |
| 横摇扫描 | 人群、城市、战场 | 镜头位置基本固定，左右平滑扫描，展示宽阔场景和人群移动 |
| 垂直升降 | 高度、纵深、建筑 | 镜头沿垂直方向上移或下移，突出高楼、树木、管线或深坑尺度 |
| 手持模拟 | 灾难、奔逃、纪实感 | 模拟肩扛摄影机的轻微自然抖动，主体仍清晰，不要剧烈乱晃 |
| 掠过式摇移 | 高速穿越、遮挡转场 | 镜头从人物或物体一侧快速横掠，前景产生动态模糊，主体短暂被遮挡后出现 |
| 旋转上升 | 升级、觉醒、孤立感 | 镜头抬升同时缓慢自转，主体保持中心，环境从脚下展开 |
| 骤停定帧 | 爆点、转折、发现 | 快速移动中突然停住，末帧保持 0.5-1 秒清晰定格，突出关键瞬间 |
| 贴地滑轨 | 脚步、倒影、雨夜街道 | 镜头沿地面低角度平滑前移，拍脚步、泥水、倒影、轮胎或拖拽痕迹 |
| 透过前景 | 窥视感、层次、遮挡风险 | 透过窗框、雨幕、树叶、门缝、管线等前景拍主体，前景轻微虚化 |
| 倒置视角 | 梦境、反转、异常体验 | 画面上下倒置或缓慢翻转，用于梦境、失重、反转剧情；不要用于普通叙事 |
| 远景速推 | 场景切换、突然聚焦 | 从远景快速推进到近景或人物，完成空间到主体的转换，节奏要短促 |
| 微距晃动 | 眼神、手指、机械细节 | 局部特写加细微晃动，用于眼神变化、手部动作、机械亮光、液体颤动 |

AI 视频风险控制：

- 一镜只选一个主运镜；复杂动作不要叠加大幅环绕、变焦、翻转。
- 人物一致性差时，优先用小幅推拉、贴身跟移、贴地滑轨，不用 180/360 度环绕。
- 动作解释镜头要稳，情绪强化镜头才允许斜角、手持、微距晃动。
- 末帧必须写清楚：稳定中景、清晰特写、海报式定格、或可接下一镜的方向。
- 画幅必须依据当前项目要求或用户指定；不要在 skill 中默认固定画幅方向或固定比例，也不要直接套用固定比例模板。

#### 贝式英雄镜头

适用于反派登场、主角爆点、终局定格、装备揭示、战场英雄化。参考“Michael Bay Hero Shot”的可执行拆法，不要只写“电影感”或“迈克尔贝风格”。

核心公式：

```text
低机位贴地仰拍 + 主体从低位进入英雄姿态 + 镜头推近或贴身环绕 20-90 度 +
强逆光/轮廓光 + 前景或背景产生明显视差 + 末段急停定格
```

写入 AI 视频提示词 时必须拆成可执行参数：

- 机位：贴地或腰线以下低角度，仰拍 15-30 度。
- 运动：推近、拉远升高、顺时针/逆时针轻环绕，角度优先 20-60 度；高风险时不要写 180/360 度。
- 主体：只做一个动作，例如起身、转头、扶枪、抬头、站稳。
- 视差：加入柱子、栏杆、街道、楼体、烟尘、披风、衣摆作为前景/背景层次。
- 光线：背后冷光或夕阳轮廓光，正面保留少量补光，脸和识别锚点必须清楚。
- 节奏：前 2/3 运动，最后 1/3 急停，落到清晰定格。

AI 视频风险控制：

- 人物一致性高于环绕幅度。角色卡不稳时，用 20-30 度微环绕，不用大环绕。
- 如果当前项目画幅空间受限，优先使用“仰拍推近 + 微升 + 急停”，少用大幅环绕。
- 复杂动作不要叠加大运镜；贝式英雄镜头适合“姿态强化”，不适合“动作解释”。
- 末帧要能做封面，必须写 `final frame holds as a clean poster-like freeze` 的中文等价要求。

中文模板：

```text
贝式英雄镜头，按当前项目指定画幅生成。镜头从贴地低机位开始，仰拍 {主体}，
从 {起始距离} 到 {结束距离} {推近/拉远/微升}，同时顺时针轻微环绕 {20-60} 度。
{主体} 只做一个动作：{起身/转头/站稳/抬头}。
前景 {柱子/烟尘/衣摆/栏杆} 与背景 {建筑/冷月/夕阳/火光} 形成强视差。
背后强轮廓光，正面保留少量补光，脸部和关键识别锚点清楚。
前 2/3 镜头运动，最后 1/3 急停，最终定格成清晰的电影海报画面。
```

#### 斯皮尔伯格式叙事转场

适用于温暖、日常、奇观揭示、主角登场、视角切换、故事重心转移。它的重点不是大幅运镜，而是让新主体“闯入镜头”并自然接管叙事。参考 AI Manager 抖音案例中“斯皮尔伯格转场”的可执行拆法。

核心公式：

```text
固定机位建立环境/人群/旧主体 +
新主体从镜头下方、侧方或近前景突然进入 +
新主体遮挡旧主体或占据画面中心 +
焦点/观众注意力从旧主体转移到新主体 +
旧主体自然退为背景
```

常见类型：

- 下方闯入：动物、孩子、路人、道具从画面底部抬头或冲入，瞬间占据中心。
- 侧方切入：骑车人、跑步者、车辆、披风、门框从左右进入，遮挡旧画面并换主角。
- 前景遮挡：柱子、树枝、衣袖、灯笼、人群经过镜头，遮住画面后露出新主体。
- 视线接力：旧主体看向某方向，新主体从那个方向进入，观众跟随视线完成转场。
- 声音预告：先听到脚步、铃声、狗叫、车声、口令，再让新主体进入画面。

写入 AI 视频提示词 时必须拆成：

- 机位：固定机位或轻微手持，不要复杂环绕。
- 旧主体：镜头开始时观众正在看什么。
- 新主体入口：从下方、左侧、右侧、近前景还是门后进入。
- 遮挡关系：新主体如何遮住旧主体，或者如何成为新的画面中心。
- 焦点变化：焦点从旧主体转到新主体；旧主体退到背景。
- 声音线索：环境音、脚步、车声、口令、笑声等，不靠背景音乐硬转。

AI 视频风险控制：

- 新主体进入动作要简单：抬头、走入、骑入、转身、停住，不要同时做复杂表演。
- 旧主体不要消失，要写成“退为背景”或“被前景短暂遮挡”，减少模型硬切换。
- 人物一致性要求高时，优先用首帧/末帧；新主体可以用末帧参考图锁定。
- 这类镜头适合 3-6 秒，不适合塞太多剧情。
- 如果要生成“惊喜感”，先写声音或视线，再写主体进入。

中文模板：

```text
斯皮尔伯格式叙事转场，按当前项目指定画幅生成。固定机位，真实自然光，保留环境音。
镜头开始时，画面中心是 {旧主体/环境}，观众注意力集中在 {旧焦点}。
在第 {1-3} 秒，{新主体} 从 {镜头下方/左侧/右侧/近前景} 进入画面，
短暂遮挡 {旧主体}，随后停在画面中心或前景。
焦点从 {旧主体} 平滑转移到 {新主体}，{旧主体} 自然退到背景。
画面保持真实生活感，不要硬切，不要夸张特效，不要字幕水印。
```

### Storyboard Sheet vs Final Image

动作分镜表可以“不好看”，但必须清楚：

- 主体是谁。
- 动作从哪里开始、到哪里结束。
- 重心如何转移。
- 镜头是推、拉、升、降、环绕还是静止。
- 哪个元素负责遮挡高风险变化。
- 首帧和末帧如何接下一镜。

不要把动作表当成成品图提示词。动作表是“导演说明书”，最终视频提示词只保留必要的主体、动作、镜头、连续性和验收点。

## Beat Types

Do not split only by seconds. Split by action logic.

| Beat type | Use for | Typical shots |
|---|---|---|
| Hook | First 1-3 seconds, stop scroll | scream, impact, abnormal object, immediate danger |
| Setup | Who/where/what state | establishing shot, mid shot, prop close-up |
| Choice | Character decides | face close-up, hand action, eye movement |
| Action | One physical action | run, turn, grab, swing, fall |
| Transformation | Controlled change | light burst, partial reveal, final lock |
| Reaction | Hide hard action or sell emotion | bystander, environment, face, object |
| Result | Consequence of action | dust, broken object, opponent reaction |
| Aftertaste | Emotion, hook, next episode | empty frame, silhouette, teaser |

## Risk Scale

写提示词前先使用这个风险等级表。

| Level | Shot type | Strategy |
|---|---|---|
| L1 低风险 | 静态脸部、慢速推近、道具特写、空镜 | 一条中文提示词通常可用 |
| L2 Medium | walking, turning, simple hand motion, slow camera move | use one reference image and clear movement |
| L3 High | running, falling, weapon swing, two-person blocking, orbit camera | add action arrows, first/last frames, short duration |
| L4 Very High | fight, dance, complex physics, long continuous action | split into sub-shots, use reaction/impact inserts |
| L5 极高风险 | 全身连续变形、多阶段进化、一镜到底动作 | 用光、烟、剪辑伪造连续性；不要依赖一条提示词 |

如果镜头达到 L3+，不要先写一条密集提示词。先把动作拆成阶段，或使用首帧/末帧策略。

## One-Task Rule

Each generated shot should have one main verb.

Bad:

```text
The creature roars, grows larger, grows armor, camera orbits, ground explodes, wings appear.
```

Better:

```text
The creature lowers its head and braces as golden light wraps around its body.
```

If you need multiple verbs, split the shot.

## Required Shot Fields

Use this format for every AI video shot:

```markdown
### S{N} · {time/range} · {beat name} · Risk {L1-L5}

- Shot group:
- Shot group role:
- Purpose:
- Audience focus:
- Information added:
- Emotional shift:
- Reference scan:
- First-frame lock:
- Subject:
- One action:
- Camera:
- Continuity to preserve:
- Evolution in this shot:
- Timestamp rhythm:
- Action arrows:
- Sound cue:
- Transition / stitch:
- Last-frame lock:
- Reference assets:
- 中文提示词：
- 负向 / 避免：
- Acceptance checks:
```

## Field Rules

### Purpose

Write why this shot exists. If the purpose is unclear, delete or merge the shot.

### First-frame Lock

Describe the exact visual state at the start. If it follows another shot, copy the previous shot’s last-frame lock as literally as possible.

### Subject + One Action

Use physical action verbs: turns, grips, steps back, kneels, raises, falls, unfolds, lights up. Avoid abstract verbs like “realizes”, “feels”, “becomes heroic” unless converted into visible behavior.

### Camera

Always specify:

```text
shot size + angle + starting position + ending position + speed + focus target
```

Example:

```text
Medium close-up, low angle. Camera pushes from 2m to 1m in 1.2s, slow and steady, focus locked on the character's eyes.
```

### Continuity to Preserve

List what must not change:

- character identity and outfit
- prop position
- body direction and eyeline
- scene geography
- light direction and color
- damage state
- already activated effects

### Evolution in This Shot

List only what changes in this shot. Keep it narrow.

### Action Arrows

Describe directions even if no visual arrow will be drawn:

```text
body: left-to-right sprint
camera: backward tracking
weapon: low-left to high-right arc
energy: ground-up spiral
eyeline: down to upper right
```

### Transition / Stitch

Choose one:

- hard cut
- match cut
- light flash
- smoke/dust wipe
- object passes lens
- reaction insert
- sound bridge
- same last frame to next first frame

### Reference Scan

写清输入图或参考资产已经承担了什么，避免 Prompt 和图片冲突。

```text
参考图已锁定：主体身份、服装、站位、场景、构图、冷蓝光影。
本镜文字只补：拔刀动作、镜头推进、时间戳节奏、末帧状态。
不要重写：人物身份、服装颜色、场景风格。
```

### Timestamp Rhythm

需要电影感或复杂动作时，按时间戳法写：

```text
时间段 + 其他要素 + 时间描述词
= 节拍在哪 + 画面是什么 + 眼睛看到的时间样子
```

Example:

```text
0.0s-2.0s：角色保持低身位，手按刀柄，镜头缓慢推近；
时间描述：动作几乎停住，肩膀轻微起伏，空气像被压住。

2.0s-3.2s：角色突然拔刀横斩；
时间描述：爆发瞬间速度极快，刀光带出短促拖影。

3.2s-5.0s：刀光掠过后角色停住；
时间描述：动作戛然而止，衣摆和火花慢半拍落下，余韵停留。
```

常用时间描述词：时间仿佛停滞、突然、肉眼难以追踪的速度、运动模糊明显、动作戛然而止、缓缓落下、慢动作微距、缓缓滴落、余韵停留。

## Transformation / Evolution Shots

Never ask for a full clean continuous transformation unless the tool explicitly supports it and the shot is simple.

Use this safer progression:

```text
pre-state
→ activation
→ obscured change
→ partial feature reveal
→ final form lock
→ reaction or afterimage
```

For each phase, allow one change:

- eyes light up
- silhouette enlarges
- claw/weapon/armor appears
- back/wing outline appears
- final body settles

Use遮挡: light burst, dust, smoke, energy fog, petals, data stream, foreground object, lens flare.

## Multi-Shot Continuity

Minimum continuity protocol:

```text
Shot N last-frame lock = Shot N+1 first-frame lock
```

For harder scenes:

```text
Shot N video → extract last frame → use as Shot N+1 reference image
```

For expensive/high-risk scenes:

```text
generate first frame + last frame as still images
→ feed both into video tool if supported
→ 提示词只描述中间运动
```

## 中文提示词模板

文生视频：

```text
维度选择：本镜重点使用 {主体/景别/动作/场景/镜头视角/构图/镜头运动}，不无意义填满所有维度。
镜头：{景别 + 角度 + 起点 + 终点 + 速度 + 焦点}。
主体：{角色/物体} 在 {场景} 中执行 {一个具体动作}。
保持：{必须延续的角色、服装、道具、场景、光线、损伤状态}。
只变化：{本镜唯一允许变化的内容}。
时间戳节奏：{0.0s-1.5s 画面内容 + 时间描述词；1.5s-3.0s 画面内容 + 时间描述词}。
光线与情绪：{光源方向 + 色调 + 气氛}。
声音：{环境音/动作音效/对白，如需要}。
结束状态：{末帧锁定描述}。
```

图生视频：

```text
参考图已锁定：{主体/服装/场景/构图/光影/风格}。
本条提示词只补充：{动作/镜头/时间节奏/末帧状态}。
输入图中的 {主体} 执行 {一个具体物理动作}。
镜头保持 {静止/推近/拉远/跟拍/环绕}，焦点始终锁定 {主体或关键道具}。
时间戳节奏：{0.0s-1.5s 画面内容 + 时间描述词；1.5s-3.0s 画面内容 + 时间描述词}。
保持输入图里的角色身份、服装、场景、光线方向、构图关系和风格质感。
结束时定格在 {末帧锁定描述}。
```

除非工具需要，否则不要重复描述整张输入图。图生视频提示词应重点写运动。

## Cost-Control Strategy

- Use low-res or fast mode to test motion first.
- Generate 2-4 candidates for L3+ shots.
- Grade candidates:
  - A: usable motion, upscale or keep
  - B：画面好但动作弱，修改提示词重跑
  - C: identity/action failure, discard
- Do not upscale failed motion.
- If 3 tries fail, redesign the shot; do not keep adding adjectives.

## Practical Generation Workflow

When actually generating a video, decide whether to combine shots by risk and continuity.

### Combine or Split

Combine shots only when:

- both shots are L1-L2
- the same subject, same camera axis, same scene, same light direction
- the combined action is still simple
- the second shot is a natural continuation, not a new transformation stage

Split shots when:

- either shot is L3+
- a new body part appears, transforms, unfolds, or disappears
- the camera angle changes strongly
- the output must feed the next shot as a reference frame
- failure would waste an expensive generation

Example:

```text
S01 微亮符文 + S02 光柱降临 can be combined for a cheap first test,
because the main visible action is "activation → obscuring light".

S03 蓝图浮现, S04 左臂实体化, S05 面甲/胸口重铸 should stay split,
because each introduces new shape information and high-risk identity changes.
```

### First Step Before Video Generation

Do not start from video generation. Start from locked still assets:

1. final pre-state character image
2. final post-state character image
3. clean environment plate
4. optional storyboard board with arrows
5. first-frame image for the first generated clip
6. planned last-frame image for any L4-L5 clip if the tool supports start/end frames

For transformation/evolution clips, the first practical generation should usually be:

```text
pre-state character in scene
→ activation light/smoke/dust covers the body
```

This tests whether the model can preserve identity, scene, and camera while entering the transformation safely.

### What Images to Provide

For each generated clip, provide the minimum useful references:

| Clip type | Images to provide |
|---|---|
| Simple motion | one first-frame image |
| Character identity | character main view + first-frame image |
| Scene continuity | environment plate + first-frame image |
| Transformation | pre-state character, post-state character, first-frame image, optional last-frame target |
| High-risk continuation | previous shot last frame as the new first-frame reference |

If the video tool only accepts one image, prioritize:

```text
previous shot last frame > first-frame storyboard > character card > scene plate
```

Character cards are for identity. Previous-shot frames are for continuity.

### Role of Storyboards

Storyboards should guide production, not be blindly uploaded for every clip.

Use storyboard boards for:

- deciding shot order
- showing arrows for subject/camera/energy direction
- checking first and last frames before spending video credits
- communicating continuity locks

Use actual video input references for:

- first frame
- previous shot last frame
- target last frame
- character/scene lock images

If the storyboard image is a collage with text, panels, and arrows, do not use it as the main image-to-video reference unless the tool is specifically asked to read it as a planning image. Instead, crop/export the specific panel or regenerate a clean first-frame still.

### Recommended First Trial for a Transformation Scene

For a costly evolution scene, first run a cheap combined activation clip:

```text
Clip A: S01+S02
Input: pre-state character in scene as first-frame image
提示词：角色稳住身体；一个符号亮起；金色光柱下降并遮挡身体；保持场景和站姿不变。
Goal: confirm identity + scene + safe hiding transition.
```

Then continue with split high-risk clips:

```text
Clip B: blueprint appears under light/smoke
Clip C: one body part materializes
Clip D: head/chest lock
Clip E: final form reveal
```

This balances cost and control: cheap test for the transition style, then short precise clips for new visual information.

## Acceptance Checklist

Before generating:

- [ ] The shot has one main action.
- [ ] Risk level is assigned.
- [ ] Camera has start, end, speed, and focus.
- [ ] Continuity to preserve is explicit.
- [ ] Evolution is limited to one or two changes.
- [ ] First and last frames are defined.
- [ ] L3+ shots have arrows or first/last-frame strategy.
- [ ] L4+ shots are split or hidden with transition devices.

After generating:

- [ ] Subject identity stayed stable.
- [ ] Motion reads naturally.
- [ ] Camera did not drift unexpectedly.
- [ ] Last frame can feed the next shot.
- [ ] No visible continuity break in props, light, direction, or damage.

## Common Mistakes

- 只写漂亮画面提示词，但没有执行计划。
- Splitting by 0.5 seconds instead of action phases.
- Asking one shot to perform multiple body changes.
- Forgetting that image-to-video already has a scene; 提示词只写运动.
- Using the same character card as reference for every shot instead of the previous shot’s last frame.
- Trying to fix a high-risk shot with more adjectives instead of redesigning the shot.


## 视频 Prompt 时间码规则

写给小云雀 / Seedance / Kling / 图生视频工具的 `动作节奏` 必须从当前生成片段的 `0.0s` 开始，不使用整集绝对时间码。整集时间码只用于分镜表、剧本定位或镜头总纲。

`动作节奏` 优先使用时间戳法：每个时间段不仅写“发生什么”，还要写“时间看起来怎样”，例如停滞、突然、加速、运动模糊、慢动作、余韵。

例如 S02 在整集里是 10–22 秒，但视频 Prompt 应写：

```text
动作节奏：
1. 0.0s-1.5s：{画面内容}；时间描述：{几乎静止/缓慢蓄力}
2. 1.5s-3.0s：{画面内容}；时间描述：{突然爆发/运动模糊}
3. 3.0s-5.0s：{画面内容}；时间描述：{动作戛然而止/余韵停留}
```

不要写：

```text
1. 10.0s：……
2. 11.5s：……
```


## 视频执行 Prompt 字段模板

所有视频执行版的 `视频生成 Prompt` 代码块必须包含以下字段，且 `台词/旁白` 必须写在 Prompt 内部，而不是只写在文档说明里：

```text
素材盘点：
参考图已经锁定：{主体/服装/场景/构图/光影/风格}
本次文字只补充：{动作/镜头/时间节奏/状态演变}
不重述：{已经由图片清楚提供的信息}
主体动作：
背景动作：
镜头运动：
台词/旁白：
- 3.0s｜主角内心："……"
- 4.5s｜主角低声："……"
- 全段声音设计：……
动作节奏 / 时间戳法：
1. 0.0s-1.5s：{画面内容}；时间描述：{蓄力/停滞/缓慢}
2. 1.5s-3.0s：{画面内容}；时间描述：{突然/爆发/运动模糊}
3. 3.0s-5.0s：{画面内容}；时间描述：{戛然而止/慢动作/余韵}
画面风格：
必须保持：
禁止：不要把台词显示成屏幕文字，不要生成乱码字幕。
```


## 9 图故事版承接规则

镜头故事版默认用 9 张图表达：

- F01 必须是上一镜头最后一张图的完全一致承接图，优先直接复用上一尾帧。
- F02–F09 才是当前镜头内部 8 个动作节点。
- 新镜头第一张图不能只是相似画面，必须锁定上一段的人物、场景、姿态、镜头方向、服装和道具状态。
- 视频 Prompt 仍从当前 clip 的 `0.0s` 开始；F01 对应 0.0s 的承接状态。
