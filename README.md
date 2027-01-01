<div align="center">
  <p><a href="README.ru.md">Русский</a> · <strong>English</strong></p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="DC Lang" src="assets/logo-light.svg" width="420">
  </picture>
  <p>Organization repository · Language contract, profile and shared artwork.</p>
</div>

<div align="center">

[![DC Lang-0.6.0](https://img.shields.io/badge/DC_Lang-0.6.0-5865f2)](spec/index.md) [![Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-286a92)](LICENSE)

<a href="#repository-map">Repository map</a> · <a href="#check-a-change">Check a change</a>
</div>

---

## Repository map

| Path | What to edit |
| --- | --- |
| [profile](profile/README.md) | The [organization overview](https://github.com/Discord-Components-Lang) and its Russian translation |
| [spec](spec/index.md) | Language rules, [grammar](spec/Dc.bnf), [schema](spec/schema.json) and [Discord JSON](spec/JSON.md) |
| [assets](assets) | Light and dark logos and illustrations for the [component reference](spec/REFERENCE.md) |

Use the [dc-lang-posts skill](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/README.md#dc-lang-posts) to turn a brief, finished copy or JSON into a tested .dc post.

## Check a change

[Open the editor](https://dcl.ynovka.ru/) or preview [Welcome.dc](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/templates/Welcome.dc) in IntelliJ with `{"name":"Ada","show":true}`. Expect a greeting and a Join button.

For a contract change, keep `.github`, `dc-lang-examples` and `dc-lang-rust` side by side. From the Rust checkout run `python3 tools/spec.py --check`. Review snapshot differences against the [shared cases](https://github.com/Discord-Components-Lang/dc-lang-examples) before updating them.

[Contributing](CONTRIBUTING.md) · [Roadmap](ROADMAP.md) · [License](LICENSE)
