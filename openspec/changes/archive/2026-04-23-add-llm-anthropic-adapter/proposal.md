## Why

Yaynu needs to drive Claude models (`claude-opus-4-7`, `claude-sonnet-4-6`, `claude-haiku-4-5`, …) through the provider-neutral `LlmProvider` trait in `llm-fix`, but no adapter exists yet. Without this change Yaynu has to hand-roll Anthropic HTTP calls and SSE parsing in the main codebase, coupling it to vendor details it was designed to avoid.

This library is initially scoped to Yaynu (under the `Yaynu.LlmAnthropic` namespace) with standalone extraction deferred to a later version.

## What Changes

- Add `Yaynu.LlmAnthropic.AnthropicProvider`: a boxed struct holding api key, base url, api version, beta flags, and an `HttpClient` from `httpc-fix`, plus a builder API (`make`, `with_base_url`, `with_api_version`, `with_http_client`, `with_beta`).
- Implement `llm-fix`'s `LlmProvider` trait for `AnthropicProvider`: `send`, `stream_send`, `capabilities`.
- Add non-streaming request/response handling: encode `LlmRequest` → Anthropic `/v1/messages` JSON; POST via `httpc-fix`; parse response JSON into `LlmResponse`; map 4xx/5xx bodies to `LlmError`.
- Add streaming handling via `ssec-fix`: POST with `stream: true` + `accept: text/event-stream`, translate Anthropic SSE events (`message_start`, `content_block_start`/`_delta`/`_stop`, `message_delta`, `message_stop`, `ping`, `error`) into `DynIterator (IOFail StreamEvent)`, accumulating `message_delta` usage/stop_reason into the following `message_stop`.
- Support tool use end-to-end: encode `Tool::input_schema` and `ToolUse::input` (both `JsonValue`) into request JSON, collapse `role: tool` messages into Anthropic's `user` + `tool_result` shape, and decode `tool_use` content blocks back into `JsonValue::object_v` in responses.
- Support prompt caching via `beta_features` (e.g. `prompt-caching-2024-07-31`) carried in the `anthropic-beta` header, and surface `cache_read_input_tokens` / `cache_creation_input_tokens` in `Usage`.
- Add an internal `JsonBridge` module for `Minilib.Encoding.Json::Json` ↔ `llm-fix JsonValue` conversion and JSON (de)serialization helpers, plus `ErrorMapping` for Anthropic `error.type` + HTTP status → `LlmError`.
- Add unit tests for every pure conversion function and opt-in live tests guarded by `LLM_ANTHROPIC_FIX_LIVE_TESTS=1` hitting `claude-haiku-4-5` with tight `max_tokens`.
- Declare dependencies in `fixproj.toml`: `httpc-fix` (≥ 0.2.0), `ssec-fix`, `url-fix`, `llm-fix`, and `minilib-json` (the sole exception to "no Minilib in runtime code", scoped to JSON (de)serialization).
- Ship a `README.md` with quick start, streaming example, tool-use round trip, supported models, beta feature usage, error handling guidance, and live-test cost notes.

## Capabilities

### New Capabilities

- `anthropic-provider`: The `Yaynu.LlmAnthropic.AnthropicProvider` boxed struct, its builder (`make`, `with_*`), and the `capabilities : AnthropicProvider -> Capabilities` report (streaming / tools / images / system / caching / 200 000 ctx).
- `anthropic-messages-sync`: The non-streaming `send` flow: request JSON construction from `LlmRequest`, POST to `/v1/messages`, response JSON → `LlmResponse`, and error-status → `LlmError` via `IOFail`.
- `anthropic-messages-stream`: The `stream_send` flow: request JSON construction with `stream: true`, SSE consumption via `ssec-fix`, event dispatch to `StreamEvent` including `message_delta` accumulation.
- `anthropic-tool-use`: Tool definitions (`Tool::input_schema`) in requests, assistant `tool_use` content blocks in responses, and `tool_result` encoding from `role: tool` messages. Applies to both sync and stream flows.
- `json-bridge`: Internal `Yaynu.LlmAnthropic.JsonBridge` module: `from_minilib`, `to_minilib`, `parse_to_value`, `value_to_string` between `Minilib.Encoding.Json::Json` and `llm-fix JsonValue`.

### Modified Capabilities

<!-- None. This change creates a new library with no pre-existing specs. -->

## Impact

- **New modules** under `src/Yaynu/LlmAnthropic/`: `Provider.fix`, `Convert.fix`, `JsonBridge.fix`, `Stream.fix`, plus a public façade `src/Yaynu/LlmAnthropic.fix`. Tests in `tests/LlmAnthropicTest.fix`.
- **Namespace**: All code lives under `Yaynu.LlmAnthropic.*` for the initial release; a future change may rename to `LlmAnthropic.*` when the library is extracted.
- **New dependencies** in `fixproj.toml`: `httpc-fix`, `ssec-fix`, `url-fix`, `llm-fix`, and `minilib-json` (first Minilib dependency — limited strictly to JSON handling).
- **Runtime**: Outbound HTTPS to `api.anthropic.com`; no changes to existing systems (this is a greenfield library).
- **Billing**: Live tests call the real API. Gated behind `LLM_ANTHROPIC_FIX_LIVE_TESTS=1` with capped `max_tokens`; cost notes go in the README.
- **Downstream**: Yaynu can drop any hand-rolled Anthropic client and depend on this package via `llm-fix`'s `LlmProvider` trait.
