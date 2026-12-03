# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop  Un cliente de escritorio no oficial para  DeepSeek Harness (dsh)  · macOS / Windows / Linux             中文 | English DSH Desktop empaqueta el [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) publicado oficialmente en una aplicación de escritorio lista para usar: **no c

**Última versión:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

Un cliente de escritorio no oficial para <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop empaqueta el [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) publicado oficialmente en una aplicación de escritorio lista para usar: **sin línea de comandos, sin configuración manual de Node.js** — descargue el instalador, haga doble clic y la aplicación lo configura todo automáticamente y le lleva directo a la interfaz.

## Capturas de pantalla

![Ventana principal](assets/main-window.png)

*Ventana principal*

![Bandeja del agente](assets/inbox.png)

*Bandeja del agente*

![Ajustes](assets/settings.png)

*Ajustes*

## Instalación

- **Configuración automática en el primer arranque**: detecta el Node.js del sistema (22.19+ / 24+) → recurre al **tiempo de ejecución Node.js incluido** → descarga automáticamente solo como último recurso; luego instala `@deepseek-ai/dsh` y arranca el servicio, con una pantalla de instalación animada paso a paso (respeta la preferencia del sistema de «reducir el movimiento»).
- **Arranques posteriores instantáneos**: la configuración del entorno se ejecuta solo una vez; después aparece una pantalla de bienvenida ligera y la ventana principal se abre en cuanto el servicio está listo.
- **Instancia única + autocorrección**: al arrancar de nuevo se enfoca la ventana existente; el servicio `dsh web` se reinicia automáticamente si sale de forma inesperada; los fallos de arranque ofrecen un reintento de un clic o ver el registro.

## Documentación

- [Archivo de licencia](LICENSE)

## Contribuir

Se aceptan incidencias y solicitudes de incorporación. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Si existe [SECURITY.md](SECURITY.md), informe los problemas de seguridad en privado según ese documento, y siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) al participar.

## Licencia

Este proyecto se publica bajo la licencia MIT. Consulte el archivo [LICENSE](LICENSE) para más detalles.
