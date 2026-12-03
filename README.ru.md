# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Русский**

DSH Desktop  Неофициальный настольный клиент для  DeepSeek Harness (dsh)  · macOS / Windows / Linux             中文 | English DSH Desktop упаковывает официально опубликованный [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) в готовое к использованию настольное приложение: **no c

**Последний выпуск:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

Неофициальный настольный клиент для <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop упаковывает официально опубликованный [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) в готовое к использованию настольное приложение: **без командной строки, без ручной настройки Node.js** — скачайте установщик, дважды щёлкните, и приложение всё настроит автоматически и сразу откроет интерфейс.

## Снимки экрана

![Главное окно](assets/main-window.png)

*Главное окно*

![Входящие агента](assets/inbox.png)

*Входящие агента*

![Настройки](assets/settings.png)

*Настройки*

## Установка

- **Автоматическая настройка при первом запуске**: обнаруживает системный Node.js (22.19+ / 24+) → переключается на **встроенную среду выполнения Node.js** → автоматически скачивает только в крайнем случае; затем устанавливает `@deepseek-ai/dsh` и запускает службу, с пошаговым анимированным экраном установки (учитывает системную настройку «уменьшить движение»).
- **Мгновенные последующие запуски**: настройка среды выполняется только один раз; затем появляется лёгкий заставка, и главное окно открывается, как только служба готова.
- **Один экземпляр + самовосстановление**: повторный запуск переводит фокус на существующее окно; служба `dsh web` автоматически перезапускается, если неожиданно завершается; при сбоях запуска предлагается повторить одним щелчком или просмотреть журнал.

## Документация

- [Файл лицензии](LICENSE)

## Участие

Приветствуются обращения и запросы на слияние. См. [CONTRIBUTING.md](CONTRIBUTING.md). Если есть [SECURITY.md](SECURITY.md), сообщайте о проблемах безопасности конфиденциально по описанной там процедуре и соблюдайте [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Лицензия

Этот проект распространяется по лицензии MIT. Подробности см. в файле [LICENSE](LICENSE).
