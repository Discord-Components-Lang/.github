<div align="center">
  <p><strong>Русский</strong> · <a href="https://github.com/Discord-Components-Lang/.github/blob/main/profile/README.md">English</a></p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Discord-Components-Lang/dc-lang-rust/main/.github/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Discord-Components-Lang/dc-lang-rust/main/.github/logo-light.svg">
    <img alt="DC Lang" src="https://raw.githubusercontent.com/Discord-Components-Lang/dc-lang-rust/main/.github/logo-light.svg" width="420">
  </picture>
  <p>Описывайте сообщения и формы Discord в файлах .dc. Меняйте разметку без пересборки бота.</p>
</div>

<div align="center">

[![DC Lang-0.6.0](https://img.shields.io/badge/DC_Lang-0.6.0-5865f2)](https://github.com/Discord-Components-Lang/.github/blob/main/spec/index.ru.md) [![Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-286a92)](https://github.com/Discord-Components-Lang/dc-lang-rust/blob/main/LICENSE)

<a href="#первое-сообщение">Первое сообщение</a> · <a href="#выбор-sdk">Выбор SDK</a> · <a href="#редакторы-и-примеры">Редакторы и примеры</a>
</div>

---

## Первое сообщение

[Откройте редактор](https://dcl.ynovka.ru/), нажмите **+ Новый проект**, задайте имя и выберите **Создать файл**. Назовите файл `Hello` и замените его содержимое.

```dc
message Hello(
    name: String = "Ada"
) {
    text("Hello, $name!")
}
```

Нажмите **Ctrl+Enter**. В превью появится **Hello, Ada!** Замените `Ada` своим именем и скопируйте JSON. Аккаунт и токен бота не нужны.

## Выбор SDK

- [Rust](https://github.com/Discord-Components-Lang/dc-lang-rust/blob/main/README.ru.md) · Передайте структуру Serde в шаблон. В корне репозитория запустите `cargo run --locked --example quickstart`, чтобы увидеть карточку игрока.
- [Python](https://github.com/Discord-Components-Lang/dc-lang-python/blob/main/README.ru.md) · Установите wheel из релиза и вызовите `dc.render`. Для отправки выберите адаптер discord.py, py-cord, disnake, nextcord или hikari.

## Редакторы и примеры

Установите плагин для [VS Code](https://github.com/Discord-Components-Lang/dc-lang-vscode/blob/main/README.ru.md) или [IntelliJ Platform](https://github.com/Discord-Components-Lang/dc-lang-intellij/blob/main/README.ru.md) для автодополнения, диагностики и превью. Можно также [запустить веб-редактор локально](https://github.com/Discord-Components-Lang/dc-lang-web/blob/main/README.ru.md).

Сопоставьте [Welcome.dc](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/templates/Welcome.dc), [входные данные](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/input/Welcome.json) и [JSON для Discord](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/expected/Welcome.json). Задайте `show` значение `false`, чтобы скрыть кнопку Join.

[Навык dc-lang-posts](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/README.ru.md#dc-lang-posts) создаёт и проверяет посты .dc по описанию, готовому тексту или JSON.

[Справочник](https://dcl.ynovka.ru/#docs) · [Примеры](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/README.ru.md) · [Спецификация](https://github.com/Discord-Components-Lang/.github/blob/main/spec/index.ru.md) · [План](https://github.com/Discord-Components-Lang/.github/blob/main/ROADMAP.md) · [Как участвовать](https://github.com/Discord-Components-Lang/.github/blob/main/CONTRIBUTING.md)
