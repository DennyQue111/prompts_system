# prompts_system

AI 影视提示词与制作流程库。

跨项目交接和本地工具分工见 [PROJECT_ONBOARDING.md](PROJECT_ONBOARDING.md)。新 Agent 不必通读全部模块：先看 [SKILL.md](SKILL.md) 路由，再读当前任务对应的 skill。

给 agent 的入口是 [SKILL.md](SKILL.md)；本 README 只作为供人快速浏览的目录地图。要让支持技能发现的 agent 稳定读取本库，应引用或安装这个目录下的 `SKILL.md`，而不是依赖 README。

## 模块

| 目录 | 用途 |
| --- | --- |
| `screenplay-development/` | 与用户持续开发创意、人物与剧情，迭代至可交给 shot-planning 的故事大纲。 |
| `content-formats/` | 视频项目类型入口；具体分类与约束维护在 `content-formats/formats.md`。 |
| `style-profiles/` | 可复用的视觉风格技术拆解：线条、材质、光影、颜色、构图与角色渲染。 |
| `shot-planning/` | 从剧本大纲或场次剧本规划分镜，输出可执行镜头表。 |
| `prompts_structure/` | 提示词结构库：世界观、概念设计、单帧、故事板、关键帧、单镜头、序列与表演。 |
| `prompt-execution/` | 镜头实际制作：概念资产、故事板、关键帧、逐镜视频、重试和状态记录。 |
| `editing-review/` | 基于生成视频或初剪时间线复盘，安排试剪、补镜与重做。 |
| `audio-production/` | 角色音色、对白换声、音乐与音效生成、混音及音频轨道交付。 |
| `project-structure/` | AI 短片项目的通用目录、命名和资产组织规范。 |
| `outputs/` | 运行过程中生成的提示词与辅助输出。 |

## prompts_structure

按最终交付物选择结构：

- `world_view/`：世界观视觉宪法和氛围探索。
- `concept/`：角色、实体、场景、道具和 VFX 概念。
- `frame/`、`keyFrames/`：镜头参考帧与关键帧组。
- `shot/`：一个连续镜头的视频提示词。
- `sequence/`：有多个剪辑段落的时间序列提示词。
- `performance/`：角色表演、行为拍子和场景适配。

剧本大纲到镜头表使用顶层 `shot-planning/`。

## prompt-execution

当任务从镜头规划进入实际生成媒体时，先读 `prompt-execution/SKILL.md`。它定义镜头表确认、概念锚图、故事板、关键帧、视频生成、质检和失败处理的顺序。初剪复盘与补镜决策使用 `editing-review/`，需要重做的镜头再返回本流程。

使用本地 `D:\files\code\ai_image_video_generator` 时，同时阅读 `prompt-execution/references/ai-image-video-generator.md`：其中记录 Flux.2 Klein → MiniMax H3 的接口、资产路径和执行限制。当前 MiniMax H3 输出的宽和高必须都能被 32 整除；未传时长时应用默认 8 秒，但单镜头时长可按镜头需要指定。

## audio-production

角色声音、对白换声、背景音乐、音效和混音使用顶层 `audio-production/SKILL.md`。时间线整体观感与声音剪辑关系由 `editing-review/` 复盘；具体音频制作、处理和轨道交付由 `audio-production/` 执行。

## project-structure

项目结构与提示词结构相互配合：`project-structure/` 解决“资产存在哪里、如何命名”，其余模块解决“提示词如何构建和如何执行”。
