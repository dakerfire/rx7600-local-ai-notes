# 测试规范与踩坑

> 最近更新：2026-12-29  
> 适用：本仓库所有本地模型 / 生图测试记录

## 1. 统一测试口径

### 1.1 干净环境

- 测速前关闭浏览器、聊天软件、ComfyUI、Ollama 等可能占用显存/内存的程序；端口 8080 / 8096 / 8188 等被占用时不算有效数据。
- 每次记录四个快照：干净空载 → 模型加载完成 → 测速后（模型仍运行）→ 停止模型后。
- 记录 RAM 已用/总量、GPU 专用显存、commit、页面文件；输出长度不同会影响 tok/s，报告中必须保留每次输出 token 数。
- 桌面有后台浏览器或输入法助手的条件要单独标注，不能混进“完全清场”数据。

### 1.2 冷启动与热启动

- 固定协议：**1 次冷启动 + 3 次热启动**。
- 冷启动 = 模型加载完成后的首次请求（prompt cache 冷）；热启动 = 同一提示词连续重复，保留每次数值和 expert cache 命中率，不只报中位数。
- 同一提示词可能命中 prompt cache（例如 48 tokens 中 43 tokens 已缓存），这种数据是“短对话 warm-chat”口径，不代表全新长 prompt 的 prefill 速度。

### 1.3 `--max-context` 上限不等于实际上下文测试

- 只把 `--max-context` 从 16K 改到 32K/256K、实际 prompt 仍只有 48 tokens 时，KV 只按实际 token 增长；**这种结果不能称为 32K/256K 测试**。
- 长上下文测试必须固定上限、改**实际输入 token 数**，并用 API `usage.prompt_tokens` 确认；冷测要避免 prompt cache 伪装成 warm prefill。
- 256K 的通过标准（暂定）：实际 prompt 约 250K–255K tokens，总上下文不超过 262144，留 4K–8K 输出余量；连续 3 次稳定且系统仍有约 4GB 可用内存，才可写“本机可稳定 256K”。仅成功 1 次只能写“单次通过，待复测”。

### 1.4 速度口径：开放聊天 vs 固定答案复述

- **对外说“聊天/日常速度”时，不要用答案已写在提示词里的固定答案题**。2026-12-29 T3/T5 是长上下文检索测试：提示词含校验码 `T3-2026-12-29-QWEN4-LONG-7F3A`，模型只需输出 25 tokens；suffix draft 命中 15/21、16/17 这类高比例时，会得到 80–107 tok/s 的“复述吞吐”，不能当开放聊天速度（同一 IQ3_128K 预设真实开放聊天约 8–9 tok/s）。
- **正式开放吞吐**：用 3 个开放题、输出至少 256–512 tokens、先预热，再取中位数和范围；分别报 TTFT/prefill 与 decode，不要把首 token 耗时混进 decode。每轮保留 `completion_tokens`、实际上下文、expert cache 命中率和草稿接受率。
- 检索/长上下文测试可以保留 decode 数值，但必须标注“固定答案复述口径”，且不得与开放聊天数值混用或直接对外称日常速度。
- 使用 MTP、suffix draft 或 n-gram 投机时，必须同时报告草稿接受率；只有接受率足够高时才可能提速。

### 1.5 bat / PowerShell 编码

- Windows 双击 bat 必须**纯 ASCII 内容 + CRLF 行尾**；不要在 bat 里写中文变量/中文 echo，否则在含中文和括号的路径下，cmd 可能把命令拆坏，出现 `'IQ4_XS' 不是内部或外部命令`、`'9009'`、`'cho'` 之类错误。
- 用 `%~dp0` 取脚本目录，用 `for %%F in ("*.ps1")` 查找同目录 Python/PowerShell 脚本；真正的中文路径逻辑放到 UTF-8 BOM 的 `.ps1` 里。
- 每次生成 bat 都做 4 项检查：无非 ASCII 字节、行尾全是 `\r\n`、在中文路径下 `cmd /c` 冒烟、失败先查编码和拆行。

### 1.6 pinned memory / `STRATA_ARENA_PIN_GIB`

- 在 32GB 内存机器上跑 Qwen4-35B-A3B，曾出现 `strata serve: verify` 退出，报 `mapped staging allocation failed [pinned-memory-exhausted]`（当时专家 arena pin 约 14 GiB）。
- 给模型加 `STRATA_ARENA_PIN_GIB=12` 后测试恢复正常；该变量是防崩变量，不是提速变量。
- 若长上下文测试再次出现 `pinned-memory-exhausted`，先看日志和内存 pin 占用，不要直接判定模型不支持该上下文。

### 1.7 DFlash2 / MTP 与 AMD 限制

- DFlash2：RX 7600（gfx1102）不支持，启动会提示 `DFlash2 isn't on this AMD card yet`；只影响投机加速，不改变上下文容量。
- MTP：本机 IQ3_XXS 开启 MTP 会在 prompt 的 hipBLASLt 报 `Hip error: unspecified launch failure (719) ... hipblaslt.cpp:468`；2026-12-29 深夜定位到设置 `STRATA_PF_GEMM=0`（或 `STRATA_GFX11_WMMA_DEFAULTS=0`）可绕过该崩溃并完整聊天。但 8GB 显存下 MTP 占用约 0.69 GiB（522 MiB MTP 层 + 170.3 MiB draft head），expert cache 从 3150 槽降到 2509 槽，草稿接受率仅约 37–38%，真实开放题 192 tokens 只有 **5.9–6.4 tok/s**；同一条件下关闭 MTP 的 16K 对照为 **7.8 tok/s**，128K 开放聊天约 **8–9 tok/s**。因此 128K 预设仍通过 `drop_keys: ["qwen4_mtp","qwen4_mtp_mode"]` 关闭 MTP。
- 旧 Issue #11849 与新测试差异：旧版 Strata 0.1.93、使用 `--kv-grow` / `--ple-io direct`、旧专用壳；新版 Strata 0.2.44 / build 0.1.96，参数、壳都变了，不能直接归因成“只是新版调度提升”。

### 1.8 外部参考：8GB+32GB 跑 256K 的条件复核

- 参考视频里的 8GB/16GB 档位实际是 12GB N 卡锁显存/内存模拟，不是真实 8GB 卡；其方案依赖 N 卡、KV 放内存以及 DFlash2 等加速。
- 视频中的 IQ4_XS 极限档为 `--ram-keep-gib 0` / `STRATA_RAM_KEEP_GIB=0` / `STRATA_RESIDENT_HEADROOM_GIB=1`；GSQ-IQ3_XXS 日常档留 4GB 内存。
- 对 RX 7600 来说，256K 是否可行必须实测；不能只按视频口述的 100+ TPS 当作 A 卡预期，也不能只凭 `--max-context` 设定值宣称跑通。

## 2. 测试日归属与命名

- **测试日 = 开测日**：2026-12-28 晚开测、12-29 早完成的数据归 2026-12-28；2026-12-29 晚开测、跨到 12-30 凌晨的数据仍归 2026-12-29。
- 文件命名：测试日志 `journal/YYYY-MM-DD.md`；专题文档用 `YYYY-MM-DD-主题.md`；当前记录 `模型名-当前记录.md` 长期滚动更新。

## 3. 原始输出与公开边界

- 原始 stdout/stderr、完整日志、逐题输出、长对话原文、完整 prompt、测试图片，一律只留本地，不提交到本仓库。
- 公开仓库只放可复查摘要：条件、参数表、结果表（含中位数/范围）、异常关键行、结论、失败类型和必要的复现说明。
