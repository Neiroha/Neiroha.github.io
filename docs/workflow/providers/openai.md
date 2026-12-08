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

v0.6.2 起，浏览器通过 WebSocket 直连 OpenAI Realtime，`gpt-realtime-2.1` 与 `gpt-realtime-2.1-mini` 可用于朗读、转写、翻译和实时对话。浏览器的 WebSocket 不能设置请求头，Neiroha 按 OpenAI 文档的做法把密钥放进 `openai-insecure-api-key.<key>` 子协议。

请使用 **OpenAI TTS (Official)** 适配器。若用 OpenAI 兼容适配器指向 OpenAI 官方地址，Web 上只能选 Speech 模型。

OpenAI 计划在 2027 年 1 月 6 日停用表中的 Speech API 模型。v0.6.0 起，使用这些模型的角色会被标记，可一键迁移到 `gpt-realtime-2.1-mini`。[OpenAI 停用时间表](https://developers.openai.com/api/docs/deprecations)

Web 版的请求由浏览器直接发给你配置的提供商，密钥保存在当前浏览器，页面上运行的脚本可以读到它。请只在信任的部署上填写密钥。[Web 演示](../../guide/web-demo.mdx) · [流式输出](../streaming.md)
