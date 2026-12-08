---
title: MiniMax Speech
sidebar_label: MiniMax Speech
---

在「AI 服务」选 **MiniMax Speech**。国际站账号用 `https://api.minimax.io`，中国大陆站账号用 `https://api.minimaxi.com`。填对应站点的 API Key，保存后拉取音色，再给角色选模型和 `voice_id`。模型候选由 Neiroha 内置，音色通过 `/v1/get_voice` 读取。

密钥只在签发它的站点有效。v0.6.2 起，密钥用错站点（MiniMax 返回错误码 2049）时，错误信息会指出应改用的地址。

## 模型兼容性

| 模型 ID | 原生端 | Web | 流式播放 |
|---|---|---|---|
| `speech-2.8-hd`（默认） | 支持 | 支持，需允许跨域 | PCM 流式 |
| `speech-2.8-turbo` | 支持 | 支持，需允许跨域 | PCM 流式 |
| `speech-2.6-hd` | 支持 | 支持，需允许跨域 | PCM 流式 |
| `speech-2.6-turbo` | 支持 | 支持，需允许跨域 | PCM 流式 |
| `speech-02-hd` | 支持 | 支持，需允许跨域 | PCM 流式 |
| `speech-02-turbo` | 支持 | 支持，需允许跨域 | PCM 流式 |

角色的声音指令可填 `happy`、`sad`、`angry`、`fearful`、`disgusted`、`surprised`、`calm`、`fluent` 或 `whisper`。适配器将这些值作为 `emotion` 发送，能否生效取决于上游模型。v0.5.1 起，快速试听和本机 Speech API 使用 `/v1/t2a_v2` 的流式模式边收边播 PCM。可以上传参考音频注册新音色，v0.6.2 起 Web 版也可以。[MiniMax API](https://platform.minimax.io/docs/api-reference/speech-t2a-http) · [v0.6.2 适配器](https://github.com/Neiroha/Neiroha/blob/v0.6.2/lib/data/ai/providers/minimax/tts/minimax_tts_adapter.dart)

## 文本模型

v0.6.0 起，同一服务商也可在「AI 服务」中提供语言模型。v0.6.2 起推荐并默认使用 `MiniMax-M4`，此前的默认模型 `MiniMax-M3` 仍可选择。推理模型在回复中内联的 `<think>` 块会被去掉，不会影响结构化输出或出现在工具聊天的回复里。
