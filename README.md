# llm-anthropic-fix

Anthropic Messages API adapter for the [llm-fix](https://github.com/sakujiro-inagaki/llm-fix) provider trait, written in Fix.

This package implements `LlmProvider` for `AnthropicProvider`, covering both the synchronous `send` path and the SSE-based `stream_send` path against `https://api.anthropic.com/v1/messages`. Tool use, prompt caching, and image content are first-class.

## Scope

This release ships under the `Yaynu.LlmAnthropic.*` namespace because the immediate consumer is the Yaynu project. Standalone extraction (a rename to `LlmAnthropic.*` and a separate published library) is planned as a future change once the API has stabilized in real use.

## Dependencies

Pinned in `fixproj.toml`:

- [`llm-fix`](https://github.com/sakujiro-inagaki/llm-fix) — provider-neutral LLM types (`LlmProvider`, `LlmRequest`, `LlmResponse`, `JsonValue`, ...).
- [`httpc-fix`](https://github.com/sakujiro-inagaki/httpc-fix) ≥ 0.2.0 — HTTP/1.1 client with HTTPS, keep-alive, chunked-transfer support.
- [`ssec-fix`](https://github.com/sakujiro-inagaki/ssec-fix) — WHATWG-compliant SSE frame parser (we use `split_frames` / `frame_to_event` directly; the GET-only `EventSource` is bypassed).
- [`url-fix`](https://github.com/sakujiro-inagaki/url-fix) — URL parser and builder.
- [`minilib-json`](https://github.com/pt9999/fixlang-minilib-json) — JSON encoder/decoder. Confined to the internal `JsonBridge` module; consumer code never sees a Minilib type.

## Installation

Add the dependency to your project's `fixproj.toml`. Annotated tags currently need an explicit `rev` pin because `fix deps`'s libgit2 backend trips on annotated tag objects:

```toml
[[dependencies]]
name = "llm-anthropic"
version = "0.1.0"
git = { url = "https://github.com/sakujiro-inagaki/llm-anthropic-fix.git" }
```

Then `fix deps update && fix deps install`.

## Quick start

```fix
module Main;

import Yaynu.Llm;
import Yaynu.Llm.Conversation;
import Yaynu.Llm.Request;
import Yaynu.Llm.Provider;
import Yaynu.LlmAnthropic;
import Yaynu.LlmAnthropic.Provider;

main : IO ();
main = (
    let key = "sk-ant-...";
    let provider = AnthropicProvider::make(key);
    let conv = Conversation::empty.add_user_text("Hello, Claude!");
    let req = LlmRequest::make("claude-haiku-4-5", conv, 256);
    let r = *send(req, provider).to_result;
    match r {
        ok((resp, _provider)) => println(resp.@content.@(0).as_text),
        err(msg) => eprintln("error: " + msg)
    }
);
```

## Streaming

`stream_send` returns a `DynIterator (IOFail StreamEvent)`. Iterate through it and stitch the events together yourself — the adapter performs no buffering of `text_delta` or `tool_use_input_delta` fragments.

```fix
let (iter, _provider) = *stream_send(req, provider);
iter.fold_m((), |ev_fail, _u|
    let ev = *ev_fail;
    match ev {
        text_delta(s) => print(s),
        message_stop(stop) => println("\n[stop_reason=" + stop.@stop_reason.to_debug_string + "]"),
        _ => pure()
    }
);;
```

`message_delta` events are silently consumed; the cumulative `stop_reason` and `usage` they carry are surfaced as part of the `MessageStopEvent` that follows.

## Tool use round trip

```fix
let schema = JsonValue::object_v([
    ("type", JsonValue::string_v("object")),
    ("properties", JsonValue::object_v([
        ("city", JsonValue::object_v([("type", JsonValue::string_v("string"))]))
    ])),
    ("required", JsonValue::array_v([JsonValue::string_v("city")]))
]);
let weather_tool = Tool::make("get_weather", "Look up current weather", schema);

// 1) Initial turn — assistant decides to call the tool.
let req = LlmRequest::make("claude-haiku-4-5", conv, 1024).with_tools([weather_tool]);
let (resp, provider) = *send(req, provider);

// 2) Extract the tool_use, run the tool, build a tool_result.
let tu = resp.@content.to_iter
    .filter(|c| c.is_tool_use).take(1).to_array.@(0).as_tool_use;
let city = tu.@input.get("city").as_some.as_string.as_some;
let result_str = run_my_weather_tool(city);
let conv2 = conv
    .add_assistant_message(Message { role : Role::assistant(), content : resp.@content })
    .add_tool_result(tu.@id, result_str);

// 3) Send the tool_result back; final assistant turn comes out.
let req2 = LlmRequest::make("claude-haiku-4-5", conv2, 1024).with_tools([weather_tool]);
let (final_resp, _provider) = *send(req2, provider);
```

## Supported models

Any Claude model exposed at `/v1/messages`:

- `claude-opus-4-7`
- `claude-sonnet-4-6`
- `claude-haiku-4-5`
- (any other model string Anthropic accepts; the adapter doesn't gatekeep on the wire name)

## Beta features

Enable Anthropic beta headers via `with_beta`:

```fix
let provider = AnthropicProvider::make(key)
    .with_beta("prompt-caching-2024-07-31")
    .with_beta("fine-grained-tool-streaming-2025-05-14");
```

The strings accumulate into the `anthropic-beta` request header (comma-joined) on every call.

## Error handling

`send` and `stream_send` throw via `IOFail` carrying an `LlmError`-shaped string. Use `LlmProvider::send_with_error` (from `llm-fix`) to recover a structured `LlmError` value:

```fix
let r = *LlmProvider::send_with_error(req, provider);
match r {
    ok((resp, _provider)) => use_response(resp),
    err(LlmError::rate_limited(info)) => (
        match info.@retry_after_ms {
            some(ms) => eprintln("rate limited, retry after " + ms.to_string + "ms"),
            none() => eprintln("rate limited; no Retry-After")
        };;
        pure()
    ),
    err(other) => eprintln(other.to_string)
}
```

The adapter does not retry internally — the surrounding `llm-fix` policy layer (or your own caller) owns that decision.

## Live tests

Pure unit tests run with `fix test`. Tests that hit the real Anthropic API are gated:

```bash
LLM_ANTHROPIC_FIX_LIVE_TESTS=1 ANTHROPIC_API_KEY=sk-ant-... fix test
```

Each live test uses `claude-haiku-4-5` with `max_tokens = 20` (or `60` for the tool-use stream test). Per-run cost is well under a US cent at current pricing — but use a key with a low spend cap regardless.

## Namespacing

All public types and helpers live under `Yaynu.LlmAnthropic.*` for v0.1. A future change will rename to top-level `LlmAnthropic.*` when the library is extracted from Yaynu.
