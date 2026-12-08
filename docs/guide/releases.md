---
title: 版本更新
sidebar_label: 版本更新
---

[最新正式版下载](https://github.com/Neiroha/Neiroha/releases/latest) · [安装指南](./install-release.md)

## v0.6.2 · 2026-12-08

- **Web 版成为完整应用**：小说阅读、对话配音、角色聊天、分段 TTS、视频配音、转写翻译、歌曲创作和音频素材都能在浏览器中打开。生成的音频、导入的文本、参考音频和头像保存在浏览器文件系统（IndexedDB）中，刷新后仍在。见 [Web 演示](./web-demo.mdx)。
- **Web 支持 OpenAI Realtime 和 Gemini Live**：浏览器通过 WebSocket 直连。角色朗读可用 `gpt-realtime-2.1-mini` 或 `gpt-realtime-2.1`，Web 角色不再依赖 2027-01-06 停用的 Speech 模型。实时对话同样可在浏览器中连接；转写和语音翻译使用各自的型号，见 [OpenAI 官方](../workflow/providers/openai.md)。
- **Web 无需 FFmpeg**：合并导出（含间隔与淡入淡出）、响度统一（ITU-R BS.1770-4）、波形裁剪、视频配音音频导出、转写和处理链都用浏览器解码器与纯 Dart 完成。导出以文件下载，文件夹导出打包为 ZIP。
- **Web 可用本地引擎和录音**：以上传方式接收参考音频的引擎（CosyVoice、IndexTTS、VoxCPM2、MiniMax、ElevenLabs 等）可在浏览器使用，麦克风可录制音频素材。「设置 → 存储」可查看占用；「下载文件 ZIP」只打包浏览器中的文件，工程、设置和服务商配置仍在浏览器数据库中；「清除快速试听音频」只清除快速试听记录及其音频。浏览器拒绝写入时页面会显示提示条。
- Web 版不提供视频导出、系统语音和本机 API/MCP 服务。视频导出需要桌面端和 FFmpeg；系统语音目前只有 Windows SAPI；本机 API/MCP 在桌面端和 Android 上可用。
- **模型**：MiniMax-M4 成为 MiniMax 推荐的文本模型；密钥用错区域时，错误信息会指出应使用的主机。Gemini 4 Live 和 Gemini 4 Live Translate 列为预览模型，在账号可以连接前仍默认使用 Gemini 3.8 Live。
- **修复**：Azure 多语言和 Dragon 音色按文本语言朗读，中文不再带英语口音；角色带有 `zh-TW` 等完整区域的语言提示时以其为准（[#19](https://github.com/Neiroha/Neiroha/issues/19)）。聊天回复会去掉推理模型（如 MiniMax-M3）内联的 `<think>` 块。裁剪没有记录时长的音频素材时会先测量时长。
- 本版没有数据库 schema 变更。

[Release 与校验值](https://github.com/Neiroha/Neiroha/releases/tag/v0.6.2) · [提交记录](https://github.com/Neiroha/Neiroha/compare/v0.6.1...v0.6.2)

## v0.6.1 · 2026-12-01

- 小说阅读器导入文本文件或文件夹时追加新章节，保留已有章节、阅读位置和已生成的音频（[#17](https://github.com/Neiroha/Neiroha/issues/17)）。
- 导出本章、导出整本书和逐章导出使用「设置 → 媒体工具 → 导出默认值」中的音频格式，MP3、WAV、FLAC 的扩展名与编码一致。此项适用于可调用 FFmpeg 的桌面端；Web 始终导出 WAV（[#16](https://github.com/Neiroha/Neiroha/issues/16)）。
- 本版没有数据库 schema 变更。

[Release 与校验值](https://github.com/Neiroha/Neiroha/releases/tag/v0.6.1) · [提交记录](https://github.com/Neiroha/Neiroha/compare/v0.6.0...v0.6.1)

## v0.6.0 · 2026-11-27

- **按能力管理 AI 服务**：服务商按语音、语言模型、转写、翻译、实时、变声和音乐拆分能力。「AI 服务」页列出服务商、各能力的默认模型和模型顺序。编辑器每种能力一个标签页，可从公开目录或账号添加模型，并运行能力检查。
- **新服务商和模型**：Gemini 原生语言、转写和 Live 模型，Gemini Lyria 歌曲，MiMo 语音识别，本地 Neiroha RVC 变声服务，Irodori 音色发现与参考克隆。自托管服务可用 `.well-known/neiroha-capabilities` v2 声明音色和格式。
- **角色处理链**：可在角色音色前后加入 LLM 翻译或改写、变声、静音裁剪和 ASR 回检。流式时逐句通过处理链。本机 API 和 MCP 同样执行处理链。
- **角色聊天**：新页面保存与角色的会话。陪伴会话串联转写、语言模型和角色音色，模型可调用工具；实时会话使用 OpenAI Realtime 或 Gemini Live。
- **歌曲创作与字幕**：生成带歌词或纯音乐的歌曲并输出同步 LRC；把媒体转写、翻译为 SRT、VTT 或 LRC。
- **异步合成任务**：本机 API 新增 `/v1/jobs`，可创建、列出、取消、重试任务，通过 SSE 跟踪进度并下载音频。见 [API 服务器](../operations/api-server.md)。
- **界面**：浅色、深色和自动主题；「关于」检查 GitHub 新版本；侧边栏可排序和隐藏页面；语音库改为三栏，快速测试位于中栏。
- **修复与改进**：小说阅读器可导出单章、整本，或逐章导出到文件夹，并可只生成当前章节（[#14](https://github.com/Neiroha/Neiroha/issues/14)）。角色可为 CosyVoice、GPT-SoVITS 和 Irodori 固定随机种子（[#13](https://github.com/Neiroha/Neiroha/issues/13)）。使用 OpenAI Speech 模型（2027-01-06 停用）的角色会被标记，桌面端和 Android 可一键迁移到 `gpt-realtime-2.1-mini`。
- **升级**：数据库升级到 schema v37，桌面端和 Android 在迁移前自动备份数据库文件，已有数据保留。

[Release 与校验值](https://github.com/Neiroha/Neiroha/releases/tag/v0.6.0) · [提交记录](https://github.com/Neiroha/Neiroha/compare/v0.5.1...v0.6.0)

## v0.5.1 · 2026-11-22

- GPT-SoVITS 后端返回 JSON 错误时，快速 TTS 显示错误原因和 HTTP 状态，例如 `HTTP 500: English tokenizer is unavailable`（[#10](https://github.com/Neiroha/Neiroha/issues/10)）。
- 播放条可循环当前片段并下载生成的音频，循环设置会被记住。桌面端的快速 TTS 历史也可直接下载（[#5](https://github.com/Neiroha/Neiroha/issues/5)）。
- Web 工作区在生成前检查角色的模型和协议能否在浏览器使用，并分别提示音色、参考音频和服务商问题。流式选项移到角色的音色设置（[#9](https://github.com/Neiroha/Neiroha/issues/9)）。
- 快速 TTS 和本机 Speech API 可流式播放 Gemini 3.8 TTS、ElevenLabs、MiniMax、MiMo V2.5 预设音色和 Azure Speech 的 PCM。Azure 地址可只填区域名，如 `eastus`。

[Release 与校验值](https://github.com/Neiroha/Neiroha/releases/tag/v0.5.1) · [提交记录](https://github.com/Neiroha/Neiroha/compare/v0.5.0...v0.5.1)

## v0.5.0 · 2026-11-18

[正式发布包](https://github.com/Neiroha/Neiroha/releases/tag/v0.5.0) · [发布 PR](https://github.com/Neiroha/Neiroha/pull/8)

- **Web 工作区**支持提供商、音色库和快速 TTS。浏览器内 SQLite 保留设置和音色，语音留在标签页内存中。OpenAI Speech 支持流式试听和取消。见 [Web 演示](./web-demo.mdx)。
- **流式合成**覆盖 Quick TTS、小说阅读器等试听入口。内置 HTTP API 可按块返回 PCM，并在客户端断开时取消请求。见 [流式输出](../workflow/streaming.md)。
- **小说分角色**支持自动规划、片段标注和复核、人工校对与锁定、章级音色和句级覆盖。模型和提示词可按工作流配置。见 [自动分角色](../workflow/auto-roles.md)。
- **macOS**分发 Apple Silicon 和 Intel 两种 DMG，新增录音与媒体会话支持。发布包采用 ad-hoc 签名，麦克风和媒体按键仍有实机验收项。
- **SQLite 升级**按 schema 版本拆分迁移，覆盖历史数据库升级测试。桌面数据库升级到 v33 前会建立备份。

## v0.4.2 · 2026-10-14

- 配音项目可以按语音库的目标响度批量统一音量，按角色设置响度偏移，并还原原始音频。
- 段落 TTS 编辑器改进片段查看、定位和批量操作。合并音频可设置片段之间的空白。

[Release 与校验值](https://github.com/Neiroha/Neiroha/releases/tag/v0.4.2) · [提交记录](https://github.com/Neiroha/Neiroha/compare/v0.4.1...v0.4.2)

## v0.4.1 · 2026-10-11

- 可让 API 与 MCP 服务在应用启动时自动开启。
- Agent 配音技能补充参考音频和声音克隆的操作说明。

[Release](https://github.com/Neiroha/Neiroha/releases/tag/v0.4.1) · [提交记录](https://github.com/Neiroha/Neiroha/compare/v0.4.0...v0.4.1)

## v0.4.0 · 2026-10-11

- 新增 [IndexTTS 2.5 WebUI](../workflow/providers/indextts.md)、[ElevenLabs](../workflow/providers/elevenlabs.md) 和 [MiniMax Speech](../workflow/providers/minimax.md) 适配器，改进视频配音的角色选择器。
- 在内置 API 服务器增加 Agent 可用的 [MCP 接口](../operations/api-server.md)，支持音色管理、合成和配音操作。
- Android 同时提供通用 APK 和按 CPU 架构拆分的 APK。

[Release](https://github.com/Neiroha/Neiroha/releases/tag/v0.4.0) · [提交记录](https://github.com/Neiroha/Neiroha/compare/v0.3.1...v0.4.0)
