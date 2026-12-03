# dsh-desktop

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop   DeepSeek Harness (dsh)  的非官方桌面客户端 · macOS / Windows / Linux             中文 | English DSH Desktop 将官方发布的 [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) 打包为开箱即用的桌面应用：**无需命令行、无需自行安装 Node.js**，下载安装包双击打开，应用自动完成全部环境配置并直接进入界面。

**最新发行版:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

<a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> 的非官方桌面客户端 · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop 将官方发布的 [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) 打包为开箱即用的桌面应用：**无需命令行、无需自行安装 Node.js**，下载安装包双击打开，应用自动完成全部环境配置并直接进入界面。

> **技术说明**：应用通过 npm 安装官方公开发布的 `@deepseek-ai/dsh`（官方使用方式为 `npx @deepseek-ai/dsh web`），使用 Electron + electron-builder 打包，内嵌官方 `dsh web` 服务的 Web UI。**未复制或修改任何官方源码**，桌面壳只提供运维、托盘、备份、诊断等外围增强，不改动 Harness 内部的 Agent、会话、插件与权限体系。

## 界面截图

![主窗口](assets/main-window.png)

*主窗口*

![Agent 收件箱](assets/inbox.png)

*Agent 收件箱*

![设置](assets/settings.png)

*设置*

## 安装

从 [Releases](https://github.com/gatesenman/dsh-desktop/releases) 下载对应平台的安装包：

| 平台 | 安装包 | 说明 |
| --- | --- | --- |
| macOS | `.dmg` | x64 / Apple Silicon (arm64) |
| Windows | `.exe` | NSIS 安装程序 |
| Linux | `.AppImage` / `.deb` | x64 |

安装包内置 Node.js 运行时，弱网 / 离线环境同样可完成首次安装。

## 相关文档

- [许可证文件](LICENSE)

## 贡献

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全

请通过 [GitHub Security Advisories](https://github.com/gatesenman/dsh-desktop/security/advisories/new) 私下报告安全漏洞，不要在公开 Issue 中报告。详见 [SECURITY.md](SECURITY.md)。

## 许可证

本项目使用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。
