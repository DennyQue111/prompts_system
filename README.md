# prompts_system

AI 影视项目的跨项目制作方法库，覆盖从故事开发到成片交付。

## 从哪里开始

- Agent 入口：[`SKILL.md`](SKILL.md)
- 全阶段流程与交接条件：[`PRODUCTION_WORKFLOW.md`](PRODUCTION_WORKFLOW.md)
- 新项目/接手项目：[`PROJECT_ONBOARDING.md`](PROJECT_ONBOARDING.md)
- 真实项目流程案例：[`case-studies/rebirth-protocol.md`](case-studies/rebirth-protocol.md)

无需通读全部文件。先定位当前阶段，再读取相应模块及它指向的必要 reference。

把本系统交给其他 Agent 时，请提供整个目录并保留子目录结构，不要只复制顶层 `SKILL.md`。可附上这段启动说明：

> 使用这个 `prompts_system` 目录作为 AI 影视制作工作流。先读 `SKILL.md`，根据任务读 `PROJECT_ONBOARDING.md`、项目 `PROJECT.md` 和 `PRODUCTION_WORKFLOW.md` 中相关部分；从实际文件判断项目当前阶段，只加载该阶段及必要前置模块。沿用已确认的剧情、风格、资产和模型选择；做完后归档产物、更新项目进度，并说明 QA 结果和下一步。

## 模块地图

| 模块 | 主要用途 |
|---|---|
| `content-formats/` | 短片、广告等内容规格 |
| `screenplay-development/` | 故事构思与剧本大纲 |
| `style-profiles/`、`prompts_structure/world_view/` | 视觉风格与世界观参考 |
| `project-structure/` | 目录、命名、素材组织 |
| `shot-planning/` | 从剧本拆到镜头表 |
| `prompts_structure/` | 概念图、故事板、关键帧、单镜/序列提示词 |
| `prompt-execution/` | 生成执行、应用接口、质检和修复 |
| `editing-review/` | 时间线与成片复盘 |
| `audio-production/` | 对白、音乐、音效、混音和音轨交付 |

`prompts_structure/` 下的 `_archive/` 文件仅作历史参考，不作为默认模板。具体项目设定与进度只从该项目自己的文件读取。
