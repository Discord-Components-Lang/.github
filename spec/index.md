# DC Lang 0.6.0

[Русский](index.ru.md) · [Machine-readable schema](schema.json)

The language version is independent of the crate and editor versions. The version in the schema identifies this contract. Bump the patch for clarifications, minor for compatible additions and major for incompatible changes. Review the shared fixtures and the Rust snapshot with each change.

## Contract

1. [Syntax, types, expressions and control flow](LANGUAGE.md) define UTF-8 source and declaration scope. A module can contain only constants or structures. Explicit imports precede declarations. [Dc.bnf](Dc.bnf) records the IntelliJ parser grammar. Its token patterns alone do not describe the lexer.
2. [Schema](schema.json) defines component type codes, child categories, field order, button and input styles, channel codes and thumbnail sizes. Type zero denotes roots or untyped entries. The internal categories button and text_input are spelled using the ordered style lists, numbered from one. [Parameters](PARAMETERS.md) defines style-specific fields, required arguments and context restrictions. [Catalogue](REFERENCE.md) illustrates the rules.
3. [JSON](JSON.md) defines output fields and limits. Select a named declaration and bind a JSON object by name. Apply defaults in order. Missing required arguments, unknown arguments and invalid values are errors. Preview sample generation is editor-specific. Rendering performs no network requests.

```dc
message Hello(name: String) { text("Hi $name") }
```

With input `{"name":"Ada"}`, the result is `{"flags":32768,"components":[{"type":10,"id":1,"content":"Hi Ada"}]}`. Compare JSON structurally, preserving array order and missing versus null. Validate positive, unique integer IDs on objects with numeric type before ignoring their generated values. Keep custom_id, entity IDs and emoji IDs exact.

## Diagnostics and verification

DC001 denotes lexical errors, DC002 syntax errors, DC003 validation errors and DC004 module resolution errors. The compiler reports the first error with a half-open range in the original file. Positions use zero-based UTF-8 byte offsets, lines, scalar columns and UTF-16 characters. CRLF counts as one newline. EOF ranges are empty.

With sibling checkouts, run `python3 tools/spec.py --check` in dc-lang-rust. It compares all files here, generated Rust tables and the cases from dc-lang-examples. Run `cargo test --workspace --locked` for executable checks. The shared cases cover Welcome, Feedback, Greetings, Modules and [Rewards](Player.dc). The checks do not prove every rule in the prose.
