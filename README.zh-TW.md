# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop   DeepSeek Harness (dsh)  的非官方桌面客戶端 · macOS / Windows / Linux             中文 | English DSH Desktop 將官方發布的 [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) 打包爲開箱即用的桌面應用：**無需命令行、無需自行安裝 Node.js**，下載安裝包雙擊打開，應用自動完成全部環境配置並直接進入介面。

**最新發行版:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

<a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> 的非官方桌面客戶端 · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop 將官方發布的 [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) 打包爲開箱即用的桌面應用：**無需命令行、無需自行安裝 Node.js**，下載安裝包雙擊打開，應用自動完成全部環境配置並直接進入介面。

> **技術說明**：應用通過 npm 安裝官方公開發布的 `@deepseek-ai/dsh`（官方使用方式爲 `npx @deepseek-ai/dsh web`），使用 Electron + electron-builder 打包，內嵌官方 `dsh web` 服務的 Web UI。**未複製或修改任何官方源碼**，桌面殼只提供運維、託盤、備份、診斷等外圍增強，不改動 Harness 內部的 Agent、會話、插件與權限體系。

## 介面截圖

![主窗口](assets/main-window.png)

*主窗口*

![Agent 收件箱](assets/inbox.png)

*Agent 收件箱*

![設置](assets/settings.png)

*設置*

## 安裝

從 [Releases](https://github.com/gatesenman/dsh-desktop/releases) 下載對應平臺的安裝包：

| 平臺 | 安裝包 | 說明 |
| --- | --- | --- |
| macOS | `.dmg` | x64 / Apple Silicon (arm64) |
| Windows | `.exe` | NSIS 安裝程序 |
| Linux | `.AppImage` / `.deb` | x64 |

安裝包內建 Node.js 運行時，弱網 / 離線環境同樣可完成首次安裝。

## 相關文件

- [許可證文件](LICENSE)

## 貢獻

歡迎透過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下回報。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全性

請透過 [GitHub Security Advisories](https://github.com/gatesenman/dsh-desktop/security/advisories/new) 私下回報安全漏洞，不要在公開 Issue 中回報。詳見 [SECURITY.md](SECURITY.md)。

## 授權條款

本專案使用 MIT 授權條款。詳見 [LICENSE](LICENSE) 檔案。
