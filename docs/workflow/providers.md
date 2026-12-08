---
title: 配置提供商
sidebar_label: 提供商
---

先在「AI 服务」保存服务地址和鉴权信息，再到 [语音库](./voice-bank.md) 为角色选模型与音色。

:::info v0.6.0 起的变化

左侧导航中的「提供商」页面改名为「AI 服务」，并按能力管理服务商：语音、语言模型、转写、翻译、实时、变声和音乐。页面列出服务商、各能力的默认模型和模型顺序；服务商编辑器每种能力一个标签页，可从公开目录或账号添加模型，并运行能力检查。本页截图来自旧版界面。按钮名称的对应关系：

| 旧版 | v0.6.0 起 |
|---|---|
| 提供商列表上的 **+** | 「AI 服务 → 服务商」中的 **添加服务商** |
| **拉取全部（Fetch All）** | 编辑器「语音合成」标签页的 **从当前连接刷新** |
| 提供商的 **健康检查（Health Check）** | 编辑器「概览」标签页的 **检测各能力** |
| 分角色配置 | 「AI 服务 → 分角色 AI」 |

各适配器指南中仍出现的旧名称，请按此表对应。语音库的「健康检查」仍保留原名。

:::

<img className="screenshot" src="/img/screenshot_providers.png" alt="提供商配置页" />

## 核心关系

| 层级 | 在 Neiroha 里的位置 | 作用 |
|---|---|---|
| 提供商 | **AI 服务（AI Services）** 页面 | 保存基础地址（Base URL）、接口密钥（API Key）、适配器类型、并发和限流 |
| 模型 / 音色缓存 | 提供商详情面板 | 从后端拉取可用模型和音色，供角色创建时选择 |
| 语音角色 | **语音库（Voice Bank）** 页面 | 把一个提供商、模型、音色、语速、参考音频或声音描述绑定成“角色” |
| 语音库 | **语音库（Voice Bank）** 页面 | 把多个角色组成一套音色库，供对话、段落、小说、视频和 API 使用 |

## 适配器类型

先按服务的实际接口选适配器。各页的「原生端」指 Windows、macOS、Linux 和 Android 客户端，Windows 系统语音单独标注。v0.6.2 起，Web 可使用除 Windows 系统语音外的所有适配器，远程服务要有 HTTPS 和跨域支持。模型是否对账号开放，以提供商返回为准。

| 适配器 | 用来连接 | Web 合成 |
|---|---|---|
| [OpenAI TTS (Official)](./providers/openai.md) | OpenAI Speech、Realtime | Speech 与 Realtime（v0.6.2 起），支持流式 |
| [OpenAI TTS API Compatible](./providers/local-engines.md) | 自建或第三方兼容 `/v1/audio/speech` 的服务 | 整段 |
| [OpenAI Chat Completions TTS](./providers/mimo.md) | MiMo 等用 Chat Completions 返回音频的模型 | 支持，`mimo-v2.5-tts` 可流式 |
| [ElevenLabs](./providers/elevenlabs.md) | ElevenLabs 模型与账号音色 | 支持，可流式 |
| [MiniMax Speech](./providers/minimax.md) | MiniMax Speech 模型与账号音色 | 支持，可流式 |
| [Google Gemini TTS](./providers/gemini.md) | Gemini TTS | TTS 模型，3.8 系列可流式 |
| [Azure Speech Service](./providers/azure.md) | Azure 预设音色 | 支持，可流式 |
| [IndexTTS 2.5 (WebUI)](./providers/indextts.md) | 社区部署的 Gradio WebUI，角色需参考音频 | v0.6.2 起，整段 |
| [GPT-SoVITS](./providers/gpt-sovits.md) | GPT-SoVITS 服务器 | v0.6.2 起，已训练音色整段；克隆模式不可用 |
| [CosyVoice Native](./providers/cosyvoice.md) | CosyVoice 推理服务 | v0.6.2 起，整段 |
| [VoxCPM2 Native](./providers/voxcpm.md) | VoxCPM2 推理服务 | v0.6.2 起，整段 |
| Windows System TTS | Windows 本机 SAPI | 不可用 |

适配器能收到完整音频，才会进入试听历史。边生成边播放的条件和取消行为见 [流式输出](./streaming.md)。

## 创建提供商

1. 打开左侧导航的 **AI 服务（AI Services）**，进入 **服务商**。
2. 点击 **添加服务商**。
3. 选择适配器类型。本地模型接入见 [连接本地推理引擎](/workflow/providers/local-engines)；云端免费额度或试用额度接入见 [连接云端推理引擎](/workflow/providers/cloud-engines)。
4. 填名称。建议用 `平台 + 用途`，例如 `MiMo Free Trial`、`CosyVoice Local 9880`、`Azure East US`。
5. 填基础地址（`Base URL`）和接口密钥（`API Key`）。
6. 保存后在「语音合成」标签页点 **从当前连接刷新**，拉取模型和音色，再打开启用开关。
7. 在「概览」标签页点 **检测各能力**。通过后再去创建语音角色。

## 基础地址填写规则

| 场景 | 示例 | 注意点 |
|---|---|---|
| 本机桌面连接本机服务 | `http://127.0.0.1:8880/v1` | OpenAI 兼容服务通常带 `/v1` |
| 本机桌面连接局域网服务 | `http://192.168.1.20:9880` | 确认防火墙放行端口 |
| Android 模拟器连接宿主机 | `http://10.0.2.2:9880` | 模拟器里的 `127.0.0.1` 是模拟器自身 |
| Android 真机连接电脑 | `http://电脑局域网地址:9880` | 手机和电脑要在同一网络，或使用可访问的内网穿透 |
| Azure | `eastus` 或 `https://eastus.tts.speech.microsoft.com` | Neiroha 会把区域名规范化为 TTS endpoint |
| Gemini | `https://generativelanguage.googleapis.com` | 使用 Google AI Studio API key |
| MiMo | `https://api.xiaomimimo.com/v1` | 使用 `api-key` 头，不是 Bearer 头 |

## 接口密钥和鉴权

| 适配器 | Key 是否必需 | Neiroha 使用的鉴权方式 |
|---|---|---|
| OpenAI 官方 | 必需 | `Authorization: Bearer <key>` |
| ElevenLabs | 必需 | `xi-api-key: <key>` |
| MiniMax Speech | 必需 | `Authorization: Bearer <key>` |
| IndexTTS 2.5 WebUI | 看 WebUI 的访问设置 | 填写后发送 `Authorization: Bearer <key>` |
| OpenAI TTS API 兼容 | 看服务端设置 | `Authorization: Bearer <key>` |
| OpenAI Chat Completions TTS | 云端通常必需 | 默认 `api-key: <key>`，适配 MiMo 风格 |
| Google Gemini TTS | 必需 | `x-goog-api-key: <key>` |
| Azure Speech Service | 必需 | `Ocp-Apim-Subscription-Key: <key>` |
| GPT-SoVITS / CosyVoice / VoxCPM2 本地 | 通常可留空 | 本地服务启用鉴权时再填写 key |
| Windows 系统语音 | 不需要 | 本机 SAPI |

## 拉取全部后检查项

点 **从当前连接刷新**（旧版为「拉取全部」）后，会缓存后端返回的模型和音色。这里决定了后面创建角色时下拉框有没有内容。

| 看到的情况 | 含义 | 处理 |
|---|---|---|
| 模型和音色都有 | 配置完整 | 打开启用开关，进入语音库 |
| 只有模型，没有音色 | 后端没有音色列表接口，或模型属于声音设计类 | 创建角色时手动填写 voice / instruction |
| 只有音色，没有模型 | Azure / 系统语音类后端常见 | 正常，角色里选 voice 即可 |
| 全空但健康检查通过 | 服务可达，但列表接口不兼容 | 手动填默认模型和音色，再做快速测试 |
| 健康检查失败 | URL、key、端口、网络或区域不正确 | 先用浏览器 / curl 验证后端，再修改提供商 |

## 并发与额度分开配置

提供商的并发、RPM、TPM、RPD 限流会作用到所有工作流：快速 TTS、对话 TTS、段落 TTS、小说阅读器、视频配音和本地 API 服务器都共用同一个 `TtsQueueService`。

推荐设置：

| 后端 | 推荐设置 |
|---|---|
| 本地 GPU 服务 | 先把最大并发设为 `1`，确认显存稳定后再增加 |
| Gemini 免费档 | 按官方 Rate Limits 设置 RPM / TPM / RPD，避免连续批量生成触发 429 |
| Azure F0 | 主要按字符额度和并发限制控制，长文本先用段落 TTS 小批量验证 |
| MiMo / 其他 Token Plan | 以控制台余额和速率限制为准，给提供商设置保守 RPD / TPM |

## 下一步

- 本地服务、局域网服务、Android 模拟器连接电脑：看 [连接本地推理引擎](/workflow/providers/local-engines)。
- 本地 GPT-SoVITS：看 [Neiroha GPT-SoVITS](/workflow/providers/gpt-sovits)。
- 本地 VoxCPM2：看 [Neiroha VoxCPM2](/workflow/providers/voxcpm)。
- 本地 CosyVoice3：看 [Neiroha CosyVoice3](/workflow/providers/cosyvoice)。
- 云端服务和免费额度：看 [连接云端推理引擎](/workflow/providers/cloud-engines)。
- MiMo：看 [MiMo TTS](/workflow/providers/mimo)。
- Gemini：看 [Gemini TTS](/workflow/providers/gemini)。
- Azure：看 [Azure Speech](/workflow/providers/azure)。
- 提供商通过后，继续 [创建语音角色与语音库](/workflow/voice-bank)。
