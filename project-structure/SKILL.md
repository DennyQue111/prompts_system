---
name: project-structure
description: Universal file structure & naming conventions for Denny's AI short-film projects. Use when starting a new script project, or when an agent needs to know where to place/write files (script, world_view, concept, scenes, export), how to name prompts/images/videos, or what the production workflow is. Generic by design — works for any project (《复生协议》《孢子纪元》or future ones). Concrete example: see references/复生协议_案例.md. Triggers: "新项目怎么建目录", "文件放哪", "命名规范", "按这个 skill 的结构来", "project structure".
---

# Project Structure（AI 短片项目通用结构）

## Overview

本 skill 定义 Denny 所有 AI 短片项目的**通用目录结构、命名规范、工作流管线**。任何新剧本项目都按此结构初始化；任何 agent 接手项目时读本文件即可知道文件该放哪里、该怎么命名，无需重新扫描目录。

**设计原则：概念层与生产层分离**
- `concept/` 放设计（角色长什么样）→ 上游
- `scenes/` 放生产（镜头怎么拍）→ 下游
- 世界观看全局，script 定剧情，export 收成片

## 前期设计开发与正式概念资产

`design_development/` 用于剧本和世界观基础上的前期视觉设计探索。它记录用户提供的参考图、剧情需求分析、设计取舍、探索提示词、探索图和审阅意见，帮助回答“为什么这样设计、是否适合故事和环境”。可按内容建立 `character/`、`location/`、`entity/`、`prop/` 等分类。角色群像可作为一个整体条目管理，不要求每名背景角色都建立独立档案。

`design_development/` 的图属于探索资产，可能包含尚未确认的提案。确认后再将稳定、简洁、适合生成镜头素材的视觉锚点整理到 `concept/`。`concept/` 保存已确认或用于生产约束的角色、场景、实体、道具和特效设计。项目只服务一个短片时，前期探索可以放在该项目目录；多个剧本共享的世界级正式设计放在世界项目的 `concept/`。

前期设计图不采用统一版式。按需要解决的问题组织内容，例如角色辨识、群像差异、空间结构、路线调度、关键道具关系或光线氛围。各视图之间需保持身份、空间拓扑、比例和材质连续。

## 世界观与剧本的关系

**世界观是容器，剧本是容器里的故事。**

- **世界观（world_view/）** = 一个大世界的整体设定：地理、科技、种族、历史、视觉宪法。属于整个世界，全局共享
- **剧本（script/）** = 这个大世界中某个/某些人或生物的一段故事。**一个世界观可以承载多个剧本**（如主线 + 外传/番外）

**对结构的影响（很小，刻意为之）：**
1. `world_view/` 和 `concept/` 是**世界级资产**：同一世界内的多个剧本共享同一套世界观设定和角色/场景/道具设计，不按剧本复制
2. `script/` 下可放多个剧本文件：`Script.md`（主线）+ `Script_{外传名}.md`，或按 `script/{剧本名}/` 分子目录
3. **分场分镜头不因剧本而变**：不同剧本 = 不同场次组，统一按 `scenes/{N}_{缩写}/` 全局连续编号（N 跨剧本递增，不按剧本重置）。每个剧本引用自己的场次区间即可
4. 生产资产（keyframes/sequence/export）按场次存放，天然归属对应剧本

**现有实例**：《孢子纪元》= 单世界观多剧本（主线 + `side_stories/` 铁笼兔灵/机械怪人/烬夜）；《复生协议》= 单世界观单剧本（见 `references/复生协议_案例.md`）。

## 通用目录结构

```
{项目名}/
├── PROJECT.md                  ← ★ 权威结构 + 进度（项目唯一真相源）
├── script/
│   ├── Script.md               ← ★ 剧本（每镜头含 Camera/Movement/Lighting）
│   └── Script_{外传名}.md      ← 同一世界观下的其他剧本（可选，见「世界观与剧本的关系」）
├── world_view/                 ← 世界观视觉宪法（世界级资产，多剧本共享）
│   ├── prompts/                ← ★ 主目录（世界观/MJ 提示词，中英双语）
│   └── images/                 ← 世界观参考图（按幕或主题分子目录）
├── design_development/         ← 前期设计开发（剧本驱动的角色/群像/场景/实体探索）
│   ├── design_brief_v001.md    ← 设计依据、参考分析、已选方向与待确认项
│   ├── character/{name}/       ← 单角色或角色群像的探索图与提示词
│   ├── location/{name}/        ← 地点空间、氛围、路线与结构探索
│   └── entity/{name}/          ← 非人实体等剧情资产的探索
├── concept/                    ← 概念设计（世界级资产，多剧本共享；每项 = 一个文件夹）
│   ├── character/{名字}/       ← SOUL.md（灵魂定义）+ image/ + prompt/
│   ├── entity/{name}/          ← 非人实体：image/ + prompt/ + reference/
│   ├── location/{Name}/        ← 场景：image/ + prompt/ + ref/
│   ├── prop/                   ← 道具：全量文档 + 单道具文件夹
│   ├── vfx/{name}/             ← 特效：image/ + prompt/ + reference/
│   └── poster/                 ← 海报概念
├── scenes/
│   └── {N}_{缩写}/             ← 每场一个文件夹（N=全局序号跨剧本递增，缩写=英文主题）
│       ├── plate/              ← 实拍素材 plate（按镜头编号归档；仅当场次含实拍素材时使用）
│       ├── storyboard/         ← ★ 所有分镜图像统一归档于 image/（单镜/多镜/特效状态板）
│       │   ├── image/          ← 故事板图像唯一归档目录
│       │   └── prompts/        ← 故事板生成提示词（可选）
│       ├── keyframes/          ← ★ 关键帧资产：prompts/ + image/（按用途分类）
│       │   └── image/
│       │       ├── singles/    ← 单镜头正式关键帧
│       │       ├── entity_refs/← 镜头专用实体形态/尺度参考
│       │       └── process_refs/← 非故事板式的辅助特效/形态参考
│       ├── layout/             ← 场景空间结构参考 + Sculta .sculta/.glb/各向预览/蓝图；复杂编辑需要时可用 Blender .blend
│       │   ├── structure_reference/ ← 整体透视、尺寸俯视、立面/剖面、人物比例与结构假设
│       │   └── sculta_v001/     ← 对照通过的生产 layout 与视图导出（按版本递增）
│       ├── frameRef/           ← 全彩单帧 look reference（prompt/）【可选】
│       ├── location/           ← 场景设计：images/ + prompts/ 【可选】
│       ├── sequence/           ← 镜头视频生成记录与成片
│       │   ├── prompts/        ← 按镜头和版本保存提示词、请求参数、生成记录
│       │   ├── video/
│       │   │   └── {SHOT_ID}/  ← 一个镜头一个目录；目录内直接放各版本视频
│       │   │       ├── {SHOT_ID}_{model}_v001.mp4
│       │   │       └── qa_frames/
│       │   │           └── v001/ ← 该版本的抽帧质检图
│       │   └── edited/         ← 跨镜头剪辑/合成版本
│       ├── shot/               ← 单镜头视频 prompt 【可选】
│       └── {缩写}.pur          ← 剪辑工程文件
├── export/                     ← 成片（final/ 放定稿）
└── reference/                  ← 项目级参考图（structure/ world_view/ 等）
```

## 命名规范（通用）

**场次目录**：`{N}_{缩写}` — `1_CAD`、`2_FWW`（缩写 = 该场英文主题首字母，如 Crisis And Death → CAD）
**镜头编号**：`{缩写}_{4位镜号}` — `CAD_0010`；多镜头区间 `CAD_0010-0040`
**提示词文件**：`{Name}_{type}_{model}_v{N}.txt|md`
- `Name`：对象名，PascalCase — `Xiaowu_CombatSuit`
- `type`：`concept` / `keyframe` / `sequence` / `frame` / `single_shot` / `location` …
- `model`：`gemini` / `gpt` / `jimeng` / `midjourney`(mj) / `seedance`
- 方向词可插入 type 位置：`text_to_image`(t2i) / `image_to_image`(i2i) / `finalframe` / `background` / `topdown`
- 版本：`v001`、`v002`… **永不覆盖旧文件，永远开新版本号**

**硬规则**：
- 图片文件名 = 对应 prompt 文件名（一一对应，方便校对）
- Gemini / GPT prompt 用英文（英文更准）；Jimeng（即梦）i2i 用中文；MJ 用英文
- 文件名用英文/拼音（中文名场景可用中文目录，如 `character/小武/`）

### 关键帧与视频目录细则

- `storyboard/image/` 是故事板图像的唯一归档目录：单镜、多镜，以及为复杂特效制作的单镜状态变化板都放这里；不得放入 `keyframes/image/`。`storyboard/prompts/` 可存对应提示词。
- 故事板文件名：`{SHOT_ID或镜头区间}_{可选用途}_storyboard_{model}_v{NNN}.{ext}`，例如 `FWW_0010-0050_storyboard_gpt_v001.png`、`ACT2_0100_camera_growth_storyboard_gpt_v003.png`。文件名需体现对应镜头号/区间、`storyboard`、生成模型和版本；有多个用途时可加简短用途词区分；新版本递增，不覆盖旧版。
- `keyframes/image/singles/` 放可作为镜头首帧/构图依据的完整单镜关键帧；storyboard 裁格不放这里。
- `keyframes/image/entity_refs/` 放与具体镜头状态匹配的实体单体参考图；`process_refs/` 仅放非故事板式的辅助特效/形态参考。多格、按顺序表达状态或变化的图均属于 storyboard，归档到 `storyboard/image/`。
- `sequence/video/` 按镜头号建目录，而不是按模型或全局版本建目录。一个镜头的全部模型输出版本并列放在 `sequence/video/{SHOT_ID}/`，文件名带模型与版本，例如 `FWW_0090_minimax_h3_v010.mp4`。
- `plate/` 用于存放该场次中每个镜头涉及的实拍素材（原始视频、照片或选定的实拍片段）；按镜头编号分子目录归档，例如 `plate/TIDE_0010/`。素材文件名带镜头号、简短内容说明和版本/机位信息，保留原始文件，不与 AI 生成的 keyframe、storyboard 或成片混放。若场次没有实拍素材，可不创建此目录。
- 实拍 plate 与生成资产按镜头号对应：`plate/{SHOT_ID}/` 保存实拍来源，`keyframes/`、`storyboard/` 保存规划/生成参考，`sequence/video/{SHOT_ID}/` 保存生成视频及 QA 帧。提示词或请求记录应注明 plate 的具体用途（例如身份/表演、动作、机位、构图或环境参考），并按目标模型的真实输入能力决定是否传入；不得仅因素材放在 `plate/` 就假定它已提交给模型。
- 视频质检抽帧放在对应镜头目录的 `qa_frames/v{NNN}/`，例如 `sequence/video/FWW_0090/qa_frames/v010/frame_3.0s.png`。QA 帧是从视频抽取的检查样本，不是 keyframe，也不回填到 `keyframes/image/singles/`。
- 如果旧项目的 QA 图无法可靠对应镜头/版本，不要猜测归档；先保留原位置并标记待整理。历史视频迁移时同步更新 prompt JSON 中的相对 `output` 路径。
- 跨镜头剪辑成片仍放 `sequence/edited/`；不要将多个镜头的合成视频误放入单镜头目录。

## 工作流管线（文件流向）

```
项目盘点与故事/剧本
  → world_view/（需要时确定世界观视觉方向）
  → concept/（角色/实体/场景/道具/VFX 概念锚点）
  → scenes/{N}/（场次、镜头表和生产资产）
      → layout/structure_reference/（需要空间锁定时：场景三维结构参考）
      → layout/sculta_vNNN/（Sculta layout 对照校准）
      → layout/shot_blocking/（逐镜演员/道具/相机位置及机位图；如项目需要）
      → storyboard/（可选：布局、动作阶段或复杂特效状态）
      → keyframes/（正式镜头画面与镜头专用参考）
      → sequence/video/{SHOT_ID}/（视频版本与 QA 抽帧）
      → sequence/audio/（对白、音乐、音效和 stems）
      → sequence/edited/（剪辑版本与工程）
  → export/（检查并交付的成片）
```

具体项目的图像/视频/音频模型不在通用目录规则里固定。以用户选择和项目现行约定为准；开始生成前核对目标应用当前支持的输入、尺寸/时长、参考图、锁帧、任务查询和输出路径，并读取对应提示词模板与执行适配说明。

## Storyboard 定位

**Storyboard 是保留流程，两个核心用途：**

1. **视频生成前的镜头确认**：在生成视频前确认每个镜头的情况（构图/内容/衔接），是镜头规划的预览工具
2. **直接作为参考生成视频**：storyboard 图可以直接作为 reference 输入视频模型生成视频

**注意（历史经验）**：线稿故事板只表达镜头布局和动作，视频模型仍可能把线稿形状当成角色/场景外观。因此：
- 作为镜头确认/规划工具 → 无碍，放心用
- 直接作为视频生成参考 → 注意角色外观漂移风险，必要时叠加 `concept/` 全彩角色图约束
- 若项目有 Blender/空间白模，以其约束拓扑和位置；没有白模时，以已确认场景概念、镜头空间计划和前后镜连续性共同确定空间，不强制新增 Blender 环节。
- 对结构和比例影响明显的重复场景，应先完成 `layout/structure_reference/` 多视图结构校准，再完成 Sculta layout 和逐镜机位 blocking；机位图只约束画面空间，不作为角色/场景外观设计来源。

## 使用方式

1. **新项目**：按「通用目录结构」初始化目录并写 `PROJECT.md`；若世界观已有其他剧本，核实后复用 `world_view/` + `concept/`，只新增自己的剧本和场次
2. **命名**：所有新文件按「命名规范」生成
3. **找文件/放文件**：按目录结构定位；不确定时读项目自己的 `PROJECT.md`
4. **全流程案例**：技能库根目录 `case-studies/rebirth-protocol.md` 记录《复生协议》的制作过程经验；只复用方法，不继承其具体设定和工具偏好。

## References

- `references/复生协议_案例.md` — 《复生协议》的目录实例与遗留结构说明；具体文件树可能过期，以项目 `PROJECT.md` 和当前文件为准
- `references/复生协议_full-tree.md` — 自动生成的历史文件树，仅在查旧目录时读取
- `scripts/generate_tree.py` — 重新生成 full-tree（`python3 scripts/generate_tree.py --project-path <项目路径>`）
