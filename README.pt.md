# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Русский](README.ru.md)

DSH Desktop  Um cliente de ambiente de trabalho não oficial para  DeepSeek Harness (dsh)  · macOS / Windows / Linux             中文 | English O DSH Desktop empacota o [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) publicado oficialmente numa aplicação de ambiente de trabalho pronta a usar: **no c

**Última versão:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

Um cliente de ambiente de trabalho não oficial para <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

O DSH Desktop empacota o [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) publicado oficialmente numa aplicação de ambiente de trabalho pronta a usar: **sem linha de comandos, sem configuração manual do Node.js** — transfira o instalador, faça duplo clique e a aplicação configura tudo automaticamente e leva-o direto à interface.

## Capturas de ecrã

![Janela principal](assets/main-window.png)

*Janela principal*

![Caixa do agente](assets/inbox.png)

*Caixa do agente*

![Definições](assets/settings.png)

*Definições*

## Instalação

- **Configuração automática no primeiro arranque**: deteta o Node.js do sistema (22.19+ / 24+) → recorre ao **tempo de execução Node.js incluído** → transfere automaticamente só em último recurso; depois instala `@deepseek-ai/dsh` e inicia o serviço, com um ecrã de instalação animado passo a passo (respeita a preferência do sistema «reduzir movimento»).
- **Arranques seguintes instantâneos**: a configuração do ambiente corre apenas uma vez; depois aparece um ecrã inicial ligeiro e a janela principal abre assim que o serviço está pronto.
- **Instância única + autocorreção**: ao arrancar de novo foca-se a janela existente; o serviço `dsh web` reinicia automaticamente se sair de forma inesperada; as falhas de arranque oferecem uma nova tentativa com um clique ou a visualização do registo.

## Documentação

- [Ficheiro de licença](LICENSE)

## Contribuir

Issues e pull requests são bem-vindos. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Se existir [SECURITY.md](SECURITY.md), reporte problemas de segurança em privado conforme esse ficheiro, e siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) ao participar.

## Licença

Este projeto é licenciado sob a licença MIT. Consulte o ficheiro [LICENSE](LICENSE) para mais pormenores.
