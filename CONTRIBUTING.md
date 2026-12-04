# Contributing / Внесение изменений

## English

Triangle View is a Composer library for rendering application views. Preserve its public API and the supported PHP and Triangle Engine ranges. Read the [detailed contribution guide](.github/CONTRIBUTING.md) and [Code of Conduct](.github/CODE_OF_CONDUCT.md) before opening a pull request.

Run the checks declared by the package and CI:

```sh
composer validate --strict
composer audit --locked --no-interaction
composer run test
```

The test script checks Engine compatibility. CI also checks PHP syntax. Add regression coverage for behavior changes; use synthetic template data and do not include credentials or customer content. Update the bilingual README if a public contract changes.

## Русский

Triangle View — Composer-библиотека для отображения представлений приложения. Сохраняйте публичный API и поддерживаемые диапазоны PHP и Triangle Engine. Перед pull request прочитайте [подробные правила участия](.github/CONTRIBUTING.md) и [Кодекс поведения](.github/CODE_OF_CONDUCT.md).

Выполните проверки из манифеста и CI:

```sh
composer validate --strict
composer audit --locked --no-interaction
composer run test
```

Тестовый скрипт проверяет совместимость с Engine; CI также проверяет синтаксис PHP. При изменении поведения добавляйте регрессионную проверку; используйте синтетические данные без credentials и пользовательского контента. При изменении публичного контракта обновите README на обоих языках.
