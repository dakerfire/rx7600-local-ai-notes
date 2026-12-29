# 早期环境整理与提示词助手改造（2026-12-25）

> 测试日：2026-12-25  
> 状态：已完成，仅作历史记录（部分流程已过期）  
> 说明：早期目录迁移细节已脱敏；本仓库不记录个人盘符路径。

## 1. 环境整理思路

- 把 AI 相关内容集中到同一个根目录，按项目分文件夹：模型、网页工具、工具、记录四类；能不搬的程序本体保持官方安装位置，避免更新/卸载损坏。
- Ollama 的模型目录通过用户级 `OLLAMA_MODELS` 指向统一模型根；Strata 程序与组件目录分别设 `STRATA_DATA_DIR`、`STRATA_COMPONENTS_DIR`，否则只设前者时模型会显示 `missing_or_invalid`。
- 迁移后逐项验证：`ollama list` 能看到模型、server 日志显示模型路径和 ROCm 设备；`strata models list` 模型为 `present`，inspect 显示 engine 组件 `present`。
- 迁移时未启动模型/ComfyUI；迁移完再跑任何测速，避免“旧路径找不到”和“测速环境不干净”混在一起。

## 2. 提示词助手网页流式改造（已完成）

目标：小模型 8B 在网页里调用时，不要长时间只看到空白；同时把 thinking 折叠显示，避免把“thinking 首 token”误判为正式答案。

改动要点：

- 后端向 Ollama `/api/chat` 传 `stream: true`，逐行解析 NDJSON，产出 `thinking` / `content` / 最终 `raw`（含 `eval_count`、`eval_duration`）。
- 默认 `keep_alive="5m"`、`num_ctx=8192`；增加 `/api/unload` 供手动释放模型；客户端中断时关闭上游生成器。
- 前端改为 `fetch` + `ReadableStream` + `TextDecoder`，逐行解析 NDJSON；`<details>` 折叠思考区；状态行 + 指标行；默认 `think=false`；加“停止”和“释放模型”按钮。
- 指标：`first_token_s`、`first_answer_s`、`thinking_tokens/chars/tps`、`answer_tokens/chars/tps`、`total_s`、`eval_count`、`prompt_eval_count`、`server_tps`。
- 8B 翻译跳过：中文短语表已覆盖时，跳过 8B 候选翻译调用；`tag_lookup` 的 `num_ctx` 从 2048 提到 8192。

验收（8B Q4_K_M，8192 ctx，think=false，同一短提示）：

| 版本 | 进入生成 | 首个答案 | 总耗时 | server_tps |
|---|---:|---:|---:|---:|
| 优化前（先调 8B 翻译） | 21.77s | 23.52s | 26.67s | 47.0 |
| 优化后（短语表命中，跳过翻译） | 0.56s | 7.53s（含加载模型 5.2s） | 10.73s | 46.9 |

结论：实际瓶颈不是 8B 生成速度（约 47 t/s），而是翻译/查词链路把首答拖慢约 21.7s；能命中短语表时跳过翻译，首答明显提前。注意：短语表未覆盖的描述仍会调用 8B 翻译，可能保留 10–20s 延迟。
