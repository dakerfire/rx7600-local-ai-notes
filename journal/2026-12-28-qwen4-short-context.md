# 2026-12-28 Qwen4-35B-A3B：16K / 32K 短提示词测速

> 开测日：2026-12-28（晚间开测，跨夜至 2026-12-29 早完成；按开测日归档）  
> 状态：已完成  
> 平台：i5-12400F / RX 7600 8GB / 32GB RAM / Windows 11  
> 当前有效配置与解释见 [Qwen4-35B-A3B 当前记录](../docs/llm/qwen4-35b-a3b-rx7600.md)

## 1. 目标

在统一干净环境下，对 IQ4_XS 与 IQ3_XXS 分别跑 16K / 32K 上限，确认能否加载、内存/显存峰值、冷/热 decode 与 expert cache 命中变化，并和 Issue #11849 的 Qwen4-Strata 基线分开比较。

## 2. 方法与条件

- Strata 0.2.44 / build 0.1.96，Qwen4 引擎 0.1.94-windows-x86_64-hip。
- 环境变量：`STRATA_RAM_KEEP_GIB=4`、`STRATA_ARENA_PIN_GIB=12`。
- 公共参数：`--expert-cache auto --prefill 4096 --kv int8 --spec 2 --vram-reserve-mib 512`，`--max-context` 分别为 16384 / 32768；thinking off、drafting off、vision off。
- IQ3_XXS 需 `drop_keys` 关闭 `qwen4_mtp`/`qwen4_mtp_mode`（开 MTP 会 HIP 719 崩溃）。
- 提示词固定：system「你是一个简洁、准确的助手。直接回答，不要客套。」；user「用一句话解释什么是 MoE。」，共 48 prompt tokens；`stream=true`、`temperature=0.3`、`max_tokens=200`。
- 每次运行：1 次冷启动 + 3 次热启动；测速前确认干净环境（曾拦截一次因为桌面聊天程序占用导致的无效尝试）。
- 重要口径：实际 prompt 仅 48 tokens，16K/32K 只是 `--max-context` 上限；**本日数据不是长上下文测试**。

## 3. 结果

| 运行 | 模型 / 上限 | 加载 | 冷 TTFT / 总耗时 / decode / 输出 | 热 decode（3 次） | 热中位 | 峰值 RAM | 峰值 GPU |
|---|---|---:|---|---|---:|---:|---:|
| IQ4_XS 16K | UD-IQ4_XS / 16384 | 25.1s | 4.020s / 9.983s / 7.9 tok/s / 48 tok | 10.4 / 28.9 / 44.2 | 28.9 tok/s | 23.82GB | 7198.3MB |
| IQ4_XS 32K | UD-IQ4_XS / 32768 | 25.6s | 4.046s / 15.545s / 8.4 tok/s / 97 tok | 19.9 / 38.5 / 25.8 | 25.8 tok/s | 24.05GB | 7199.8MB |
| IQ3_XXS 16K | GSQ-RCO-IQ3_XXS / 16384 | 20.1s | 4.027s / 12.186s / 8.2 tok/s / 68 tok | 13.2 / 51.8 / 47.5 | 47.5 tok/s | 19.53GB | 7193.8MB |
| IQ3_XXS 32K | GSQ-RCO-IQ3_XXS / 32768 | 20.1s | 4.199s / 9.603s / 8.1 tok/s / 45 tok | 16.6 / 18.0 / 48.7 | 18.0 tok/s | 20.04GB | 7191.7MB |

expert cache 命中率（冷 → 热 1 → 热 2 → 热 3）：

- IQ4_XS 16K：49.6% → 78.6% → 81.0% → 82.5%
- IQ4_XS 32K：62.7% → 78.5% → 80.2% → 79.7%
- IQ3_XXS 16K：67.0% → 88.7% → 91.5% → 92.6%
- IQ3_XXS 32K：58.6% → 85.8% → 90.5% → 92.1%

## 4. 当天异常与修正过程

- 启动前做干净环境检查，桌面聊天程序占用时中止一次 32K 尝试，未计为有效数据。
- IQ3_XXS 开 MTP 崩溃（`Hip error: unspecified launch failure (719) ... hipblaslt.cpp:468`），改为 `drop_keys` 移除 `qwen4_mtp`/`qwen4_mtp_mode` 后通过。
- 早期 pinned memory 不足（`mapped staging allocation failed [pinned-memory-exhausted]`），设置 `STRATA_ARENA_PIN_GIB=12` 后恢复。
- 测速 bat 曾因 UTF-8 + LF 在中文路径下拆坏命令；改成纯 ASCII + CRLF 后正常。

## 5. 结论与遗留

- 4/4 运行成功，0 错误；IQ3_XXS 在加载、RAM 占用和短提示词热 decode 上都优于 IQ4_XS，但样本小、输出长度不固定、采样随机，不能据此断定质量更好。
- 32K 档热启动仍出现大幅波动（如 IQ3_XXS 16.6 / 18.0 / 48.7），expert cache 冷→热仍在爬升。
- 本日未测长输入、prefill 压力、256K 和精度；后续计划见 [2026-12-29 日志](2026-12-29.md)。
