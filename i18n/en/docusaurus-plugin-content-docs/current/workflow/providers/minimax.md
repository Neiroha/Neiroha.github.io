---
title: MiniMax Speech
sidebar_label: MiniMax Speech
---

In AI Services, choose **MiniMax Speech**. Use `https://api.minimax.io` for the international platform or `https://api.minimaxi.com` for the mainland China platform. Enter the API key for that platform, save, fetch voices, then assign a model and `voice_id` to your character. Neiroha supplies the model list and reads voices from `/v1/get_voice`.

A key only works on the platform that issued it. Since v0.6.2, when a key is used against the other platform's host (MiniMax error 2049), the error names the host the key needs.

## Model Compatibility

| Model ID | Native | Web | Streaming playback |
|---|---|---|---|
| `speech-2.8-hd` (default) | Supported | Supported, requires CORS | PCM streaming |
| `speech-2.8-turbo` | Supported | Supported, requires CORS | PCM streaming |
| `speech-2.6-hd` | Supported | Supported, requires CORS | PCM streaming |
| `speech-2.6-turbo` | Supported | Supported, requires CORS | PCM streaming |
| `speech-02-hd` | Supported | Supported, requires CORS | PCM streaming |
| `speech-02-turbo` | Supported | Supported, requires CORS | PCM streaming |

Voice instructions can contain `happy`, `sad`, `angry`, `fearful`, `disgusted`, `surprised`, `calm`, `fluent` or `whisper`. Neiroha sends those values as `emotion` when set. Availability depends on the model. Since v0.5.1, Quick TTS and the local Speech API use the streaming mode of `/v1/t2a_v2` and play PCM as it arrives. You can upload a reference recording to register a voice, and since v0.6.2 the Web build can too. [MiniMax API](https://platform.minimax.io/docs/api-reference/speech-t2a-http) · [v0.6.2 adapter](https://github.com/Neiroha/Neiroha/blob/v0.6.2/lib/data/ai/providers/minimax/tts/minimax_tts_adapter.dart)

## Text Models

Since v0.6.0, the same provider can also offer language models in AI Services. Since v0.6.2, `MiniMax-M4` is the recommended default; the previous default, `MiniMax-M3`, is still available. Inline `<think>` blocks from reasoning models are dropped from replies, so they no longer break structured output or show up in tool-chat replies.
