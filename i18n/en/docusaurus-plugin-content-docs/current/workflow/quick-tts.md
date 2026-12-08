---
title: Quick TTS
sidebar_label: Quick TTS
---

Quick TTS is for one-character checks and short audio generation. It appears in the **Voice Bank** character inspector and should be the first validation step after configuring a provider and character.

<img className="screenshot" src="/img/screenshot_quick_tts.png" alt="Quick TTS page" />

## When to Use It

| Scenario | Purpose |
|---|---|
| New provider | Verify URL, API key, model, and voice with one sentence. |
| New character | Confirm the provider binding and task mode. |
| Voice design tuning | Compare voice instruction changes quickly. |
| Free quota testing | Avoid spending many requests through Dialogue or Phase batches. |

## Basic Steps

1. Select a voice bank.
2. Select a character that is bound to a configured provider.
3. Check the provider, model, voice, and task mode in the right panel.
4. Type short text in the Quick Test input.
5. Click the purple generate button.
6. The synthesis job enters the shared TTS queue.
7. Compatible models can play while generating. Other models play the completed clip. The native client saves complete clips to disk; the Web build saves them to its browser file system.

## First Test Sentence

With **Preview playback** set to **Prefer streaming**, compatible models start playback before generation finishes. Stop cancels in-flight requests and incomplete clips stay out of history. Since v0.6.2, the [Web build](../guide/web-demo.mdx) also keeps quick test history and audio in its browser file system, so they survive a reload. See [streaming audio](./streaming.md) for which models stream.

Start with a short sentence instead of a long paragraph:

```text
Hello, this is a short Neiroha voice test.
```

For multilingual or Chinese voices, use a short sentence in the target language. For Gemini or MiMo voice design, keep the synthesis text short and put style requirements in the character's voice instruction.

## Output Archive

Quick TTS results are stored in the Quick TTS archive for reuse, cleanup, and storage scans. On Windows the default voice asset root is:

```text
%APPDATA%\com.neiroha.neiroha\voice_asset\quick_tts\
```

On desktop, the voice asset root can be changed from **Settings -> Storage**. On the Web, quick test audio lives in the browser file system; remove it with **Clear Quick Test audio** under **Settings -> Storage**.

## Troubleshooting Order

| Symptom | Check First |
|---|---|
| Fails immediately after click | The character must bind to an enabled provider. |
| 401 / 403 | Cloud API key, Azure region, or MiMo key is wrong. |
| 404 | Base URL may include or omit `/v1` incorrectly. |
| 429 | Provider limit is too high, or the free quota has been reached. |
| Stays queued | Provider max concurrency is `0`, or a previous job is blocking the queue. |
| Audio is generated but silent | Check system volume, audio format support, and player permission. |

After Quick TTS passes, continue to [Dialogue TTS](/workflow/dialog-tts) or [Phase TTS](/workflow/phase-tts).
