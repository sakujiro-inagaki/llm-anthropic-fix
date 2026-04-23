# json-bridge Specification

## Purpose

Internal module `Yaynu.LlmAnthropic.JsonBridge` that mediates between `Minilib.Encoding.Json::Json` (used on the wire) and `llm-fix`'s `JsonValue` (used on public API surfaces). Keeps Minilib an implementation detail invisible to callers.

## Requirements

### Requirement: JsonBridge module is internal to the library

The library SHALL provide a module `Yaynu.LlmAnthropic.JsonBridge` that mediates between `Minilib.Encoding.Json::Json` values (used on the wire) and `llm-fix`'s `JsonValue` type (used in public API surfaces like `Tool::input_schema` and `ToolUse::input`). This module MUST be importable from sibling modules inside `Yaynu.LlmAnthropic.*` but MUST NOT be re-exported from the public façade. Clients of the library MUST NOT need to depend on `Minilib.Encoding.Json` directly.

#### Scenario: Public API exposes only JsonValue

- **WHEN** a caller uses the public façade `Yaynu.LlmAnthropic` to build requests and inspect responses
- **THEN** every JSON-like field on the public surface (request tools, tool_use input, etc.) is typed as `llm-fix JsonValue`, and no function exported from the façade returns or accepts a `Minilib.Encoding.Json::Json` value

### Requirement: from_minilib converts every Json variant

`JsonBridge::from_minilib : Json -> JsonValue` SHALL be a total function (no partiality) that maps `Minilib.Encoding.Json::Json` into `llm-fix JsonValue` as follows: null → `JsonValue::null_v`, bool → `JsonValue::bool_v`, number → `JsonValue::number_v` (preserving the numeric representation used by `llm-fix`), string → `JsonValue::string_v`, array → `JsonValue::array_v` of recursively converted elements, object → `JsonValue::object_v` of `(String, JsonValue)` pairs preserving the key iteration order of the source object.

#### Scenario: Primitives convert in kind

- **WHEN** `from_minilib` is applied to each of `Json::null`, `Json::bool true`, `Json::number 42.0`, and `Json::string "hi"`
- **THEN** the results are `JsonValue::null_v`, `JsonValue::bool_v true`, `JsonValue::number_v 42.0`, and `JsonValue::string_v "hi"` respectively

#### Scenario: Nested objects preserved

- **WHEN** `from_minilib` is applied to a Minilib `Json` object `{"a": {"b": [1, true, null]}}`
- **THEN** the result is `JsonValue::object_v [("a", JsonValue::object_v [("b", JsonValue::array_v [JsonValue::number_v 1, JsonValue::bool_v true, JsonValue::null_v])])]`

### Requirement: to_minilib is the inverse of from_minilib for all representable values

`JsonBridge::to_minilib : JsonValue -> Json` SHALL be a total function that converts every `JsonValue` variant to the corresponding Minilib `Json` variant. The composition `to_minilib >> from_minilib` MUST equal the identity for all `JsonValue` values that the library round-trips on the wire (the "representable" set: null, bool, string, number, array, object with all-string keys).

#### Scenario: Round-trip identity on representable values

- **WHEN** `from_minilib(to_minilib(v))` is computed for each of a null, bool, number, string, array, and nested object `JsonValue`
- **THEN** the result equals `v` (structurally, with object key order preserved)

#### Scenario: Object key order preserved

- **WHEN** `to_minilib` is applied to `JsonValue::object_v [("z", JsonValue::number_v 1), ("a", JsonValue::number_v 2)]`
- **THEN** the resulting Minilib `Json` serializes with keys in the order `"z"` then `"a"` (matching input), and feeding that serialization back through `from_minilib` yields the same pair order

### Requirement: parse_to_value and value_to_string provide string JSON helpers

`JsonBridge::parse_to_value : String -> Result ErrMsg JsonValue` SHALL parse a JSON string into a `JsonValue` using Minilib's parser and `from_minilib`. `JsonBridge::value_to_string : JsonValue -> String` SHALL serialize a `JsonValue` to a compact JSON string via `to_minilib` and Minilib's serializer. `parse_to_value(value_to_string(v))` MUST equal `Ok(v)` for every representable `JsonValue`. Invalid JSON input MUST yield `Err` with a descriptive `ErrMsg`.

#### Scenario: Compact serialization then re-parse

- **WHEN** `value_to_string` is applied to `JsonValue::object_v [("k", JsonValue::array_v [JsonValue::number_v 1])]` and the result passed to `parse_to_value`
- **THEN** the parse result is `Ok(JsonValue::object_v [("k", JsonValue::array_v [JsonValue::number_v 1])])`

#### Scenario: Malformed JSON reports Err

- **WHEN** `parse_to_value("{not json")` is evaluated
- **THEN** the result is `Err(e)` for some `e : ErrMsg` whose message mentions a parse failure (the exact wording is delegated to Minilib)
