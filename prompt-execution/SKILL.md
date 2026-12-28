---
name: prompt-execution
description: 调度剧本到成片的镜头级生产流程，管理阶段顺序、确认门、视觉锚点、生成执行、质检、失败处理和状态记录。Use when the user asks to 跑剧本、生成镜头、继续项目或复盘制作流程。
---

# Prompt Execution

本 skill 定义与视频模型无关的生产流程：**先做什么、何时确认、如何检查、失败后怎么处理、经验记到哪里**。

- `prompts_structure` 定义各视频模型的提示词组织、动作/镜头写法、对白与负面约束写法。执行时按镜头类型和模型选择对应模板；本 skill 不复制模板正文或提示词段落规范。
- 本 skill 的模型适配说明只记录生产执行差异，例如参考图/首尾帧的绑定能力、任务提交字段、输出位置、状态查询与轮询方式。
- 图像资产、应用接口或特定项目的额外步骤由 `references/` 下的专题说明提供。
- 用户提供现成短视频素材并要求据此制作不同版本的 TikTok 产品视频时，另读 [`references/tiktok-product-video-from-footage.md`](references/tiktok-product-video-from-footage.md)，按其中的素材分析、卖点证据边界、改编、资产制作和交付步骤执行。
- 对剧情/动作连续性要求低、以产品和简短使用演示为核心的 TikTok 产品视频，可评估使用 [`references/tiktok-product-sequence.md`](references/tiktok-product-sequence.md) 的 sequence 轻量模式；满足适用条件时允许按整段或 A/B 段一次提交，而不是逐镜提交。该模式仍执行剧本、镜头规划、资产职责、生成后质检和记录要求。
- 现有视频提示词结构：连续单镜路由到 `prompts_structure/shot/<model>.md`；含剪辑的 sequence 路由到 `prompts_structure/sequence/<model>.md`。MiniMax 和 Seedance 的提示词差异只维护在各自模板里。
- When the screenplay and world have a working draft but character/location design is not approved, use [`screenplay-development/references/design-concept-development.md`](../screenplay-development/references/design-concept-development.md) for narrative-driven early design: extract story requirements, analyze user-selected references, explain keep/adjust/new decisions, and create annotated exploration boards. Only after review derive production concepts for keyframe/video generation.

当用户要求复盘已有镜头或初剪，先按 [editing-review/SKILL.md](../editing-review/SKILL.md) 检查成片并形成修改清单；新增或重做镜头再回到本流程。

## 生产流程

本 skill 从已存在的故事/剧本和世界观设定进入视觉生产。阶段顺序为：**世界观与剧情设定 → 前期设计概念 → 用户审阅/确认 → 生产概念图 → 镜头规划 →（空间密集/重复场景）场景三维结构参考 → Sculta 场景 layout 对照 → 逐镜摆机位并导出机位图 → 故事板或关键帧 → 视频**。前期设计概念用于回答设计为什么成立，按 `screenplay-development/references/design-concept-development.md` 提取剧情需求、审阅用户参考、提出取舍并制作探索板；用户确认前期方向后，才把稳定造型整理为可直接供图像/视频模型使用的生产概念图。生产概念图须按 `prompts_structure/concept/` 对应角色、实体、场景或道具结构制作，不能以单张气氛图或探索板替代。场景需要空间锁定时，先按 [`scene-spatial-design/SKILL.md`](../scene-spatial-design/SKILL.md) 建立整体透视、尺寸俯视、立面/剖面、人物比例等结构参考，再由 [`references/sculta-layout.md`](references/sculta-layout.md) 建 Sculta layout 并逐视图对照；通过后再按本 skill 下方故事板/关键帧路线摆机位。该结构参考解决空间拓扑与尺度，不替代场景概念图的外观职责。镜头表由 [`shot-planning/SKILL.md`](../shot-planning/SKILL.md) 建立或复核。接手时复核项目最新状态；用户已确认/授权的内容不重复询问。

当场景需要可执行的空间白模来规划站位、动线、遮挡或机位时，在场景/相关角色概念图确定后、故事板或关键帧制作前，默认调用 [`scene-spatial-design/SKILL.md`](../scene-spatial-design/SKILL.md) 先产出并校准结构参考，再按 [`references/sculta-layout.md`](references/sculta-layout.md) 使用独立 Sculta CLI 建模与检查。结构参考和 Sculta 各视图通过空间审查后，才逐镜摆演员/道具/相机，导出机位图并生成故事板/关键帧。将 GLB 加入同一 Free Canvas 项目的 Director Stage，并在旁边放置相关人物/实体与场景概念图参考节点。用户确认过的旧 layout 要保留用于比较，不要覆盖。Sculta 负责几何脚本执行；概念图理解、空间推断、脚本编写和输出审查由执行者完成。

场景三维结构参考默认整理成一张可读的多视图设计板，参考 `scene-spatial-design` 中 PKQ01 v005 的格式：整体剖切、俯视布局、关键区域立面/剖面、人物与家具比例、统一地标编号与图例。根据场景需要调整排版或补充独立图；尺寸未知时标注待定。先核对各视图的一致性和物理合理性，再建模；确认入口净宽、家具及人物代理位置，不能只看一张漂亮的透视图。

### TikTok 产品视频（素材改编项目）

先按上述专题流程分析用户素材，再把确认后的项目约束、剧本和镜头表交回本生产流程。该专题负责产品素材识别与短广告形态适配；本文件继续负责通用阶段状态、图像/视频生成、质检和失败处理。

1. **核实当前生产状态**：从项目资料确认剧本版本、场次、镜头表、已有概念图/故事板/关键帧、已完成视频版本和用户确认的模型。不得仅凭文件夹存在推断资产已批准或已用于时间线。
2. **确认镜头计划**：检查镜头是否有明确的剧情任务、动作、景别/运镜、时长和连续性。缺少或失效时按 [shot-planning/SKILL.md](../shot-planning/SKILL.md) 更新 `concepts + shot_breakdown`；在用户要求先审镜头表时，得到确认后再做后续批量生成。单镜修订不影响其他镜头时，只更新受影响部分。
3. **定义视觉方向与生产工具**：沿用项目已确认的视觉风格、图像生成器、视频模型和目标应用。只有风格或工具尚未决定且会影响大量资产时，才用代表样片确认；已确认风格保持一致，除非用户要求更改。
4. **准备缺失的概念锚点与结构参考**：根据已确认镜头表，补齐本批需要的角色、场景、entity、道具和 VFX 概念。优先复用并检查已批准资产，不因单镜生成问题而整体重做。场景概念图按项目阶段与具体机位设计：总体环境布局描述拓扑/地标，镜头视图描述摄影机实际能看到的区域；两者不可混用。若结构/尺度/家具位置会影响多镜或关键 blocking，调用 [`scene-spatial-design/SKILL.md`](../scene-spatial-design/SKILL.md)，先产出整体透视、俯视尺寸图、必要的立面/剖面和人物比例参照，再在 Sculta 中建立并对照验证 layout。通过后才进入机位 blocking。需要户外空间拓扑时，可使用俯视总图/平面图；固定摄影点四向 HDR 只在能解决机位前后景时使用，且不可代替总体地图。详见 `prompts_structure/concept/location/README.md`、[references/pipeline.md](references/pipeline.md) 和对应应用适配文档。
5. **选择视觉锚点/执行路线**：常规制作逐镜选择关键帧路线或故事板路线；关键帧不是每镜必需。符合 [`references/tiktok-product-sequence.md`](references/tiktok-product-sequence.md) 条件的产品演示，可以在镜头表确认后切换到 sequence 轻量路线，以段落级参考图与提示词执行；此时不要求为每镜制作独立关键帧或故事板。
   - **关键帧路线**：适用于需要精确首帧、构图或已确认画面的镜头。生成前必须完成空间预检：定位镜头在场景概念图中的方位/视图，明确摄影机站位、朝向、轴线与高度，逐项列出前景/中景/背景、画内/画外主体、人物朝向和动作的画面方向；特写还要核对前镜中该人物/实体身体部位或道具的姿态、位置、握持和接触状态，再按新机位重判背景。核对前后镜头及人物、实体、道具和环境概念图后，将结论写入镜头表的 `camera`、`continuity`、`reference_images`（必要时增加 `spatial_plan`）才生成完整关键帧。生成后复核空间、身份/造型、尺度、透视、左右侧别与环境状态。细则见 [references/pipeline.md](references/pipeline.md)。若场景方位、机位轴线或前后景无法从项目资料确定，暂停并向用户确认；不得猜测生成关键帧或视频。
   - **故事板路线**：适用于复杂连续运镜、多个全彩关键帧构图互相冲突、或关键帧易使连续镜头看起来像剪辑片段的情况。故事板主要负责画面 layout：标明主体/角色/entity/道具在各阶段的位置与相互关系、动作状态/方向、景别和摄影机运动。场景有已校准的 Sculta layout 时，先在 layout 中摆好本镜头演员/道具和相机，并导出机位图；生图时必须同时传入机位图、相关角色/entity/道具生产概念图和场景生产概念图。提示词明确机位图只负责构图/投影/位置/遮挡，概念图负责外观，结构图/layout 负责拓扑/尺度。不得让灰模或预览材质进入最终外观。**每格独立生成前都必须像关键帧一样先做空间预检**：依据场景结构参考/平面布局、已确认的站位和上一镜头，明确摄影机位置与朝向、轴线、景别/高度、前景/中景/背景、画内外主体位置、人物朝向及动作屏幕方向；逐项核对门、墙、家具等固定地标和人物/道具接触关系。预检结论要写入该格生成提示词，必要时回填镜头表 `camera`、`continuity` 或 `spatial_plan`。遇到站位或轴线冲突先解决再生成，不能靠逐格生图猜测空间。每格完成后再逐一核对相邻镜头与 layout，确认同一场景中的角色没有无动作依据地换位、穿越轴线或改变与固定地标的距离。故事板不能替代概念图，也不能成为外观权威；必须与已批准概念图保持视觉兼容，避免使用相反的角色轮廓、服装/道具、头身比例、场景拓扑、镜头轴线或显著色块。黑白线稿可以简化细节，但要保留识别主体所需的轮廓、体型、服饰剪影和空间关系。生成分镜后逐格与概念图对照；若模型可能把差异带进视频，先修正故事板再生成。
     角色/entity/道具必须继续提供独立且已确认的概念图；场景必须继续提供一致的场景概念图。视频提示词明确区分参考图职责：故事板管布局与动作，概念图管其对应主体的身份、轮廓、形态、服装、材质和细节，场景概念图管环境外观、色调与光线。若故事板与概念图冲突，按概念图校正外观、按故事板保留布局动作；不得把冲突图直接提交并期待提示词完全抵消。不得仅因有故事板就省略角色、entity 或场景概念参考。不必为满足流程强行补彩色关键帧。
6. **制作与检查故事板（如采用）**：无论单镜头、sequence、多镜头还是特效状态故事板，均须逐格生成独立图片，逐格检查内容与前后衔接后，再用本地确定性图像处理合并。禁止要求 GPT 或其他生图模型一次性直出整张多格故事板。保留单格原图与合成图；拼版不拉伸、不重绘、不改格内内容。每格统一画幅比例与明确阅读顺序。默认使用清晰、高对比度的黑色线稿，轮廓、朝向、手势和特效动作一眼可辨，细节从简；不使用过淡、发灰或松散到无法辨认动作的线条，不使用彩色或灰阶填充。格数由关键动作、运镜和特效阶段决定，不设固定数量；重要特效须展示其出现、运动方向、交互或结果。提交前必须检查分格不会在合成图/提示词中被误解为同一时刻的多个叠加状态。若视频动作顺序重要，提示词应写清每格对应的独立时间窗与状态转换（如“0–2 秒仅呈现第1格；2–5 秒由第1格连续转为第2格；5–8 秒保持第3格结果”），说明是连续运动还是明确切镜，并要求前一状态完成/离场后再出现下一状态；禁止把不同分格的人体、手、道具同时叠在画面中。sequence 轻量路线仅在故事板确实有助于模型理解顺序/布局时制作。
7. **视觉锚点确认与回填**：逐格核对主体数量、姿态、动作方向、画面关系、镜头景别、摄影机路径、地平线和固定地标。检查概念图与前后镜连续性、光照及环境后果。若输入参考间有冲突，先明确各自职责并修正素材。用户确认的关键帧/故事板通过后，将实际采用的路径及图片职责回填镜头表；概念图路径回填 `concepts`。记录逐镜路线为 `keyframe-led` 或 `storyboard-led`；TikTok sequence 轻量路线应在项目/段落记录中标为 `sequence-led`，并记录该段覆盖的镜头 ID 与参考图职责。
8. **选择视频模型并准备执行**：先读取对应的 `prompts_structure` 模板，再读取该模型的执行适配说明。提示词段落、动作表达、对白与负面约束遵循 Prompt Structure，不在 Execution 另写一遍。模型适配说明仅补充实际执行差异。若模型没有执行适配说明，先核实目标应用/服务的真实能力，不从其他模型推断接口或工作流。
   - 参考素材按执行适配说明绑定。storyboard-led 的通用顺序为：**合并后的整镜/sequence 故事板在前，所需角色/entity/道具概念图随后，唯一场景概念图最后**；若某模型明确不支持这一顺序或使用不同输入字段，适配说明中记录机械绑定方法，但不能改变素材职责。`@图片N` 或等价标签必须与实际输入顺序/字段一致。**只要视频请求中包含故事板参考图，提示词必须明确写出：故事板主要用于机位、画面 layout、主体位置/关系、空间方向和构图范围参考；角色/场景外观以对应概念图为准。**默认情况下故事板格子不是必须逐格切换或复现的时间切点；若目标是连续镜头，应进一步说明人物动作、摄影机运动和转场按连续文字执行，不要为了贴合每格而跳到新的构图。只有用户明确要求逐格状态/时间窗时，才把格子写成有时码的连续状态，并写清中间状态如何平滑过渡。故事板不取代、覆盖或重新设计任何主体/环境概念图；提示词须显式声明这一优先级，防止线稿中的临时造型或简化背景污染最终设计。
   - keyframe-led 的图像顺序按关键帧/开场画面在前、设计概念素材随后；特定模型的首帧/首尾帧锁定方式以适配说明为准。
9. **提交、监控与质检**：提交前确认服务与渲染后端可用；保存准确的请求参数、提示词、参考图顺序、任务 ID 和提交时间。按模型适配说明轮询任务，不以接口暂时无响应推断任务失败。完成后确认输出文件存在、格式/时长/尺寸正确，并实际观看检查动作、运镜、连续性、环境和声音；通过后回填视频路径和状态。
10. **复盘**：一轮制作结束后核对所有镜头状态，将新发现的问题追加到 [references/lessons-learned.md](references/lessons-learned.md)。单次结果只能形成有范围的经验，不把个案写成模型必然规律。

### 长视频分批续接（强制流程）

当一个连续叙事/视觉段落超过模型单次生成时长，必须逐批续接；不可把原故事板帧序列原样重复到下一批。按 [references/long-video-continuity.md](references/long-video-continuity.md) 执行：下一批第一张参考图必须是上一批**最终剪辑版**实际尾帧，原来占该位置的故事板图由此替换；随后只接入尚未覆盖的故事板帧。提交前查看尾帧，并以它实际呈现的构图、主体状态和动作写下一批提示词。若本镜采用“故事板只作机位/layout guide”的连续表达，下一批也要延续这个职责：旧格不重复输入，未覆盖格只约束后续空间/构图走势，不能使镜头回跳到格子里的旧状态。生成后检查接缝两侧的画面；若不连贯，先修正输入/提示词或制作桥接段，不可仅凭任务成功就视为通过。

## 生成视频的声音约束\r\n\r\n若用户要求无背景音乐，所有视频生成提示词（逐镜或 sequence）必须明确写明：**不要生成背景音乐/配乐；只保留剧情明确需要的人声、对白、环境声与动作音效**。不得仅把音乐字段留空；在 MiniMax 的音乐字段写“—（无背景音乐）”，并在声音设计中逐项写出所需人声和音效。提交后检查输出音轨，确认没有自动生成的背景音乐。\r\n\r\n## 模型路由

| 视频模型 | 提示词结构 | 执行说明 |
|---|---|---|
| MiniMax H3 | `prompts_structure/shot/minimax.md` 或 `prompts_structure/sequence/minimax.md` | [references/video-models/minimax-h3.md](references/video-models/minimax-h3.md) |
| MiniMax H3 · RunningHub Pika Ref2VA | 同上 | [references/video-models/runninghub-minimax-pika.md](references/video-models/runninghub-minimax-pika.md) |
| Seedance | `prompts_structure/shot/seedance.md` 或 `prompts_structure/sequence/seedance.md` | 当前未维护独立执行适配说明。提交前须核实目标应用提供的参考图/首尾帧能力、参数、尺寸/时长、任务状态查询和输出路径；不沿用 MiniMax 专属限制。 |

若在 `ai_image_video_generator` 执行，另读 [references/ai-image-video-generator.md](references/ai-image-video-generator.md) 获取应用接口、缓存路径、资产回填和当前应用限制。应用集成说明不替代视频模型适配说明或 Prompt Structure。

长视频按批次跨镜头/片段续接时，通用流程均读取 [references/long-video-continuity.md](references/long-video-continuity.md)；所选模型适配说明继续负责参考图字段、帧锁能力和长度上限。

## 状态跟踪

常规逐镜路线为每个镜头维护可追溯状态；sequence 轻量路线另以每个提交段落为单位维护生成状态，并在 shot breakdown 中标明镜头与段落的对应关系：

`pending → style_confirmed → anchors_ready → breakdown_confirmed → (keyframe_ready | storyboard_ready) → video_submitted → video_done`

异常态使用 `blocked(原因)`。保存请求 ID、已确认资产路径、提示词/模板版本和失败原因。任何镜头不得静默跳过；sequence 路线也不得漏记其覆盖镜头或失败段落。

## 通用失败处理

遵守 [references/retry-policy.md](references/retry-policy.md)。系统性故障排除前不继续提交；内容跑偏时改对应素材或约束后有限重试；达到重试上限后记录 blocked，不把未通过质检的视觉锚点送入视频阶段。

### 本机 ai_image_video_generator 的 RunningHub MiniMax 提交（强制）

当用户要求用本机 `ai_image_video_generator` 的 RunningHub MiniMax/Pika 工作流生成视频时，默认通过后端 Python 函数直调，不走 HTTP 登录/API-Key 身份校验路由：加载 `backend/.env` 后调用 `services.runninghub_client.get_runninghub_client().submit_pika_video(...)`，再调用 `services.auth_store.save_runninghub_task(task_id, user_id)` 登记任务归属，并用该客户端的 `query_task(...)` 轮询和缓存结果。引用及输出需放在目标用户上下文中（通过 `REQUEST_USER` 设置用户记录，常用项目账户 Dennyque）；具体函数和字段以当前仓库为准。

- 此路径不要求用户提供或重复确认 app 的登录 API Key。`RUNNINGHUB_API_KEY` 与 `RUNNINGHUB_PIKA_APP_ID` 只从后端 `.env` 在本机进程读取，严禁输出、写入项目日志或请求记录。
- `REQUEST_USER` 不可省略：图片 resolver、任务登记及输出缓存都依赖账号上下文。按 app DB 的现有用户记录选定目标账户；不得绕过归属检查、伪造账户 ID 或把任务记到默认/管理员账号。
- `.env` 仅由 app manager 自动加载时，独立 Python 进程需显式 `dotenv.load_dotenv(<backend>/.env)`。不得因独立脚本未继承环境变量就判断服务未配置或向用户索要 Key。
- 新参考图须先放入目标账户可解析的缓存路径，或使用当前 `_resolve_image_data` 明确支持的本地/远程路径；核实实际图像字节后才提交。上传失败先检查 `REQUEST_USER`、账户缓存权限和 resolver。
- 若 Python 直接访问账户缓存、app DB、`.env`、本机 HTTP 状态或运行中后端遇到 sandbox/权限拒绝，对具体本机操作申请提升权限（`require_escalated`）后重试；不要重复无提升权限的相同访问，也不要要求用户再次解释本地 app 可直接调用。
- 成功返回 task ID 后立即写入所属账户，并保存安全的请求元数据（提示词、图序、尺寸、时长、FPS、任务 ID；不含凭证）。按环境加载 → user context/资产解析 → RunningHub 上传 → AI App 提交 → 查询/下载定位错误，不用未知路由替换 RunningHub AI App。
- 每次生成后用 `ffprobe` 核实真实宽高、帧率、帧数、时长和音轨，再归档到项目目录和更新工程记录。声称竖屏前必须确认实际输出为目标 9:16 画幅。

## 执行纪律

- 时长、尺寸、参考图数量、帧率和锁帧方式均依目标视频模型/应用的已核实限制与用户要求，不设置跨模型的固定默认值。
- 生成提示词或图像的本地辅助服务串行调用；渲染任务按设备能力排程，防止无控制并发。
- 开工先核实所选应用和渲染后端状态；若不可用，保留计划与素材并报告，不提交任务。
- 不把单镜生成接口称为完整自动化编排器。采用逐镜制作路线时，应逐镜提交、检查并回填状态；采用已核实适用的 TikTok sequence 轻量模式时，按段提交并记录每段状态、提示词和资产顺序。
- 新素材及输出路径遵循目标应用和项目当前约定；写入 JSON 前确认文件存在、URL 可访问。


