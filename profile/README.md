<div align="center">
  <p><a href="https://github.com/Discord-Components-Lang/.github/blob/main/profile/README.ru.md">Русский</a> · <strong>English</strong></p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Discord-Components-Lang/dc-lang-rust/main/.github/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Discord-Components-Lang/dc-lang-rust/main/.github/logo-light.svg">
    <img alt="DC Lang" src="https://raw.githubusercontent.com/Discord-Components-Lang/dc-lang-rust/main/.github/logo-light.svg" width="420">
  </picture>
  <p>Write Discord messages and modals in .dc files. Change layouts without rebuilding your bot.</p>
</div>

<div align="center">

[![DC Lang-0.6.0](https://img.shields.io/badge/DC_Lang-0.6.0-5865f2)](https://github.com/Discord-Components-Lang/.github/blob/main/spec/index.md) [![Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-286a92)](https://github.com/Discord-Components-Lang/dc-lang-rust/blob/main/LICENSE)

<a href="#first-message">First message</a> · <a href="#choose-an-sdk">Choose an SDK</a> · <a href="#editors-and-examples">Editors and examples</a>
</div>

---

## First message

[Open the editor](https://dcl.ynovka.ru/), choose **+ New project**, give it a name and choose **New file**. Name the file `Hello` and replace its contents.

```dc
message Hello(
    name: String = "Ada"
) {
    text("Hello, $name!")
}
```

Press **Ctrl+Enter**. The preview shows **Hello, Ada!** Change `Ada` to your name and copy the JSON. No account or bot token is required.

## Choose an SDK

- [Rust](https://github.com/Discord-Components-Lang/dc-lang-rust) · Pass a Serde struct to a template. Run `cargo run --locked --example quickstart` in the checkout to see a player profile.
- [Python](https://github.com/Discord-Components-Lang/dc-lang-python) · Install a release wheel and call `dc.render`. Use an adapter for discord.py, py-cord, disnake, nextcord or hikari.

## Editors and examples

Install [VS Code](https://github.com/Discord-Components-Lang/dc-lang-vscode) or [IntelliJ Platform](https://github.com/Discord-Components-Lang/dc-lang-intellij) support for completion, diagnostics and live previews. You can also [run the web editor locally](https://github.com/Discord-Components-Lang/dc-lang-web).

Compare [Welcome.dc](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/templates/Welcome.dc) with [its input](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/input/Welcome.json) and [Discord JSON](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/expected/Welcome.json). Set `show` to `false` to hide the Join button.

Use the [dc-lang-posts skill](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/README.md#dc-lang-posts) to turn a brief, finished copy or JSON into a tested .dc post.

[Guide](https://dcl.ynovka.ru/#docs) · [Examples](https://github.com/Discord-Components-Lang/dc-lang-examples) · [Specification](https://github.com/Discord-Components-Lang/.github/blob/main/spec/index.md) · [Roadmap](https://github.com/Discord-Components-Lang/.github/blob/main/ROADMAP.md) · [Contributing](https://github.com/Discord-Components-Lang/.github/blob/main/CONTRIBUTING.md)
