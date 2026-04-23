# anthropic-messages-sync Specification

## Purpose

Non-streaming interaction with the Anthropic `/v1/messages` endpoint, implementing the `LlmProvider::send` trait method from `llm-fix` for `AnthropicProvider`. Covers request encoding, response decoding, and HTTP error mapping.

## Requirements

### Requirement: Non-streaming send implements the LlmProvider trait

The library SHALL implement `send : LlmRequest -> AnthropicProvider -> IOFail (LlmResponse, AnthropicProvider)` (the `LlmProvider` trait method from `llm-fix`) for `AnthropicProvider`. `send` MUST POST to `{base_url}/v1/messages`, MUST include `x-api-key`, `anthropic-version`, and `content-type: application/json` headers, MUST include `anthropic-beta` with the comma-joined `beta_features` when non-empty (and omit it when empty), MUST force the request JSON `stream` field to `false`, MUST read the response body to completion with a cap of at least 16 MiB, MUST parse a 2xx body into `LlmResponse`, MUST map any non-2xx status to an `LlmError` surfaced via `IOFail`, and MUST return the provider value alongside the response so callers can keep using the pooled HTTP client.

#### Scenario: Successful response

- **WHEN** `send` is called with a conversation and the upstream returns status 200 with a valid Anthropic message JSON body
- **THEN** the returned `LlmResponse` reflects the body's `id`, `model`, `content` (as `ContentPart` values), `stop_reason`, and `usage`, and the second tuple element is an `AnthropicProvider` usable for subsequent calls

#### Scenario: Non-2xx responses become LlmError via IOFail

- **WHEN** `send` receives an HTTP 4xx or 5xx response
- **THEN** the `IOFail` is failed with the `LlmError` produced by the error-parsing rules (see `anthropic-messages-sync`'s error requirement), and no `LlmResponse` is constructed

### Requirement: Request encoding from LlmRequest

The library SHALL convert an `LlmRequest` to the Anthropic `/v1/messages` JSON shape. The output JSON MUST set `model` from `LlmRequest::model`, MUST set `max_tokens` from `LlmRequest::max_tokens`, MUST set `messages` from `Conversation::messages`, MUST set `system` from `Conversation::system` only when present (omitted otherwise), MUST include optional fields (`temperature`, `top_p`, `top_k`, `stop_sequences`) only when set on the request, and MUST NOT emit a `system` role message inside `messages`.

`Message::role` of `user` or `assistant` MUST be emitted unchanged. A message whose `role` is `tool` MUST be emitted as a `user` message whose `content` array consists of `{type: "tool_result", ...}` entries derived from that message's `tool_result` content parts.

Each `ContentPart` MUST be emitted as:
- `text(s)` → `{"type":"text","text": s}`
- `image(part)` → `{"type":"image","source":{...}}` with the `source` reflecting the image payload (base64 `{type: "base64", media_type, data}` or URL `{type: "url", url}`)
- `tool_use(tu)` → `{"type":"tool_use","id": tu.id, "name": tu.name, "input": <JSON>}` where `input` is produced by converting `tu.input : JsonValue` into a Minilib `Json` value via `JsonBridge::to_minilib`
- `tool_result(tr)` → `{"type":"tool_result","tool_use_id": tr.tool_use_id, "content": tr.content, "is_error": tr.is_error}` where `is_error` is emitted only when set

#### Scenario: Plain user text request

- **WHEN** the request has `model = "claude-haiku-4-5"`, `max_tokens = 1024`, no `system`, and a single user message with `content = [text("Hello!")]`
- **THEN** the encoded JSON is exactly `{"model":"claude-haiku-4-5","max_tokens":1024,"messages":[{"role":"user","content":[{"type":"text","text":"Hello!"}]}],"stream":false}` (field order not semantically meaningful, but every listed field MUST be present and no extras besides optional fields explicitly set)

#### Scenario: System prompt lifted to top-level

- **WHEN** the request's `Conversation::system` is `Some "You are helpful."`
- **THEN** the encoded JSON contains a top-level `"system":"You are helpful."` field and the `messages` array does not contain any entry with `"role":"system"`

#### Scenario: Tool message collapses to user + tool_result

- **WHEN** the request contains a message with `role = tool` and `content = [tool_result({tool_use_id:"t1",content:"42",is_error: false})]`
- **THEN** the encoded JSON's `messages` array contains an entry `{"role":"user","content":[{"type":"tool_result","tool_use_id":"t1","content":"42","is_error":false}]}` (and no entry with `"role":"tool"`)

### Requirement: Response decoding into LlmResponse

The library SHALL parse an Anthropic `/v1/messages` response body into an `LlmResponse`. `LlmResponse::id`, `model`, and `stop_sequence` MUST come from the corresponding top-level JSON fields. `LlmResponse::stop_reason` MUST be mapped as: `"end_turn"` → `StopReason::end_turn`, `"max_tokens"` → `StopReason::max_tokens`, `"stop_sequence"` → `StopReason::stop_sequence`, `"tool_use"` → `StopReason::tool_use`, any other string → `StopReason::other(s)`, missing/null → `StopReason::other("")` or the equivalent null variant defined by `llm-fix`. `LlmResponse::usage` MUST copy `input_tokens`, `output_tokens`, and the cache counters (`cache_read_input_tokens`, `cache_creation_input_tokens`) when present, defaulting absent cache fields to zero.

Each element of `content` MUST be decoded by `type`:
- `"text"` → `ContentPart::text(text)`
- `"tool_use"` → `ContentPart::tool_use(ToolUse{id, name, input})` where the JSON `input` object is converted via `JsonBridge::from_minilib` into `JsonValue::object_v`
- Unknown `type` values MUST cause `parse_response` to return `Err` with a descriptive `ErrMsg`

#### Scenario: Text-only response

- **WHEN** the body is `{"id":"msg_1","type":"message","role":"assistant","content":[{"type":"text","text":"Hello!"}],"model":"claude-haiku-4-5","stop_reason":"end_turn","stop_sequence":null,"usage":{"input_tokens":5,"output_tokens":3}}`
- **THEN** the parsed `LlmResponse` has `id = "msg_1"`, `model = "claude-haiku-4-5"`, `stop_reason = StopReason::end_turn`, one `text("Hello!")` content part, and `Usage { input_tokens = 5, output_tokens = 3, cache_read = 0, cache_creation = 0 }`

#### Scenario: Tool-use response preserves JsonValue

- **WHEN** the body contains `{"type":"tool_use","id":"tu1","name":"get_weather","input":{"city":"Tokyo","units":"c"}}` in `content`
- **THEN** the parsed `ContentPart::tool_use` holds `ToolUse { id = "tu1", name = "get_weather", input = JsonValue::object_v [("city", JsonValue::string_v "Tokyo"), ("units", JsonValue::string_v "c")] }` (order may follow the source JSON iteration order)

### Requirement: HTTP error mapping to LlmError

The library SHALL map non-2xx responses to `LlmError` variants according to both the HTTP status and the parsed `error.type` in the body. Specifically: `authentication_error` and `permission_error` → `LlmError::authentication`, `not_found_error` → `LlmError::model_not_found`, `invalid_request_error` → `LlmError::invalid_request` (and `context_length_exceeded` when the message contains that substring), `rate_limit_error` → `LlmError::rate_limited(RateLimitInfo)` populating `retry_after_ms` from the `Retry-After` header if present, `api_error` and `overloaded_error` → `LlmError::server_error`. A 5xx response with an unparseable body MUST produce `LlmError::server_error`. A request-layer failure (e.g. DNS, connection refused) MUST produce `LlmError::network`.

#### Scenario: Rate limit with Retry-After header

- **WHEN** the upstream returns HTTP 429 with body `{"type":"error","error":{"type":"rate_limit_error","message":"slow down"}}` and header `Retry-After: 3`
- **THEN** the produced error is `LlmError::rate_limited(RateLimitInfo { retry_after_ms = Some 3000, message = "slow down" })`

#### Scenario: Invalid API key

- **WHEN** the upstream returns HTTP 401 with body `{"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"}}`
- **THEN** the produced error is `LlmError::authentication` with the message `"invalid x-api-key"`

#### Scenario: Unparseable 5xx body

- **WHEN** the upstream returns HTTP 502 with a body that is not valid JSON (e.g. HTML from an upstream proxy)
- **THEN** the produced error is `LlmError::server_error` carrying a message that includes the HTTP status and a hint that the body could not be parsed
