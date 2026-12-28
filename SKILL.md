---
name: prompts-system
description: 统筹 AI 影视项目从创意、剧本和分镜，到视觉开发、镜头生成、剪辑、声音与成片交付。用户要启动新项目、继续制作、执行某个阶段或复盘成片时使用。
---

# AI 影视制作主流程

这是跨项目的制作主 skill。目标是让 agent 看懂项目目前走到哪一步，调用必要的专业模块，交付可检查的阶段成果，并把已批准的内容可靠地传到下一阶段。不要把整个目录一次读完；按当前任务渐进加载。

## 开始工作前

1. **定位项目**：使用用户给出的项目路径。先读项目 `PROJECT.md`（若存在），再对照实际目录、最新剧本、镜头表、时间线和资产。不要把本 skill 中的历史案例当成新项目事实。
2. **判断工作模式**：新项目/全流程启动、接手继续、单阶段制作、已有成片复盘。用户只要求一个阶段时，只做该阶段和必要的前置核对；用户明确要求完整流程时，按 [`PRODUCTION_WORKFLOW.md`](PRODUCTION_WORKFLOW.md) 持续推进。
3. **确认当前事实**：区分用户已确认内容、当前工作稿、agent 推断和待确认问题。沿用合格且已批准的资产；不要因接手或重启项目而重做。
4. **记录进度**：项目有 `PROJECT.md` 时，沿用其结构记录阶段、当前版本、已确认结果、未解决问题和下一步。没有时按需创建，避免把生产状态只留在聊天里。

## 全流程阶段路由

| 当前任务 | 主模块 | 典型阶段成果 |
|---|---|---|
| 开发故事、人物弧光、剧本大纲 | [`screenplay-development/SKILL.md`](screenplay-development/SKILL.md) | 可交给分镜的故事大纲或剧本 |
| 确定视频形态、受众、时长与交付条件 | [`content-formats/SKILL.md`](content-formats/SKILL.md) | 明确的内容规格 |
| 视觉风格与世界观参考 | [`prompts_structure/world_view/SKILL.md`](prompts_structure/world_view/SKILL.md)、[`style-profiles/`](style-profiles/) | 可复用的视觉方向与风格锚点 |
| 新建/整理项目目录与命名 | [`project-structure/SKILL.md`](project-structure/SKILL.md) | 项目目录、命名规则与项目索引 |
| 从剧本拆场次、拍点和镜头 | [`shot-planning/SKILL.md`](shot-planning/SKILL.md) | concepts 与 shot breakdown |
| 先校准场景空间，再制作镜头机位/故事板 | [`scene-spatial-design/SKILL.md`](scene-spatial-design/SKILL.md) → `prompt-execution` | 多视图三维结构参考、Sculta 对照通过的空间 layout、逐镜机位图 |
| 组织图片/视频提示词 | [`prompts_structure/SKILL.md`](prompts_structure/SKILL.md) | 对应交付物和模型的提示词 |
| 生成概念图、故事板、关键帧和视频 | [`prompt-execution/SKILL.md`](prompt-execution/SKILL.md) | 已检查并归档的生成资产 |
| 查看成片、时间线、缺镜与节奏 | [`editing-review/SKILL.md`](editing-review/SKILL.md) | 按优先级排列的剪辑/补拍方案 |
| 角色声音、对白转换、配乐、音效和混音 | [`audio-production/SKILL.md`](audio-production/SKILL.md) | 可试听、可追溯并已放入时间线的音轨 |

全流程顺序、阶段交接与质量门见 [`PRODUCTION_WORKFLOW.md`](PRODUCTION_WORKFLOW.md)。《复生协议》的完整制作经验见 [`case-studies/rebirth-protocol.md`](case-studies/rebirth-protocol.md)；它是进行中的案例，不是新项目必须照搬的风格或技术方案。

## 阶段交接原则

- 剧本中的事件、人物选择和台词是剧情依据；镜头表把它们转成观众需要看到的动作、信息、情绪和空间关系；提示词把已确认的镜头意图编译成模型能执行的内容。不要让提示词替代剧本或镜头设计。
- 概念图锁定主体/环境身份，故事板表达画面布局和动作阶段，关键帧表达具体画面，视频提示词和参考图共同约束运动。阶段资产职责不可混淆。
- 镜头生成完成不等于通过；按模型/应用适配说明检查实际输出，再看片或试听。剪辑复盘基于成片和真实时间线，不能只看镜头表。
- 用户确认点设在会影响后续大量工作的创作决策上，例如故事方向、镜头表、风格锚点或批量生产前的代表性样片。用户已明确授权继续时，不重复索要同一确认；可推断的小选择直接做并注明。
- 执行外部服务或本地生成器前，核实当前接口、模型、参数和服务状态。模型限制只写在对应适配说明中；不要把某一个工具的默认值推广到其他工具。
- 对已有批准资产做新版本，不静默覆盖；提示词、图片、视频、音频与剪辑工程要有版本和项目内归档路径。

## 本地工具

本 skill 不携带 API 凭证，也不保证某个服务当前运行。工具路径与接口可能变化：开始调用前先检查用户指定应用的代码、README、服务状态和当前工作流。若使用本地 `ai_image_video_generator`，按需读取 [`prompt-execution/references/ai-image-video-generator.md`](prompt-execution/references/ai-image-video-generator.md)；音频工作台以 [`audio-production/SKILL.md`](audio-production/SKILL.md) 记录的路径为起点并再次核实。

`README.md` 是供人浏览的目录地图；Agent 的规范入口是本文件。

把本 skill 交给其他 agent 时，提供整个 `prompts_system` 目录并保留子目录结构；仅复制本文件会导致专业模块和 references 无法读取。
