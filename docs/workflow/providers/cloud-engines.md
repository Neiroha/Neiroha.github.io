---
title: 连接云端推理引擎
sidebar_label: 云端 / 免费额度
---

云端 TTS 适合试用、跨设备使用，或暂不部署本地模型的场景。这里的“免费”通常指免费层、试用额度、赠送 credit 或限时活动，额度和模型可用性会变化，最终以官方控制台显示为准。

## 通用步骤

1. 到云服务官网创建账号和接口密钥（API Key）。
2. 在 Neiroha 打开 **AI 服务（AI Services）**，点 **+**。
3. 选择对应适配器。
4. 填基础地址（`Base URL`）、接口密钥（`API Key`），必要时填模型名。
5. 点 **拉取全部（Fetch All）** 拉取模型和音色。
6. 打开启用开关。
7. 点 **健康检查（Health Check）**。
8. 在 **语音库（Voice Bank）** 创建角色，用快速测试生成一句短文本。

## 云端入口

| 服务 | Neiroha 适配器 | 为什么适合试用 | 详细页 |
|---|---|---|---|
| OpenAI | OpenAI TTS (Official) | Speech 和 Realtime 的模型、音色与平台要求见详情 | [OpenAI](./openai.md) |
| ElevenLabs | ElevenLabs | 读取账号音色，可上传参考录音注册克隆音色（Web 自 v0.6.2 起） | [ElevenLabs](./elevenlabs.md) |
| MiniMax Speech | MiniMax Speech | 支持国际站和中国大陆站，按音色 ID 发请求 | [MiniMax Speech](./minimax.md) |
| MiMo | OpenAI Chat Completions TTS | 一个 key 接 TTS / VoiceDesign / VoiceClone 风格模型，适合测试中文和中英混合 | [MiMo TTS](/workflow/providers/mimo) |
| Google Gemini TTS | Google Gemini TTS | 使用 AI Studio API Key，模型和试用额度见控制台 | [Gemini TTS](/workflow/providers/gemini) |
| Azure Speech | Azure Speech Service | Azure F0 免费层提供 Neural TTS 每月字符额度，语音列表稳定 | [Azure Speech](/workflow/providers/azure) |

## 免费额度使用建议

| 工作流 | 建议 |
|---|---|
| Quick TTS | 每次只生成一句，确认角色绑定没问题 |
| 对话 TTS | 先选 2 到 3 行手动生成，避免一开始就全部生成 |
| 段落 TTS | 先拆 3 到 5 个段落，确认长文本风格和成本 |
| 小说阅读器 | 预取数量设低，避免一打开就消耗大量额度 |
| 视频配音 | 先导入短字幕片段测试 cue 对齐，再批量生成 |

## 提供商限流要填

按账号的速率和额度设置提供商限流。收到 429 时，先在控制台检查剩余额度和速率。

| 字段 | 用途 |
|---|---|
| 最大并发 | 控制同时运行的 TTS 请求数量 |
| RPM | 每分钟请求数，适合 Gemini 这类明确限制 RPM 的服务 |
| TPM | 每分钟 token 数，适合按 token 计费或限制的服务 |
| RPD | 每日请求数，适合免费层 |

Gemini 请按模型和账号设 RPM、TPM、RPD。Azure F0 还要留意字符额度。MiMo Token Plan 以控制台余额和模型的计费规则为准。

## 官方入口

- [Xiaomi MiMo](https://mimo.mi.com/)
- [Gemini API Speech generation](https://ai.google.dev/gemini-api/docs/speech-generation)
- [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [Gemini API rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)
- [Azure Speech Text-to-Speech docs](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/index-text-to-speech)
- [Azure Speech pricing](https://azure.microsoft.com/en-us/pricing/details/speech/)
