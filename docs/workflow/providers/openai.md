---
title: OpenAI 官方 TTS
sidebar_label: OpenAI 官方
---

在「AI 服务」选 **OpenAI TTS (Official)**，基础地址填 `https://api.openai.com/v1`。填 OpenAI API Key，保存后拉取模型和音色，再到语音库选模型和预设音色。自建网关请按实际协议选择适配器。

## 模型兼容性

下表对应 Neiroha v0.6.2。浏览器合成还取决于提供商的 HTTPS 和跨域设置。表中的流式指播放可以在整段生成完成前开始。

| 模型 ID | 调用接口 | 原生端 | Web | 流式播放 |
|---|---|---|---|---|
| `gpt-realtime-2.1-mini`（默认） | Realtime WebSocket | 支持 | v0.6.2 起支持 | 原生端与 Web |
| `gpt-realtime-2.1` | Realtime WebSocket | 支持 | v0.6.2 起支持 | 原生端与 Web |
| `gpt-4o-mini-tts` | Speech API | 支持 | 可用，需允许跨域 | 原生端与 Web |
| `gpt-4o-mini-tts-2025-12-15` | Speech API | 支持 | 可用，需允许跨域 | 原生端与 Web |
| `tts-1` | Speech API | 支持 | 可用，需允许跨域 | 原生端与 Web |
| `tts-1-hd` | Speech API | 支持 | 可用，需允许跨域 | 原生端与 Web |

两个 Realtime 模型以及 `gpt-4o-mini-tts` 系列可使用声音指令。`tts-1` 和 `tts-1-hd` 可选预设音色。该适配器使用预设或账号已有的音色 ID，角色无需附加参考录音。[v0.6.2 适配器](https://github.com/Neiroha/Neiroha/blob/v0.6.2/lib/data/ai/providers/openai/tts/openai_tts_adapter.dart)

## 在 Web 使用 Realtime

v0.6.2 起，浏览器通过 WebSocket 直连 OpenAI Realtime。各能力使用的型号不同：

| 能力 | v0.6.2 目录中的型号 |
|---|---|
| 朗读（TTS） | `gpt-realtime-2.1-mini`（默认）、`gpt-realtime-2.1` |
| 实时对话 | `gpt-realtime-2.1`（默认）、`gpt-realtime-2.1-mini`、`gpt-realtime-2` |
| 转写 | `gpt-transcribe`（文件，默认）；流式转写用 `gpt-live-transcribe` 或 `gpt-realtime-whisper` |
| 语音翻译 | `gpt-realtime-translate` |

浏览器的 WebSocket 不能设置请求头，Neiroha 按 OpenAI 文档的做法把密钥放进 `openai-insecure-api-key.<key>` 子协议。

请使用 **OpenAI TTS (Official)** 适配器。若用 OpenAI 兼容适配器指向 OpenAI 官方地址，Web 上只能选 Speech 模型。

OpenAI 计划在 2027 年 1 月 6 日停用表中的 Speech API 模型。v0.6.0 起，使用 `gpt-4o-mini-tts`、`tts-1` 或 `tts-1-hd` 的角色会被标记；带日期的 `gpt-4o-mini-tts-2025-12-15` 快照不在 v0.6.2 的停用目录中，不会显示提示。在桌面端和 Android 上可一键迁移到 `gpt-realtime-2.1-mini`。Web 上仍会显示提示，但 v0.6.2 不提供一键迁移，请在角色中手动改选 Realtime 型号。[OpenAI 停用时间表](https://developers.openai.com/api/docs/deprecations)

Web 版的请求由浏览器直接发给你配置的提供商，密钥保存在当前浏览器，页面上运行的脚本可以读到它。请只在信任的部署上填写密钥。[Web 演示](../../guide/web-demo.mdx) · [流式输出](../streaming.md)
