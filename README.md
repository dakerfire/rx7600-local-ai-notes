# 本地 AI 实验笔记（RX 7600 8GB + 32GB RAM）

> 语言：中文为主（文末附 English summary）  
> 硬件：Intel i5-12400F / AMD Radeon RX 7600 8GB（gfx1102）/ 32GB RAM / Windows 11  
> 最近更新：2026-12-30  
> 整理与验证协助：小言（基于实际运行记录整理）

## 这是什么

这是一个个人本地 AI 实验仓库，记录在 **8GB 显存 A 卡 + 32GB 内存** 条件下跑本地模型、生图工具与端侧模型的过程、参数、结果、失败和边界。它不是官方 benchmark，也不代表所有同型号显卡；每篇文档都会写清当时的软件版本、模型包和测试口径。

重点关注：

- **Qwen4-35B-A3B（MoE）**：用 Strata HIP 后端在 RX 7600 8GB 上跑 Qwen4-Strata、UD-IQ4_XS、GSQ-RCO-IQ3_XXS。
- **Qwen3-8B（Ollama）**：聊天壳、thinking ON/OFF、16K 上下文占满显存的问题，以及 6K 生词方案。
- **ComfyUI / SDXL / NoobAI-XL**：ROCm 版本对照、启动参数 A/B、姿势控制与局部重绘的失败记录。
- **端侧 4B**：Realme GT Neo2 的 llama.cpp 测速与“多轮后卡死”结论（项目已永久暂停，仅留技术记录）。

## 文档导航

| 文档 | 内容 |
|---|---|
| [测试规范与踩坑](docs/00-test-methodology.md) | 干净环境、1 冷 + 3 热、实际上下文口径、bat 编码、pinned memory、MTP/DFlash2 限制 |
| [早期环境整理与提示词助手改造](docs/00-early-setup-and-tooling.md) | 2026-12-25：目录/环境变量整理、Ollama/Strata 路径验证、提示词助手流式改造与首答优化 |
| [Qwen4-35B-A3B 当前记录](docs/llm/qwen4-35b-a3b-rx7600.md) | 当前有效配置、16K/32K 短提示词结果、Qwen4-Strata 基线、限制与待验证优化线索 |
| [Qwen3-8B 与 ComfyUI 生词扩展](docs/llm/qwen3-8b-and-comfyui-prompt.md) | 8B 聊天壳、thinking 对照、16K 显存占用、6K + q8_0 KV 轮换方案 |
| [SDXL / NoobAI-XL 生图记录](docs/image/sdxl-noobai-rx7600.md) | ROCm 7.2.1 vs ROCm 10、启动参数 A/B、OpenPose/img2img/局部重绘验收 |
| [手机端 4B 暂停记录](docs/llm/phone-4b-paused.md) | 骁龙 870 / 12GB 上 llama.cpp 测速、线程绑核、上下文与卡顿结论 |
| [2026-12-28 Qwen4 短提示词测速](journal/2026-12-28-qwen4-short-context.md) | 开测日 12-28（跨夜至 12-29 早）：IQ4_XS / IQ3_XXS 16K/32K 四组结果 |
| [2026-12-29 今晚测试日志](journal/2026-12-29.md) | T1–T6 实测结果：IQ4_XS 236K、IQ3_XXS 128K 上限、精度 18×3、IQ4 极限档与 8B 6K 生词轮换 |
| [2026-12-30 测试日志](journal/2026-12-30.md) | 三模型同题日常开放聊天测速；Qwen4-Strata 32K/64K/128K/256K 上限探测（256K 实际 250,505 prompt；128K 实际 111,254 prompt） |

## 30 秒结论

- **Qwen4-35B-A3B 能跑，三档定位很不一样**：IQ3_XXS 最轻，但 262144 上限启动失败，实际上限 128K；IQ4_XS 在 12-29 标准档实际跑过 236K 输入（加载 68.4s）；Qwen4-Strata 在 12-30 补测 32K/64K/128K/256K 上限均通过加载与校验，256K 档实际 250,505 prompt、TTFT 1643.394s（约 27.4 分钟），128K 档实际 111,254 prompt、TTFT 702s（新环境短提示加载 150.6s）。
- **开放聊天速度（2026-12-30 同题 3 次正式）**：同一日常开放题、`max_tokens=600`、温度 0.7、thinking off，中位 **IQ3_XXS 128K 12.6 > Qwen4-Strata 32K 9.9 > IQ4_XS 256K 8.0 tok/s**（范围 10.5–13.5 / 8.9–10.1 / 7.4–9.0），均输出满 600 tokens。T3/T5 的 37–107 tok/s 是**固定校验码答案（答案已在提示词里）的复述吞吐**，输出只有 25 tokens、suffix draft 大量命中，**不是开放聊天速度**；12-29 单次开放题 IQ3_XXS 128K 约 8–9 tok/s，16K 对照 7.8 tok/s，开 MTP 虽可用 `STRATA_PF_GEMM=0` 绕过崩溃但 8GB 显存下只有 5.9–6.4 tok/s，所以预设继续关闭 MTP。日常 40+ tok/s 请用 8B 档或更大显存卡。
- **“256K 档”没有真正灌满 262,144**：IQ4_XS T5 目标 250000、实际 `usage.prompt_tokens=236192`；Qwen4-Strata 256K 目标 250000、实际 **250,505**（completion 25，total 250,530），仍未填满 262,144。IQ3_XXS 的 250K prompt 从未执行。不能写成“完整灌满 256K”。
- **精度（18 题 × 3 轮，规则初判）**：Qwen4-Strata 48/54（88.89%），IQ3_XXS 与 IQ4_XS 各 51/54（94.44%）；三模型都错 `q04_math_runner`（期望 93，分别答 39/45/31），Qwen4-Strata 还错 `q15_logic_widgets`（20 vs 5）。题目小、未人工复核，不能把差异全归因到量化档位。
- **IQ4_XS 256K 极限档能跑但更慢**：236K 冷 TTFT 239.3s、热中位 51.7 tok/s（固定答案复述口径）、共享显存 15645MB；对比标准档冷 TTFT 111.7s、热中位 60.3，不建议日常默认。
- **8B 生词方案实测可用**：6K + `OLLAMA_FLASH_ATTENTION=1` + `OLLAMA_KV_CACHE_TYPE=q8_0`，`ollama ps` 5.7GB / 100% GPU / CONTEXT 6144，峰值专用 6.4–6.6GB、共享 0.2–0.3GB，回答后自动卸载；**ComfyUI 加载 SDXL 后不能与 8B 共存，生词前先关 ComfyUI，35B 单独用**。
- **生图侧**：ROCm 10 热机约比 ROCm 7.2.1 快 8.7%（31.63s vs 34.64s/张），但 `--fast fp16_accumulation` 首轮“快 24%”被复测推翻；OpenPose 精确控动作未通过，参考图 img2img 可用，完整局部重绘/放大链路已撤回通过结论。
- **手机端 4B 已永久暂停**：12GB 内存 + 4B 权重/KV + 多轮上下文会导致严重卡顿，当前不达日常可用标准。

## 数据与隐私边界

- 仓库只收录**脱敏后的摘要、参数、结果表、失败记录和结论**。
- 原始 stdout/stderr、完整日志、逐题输出、长对话原文、测试图片（包括不适合公开的内容）只保留在本地，不提交。
- 不包含 API key、代理地址、本机用户名/路径、设备序列号等个人信息。
- 文中的模型名包含社区 `abliterated` 变体，仅用于技术记录；不代表推荐或保证其输出适合所有场景。

## English summary

Chinese-language lab notes from a Windows desktop with an **AMD RX 7600 8GB (gfx1102)**, Intel i5-12400F and 32GB RAM. The notes cover running **Qwen4-35B-A3B (MoE) with Strata HIP**, **Qwen3-8B with Ollama**, **ComfyUI / SDXL / NoobAI-XL**, and a paused phone-side 4B experiment. They include working configs, timings, failed attempts, and explicit limitations. The 2026-12-29 run tested real long inputs (actual prompt tokens up to 236,192), accuracy (18 questions × 3 runs), and a 6K-context 8B prompt-generation extension: IQ4_XS was the only pack that actually ran ~236K (after an IQ3_XXS 262,144-context startup failure), IQ4/IQ3 scored 51/54 and Qwen4-Strata 48/54 in rule-based grading, and the 8B 6K extension ran fully on GPU and unloaded after each answer. **Important speed caveat:** the 37–107 tok/s T3/T5 long-context numbers are fixed-answer recall throughput (the checksum answer was already in the prompt and only 25 tokens were generated, so suffix drafting hit often); they are not open-ended chat speed. The 2026-12-30 run added a Qwen4-Strata preset to the test shell, measured same-prompt open-ended chat at 600 output tokens (median IQ3_XXS 12.6, Qwen4-Strata 9.9, IQ4_XS 8.0 tok/s; 3 formal runs each), and probed Qwen4-Strata context limits: 32K/64K/128K/256K settings loaded and answered the checksum, with 111,254 actual prompt tokens / 702s TTFT at the 128K setting and 250,505 actual prompt tokens / 1643.394s TTFT at the 256K setting (not full 262,144). On this 8GB card, open-ended IQ3_XXS chat is about 8–9 tok/s (16K control: 7.8 tok/s); enabling MTP via `STRATA_PF_GEMM=0` avoided the crash but reduced speed to 5.9–6.4 tok/s, so MTP stays disabled in the 128K preset. The original Qwen4-Strata baseline is also tracked in [Strata Issue #11849](https://github.com/Niko1221/Strata/issues/11849). This is a personal lab notebook, not an official benchmark.
