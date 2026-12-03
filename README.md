# dsh-desktop

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop  An unofficial desktop client for  DeepSeek Harness (dsh)  · macOS / Windows / Linux             Chinese | English DSH Desktop packages the officially published [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) into a ready-to-use desktop app: **no c

**Latest release:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

An unofficial desktop client for <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop packages the officially published [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) into a ready-to-use desktop app: **no command line, no manual Node.js setup** — download the installer, double-click, and the app configures everything automatically and takes you straight to the UI.

## Screenshots

![Main window](assets/main-window.png)

*Main window*

![Agent inbox](assets/inbox.png)

*Agent inbox*

![Settings](assets/settings.png)

*Settings*

## Installation

- **Automatic first-launch setup**: detects system Node.js (22.19+ / 24+) → falls back to the **bundled Node.js runtime** → downloads automatically only as a last resort; then installs `@deepseek-ai/dsh` and starts the service, with a step-by-step animated install screen (respects the system "reduce motion" preference).
- **Instant subsequent launches**: environment setup runs only once; afterwards a lightweight splash appears and the main window opens as soon as the service is ready.
- **Single instance + self-healing**: launching again focuses the existing window; the `dsh web` service auto-restarts if it exits unexpectedly; startup failures offer one-click retry or log viewing.

## Documentation

- [License file](LICENSE)

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues privately as described in [SECURITY.md](SECURITY.md), and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) when participating.

## Security

Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/gatesenman/dsh-desktop/security/advisories/new). Do not open public issues for security reports. See [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT license. See the [LICENSE](LICENSE) file for details.
