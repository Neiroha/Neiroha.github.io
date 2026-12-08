---
title: API 服务器
sidebar_label: API 服务器
---

Neiroha 暴露一个本地 HTTP 服务器，供外部工具通过 OpenAI 兼容接口调用 TTS。

## 启动服务器

打开：

```text
设置 → API 服务（API Server）
```

默认配置：

| 配置 | 默认值 |
|---|---|
| 绑定地址 | `127.0.0.1` |
| 端口 | `8976` |
| 接口密钥（API Key） | 空 |
| 跨域来源（CORS origins） | 空 |
| 限流 | `60` req/min/IP |
| 最大请求体 | `1048576` 字节 |

默认只允许本机访问。需要局域网访问时，再将绑定地址改为 `0.0.0.0`，并配置接口密钥（API Key）。

v0.4.1 起可启用「启动时自动开启 API 服务」。API 和 MCP 服务会在应用启动后按设置开启。

配置接口密钥后，客户端需要发送任一鉴权头：

```bash
Authorization: Bearer <key>
```

或：

```bash
X-API-Key: <key>
```

如果接口密钥为空，请求示例中的鉴权头可以省略。

## 接口列表

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/v1/audio/speech` | 语音合成，OpenAI 兼容 |
| `GET` | `/v1/audio/voices` | 列出激活语音库中的声音 |
| `GET` | `/v1/models` | 将激活语音库列为模型 |
| `GET` | `/speakers` | SillyTavern 兼容说话人列表 |
| `GET` | `/health` | 健康检查 |
| `POST` | `/mcp` | v0.4.0 起支持 Agent 通过 Streamable HTTP 管理声音、合成与配音项目 |
| `POST` / `GET` / `DELETE` | `/v1/jobs…` | v0.6.0 起支持异步合成任务：创建、列出、取消、重试，SSE 跟踪进度并下载音频 |

完整字段和错误码见 [中文 API 参考](/api-zh)。

v0.6.0 起，`/v1/audio/speech` 默认执行角色的处理链（翻译、改写、变声等），传 `"apply_chain": false` 可跳过；`seed` 可为 CosyVoice、GPT-SoVITS 和 Irodori 指定采样种子，未传时使用角色设置的种子。异步任务保存在数据目录的 `api_jobs/` 下，重启后仍可查询。

本机 API 与 MCP 服务在桌面端和 Android 等原生客户端上提供，[Web 版](../guide/web-demo.mdx) 无法运行本机服务。

## MCP 与流式 PCM

Agent 可连接 `http://127.0.0.1:8976/mcp`。MCP 开关位于「设置 → API 服务」，配套用法见 [Neiroha 配音 Skill](https://github.com/Neiroha/Neiroha/blob/dev/assets/skills/neiroha-dubbing/SKILL.md)。绑定非回环地址时，MCP 需要配置接口密钥。

v0.5.0 起，向 `/v1/audio/speech` 传入 `"stream": true` 和 `"response_format": "pcm"` 可请求流式 PCM。响应为 `audio/pcm`，用 `X-Audio-Encoding`、`X-Audio-Sample-Rate` 和 `X-Audio-Channels` 指定解码参数。提供商不支持时返回 `400`，客户端断开会取消对应任务。见 [流式输出](../workflow/streaming.md)。

## 请求示例

```bash
curl http://localhost:8976/v1/audio/speech \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <key>" \
  -d '{
    "model": "Default Bank",
    "voice": "Default Voice",
    "input": "你好，世界！",
    "response_format": "wav",
    "speed": 1.0
  }' \
  --output hello.wav
```

## 语音库作为模型

API 以语音库作为 `model` 抽象层：

- 激活语音库会出现在 `/v1/models`。
- 语音库名称可作为 `POST /v1/audio/speech` 的 `model` 值。
- `/v1/audio/voices` 和 `/speakers` 的声音限定在激活语音库范围内。

这让 OpenAI 兼容客户端可以用“模型”选择不同的角色集合。
