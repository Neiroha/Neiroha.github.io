---
title: MiMo TTS
sidebar_label: MiMo
---

MiMo uses Neiroha's **OpenAI Chat Completions TTS** adapter. This is not `/v1/audio/speech`; it calls `/v1/chat/completions` and reads base64 audio from `message.audio.data`.

## Prepare an API Key

1. Open [Xiaomi MiMo](https://mimo.mi.com/) or the MiMo platform console.
2. Sign in.
3. Check Token Plan, credits, model availability, and API keys.
4. Create a key dedicated to Neiroha so usage can be tracked separately.

MiMo plans, free credits, and campaigns can change. Treat free quota as temporary and rely on the console for actual availability.

## Provider Fields

| Field | Recommended Value |
|---|---|
| Adapter Type | `OpenAI Chat Completions TTS` |
| Name | `Xiaomi MiMo` or `MiMo Trial` |
| Base URL | `https://api.xiaomimimo.com/v1` |
| API Key | Key created in the MiMo console |
| Default Model | `mimo-v2.5-tts`, or an available VoiceDesign / VoiceClone model |

After saving:

1. Click **Refresh from connection** on the Speech synthesis tab.
2. Select the TTS model when the model list is available.
3. If the list is empty but the model name is known, fill it manually.
4. Enable the provider.
5. Click **Check capabilities** on the Overview tab.

## Model Compatibility

| Model | Native | Web | Streaming playback |
|---|---|---|---|
| `mimo-v2.5-tts` | Preset voice | Requires CORS | Streaming (since v0.5.1) |
| VoiceDesign | Voice description | Requires CORS | Plays after generation |
| VoiceClone | MP3 or WAV reference file | Available since v0.6.2, requires CORS | Plays after generation |

`mimo-v2.5-tts` preset voices play as audio arrives; other models return the complete audio in the Chat Completions response. On the official MiMo endpoint, `mimo-v2-tts` has retired. When the provider default model is empty, `default` or `mimo-v2-tts`, v0.6.2 uses `mimo-v2.5-tts` instead; a character that names `mimo-v2-tts` explicitly gets an error, so choose `mimo-v2.5-tts`. Use the model IDs and capabilities available on your account.

## Character Modes

| Model Type | Character Mode | Required Input |
|---|---|---|
| Normal TTS | Preset voice | Select or fill a preset voice. |
| VoiceDesign | Voice design | Write style in voice instruction. |
| VoiceClone | Voice clone | Upload mp3 / wav reference audio. |

Neiroha guesses MiMo voice candidates by model name. The retired `mimo-v2-tts` provided `mimo_default`, `default_zh`, and `default_en` (kept here for older setups). v2.5 normal TTS models provide `mimo_default`, several Chinese-named presets shown in the MiMo console, plus `Mia`, `Chloe`, `Milo`, and `Dean`. If console docs change, use actual model responses and official docs.

## VoiceDesign Prompting

VoiceDesign models do not have fixed preset voices. Switch the character to voice design mode and fill the instruction:

```text
Young female voice, Mandarin Chinese, slightly slow speed, clean tone, suitable for narration.
```

Neiroha sends the instruction in the user message and the text body in the assistant message.

## VoiceClone Notes

- Reference audio supports mp3 or wav.
- Use short, clean clips without background music or reverb.
- Neiroha encodes reference audio as `data:audio/...;base64,...`.
- The adapter rejects oversized reference files.

## Rate Limits and Cost

MiMo is useful for testing Chinese voices, but batch projects should set provider limits:

| Field | Recommendation |
|---|---|
| Max concurrency | Start with `1`. |
| RPD | Set according to trial quota or daily budget. |
| TPM / TPD | Set according to Token Plan or model billing rules. |

Dialogue TTS, Phase TTS, Novel Reader, and Video Dubbing all consume the same key. Confirm style with short samples before batch generation.
