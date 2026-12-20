# llm

Pure-Lin, zero-dependency OpenAI-compatible LLM HTTP API client for the [Lin](https://github.com/linlang-dev/lin) programming language.

Works out of the box with **OpenAI**, **DeepSeek**, **Ollama**, and any custom OpenAI-compatible gateway (vLLM, LM Studio, OpenRouter, LiteLLM, etc.).

## Features

- **Pure Lin (`[pure]`), Zero External Dependencies**: No `std.ffi`, `@Extern`, or `@Link` in library code. Core models, RFC 8259 JSON codec (with `F64` decimals/exponents and UTF-16 surrogate escapes), error parser, and SSE streaming parser are completely target-independent (even tested on `wasm32-wasi`).
- **Provider Presets & Custom Endpoints**: `ClientConfig.OpenAI`, `ClientConfig.DeepSeek`, `ClientConfig.Ollama`, `ClientConfig.OllamaAt`, and `ClientConfig.Custom` with URL normalization, `organization`, `timeoutMs`, and sanitized `extraHeaders`.
- **Full OpenAI-Compatible Models**:
  - `ChatMessage` (`System`, `User`, `Assistant`, `AssistantToolCalls`, `Tool`)
  - Function / Tool calling (`ToolDef`, `ToolCall`, streaming `ToolCallDelta`)
  - `ChatRequest` (`model`, `messages`, `temperature`, `topP`, `maxTokens`, `stop`, `stream`, `tools`, `responseFormat` including `Text`, `JsonObject`, and `JsonSchema`) & `ChatResponse` (`FirstContent()`, `FirstMessage()`, `FirstToolCalls()`, `FirstFinishReason()`)
  - `EmbeddingRequest` (`Single`, `Batch`, `dimensions`, `encodingFormat`) & `EmbeddingResponse` (`FirstEmbedding()`)
  - `ModelInfo` & `ListModelsResponse` (`ModelIds()`)
  - Structured `LlmError` (`kind`, `status`, `errorType`, `code`, `param`, `message`, `IsRateLimit()`, `IsAuthError()`, `IsRetryable()`)
- **Incremental SSE Streaming Parser & Accumulator**:
  - `SseParser`, `ParseSseLine`, `ParseChatChunk`, `StreamAccumulator`, and `AccumulateStream`
  - Handles arbitrary chunk boundaries, CRLF/LF/CR endings, comments (`: keep-alive`), `data: [DONE]`, `reasoning_content` (e.g. DeepSeek R1), and interleaved parallel tool-call deltas
- **HTTP/1.1 & HTTPS Transport (`@When(BuildTarget.HAS_NET)`)**:
  - `Client.Chat`, `Client.ChatStream`, `Client.Embeddings`, and `Client.ListModels`
  - Native `std.net` HTTP/1.1 client with `Content-Length` and RFC 9112 `Transfer-Encoding: chunked` streaming for `http://` endpoints (Ollama, vLLM, local proxies)
  - System TLS via `std.process.Command` (`curl`, zero shell interpolation) for `https://` endpoints

## Installation

```toml
[dependencies]
"lin-community/llm" = "0.1.0"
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
			Println("dims: " + I64ToString(resp.FirstEmbedding().Len()))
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

## Development & Verification

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## License

Apache-2.0
