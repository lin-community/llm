English | [简体中文](README.zh-CN.md)

# llm

Pure-Lin multi-provider LLM HTTP/HTTPS API client for the [Lin](https://github.com/linlang-dev/lin) programming language.

Works out of the box with **OpenAI**, **Anthropic (Claude Messages API)**, **Google Gemini (GenerateContent API)**, **DeepSeek**, **Ollama**, and any custom OpenAI-compatible gateway (vLLM, LM Studio, OpenRouter, LiteLLM, etc.).

## Requirements

- Lin `>= 0.22.0`
- Pure-Lin dependency: `"lin-community/tls" = ">=0.5.0"`

## Features

- **100% Pure Lin (`[pure]`), Native TLS 1.3**: Built strictly on pure-Lin `lin-community/tls` with zero FFI and zero `curl` subprocesses. Core models, RFC 8259 JSON codec (with `F64` decimals/exponents and UTF-16 surrogate escapes), Anthropic/Gemini codecs, error parser, and SSE streaming parser are target-independent (verified on `native`, `x86_64-linux`, and `wasm32-wasi`).
- **Multi-Provider Presets & Custom Endpoints**: `ClientConfig.OpenAI`, `ClientConfig.Anthropic`, `ClientConfig.Gemini`, `ClientConfig.DeepSeek`, `ClientConfig.Ollama`, `ClientConfig.OllamaAt`, and `ClientConfig.Custom` with URL normalization, `WithOrganization`, `WithTimeoutMs`, `WithRootCaPem`, and sanitized `WithHeader`.
- **Full OpenAI-Compatible, Anthropic & Gemini Models**:
  - `ChatMessage` (`System`, `User`, `Assistant`, `AssistantToolCalls`, `Tool`)
  - Function / Tool calling (`ToolDef`, `ToolCall`, streaming `ToolCallDelta`)
  - `ChatRequest` (`model`, `messages`, `temperature`, `topP`, `maxTokens`, `stop`, `stream`, `tools`, `responseFormat` including `Text`, `JsonObject`, and `JsonSchema`) & `ChatResponse` (`FirstContent()`, `FirstMessage()`, `FirstToolCalls()`, `FirstFinishReason()`)
  - Anthropic Messages API (`Client.AnthropicChat`, `Client.AnthropicChatStream`, `EncodeAnthropicRequest`, `DecodeAnthropicResponse`, `ParseAnthropicSseEvent`, `AccumulateAnthropicStream`)
  - Google Gemini GenerateContent API (`Client.GeminiGenerate`, `Client.GeminiGenerateStream`, `EncodeGeminiRequest`, `DecodeGeminiResponse`, `AccumulateGeminiStream`, `ValidateGeminiModelName`)
  - `EmbeddingRequest` (`Single`, `Batch`, `dimensions`, `encodingFormat`) & `EmbeddingResponse` (`FirstEmbedding()`)
  - `ModelInfo` & `ListModelsResponse` (`ModelIds()`)
  - Structured `LlmError` (`kind`, `status`, `errorType`, `code`, `param`, `message`, `IsRateLimit()`, `IsAuthError()`, `IsRetryable()`)
- **Incremental SSE Streaming Parser & Accumulator**:
  - `SseParser`, `ParseSseLine`, `ParseChatChunk`, `StreamAccumulator`, and `AccumulateStream`
  - Handles arbitrary chunk boundaries, CRLF/LF/CR endings, comments (`: keep-alive`), `data: [DONE]`, `reasoning_content` (e.g. DeepSeek R1), and interleaved parallel tool-call deltas
- **HTTP/1.1 & Native Pure-Lin TLS 1.3 HTTPS Transport (`@When(BuildTarget.HAS_NET)`)**:
  - `Client.Chat`, `Client.ChatStream`, `Client.AnthropicChat`, `Client.AnthropicChatStream`, `Client.GeminiGenerate`, `Client.GeminiGenerateStream`, `Client.Embeddings`, and `Client.ListModels`
  - Native `std.net` HTTP/1.1 client with `Content-Length` and RFC 9112 `Transfer-Encoding: chunked` streaming for `http://` endpoints (Ollama, vLLM, local proxies)
  - Native pure-Lin `tls` TLS 1.3 HTTPS/1.1 + incremental SSE streaming for `https://` endpoints (strict X.509 & system/custom Root CA verification, zero `curl`)

## Installation

```toml
[dependencies]
"lin-community/llm" = "0.1.8"
```

```bash
lin fetch
```

## Usage

### Chat Completions

```lin
import std.os
import llm

pub fun Main() -> I64 {
	let client = llm.Client.OpenAI(os.Env("OPENAI_API_KEY"))
	let msgs: List[llm.ChatMessage] = [
		llm.ChatMessage.System("You are a concise assistant."),
		llm.ChatMessage.User("Say hello in one sentence."),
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

### Streaming Responses (`ChatStream`)

```lin
import std.os
import llm

pub fun Main() -> I64 {
	let client = llm.Client.DeepSeek(os.Env("DEEPSEEK_API_KEY"))
	let req = llm.ChatRequest.New("deepseek-chat", [llm.ChatMessage.User("Count from 1 to 5.")])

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

### Anthropic Messages & Google Gemini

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

### Tool / Function Calling

```lin
import llm

pub fun BuildWeatherRequest() -> llm.ChatRequest {
	let schema = "{\"type\":\"object\",\"properties\":{\"city\":{\"type\":\"string\"}},\"required\":[\"city\"]}"
	let tools: List[llm.ToolDef] = [
		llm.ToolDef.Function("get_weather", "Fetch current weather by city name", schema),
	]
	llm.ChatRequest.New("gpt-4o", [llm.ChatMessage.User("What is the weather in Tokyo?")]).WithTools(tools)
}
```

### Embeddings & Model Listing (Local Ollama Example)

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

### Offline SSE Parsing & Stream Accumulation

```lin
import llm

pub fun ParseRecordedSse(rawSse: String) -> llm.ChatResponse ! llm.LlmError {
	llm.AccumulateStream(rawSse)
}
```

## Benchmarks

Measured with `lin bench --opt speed --time 200ms --samples 5 .` on `aarch64-macos` (`Lin 0.22.0`, 100% safe pure Lin / zero `unsafe`):

| Benchmark | `0.1.7` Baseline | `0.1.8` Optimized | Delta | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchSseEventParsing` | `1.7 us` (`468 B / 5a`) | `1.4 us` | `-20.3%` | `412.7 MB/s` | `400 B` | `4` |
| `BenchSseStreamAccumulate` | `13.2 us` (`2.6 KB / 23a`) | `11.2 us` | `-15.5%` | `88.2 MB/s` | `1.3 KB` | `19` |
| `BenchChatRequestEncode` | `1.9 us` (`2.3 KB / 3a`) | `1.6 us` | `-14.1%` | `413.7 MB/s` | `1.0 KB` | `2` |
| `BenchChatResponseDecode` | `4.0 us` (`429 B / 8a`) | `3.8 us` | `-5.2%` | `98.2 MB/s` | `455 B` | `8` |

## Development & Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed -v .
```

## License

Apache-2.0
