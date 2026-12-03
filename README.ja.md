# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop  DeepSeek Harness（dsh）の非公式デスクトップクライアント  · macOS / Windows / Linux             中文 | English DSH Desktop は公式に公開された [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) を、すぐに使えるデスクトップアプリにまとめます：**no c

**最新リリース:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

非公式のデスクトップクライアント（<a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a> 向け） · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop は公式公開の [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness) を、すぐ使えるデスクトップアプリにまとめます：**コマンドライン不要、Node.js の手動セットアップ不要** — インストーラーをダウンロードしてダブルクリックすれば、アプリがすべてを自動構成し、そのまま UI へ案内します。

## スクリーンショット

![メインウィンドウ](assets/main-window.png)

*メインウィンドウ*

![エージェント受信箱](assets/inbox.png)

*エージェント受信箱*

![設定](assets/settings.png)

*設定*

## インストール

- **初回起動の自動セットアップ**：システムの Node.js（22.19+ / 24+）を検出 → **同梱の Node.js ランタイム**にフォールバック → 最後の手段としてのみ自動ダウンロード。その後 `@deepseek-ai/dsh` を導入してサービスを起動します。段階的なアニメーション付きインストール画面があり、システムの「視覚効果を減らす」設定に従います。
- **2 回目以降はすぐ起動**：環境セットアップは一度だけです。以降は軽いスプラッシュを出し、サービスが準備でき次第メインウィンドウを開きます。
- **単一インスタンス + 自己修復**：再起動すると既存のウィンドウにフォーカスします。`dsh web` サービスが予期せず終了した場合は自動再起動します。起動失敗時はワンクリック再試行またはログ閲覧を提示します。

## 関連ドキュメント

- [ライセンスファイル](LICENSE)

## 貢献

Issue とプルリクエストを歓迎します。詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。 [SECURITY.md](SECURITY.md) がある場合は、その手順に従ってセキュリティ問題を非公開で報告し、参加時は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) を守ってください。

## ライセンス

このプロジェクトは MIT ライセンスです。詳細は [LICENSE](LICENSE) を参照してください。
