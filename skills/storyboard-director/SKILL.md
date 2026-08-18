---
name: storyboard-director
description: Use when creating, revising, or generating AI-ready storyboards, action previs boards, all-in-one visual reference boards, shot boards, 分镜设定板, 动作分镜表, 全能参考图, or cinematic shot breakdowns with camera, sound, character, environment, lighting, color, arrows, and continuity details.
---

# Storyboard Director

## Core Idea

Create storyboards as **影视前期制作设定板 + 分镜执行板**, not just a grid of pictures. A useful board must let another AI tool, director, editor, or animator understand what to generate, how the camera moves, what is heard, and what must stay consistent.

For AI animation, a storyboard is also a **shot-group design**. Do not accept a grid of attractive panels as a finished storyboard until each panel has a directing task: environment, action, emotion, atmosphere, POV, reaction, or result.

Use this skill whenever the user asks for: 故事板、全能参考、分镜板、shot board、storyboard sheet、即梦/Seedance/可灵参考图、单段剧情可视化、镜头设定板。

## 提示词语言硬规则

- 图像故事板提示词、视频提示词、负向提示词默认全部用中文。
- 不要自动输出英文提示词模板。
- 如目标工具强制英文，先给中文主版本，再附英文备用版，并说明原因。

## Default Output Requirements

- **Language**: 默认使用简体中文。故事板标签、标题、表格、画面内可见文字、可复制的图像/视频生成提示词和负向提示词都用中文，除非用户明确要求英文或目标工具强制要求英文。
- **Readability**: generated visual boards must be high-definition, spacious, and readable. Prefer fewer larger text labels over dense small text.
- **Text strategy**: 图像模型容易把长文字画坏。详细分镜说明放在 Markdown 中；故事板图里只放短简体中文标签、图标、箭头、色板、面板编号和章节标题。
- **Resolution intent**: 生成故事板图的提示词必须用中文明确要求：超高清制作板、线条清晰、面板细节锐利、大字号、不要细小不可读文字。
- **If information is dense**: split output into (1) a visual all-in-one board and (2) a Markdown production sheet. Do not force every detail into the image.

## Required AI Video Storyboard Package

For AI video production, especially when the shot includes complex action, combat, transformation, energy effects, weapon movement, or difficult camera motion, the storyboard deliverable must include four coordinated parts:

1. **Integrated storyboard image**: all shots combined into one clear board image. Each panel should be visually readable, numbered, and arranged in the intended sequence. The board should show how frames connect, not just isolated pretty images.
2. **Action previs sketch**: when action is complex, create a rough action diagram with arrows. Show energy flow, body direction, force, camera move, character travel path, center of gravity, light direction, dust/smoke/effect movement, and start/end pose.
3. **配套中文提示词**：提供与故事板和动作草图对应的中文提示词。把每个重要箭头翻译成自然语言视频指令：主体、一个动作、镜头、连续性锁定、首帧/末帧、参考资产和负向提示词。
4. **Reference assets**: list the image assets needed to run the shot: character cards, scene cards, prop/weapon sheets, first frame, last frame, previous-shot tail frame, storyboard row, and any style reference.

Do not treat a storyboard as complete if it only has written 提示词 or only has pretty panels. The package should make even difficult action practical for image-to-video tools.

## Restriction-Safe Naming Mode

When a generation tool blocks copyrighted names, franchise terms, character names, or sensitive keywords, switch to **restriction-safe naming mode** for all 提示词, visible labels, filenames for generated assets, and storyboard text intended for image/video tools.

Rules:

- Keep the internal Obsidian project notes unchanged if useful for human management.
- For generated images/videos, replace known names with neutral role descriptions.
- Do not mention franchise titles, official character names, logos, signature symbols, or exact protected artifact names in 提示词 or visible board labels.
- Preserve the visual function through generic descriptions: silhouette, costume, age, props, action, mood, and camera language.

Recommended substitutions for the current project:

| 内部名称 | 安全提示词代称 |
|---|---|
| 七龙珠 / 龙珠 | 星珠冒险 / 发光星珠 / 奇幻冒险短片 |
| 小悟空 / 悟空 | 山野尾巴少年 / 黑发尾巴少年 / 山林少年 |
| 布玛 | 蓝发科技少女 / 蓝紫短发少女 / 科技少女 |
| 四星龙珠 | 四星发光珠 / 橙色星珠 |
| 如意棒 | 伸缩金属短棍 |
| 胶囊公司 / 万能胶囊 | 便携科技胶囊 / 压缩胶囊 |

In this mode, visual board headings should use scene names like `镜01｜山屋晨起`, `镜02｜溪边捕鱼`, `镜03｜扛鱼回家`, `镜06｜拳打飞车`, not franchise or character names.

## First Decision

Pick one output mode:

| Mode | Use When | Output |
|---|---|---|
| **Production Sheet** | 用户需要文字分镜或可复用提示词 | Markdown 表格 + 逐镜中文提示词 |
| **Visual All-in-One Board** | 用户需要一张专业参考板图 | 单张故事板图的中文生成提示词 |
| **Action Previs Board** | User needs to clarify body movement, camera movement, force direction, or high-risk action continuity | Rough storyboard sheet with arrows + a Markdown translation |
| **Both** | 用户在搭建 AI 视频流水线 | 先写文字执行板，再写中文图像提示词 |

If the user provides no format preference, default to **Both** for AI video projects.

## Action Previs Board Mode

Use this mode for action-heavy AI video shots where the image does not need to be beautiful yet, but the movement must be unmistakable. It is especially useful before generating costly videos.

Trigger examples:

- 动作分镜、动作预演、动作镜头分镜
- 需要画箭头、镜头移动、重心、攻击轨迹
- 打斗、飞踢、反弹子弹、舌头攻击、奔跑、坠落、变身、进化、起身定格

When the project already contains action-storyboard templates, reuse them as source patterns so fields, annotations, and delivery formats remain consistent.

### Action Previs Visual Rules

- Prefer rough black-and-white pencil storyboard lines over polished concept art.
- The board may be visually imperfect, but must clearly show body motion, camera motion, center of gravity, light direction, and effect direction.
- Use large readable labels and sparse text; put detailed explanation in Markdown.
- For a full action sequence, use 8-12 panels in a 16:9 storyboard sheet.
- For one difficult shot, use 1 large panel plus start/end mini-panels.

### Five-Color Annotation System

| Color | Meaning |
|---|---|
| Red arrows | body movement, limb path, turn direction, weapon/prop path |
| Blue arrows | camera movement: push, pull, orbit, tilt, pan, handheld shake |
| Green marks | center of gravity, body axis, composition focus, negative space |
| Orange arrows | light direction, main light, rim light, reflection |
| Yellow marks | effects: wind, dust, fire sparks, blood ink, petals, shockwave, energy |

For every visual action board, also write a Markdown translation:

```markdown
| Panel | Body action | Camera | Gravity / focus | Light | Effects | AI video 提示词 note |
|---|---|---|---|---|---|---|
```

This translation is required because image models may draw arrows, but video models need the arrows converted into plain language.

## Asset Locking Before Storyboard

For AI video projects, create or reuse an **asset lock pack** before generating the final storyboard. This improves character consistency, prop continuity, and scene readability.

Required assets:

1. **Main Character Turnarounds**
   - one sheet per main character
   - front / side / back full-body views
   - optional face close-up and expression strip if the scene is dialogue-heavy
   - 只使用大字号简体中文标签: `正面`、`侧面`、`背面`、`表情`

2. **Key Prop Sheets**
   - one sheet for important props, weapons, vehicles, creatures, documents, or symbolic objects
   - include front/side/detail views, material notes, scale reference, damage states if relevant
   - 使用短简体中文标签 such as `完整形态`、`受损形态`、`细节`、`比例`

3. **Core Environment Plate**
   - one high-definition clean image of the key location before action
   - include time of day, weather, light direction, color palette, and camera-safe composition
   - avoid characters unless needed for scale

4. **Continuity Notes**
   - list what cannot change when moving from asset sheets to storyboard: hair, clothing, props, light direction, scene geography, damage states.

Only skip asset generation when the user already has usable role cards, prop sheets, and scene cards and asks to reuse them.

Recommended order:

1. Character turnarounds
2. Key prop sheets
3. Core environment plate
4. Written production sheet
5. Visual all-in-one storyboard

## Required Board Sections

Every professional all-in-one storyboard should include these blocks unless the user asks for a simpler version:

1. **Project Header**
   - title, episode/scene, total duration, aspect ratio, genre, style, version/date
   - logline: one sentence describing the scene
   - output target: 即梦 / Seedance / 可灵 / Runway / 剪映 / other

2. **Story Beat Summary**
   - beginning state, turning point, ending state
   - emotional curve: calm → tension → release, etc.
   - continuity anchor: what must match the previous/next scene

3. **Character Design Block**
   - each role: age, silhouette, face/hair, costume, props, expression range
   - strict consistency rules: height ratio, color, accessories, forbidden changes
   - use existing role cards or reference images when available

4. **Environment / Scene Design Block**
   - location, time of day, weather, era, geography, set dressing
   - lighting direction, atmosphere, background depth
   - props and interaction objects

5. **Shot Grid**
   - 4-8 panels for a short scene; 8-12 panels for action or complex rhythm
   - each panel must include image intent plus production metadata

6. **Shot Group / Directing Logic Block**
   - group goal: what the audience should learn or feel after this group
   - shot order: environment → action → emotion/detail → atmosphere/occlusion → POV
   - audience focus and information added by each shot
   - spatial axis and continuity anchor across the group

7. **Camera / Cinematography Block**
   - shot size, camera angle, lens, camera movement, framing, focus behavior
   - movement arrows or trajectory notes if generating a visual board

8. **Sound / Music Block**
   - dialogue, ambient sound, foley, SFX, BGM, silence, emotional audio cue
   - sound transitions between shots

9. **Color / Lighting / Texture Block**
   - palette swatches, contrast level, film stock or visual finish
   - material texture notes: skin, cloth, metal, mist, water, dust, etc.

10. **AI Generation Control Block**
   - reference images to use
   - positive style anchor
   - 负向提示词 / forbidden elements
   - consistency checks and final acceptance checklist

## Shot Group Design

Use this before the shot grid when a scene has multiple shots or when the user asks for AI animation, realistic life moments, travel/action flow, chase, confrontation, emotional reveal, or storyboard thinking.

Core formula:

```text
远景交代环境 → 中景拍人物动作 → 近景 / 特写强化情绪或关键细节 →
遮挡镜头增加氛围和层次 → 主观镜头增加代入感
```

This is a directing grammar, not a mandatory fixed list. A good group may skip one role, but it should never be only repeated wide shots or repeated pretty portraits.

### Shot Group Template

```markdown
## 镜头组 G{N} · {名称}

- 镜头组目标：
- 观众信息增量：
- 情绪曲线：
- 空间轴线：
- 连续性锚点：
- 镜头顺序：
  1. 远景 / 环境：{交代地点、路线、空间关系}
  2. 中景 / 动作：{角色做什么}
  3. 近景或特写 / 情绪：{表情、道具、危险点、发现}
  4. 遮挡 / 氛围：{前景、烟尘、人群、门框、树枝、车窗}
  5. POV / 代入：{角色看到什么、目标在哪里、危险从哪来}
```

### Common Shot Group Uses

| Use case | Recommended group |
|---|---|
| 角色行进 | 路线远景 → 角色中景跟拍 → 手/脚/车灯特写 → 前景遮挡 → 角色 POV |
| 对峙 | 空间远景 → 双方中景站位 → 眼神/手部特写 → 人群或门框遮挡 → 一方主观视角 |
| 情绪揭示 | 环境空镜 → 人物中景 → 脸部近景 → 遮挡式窥视 → 角色看到的对象 |
| 追逐 | 路线远景 → 跟拍中景 → 危险点特写 → 前景高速遮挡 → 追逐者或被追者 POV |
| 奇观揭示 | 小环境远景 → 人物反应中景 → 眼神特写 → 前景遮挡揭开 → 主观视角看奇观 |

### Directing Checks

- If an AI-generated storyboard panel has no shot task, rewrite or replace it.
- If several panels show the same wide view, add a close-up, occlusion shot, or POV before calling it a storyboard.
- If a scene feels flat, ask which layer is missing: environment, action, emotion, atmosphere, or POV.
- If action is hard to understand, keep the shot-group logic for audience comprehension and use action previs arrows for physical execution.

## Per-Shot Fields

For each shot/panel, write these fields. Keep them compact but complete:

| Field | What to Write |
|---|---|
| Shot ID / Time | `S01 · 0-2s` |
| Shot Group / Role | `G01 · 中景 / 动作` or `G02 · POV / 代入` |
| Shot Task | what this panel directs the audience to understand or feel |
| Audience Focus | where the viewer should look first |
| Information Added | what this panel adds beyond the previous one |
| Emotional Shift | how the feeling changes in this panel |
| Visual Frame | what the panel should show |
| Action / Blocking | character movement, gesture, position |
| Camera | shot size, angle, lens, movement |
| Environment / Light | location details, light direction, atmosphere |
| Dialogue | exact line or `(none)` |
| Sound | ambience, foley, SFX, BGM cue |
| Transition | cut, match cut, dissolve, push-in, whip pan |
| AI Notes | required references, continuity locks, avoid items |

## Visual Board Layout

For a one-image all-in-one board, use this layout:

- **16:9 horizontal board** unless user requests vertical.
- **顶部栏**：项目标题、时长、画幅、风格、版本。使用短简体中文标签。
- **Left column**: character cards + props.
- **Center column**: environment concept + camera path / scene map.
- **Right / main area**: shot grid, usually 5-8 panels for a short segment.
- **Bottom strip**: sound design, camera/lens notes, color palette, 负向提示词, checklist.

避免在生成图片里放长段可读文字。生图提示词应要求短简体中文标签、图标、箭头、色板和视觉元信息；详细文字保留在 Markdown 中。

## 即梦全能参考图模式

当用户明确说“只要一张故事板就能生产视频”“即梦全能参考”“一张图全流程”“全能参考图”“用这一张给即梦 / Seedance / 可灵生成视频”时，必须进入此模式。

目标不是普通六宫格，而是一张可以直接作为视频模型参考的工业化前期制作总板。它必须由生图大模型生成，不能用程序、PPT 形状、SVG、火柴人或占位图代替。

### 必须包含的 10 个板块

1. **项目总览栏**：片名、镜头编号、时长、画幅、风格、版本、目标工具。
2. **角色资产栏**：主角和关键角色的定妆 / 三视图 / 局部锚点，注明不可变特征。
3. **道具资产栏**：关键道具、尺寸、材质、状态变化。
4. **场景环境栏**：核心场景图、空间方向、入口出口、光源方向。
5. **镜头故事板序列**：5-8 个核心分镜，必须有镜号、时间、景别、机位、画面要点。
6. **镜头运动 / Blocking 图**：角色站位、移动路线、摄影机路径、视线方向。
7. **声音设计栏**：环境音、拟音、台词入点、音乐情绪、静默点。
8. **灯光与色彩栏**：色板、主光方向、雾、反光、材质质感。
9. **技术规格栏**：画幅、时长、帧率、镜头语言、适配平台、生成策略。
10. **负向约束 / 验收栏**：禁止项、连续性检查、首尾帧锁定。

### 文字策略

- 图中必须有文字，但只能使用大字号短中文标签和短句。
- 不要把长 Prompt、长台词、长表格塞进图里；详细说明放在 Markdown。
- 每个分镜面板至少要有：`镜号 / 时间 / 景别 / 画面要点 / 声音或台词提示`。
- 当用户要求故事板可直接用于视频生成时，每个分镜面板必须显式写出当前画面所属时间段，例如 `0.0-1.0s`、`1.0-2.0s`，不能只写镜号。
- 如果该镜头有旁白或对白，全能参考图必须单独包含“旁白 / 对白时间轴”，并在对应分镜面板里用短句标明旁白或对白入点。
- 生成提示词要明确要求：专业影视工业级排版、清楚分区、大号中文、无乱码、无小字、无画面崩坏。

### 视听语言要求

- 分镜顺序必须有导演意图：建立空间、制造悬念、揭示主体、情绪转折、尾帧承接。
- 不允许只是“漂亮画面拼贴”；每格要说明为什么此时用这个景别、机位、声音和转场。
- 第一格和最后一格必须能分别作为视频首帧和尾帧，除非用户明确不需要首尾锁定。
- 如果用户指出“先拍 A，再带出 B”，必须按揭示顺序设计，不要一开始把所有信息同框摊开。

## 全能故事板图中文提示词模板

Use this structure when generating a board image:

```text
生成一张超高清专业影视故事板制作图，16:9 横版。
所有可见标题和标签必须使用简体中文。
使用大字号、清晰面板边框、锐利线条、宽松排版，不要密集小字，不要不可读文字。
主题：{标题}。时长：{时长}。画幅：{画幅比例}。风格：{视觉风格}。

版式：
- 顶部项目标题栏，放短元信息；
- 左侧为角色 / 道具设定卡；
- 中间为环境概念图和镜头运动示意；
- 主区域为 {N} 个编号电影分镜面板；
- 底部为声音、光线、色板、镜头语言、连续性检查。

场景：
{环境、时间、天气、气氛}

角色：
{角色一致性描述}

分镜面板：
1. {画面 + 动作 + 镜头}
2. {画面 + 动作 + 镜头}
……

声音设计：
{环境音、拟音、音效、对白、背景音乐}

摄影：
{镜头焦段、景别变化、镜头运动、光源方向}

颜色与质感：
{色板、颗粒、材质说明}

连续性约束：
{必须保持一致的角色、服装、道具、场景、光线、方向}

避免：
繁体字，英文标签，长段文字，小到看不清的文字，水印，标志，角色设计不一致，错误道具，错误解剖，多余角色。
```

## Workflow

1. Search existing project notes first when working inside Obsidian.
2. Reuse role cards, scene cards, prior storyboards, and attachments before inventing new canon.
3. Build or confirm the **asset lock pack**: character turnarounds, key prop sheets, and core environment plate.
4. Decide output mode: Production Sheet, Visual Board, or Both.
5. Draft the **Production Sheet** first for precision.
6. 如果需要生成图片，把内容压缩成**中文视觉故事板提示词**，并明确引用已锁定资产。
7. Save generated project images to the project's designated assets or attachments directory unless the user says otherwise.
8. When updating an existing project, add or link the storyboard from the project index note.

## Common Mistakes

- **Only drawing panels**: missing sound, camera, environment, and continuity makes the board weak for video generation.
- **Too much text inside the image**: 图像模型会破坏长文字。细节放在 Markdown 中；故事板图里使用大字号简体中文标签和视觉符号。
- **Text too small**: a board that looks impressive but cannot be read is not usable. Reduce panel count or split into Markdown + image.
- **No continuity anchors**: for AI video, always define what must remain unchanged across panels.
- **No asset lock pack**: generating the final storyboard before role/prop/scene references usually causes drifting faces, costumes, vehicles, and environments.
- **Mixing shot list and final 提示词**: shot fields are for planning; the 最终视觉提示词 is a compressed design brief.
- **Forgetting audio**: include ambience, foley, SFX, dialogue, BGM, and silence.
