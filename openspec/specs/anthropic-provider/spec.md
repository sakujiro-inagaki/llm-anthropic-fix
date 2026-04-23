# anthropic-provider Specification

## Purpose

The `AnthropicProvider` type, its constructor and builder methods, its `Capabilities` report, and the namespace placement rules for all public symbols in this library.

## Requirements

### Requirement: Provider construction from API key

The library SHALL expose `Yaynu.LlmAnthropic.AnthropicProvider::make : String -> AnthropicProvider` that constructs a provider from an API key alone. The returned provider MUST default `base_url` to `https://api.anthropic.com`, MUST default `api_version` to the latest version string supported by the library (initially `"2023-06-01"`), MUST carry a freshly constructed `HttpClient` from `httpc-fix`, and MUST have an empty `beta_features` array.

#### Scenario: Default values populated from API key

- **WHEN** a caller invokes `AnthropicProvider::make("sk-ant-test")`
- **THEN** `provider.@api_key` equals `"sk-ant-test"`, `provider.@base_url` equals the URL parsed from `https://api.anthropic.com`, `provider.@api_version` equals `"2023-06-01"`, `provider.@beta_features` is an empty array, and `provider.@http_client` is a non-null `HttpClient` instance

### Requirement: Builder methods replace individual fields

The library SHALL expose builder methods `with_base_url : String -> AnthropicProvider -> AnthropicProvider`, `with_api_version : String -> AnthropicProvider -> AnthropicProvider`, `with_http_client : HttpClient -> AnthropicProvider -> AnthropicProvider`, and `with_beta : String -> AnthropicProvider -> AnthropicProvider`. Each MUST return a new `AnthropicProvider` with only the targeted field changed (or, for `with_beta`, the supplied feature name appended to `beta_features`), leaving all other fields identical.

#### Scenario: with_base_url overrides only base_url

- **WHEN** a caller runs `AnthropicProvider::make("k").with_base_url("https://proxy.example.com")`
- **THEN** the resulting provider's `base_url` is parsed from `https://proxy.example.com` and every other field matches the `make("k")` defaults

#### Scenario: with_beta appends without replacing

- **WHEN** a caller runs `AnthropicProvider::make("k").with_beta("prompt-caching-2024-07-31").with_beta("fine-grained-tool-streaming-2025-05-14")`
- **THEN** `beta_features` equals `["prompt-caching-2024-07-31", "fine-grained-tool-streaming-2025-05-14"]` in that order

### Requirement: Capabilities report

The library SHALL provide `capabilities : AnthropicProvider -> Capabilities` (the `LlmProvider` trait method from `llm-fix`) that returns a fixed `Capabilities` value with `supports_streaming = true`, `supports_tools = true`, `supports_images = true`, `supports_system_prompt = true`, `supports_prompt_caching = true`, and `max_context_tokens = Some 200000`.

#### Scenario: Capabilities match the documented Claude envelope

- **WHEN** a caller invokes `provider.capabilities`
- **THEN** every boolean field is `true` and `max_context_tokens` equals `Some 200000`

### Requirement: Namespace placement

All public types and functions introduced by this change MUST live under the `Yaynu.LlmAnthropic` namespace (and submodules thereof). No identifier defined by this library MUST appear at the top-level `LlmAnthropic.*` namespace in the initial release.

#### Scenario: Module paths are Yaynu-prefixed

- **WHEN** a caller imports the provider type
- **THEN** the import path is `Yaynu.LlmAnthropic::AnthropicProvider` (and the trait implementation, builder methods, and internal `JsonBridge` / `Convert` / `Stream` submodules are likewise under `Yaynu.LlmAnthropic.*`)
