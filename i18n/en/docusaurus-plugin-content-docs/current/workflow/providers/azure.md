---
title: Azure Speech
sidebar_label: Azure
---

Azure Speech uses Neiroha's **Azure Speech Service** adapter and calls the Microsoft Speech Text-to-Speech REST API. It is useful for stable voice lists, SSML prosody, and the Azure F0 free tier.

## Free Tier and Official Links

Azure Speech pricing lists a monthly free character quota for Free F0 Neural Text to Speech. The page currently lists Neural TTS as `0.5 million characters free per month`. Pricing and regional availability can change; use Azure pricing and your subscription console as the source of truth.

Official pages:

- [Azure Text-to-Speech docs](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/index-text-to-speech)
- [Azure Speech pricing](https://azure.microsoft.com/en-us/pricing/details/speech/)

## Create an Azure Speech Resource

1. Open Azure Portal.
2. Create **Speech service**, or create a Speech resource under Foundry / Azure AI services.
3. Choose a region, such as `eastus`, `westus2`, or `southeastasia`.
4. Copy a key from **Keys and Endpoint**.
5. Keep the region name. The region and key must belong to the same resource.

## Provider Fields

| Field | Recommended Value |
|---|---|
| Adapter Type | `Azure Speech Service` |
| Name | `Azure Speech East US` |
| Base URL | `eastus`, or `https://eastus.tts.speech.microsoft.com` |
| API Key | Azure Speech subscription key |
| Default Model | Empty |

Neiroha accepts three Base URL forms:

```text
eastus
https://eastus.tts.speech.microsoft.com
https://eastus.api.cognitive.microsoft.com
```

They are normalized internally to `https://{region}.tts.speech.microsoft.com`.

## Voice Compatibility

| Model or voice | Native | Web | Streaming playback |
|---|---|---|---|
| Preset voices in the Speech resource's region | Regional voice ID | Requires a CORS-enabled endpoint | PCM streaming (since v0.5.1) |

Neiroha stores the voice ID, fetches voices for the Azure region, and sets speed through SSML.

## Fetch Voices

1. Save the provider.
2. Click **Fetch All**.
3. Azure returns voices from `/cognitiveservices/voices/list`.
4. When creating a character, select a ShortName such as `en-US-AriaNeural` or `zh-CN-XiaoxiaoNeural`.
5. Run Quick Test with one short sentence.

## Speed and Format

The Azure adapter uses SSML:

| Neiroha Field | Azure Behavior |
|---|---|
| voice | Written into `<voice name="...">` |
| speed | Written into `<prosody rate="...">` |
| response_format | Mapped to Azure `X-Microsoft-OutputFormat` |

Default output is WAV. MP3, OGG/Opus, or PCM can also be requested.

## Spoken Language for Multilingual and Dragon Voices

Since v0.6.2 ([#19](https://github.com/Neiroha/Neiroha/issues/19)), Neiroha picks the SSML language by voice type:

| Voice | Spoken language |
|---|---|
| Monolingual voices such as `zh-CN-XiaoxiaoNeural` | Always the voice's own locale. Azure returns an empty stream for another `xml:lang` |
| Multilingual voices (`Multilingual` in the name) and Dragon voices (`:Dragon` in the name) | Chosen from the script of each line: kana gives `ja-JP`, Hangul gives `ko-KR`, Han characters give `zh-CN` |

Nothing needs to be set: the language comes from the text. When a character carries a language hint, these rules apply:

- A full locale such as `zh-TW` or `fr-CA` always wins.
- For text written only in Han characters, `ja` reads it as Japanese and `yue` as Cantonese (`zh-HK`).
- For text without CJK characters, short codes such as `en`, `fr`, `de`, `es`, `it`, `pt` and `ru` choose the language; without a hint the voice decides.

In v0.6.2 the Azure character form has no language field. The hint is the character's stored prompt language (`prompt_lang`), which can be set, for example, with the MCP `prompt_lang` argument.
- When the spoken language differs from the voice locale, `<speak>` uses it and the text is wrapped in `<lang>`, so an `en-US-*Multilingual*` voice no longer reads Chinese with an English accent.

## Common Failures

| Symptom | Cause | Fix |
|---|---|---|
| `401` / `403` | Key and region mismatch, or wrong key | Copy key and region from the same Azure resource. |
| Fetch All returns empty | Base URL is not a Speech TTS endpoint | Use the region name, such as `eastus`. |
| Chinese voice unavailable | Selected voice does not support target language | Use a `zh-CN-*Neural` voice or the official voice list. |
| Free quota exhausted | F0 character quota is spent | Wait for monthly reset or upgrade the pricing tier. |
