# anthropic-messages-stream Specification

## Purpose

Streaming interaction with the Anthropic `/v1/messages` endpoint via Server-Sent Events, implementing the `LlmProvider::stream_send` trait method from `llm-fix` for `AnthropicProvider`.

## Requirements

### Requirement: Streaming send implements the LlmProvider trait

The library SHALL implement `stream_send : LlmRequest -> AnthropicProvider -> IOFail (DynIterator (IOFail StreamEvent), AnthropicProvider)` (the `LlmProvider` trait method from `llm-fix`) for `AnthropicProvider`. `stream_send` MUST POST to `{base_url}/v1/messages` with `accept: text/event-stream`, MUST set the request JSON's `stream` field to `true` even if the caller neglected to, MUST include the same authentication and beta headers as `send`, MUST NOT read the full body eagerly, and MUST return a `DynIterator` that yields one `IOFail StreamEvent` per successfully parsed SSE event until the stream closes. The returned provider tuple element MUST be usable for further calls (the underlying `HttpClient` is kept live via `httpc-fix`'s keep-alive pool).

#### Scenario: Stream yields events in order

- **WHEN** `stream_send` is called and the upstream emits SSE events in the documented Anthropic order (`message_start`, `content_block_start`, `content_block_delta` … `content_block_stop`, `message_delta`, `message_stop`)
- **THEN** the iterator yields the corresponding `StreamEvent` values in the same order, with the final iteration being `message_stop` carrying the accumulated usage and stop_reason, after which the iterator reports completion

#### Scenario: Non-2xx response surfaces as iterator failure

- **WHEN** the upstream returns status 400 or 401 (i.e. the stream never opens)
- **THEN** the first `next` call on the iterator yields an `IOFail` holding the `LlmError` produced by the error-mapping rules, and no further events are yielded

### Requirement: SSE event translation to StreamEvent

The library SHALL translate every Anthropic SSE event whose name is one of the documented values into an `llm-fix StreamEvent`. The mapping MUST be:

| SSE event name | StreamEvent |
|---|---|
| `message_start` | `StreamEvent::message_start(MessageStartEvent { model })` using `message.model` from the event data |
| `content_block_start` (content_block.type = `"text"`) | `StreamEvent::content_block_start(ContentBlockStart::text_block)` |
| `content_block_start` (content_block.type = `"tool_use"`) | `StreamEvent::content_block_start(ContentBlockStart::tool_use_block(ToolUseStart { id, name }))` |
| `content_block_delta` (delta.type = `"text_delta"`) | `StreamEvent::text_delta(delta.text)` |
| `content_block_delta` (delta.type = `"input_json_delta"`) | `StreamEvent::tool_use_input_delta(delta.partial_json)` |
| `content_block_stop` | `StreamEvent::content_block_stop(())` |
| `message_delta` | (internally accumulated, not yielded; see below) |
| `message_stop` | `StreamEvent::message_stop(MessageStopEvent { stop_reason, stop_sequence, usage })` using the most recently accumulated `message_delta` state (defaulting stop_reason to the null/other variant when absent and usage counters to zero) |
| `ping` | `StreamEvent::ping(())` |
| `error` | `StreamEvent::error(error.message)` |

Unknown event names MUST NOT break the stream: the library MUST either skip them or yield them as a benign `ping`/`error` equivalent with a message identifying the unknown event.

#### Scenario: text_delta roundtrip

- **WHEN** the upstream emits SSE `event: content_block_delta` with data `{"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Hel"}}`
- **THEN** the iterator yields `StreamEvent::text_delta("Hel")`

#### Scenario: tool_use block start

- **WHEN** the upstream emits SSE `event: content_block_start` with data `{"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"tu_1","name":"get_weather","input":{}}}`
- **THEN** the iterator yields `StreamEvent::content_block_start(ContentBlockStart::tool_use_block(ToolUseStart { id = "tu_1", name = "get_weather" }))`

#### Scenario: input_json_delta for tool arguments

- **WHEN** the upstream emits SSE `event: content_block_delta` with data `{"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"{\"ci"}}`
- **THEN** the iterator yields `StreamEvent::tool_use_input_delta("{\"ci")`

### Requirement: message_delta accumulation carried to message_stop

The library SHALL accumulate the `stop_reason`, `stop_sequence`, and `usage` carried by `message_delta` events and use those accumulated values when constructing the `MessageStopEvent` yielded for the following `message_stop` event. Accumulation MUST survive multiple `message_delta` events by merging `usage` fields (later non-null values override earlier ones) and taking the latest non-null `stop_reason`/`stop_sequence`. If no `message_delta` is observed before `message_stop`, the yielded `MessageStopEvent` MUST still be emitted with defaults (stop_reason null/other, usage zeroes).

#### Scenario: Stop reason from message_delta surfaces in message_stop

- **WHEN** the upstream emits SSE `event: message_delta` with data `{"type":"message_delta","delta":{"stop_reason":"end_turn","stop_sequence":null},"usage":{"output_tokens":7}}` immediately followed by SSE `event: message_stop` with data `{"type":"message_stop"}`
- **THEN** the iterator yields nothing for `message_delta` directly, then yields `StreamEvent::message_stop(MessageStopEvent { stop_reason = StopReason::end_turn, stop_sequence = None, usage = Usage { ..., output_tokens = 7 } })`

#### Scenario: message_stop without preceding message_delta

- **WHEN** the upstream emits only `message_start` then `message_stop` with no `message_delta` in between
- **THEN** the yielded `MessageStopEvent` carries the null/default `stop_reason`, `stop_sequence = None`, and zero usage counters
