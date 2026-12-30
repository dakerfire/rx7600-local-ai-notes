# Qwen4-35B-A3B on RX 7600 8GB（当前记录）

> 状态：有效（2026-12-29 T1–T5 长上下文 / 256K / 精度 + 深夜 MTP 口径更正；2026-12-30 完成测试壳接入 Qwen4-Strata、三模型日常开放聊天与 Strata 32K/64K/128K/256K 上限探测；256K 档实际 250,505 prompt 通过）  
> 最近更新：2026-12-30  
> 测试平台：Intel i5-12400F / AMD RX 7600 8GB（gfx1102）/ 32GB RAM / Windows 11

## 1. 目标与结论摘要

目标：在 8GB 显存 A 卡上跑 35B 级 MoE 模型，并区分“只改 `--max-context` 上限”和“实际灌入长上下文”的区别，同时记录失败路径，不把不同模型/版本的数据混在一起。

截至 2026-12-30 晚的结论（保留 12-29 历史结果）：

- **能跑起来，但 8GB 显存明显吃紧**：短提示词测试峰值 GPU 专用显存约 7.19–7.20GB；Qwen4-35B-A3B 依赖 Strata 的专家缓存/内存卸载机制，而不是把全部权重塞进显存。
- **三档定位不同**：IQ3_XXS 更轻，但 262144 上限启动失败，只能到 128K；IQ4_XS 在 12-29 标准档实际跑过 236K 输入；Qwen4-Strata 在 12-30 补测 32K/64K/128K/256K 上限均通过加载与实际校验，256K 档实际 **250,505 prompt**、TTFT 1643.394s，128K 实际 111,254 prompt、TTFT 702s；它在 12-29 短提示中加载 150.6s、T3 只测到 32K，12-30 开放聊天中位 9.9 tok/s。
- **日常开放聊天速度（2026-12-30 新口径）**：同一道日常开放题、`max_tokens=600`、温度 0.7、thinking off、1 热身 + 3 次新对话正式，中位 **IQ3_XXS 128K 12.6（10.5–13.5）> Qwen4-Strata 32K 9.9（8.9–10.1）> IQ4_XS 256K 8.0（7.4–9.0）tok/s**；三者均输出满 600 tokens。详见 4.7。
- **IQ4_XS T5 的“256K 档”实际只灌到 236192 tokens**：脚本目标 250000，按 `chars_per_token=1.82` 生成，实际 `usage.prompt_tokens` 为 236192；Qwen4-Strata 256K 档目标 250000、`chars_per_token=1.93`，实际 **250,505** prompt tokens。两者都没有填满 262,144，不能写成“已稳定填满 256K”。
- **IQ3_XXS 256K 初始化失败**：context=262144 的三种配置都在 verify 阶段退出（`iq_embed_rows: unspecified launch failure` / `verify: stream create failed`），context=131072 可正常加载；实际 250K–255K prompt 从未发送。
- **速度口径（2026-12-29 深夜更正）**：T3/T5 长上下文热 decode 排序的数字（IQ3_XXS 约 80–107、IQ4_XS 约 58–98、Qwen4-Strata 约 37–58 tok/s）是**固定校验码答案的复述吞吐**：答案已在提示词里、输出只有 25 tokens、suffix draft 大量命中，**不是开放聊天速度**。12-29 单次开放题 IQ3_XXS 128K 约 **8–9 tok/s**；16K 对照 7.8 tok/s；开 MTP 虽可用 `STRATA_PF_GEMM=0` 绕过崩溃，但 8GB 下只有 **5.9–6.4 tok/s**（见 4.4.1），因此预设继续关闭 MTP。日常 40+ tok/s 请用 8B 档或更大显存卡。
- **精度（18 题 × 3 轮，规则初判）**：Qwen4-Strata 48/54（88.89%），IQ3_XXS 与 IQ4_XS 各 51/54（94.44%）；三模型都错同一道数学题 `q04_math_runner`，Qwen4-Strata 还错 `q15_logic_widgets`。规则分未经人工逐条复核，不能直接判定量化档位差异。
- **IQ4_XS 256K 极限档能跑但更慢**：236192 tokens 冷 TTFT 239.3s、热中位 51.7 tok/s（固定答案复述口径）；比标准档冷 TTFT 111.7s、热中位 60.3 更差，只建议作边界记录。
- **16K/32K 短提示数据仍不能当长上下文**：2026-12-28 的四组实际 prompt 只有 48 tokens，只是 `--max-context` 不同；真实长输入看 2026-12-29 T3/T5。

## 2. 环境与模型包

### 2.1 软件与硬件

- 硬件：Intel i5-12400F / AMD Radeon RX 7600 8GB（gfx1102）/ 32GB RAM / Windows 11。
- Strata：**0.2.44 / build 0.1.96**；Qwen4 引擎 **0.1.94-windows-x86_64-hip**。
- 说明：AMD 官方文档把 gfx1102 / RX 7600 系列列为“可报告工作、尚未逐 SKU 验证”；本机数据只代表这张 RX 7600 8GB。
- 测试壳：本地 Web 控制台（控制端口 8095，模型 OpenAI 兼容端口 8096）；`presets.json` 管模型、环境变量和 `drop_keys`。

### 2.2 模型包（社区 abliterated 变体）

| 称谓 | 模型 / 量化 | 备注 |
|---|---|---|
| Qwen4-Strata | `SC117/Qwen4-35B-A3B-abliterated-Strata` | ~11.49GB `.strata` + ~11.52GB PLE Q4 GGUF；Issue #11849 基线 |
| IQ4_XS | `SC117/Qwen4-35B-A3B-abliterated_UD-IQ4_XS` | 双分片 GGUF，约 30.0GiB；无 mmproj（vision off，不影响文本） |
| IQ3_XXS | `SC117/Qwen4-35B-A3B-abliterated_GSQ-RCO-IQ3_XXS` | 主分片 + PLE 表（Q6_K_XL），约 34.8GiB；128K 预设关闭 MTP（可绕过崩溃但 8GB 下更慢，见 4.4.1） |

三个模型包均已做 SHA256 校验；模型文件本身不放进本仓库。

## 3. 当前有效配置

### 3.1 环境变量与公共参数

- 环境变量：默认 `STRATA_RAM_KEEP_GIB=4`、`STRATA_ARENA_PIN_GIB=12`；T5 极限档另加 `STRATA_RAM_KEEP_GIB=0`、`STRATA_RESIDENT_HEADROOM_GIB=1`、`STRATA_ADAPT_OVERLAP_RESIDENT=1`。T2 另加 `STRATA_RESIDENT_HEADROOM_GIB=4`、`STRATA_ADAPT_OVERLAP_RESIDENT=1`。
- 公共引擎参数：HIP 后端；`--expert-cache auto`；`--prefill 4096`（T2 也试过 auto）；`--kv int8`；`--spec 2`；`--vram-reserve-mib 512`；`--max-context` 按测试档位 16384 / 32768 / 131072 / 262144；thinking off；drafting off；vision off。
- IQ3_XXS 额外设置：presets 的 `drop_keys` 移除 `qwen4_mtp`、`qwen4_mtp_mode`（本机开 MTP 会崩溃，见第 5 节）。
- 测试壳改动：`server.py` 的 `ALLOWED_CONTEXTS` 追加 `258048`、`262144`；12-30 高 context 补测时又追加 `163840`、`196608`、`229376`、`245760`、`253952`（备份 `server.py.bak_before_strata_highctx_20261230`）；`presets.json` 新增 `compact`、`iq3_xxs_t2`、`iq3_xxs_t2_pf4096`、`iq4_xs_t5`；新配置与脚本另存，不覆盖旧配置。

### 3.2 测速协议

- 短提示词协议（4.1/4.2/4.3）：同一 system/user 短提示词（system「你是一个简洁、准确的助手。直接回答，不要客套。」/ user「用一句话解释什么是 MoE。」），共 **48 prompt tokens**；`stream=true`、`temperature=0.3`、`max_tokens=200`；**1 次冷启动 + 3 次热启动**；热启动命中 43/48 tokens prompt cache，是 warm-chat 口径，不能当成全新长 prompt prefill。
- 长上下文协议（4.4/4.6）：确定性中英文混合长文档，含校验码 `T3-2026-12-29-QWEN4-LONG-7F3A` 和事实 A/B/C；IQ4_XS/IQ3_XXS T3 按 `chars_per_token=1.82` 分档目标 4K/8K/16K/32K/64K/128K/250K，实际 prompt tokens 以 `usage.prompt_tokens` 为准：**3899 / 7880 / 15924 / 32079 / 64710 / 130387 / 236192**；每档 1 冷 + 3 热，`temperature=0.3`、`max_tokens=64`、thinking off。Qwen4-Strata 12-30 单档探测最高用 `chars_per_token=1.93`，实际 250,505 prompt tokens。
- 精度协议（4.5）：18 题 × 3 轮，`temperature=0.0`、`max_tokens=200`、thinking off；system「你是一个简洁、准确的助手。只输出最终答案，不要解释，不要客套。」；每题附 `build_doc(3600)` 约 2K tokens 长文背景；规则初判。
- 日常开放聊天协议（4.7）：同一道日常风格开放题（无固定答案）；1 次热身 + 每次“新对话”再发同一题共 3 次正式；thinking off、`max_tokens=600`、`temperature=0.7`；三次正式请求独立新对话，`prompt_tokens=205`、`cached_tokens=200`（system 提示词缓存），输出均 600 tokens；只测速度，不做正确率评分。
- Qwen4-Strata 上限探测协议（4.7）：确定性长文 + 首行校验码，`chars_per_token` 初始 1.82（256K 档 1.93），每档 1 次请求，`temperature=0.3`、`max_tokens=64`、thinking off；`--max-context` 依次 32768/65536/131072/262144，以 `usage.prompt_tokens` 为实际输入。

## 4. 测试结果

### 4.1 2026-12-28 晚（跨夜至 12-29 早）：IQ4_XS / IQ3_XXS 短提示词

测试日归属 **2026-12-28**；4/4 成功，0 错误。

| 运行 | 模型 / 上限 | 加载到 /health | 冷 TTFT / 总耗时 / decode / 输出 | 热 decode（3 次） | 热中位 | 峰值 RAM | 峰值 GPU |
|---|---|---:|---|---|---:|---:|---:|
| `运行_IQ4_XS_16K_20261229_084111` | IQ4_XS / 16K | 25.1s | 4.020s / 9.983s / 7.9 tok/s / 48 tok | 10.4 / 28.9 / 44.2 | 28.9 tok/s | 23.82GB | 7198.3MB |
| `运行_IQ4_XS_32K_20261229_084903` | IQ4_XS / 32K | 25.6s | 4.046s / 15.545s / 8.4 tok/s / 97 tok | 19.9 / 38.5 / 25.8 | 25.8 tok/s | 24.05GB | 7199.8MB |
| `运行_IQ3_XXS_16K_20261229_084454` | IQ3_XXS / 16K | 20.1s | 4.027s / 12.186s / 8.2 tok/s / 68 tok | 13.2 / 51.8 / 47.5 | 47.5 tok/s | 19.53GB | 7193.8MB |
| `运行_IQ3_XXS_32K_20261229_085051` | IQ3_XXS / 32K | 20.1s | 4.199s / 9.603s / 8.1 tok/s / 45 tok | 16.6 / 18.0 / 48.7 | 18.0 tok/s | 20.04GB | 7191.7MB |

补充：

- 热 decode 输出 token 数分别为：IQ4 16K `71/67/44`；IQ4 32K `64/73/73`；IQ3 16K `51/66/67`；IQ3 32K `68/67/67`。输出长度和采样随机性会影响 tok/s。
- expert cache 命中率（冷 → 3 次热）：
  - IQ4_XS 16K：49.6% → 78.6% → 81.0% → 82.5%
  - IQ4_XS 32K：62.7% → 78.5% → 80.2% → 79.7%
  - IQ3_XXS 16K：67.0% → 88.7% → 91.5% → 92.6%
  - IQ3_XXS 32K：58.6% → 85.8% → 90.5% → 92.1%
- 资源快照（空载 → 加载完成 → 测速后 → 停止模型后；RAM 已用/31.84GB，GPU 独显 MB）：
  - IQ4_XS 16K：RAM 5.26 → 23.77 → 23.82 → 5.27 GB；GPU 483.2 → 7198.3 → 7198.3 → 486.5 MB
  - IQ4_XS 32K：RAM 5.31 → 23.97 → 24.05 → 5.52 GB；GPU 505.9 → 7199.8 → 7199.8 → 516.1 MB
  - IQ3_XXS 16K：RAM 5.31 → 19.46 → 19.53 → 5.36 GB；GPU 506.1 → 7193.7 → 7193.8 → 509.1 MB
  - IQ3_XXS 32K：RAM 5.52 → 19.97 → 20.04 → 5.55 GB；GPU 512.8 → 7190.6 → 7190.7 → 516.1 MB

### 4.2 Qwen4-Strata 旧基线（Strata 0.1.93，Issue #11849，2026-12-27）

- 加载到 `/health` 101.8s；冷启动 TTFT 4.814s / decode 6.5 tok/s / 总 13.276s。
- 热启动 decode 10.1 / 13.7 / 15.1，中位 **13.7 tok/s**；热 TTFT 中位 0.137s；总耗时中位 3.517s。
- 峰值 RAM 23.56GB；GPU 独显 7006.7–7020.8MB；expert cache 命中 78.7% → 99.7 / 99.5 / 99.5%。
- 旧引擎 + 旧参数（有 `--kv-grow`、`--ple-io direct`）+ 旧专用壳；不能直接与新数据混算。

### 4.3 2026-12-29 晚 T1：Qwen4-Strata 新环境短提示对照（Strata 0.1.96 / 引擎 0.1.94）

- 参数：`--max-context 16384 --expert-cache auto --prefill 4096 --kv int8 --spec 2 --vram-reserve-mib 512`；无 `--kv-grow`、无 `--ple-io direct`；环境 `STRATA_RAM_KEEP_GIB=4`、`STRATA_ARENA_PIN_GIB=12`；实际 `prompt_tokens=48`。
- 加载 `/health` **150.6s**；冷 TTFT 4.644s / 总 11.089s / prefill 10.8 tok/s / decode **6.5 tok/s** / 输出 43 / cached=0 / expert cache 73.2%。
- 热 1：TTFT 0.140s / 3.319s / decode **14.0** / 45 tok / cached 43 / 99.6%；热 2：0.121s / 2.014s / **24.4** / 47 tok / 99.5%；热 3：0.110s / 2.697s / **19.1** / 50 tok / 99.5%。
- 热中位 **19.1 tok/s（14.0–24.4）**，热 TTFT 中位 0.121s。
- 资源：加载后 RAM 已用 25.32GB / 可用 6.53GB；GPU 独占 7295.7MB、共享 9420.4MB；停止后 RAM 可用 24.49GB、GPU 独占 565.2MB。
- 对比 4.2 旧基线（0.1.93）：加载 101.8 → 150.6s，冷 decode 仍 6.5，热中位 13.7 → 19.1，峰值 RAM 23.56 → 25.32GB。**同时换了引擎、参数、测试壳，不能单独归因成 ST 调度提升。**

### 4.4 2026-12-29 晚 T3：三模型长上下文阶梯（1 冷 + 3 热）

> **口径警告**：本节及 4.6 的 decode 数值是“固定校验码答案复述”测试，不是日常开放聊天速度。测试 prompt 含校验码 `T3-2026-12-29-QWEN4-LONG-7F3A`，模型只输出约 25 tokens，suffix draft 高命中（例如 IQ3 4K 首轮 16/17 accepted、128K 首轮 15/21 accepted），所以数字被投机复述显著放大。真实开放题聊天见 4.4.1。

实际 prompt tokens 固定为 3899 / 7880 / 15924 / 32079 / 64710 / 130387 / 236192；表中“热中位”为 3 次热 decode 中位数。

**IQ4_XS（context=262144，加载 68.4s）**

| 目标档 | 实际 prompt | 冷 TTFT | 冷 prefill (tok/s) | 冷 decode (tok/s) | 热 decode 3 次 | 热中位 |
|---|---:|---:|---:|---:|---|---:|
| 4K | 3899 | 10.592s | 369.0 | 71.8 | 81.5 / 85.0 / 96.4 | 85.0 |
| 8K | 7880 | 8.155s | 969.1 | 89.3 | 95.8 / 95.4 / 97.7 | 95.8 |
| 16K | 15924 | 13.312s | 1198.7 | 76.3 | 80.1 / 79.1 / 83.1 | 80.1 |
| 32K | 32079 | 26.529s | 1210.9 | 76.2 | 74.5 / 76.6 / 76.9 | 76.6 |
| 64K | 64710（cached 20050） | 37.757s | 1184.3 | 72.7 | 69.8 / 72.6 / 74.4 | 72.6 |
| 128K | 130387（cached 56590） | 67.720s | 1091.4 | 67.2 | 64.0 / 66.2 / 67.8 | 66.2 |
| 256K 近似 | **236192**（cached 122618） | 111.698s | 1017.9 | 61.4 | 57.9 / 60.3 / 63.3 | 60.3 |

热 TTFT 各档约 0.075–0.157s；236K 长输入后 RAM 可用约 4.37GB / 已用约 27.47GB。

**IQ3_XXS（context=131072，加载 66.3s；256K 档因启动失败未测）**

| 目标档 | 实际 prompt | 冷 TTFT | 冷 prefill (tok/s) | 冷 decode (tok/s) | 热 decode 3 次 | 热中位 |
|---|---:|---:|---:|---:|---|---:|
| 4K | 3899 | 25.607s | 152.9 | 39.1 | 89.3 / 97.8 / 103.1 | 97.8 |
| 8K | 7880 | 7.457s | 1060.2 | 106.6 | 105.0 / 107.3 / 107.5 | 107.3 |
| 16K | 15924 | 10.546s | 1513.9 | 94.8 | 90.7 / 92.7 / 89.1 | 90.7 |
| 32K | 32079 | 21.300s | 1508.6 | 92.6 | 87.5 / 89.6 / 91.3 | 89.6 |
| 64K | 64710 | 30.845s | 1450.1 | 88.8 | 84.2 / 85.6 / 86.5 | 85.6 |
| 128K | 130387（cached 56590） | 55.579s | 1330.0 | 82.6 | 79.5 / 80.5 / 82.1 | 80.5 |

**Qwen4-Strata（context=32768，加载 150.6s；只测到 32K）**

| 目标档 | 实际 prompt | 冷 TTFT | 冷 prefill (tok/s) | 冷 decode (tok/s) | 热 decode 3 次 | 热中位 |
|---|---:|---:|---:|---:|---|---:|
| 4K | 3899 | 24.271s | 161.8 | 18.0 | 40.2 / 49.3 / 55.2 | 49.3 |
| 8K | 7880 | 7.304s | 1084.1 | 53.1 | 52.3 / 56.1 / 58.1 | 56.1 |
| 16K | 15924 | 10.645s | 1501.5 | 45.8 | 42.3 / 45.6 / 49.2 | 45.6 |
| 32K | 32079 | 21.422s | 1500.7 | 43.9 | 36.9 / 40.3 / 44.8 | 40.3 |

- 长上下文热 decode（固定答案复述口径）排序：**IQ3_XXS（约 80–107）> IQ4_XS（约 58–98）> Qwen4-Strata（约 37–58）**；三者上限不同，不能当作统一上限下的严格横比，也不能当开放聊天速度。
- 在 12-29 T3 这一轮，IQ4_XS 是唯一实际跑过 236K 的模型；IQ3_XXS 卡在 128K 上限；Qwen4-Strata 只到 32K（12-30 已补测到 256K 上限、实际 250,505 prompt，见 4.7）。
- 观察：三模型在 64K 后随输入变长逐步降速；IQ3_XXS 4K 档冷 TTFT 异常偏高（25.6s，热 3 次正常），可能与首次加载后首次冷请求有关，不能当稳定值。**以上 decode 数字均为固定答案复述口径，不是开放聊天速度。**

### 4.4.1 2026-12-29 深夜补充：MTP 兼容性与真实开放聊天速度

- 目的：确认关闭 MTP 是否是 RX 7600 8GB 上唯一选择；测试用 IQ3_XXS、16K 上限、同一开放中文题（写约 300 字雨后广州街道），`reasoning_effort=none`、`max_tokens=192`，MTP `--spec 3 --spec-min-p 0.5`，其余与当前预设一致（`--vram-reserve-mib 512`、`STRATA_RAM_KEEP_GIB=4`、`STRATA_ARENA_PIN_GIB=12`）。
- 崩溃复现与绕过：直接开 MTP 会加载 522 MiB MTP 层 + 170.3 MiB draft head，然后在 prompt 的 hipBLASLt 报 `Hip error: unspecified launch failure (719) ... hipblaslt.cpp:468`；设置 `STRATA_PF_GEMM=0`（或 `STRATA_GFX11_WMMA_DEFAULTS=0`）后不再崩溃，MTP 可完整聊天，说明不是 MTP 层本身不能用。
- 但速度不升反降：`PF_GEMM=0` + MTP 5.9 tok/s（32.6s / 192 tokens，draft accepted 60/161）；`--mtp-hnorm stream` 6.2 tok/s（58/146）；关闭 MTP 的 16K 对照 7.8 tok/s（同一题 expert cache 命中 84.7%）。原 128K 非 MTP 预设的真实聊天日志为 8.0–8.6 tok/s。
- 原因：MTP 占约 0.69 GiB 显存，expert cache 由 3150 槽缩到 2509 槽，缓存命中率进一步下降；草稿接受率仅约 37–38%，每轮验证成本大于收益。**结论：128K 预设继续关闭 MTP；8GB 卡上 IQ3_XXS 真实开放聊天约 8–9 tok/s，40+ 不现实。**
- 原始脚本/配置/结果在本地 `D:\AI\记录\35B测速\Qwen4无审查测速\2026-12-29_MTP兼容测试\`，未提交到仓库。

### 4.5 2026-12-29 晚 T4：三模型精度/质量横评（18 题 × 3 轮，规则初判）

- 条件：18 题 × 3 轮 = 54 题次；`temperature=0.0`、`max_tokens=200`、thinking off；每题附约 2K tokens 长文背景；三模型均以 `context=32768` 加载（Qwen4-Strata 150.6s、IQ3 65.3s、IQ4 70.3s）。
- 维度：数学 4、逻辑 1、代码生成 1、代码理解 2、指令遵循 2、中文知识 3、长文细节 4、逻辑/数学 1。

| 模型 | 总分 | 正确率 | 失败项 |
|---|---:|---:|---|
| Qwen4-Strata | **48/54** | **88.89%** | 数学 9/12；`q04_math_runner` 3 轮均 `**39**`（期望 93）；`q15_logic_widgets` 3 轮均 `20`（期望 5） |
| IQ3_XXS | **51/54** | **94.44%** | 仅数学 9/12；`q04_math_runner` 3 轮均 `**45**` |
| IQ4_XS | **51/54** | **94.44%** | 仅数学 9/12；`q04_math_runner` 3 轮均 `31` |

- `q04_math_runner`：第 1 天 3 公里、之后每天翻倍，5 天总里程应为 93；三模型都答错且各自三轮一致，不是温度随机性。
- 结论：这套题上 IQ3_XXS 与 IQ4_XS 规则得分相同、高于 Qwen4-Strata；但题目量小、规则评分未人工逐条复核、Qwen4-Strata/IQ3 配方不同，**不能把差异全归因到量化档位**，也不能断言 IQ3_XXS 精度等同 IQ4_XS。下一步人工复核失败原始答案和格式遵循。

### 4.6 2026-12-29 晚 T5：IQ4_XS 256K 极限档（Qwen4-Strata 256K 后于 12-30 补测）

- 参数：基础 IQ4 参数 + `--ram-keep-gib 0`、`--max-context 262144`；`STRATA_RAM_KEEP_GIB=0`、`STRATA_RESIDENT_HEADROOM_GIB=1`、`STRATA_ADAPT_OVERLAP_RESIDENT=1`。
- 加载：`/health loaded=true`、`max_context=262144`，**70.9s**；加载后 RAM 可用 5.27GB / 已用 26.58GB；GPU 独占 7250MB、共享 **15645MB**；停止后 RAM 可用 26.03GB / 已用 5.82GB。
- 长输入目标 250000，实际 **236192** tokens；1 冷 + 3 热，`max_tokens=64`：

| 轮次 | TTFT | prefill / decode | 输出 | 备注 |
|---|---:|---|---:|---|
| 冷 | **239.281s** | prefill **988.1 tok/s** / decode **31.5 tok/s** | 25 | cached=0；总 239.945s |
| 热 1 | 0.159s | decode **51.5 tok/s** | 25 | cached 236187 |
| 热 2 | 0.158s | decode **51.7 tok/s** | 25 | cached 236187 |
| 热 3 | 0.161s | decode **58.4 tok/s** | 25 | cached 236187 |

- 首请求精确返回校验码 `T3-2026-12-29-QWEN4-LONG-7F3A`，长文开头 recall 通过。
- 对比标准档 IQ4_XS 在 236K 档：冷 TTFT 111.7 → 239.3s，冷 decode 61.4 → 31.5，热中位 60.3 → 51.7（均为固定答案复述口径）。**能跑但更慢、更吃内存，不建议日常默认。**
- Qwen4-Strata 256K：12-29 当时未验证（T3 只加载到 32768）；12-30 补测 262144 上限加载 164.1s，实际 250,505 prompt 通过，详见 4.7。

### 4.7 2026-12-30：三模型日常开放聊天测速与 Qwen4-Strata 32K/64K/128K/256K 上限

- 测试日归属 **2026-12-30**；测试壳新增 `qwen4_strata` 预设（`presets.json` 保留 IQ3_XXS 128K、IQ4_XS 256K 原预设），默认模型改为 Qwen4-Strata；`server.py` 的 `/api/chat` 透传 `temperature`、`top_p`、`presence_penalty`、`frequency_penalty`。已核对 `newChat()` 只清 `messages`，不调用 `/api/stop` 或 `/api/start`。
- 第一次加载时后台有 WorkBuddy 占用，停止后从干净状态重跑；本节全部为重跑数据。

**开放聊天结果（正式 3 次，独立新对话；1 热身未计）**

| 模型（上限） | 加载耗时 | 热身 decode / TTFT / 总耗时 | 正式 decode 3 次 | 正式中位（范围） | 正式 TTFT 中位 | 正式总耗时中位 | 输出 tokens | 正式 prompt / cached | expert cache（末次） |
|---|---:|---|---|---:|---:|---:|---:|---:|---:|
| Qwen4-Strata（32768） | 143.2s | 8.0 / 10.36s / 84.80s | 8.9 / 9.9 / 10.1 | **9.9（8.9–10.1）** | 0.158s | 60.58s | 600 / 600 / 600 | 205 / 200 | 99.4%，+37.3% PCIe |
| Qwen4-IQ4_XS（262144） | 79.7s | 6.7 / 13.28s / 102.35s | 7.4 / 8.0 / 9.0 | **8.0（7.4–9.0）** | 0.345s | 75.69s | 600 / 600 / 600 | 205 / 200 | 71.1%，+1.1% PCIe |
| Qwen4-IQ3_XXS（131072） | 69.6s | 9.6 / 9.95s / 71.96s | 10.5 / 12.6 / 13.5 | **12.6（10.5–13.5）** | 0.081s | 47.77s | 600 / 600 / 600 | 205 / 200 | 84.3%，+3.4% PCIe |

补充：三模型测速后 RAM 已用 / 可用分别为 Strata 25.79 / 6.06GB、IQ4_XS 23.65 / 8.20GB、IQ3_XXS 22.66 / 9.18GB；GPU 独占 / 共享（约）分别为 7388 / 10053MB、7896 / 14403MB、7355 / 14982MB。三次正式请求均 `finish_reason=length`、600 tokens，无报错、无 thinking 输出；`cached_tokens=200` 是 system 提示词缓存，不是同一对话续写。**本轮开放聊天排序为 IQ3_XXS 12.6 > Qwen4-Strata 9.9 > IQ4_XS 8.0 tok/s**；不能把 4.4/4.6 的固定答案复述速度当日常聊天速度。

**Qwen4-Strata 上下文上限探测（确定性长文 + 校验码，单次）**

| `--max-context` | 加载耗时 | 加载后 RAM 已用 / 可用 | GPU 独占 / 共享（约） | 实际 prompt tokens | TTFT | 总耗时 | prefill tok/s | decode tok/s | 校验码 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 32768 | 238.7s（重载） | 25.77GB / 6.09GB | 7418MB / 9960MB | 26294 | 40.953s | 42.198s | 645.0 | 17.7 | 通过 |
| 65536 | 132.2s | 27.57GB / 4.27GB | 5848MB / 11943MB | 54470 | 319.975s | 321.653s | 170.3 | 13.6 | 通过 |
| 131072 | 134.8s | 28.08GB / 3.77GB | 5942MB / 12679MB | 111254 | 702.048s | 703.531s | 158.5 | 15.2 | 通过 |
| 262144 | 164.1s | 29.42GB / 2.42GB | 未记录（测试后已停止） | 250505 | 1643.394s | 1644.833s | 152.5 | 15.7 | 通过 |

- 32K / 64K / 128K / 256K 四个上限均加载成功并精确返回校验码；256K 档实际 **250,505 prompt tokens**（`completion_tokens=25`、`cached_tokens=0`、`finish_reason=stop`），未填满 262,144，不能写成“已稳定填满 256K”；128K 档实际 **111,254 prompt tokens**，未填满 131,072。
- 128K 档首请求 TTFT 约 **702s（11.7 分钟）**、prefill 158.5 tok/s、decode 15.2 tok/s，expert cache 30.0% 命中、+12.4% PCIe；256K 档首请求 TTFT **1643.394s（约 27.4 分钟）**、总 1644.833s、prefill 152.5 tok/s、decode 15.7 tok/s，expert cache 26.3% 命中、+12.8% PCIe；均属于“能加载、能返回”，不是日常长上下文体验。
- 资源：64K/128K 加载后 RAM 仅剩约 4.27GB / 3.77GB；256K 加载后 RAM 已用/可用 29.42GB / 2.42GB，探测中约 29.87GB / 1.98GB。
- 加载波动：Qwen4-Strata 32K 在开放聊天首次加载 143.2s，之后重载做上下文探测 238.7s；两次都保留，不强行归因。

## 5. 失败与异常记录

1. **DFlash2 不可用**：启动提示 `DFlash2 isn't on this AMD card yet`；即使模型支持也被后端拒绝，缺这项 N 卡投机加速。
2. **IQ3_XXS 开 MTP 崩溃（已定位绕过，但 8GB 下仍不划算）**：在 `strata serve: the prompt path borrows 1177 CUDA0 cache slots` 后报 `Hip error: unspecified launch failure (719) ... hipblaslt.cpp:468`，exit 1；设置 `STRATA_PF_GEMM=0`（或 `STRATA_GFX11_WMMA_DEFAULTS=0`）可绕过崩溃并运行，但 MTP 占用约 0.69 GiB 显存导致 expert cache 缩水，真实开放题只有 5.9–6.4 tok/s，比关闭 MTP 的 7.8–8.6 tok/s 更慢。128K 预设继续通过 `drop_keys` 移除 `qwen4_mtp`/`qwen4_mtp_mode`。
3. **pinned memory 耗尽**：首次在 `strata serve: verify` 阶段退出，报 `mapped staging allocation failed [pinned-memory-exhausted]`；设置 `STRATA_ARENA_PIN_GIB=12` 后 4 次运行全部正常。
4. **干净环境检查拦下一次 32K 尝试**：检测到桌面聊天程序占用，脚本中止（未加载模型），该目录保留为无效记录，不算有效数据。
5. **bat 中文编码坑**：最初把 bat 写成 UTF-8 + LF，cmd 在中文路径下拆坏命令（`'IQ4_XS' 不是内部或外部命令` 等）；改成纯 ASCII + CRLF 后修复。
6. **32K 波动大**：IQ3_XXS 32K 热 decode 前两次 16.6 / 18.0，第三次 48.7 tok/s；expert cache 尚未稳定，不能只看中位数下结论。
7. **IQ3_XXS 262144 上限启动失败（2026-12-29 T2）**：尝试 1（262144 / prefill auto）84.4s 退出，engine 日志 `iq_embed_rows: unspecified launch failure`，发生在 `strata verify: capturing the 1-token window (660 MiB of VRAM free)` 后；尝试 3（262144 / prefill 4096）64.4s 退出，报 `strata serve: verify: stream create failed`，借用 1412 cache slots（1.55GiB）；尝试 4（258048 / auto）64.3s 同样 `verify: stream create failed`，借用 1889 slots（2.08GiB），free VRAM 约 660MB。同参数 context=131072 可加载（60.8s）并正常停止。归因：`HIP error/crash` + 8GB 显存边界，不是 prefill 超时。
8. **Qwen4-Strata 256K 随后在 12-30 补测通过**：12-29 T1/T4 只能以 16384/32768 加载，T3 也只到 32768；12-30 改用 `--max-context 262144` 加载成功（164.1s），实际 250,505 prompt tokens 校验通过，但 TTFT 1643.394s，只适合极限验证。
9. **Qwen4-Strata 256K/128K 均未填满窗口（2026-12-30）**：32K/64K/128K/256K 上限均通过加载与校验码，但 256K 档实际 250,505 prompt（未填满 262,144），128K 档实际 111,254 prompt（未填满 131,072）；不能写成“已稳定填满 128K/256K”。另外首次 32K 加载时有 WorkBuddy 占用，已丢弃并重跑。

## 6. 限制与下一步

- 长上下文的“256K 档”没有真正灌满：IQ4_XS T5 实际 **236192 tokens**（脚本目标 250000），Qwen4-Strata 256K 实际 **250,505 tokens**（目标 250000、`chars_per_token=1.93`）；所有 T3/T5/12-30 长输入均为单次长文档重复查询，未做多轮长对话、跨会话或真实业务文本；其 decode 数值是固定答案复述口径，不能当日常聊天速度。
- **真实开放聊天速度（2026-12-30 同题 3 次正式）**：同一日常开放题、`max_tokens=600`、温度 0.7、thinking off，中位 IQ3_XXS 128K **12.6 tok/s**（10.5–13.5）、Qwen4-Strata 32K **9.9**（8.9–10.1）、IQ4_XS 256K **8.0**（7.4–9.0）；均输出满 600 tokens。12-29 单次开放题 IQ3_XXS 128K 约 8–9 tok/s（16K 对照 7.8，MTP 兼容模式 5.9–6.4）为另一组样本，不混算。8GB 显存卡上 35B 不适合期待 40+ tok/s；日常流畅档优先 Qwen3-8B（见 Qwen3-8B 文档，约 48–52 tok/s）。
- **Qwen4-Strata 上限已补到 256K（2026-12-30）**：32K/64K/128K/256K 上限均通过加载与校验码；256K 档实际 250,505 prompt、TTFT 1643.394s（约 27.4 分钟）、加载后 RAM 可用约 2.42GB；128K 实际 111,254 prompt、TTFT 702s；均未填满窗口，只适合“验证上限”，不建议作为日常长上下文默认。
- **IQ3_XXS 不能以 262144 初始化**；如果日常需要 200K+ 输入，当前可用 IQ4_XS（标准档优先于 T5 极限档）或做极限验证的 Qwen4-Strata 256K；IQ3_XXS 的实际上限是 128K。
- **Qwen4-Strata 256K 可加载并处理 250,505 prompt tokens，但 TTFT 27.4 分钟**；T1 显示新环境下它仍最慢（冷 decode 6.5、热中位 19.1、加载 150.6s），精度规则分也最低（48/54），暂不建议作为主力。
- **IQ3_XXS 精度尚未被证明等同 IQ4_XS**：T4 规则初判同为 51/54，但题目量小、未人工复核，且两者配方不同；下一步应人工复核 `q04_math_runner` 和 `q15_logic_widgets` 原始答案。
- **T5 极限档只适合边界实验**：热中位 51.7 tok/s（固定答案复述口径）、冷 TTFT 239.3s、共享显存 15645MB；未测长时间连续会话后的 RAM/页面文件稳定性。
- 短提示词 2026-12-28 数据（48 prompt tokens）仍只代表 warm-chat；与长上下文测试不可混算。
- 对外技术报告/Issue 参考：<https://github.com/Niko1221/Strata/issues/11849>（原始 Qwen4-Strata 基线）；2026-12-29 晚的 T1–T5 评论已发布，深夜已在原评论补 T3 复述口径更正并追加 MTP 兼容性结果（见 4.4.1）。

## 7. 待验证优化线索（均未执行）

以下只是后续 A/B 候选，不改变当前主测试变量，未执行前不能当结论：

- **官方 HIP prompt 侧开关（gfx1102 / Windows 未逐一验证）**：
  - `STRATA_HIP_WMMA=1`：QSA prompt attention 走矩阵核，需要 `--kv int8`；Windows / gfx11 需手动开启；非逐位一致，greedy 可能约第 50 token 后变化。
  - `STRATA_HIP_PROMPT_F16=1`：16-bit prompt GEMM 走 FP16；gfx11 需手动开启，Windows/gfx1102 未验证；RDNA2 社区 prompt 约 +11%–14%。
  - `STRATA_GDN_CHUNKED=1`：gfx11 chunked prompt GDN，文档明确接受 gfx1102，但速度和数值只在 gfx1151 验证。
  - `STRATA_PF_FUSED=1`：离散 gfx11 / Windows 的 prompt 专家 int8 矩阵核路径；是否对 IQ3_XXS 生效以 0.1.94 启动日志为准。
  - 这些主要影响 prompt/prefill 和长文本首字延迟，不一定提升逐 token decode；应在长 prompt 测试中单独对照，并记录输出差异/质量。
- **Windows 显存预留地板**：Strata `docs/AMD_HIP.md` 写 Windows 6–8GB 离散卡引擎自身的 `--vram-reserve-mib` 地板为 **640 MiB**；低于它可能触发 WDDM 把显存页回 RAM，命令行显式传数会覆盖引擎规则。当前公共参数显式传 `512`，可在 16K/32K/256K 做 `512 vs 640 vs 768` 对照，观察共享显存、延迟抖动与 decode。
- **`STRATA_RDNA23` 上游缺口**：官方文档把 `STRATA_RDNA23=1` 限定在 RX 7900 XT/XTX/GRE（gfx1100），RX 7600（gfx1102）没有这组默认。Strata Issue #9116（open）里的 fork `agentic-perf` 给 gfx1102 增加了 `STRATA_RDNA23=1` 访问，在 RX 7600 XT 16GB + Linux + Ryzen 9 7950X 上测得 8K/64K/192K decode 约 91.3/93.3/86.1 tok/s；但未合并到 main，issue 写明 Windows 未构建。仅观察，不直接采用 fork。
- **KV / 投机 / 8GB 社区调优（AMD 未验证）**：Issue #9374（RTX 4060 Laptop 8GB，CUDA/Flash2）报告 int8 KV 在该 CUDA 路径 decode 比 fp16 慢约 2×，并使用 `--lookup-max-t 16 --lookup-sizes 4,8,12,16`、`--spec 6`、`--expert-cache-per-layer`、`--expert-profile` 等；这些要么是 CUDA 路径、要么需先确认 0.1.94 CLI 是否支持，不能直接套到 gfx1102。可在 16K/32K 低成本试 `--kv int8` vs `--kv fp16`（256K fp16 需约 5.0GiB，不适合 8GB 卡）。
- **当日生态动态（2026-12-29 检索）**：Strata 最新仍为 0.2.44 / engine 0.1.96（12-25），无新提交；Issue #11849 仍 open、0 评论；llama.cpp 最新 b13792 当日提交无 ROCm/HIP/gfx1102 专属；Ollama 最新 v0.40.26 改动为 tool calling/MLX/流式等；ComfyUI 最新 v0.50.0，当日提交为 partner nodes/GetImageSize/ImageFlip；ROCm 最新 release 仍 7.14.0。结论：没有当天能直接用的新优化。

参考：

- Strata AMD 文档：<https://github.com/Niko1221/Strata/blob/main/docs/AMD_HIP.md>
- Strata Qwen4 文档：<https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md>
- Issue #9116：<https://github.com/Niko1221/Strata/issues/9116>
- Issue #9374：<https://github.com/Niko1221/Strata/issues/9374>
