# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop  Un client de bureau non officiel pour  DeepSeek Harness (dsh)  · macOS / Windows / Linux             中文 | English DSH Desktop empaquette le [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) publié officiellement dans une application de bureau prête à l'emploi : **no c

**Dernière version:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

Un client de bureau non officiel pour <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop emballe le [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) publié officiellement dans une application de bureau prête à l'emploi : **pas de ligne de commande, pas de configuration manuelle de Node.js** — téléchargez l'installeur, double-cliquez, et l'application configure tout automatiquement et vous emmène directement à l'interface.

## Captures d'écran

![Fenêtre principale](assets/main-window.png)

*Fenêtre principale*

![Boîte de l'agent](assets/inbox.png)

*Boîte de l'agent*

![Paramètres](assets/settings.png)

*Paramètres*

## Installation

- **Configuration automatique au premier lancement** : détecte le Node.js du système (22.19+ / 24+) → bascule sur le **runtime Node.js inclus** → télécharge automatiquement seulement en dernier recours ; installe ensuite `@deepseek-ai/dsh` et démarre le service, avec un écran d'installation animé étape par étape (respecte la préférence système « réduire les mouvements »).
- **Lancements suivants instantanés** : la configuration de l'environnement ne s'exécute qu'une fois ; ensuite un écran de démarrage léger apparaît et la fenêtre principale s'ouvre dès que le service est prêt.
- **Instance unique + autorestauration** : un nouveau lancement met le focus sur la fenêtre existante ; le service `dsh web` redémarre automatiquement s'il se termine de façon inattendue ; les échecs de démarrage proposent un nouvel essai en un clic ou l'affichage du journal.

## Documentation

- [Fichier de licence](LICENSE)

## Contribution

Les issues et les pull requests sont les bienvenues. Voir [CONTRIBUTING.md](CONTRIBUTING.md). Si [SECURITY.md](SECURITY.md) existe, signalez les problèmes de sécurité en privé selon ce document, et respectez [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) lorsque vous participez.

## Licence

Ce projet est placé sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour les détails.
