---
title: Azure Speech
sidebar_label: Azure
---

Azure Speech 在 Neiroha 中使用 **Azure Speech Service** 适配器，调用 Microsoft Speech Text-to-Speech REST API。它适合需要稳定语音列表、SSML prosody 和 Azure F0 免费层的场景。

## 免费层和官方入口

Azure Speech 定价页显示 Free F0 的 Neural Text to Speech 有每月免费字符额度；页面当前列出 Neural TTS `0.5 million characters free per month`。价格和区域会变化，最终以 Azure 定价页和订阅控制台为准。

官方页面：

- [Azure Text-to-Speech docs](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/index-text-to-speech)
- [Azure Speech pricing](https://azure.microsoft.com/en-us/pricing/details/speech/)

## 创建 Azure Speech 资源

1. 打开 Azure Portal。
2. 创建 **Speech service** 或在 Foundry / Azure AI services 中创建 Speech 资源。
3. 选择区域，例如 `eastus`、`westus2`、`southeastasia`。
4. 在资源的 **Keys and Endpoint** 页面复制 key。
5. 记下区域名。区域和 key 必须来自同一个资源。

## 提供商填写

| 字段 | 推荐值 |
|---|---|
| Adapter Type | `Azure Speech Service` |
| Name | `Azure Speech East US` |
| 基础地址（Base URL） | `eastus`，或 `https://eastus.tts.speech.microsoft.com` |
| 接口密钥（API Key） | Azure Speech subscription key |
| 默认模型（Default Model） | 留空 |

Neiroha 接受三种基础地址写法：

```text
eastus
https://eastus.tts.speech.microsoft.com
https://eastus.api.cognitive.microsoft.com
```

内部会规范化到 `https://{region}.tts.speech.microsoft.com`。

## 音色兼容性

| 模型或音色 | 原生端 | Web | 流式播放 |
|---|---|---|---|
| Speech 资源所在区域的预设音色 | 使用区域音色 ID | 需要可跨域访问的端点 | PCM 流式（v0.5.1 起） |

Neiroha 保存的是音色 ID。可选声音从 Azure 区域的 voice list 读取，语速通过 SSML 设置。

## 拉取声音

1. 保存提供商。
2. 点 **拉取全部（Fetch All）**。
3. Azure 会通过 `/cognitiveservices/voices/list` 返回 voice 列表。
4. 创建角色时，在 voice 下拉框选择类似 `en-US-AriaNeural`、`zh-CN-XiaoxiaoNeural` 的 ShortName。
5. 用快速测试生成一句短文本。

## 语速和格式

Azure 适配器使用 SSML 合成：

| Neiroha 字段 | Azure 行为 |
|---|---|
| voice | 写入 `<voice name="...">` |
| speed | 写入 `<prosody rate="...">` |
| response_format | 映射到 Azure `X-Microsoft-OutputFormat` |

默认输出 WAV；也可以请求 mp3、ogg/opus 或 pcm。

## 多语言与 Dragon 音色的朗读语言

v0.6.2 起（[#19](https://github.com/Neiroha/Neiroha/issues/19)），Neiroha 按音色类型决定 SSML 的朗读语言：

| 音色 | 朗读语言 |
|---|---|
| 单语音色，例如 `zh-CN-XiaoxiaoNeural` | 始终使用音色自身的区域。Azure 对其他 `xml:lang` 会返回空音频 |
| 多语言音色（名称含 `Multilingual`）和 Dragon 音色（名称含 `:Dragon`） | 按每句文本的书写系统判断：含假名为 `ja-JP`，含韩文为 `ko-KR`，含汉字为 `zh-CN` |

默认无需任何设置，按文本自动判断。若角色带有语言提示，规则如下：

- 提示为 `zh-TW`、`fr-CA` 这类完整区域时，始终以它为准。
- 只有汉字的文本，提示 `ja` 读作日语、`yue` 读作粤语（`zh-HK`）。
- 不含中日韩字符的文本，`en`、`fr`、`de`、`es`、`it`、`pt`、`ru` 这类短代码指定语言；没有提示时由音色自行判断。

v0.6.2 的 Azure 角色界面没有语言输入框。语言提示取自角色已保存的提示语言（`prompt_lang`），例如通过 MCP 的 `prompt_lang` 参数设置。
- 朗读语言与音色区域不同时，`<speak>` 使用该语言并用 `<lang>` 包裹正文。这样 `en-US-*Multilingual*` 音色读中文时不再带英语口音。

## 常见失败

| 现象 | 常见原因 | 处理 |
|---|---|---|
| `401` / `403` | key 和区域不匹配，或 key 复制错 | 回 Azure Portal 重新复制同一资源的 key 和 region |
| 拉取全部为空 | 基础地址不是 Speech TTS endpoint | 直接填区域名，例如 `eastus` |
| 中文声音不可用 | 选了不支持目标语言的 voice | 换 `zh-CN-*Neural` 或官方 voice list 中对应语言 |
| 免费额度用完 | F0 字符额度耗尽 | 等下月刷新或升级付费层 |
