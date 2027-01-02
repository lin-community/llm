# llm Architecture (`v0.1.8`)

## 1. Position in the Lin Ecosystem DAG

`llm` is a **Tier 2 AI / UI / Document** multi-provider LLM HTTP/HTTPS API client built in 100% safe pure Lin (`[pure]`, zero `unsafe`, zero FFI, zero `curl` subprocesses, `Lin >= 0.22.0`), depending solely on pure-Lin `lin-community/tls >= 0.5.0`. It powers higher-level agentic runtimes (`agent`, `arbor` `ai` feature, `showcase/local-ai-desk`).

```text
Agent & Application Layer (agent, arbor --features ai, local-ai-desk)
  └── llm (pure Lin, 0 unsafe, 0 FFI)
        ├── Layer 1 · Models, Errors & RFC 8259 JSON:
        │     src/error.lin (LlmError, LlmErrorKind, ParseErrorResponse),
        │     src/types.lin (ChatRequest/Response, ToolDef/ToolCall, Embedding*, ModelInfo),
        │     src/json.lin, src/json_parser.lin, src/json_stream.lin
        ├── Layer 2 · Provider Codecs & Incremental SSE Streaming (target-independent):
        │     src/codec.lin, src/codec_chat_decode.lin (OpenAI-compatible),
        │     src/providers.lin (Anthropic Messages API),
        │     src/providers_gemini.lin (Google Gemini GenerateContent API),
        │     src/sse.lin, src/stream.lin, src/stream_accumulator.lin, src/stream_feed.lin
        ├── Layer 3 · HTTP/1.1 Wire Codec:
        │     src/http_wire.lin (Content-Length & RFC 9112 chunked transfer decoding)
        └── Layer 4 · Network Transport (@When(BuildTarget.HAS_NET)):
              src/llm.lin (ClientConfig presets, Client facade),
              src/http_client.lin, src/https_curl.lin (pure-Lin tls TLS 1.3 transport),
              src/providers_http.lin
```

## 2. Core Contracts & Data Flow

- **Unified Request/Response & Provider Presets**:
  - `ClientConfig` presets (`OpenAI`, `Anthropic`, `Gemini`, `DeepSeek`, `Ollama`, `OllamaAt`, `Custom`) normalize base URLs, sanitize custom headers via `WithHeader`, configure timeouts (`DEFAULT_TIMEOUT_MS = 60000`), and support custom Root CA bundles (`WithRootCaPem`).
  - `ChatRequest` supports `messages` (`System`/`User`/`Assistant`/`AssistantToolCalls`/`Tool`), `tools` (`ToolDef`), and `responseFormat` (`Text`/`JsonObject`/`JsonSchema`).
- **Incremental SSE Streaming & Accumulation**:
  - `SseParser`, `ParseSseLine`, `ParseChatChunk`, `StreamAccumulator`, and `AccumulateStream` handle arbitrary TCP/TLS read boundaries, CRLF/LF/CR endings, keep-alive comments (`: keep-alive`), `data: [DONE]`, DeepSeek `reasoning_content`, and interleaved parallel `ToolCallDelta` streams.
  - Anthropic (`ParseAnthropicSseEvent`, `AccumulateAnthropicStream`) and Gemini (`AccumulateGeminiStream`, `ValidateGeminiModelName`) codecs share the same target-independent `ChatResponse` output model.
- **Native Pure-Lin TLS 1.3 HTTPS Transport**:
  - Uses `std.net` for `http://` (Ollama, vLLM, local proxies) and pure-Lin `lin-community/tls` (TLS 1.3 + strict X.509 & system/custom Root CA verification) for `https://`, capping response bodies at `DEFAULT_MAX_RESPONSE_BYTES = 16 MiB`.

## 3. Failure Modes & Degradation

| Failure Mode | Handling / Degradation |
| :--- | :--- |
| HTTP 401/403/429/5xx provider error JSON | Parsed into structured `LlmError` (`kind`, `status`, `errorType`, `code`, `param`, `message`) with `IsAuthError()`, `IsRateLimit()`, and `IsRetryable()` helpers for upper-layer retry policies. |
| Header CRLF injection or invalid Gemini model path segment | Sanitized/rejected before writing HTTP wire bytes (`WithHeader`, `ValidateGeminiModelName`). |
| Oversized response or malformed chunked/SSE stream | Bounded by `DEFAULT_MAX_RESPONSE_BYTES` (16 MiB); malformed JSON/SSE frames return `.Err(LlmError)` without panicking. |
| Non-network targets (`wasm32-wasi`) | Core models, JSON/provider codecs, and offline SSE parsers compile cleanly on `wasm32-wasi`; live socket methods stay gated under `BuildTarget.HAS_NET`. |

## 4. Explicit Non-Goals

- **No built-in retry/circuit-breaker loops or token-budget scheduler**: Resilience policies belong to `lin-community/resilience` and orchestration to `lin-community/agent`.
- **No local model weights inference**: Local GGUF/ONNX execution lives in `llama` / `onnxruntime`; `llm` is strictly an HTTP/HTTPS API client.
- **No HTTP/2 multiplexing or WebSocket Realtime API in `v0.1.x`**: Transport uses HTTP/1.1 + SSE over `std.net` / `tls`.
