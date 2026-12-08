---
title: Release History
sidebar_label: Release History
---

[Latest stable download](https://github.com/Neiroha/Neiroha/releases/latest) · [Installation guide](./install-release.md)

## v0.6.2 · 2026-12-08

- **Neiroha Web becomes the full app.** Novel Reader, Dialog TTS, Character Chat, Phase TTS, Video Dub, Transcribe & Translate, Song Studio and Voice Assets open in the browser. Generated audio, imported text, reference audio and avatars are stored in a browser file system (IndexedDB) and survive reloads. See the [Web demo](./web-demo.mdx).
- **OpenAI Realtime and Gemini Live on the Web.** Browsers connect over WebSocket. Characters can speak with `gpt-realtime-2.1-mini` or `gpt-realtime-2.1`, so Web roles no longer depend on the Speech models that retire on 2027-01-06. Live conversations connect from the browser too; transcription and speech translation use their own models (see [OpenAI](../workflow/providers/openai.md)).
- **No FFmpeg needed on the Web.** Merged export (with gaps and fades), loudness matching (ITU-R BS.1770-4), waveform trimming, Video Dub audio export, transcription and processing chains run with the browser's codecs and pure Dart. Exports download as files, and folder exports as ZIP archives.
- **Local engines and recording on the Web.** Engines that take reference audio as an upload (CosyVoice, IndexTTS, VoxCPM2, MiniMax, ElevenLabs and others) work from the browser, and the microphone can record voice assets. Settings → Storage shows usage. "Download files as ZIP" packs only the files in the browser; projects, settings and provider configuration stay in the browser database. "Clear Quick Test audio" clears only the Quick Test history and its audio. A banner warns when the browser refuses to store files.
- The Web build has no video export, system voices or local API/MCP server. Video export needs a desktop build with FFmpeg, system voices are Windows SAPI only, and the local API/MCP server runs on desktop and Android.
- **Models.** MiniMax-M4 is the recommended MiniMax text model. A key used against the other region's host now gets an error naming the host it needs. Gemini 4 Live and Gemini 4 Live Translate are listed as preview models; Gemini 3.8 Live stays the default until accounts can connect to them.
- **Fixes.** Azure multilingual and Dragon voices speak each line in the language of its text, so Chinese lines no longer have an English accent. A full locale such as `zh-TW` in the character's language hint always wins ([#19](https://github.com/Neiroha/Neiroha/issues/19)). Chat replies drop inline `<think>` blocks from reasoning models such as MiniMax-M3. Trimming a voice asset with no stored duration measures the clip first.
- No database schema changes.

[Release and checksums](https://github.com/Neiroha/Neiroha/releases/tag/v0.6.2) · [Commits](https://github.com/Neiroha/Neiroha/compare/v0.6.1...v0.6.2)

## v0.6.1 · 2026-12-01

- Importing text files or a folder in the novel reader appends new chapters. Existing chapters, reading position and generated audio are preserved ([#17](https://github.com/Neiroha/Neiroha/issues/17)).
- Export Chapter, Export Book and Export Each Chapter use the default audio format under Settings → Media Tools → Export Defaults. The file extension matches the encoding for MP3, WAV and FLAC. This applies to desktop builds that can run FFmpeg; the Web build always exports WAV ([#16](https://github.com/Neiroha/Neiroha/issues/16)).
- No database schema changes.

[Release and checksums](https://github.com/Neiroha/Neiroha/releases/tag/v0.6.1) · [Commits](https://github.com/Neiroha/Neiroha/compare/v0.6.0...v0.6.1)

## v0.6.0 · 2026-11-27

- **AI services by capability.** Providers expose separate capabilities: speech, language models, transcription, translation, realtime, voice conversion and music. The AI Services page lists providers, each capability's default model and the model order. Each provider's editor has a tab per capability, can add models from the public catalog or your account, and runs a capability check.
- **New providers and models.** Native Gemini language, transcription and Live models, Gemini Lyria songs, MiMo speech recognition, a local Neiroha RVC voice conversion server, and voice discovery and reference cloning for Irodori. Self-hosted servers can declare voices and formats with `.well-known/neiroha-capabilities` v2.
- **Character processing chains.** Add LLM translation or rewriting, voice conversion, silence trimming and an ASR back-check around a character's voice. With streaming, each sentence goes through the chain. The local API and MCP run the chain too.
- **Character Chat.** A new page keeps chat sessions with a character. Companion sessions chain transcription, a language model and the character's voice, and the model can call tools. Live sessions use OpenAI Realtime or Gemini Live.
- **Song Studio and subtitles.** Generate songs with lyrics or instrumentals and synced LRC lyrics. Transcribe and translate media into SRT, VTT or LRC.
- **Asynchronous speech jobs.** The local API adds `/v1/jobs` to create, list, cancel and retry jobs, follow progress over SSE and download the audio. See the [API server](../operations/api-server.md).
- **Interface.** Light, dark and auto themes. About checks GitHub for a newer release. Reorder and hide sidebar pages. The voice bank uses three columns with the quick test in the middle.
- **Fixes and improvements.** The novel reader exports one chapter, the whole book, or one file per chapter into a folder, and can generate only the open chapter ([#14](https://github.com/Neiroha/Neiroha/issues/14)). A character can keep a fixed random seed for CosyVoice, GPT-SoVITS and Irodori ([#13](https://github.com/Neiroha/Neiroha/issues/13)). Characters on OpenAI Speech models, which retire on 2027-01-06, are flagged and, on desktop and Android, can move to `gpt-realtime-2.1-mini` in one step.
- **Upgrading.** The database moves to schema v37. Desktop and Android builds back up the database file before migrating, and existing data is kept.

[Release and checksums](https://github.com/Neiroha/Neiroha/releases/tag/v0.6.0) · [Commits](https://github.com/Neiroha/Neiroha/compare/v0.5.1...v0.6.0)

## v0.5.1 · 2026-11-22

- When a GPT-SoVITS backend returns a JSON error, Quick TTS shows its message with the HTTP status, for example `HTTP 500: English tokenizer is unavailable` ([#10](https://github.com/Neiroha/Neiroha/issues/10)).
- The player bar can loop the current clip and download the generated audio. The loop setting is remembered. On desktop, Quick TTS history entries can also be downloaded directly ([#5](https://github.com/Neiroha/Neiroha/issues/5)).
- Before generating, the Web workspace checks that the role's model and protocol work in a browser and reports voice, reference audio and provider problems separately. The streaming choice moved to the role's voice settings ([#9](https://github.com/Neiroha/Neiroha/issues/9)).
- Quick TTS and the local Speech API stream PCM from Gemini 3.8 TTS, ElevenLabs, MiniMax, MiMo V2.5 preset voices and Azure Speech. Azure endpoints accept a region shorthand such as `eastus`.

[Release and checksums](https://github.com/Neiroha/Neiroha/releases/tag/v0.5.1) · [Commits](https://github.com/Neiroha/Neiroha/compare/v0.5.0...v0.5.1)

## v0.5.0 · 2026-11-18

[Release downloads](https://github.com/Neiroha/Neiroha/releases/tag/v0.5.0) · [Release pull request](https://github.com/Neiroha/Neiroha/pull/8)

- **Web workspace** with providers, voice banks and Quick TTS. Browser SQLite saves settings and voice definitions, while generated audio lives in tab memory. OpenAI Speech supports streaming playback and cancellation. See the [Web demo](./web-demo.mdx).
- **Streaming synthesis** in Quick TTS, the novel reader and other previews. The built-in HTTP API streams PCM and cancels synthesis when the client disconnects. See [streaming audio](../workflow/streaming.md).
- **Novel role assignment** with planning, segment labeling, review, manual corrections and locks. Set voices per chapter or per line, and configure role models and prompts by workflow. See the [automatic role assignment](../workflow/auto-roles.md).
- **macOS** DMGs for Apple Silicon and Intel, with recording and media session support. The DMGs use ad-hoc signing. Microphone and media-key behavior still needs validation on physical devices.
- **SQLite upgrades** now use versioned migrations with tests against historical databases. Desktop databases are backed up before upgrading to schema v33.

## v0.4.2 · 2026-10-14

- Normalize dubbing clips to a voice bank's target loudness, set per-character offsets and restore original audio.
- The Phase TTS editor improves segment navigation and batch actions. Add configurable gaps when merging clips.

[Release and checksums](https://github.com/Neiroha/Neiroha/releases/tag/v0.4.2) · [Commits](https://github.com/Neiroha/Neiroha/compare/v0.4.1...v0.4.2)

## v0.4.1 · 2026-10-11

- Optionally start the API and MCP servers when Neiroha launches.
- The dubbing skill adds guidance for reference audio and voice cloning.

[Release](https://github.com/Neiroha/Neiroha/releases/tag/v0.4.1) · [Commits](https://github.com/Neiroha/Neiroha/compare/v0.4.0...v0.4.1)

## v0.4.0 · 2026-10-11

- Added adapters for [IndexTTS 2.5 WebUI](../workflow/providers/indextts.md), [ElevenLabs](../workflow/providers/elevenlabs.md) and [MiniMax Speech](../workflow/providers/minimax.md). Improved the video dubbing voice picker.
- The built-in API server adds an [MCP endpoint](../operations/api-server.md) for agents to manage voices, synthesize speech and work with dubbing projects.
- Android builds now include a universal APK and separate APKs by CPU architecture.

[Release](https://github.com/Neiroha/Neiroha/releases/tag/v0.4.0) · [Commits](https://github.com/Neiroha/Neiroha/compare/v0.3.1...v0.4.0)
