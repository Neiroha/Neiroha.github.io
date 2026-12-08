---
title: Settings, Tasks, and Storage
sidebar_label: Settings / Tasks / Storage
---

The **Settings** page is split into operations-oriented sections: General, Tasks, API Server, Storage, Media Tools, and About.

## General

- Configure the interface language and the startup page.
- Since v0.6.0, switch the theme between auto (follow the system), light, and dark.
- Since v0.6.0, drag pages in **Sidebar** to reorder them and hide the ones you do not use; AI Services and Settings stay at the bottom.
- Control whether TTS continues when switching screens.
- This matters for long-running playback workflows such as the novel reader.

## Tasks

The Tasks page shows the process-wide shared TTS scheduler. Quick TTS, Dialogue TTS, Phase TTS, Novel Reader, Video Dubbing, and the local API Server all use the same queue.

Currently visible:

- Running tasks.
- Queued tasks.
- Recently completed or failed tasks.
- Provider rate limits and concurrency effects.

Tasks are currently mainly for runtime observation. Temporary in-memory queue entries are not retained as a full job history after the app exits. Async jobs created through the local API's `/v1/jobs` (v0.6.0 and later) are stored separately in the data directory and can still be queried after a restart; see the [API Server](./api-server.md).

## API Server

Configure the local HTTP server:

- Bind address.
- Port.
- API key.
- CORS origins.
- Per-IP rate limit.
- Maximum request body size.
- API log output.

The Web build cannot host a local server, so this section only shows a notice there.

## Storage

Storage manages the voice asset root, missing-file scans, and audio archive cleanup. Neiroha keeps stable folder slugs for projects and characters, so renaming display names does not move existing audio files.

Since v0.6.2, Storage in the [Web build](../guide/web-demo.mdx) becomes a browser storage tool. It shows the number and size of browser files and the site's usage and quota. **Download files as ZIP** packs audio, imports, and avatars (projects and settings stay in the browser database and are not in the ZIP). **Clear Quick Test audio** deletes quick test clips and their history while keeping voice assets and project audio.

## Media Tools

Media Tools manages FFmpeg detection and audio/video export defaults. Windows, macOS and Linux can use external FFmpeg CLI. Android disables local FFmpeg media processing. Since v0.6.1, desktop novel reader exports also use the audio format under **Export Defaults** (MP3, WAV, or FLAC).

In the Web build, the browser decodes and merges audio itself and exports WAV. FFmpeg format conversion and video muxing need the desktop app.

## About

Since v0.6.0, About shows the current version and checks GitHub for a newer release. Desktop and Android builds also check once at startup by default (the Web build is always the deployed version and skips this check) and shows a dialog when a new version is available; you can skip a version or turn the startup check off. Downloading and installing is still manual.
