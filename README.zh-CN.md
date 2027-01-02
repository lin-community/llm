[English](README.md) | 简体中文

# llm

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin 多厂商大语言模型（LLM）HTTP/HTTPS API 客户端。

开箱支持 **OpenAI**、**Anthropic（Claude Messages API）**、**Google Gemini（GenerateContent API）**、**DeepSeek**、**Ollama** 以及任意自定义 OpenAI 兼容网关（vLLM、LM Studio、OpenRouter、LiteLLM 等）。

## 环境要求

- Lin `>= 0.22.0`
- 纯 Lin 依赖：`"lin-community/tls" = ">=0.5.0"`

## 核心特性

- **100% 纯 Lin（`[pure]`）、原生 TLS 1.3**：完全基于纯 Lin `lin-community/tls` 构建，零 FFI、零 `curl` 子进程依赖。数据模型、RFC 8259 JSON 编解码（支持 `F64` 小数/科学计数法与 UTF-16 代理对转义）、Anthropic/Gemini 编解码、错误解析与 SSE 流式解析均为目标无关纯核心（已通过 `native`、`x86_64-linux` 与 `wasm32-wasi` 验证）。
- **多厂商预设与自定义端点**：提供 `ClientConfig.OpenAI`、`ClientConfig.Anthropic`、`ClientConfig.Gemini`、`ClientConfig.DeepSeek`、`ClientConfig.Ollama`、`ClientConfig.OllamaAt` 与 `ClientConfig.Custom`，支持 URL 归一化、`WithOrganization`、`WithTimeoutMs`、`WithRootCaPem` 及头部注入消毒的 `WithHeader`。
- **完整 OpenAI 兼容、Anthropic 与 Gemini 模型**：
  - `ChatMessage`（`System`、`User`、`Assistant`、`AssistantToolCalls`、`Tool`）
  - 函数 / 工具调用（`ToolDef`、`ToolCall`、流式 `ToolCallDelta`）
  - `ChatRequest`（`model`、`messages`、`temperature`、`topP`、`maxTokens`、`stop`、`stream`、`tools`、`responseFormat` 支持 `Text`/`JsonObject`/`JsonSchema`）与 `ChatResponse`（`FirstContent()`、`FirstMessage()`、`FirstToolCalls()`、`FirstFinishReason()`）
  - Anthropic Messages API（`Client.AnthropicChat`、`Client.AnthropicChatStream`、`EncodeAnthropicRequest`、`DecodeAnthropicResponse`、`ParseAnthropicSseEvent`、`AccumulateAnthropicStream`）
  - Google Gemini GenerateContent API（`Client.GeminiGenerate`、`Client.GeminiGenerateStream`、`EncodeGeminiRequest`、`DecodeGeminiResponse`、`AccumulateGeminiStream`、`ValidateGeminiModelName`）
  - `EmbeddingRequest`（`Single`、`Batch`、`dimensions`、`encodingFormat`）与 `EmbeddingResponse`（`FirstEmbedding()`）
  - `ModelInfo` 与 `ListModelsResponse`（`ModelIds()`）
  - 结构化 `LlmError`（`kind`、`status`、`errorType`、`code`、`param`、`message`、`IsRateLimit()`、`IsAuthError()`、`IsRetryable()`）
- **增量 SSE 流式解析与聚合**：
  - `SseParser`、`ParseSseLine`、`ParseChatChunk`、`StreamAccumulator` 与 `AccumulateStream`
  - 兼容任意分片边界、CRLF/LF/CR 行尾、心跳注释（`: keep-alive`）、`data: [DONE]`、`reasoning_content`（如 DeepSeek R1）及交错的并行工具调用增量
- **HTTP/1.1 与原生纯 Lin TLS 1.3 HTTPS 传输（`@When(BuildTarget.HAS_NET)`）**：
  - 提供 `Client.Chat`、`Client.ChatStream`、`Client.AnthropicChat`、`Client.AnthropicChatStream`、`Client.GeminiGenerate`、`Client.GeminiGenerateStream`、`Client.Embeddings` 与 `Client.ListModels`
  - `http://` 端点使用原生 `std.net` HTTP/1.1 客户端，支持 `Content-Length` 与 RFC 9112 `Transfer-Encoding: chunked` 流式读取（Ollama、vLLM、本地代理）
  - `https://` 端点使用原生纯 Lin `tls` TLS 1.3 HTTPS/1.1 + 增量 SSE 流式读取（默认开启严格 X.509 与系统/自定义根 CA 校验，零 `curl`）

## 安装

```toml
[dependencies]
"lin-community/llm" = "0.1.8"
```

```bash
lin fetch
```

## 快速开始

### 对话补全（Chat Completions）

```lin
import std.os
import llm

pub fun Main() -> I64 {
	let client = llm.Client.OpenAI(os.Env("OPENAI_API_KEY"))
	let msgs: List[llm.ChatMessage] = [
		llm.ChatMessage.System("你是一个简洁的助手。"),
		llm.ChatMessage.User("用一句话打个招呼。"),
	]
	let req = llm.ChatRequest.New("gpt-4o-mini", msgs).WithTemperature(0.3).WithMaxTokens(128)

	match client.Chat(req) {
		.Ok(resp) => {
			Println(resp.FirstContent())
			0
		}
		.Err(e) => {
			Println(e.Format())
			1
		}
	}
}
```

### 流式响应（`ChatStream`）

```lin
import std.os
import llm

pub fun Main() -> I64 {
	let client = llm.Client.DeepSeek(os.Env("DEEPSEEK_API_KEY"))
	let req = llm.ChatRequest.New("deepseek-chat", [llm.ChatMessage.User("从 1 数到 5。")])

	match client.ChatStream(req, (chunk: llm.ChatChunk) => {
		let delta = chunk.FirstDeltaContent()
		if delta != "" {
			Print(delta)
		}
	}) {
		.Ok(resp) => {
			Println("\n--- finish: " + resp.FirstFinishReason())
			0
		}
		.Err(e) => {
			Println(e.Format())
			1
		}
	}
}
```

### Anthropic Messages 与 Google Gemini

```lin
import std.os
import llm

pub fun AnthropicAndGeminiExample() -> Unit ! llm.LlmError {
	let claude = llm.Client.Anthropic(os.Env("ANTHROPIC_API_KEY"))
	let aResp = try claude.AnthropicChat(
		llm.ChatRequest.New("claude-sonnet-4-20250514", [llm.ChatMessage.User("Hello Claude")]),
	)
	Println(aResp.FirstContent())

	let gemini = llm.Client.Gemini(os.Env("GEMINI_API_KEY"))
	let gResp = try gemini.GeminiGenerate(
		llm.ChatRequest.New("gemini-2.5-flash", [llm.ChatMessage.User("Hello Gemini")]),
	)
	Println(gResp.FirstContent())
	.Ok(.())
}
```

### 工具 / 函数调用（Tool Calling）

```lin
import llm

pub fun BuildWeatherRequest() -> llm.ChatRequest {
	let schema = "{\"type\":\"object\",\"properties\":{\"city\":{\"type\":\"string\"}},\"required\":[\"city\"]}"
	let tools: List[llm.ToolDef] = [
		llm.ToolDef.Function("get_weather", "按城市名查询当前天气", schema),
	]
	llm.ChatRequest.New("gpt-4o", [llm.ChatMessage.User("东京天气如何？")]).WithTools(tools)
}
```

### 向量嵌入与模型列表（本地 Ollama 示例）

```lin
import llm

pub fun Main() -> I64 {
	let client = llm.Client.Ollama()
	if let .Ok(models) = client.ListModels() {
		for id in models.ModelIds() {
			Println("model: " + id)
		}
	}
	match client.Embeddings(llm.EmbeddingRequest.Single("nomic-embed-text", "hello lin")) {
		.Ok(resp) => {
			Println("dims: " + resp.FirstEmbedding().Len().ToString())
			0
		}
		.Err(e) => {
			Println(e.Format())
			1
		}
	}
}
```

### 离线 SSE 解析与流聚合

```lin
import llm

pub fun ParseRecordedSse(rawSse: String) -> llm.ChatResponse ! llm.LlmError {
	llm.AccumulateStream(rawSse)
}
```

## 基准测试

在 `aarch64-macos`（`Lin 0.22.0`，100% 安全纯 Lin / 零 `unsafe`）下运行 `lin bench --opt speed --time 200ms --samples 5 .` 实测结果：

| Benchmark | `0.1.7` 基线 | `0.1.8` 优化后 | 变化 | 吞吐量 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchSseEventParsing` | `1.7 us` (`468 B / 5a`) | `1.4 us` | `-20.3%` | `412.7 MB/s` | `400 B` | `4` |
| `BenchSseStreamAccumulate` | `13.2 us` (`2.6 KB / 23a`) | `11.2 us` | `-15.5%` | `88.2 MB/s` | `1.3 KB` | `19` |
| `BenchChatRequestEncode` | `1.9 us` (`2.3 KB / 3a`) | `1.6 us` | `-14.1%` | `413.7 MB/s` | `1.0 KB` | `2` |
| `BenchChatResponseDecode` | `4.0 us` (`429 B / 8a`) | `3.8 us` | `-5.2%` | `98.2 MB/s` | `455 B` | `8` |

## 开发与校验

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed -v .
```

## 许可证

Apache-2.0
