---
title: OpenAI TTS
sidebar_label: OpenAI
---

Under AI Services, choose **OpenAI TTS (Official)** and use `https://api.openai.com/v1`. Enter your OpenAI API key, fetch models and voices, then pick a model and preset voice in Voice Bank. For a third-party gateway, choose the adapter for its protocol.

## Model Compatibility

This table describes Neiroha v0.6.2. Web requests also depend on the provider's HTTPS and CORS settings. Streaming means playback can start before the full clip finishes generating.

| Model ID | API | Native | Web | Streaming playback |
|---|---|---|---|---|
| `gpt-realtime-2.1-mini` (default) | Realtime WebSocket | Supported | Supported since v0.6.2 | Native and Web |
| `gpt-realtime-2.1` | Realtime WebSocket | Supported | Supported since v0.6.2 | Native and Web |
| `gpt-4o-mini-tts` | Speech API | Supported | Requires CORS | Native and Web |
| `gpt-4o-mini-tts-2025-12-15` | Speech API | Supported | Requires CORS | Native and Web |
| `tts-1` | Speech API | Supported | Requires CORS | Native and Web |
| `tts-1-hd` | Speech API | Supported | Requires CORS | Native and Web |

Both Realtime models and the `gpt-4o-mini-tts` family accept voice instructions. `tts-1` and `tts-1-hd` use preset voices. This adapter accepts preset voices and voice IDs already on the account. Characters can use those voices without a reference recording. [v0.6.2 adapter](https://github.com/Neiroha/Neiroha/blob/v0.6.2/lib/data/ai/providers/openai/tts/openai_tts_adapter.dart)

## Realtime on the Web

Since v0.6.2, browsers connect to OpenAI Realtime over WebSocket. Each capability uses its own models:

| Capability | Models in the v0.6.2 catalog |
|---|---|
| Read aloud (TTS) | `gpt-realtime-2.1-mini` (default), `gpt-realtime-2.1` |
| Live conversation | `gpt-realtime-2.1` (default), `gpt-realtime-2.1-mini`, `gpt-realtime-2` |
| Transcription | `gpt-transcribe` (files, default); `gpt-live-transcribe` or `gpt-realtime-whisper` for streaming |
| Speech translation | `gpt-realtime-translate` |

Browser WebSockets cannot set headers, so Neiroha follows OpenAI's documented approach and sends the key in the `openai-insecure-api-key.<key>` subprotocol.

Use the **OpenAI TTS (Official)** adapter. If the OpenAI-compatible adapter points at OpenAI's official endpoint, the Web build only accepts Speech models.

OpenAI is scheduled to shut down the Speech API models in the table on January 6, 2027. Since v0.6.0, characters on `gpt-4o-mini-tts`, `tts-1` or `tts-1-hd` are flagged. The dated `gpt-4o-mini-tts-2025-12-15` snapshot is not in the v0.6.2 retirement catalog, so it shows no notice. On desktop and Android, a flagged character can move to `gpt-realtime-2.1-mini` in one step. The Web build still shows the notice but v0.6.2 offers no one-step move there, so pick a Realtime model in the character by hand. [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)

In the Web build, your browser sends requests directly to the provider you configure. The key is saved in this browser, and scripts running on the page can read it. Enter keys only on deployments you trust. [Web demo](../../guide/web-demo.mdx) · [Streaming audio](../streaming.md)
