# llm Roadmap

## Current Status (`v0.1.8` — Grade `A`)

- **Toolchain**: Verified on `Lin 0.22.0` (`aarch64-macos`), 100% safe pure Lin (`0 unsafe`, `0 FFI`, pure-Lin `tls >= 0.5.0`).
- **Cross-Target**: Core codecs and SSE streaming verified on `native`, `x86_64-linux`, and `wasm32-wasi`.
- **Benchmarks (`v0.1.8`, `Lin 0.22.0 --opt speed --time 200ms --samples 5`, `aarch64-macos`)**:
  - `BenchSseEventParsing`: `1.4 us` (`-20.3%`, `412.7 MB/s`, `400 B / 4a`)
  - `BenchSseStreamAccumulate`: `11.2 us` (`-15.5%`, `88.2 MB/s`, `1.3 KB / 19a`)
  - `BenchChatRequestEncode`: `1.6 us` (`-14.1%`, `413.7 MB/s`, `1.0 KB / 2a`)
  - `BenchChatResponseDecode`: `3.8 us` (`-5.2%`, `98.2 MB/s`, `455 B / 8a`)

## Evolution Stages & Dependency Prerequisites

| Stage | Target Scope | Dependency Prerequisites |
| :--- | :--- | :--- |
| **Stage 1 (Done · `0.1.x`)** | OpenAI / Anthropic / Gemini / DeepSeek / Ollama presets, tool calling, JSON Schema `ResponseFormat`, embeddings, model listing, incremental SSE streaming, native pure-Lin TLS 1.3 HTTPS transport | `lin-community/tls >= 0.5.0`, `Lin >= 0.22.0` |
| **Stage 2 (Next · `0.2.0`)** | OpenAI Responses API & multimodal image/audio content blocks; persistent HTTP/1.1 keep-alive connection pooling; cancellation token propagation for mid-stream abort | Stable `std.net` / `tls` deadline & keep-alive contracts; `semver-check 0 breaking` on `0.1.x` |
| **Stage 3 (Pre-1.0 · `0.3.x`)** | Batch API & prompt-caching metadata helpers; optional OpenTelemetry GenAI semantic convention hooks | `lin-community/otel` GenAI attributes alignment |

## Quality Tier Exit Criteria (S / A / B / C)

- **Grade C (Prototype)**: OpenAI chat request/response compiles; lacks streaming or multi-provider codecs.
- **Grade B (Usable)**: OpenAI/Anthropic/Gemini codecs, SSE streaming, and loopback HTTPS tests pass; may have unoptimized codecs or missing cross-target checks.
- **Grade A (Current · `0.1.8`)**: `0 unsafe`, `0 FFI`, all non-test `.lin <= 600L`, `fmt`/`check --deny-warnings --include-tests`/`test` (def/`--opt speed`/`--race`) pass, `semver-check 0 breaking`, `publish --dry-run` pass, verified `Lin 0.22.0` benchmarks, Tier 2 four-piece docs complete.
- **Grade S (Flagship Target)**: All Grade A criteria plus >=60s concurrent SSE streaming + malformed chunked/SSE/429/TLS fault-injection loopback stress soak with 0 errors/panics/leaks and bounded peak RSS.
