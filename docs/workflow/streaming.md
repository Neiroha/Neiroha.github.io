---
title: 流式输出与播放
sidebar_label: 流式输出
---

流式播放会在第一批音频到达后开始。适配器仅返回完整文件时，快速试听仍会等生成完成再播放。以下说明适用于 Neiroha v0.6.2。

## 在快速试听使用

1. 给角色选支持流式的模型和音色，见下方的适配器表。OpenAI 官方的 Speech 和 Realtime 模型在原生端和 Web 都可流式，具体模型见 [OpenAI 兼容性表](./providers/openai.md#模型兼容性)。
2. 「试听播放方式」保留 **优先流式**。输入文本后开始生成。播放期间可以暂停，但暂时不能跳到还没生成的位置。
3. 中途点停止会取消仍在运行的请求，并丢弃未完成的音频。已生成完整的片段可从历史重播。v0.6.2 起，Web 版的试听历史和音频也保存在浏览器中，刷新后仍在。

小说朗读和单句预览也会使用支持流式的适配器；v0.6.2 起，Web 版的小说朗读、预览和语音聊天同样流式。小说若已有有效缓存，会直接播放缓存文件。对话、段落和视频的单句试听与批量导出是不同入口，批量导出仍等待完整音频。

## 按适配器查看

下表是适配器自身的流式能力，原生端与 Web 使用相同的判断。Web 另需服务允许 Neiroha 站点的跨域请求；浏览器在发送前还会检查模型、端点和参考音频是否可在 Web 上使用，不满足时直接提示。Windows 系统语音在 Web 上不可用。

| 适配器 | 边生成边播 |
|---|---|
| [OpenAI 官方](./providers/openai.md) | Speech PCM 和 Realtime PCM（Web 的 Realtime 自 v0.6.2 起可用） |
| [Azure](./providers/azure.md)、[ElevenLabs](./providers/elevenlabs.md)、[MiniMax](./providers/minimax.md) | PCM 流式（v0.5.1 起） |
| [Gemini](./providers/gemini.md) | `gemini-3.8-flash-tts`、`gemini-3.8-flash-lite-tts` 流式（v0.5.1 起），其他模型整段 |
| [MiMo](./providers/mimo.md)（Chat Completions TTS） | `mimo-v2.5-tts` 预设音色流式（v0.5.1 起），其他模型整段 |
| [OpenAI 兼容服务](./providers/local-engines.md)、[IndexTTS 2.5](./providers/indextts.md)、[GPT-SoVITS](./providers/gpt-sovits.md)、[VoxCPM2](./providers/voxcpm.md)、[CosyVoice](./providers/cosyvoice.md) | 整段 |
| Windows 系统语音 | Windows 上整段 |

这张表以 Neiroha 实际调用的接口为准。IndexTTS WebUI 的 SSE 在这里用来通知任务完成。其他兼容后端即使能返回音频块，也要等 Neiroha 的对应适配器接入后才能边生成边播。

角色启用了[处理链](../guide/releases.md#v060--2026-11-27)时，流式按句进行：每句合成后经过处理链再输出 PCM。因此即使表中标为整段的适配器，也会逐句开始播放，只是每句仍要等该句完整生成。

## 通过本地 HTTP API 读取 PCM

在原生客户端启动 [API 服务器](../operations/api-server.md)（Web 版无法运行本机服务）。用语音库中的角色调用 `POST /v1/audio/speech`，同时设置 `"stream": true` 和 `"response_format": "pcm"`。服务返回 `audio/pcm`，采样率和声道按 `X-Audio-Sample-Rate`、`X-Audio-Channels` 读取。`X-Audio-Encoding` 为 `pcm_s16le`。响应是连续原始字节，请交给同一个解码或播放会话。

关闭 HTTP 连接会取消未完成的上游请求。若角色的适配器不支持增量 PCM，API 返回 `400`，可以发一次整段请求。[API 字段与鉴权](../api-zh.md)
