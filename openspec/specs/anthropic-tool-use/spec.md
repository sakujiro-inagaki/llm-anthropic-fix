# anthropic-tool-use Specification

## Purpose

Tool-use semantics across requests, responses, and streams: how `Tool` definitions are embedded in requests, how `tool_use` content is decoded on responses, how streaming tool argument fragments are surfaced, and how `tool_result` messages are collapsed into the Anthropic `user` role.

## Requirements

### Requirement: Tool definitions embedded in requests

When an `LlmRequest` carries one or more `Tool` values, the library SHALL emit a top-level `"tools"` array in the request JSON whose elements are objects with `name`, `description` (when present), and `input_schema`. `Tool::input_schema : JsonValue` MUST be embedded via `JsonBridge::to_minilib` so the schema object is preserved structurally (object → object, nested arrays/objects preserved). The `"tools"` field MUST be omitted entirely when the request carries no tools (not emitted as `null` or `[]`).

#### Scenario: Tool schema preserved in request JSON

- **WHEN** the request includes a `Tool { name = "get_weather", description = Some "Look up weather", input_schema = JsonValue::object_v [("type", JsonValue::string_v "object"), ("properties", JsonValue::object_v [("city", JsonValue::object_v [("type", JsonValue::string_v "string")])])] }`
- **THEN** the encoded request JSON contains `"tools":[{"name":"get_weather","description":"Look up weather","input_schema":{"type":"object","properties":{"city":{"type":"string"}}}}]`

#### Scenario: No tools means no tools field

- **WHEN** the request has an empty tools array
- **THEN** the encoded request JSON does not contain a `"tools"` key at all

### Requirement: tool_use content decoded into ToolUse with JsonValue input

When the Anthropic response contains a `content` element of type `tool_use`, the library SHALL decode it as `ContentPart::tool_use(ToolUse { id, name, input })` where `input` is the result of `JsonBridge::from_minilib` applied to the JSON `input` object. The `input` MUST always be a `JsonValue::object_v` value (empty object if the source is `{}`).

#### Scenario: Non-streaming tool_use decoding

- **WHEN** the body contains `content: [{"type":"tool_use","id":"tu1","name":"get_weather","input":{"city":"Tokyo"}}]`
- **THEN** `LlmResponse::content` contains a `ContentPart::tool_use(ToolUse { id = "tu1", name = "get_weather", input = JsonValue::object_v [("city", JsonValue::string_v "Tokyo")] })`

#### Scenario: Empty tool_use input

- **WHEN** the response's tool_use element has `"input":{}`
- **THEN** the decoded `ToolUse::input` is `JsonValue::object_v []` (an empty object value, not `JsonValue::null_v`)

### Requirement: Streaming tool_use assembly is caller-side

The library SHALL emit per-delta `StreamEvent::tool_use_input_delta(partial_json)` values as raw fragments exactly as received on the wire, without internal buffering or early parsing. It MUST NOT yield a parsed `JsonValue` for a tool call mid-stream; callers are expected to concatenate `partial_json` fragments and parse the final JSON themselves (optionally via `JsonBridge::parse_to_value`).

#### Scenario: Fragments yielded verbatim

- **WHEN** the upstream emits three `content_block_delta` events with `partial_json` fragments `"{\"ci"`, `"ty\":\"Tok"`, `"yo\"}"`
- **THEN** the iterator yields exactly three `StreamEvent::tool_use_input_delta` events carrying those three strings in order, with no concatenation or parsing performed by the library

### Requirement: tool_result messages collapsed into user role

The library SHALL encode a `Message` whose `role` is `tool` as a `{"role":"user","content":[{"type":"tool_result", ...}, ...]}` entry in the Anthropic request JSON. Every `ContentPart::tool_result(tr)` inside that message MUST be emitted as `{"type":"tool_result","tool_use_id": tr.tool_use_id, "content": tr.content, "is_error": tr.is_error}`, with `is_error` omitted when absent on the source value. A single tool message MAY carry multiple `tool_result` parts — they MUST all be placed in the same synthesized `user` entry in order.

#### Scenario: Multiple tool_results coalesced into one user message

- **WHEN** the conversation contains a message with `role = tool` and two `tool_result` content parts (ids `"tu1"` and `"tu2"`)
- **THEN** the encoded `messages` array contains exactly one entry for that message, with `role: "user"` and a `content` array of length 2 whose elements are the two `tool_result` objects in order
