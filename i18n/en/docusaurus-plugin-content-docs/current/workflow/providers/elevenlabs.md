---
title: ElevenLabs
sidebar_label: ElevenLabs
---

In AI Services, choose **ElevenLabs**, use `https://api.elevenlabs.io`, and enter your account's API key. Neiroha sends `xi-api-key` and fetches `/v1/models` and `/v2/voices`. Save and fetch the lists, then choose a model and a `Name [voice_id]` for your character.

## Model Compatibility

These are the built-in options in v0.6.2. When model discovery succeeds, the returned list reflects your account's access.

| Model ID | Native | Web | Streaming playback | Voice instructions |
|---|---|---|---|---|
| `eleven_v4` (default) | Supported | Supported, requires CORS | PCM streaming | Audio tags |
| `eleven_v4_turbo` | Supported | Supported, requires CORS | PCM streaming | Audio tags |
| `eleven_v3` | Supported | Supported, requires CORS | PCM streaming | Audio tags |
| `eleven_multilingual_v2` | Supported | Supported, requires CORS | PCM streaming | — |
| `eleven_flash_v2_5` | Supported | Supported, requires CORS | PCM streaming | — |
| `eleven_flash_v2` | Supported | Supported, requires CORS | PCM streaming | — |

You can put tags such as `[whispers]` in the character's voice instructions for v3/v4 models. Since v0.5.1, Quick TTS and the local Speech API call `/v1/text-to-speech/{voice_id}/stream` and play PCM as it arrives. Select an existing cloned voice by its ID, or upload a reference recording to create a new voice on your ElevenLabs account through `/v1/voices/add`; since v0.6.2 the Web build can upload too. [ElevenLabs API](https://elevenlabs.io/docs/api-reference/text-to-speech/convert) · [v0.6.2 adapter](https://github.com/Neiroha/Neiroha/blob/v0.6.2/lib/data/ai/providers/elevenlabs/tts/elevenlabs_adapter.dart)
