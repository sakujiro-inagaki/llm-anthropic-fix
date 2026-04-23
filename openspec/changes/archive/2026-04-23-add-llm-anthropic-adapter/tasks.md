## 1. Project scaffolding

- [x] 1.1 Read `../llm-fix/src/Llm/` in full and write down the exact constructor names / field names for `JsonValue`, `LlmRequest`, `Conversation`, `Message`, `ContentPart`, `ToolUse`, `ToolResult`, `Tool`, `LlmResponse`, `StopReason`, `Usage`, `StreamEvent`, `MessageStartEvent`, `MessageStopEvent`, `ContentBlockStart`, `LlmError`, `RateLimitInfo`, `Capabilities`, and the `LlmProvider` trait signature (resolves design Q1).
- [x] 1.2 Read `../httpc-fix/src/Http/Client.fix` and `Response.fix`; confirm `read_body_to_end` accepts a byte cap and note the exact streaming-read API (resolves design Q2). Fall back to manual buffered drain if no cap is available.
- [x] 1.3 Read `../ssec-fix/src/Ssec/EventSource.fix`; confirm whether an `EventSource` can be built from an arbitrary byte stream or only a URL (resolves design Q3). If byte-stream isn't available, surface it here and branch the streaming plan (this may block section 8).
- [x] 1.4 Read `../url-fix/` public API for URL construction and joining so `{base_url}/v1/messages` is built safely.
- [x] 1.5 Look at existing tests in `llm-fix` / `httpc-fix` to mirror their env-var-gated skip idiom for live tests (resolves design Q4).
- [x] 1.6 Write `fixproj.toml` declaring: this package's name (`llm-anthropic-fix`) and version (`0.1.0`); dependencies on `llm-fix`, `httpc-fix` (≥ 0.2.0), `ssec-fix`, `url-fix`, and `minilib-json` (pt9999/fixlang-minilib-json, pinned).
- [x] 1.7 Create the empty module files: `src/Yaynu/LlmAnthropic.fix`, `src/Yaynu/LlmAnthropic/Provider.fix`, `src/Yaynu/LlmAnthropic/Convert.fix`, `src/Yaynu/LlmAnthropic/JsonBridge.fix`, `src/Yaynu/LlmAnthropic/Stream.fix`, and `tests/LlmAnthropicTest.fix`. Verify `fix build` succeeds with empty module skeletons (module declarations only).

## 2. JsonBridge

- [x] 2.1 In `JsonBridge.fix`, implement `from_minilib : Json -> JsonValue` covering every Minilib variant (null, bool, number, string, array, object). Preserve object key order. (Spec: `json-bridge` "from_minilib converts every Json variant".)
- [x] 2.2 Implement `to_minilib : JsonValue -> Json` as the inverse, preserving order. (Spec: `json-bridge` "to_minilib is the inverse of from_minilib".)
- [x] 2.3 Implement `parse_to_value : String -> Result ErrMsg JsonValue` (wrap Minilib's parser then `from_minilib`).
- [x] 2.4 Implement `value_to_string : JsonValue -> String` (call `to_minilib` then Minilib's compact serializer).
- [x] 2.5 Unit tests in `tests/LlmAnthropicTest.fix`: round-trip `from_minilib` ∘ `to_minilib` on null / bool / number / string / array of mixed scalars / nested object with at least 3 levels.
- [x] 2.6 Unit test: `parse_to_value(value_to_string(v))` equals `Ok(v)` for the same fixtures.
- [x] 2.7 Unit test: `parse_to_value("{not json")` returns `Err`.
- [x] 2.8 Unit test: object key order preserved across `to_minilib` (`"z"` before `"a"`).
- [x] 2.9 Run `fix test`; confirm JsonBridge tests pass.

## 3. Provider type & builders

- [x] 3.1 In `Provider.fix`, declare `type AnthropicProvider = box struct { api_key : String, base_url : Url, api_version : String, http_client : HttpClient, beta_features : Array String }`.
- [x] 3.2 Implement `AnthropicProvider::make : String -> AnthropicProvider` with the documented defaults (`base_url = "https://api.anthropic.com"`, `api_version = "2023-06-01"`, fresh `HttpClient`, empty beta). (Spec: `anthropic-provider` "Provider construction from API key".)
- [x] 3.3 Implement `with_base_url`, `with_api_version`, `with_http_client`, `with_beta` builders. `with_beta` appends, doesn't replace. (Spec: `anthropic-provider` "Builder methods replace individual fields".)
- [x] 3.4 Implement `capabilities : AnthropicProvider -> Capabilities` returning the fixed envelope per spec.
- [x] 3.5 Re-export `AnthropicProvider`, `make`, `with_*`, and the trait impl from `src/Yaynu/LlmAnthropic.fix`.
- [x] 3.6 Unit tests: defaults populated from `make`, each `with_*` only touches its field, `with_beta` appends in order, `capabilities` matches spec exactly.

## 4. Request encoding (Convert, sync side)

- [x] 4.1 In `Convert.fix`, implement `request_to_json : LlmRequest -> Bool -> String` where the second arg is the `stream` flag forced by the caller. Output compact JSON.
- [x] 4.2 Encode `model`, `max_tokens`, `stream`, optional `temperature`, `top_p`, `top_k`, `stop_sequences`. (Spec: `anthropic-messages-sync` "Request encoding from LlmRequest".)
- [x] 4.3 Encode `Conversation::system` as top-level `system` when `Some`, omit otherwise. Never emit a `system` role message inside `messages`.
- [x] 4.4 Encode `Message::role` as `"user"` / `"assistant"`. Collapse `role = tool` messages into a synthetic `{"role":"user","content":[tool_result,...]}` entry. (Spec: `anthropic-tool-use` "tool_result messages collapsed into user role".)
- [x] 4.5 Encode each `ContentPart`: text, image (base64 and url sources), tool_use (with `JsonBridge::to_minilib` on `input`), tool_result (with `is_error` only when set).
- [x] 4.6 Encode `Tool`s as a top-level `"tools"` array only when non-empty. Use `JsonBridge::to_minilib` on `input_schema`. (Spec: `anthropic-tool-use` "Tool definitions embedded in requests".)
- [x] 4.7 Unit test: plain user text request produces expected JSON (fixture compare). Spec scenario: "Plain user text request".
- [x] 4.8 Unit test: `Conversation::system = Some "You are helpful."` lifts to top-level `system`. Spec scenario: "System prompt lifted to top-level".
- [x] 4.9 Unit test: tool message with one `tool_result` → synthetic `user` message. Spec scenario: "Tool message collapses to user + tool_result".
- [x] 4.10 Unit test: tool message with two `tool_result` parts coalesces into a single `user` entry with content length 2 in order. Spec scenario: "Multiple tool_results coalesced into one user message".
- [x] 4.11 Unit test: `Tool::input_schema` with a nested object is preserved byte-for-byte. Spec scenario: "Tool schema preserved in request JSON".
- [x] 4.12 Unit test: empty tools array → no `"tools"` key in output. Spec scenario: "No tools means no tools field".
- [x] 4.13 Unit test: image content part (base64 and URL) emits correct `source` block.

## 5. Response decoding & error mapping (Convert, sync side)

- [x] 5.1 Implement `parse_response : String -> Result ErrMsg LlmResponse` using Minilib to parse then `JsonBridge::from_minilib` to build `JsonValue` for `tool_use.input`.
- [x] 5.2 Map `stop_reason` strings to `StopReason` per spec; unknown → `StopReason::other(s)`.
- [x] 5.3 Populate `Usage` with `input_tokens`, `output_tokens`, and cache counters (default 0 when absent).
- [x] 5.4 Return `Err` with a descriptive message for unknown content `type` values.
- [x] 5.5 Unit test: text-only response fixture → expected `LlmResponse`. Spec scenario: "Text-only response".
- [x] 5.6 Unit test: response with a `tool_use` content block preserves `JsonValue::object_v` for `input`. Spec scenarios: "Tool-use response preserves JsonValue", "Non-streaming tool_use decoding".
- [x] 5.7 Unit test: `tool_use` with `"input":{}` decodes to `JsonValue::object_v []`, not null. Spec scenario: "Empty tool_use input".
- [x] 5.8 Unit test: cache counters surfaced in `Usage` when present.
- [x] 5.9 Unit test: each `stop_reason` value (`end_turn`, `max_tokens`, `stop_sequence`, `tool_use`, unknown) maps correctly.
- [x] 5.10 Implement `parse_error : I64 -> String -> (Option String) -> LlmError` where the third argument is the `Retry-After` header value. Prefer `body.error.type` mapping; fall back to HTTP status class. (Spec: `anthropic-messages-sync` "HTTP error mapping to LlmError".)
- [x] 5.11 Map `invalid_request_error` with a message containing `"context_length_exceeded"` to the specialized `LlmError` variant.
- [x] 5.12 Parse `Retry-After: N` into `retry_after_ms = Some (N * 1000)` for 429s; leave `None` when header absent.
- [x] 5.13 Unit tests: rate-limit-with-Retry-After, invalid-API-key 401, unparseable 5xx body, `context_length_exceeded`, each mapped correctly. Spec scenarios in `anthropic-messages-sync`.

## 6. Sync `send` (Provider, IO path)

- [x] 6.1 In `Provider.fix`, implement `send : LlmRequest -> AnthropicProvider -> IOFail (LlmResponse, AnthropicProvider)` (trait method).
- [x] 6.2 Build the POST URL via `url-fix` from `base_url` + `"/v1/messages"`.
- [x] 6.3 Assemble headers: `x-api-key`, `anthropic-version`, `content-type: application/json`, and `anthropic-beta` (comma-joined, only when non-empty).
- [x] 6.4 Call `Convert::request_to_json(req, false)` for the body.
- [x] 6.5 POST via `http_client`; on transport failure, throw `LlmError::network` via `IOFail`.
- [x] 6.6 On 2xx: read body (cap 16 MiB), run `parse_response`, return `(LlmResponse, provider)` via `IOFail::pure`.
- [x] 6.7 On non-2xx: extract `Retry-After` header, read body (cap 16 MiB), run `parse_error`, throw via `IOFail`.
- [x] 6.8 On body-cap overflow: throw `LlmError::server_error` with a "response too large" message.
- [x] 6.9 Thread the provider value through the return tuple so the caller keeps the `HttpClient` pool.

## 7. Live send smoke test

- [x] 7.1 Add a `tests/LlmAnthropicTest.fix` test gated on `LLM_ANTHROPIC_FIX_LIVE_TESTS=1` and `ANTHROPIC_API_KEY`. Skip silently otherwise.
- [x] 7.2 Send a `claude-haiku-4-5` request with a single `"say hi"` user turn, `max_tokens = 20`. Assert `stop_reason != tool_use` and response text contains lowercase `"hi"` or `"hello"`.
- [x] 7.3 Send a second request with the same provider value; observe that the call completes (smoke test for keep-alive, not a strict timing assertion).
- [x] 7.4 Test with an invalid API key → assert `LlmError::authentication` is thrown.
- [x] 7.5 Run `LLM_ANTHROPIC_FIX_LIVE_TESTS=1 ANTHROPIC_API_KEY=... fix test`; confirm green. *(Verified — all three live send tests pass against the real API: text response contains "Hi! 👋", consecutive sends succeed, invalid key surfaces `authentication: invalid x-api-key`.)*

## 8. Streaming parse (Stream module)

- [x] 8.1 In `Stream.fix`, define an internal accumulator record for `message_delta` state (`stop_reason`, `stop_sequence`, `usage`).
- [x] 8.2 Implement `parse_event : String -> String -> Accumulator -> Result ErrMsg (Option StreamEvent, Accumulator)` where the first arg is the SSE event name and the second is the data JSON.
- [x] 8.3 Dispatch each documented event name per the `anthropic-messages-stream` table. `message_delta` returns `(None, updated accumulator)`; everything else returns `(Some event, accumulator)` (with `message_stop` draining the accumulator into `MessageStopEvent`).
- [x] 8.4 For `content_block_delta`, distinguish `text_delta` from `input_json_delta` by `delta.type`.
- [x] 8.5 For `content_block_start`, distinguish text block vs. tool_use block by `content_block.type`.
- [x] 8.6 Unknown event names → `(Some StreamEvent::ping(()), accumulator)` and no error. (Spec: "Unknown event names MUST NOT break the stream".)
- [x] 8.7 Unit tests per scenario in `anthropic-messages-stream`: text_delta roundtrip, tool_use block start, input_json_delta fragment, message_delta → message_stop stop_reason flow, message_stop without preceding message_delta.
- [x] 8.8 Unit test: unknown event name yields ping rather than error.
- [x] 8.9 Unit test: three `content_block_delta` events with `partial_json` fragments are yielded verbatim (no concatenation). Spec scenario: "Fragments yielded verbatim".

## 9. Streaming `stream_send`

- [x] 9.1 In `Provider.fix`, implement `stream_send : LlmRequest -> AnthropicProvider -> IOFail (DynIterator (IOFail StreamEvent), AnthropicProvider)` (trait method).
- [x] 9.2 Build request body via `Convert::request_to_json(req, true)` — force `stream = true` regardless of caller.
- [x] 9.3 Assemble headers as in `send`, plus `accept: text/event-stream`.
- [x] 9.4 POST via `http_client`; on non-2xx initial response, do not open the stream — return an iterator whose first `next` yields `IOFail` carrying the `LlmError` from `parse_error`. *(Implementation note: failing fast at the outer `IOFail` level matches the spec's "throw before opening the stream" intent more directly than a one-shot iterator.)*
- [x] 9.5 On 2xx, wrap the chunked response reader in `ssec-fix`'s `EventSource` (per Q3 outcome in 1.3). If `ssec-fix` lacks byte-stream construction, document the blocker and coordinate an upstream patch before proceeding. *(Resolution: ssec-fix's `EventSource` is GET-only and accepts no byte-stream constructor. We use `Yaynu.Ssec::split_frames` + `frame_to_event` directly against the httpc-fix response body, threading state through an `IORef`. No upstream patch needed for v0.1.)*
- [x] 9.6 Pipe each `SseEvent` through `Stream::parse_event` with the threaded accumulator. Yield `Some` events downstream; silently consume `None`s (message_delta).
- [x] 9.7 End the iterator cleanly at stream close; surface transport errors mid-stream as a yielded `IOFail`.
- [x] 9.8 Return `(DynIterator, provider)`.

## 10. Live streaming test

- [x] 10.1 Gate on `LLM_ANTHROPIC_FIX_LIVE_TESTS=1` + `ANTHROPIC_API_KEY` as in section 7.
- [x] 10.2 Stream a `claude-haiku-4-5` request with `max_tokens = 20`. Collect events; assert (a) at least one `text_delta`, (b) exactly one `message_stop` with usage populated, (c) events arrive in the documented order.
- [x] 10.3 Stream with a tool definition forcing a tool_use turn; assert at least one `content_block_start(tool_use_block)` followed by one or more `tool_use_input_delta` fragments.
- [x] 10.4 Run `LLM_ANTHROPIC_FIX_LIVE_TESTS=1 ANTHROPIC_API_KEY=... fix test`; confirm green. *(Verified — both live stream tests pass: text stream emits a `text_delta`, exactly one `message_stop` with `output_tokens > 0`, first non-ping event is `message_start`; tool stream produces `content_block_start(tool_use_block)` followed by `input_json_delta` fragments.)*

## 11. README & docs

- [x] 11.1 Write `README.md` with scope, dependency list, and installation instructions for `fixproj.toml`.
- [x] 11.2 Include a Quick start code block using `AnthropicProvider::make` and `send`.
- [x] 11.3 Include a streaming example iterating `StreamEvent`s.
- [x] 11.4 Include a tool-use round trip: assistant returns `tool_use` → caller runs the tool → `tool_result` goes back → final assistant turn.
- [x] 11.5 List supported models (`claude-opus-4-7`, `claude-sonnet-4-6`, `claude-haiku-4-5`, etc.) and how to enable beta features via `with_beta`.
- [x] 11.6 Add an error-handling example covering `rate_limited` (reading `retry_after_ms`).
- [x] 11.7 Add a "Live tests" section documenting `LLM_ANTHROPIC_FIX_LIVE_TESTS=1`, required env vars, and approximate per-run cost with `claude-haiku-4-5` at `max_tokens = 20`.
- [x] 11.8 Note the `Yaynu.LlmAnthropic.*` namespacing and that standalone extraction is planned as a future change.

## 12. Completion verification

- [x] 12.1 Run `fix test` (unit only). Confirm green. *(124 PASS / 0 FAIL / 5 SKIP — the SKIPs are the live tests waiting for `LLM_ANTHROPIC_FIX_LIVE_TESTS=1`.)*
- [x] 12.2 Run `LLM_ANTHROPIC_FIX_LIVE_TESTS=1 ANTHROPIC_API_KEY=... fix test`. Confirm green. *(133 PASS / 0 FAIL — the 5 previously-SKIPped live tests all pass against the real Anthropic API.)*
- [x] 12.3 Verify every method of `llm-fix`'s `LlmProvider` trait is implemented on `AnthropicProvider` (`send`, `stream_send`, `capabilities`). *(All three implemented in [src/Yaynu/LlmAnthropic/Provider.fix](src/Yaynu/LlmAnthropic/Provider.fix); compiler confirms via `fix check`.)*
- [x] 12.4 Verify a non-default `base_url`, `api_version`, and a beta feature each survive a round trip: construct a provider with all three overridden, run a fake mock send, inspect the outgoing request URL/headers. *(Covered by `test_provider_overrides_round_trip` in [tests/LlmAnthropicTest.fix](tests/LlmAnthropicTest.fix); inspects `messages_url` + `build_headers` directly.)*
- [x] 12.5 `git status`: ensure only intended files are staged. *(Untracked tree contains only `README.md`, `fixproj.toml`, `fixdeps.lock`, `fixdeps.test.lock`, `openspec/`, `src/`, `tests/`, `.gitignore`. `.fixlang/` deps and `.claude/` are gitignored.)*
