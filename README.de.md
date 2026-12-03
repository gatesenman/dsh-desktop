# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop  Ein inoffizieller Desktop-Client für  DeepSeek Harness (dsh)  · macOS / Windows / Linux             中文 | English DSH Desktop packt das offiziell veröffentlichte [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) in eine einsatzbereite Desktop-App: **no c

**Aktuelle Version:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

Ein inoffizieller Desktop-Client für <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop verpackt das offiziell veröffentlichte [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) in eine einsatzbereite Desktop-App: **keine Befehlszeile, keine manuelle Node.js-Einrichtung** — laden Sie den Installer herunter, doppelklicken Sie, und die App konfiguriert alles automatisch und führt Sie direkt zur Oberfläche.

## Screenshots

![Hauptfenster](assets/main-window.png)

*Hauptfenster*

![Agenten-Posteingang](assets/inbox.png)

*Agenten-Posteingang*

![Einstellungen](assets/settings.png)

*Einstellungen*

## Installation

- **Automatische Einrichtung beim ersten Start**: erkennt das System-Node.js (22.19+ / 24+) → greift auf die **mitgelieferte Node.js-Laufzeit** zurück → lädt automatisch nur als letzten Ausweg herunter; installiert dann `@deepseek-ai/dsh` und startet den Dienst, mit einem schrittweisen animierten Installationsbildschirm (achtet die Systemeinstellung „Bewegung reduzieren“).
- **Sofortige spätere Starts**: die Umgebungseinrichtung läuft nur einmal; danach erscheint ein leichter Startbildschirm und das Hauptfenster öffnet sich, sobald der Dienst bereit ist.
- **Einzelinstanz + Selbstheilung**: ein erneuter Start fokussiert das vorhandene Fenster; der Dienst `dsh web` startet automatisch neu, wenn er unerwartet beendet wird; Startfehler bieten einen Ein-Klick-Wiederholversuch oder die Anzeige des Protokolls.

## Dokumentation

- [Lizenzdatei](LICENSE)

## Mitwirken

Issues und Pull Requests sind willkommen. Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Falls [SECURITY.md](SECURITY.md) vorhanden ist, melden Sie Sicherheitsprobleme vertraulich gemäß dieser Datei, und halten Sie sich beim Mitwirken an [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz. Details stehen in der Datei [LICENSE](LICENSE).
