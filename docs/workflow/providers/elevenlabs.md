---
title: ElevenLabs
sidebar_label: ElevenLabs
---

在「AI 服务」选 **ElevenLabs**，基础地址填 `https://api.elevenlabs.io`，填账号的 API Key。Neiroha 使用 `xi-api-key` 请求头，拉取 `/v1/models` 和 `/v2/voices`。保存并拉取全部后，给角色选模型和 `名称 [voice_id]` 格式的音色。

## 模型兼容性

这些是 v0.6.2 的内置候选。成功拉取后可用模型以账号返回为准。

| 模型 ID | 原生端 | Web | 流式播放 | 声音指令 |
|---|---|---|---|---|
| `eleven_v4`（默认） | 支持 | 支持，需允许跨域 | PCM 流式 | 音频标签 |
| `eleven_v4_turbo` | 支持 | 支持，需允许跨域 | PCM 流式 | 音频标签 |
| `eleven_v3` | 支持 | 支持，需允许跨域 | PCM 流式 | 音频标签 |
| `eleven_multilingual_v2` | 支持 | 支持，需允许跨域 | PCM 流式 | — |
| `eleven_flash_v2_5` | 支持 | 支持，需允许跨域 | PCM 流式 | — |
| `eleven_flash_v2` | 支持 | 支持，需允许跨域 | PCM 流式 | — |

v3/v4 可以在角色的声音指令填 `[whispers]` 一类标签。v0.5.1 起，快速试听和本机 Speech API 调用 `/v1/text-to-speech/{voice_id}/stream` 边收边播 PCM。账号已有的克隆音色可以直接按 ID 使用，也可以上传参考录音，通过 `/v1/voices/add` 在 ElevenLabs 账号创建新音色；v0.6.2 起 Web 版也可以上传。[ElevenLabs API](https://elevenlabs.io/docs/api-reference/text-to-speech/convert) · [v0.6.2 适配器](https://github.com/Neiroha/Neiroha/blob/v0.6.2/lib/data/ai/providers/elevenlabs/tts/elevenlabs_adapter.dart)
