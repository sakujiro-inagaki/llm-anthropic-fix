## Context

This is a greenfield library in `/Users/s-inagaki/dev/llm-anthropic-fix`. The repo currently contains only `.gitignore` and the OpenSpec scaffold — nothing under `src/` yet. The library's job is narrow: implement `llm-fix`'s `LlmProvider` trait for Anthropic's Messages API using `httpc-fix` (HTTP), `ssec-fix` (SSE), `url-fix` (URL build), and `Minilib.Encoding.Json` (JSON).

Immediate consumer is Yaynu, a separate project that depends on `llm-fix` and wants to call Claude models without baking vendor knowledge into its own code. Because Yaynu is the only caller for now, we are intentionally scoping this version to the `Yaynu.LlmAnthropic.*` namespace; a later change will extract it into a standalone library under `LlmAnthropic.*`.

Key upstream references:
- `../llm-fix/src/Llm/`: canonical `LlmProvider` trait, `LlmRequest`, `LlmResponse`, `StreamEvent`, `ContentPart`, `JsonValue`, `LlmError`, etc.
- `../httpc-fix/src/Http/Client.fix`, `Response.fix`: the HTTP client we must feed headers / body to, and streaming-friendly body reader.
- `../ssec-fix/src/Ssec/EventSource.fix`: the SSE consumer whose `SseEvent { event, data, id, retry }` shape we will adapt.
- Anthropic Messages API reference, Streaming API, Tool Use, and errors pages (URLs in the proposal).

Fix conventions in play:
- The `LlmProvider` trait returns `IOFail (X, Self)` so providers can maintain mutable-looking state (e.g. an HTTP client with a keep-alive pool) under Fix's pure semantics. We mirror that shape.
- `JsonValue` in `llm-fix` is the public cross-provider JSON type. Callers should never have to import `Minilib.Encoding.Json` directly.
- Reference counting + functional updates mean there is no real cost to "always rebuild the struct with the new field" — so `with_*` builders are fine.

## Goals / Non-Goals

**Goals:**

- Implement `send`, `stream_send`, and `capabilities` for `AnthropicProvider` against Anthropic `/v1/messages`.
- Round-trip all `LlmRequest` / `LlmResponse` shapes used by `llm-fix`: text, images, tool_use, tool_result, system prompts.
- Support prompt caching via `anthropic-beta` header and surface `cache_read_input_tokens` / `cache_creation_input_tokens` in the returned `Usage`.
- Keep the provider type cheap to clone and re-use: one `HttpClient` inside carries the keep-alive pool.
- Keep every JSON-handling function pure (no IO) so they are easy to unit-test with fixture strings.
- Isolate Minilib JSON handling to a single internal module (`JsonBridge`) so the rest of the code works in the `llm-fix` vocabulary.
- Guard live tests behind `LLM_ANTHROPIC_FIX_LIVE_TESTS=1` and use `claude-haiku-4-5` with `max_tokens = 20` to keep the billing footprint trivial.

**Non-Goals:**

- **Standalone library packaging.** This release lives under `Yaynu.LlmAnthropic.*`. Extraction happens in a later change.
- **Non-Messages Anthropic endpoints.** No `/v1/complete` (legacy), `/v1/messages/count_tokens`, `/v1/messages/batches`, or Files API support in v0.1.
- **Multi-provider routing.** This library is Anthropic-only. Provider selection is `llm-fix`'s concern.
- **Retries and backoff.** We surface `rate_limited` with `retry_after_ms` and let the caller decide. Built-in retries are out of scope.
- **Model catalog / pricing metadata.** `capabilities` returns a static envelope; we don't query Anthropic's model list.
- **Message-streaming-v2 (interim / beta variants).** We target the stable SSE shape documented at the streaming reference. Beta shapes are pass-through via `beta_features` only.

## Decisions

### D1. Boxed struct, trait implementation threaded through return tuples

**Decision:** `AnthropicProvider` is declared `box struct` and `send` / `stream_send` return `IOFail (X, AnthropicProvider)` per the `llm-fix` trait contract.

**Rationale:** `box` so that the `HttpClient` (which itself owns socket pool state) is shared by reference across trait-method calls rather than deep-copied each time. The tuple-returning shape matches how other `llm-fix` providers (and the trait) are designed; it lets us keep the HTTP pool alive across successive calls without cheating with unsafe globals.

**Alternatives considered:** `unbox struct` — simpler layout but every `send` would copy the pool handle, losing keep-alive. Rejected.

### D2. Four internal modules: `Provider`, `Convert`, `JsonBridge`, `Stream`

**Decision:** Split the code into:
- `src/Yaynu/LlmAnthropic.fix` — public façade: re-exports `AnthropicProvider`, `make`, `with_*`, and binds the trait impl.
- `src/Yaynu/LlmAnthropic/Provider.fix` — the struct, the builder, `send`, `stream_send`, `capabilities`, HTTP header assembly.
- `src/Yaynu/LlmAnthropic/Convert.fix` — pure `LlmRequest`→JSON string, JSON string→`LlmResponse`, JSON string→`LlmError`.
- `src/Yaynu/LlmAnthropic/JsonBridge.fix` — pure Minilib `Json` ↔ `llm-fix JsonValue` conversions.
- `src/Yaynu/LlmAnthropic/Stream.fix` — pure SSE event → `StreamEvent` with a tiny accumulator for `message_delta` state.

**Rationale:** We want maximum testable surface as pure functions. The IO-bearing code is confined to `Provider.fix`; everything else is a unit-testable pipeline of `String` / `Json` / `LlmX`. Splitting `Stream` out of `Convert` is a concession to the fact that streaming has state (the `message_delta` accumulator) that the sync path does not.

**Alternatives considered:** Flat `LlmAnthropic.fix` — initially smaller but bloats fast and makes JsonBridge hard to reuse if we ever add OpenAI/Gemini adapters. Rejected.

### D3. `JsonBridge` is internal to this library (not its own package)

**Decision:** Ship `JsonBridge` as a submodule of this library for v0.1, not as a separate `llm-jsonbridge-fix` package. Treat it as extraction-ready: pure, small, no dependencies beyond `Minilib.Encoding.Json` and `llm-fix`.

**Rationale:** No other adapter exists yet. Premature packaging costs us a release cycle and a repo without buying anything. The moment a second adapter (OpenAI/Gemini) needs the same conversions, lift it.

**Alternatives considered:** Stand up a `llm-jsonbridge-fix` repo now. Rejected as YAGNI.

### D4. First-class Minilib.Encoding.Json dependency, despite project convention

**Decision:** Depend on `minilib-json` from `pt9999/fixlang-minilib-json` and use `Minilib.Encoding.Json::Json` as the on-the-wire representation. Keep the dependency confined to `JsonBridge` and the small amount of assembly logic in `Convert`.

**Rationale:** `llm-fix` already defines `JsonValue` as its public type but does not provide a parser/serializer. Writing a JSON parser from scratch is out of scope for this change. `minilib-json` is widely used, has an AST (`Json`) that matches the shape we need, and `llm-fix`'s own contributors have indicated Minilib in this narrow role is acceptable.

**Alternatives considered:** (a) Ship a hand-rolled JSON parser; (b) generate JSON via string concatenation and parse via regex. Both rejected: (a) is huge scope creep, (b) is unsafe around strings with quotes / escapes.

### D5. `stream_send` uses `ssec-fix`'s `EventSource` rather than raw chunk reading

**Decision:** Build the SSE iterator by feeding `httpc-fix`'s chunked response reader into `ssec-fix`'s `EventSource`, then mapping each `SseEvent` through our `Stream::parse_event`.

**Rationale:** SSE has subtle rules (multi-line `data:` coalescing, comment lines starting with `:`, `event:` name dispatch, `retry:` parsing). `ssec-fix` already handles these. Re-implementing them would be bug-bait and duplicated code.

**Alternatives considered:** Parse SSE inline — rejected for the reason above.

### D6. `message_delta` is buffered, not yielded

**Decision:** The streaming iterator does not emit a `StreamEvent` for Anthropic's `message_delta` SSE events. Instead it holds the most recent `stop_reason`/`stop_sequence`/`usage` in a small accumulator and materializes them into the `MessageStopEvent` that comes out of the subsequent `message_stop`.

**Rationale:** `llm-fix`'s `StreamEvent` does not model a "partial message metadata" event. Anthropic's final usage counts arrive in `message_delta`, but callers expect to read them from `message_stop`. Buffering keeps the semantic contract: "`message_stop` gives you everything you need at stream end."

**Alternatives considered:** Add a new `StreamEvent::message_delta` variant — requires an upstream change to `llm-fix`, rejected for scope. Emit a `ping` carrying the data — semantically wrong, rejected.

### D7. Force `stream` field regardless of caller intent

**Decision:** In `send`, unconditionally set `"stream": false` in the emitted JSON. In `stream_send`, unconditionally set `"stream": true`. Do not honor a caller-provided `stream` field in the request.

**Rationale:** The caller already chose stream vs. non-stream by picking the method. Letting request-level `stream` disagree with the method would silently break one of the two (you'd get SSE bytes back from `send`, or a single JSON blob from `stream_send`).

**Alternatives considered:** Error when caller specifies a conflicting `stream`. Rejected — simpler is better, and `LlmRequest` in `llm-fix` may not even carry a `stream` field.

### D8. Error mapping prefers body.error.type, falls back to status

**Decision:** `parse_error(status, body)` first tries to parse `body` as `{"type":"error","error":{"type":"...","message":"..."}}`. If that succeeds, it maps `error.type` to `LlmError` per the table in the `anthropic-messages-sync` spec. If parsing fails, it maps by HTTP status class: 401/403 → `authentication`, 404 → `model_not_found`, 429 → `rate_limited`, 5xx → `server_error`, anything else → `invalid_request` carrying the status and body.

**Rationale:** Anthropic's error JSON is authoritative when present. A 500 from an upstream proxy (HTML body) still needs to become something useful.

**Alternatives considered:** Always trust status, ignore body. Rejected — loses the `context_length_exceeded` signal which is embedded in the message, not the status.

### D9. No built-in retry

**Decision:** `send` surfaces `LlmError::rate_limited(RateLimitInfo { retry_after_ms })` via `IOFail` and returns. No library-level retry loop.

**Rationale:** The `llm-fix` trait is the right layer to unify retry policy across providers (so retry logic lives once, not once per adapter). Hard-coding a policy here conflicts with that.

**Alternatives considered:** Retry once with exponential backoff. Rejected.

### D10. 16 MiB body cap for non-streaming responses

**Decision:** `send` passes `max_bytes = 16 * 1024 * 1024` to `read_body_to_end`. Exceeding the cap becomes an `LlmError::server_error` with a "response too large" message.

**Rationale:** Anthropic responses for `max_tokens = 4096` are typically a few hundred KB at most; 16 MiB is comfortable headroom and still bounds memory. The streaming path does not need a body cap because it yields incrementally.

**Alternatives considered:** Unbounded. Rejected for defensive reasons (DoS via a misbehaving proxy).

### D11. Namespace `Yaynu.LlmAnthropic.*` for v0.1 only

**Decision:** All modules sit under `Yaynu/LlmAnthropic/`. The public façade is imported as `Yaynu.LlmAnthropic`.

**Rationale:** Initial consumer is Yaynu; we avoid publishing a separate top-level identity before we know the API is stable. A future change will do the one-time rename to `LlmAnthropic.*` when we extract.

**Alternatives considered:** Start at `LlmAnthropic.*` and let Yaynu re-export. Rejected as premature — a public namespace commitment is harder to take back.

### D12. Live tests gated by `LLM_ANTHROPIC_FIX_LIVE_TESTS=1` and cheap by construction

**Decision:** Any test that hits the real API wraps its body in a check that reads `LLM_ANTHROPIC_FIX_LIVE_TESTS` (unset or non-`"1"` → skip). Live tests use `claude-haiku-4-5` with `max_tokens = 20`. The README documents approximate per-run cost and which env vars are required.

**Rationale:** Running `fix test` on CI / by default must not burn money. Gating by env var is the standard idiom used by sibling projects.

**Alternatives considered:** Separate test binary. Rejected — needless infrastructure for a binary skip check.

## Risks / Trade-offs

- **Risk: Anthropic changes SSE event shape.** → Mitigation: pure `Stream::parse_event` takes `(event_name, data_json)` as arguments; adding a new event type is a one-function edit with unit tests. Unknown events degrade to `ping`/`error` rather than crashing the iterator (per spec).
- **Risk: Minilib API changes across versions.** → Mitigation: pin `minilib-json` to a tested version in `fixproj.toml`; confine Minilib usage to `JsonBridge.fix` so a bump is a one-file change.
- **Risk: `llm-fix`'s `JsonValue` representation diverges from what we assume (e.g. numbers stored as strings, or object keys stored case-insensitively).** → Mitigation: read `../llm-fix/src/Llm/` before writing `JsonBridge` in the implementation phase; codify the assumptions in `JsonBridge` unit tests (round-trip on every variant).
- **Risk: keep-alive pool semantics from `httpc-fix` don't survive being threaded through `IOFail (..., AnthropicProvider)` returns.** → Mitigation: verify by running two `send` calls in one process under `LLM_ANTHROPIC_FIX_LIVE_TESTS=1` and checking that the second call is faster (TLS reuse) — spec'd as a live-test case; if broken, fall back to constructing a fresh `HttpClient` per call and document the perf hit.
- **Risk: large tool-use responses with deeply nested `input` blow past default parse limits in Minilib.** → Mitigation: unit-test with a nested-object fixture; if Minilib has a depth knob we expose it via a future builder; for now, treat it as out of scope for v0.1.
- **Risk: `message_delta` accumulation makes the stream iterator stateful; if a caller restarts iteration partway through they get inconsistent state.** → Mitigation: the `DynIterator` is documented as single-pass (consistent with `llm-fix`'s expectations). Not a supported use case.
- **Trade-off: no retry → caller UX is worse out of the box.** Accepted — this is the right layer for it to live at (the `llm-fix` trait or the Yaynu policy layer).
- **Trade-off: buffering `message_delta` → a careless caller may assume `usage` is stable throughout the stream rather than only at `message_stop`.** Mitigated via README documentation and by the fact that `StreamEvent` variants before `message_stop` don't carry usage at all.

## Migration Plan

Not applicable in the usual deployment sense — there is no prior version to migrate from. The implementation ships as a new library.

- **Rollout:** Land all artifacts behind a feature branch, run `fix test` (unit) and `LLM_ANTHROPIC_FIX_LIVE_TESTS=1 fix test` (with a throwaway API key that has a low spend cap), merge.
- **Downstream adoption (Yaynu):** Yaynu adds this repo to its `fixproj.toml`, imports `Yaynu.LlmAnthropic::AnthropicProvider::make`, and replaces any hand-rolled Anthropic call site.
- **Rollback:** Drop the dependency from Yaynu's `fixproj.toml`. No persistent state is written by this library.
- **Future standalone extraction:** Planned as a separate change. That change will (1) move `src/Yaynu/LlmAnthropic/` → `src/LlmAnthropic/`, (2) update imports in Yaynu with a one-line alias, (3) publish the extracted repo.

## Open Questions

- **Q1:** Exact Fix-language field syntax for `JsonValue` variants (`JsonValue::number_v` vs. `JsonValue::Number` vs. pattern-match constructors) depends on the current shape of `../llm-fix/src/Llm/JsonValue.fix`. The spec uses `::xxx_v` based on the project brief; the implementation phase must confirm and adjust fixture strings in tests accordingly. **Resolution plan:** Read that file as step 1 of implementation.
- **Q2:** Does `httpc-fix` v0.2.0's `read_body_to_end` actually accept a `max_bytes` cap, or do we need to buffer a streaming reader ourselves? **Resolution plan:** Verify against `../httpc-fix/src/Http/Response.fix` in step 1 of implementation. Fall back to a manual `Iterator` drain with counter if not.
- **Q3:** Does `ssec-fix`'s `EventSource` expose a constructor that takes an arbitrary byte stream, or only a URL? If URL-only, we need to either (a) replicate its parsing in-house, or (b) contribute a byte-stream constructor upstream. **Resolution plan:** Check `../ssec-fix/src/Ssec/EventSource.fix` in step 1 of implementation. If (b) is required, the streaming work depends on an `ssec-fix` patch first.
- **Q4:** Fix's pattern for environment-variable-gated test skipping (whether `fix test` provides a canonical skip helper, or whether we gate at `main`). **Resolution plan:** Look at existing tests in `llm-fix` / `httpc-fix` during implementation and mirror their idiom.
