# Qwen3-8B（Ollama）与 ComfyUI 生词扩展

> 测试日：2026-12-25 至 2026-12-27；2026-12-29 补充 6K 生词方案  
> 平台：i5-12400F / RX 7600 8GB / 32GB RAM / Windows 11  
> 模型：`huihui_ai/qwen3-abliterated:8b`（Q4_K_M，约 5.0GB）；Ollama 0.40.25

## 1. 结论摘要

- **8B 在 RX 7600 上生成速度约 48–52 tok/s**（2026-12-25 测试时后台有 msedge，属于“桌面有浏览器、未玩游戏”的条件，不是完全清场数据）。
- **thinking ON 不适合默认开**：单 token 速度与 OFF 接近，但会额外生成约 250–500 个 thinking tokens，首个正式答案晚 3.5–12.4s，总耗时约为 OFF 的 5–11 倍。
- **thinking OFF 的实际任务能力依赖系统规则/词表**：裸模型 + 极简系统提示时，要求“把中文改成 NoobAI 标签并精简到 75 token”，ON/OFF 都输出了中文标签，没有自动翻成英文 Danbooru 标准 tag。提示词助手不能省掉系统规则和本地词表。
- **16K 上下文会占满 8GB 显存**：Ollama `num_ctx=16384` 实测 `size_vram=7,205,132,696`（约 7.2GB），冷加载 36.3s，同对话热追问 0.8s；8B 与 ComfyUI 同时驻留必爆。
- **2026-12-29 实测结论**：8B 不再做泛聊天主力，转为“给 NoobAI 生词”；`num_ctx=6144` + `OLLAMA_FLASH_ATTENTION=1` + `OLLAMA_KV_CACHE_TYPE=q8_0` 实测 `ollama ps` 显示 5.7GB / 100% GPU / CONTEXT 6144，峰值专用显存 6.4–6.6GB、共享 0.2–0.3GB；回答后 `ollama ps` 自动清空。**加载 SDXL 模型后不能与 8B 共存，生词前先关 ComfyUI；35B 单独用。**
- **ComfyUI 扩展已实际安装验证**：`ComfyUI-Qwen8BPrompt` 装在本机实际运行的 ROCm10 ComfyUI；6K 生词两次成功（safe / nsfw），修复了“参数：”尾段被吞进负向的解析 bug，Python 解析单测 5/5 通过；前端 JS 仍未在 Node 下跑，但通过 ComfyUI 页面路由实际生成成功。

## 2. 独立聊天壳与 16K 上下文（2026-12-27）

### 2.1 实现

- 一个本地 HTTP 服务（端口 8090，无第三方依赖）：静态页面 + `/api/chat` 代理 Ollama + 对话 JSON 持久化 + `/api/health`。
- 单文件聊天界面：流式输出、thinking 折叠、对话列表/新建/删除、上下文用量条、设置（思考模式/温度/系统提示词）。
- 专用 WebView2 壳：起始地址 `http://127.0.0.1:8090/`、关闭 GPU 合成、独立数据目录与 profile；提供桌面启动与停止快捷方式。
- 停止入口：调用 `/api/ps` 卸载 8B 模型、停止 8090 服务、关闭专用窗口；`ollama serve` 保留（下次启动更快）。
- 请求默认值：`model=huihui_ai/qwen3-abliterated:8b`、`num_ctx=16384`、`num_predict=2048`、`top_p=0.8`、`top_k=20`、`presence_penalty=1.5`、`keep_alive=30m`、`think=false`、`temperature=0.7`。
- 默认系统提示词：「你是一个直接、自然、有自己想法的聊天助手。用中文回答，不要说教。」
- 长对话保护：服务端按上次 `prompt_eval_count` + `eval_count` + 新消息估算，超过 `16384 - 384` 返回 `context_full` 拦截，不悄悄截断历史；前端把被拦消息放回输入框并提示开新对话。

### 2.2 实测

- 冷启动链路：运行启动 bat 后约 10 秒内专用窗口写出 `ready.txt`，`/api/health` 返回 `ok=true`。
- 16K 实际推理：`ollama ps` 显示 `context_length=16384`、`size_vram=7,205,132,696`（全量在显存）。
  - 首轮冷加载 36.3s；用户“只回复四个字：本地就绪”→ 回答“本地就绪”；`prompt_tokens=38`、`eval_tokens=4`。
  - 同一对话热追问 0.8s；`prompt_tokens=75`（历史已带入）、`eval_tokens=4`。
  - 上下文保护：临时把会话 meta 设为 `last_prompt_tokens=16000`、`last_eval_tokens=500` 后发消息，返回 `context_full`，消息数不变（未写入）。
- 内存插件评估：`astrbot_plugin_memory_decay 2.1.0` 是 AstrBot 插件，`decay.py` / `retrieval.py` 是纯逻辑，可借鉴（三档记忆、衰减与压缩/遗忘、配额注入、BM25 续命、日记向量检索等），但不能直接当本壳插件加载；单靠它不能解决 16K 对话历史撑爆，本壳还需要滚动窗口/摘要压缩。当前未接入。

## 3. thinking ON/OFF 对照（2026-12-25）

条件：`num_ctx=8192`、`temperature=0.3`；系统提示「你是一个简洁、准确的助手。直接回答，不要客套。」；先跑 1 次 warm-up（think=false，加载 5.22s），之后每个模式 × 每个 prompt 各跑 2 次；模型常驻、`keep_alive=10m`；`num_predict` ON=2048、OFF=400/800（未触顶，全部 `done_reason=stop`）；后台有 msedge，`ollama ps` 100% GPU。

| 模式 | Prompt | 首 token 耗时(s) | 首个正式答案 token 耗时(s) | thinking tokens | thinking t/s | 正式答案 tokens | 正式答案 t/s | 总耗时(s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| thinking ON | 简单 | 0.09 | 5.19 | 251.0 | 49.9 | 42.0 | 50.8 | 6.04 |
| thinking ON | 推理 | 0.13 | 10.70 | 506.0 | 48.3 | 48.5 | 42.7 | 11.85 |
| thinking ON | 实际任务 | 0.12 | 8.48 | 405.5 | 49.0 | 21.5 | 43.6 | 9.02 |
| thinking OFF | 简单 | — | 0.05 | — | — | 25.5 | 52.0 | 0.56 |
| thinking OFF | 推理 | — | 0.06 | — | — | 76.0 | 40.4 | 1.96 |
| thinking OFF | 实际任务 | — | 0.05 | — | — | 16.0 | 36.3 | 0.52 |

（表中为 2 次平均；ON/OFF 单 token 速度差得不多，差距主要来自思考阶段额外 token。）

结论与限制：

1. 首字定义：ON 时 0.1s 先看到 thinking 首 token，正式答案要等 5–12s；OFF 时正式答案 0.03–0.08s 开始。提示词助手必须折叠显示 thinking，否则会把“首答晚”误判成模型慢。
2. 简单题和鸡兔同笼推理题，OFF 仍答对（鸡 23、兔 12）；但“把中文改成 NoobAI 标签并精简到 75 token”在裸模型 + 极简系统提示下，ON/OFF 都输出中文标签，没有自动翻成英文 Danbooru 标准 tag → 不能省掉系统规则和本地词表。
3. 保持默认 `think=false`，保留“思考”开关；`keep_alive=5m` 让模型常驻 5 分钟，切 ComfyUI 前点“释放模型”。
4. 测速时未关闭 msedge；网页端约 2K prompt 的首答时间与裸模型约 20 prompt 直测不可直接横比（网页 TTFT 的约 2.3s 主要来自 prefill）。
5. 8B 翻译跳过逻辑只在中文短语表覆盖时生效；未覆盖的描述仍会调用 8B 翻译，可能仍有 10–20s 首答延迟。

## 4. 16K 显存问题与 6K 生词方案（2026-12-29 更新）

- 观察：8B 的 `num_ctx=16384` 会让 Ollama 预留大量 KV，实测全量显存约 7.2GB；而 ComfyUI 的 SDXL/NoobAI 模型约 6GB 上下，两者不能同时驻留，否则 8GB 卡会爆显存/严重卡顿。
- 新定位：8B 主要拿来给 NoobAI **生词/改词**，不承担长上下文聊天；日常组合是“8B 壳 + ComfyUI 壳”轮换。
- 建议配置：
  - 在启动 Ollama 的环境里设置 `OLLAMA_FLASH_ATTENTION=1`、`OLLAMA_KV_CACHE_TYPE=q8_0`，改完重启 Ollama。
  - `q8_0` KV 约把 KV 再减半；6K 下 8B 约 **5.3–5.7GB** 显存，留出余量。不设这两个变量，6K f16 KV 也约 5.7GB 还能跑，但余量更小。
  - 扩展请求内直接传 `num_ctx=6144`，不用改 Ollama 全局上下文长度。
- 轮换检查：先生词（ComfyUI 壳可开着但不要加载模型）→ `ollama ps` 确认 `noobai-prompt:8b` 已卸载 → 再生图（让 ComfyUI 加载模型）→ 下一轮生词前关闭 ComfyUI 模型/壳，确认专用显存回落。
- 35B 单独使用；用 35B 前确保 8B 和 ComfyUI 模型都不在显存里。

## 5. ComfyUI-Qwen8BPrompt 扩展

### 5.1 作用与默认参数

给 ComfyUI 增加右下角悬浮“8B 生词”面板：先在面板里让本地 Ollama 的 `noobai-prompt:8b` 生成/修改 NoobAI 提示词，再复制到 ComfyUI 正向/负向文本节点，减少来回切壳。只调用本机 Ollama，不联网、不改模型。

- 模型：`noobai-prompt:8b`
- `num_ctx=6144`；`think=false`；`keep_alive=0`（回答完让 Ollama 卸载 8B）
- 其他：`num_predict=512`、`temperature=0.3`、`top_p=0.8`
- 输出解析：识别 `分级 / 正向 / 负向`（也兼容 JSON），清理重复标签和正负向冲突，保留 `(tag:1.2)` 权重写法；模型未按格式输出时，把原始输出放入正向结果方便手动复制。
- 分级/安全标签注入规则已内置于后端；公开版不展开具体提示词模板。

### 5.2 安装与配置

1. 把扩展目录解压到 `ComfyUI/custom_nodes/ComfyUI-Qwen8BPrompt`（确认目录层级里直接是 `__init__.py`，不要多套一层）。
2. 目录应包含：`__init__.py`、`qwen8b_backend.py`、`config.json`、`web/qwen8b_panel.js`、`README.md`、`tests/test_parser.py`。
3. 编辑 `config.json`（路径按本机实际填写，均为本地配置，不提交密钥）：

| 字段 | 建议 |
|---|---|
| `ollama_url` | 默认 `http://127.0.0.1:11434`，一般不用改 |
| `model` | 默认 `noobai-prompt:8b`，用 `ollama list` 确认名字一致 |
| `num_ctx` | 默认 **6144**，生词够用；先别调回 16K |
| `system_prompt_file` | 先留空：先跑 `ollama show noobai-prompt:8b` 看 `System` 段；若 Modelfile 已自带提示词规则就留空 |
| `vocab_file` | 可选：只有原提示词助手依赖外部规则/词表且 `System` 段不够时再填；不要把巨大的 tag 库整个塞进 6K 上下文 |
| `extra_system_prompt` | 默认留空；只有模型不按“分级/正向/负向”格式输出时再补一行格式要求 |

如果 `ollama show noobai-prompt:8b` 没有 SYSTEM，或输出不按规则走，再把原提示词助手真正给模型的系统提示词/规则单独存成 `prompt_rules.txt` 填入 `system_prompt_file`；不建议直接把整个工具说明塞进去。若原助手还依赖 tag 检索，而模型 Modelfile 没带规则，需要补 `system_prompt_file` / `vocab_file`，或后续增加调用原助手 HTTP 接口的模式。

### 5.3 使用与验证

- 重启 ComfyUI，页面右下角出现“8B 生词”按钮；点击打开面板，填写“需求/修改要求”；修改已有提示词时展开“附带当前正向/负向”填入当前内容；点“生成/修改”；结果分成“正向结果/负向结果”，分别复制粘贴；继续改时保持“带上下文”，最多保留最近 5 轮对话。
- “卸载 8B”按钮额外调一次 `keep_alive=0`；正常情况下每次请求本来就已经带 `keep_alive=0`，回答完应自动卸载。
- 后端路由：`GET /qwen8b_prompt/health`（模型名、`num_ctx`、配置路径）、`POST /qwen8b_prompt/generate`（`{ "messages": [...] }`）、`POST /qwen8b_prompt/unload`。
- 排错：面板不出现看 ComfyUI 启动日志是否有 `Qwen8B-Prompt`、目录层级是否正确、强制刷新浏览器缓存；生成报错看 `ollama list`、`http://127.0.0.1:11434/api/tags`、ComfyUI 控制台 `[Qwen8B-Prompt]` 报错。
- 测试状态：Python 解析单测 5/5 通过（2026-12-29 修复后）；前端 JS 未在 Node 环境实跑，但已通过 ComfyUI 路由实际生成成功。完整安装与轮换实测见 [2026-12-29 日志](../../journal/2026-12-29.md) 3.6。

## 6. 2026-12-29 T6 实测：6K 生词扩展与 8B / ComfyUI 轮换

### 6.1 实际安装与配置

- 扩展实际装到 **ROCm10 ComfyUI**（专用壳 `start_comfyui_view.ps1` 实际启动的目录），不是 portable：本机 ROCm10 ComfyUI 的 `custom_nodes/ComfyUI-Qwen8BPrompt`；portable 目录保留同步副本。最初按 portable 路径准备安装，实测后纠正。
- `config.json` 默认值直接生效：Ollama `http://127.0.0.1:11434`、`noobai-prompt:8b`、`num_ctx=6144`、`num_predict=512`、`temperature=0.3`、`top_p=0.8`、`think=false`、`keep_alive=0`。
- `ollama show noobai-prompt:8b` 已有 NoobAI SYSTEM，`system_prompt_file` / `vocab_file` / `extra_system_prompt` 留空。
- 已设用户环境变量 `OLLAMA_FLASH_ATTENTION=1`、`OLLAMA_KV_CACHE_TYPE=q8_0` 并重启 Ollama App；`OLLAMA_MODELS` 原为 原 Ollama 模型目录。
- ComfyUI 隐藏启动验证：`/system_stats` 105.6s 就绪；`/qwen8b_prompt/health` 返回 `ok=true`、`model=noobai-prompt:8b`、`num_ctx=6144`、配置路径正确。

### 6.2 6K 生词实测与解析修复

| 次序 | 需求 | 结果 | 耗时 | 备注 |
|---|---|---|---:|---|
| 1 | 教室窗边看书的长发少女 | `ok=true`、`parsed=true`、`rating=safe` | 扩展 38113ms（客户端 38.19s） | 正向/负向分离；`ollama ps` 立即为空；发现模型在负向段后追加的“参数：1216x832 / 28 / 5 / …”被整段吞进负向 |
| 2（修复后重启 ComfyUI） | 雨夜霓虹街头的赛博朋克少女 | `ok=true`、`parsed=true`、`rating=nsfw` | 扩展 10224ms（客户端 10.27s） | 负向干净，不含“参数：”或分辨率；`ollama ps` 为空 |

- 修复：`qwen8b_backend.py` 的 `parse_prompt_response` 在解析标签前用正则截断行首为 `参数 / 推荐参数 / 生成参数 / 出图参数` 的尾段；`tests/test_parser.py` 新增 `test_trailing_params_not_in_negative`，单测 5/5 通过。ROCm10 与 portable 两份副本均已应用，扩展 README 与云盘 zip 同步更新。
- 耗时差异（38.1s → 10.2s）只有 1 次对照，且提示词不同，不能当作修复带来的稳定加速；只能说明两次均可用、回答后模型均卸载。

### 6.3 显存占用与轮换结论

| 场景 | GPU 独占峰值 | GPU 共享峰值 | 备注 |
|---|---:|---:|---|
| ComfyUI 空壳 + 8B 6K 生成 | 6622MB | 289MB | `ollama ps`：5.7GB / 100% GPU / CONTEXT 6144；回答后清空；空闲约 750–752MB 独占 / 157MB 共享 |
| ComfyUI 关闭 + 直接调 Ollama 8B | 6427MB | 210MB | 5.7GB / 100% GPU / 6144，耗时 9.89s，结束后 `ollama ps` 为空 |
| ComfyUI 加载 NoobAI-XL SDXL（512×512、1 step） | 5822MB | 7386MB | 只验证加载/轮换；`execution_success` 75.3s；关闭 ComfyUI 后回落 556MB 独占 / 79MB 共享 |

- 结论：**8B 6K 可 100% GPU 运行，回答后自动卸载；ComfyUI 空壳开着时可生词；但 ComfyUI 加载 SDXL 模型后不能与 8B 共存，生词前必须关闭 ComfyUI（或至少卸载其模型）；35B 单独使用。**
- 512×512×1 step 仅验证加载与轮换，不代表 2K 出图性能；未测 2K 出图与 8B 的完整交替压力。
- 使用顺序建议：生词（ComfyUI 空壳或关闭均可，确认 `ollama ps` 无模型）→ 生图（关 8B，让 ComfyUI 加载 SDXL）→ 下一轮生词前关闭 ComfyUI（或卸载模型）并确认显存回落 → 需要 35B 时确保 8B 与 ComfyUI 模型都不在显存。
