# DC Lang roadmap

Language and package versions advance independently. See the [contract](spec/index.md) and [contribution guide](CONTRIBUTING.md).

| Area | Available | How to verify |
| --- | --- | --- |
| Language 0.6.0 | Components, modules, diagnostics and Discord JSON import | Check the Rust snapshot and compare [five shared cases](https://github.com/Discord-Components-Lang/dc-lang-examples) |
| Rust 0.3.0 | Compiler, Tokio runtime and bot API on crates.io | Run the [quick start](https://github.com/Discord-Components-Lang/dc-lang-rust#quick-start) |
| Python 0.3.0 | [Release wheels](https://github.com/Discord-Components-Lang/dc-lang-python/releases/tag/v0.3.0) and five Discord adapters | Render a greeting and compare offline adapter payloads |
| Editors 0.3.0 | Shared language server for [IntelliJ](https://github.com/Discord-Components-Lang/dc-lang-intellij) and [VS Code](https://github.com/Discord-Components-Lang/dc-lang-vscode) | Check Welcome.dc completion, diagnostics and preview in both plugins |
| [Web](https://dcl.ynovka.ru/) | Local WebAssembly rendering, projects, optional sync and linked previews | Create two files, connect them and export JSON |

## Planned

- A guide to authoring posts and components and expanded language documentation in the web editor.
- Java bindings through Rust FFI. Check JSON parity and resource cleanup on errors before offering an SDK.
