# MiniMax H3 Pika Ref2VA through RunningHub

This adapter records transport and runtime behavior for the `ai_image_video_generator` RunningHub integration. Prompt wording remains in `prompts_structure/shot/minimax.md` or `prompts_structure/sequence/minimax.md`.

## 本机调用与用户归属（默认路径）

在 `ai_image_video_generator` 本地后端中执行时，优先在 Python 内直接调用 `get_runninghub_client().submit_pika_video(...)`，任务完成前通过同一客户端 `query_task(...)` 查询；拿到 task ID 后用 `save_runninghub_task(task_id, user_id)` 写入当前项目账户。此路径使用后端 `backend/.env` 的既有 RunningHub 连接，不需要用户提供、输入或重复确认 AI Image Video app 的 API Key。独立脚本运行时显式 `dotenv.load_dotenv(backend/.env)`；凭证只供本地客户端使用，不输出、不写入 prompt/manifest。

调用前从 app 用户库读取目标用户记录，并设置 `REQUEST_USER` context。它控制参考图访问、任务归属和输出缓存；XM16 通常使用 `dennyque`。生成图必须在该用户可访问的 app cache 下，或经 app 正式素材 resolver。授权直调本地后端不等于可以绕过账户归属检查。

若独立 Python 对配置、缓存、用户数据库或任务进程的访问被 sandbox/ACL 拒绝，先对具体本机操作申请提升权限（`require_escalated`）并重试；不要因此询问用户再提供 API Key。提升后仍失败时，报告明确失败阶段与错误。只有后端 `.env` 确实缺少 RunningHub 服务端配置，或用户指定必须使用但未运行的活跃 HTTP 路由时，才说明配置/服务问题。这里的“不需要 API Key”指不需要 app 用户 API Key；RunningHub 客户端自身仍按后端已有 `.env` 配置认证。

## Endpoint and configuration

- Use the RunningHub **AI App** endpoint: `POST https://www.runninghub.cn/openapi/v2/run/ai-app/{app_id}`.
- Do not substitute `/run/workflow/{workflow_id}` for this integration. RunningHub may publish either API type; follow the endpoint shown by the current published API export.
- The backend app ID is configured as `RUNNINGHUB_PIKA_APP_ID` in `backend/.env`. Keep API keys and webhook tokens private; do not copy them into project prompts or logs.
- The local route is `POST /api/runninghub/minimax-pika`. It accepts `prompt`, `reference_images`, `width`, `height`, `duration`, and `fps`; references are uploaded to RunningHub before task submission.
- Project prompt files may use `@图片N` as readable aliases, but the RunningHub client forwards the prompt string verbatim. Before submitting through this route, convert each alias to MiniMax's native `<Picture N>` tag, keeping numbering aligned with `reference_images` order. Do not assume the local ComfyUI client's alias conversion also runs on the RunningHub path.
- Include the configured `webhookUrl`; poll `GET /api/runninghub/tasks/{task_id}` until terminal status. On success this route downloads/caches returned video files under `caches/generation/exports/image_to_video/runninghub/`.

## Verified node mapping

The current published 9-reference AI App API export maps:

| Input | Node ID | Field | Submitted value |
|---|---:|---|---|
| Prompt | `10` | `prompt` | Exact rendered prompt string |
| Duration | `8` | `value` | Requested seconds as a string |
| FPS | `19` | `value` | Requested frame rate as a string |
| Reference images 1–9 | `20, 22, 24, 26, 28, 30, 32, 34, 36` | `image` | Uploaded RunningHub file name, or `None` for unused slots |

The request body uses `nodeInfoList`, `instanceType: "default"`, `usePersonalQueue: "false"`, and the webhook URL. Compare these IDs and fields with the latest published API export after republishing; do not assume that a new app/workflow preserves old node IDs. In particular, distinguish AI App and workflow endpoints.

## Duration and output verification

- The duration widget feeds the graph's frame-length expression; output length is aligned to valid MiniMax H3 frame groups. A 4-second request at 24fps was observed to produce 107 frames, or 4.4583 seconds, at 24fps. Treat this as frame alignment, not as a 15-second request.
- Always use `ffprobe` on the downloaded result to verify actual duration, frame rate, frame count, dimensions, and audio stream. Never infer correctness from the submitted values or task `SUCCESS` alone.
- A previous request to a stale/different published endpoint returned 124 frames at 8fps (15.5 seconds). If that output recurs, inspect the current app ID, endpoint type, and node mapping before another render; do not describe the duration as correctly applied.
- Save the task ID, app ID, prompt, reference order, submitted duration/FPS, actual media metadata, and webhook-cached path in the shot record. Copy the video into the project's `sequence/video/{SHOT_ID}/` directory and verify the copied file.

## Long-video batches

- Follow the mandatory handoff workflow in [`../long-video-continuity.md`](../long-video-continuity.md). For each next batch, replace the already-covered storyboard opening image with the preceding **timeline-final clip's inspected tail frame**, then append only not-yet-covered storyboard images in narrative order. Do not include both the old storyboard image and its generated replacement as competing opening references.
- This Ref2VA route uses ordered reference images and prompt conditioning; the first reference image guides the opening but is not a guaranteed hard first-frame lock. Explicitly describe continuation from the observed tail frame, then inspect the next clip's opening frames against it.
- Keep `<Picture N>` numbering aligned with this per-batch reference list after replacing/reordering images. Extract the handoff frame only after the prior clip has been normalized/trimmed to its final timeline edit; record the handoff image and source clip in the batch manifest.

## Restart behavior

After changing the backend implementation or `backend/.env` app ID, restart the backend so its loaded code/config matches the published API. Direct calls to RunningHub can be used for diagnosis, but production submissions should use the local route so its webhook and output caching behavior remain consistent.
