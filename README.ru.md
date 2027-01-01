<div align="center">
  <p><strong>Русский</strong> · <a href="README.md">English</a></p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="DC Lang" src="assets/logo-light.svg" width="420">
  </picture>
  <p>Репозиторий организации · Спецификация, профиль и общая графика.</p>
</div>

<div align="center">

[![DC Lang-0.6.0](https://img.shields.io/badge/DC_Lang-0.6.0-5865f2)](spec/index.ru.md) [![Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-286a92)](LICENSE)

<a href="#карта-репозитория">Карта репозитория</a> · <a href="#проверка-изменений">Проверка изменений</a>
</div>

---

## Карта репозитория

| Путь | Что здесь менять |
| --- | --- |
| [profile](profile/README.ru.md) | [Профиль организации](https://github.com/Discord-Components-Lang) и его перевод |
| [spec](spec/index.ru.md) | Правила языка, [грамматика](spec/Dc.bnf), [схема](spec/schema.json) и [JSON для Discord](spec/JSON.md) |
| [assets](assets) | Логотипы для двух тем и иллюстрации для [справочника компонентов](spec/REFERENCE.md) |

[Навык dc-lang-posts](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/README.ru.md#dc-lang-posts) создаёт и проверяет посты .dc по описанию, готовому тексту или JSON.

## Проверка изменений

[Откройте редактор](https://dcl.ynovka.ru/) или проверьте [Welcome.dc](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/templates/Welcome.dc) в IntelliJ с аргументами `{"name":"Ada","show":true}`. Должны появиться приветствие и кнопка Join.

При изменении спецификации разместите `.github`, `dc-lang-examples` и `dc-lang-rust` рядом. В каталоге Rust выполните `python3 tools/spec.py --check`. Перед обновлением снимков сверьте различия с [общими примерами](https://github.com/Discord-Components-Lang/dc-lang-examples/blob/main/README.ru.md).

[Как участвовать](CONTRIBUTING.md) · [План](ROADMAP.md) · [Лицензия](LICENSE)
