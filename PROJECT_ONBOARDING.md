# AI 影视项目交接入口

本文件帮助新 agent 接手项目。它不是要求重读整套技能库的清单：先检查项目事实，再按任务读取需要的模块。

## 首次接手项目

1. 确认用户指定的项目根目录；不要从历史项目推断新项目路径。
2. 查找并阅读项目根目录中的 `PROJECT.md`。若没有，查看实际目录、README、剧本和代表资产，先复原当前状态；只有确有帮助时才创建 `PROJECT.md`。
3. 确认当前剧本/工作稿、世界观/风格、概念资产、镜头表、故事板/关键帧、视频版本、剪辑工程和音轨的位置。抽查实际文件，避免仅凭过时目录索引判断完成状态。
4. 用 [`PRODUCTION_WORKFLOW.md`](PRODUCTION_WORKFLOW.md) 判断项目所在阶段和前后依赖；只读对应模块。全流程与接手继续时读主流程，单任务直接路由即可。
5. 交接时简要说明当前阶段、已确认事实、仍未解决的问题、最合适的下一步。若用户已要求继续，完成独立可执行工作，不要只回报计划。

## 技能库的职责

[`SKILL.md`](SKILL.md) 是统一入口；[`PRODUCTION_WORKFLOW.md`](PRODUCTION_WORKFLOW.md) 是从创意到交付的阶段地图。

| 模块 | 负责内容 |
|---|---|
| `content-formats/` | 片型、目标受众与交付格式 |
| `screenplay-development/` | 故事开发与剧本大纲 |
| `style-profiles/`、`prompts_structure/world_view/` | 可复用视觉风格与世界观图像规划 |
| `project-structure/` | 项目目录、命名和媒体归档 |
| `shot-planning/` | 拍点、空间调度与可执行镜头表 |
| `prompts_structure/` | 概念、故事板、关键帧、单镜/序列提示词结构 |
| `prompt-execution/` | 图像/视频生产顺序、应用适配、监控、质检和修复 |
| `editing-review/` | 基于成片/时间线的节奏、连续性、补镜和重做判断 |
| `audio-production/` | 对白、音色、配乐、音效、混音和音轨交付 |

## 本机应用路径（使用前复核）

- 图像/视频/剪辑台：`D:\files\code\ai_image_video_generator`
- 音频工作台：`D:\files\code\ai_audio_studio`
- 跨项目技能库：`D:\files\AI_Pipeline\skill\prompts_system`

这些路径只是本机入口，不证明应用/后端正在运行或某工作流已启用。实际生成前检查当前代码、接口、服务状态和模型参数。凭证从用户配置的环境读取，不写进项目提示词或日志。

应用缓存和剪辑台上传目录可以提供运行素材，但项目目录应保留可追溯的提示词、输入参考、生成音频/视频及必要工程副本，除非用户的现有项目约定另有规定。

## 跨项目案例

[`case-studies/rebirth-protocol.md`](case-studies/rebirth-protocol.md) 记录《复生协议》从剧本、概念图、故事板、关键帧、视频到剪辑/声音的过程经验。它仍在制作中；新项目只复用检查方法，不继承它的剧情、风格、镜头号或模型偏好。
