---
title: Streaming Audio and Playback
sidebar_label: Streaming Audio
---

Streaming playback starts when the first audio chunks arrive. With adapters that return a complete file, Quick TTS plays after generation finishes. This page covers Neiroha v0.6.2.

## Quick TTS

1. Assign a supported model and voice to a character; see the adapter table below. OpenAI Speech and Realtime models stream in both the native client and the Web build. See the [OpenAI model table](./providers/openai.md#model-compatibility).
2. Leave **Preview playback** on **Prefer streaming**. Enter text and start generating. You can pause, but seeking is limited to audio that has arrived.
3. Stop cancels a request that is still running and discards incomplete audio. Replay completed clips from history. Since v0.6.2, Web history and audio are also kept in the browser and survive a reload.

The novel reader and single-line previews also use streaming with compatible adapters. Since v0.6.2, novel reading, previews and voice chat stream on the Web too. The novel reader plays an existing valid cache directly. Bulk export waits for complete audio.

## Adapter Support

The table lists each adapter's own streaming support; the native client and the Web build use the same rules. The Web build also needs the service to allow cross-origin requests from Neiroha's site, and before sending, the browser checks that the model, endpoint and reference audio can be used on the Web and reports it if not. Windows system voices are unavailable there.

| Adapter | Streaming playback |
|---|---|
| [OpenAI](./providers/openai.md) | Speech PCM and Realtime PCM (Realtime on the Web since v0.6.2) |
| [Azure](./providers/azure.md), [ElevenLabs](./providers/elevenlabs.md), [MiniMax](./providers/minimax.md) | PCM streaming (since v0.5.1) |
| [Gemini](./providers/gemini.md) | `gemini-3.8-flash-tts` and `gemini-3.8-flash-lite-tts` stream (since v0.5.1); other models play after generation |
| [MiMo](./providers/mimo.md) (Chat Completions TTS) | `mimo-v2.5-tts` preset voices stream (since v0.5.1); other models play after generation |
| [OpenAI-compatible HTTP](./providers/local-engines.md), [IndexTTS 2.5](./providers/indextts.md), [GPT-SoVITS](./providers/gpt-sovits.md), [VoxCPM2](./providers/voxcpm.md), [CosyVoice](./providers/cosyvoice.md) | Plays after generation |
| Windows system voice | Plays after generation on Windows |

The table describes the endpoints used by Neiroha. For example, the IndexTTS adapter uses SSE to wait for a completion event and then downloads the audio. A server that can return audio chunks still needs an adapter that consumes those chunks for playback.

When a character has a [processing chain](../guide/releases.md#v060--2026-11-27), streaming runs sentence by sentence: each sentence is synthesized, passed through the chain and output as PCM. Adapters marked "plays after generation" therefore still start playing after the first sentence, though each sentence waits for its own complete audio.

## PCM from the Local HTTP API

Start the [API server](../operations/api-server.md) in the native client (the Web build cannot host a local server). Call `POST /v1/audio/speech` with a voice from the active bank and both `"stream": true` and `"response_format": "pcm"`. The response is `audio/pcm` with `X-Audio-Encoding: pcm_s16le`. Read the sample rate and channel count from `X-Audio-Sample-Rate` and `X-Audio-Channels`. Feed the raw bytes to one decoder or playback session.

Closing the HTTP connection cancels an in-flight request. The API returns `400` if the selected adapter cannot produce incremental PCM. A whole-file call is available in that case. [API fields and authentication](../api.md)
