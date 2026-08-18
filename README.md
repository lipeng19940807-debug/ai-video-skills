# AI Video Skills

一套面向中文 AI 视频工作流的 Codex / Agent Skills，覆盖前期策划、角色资产、镜头设计、故事板、连续性审核、高清动作草图与小云雀生成执行。

## 包含的 Skills

| Skill | 用途 |
|---|---|
| `ai-video-production` | AI 视频全流程总控：策划、资产、生成、剪辑、发布与复盘 |
| `ai-video-character-card` | 角色卡、三视图、表情动作库、声音与一致性规则 |
| `ai-video-shot-design` | 镜头拆解、动作节奏、机位运动、首尾帧锁定与五色箭头 |
| `storyboard-director` | AI 可执行故事板、分镜设定板和全能参考图设计 |
| `ai-video-image-storyboard` | 用图像生成模型制作高清故事板、动作草图和动作箭头图 |
| `ai-video-continuity-audit` | 审核脚本、资产、分镜、参考图与视频 Prompt 的连续性 |
| `xyq-nest-skill` | 通过小云雀 API 生成、编辑、续写和下载图片或视频 |

## 推荐工作流

```text
创意 / 剧本
→ ai-video-production
→ ai-video-character-card
→ ai-video-shot-design
→ storyboard-director
→ ai-video-image-storyboard
→ xyq-nest-skill
→ ai-video-continuity-audit
```

实际使用时按任务选择 Skill，不要求每次都走完整链路。连续性审核可在资产、故事板、视频执行 Prompt 和成片阶段反复运行。

## 安装

将需要的 Skill 文件夹复制到个人 Skill 目录：

```bash
git clone https://github.com/lipeng19940807-debug/ai-video-skills.git
mkdir -p ~/.codex/skills
cp -R ai-video-skills/skills/* ~/.codex/skills/
```

也可以只复制单个 Skill：

```bash
cp -R ai-video-skills/skills/ai-video-production ~/.codex/skills/
```

复制完成后，重新打开 Codex 任务，让 Skill 列表重新加载。

## 小云雀配置

只有 `xyq-nest-skill` 需要额外配置。先设置环境变量：

```bash
export XYQ_ACCESS_KEY="你的访问密钥"
```

不要把真实密钥写入仓库、`SKILL.md` 或提交记录。

## 目录结构

```text
ai-video-skills/
├── README.md
└── skills/
    ├── ai-video-production/
    ├── ai-video-character-card/
    ├── ai-video-shot-design/
    ├── storyboard-director/
    ├── ai-video-image-storyboard/
    ├── ai-video-continuity-audit/
    └── xyq-nest-skill/
```

## 使用约定

- 默认使用简体中文输出说明与生成提示词。
- 视频故事板和动作草图优先使用图像生成模型制作高清参考图。
- 先锁定角色、场景和道具资产，再制作镜头与故事板。
- 视频执行 Prompt 使用当前片段内部时间点，从 `0.0s` 开始。
- 上传或发布前再次检查隐私信息、密钥和本机路径。

## 更新方式

本仓库是打包副本。源 Skill 更新后，需要将对应目录重新同步到 `skills/` 并提交。
