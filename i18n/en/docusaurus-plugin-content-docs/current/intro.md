---
id: intro
slug: /
title: Neiroha Wiki
sidebar_label: Overview
sidebar_position: 1
description: Product guide, workflows, operations notes, and API reference for Neiroha.
---

<div className="wiki-hero">
  <img className="wiki-hero__logo" src="/img/neiroha_logo.png" alt="Neiroha Logo" />

  <div>
    <h1>Neiroha</h1>
    <p><strong>AI audio middleware and dubbing workstation</strong></p>
    <p>
      Neiroha is a cross-platform Flutter workstation for local and cloud TTS backends.
      It brings voice characters, voice banks, long-form reading, dialogue dubbing, video dubbing,
      and an OpenAI-compatible HTTP API into one workflow.
    </p>
  </div>

  <img className="wiki-hero__screenshot" src="/img/screenshot_overview.png" alt="Neiroha overview" />
</div>

## Documentation Entry Points

<div className="wiki-grid">
  <a className="wiki-card" href="/en/guide/getting-started">
    <strong>Quick Start</strong>
    <p>Download a GitHub Release build, then configure your first local or cloud TTS backend.</p>
  </a>
  <a className="wiki-card" href="/en/workflow/providers">
    <strong>Core Workflows</strong>
    <p>Providers, voice characters, voice banks, quick synthesis, dialogue TTS, phase TTS, novel reading, and video dubbing.</p>
  </a>
  <a className="wiki-card" href="/en/operations/api-server">
    <strong>API Server</strong>
    <p>Local OpenAI-compatible HTTP service, authentication, CORS, rate limits, and request examples.</p>
  </a>
  <a className="wiki-card" href="/en/guide/web-demo">
    <strong>Web Demo</strong>
    <p>Use every workspace in your browser, with projects and audio saved in that browser.</p>
  </a>
</div>

See the [release history](./guide/releases.md) for new features and publication dates.

## Feature Overview

| Module | What It Does |
|---|---|
| Providers | Connects TTS backends on the AI Services page, including OpenAI and compatible services, ElevenLabs, MiniMax, IndexTTS 2.5, Azure, GPT-SoVITS, CosyVoice, VoxCPM2, Gemini and Windows system voices. Since v0.6.0 it also manages language, transcription, translation, realtime, voice conversion and music models by capability. |
| Voice Characters | Bind a provider, model, voice, speed, mode, and optional reference audio into a reusable character. |
| Voice Banks | Group multiple characters and expose them to projects and the API model list. |
| Quick TTS | Preview a single character. The native client archives complete clips; the Web build (since v0.6.2) keeps them in the browser. |
| Dialogue TTS | Multi-character dialogue projects with chat-style lines and per-line audio. |
| Phase TTS | Long-form script splitting, per-segment character assignment, and batch synthesis. |
| Novel Reader | Import TXT files or folders, synthesize missing audio on demand, cache output, prefetch, and keep reading across screens. |
| Video Dubbing | Import video, audio, and subtitles, synthesize speech per cue, and export audio or dubbed video on desktop platforms. |
| Character Chat | Since v0.6.0, keep chat sessions with a character that chain transcription, a language model, and the character's voice, or talk live over OpenAI Realtime / Gemini Live. |
| Transcribe & Translate | Since v0.6.0, transcribe and translate audio or video into SRT, VTT, or LRC subtitles. |
| Song Studio | Since v0.6.0, generate songs with lyrics or instrumentals and synced LRC lyrics. |
| Settings / Tasks | Inspect shared TTS queue state, provider limits, API logs, storage, and media tool configuration. |
| Local API | Expose an OpenAI-compatible TTS endpoint for scripts, games, DAWs, and other tools. |

## Platform Scope

See the [Web demo](./guide/web-demo.mdx) for how the browser build differs from desktop.

| v0.6.2 | Windows, macOS, Linux | Android | Web |
|---|---|---|---|
| Get the app | [Desktop build](./guide/install-release.md) | [APK](./guide/install-release.md) | [Demo](./guide/web-demo.mdx) or the Release ZIP |
| Providers, voices and Quick TTS | Supported | Supported | Requires a [compatible HTTP provider](./workflow/providers.md) |
| Novel, dialogue, phase, Character Chat, Video Dub and other workspaces | Supported | Supported | Supported since v0.6.2, with data saved in the browser |
| Local and LAN inference services | Connect to a reachable service | Connect to a LAN service | Browser access and CORS required |
| System voices | Windows SAPI | Unavailable | Unavailable |
| FFmpeg and video export | Requires local FFmpeg | Unavailable | Unavailable; merged export, loudness matching and trimming run in the browser and export WAV |
| Local API and MCP server | Supported | Supported | Unavailable |
