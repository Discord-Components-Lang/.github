# Working across repositories

Start from main in the affected repository. Keep one reviewable change per branch. Describe the behavior, include reproduction steps and list the checks you ran. Cross-reference related changes by repository and commit.

- For syntax or JSON changes update the [specification](spec/index.md), add a template, input and expected output in dc-lang-examples, then test each affected implementation. Review generated JSON before accepting it.
- Run Rust tests with all features and without default features. Run `./gradlew check buildPlugin` for IntelliJ. Keep planned features marked as planned until runnable.
- Keep README.md and README.ru.md in sync. Copy the two SVGs from assets when updating the wordmark. Keep third-party attribution with its assets.
- Use synthetic data. Exclude credentials, local settings, build output and caches. Report sensitive bugs privately to maintainers before sharing reproductions.

## Verify across projects

Keep the specification checkout named `.github` alongside dc-lang-rust and dc-lang-examples. Run `python3 tools/spec.py --check` from Rust. For intentional changes use `--sync` there and review spec.lock, generated tables and shared cases. Run `cargo test --locked --workspace --all-features` and repeat with `--no-default-features` instead of `--all-features`.

Run both [example runners](https://github.com/Discord-Components-Lang/dc-lang-examples). Check the Rust revision pinned by each consumer before testing. For VS Code run `npm ci` and `npm test` with the language server built as described in the [extension guide](https://github.com/Discord-Components-Lang/dc-lang-vscode). For the web editor follow the [browser checks](https://github.com/Discord-Components-Lang/dc-lang-web#verify). Check links in both languages and both logo variants on a narrow screen.
