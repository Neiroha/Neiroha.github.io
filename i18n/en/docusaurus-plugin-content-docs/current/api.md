---
sidebar_label: English API
---

# Neiroha — Audio API Reference

Neiroha exposes audio APIs in two places:

1. **Neiroha built-in API Server**: exposes the active voice banks in the app as an OpenAI-compatible TTS service.
2. **Provider upstream adapters**: the app calls local or cloud TTS backends through adapter-specific routes.

## 1. Built-In API Server

The built-in server defaults to `127.0.0.1:8976` and can be toggled from **Settings -> API Server**. Bind to `0.0.0.0` only when LAN access is intentional.

### Security and Runtime Controls

| Setting | Default | Notes |
|---|---|---|
| Bind host | `127.0.0.1` | Loopback only by default |
| Port | `8976` | Restart the server after changing |
| API key | empty | When set, requests must send `Authorization: Bearer <key>` or `X-API-Key: <key>` |
| CORS origins | empty | Empty denies browser cross-origin access; `*` allows any origin |
| Rate limit | `60` req/min/IP | `0` disables |
| Max body size | `1048576` bytes | `0` disables declared Content-Length checks |
| API logging | off | Logs metadata only; request bodies and auth headers are not logged |

Every synthesis request goes through the shared `TtsQueueService`, so provider concurrency and rate limits apply to both the desktop UI and external API clients.

### Voice Bank as Model

The built-in API uses **voice banks** as the `model` abstraction:

- Active voice banks appear in `/v1/models`.
- The bank name is used as the `model` value in API requests.
- `/v1/audio/voices` and `/speakers` list voices from active banks only.

### Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/audio/speech` | Synthesize speech from text |
| `GET` | `/v1/audio/voices` | List voices from active voice banks |
| `GET` | `/v1/models` | List active voice banks as OpenAI-style models |
| `GET` | `/speakers` | SillyTavern-style speaker list |
| `GET` | `/health` | Health check |
| `POST` | `/mcp` | MCP Streamable HTTP (v0.4.0 and later) |
| `POST` / `GET` / `DELETE` | `/v1/jobs…` | Asynchronous speech jobs (v0.6.0 and later, see below) |
| `GET` | `/v1/audio/speech/:id` | Audio of a finished job by id (v0.6.0 and later) |

### `POST /v1/audio/speech`

```json
{
  "input": "Text to synthesize",
  "model": "My Bank",
  "voice": "character_name",
  "speed": 1.0,
  "response_format": "wav"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `input` | string | yes | Text to synthesize |
| `voice` | string | yes | Voice character name |
| `model` | string | no | Voice bank name; the voice is looked up in that bank first, then by character name across all banks |
| `speed` | number | no | Playback speed multiplier, default `1.0` |
| `response_format` | string | no | Output format hint passed to the upstream adapter |
| `stream` | boolean | no | In v0.5.0 and later, set to `true` with `response_format: pcm` |
| `apply_chain` | boolean | no | Neiroha extension (v0.6.0 and later): run the character's processing chain; default `true`, send `false` to skip it |
| `seed` | integer | no | Neiroha extension (v0.6.0 and later): sampling seed `0`–`4294967295` for CosyVoice, GPT-SoVITS and Irodori; defaults to the character's seed, if set |

The response is raw audio bytes with a format-specific `Content-Type`.

Streaming responses use `audio/pcm` and include `X-Audio-Encoding`, `X-Audio-Sample-Rate` and `X-Audio-Channels`. Providers without incremental PCM return `400`. A disconnect cancels the in-flight request.

Common errors:

| Status | Meaning |
|---|---|
| `400` | Missing `input` or `voice` |
| `401` | Missing or invalid API key when auth is configured |
| `413` | Request body exceeds the configured limit |
| `429` | Per-IP request budget exceeded |
| `404` | Voice character not found |
| `500` | Provider not found or upstream synthesis failed |

### Async Jobs `/v1/jobs`

Available in v0.6.0 and later. The body is the same as `POST /v1/audio/speech`, but `"stream": true` is rejected with `400`. The voice is resolved when the job is created, so an unknown voice fails with `404` right away; the job then runs through the shared TTS queue under the same provider limits. A job shows `running` as soon as it starts, which includes waiting in that queue. Jobs and their audio are kept under `api_jobs/` in the data directory and survive a restart; jobs left unfinished by a restart come back as `failed`. Each new job prunes finished jobs beyond the newest 200.

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/jobs` | Create a job; returns `202` with the job object, and `Location` points at it |
| `GET` | `/v1/jobs?limit=` | List jobs, newest first |
| `GET` | `/v1/jobs/:id` | Job status |
| `DELETE` | `/v1/jobs/:id` | Cancel a queued or running job; delete a finished one |
| `POST` | `/v1/jobs/:id/retry` | Run a finished job again as a new attempt; `409` while it is queued or running |
| `GET` | `/v1/jobs/:id/events` | SSE (`event: status`) with the job object on every change; closes when the job finishes |
| `GET` | `/v1/jobs/:id/audio`, `/v1/audio/speech/:id` | Audio of a succeeded job; `409` for any other status, `410` if the audio file is gone |

`status` is one of `queued`, `running`, `succeeded`, `failed` (with `error`) or `cancelled`. A succeeded job carries `result: {content_type, bytes, url}`.

## 2. Upstream Provider Adapters

Provider base URL rules depend on the adapter. OpenAI-compatible services usually point to `/v1`; Neiroha native local backends usually use the service root.

### OpenAI TTS API Compatible

For any service exposing the standard OpenAI TTS API.

| Operation | Method | Relative Path |
|---|---|---|
| Synthesize | `POST` | `/audio/speech` |
| Health check / models | `GET` | `/models` |
| Voices | `GET` | `/audio/voices`, then `/speakers` as fallback |

Example payload:

```json
{
  "model": "tts-1",
  "input": "text",
  "voice": "alloy",
  "speed": 1.0,
  "response_format": "wav"
}
```

### Chat Completions TTS

For TTS providers that return audio through Chat Completions, such as MiMo-style audio models.

| Operation | Method | Relative Path |
|---|---|---|
| Synthesize | `POST` | `/chat/completions` |
| Health check / models | `GET` | `/models` |
| Voices | `GET` | `/speakers` |

Neiroha reads base64 audio from `choices[0].message.audio.data`. MiMo-style providers use the `api-key` header by default.

### CosyVoice Native

For the Neiroha CosyVoice3 local backend. The default service root is `http://127.0.0.1:9880`; if the launcher falls back to a random port, use the address printed in the backend log.

Stable OpenAI routes:

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/v1/models` | List voice sets |
| `GET` | `/v1/audio/voices` | List voice profiles |
| `POST` | `/v1/audio/speech` | Synthesize with a registered voice |

Standard native routes:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/cosyvoice/voices` | List registered voices |
| `GET` | `/api/cosyvoice/meta` | Backend metadata |
| `GET` | `/api/cosyvoice/capabilities` | Modes, fields, and upload support |
| `GET` | `/api/cosyvoice/logs` | Runtime logs |
| `POST` | `/api/cosyvoice/tts` | JSON synthesis |
| `POST` | `/api/cosyvoice/tts/upload` | Upload reference audio and synthesize |

Legacy `/cosyvoice/*` and `/cosyvoice3/*` routes remain for compatibility. New integrations should prefer `/api/cosyvoice/*`.

JSON synthesis example:

```json
{
  "text": "Text to synthesize",
  "model": "default",
  "voice": "prompt-clone",
  "mode": "zero_shot",
  "speed": 1.0,
  "response_format": "wav",
  "prompt_audio_path": "/path/to/voices/demo.wav",
  "prompt_text": "reference text",
  "instruct_text": "Read in a gentle and calm tone"
}
```

| Mode | Description | Required Fields |
|---|---|---|
| `zero_shot` / `prompt_clone` | Prompt clone | reference audio + `prompt_text` |
| `cross_lingual` | Cross-lingual clone | reference audio |
| `instruct` | Instruction control | reference audio + `instruct_text` |

### GPT-SoVITS

For the Neiroha GPT-SoVITS local backend. The default service root is `http://127.0.0.1:9880`; if it conflicts with another backend, use the actual port printed in the log.

Stable OpenAI routes:

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/v1/models` | List voice sets |
| `GET` | `/v1/audio/voices` | List voice profiles |
| `POST` | `/v1/audio/speech` | Synthesize with a registered voice |

Standard native routes:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/gpt-sovits/models` | List model presets / low-level weights |
| `GET` | `/api/gpt-sovits/voices` | List voice profiles |
| `GET` | `/api/gpt-sovits/capabilities` | Clone and audio normalization support |
| `GET` | `/api/gpt-sovits/logs` | Runtime logs |
| `POST` | `/api/gpt-sovits/tts` | Native JSON synthesis |
| `POST` | `/api/gpt-sovits/clone` | JSON clone request |
| `POST` | `/api/gpt-sovits/clone/upload` | Upload reference audio and clone |
| `POST` | `/api/gpt-sovits/load` | Load a preset |
| `POST` | `/api/gpt-sovits/unload` | Unload the current model |
| `POST` | `/api/gpt-sovits/reload` | Reload the current model |

Legacy `/gpt-sovits/*` and `/tts` routes remain for compatibility. New integrations should prefer `/api/gpt-sovits/*`.

Clone example:

```json
{
  "input": "Text to synthesize",
  "speaker": "clone",
  "text_lang": "zh",
  "ref_audio_path": "/path/to/ref.wav",
  "prompt_text": "reference text",
  "prompt_lang": "zh",
  "speed": 1.0,
  "response_format": "wav"
}
```

### VoxCPM2 Native

For the Neiroha VoxCPM2 local backend. The default service root is `http://127.0.0.1:8000`.

Stable OpenAI routes:

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/v1/models` | List voice sets |
| `GET` | `/v1/audio/voices` | List voice profiles |
| `GET` | `/v1/audio/speakers` | Speaker-list compatibility |
| `POST` | `/v1/audio/speech` | OpenAI-compatible synthesis |

Standard native routes:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/voxcpm/models` | List model presets / low-level models |
| `GET` | `/api/voxcpm/capabilities` | Modes, aliases, fields, and upload support |
| `GET` | `/api/voxcpm/meta` | Backend metadata |
| `GET` | `/api/voxcpm/logs` | Runtime logs |
| `POST` | `/api/voxcpm/load` | Load a preset |
| `POST` | `/api/voxcpm/unload` | Unload the current model |
| `POST` | `/api/voxcpm/reload` | Reload the current model |
| `POST` | `/api/voxcpm/tts` | Native JSON synthesis |
| `POST` | `/api/voxcpm/tts/upload` | Upload reference / prompt audio and synthesize |
| `GET` | `/api/voxcpm/voices` | List registered voices |
| `POST` | `/api/voxcpm/voices` | Create or update a voice |
| `GET` | `/api/voxcpm/voices/{voice_id}` | Fetch one voice |
| `DELETE` | `/api/voxcpm/voices/{voice_id}` | Delete one voice |

Legacy `/voxcpm/*` routes remain for compatibility. New integrations should prefer `/api/voxcpm/*`.

OpenAI extension fields:

| Field | Description |
|---|---|
| `reference_audio` / `ref_audio` | Reference audio: local path, `file://`, `http(s)://`, or `data:audio/...;base64,...` |
| `prompt_audio` | Prompt audio for ultimate clone |
| `prompt_text` / `ref_text` | Transcript for prompt audio |
| `mode` | `design`, `clone`, `ultimate_clone`, or compatible aliases |
| `instruction` | Natural-language voice description |
| `auto_asr` | Use optional ASR to transcribe prompt text |
| `cfg_value`, `inference_timesteps`, `normalize`, `denoise` | VoxCPM2 inference controls |

### Azure Speech Service

| Operation | Method | Path |
|---|---|---|
| Synthesize | `POST` | `/cognitiveservices/v1` |
| Health check / voices | `GET` | `/cognitiveservices/voices/list` |

Base URL can be a region like `eastus` or an endpoint such as `https://eastus.tts.speech.microsoft.com`. Neiroha sends the API key as `Ocp-Apim-Subscription-Key`.

### Google Gemini TTS

Gemini TTS uses a Google AI Studio API key. Set the provider URL to `https://generativelanguage.googleapis.com`, then choose a Gemini TTS model and voice.

### Windows System TTS

Windows desktop uses system SAPI voices and needs no base URL or API key. Android and Linux system TTS providers remain hidden until native platform adapters exist.

### Additional Adapters

- **OpenAI TTS (Official)** uses the Speech API or Realtime WebSocket according to the selected model. See [OpenAI TTS](./workflow/providers/openai.md).
- **IndexTTS 2.5** starts a Gradio `/gen_single` job and downloads the full audio. See [IndexTTS 2.5 WebUI](./workflow/providers/indextts.md).
- **ElevenLabs** calls `/v1/text-to-speech/{voice_id}` with `xi-api-key`. See [ElevenLabs](./workflow/providers/elevenlabs.md).
- **MiniMax Speech** calls `/v1/t2a_v2` with Bearer authentication and normally receives hex-encoded audio. See [MiniMax Speech](./workflow/providers/minimax.md).

## 3. Response Headers and Troubleshooting

Neiroha local backends usually include these audio response headers. Exact fields vary by backend:

| Header | Meaning |
|---|---|
| `X-Neiroha-Backend` | Backend name |
| `X-Neiroha-Model-Preset` | Low-level model preset |
| `X-Neiroha-Voice` | Actual voice used |
| `X-Neiroha-Sample-Rate` | Output sample rate |
| `X-Neiroha-Inference-Ms` | Inference time |
| `X-Neiroha-Audio-Seconds` | Output duration |
| `X-Neiroha-Output-Path` | Server-side output file path |
| `X-Neiroha-RTF` | Measured local RTF |

Troubleshooting order:

1. Open `/health` in a browser or with `curl`.
2. Check `/v1/models` and `/v1/audio/voices`.
3. In AI Services → Providers, click **Refresh from connection** on the provider's Speech synthesis tab and confirm models and voices are cached.
4. Test one sentence in Quick TTS before running Dialogue, Phase, or Video batches.
