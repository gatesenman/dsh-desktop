# dsh-desktop

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

DSH Desktop  DeepSeek Harness(dsh)의 비공식 데스크톱 클라이언트  · macOS / Windows / Linux             中文 | English DSH Desktop은 공식적으로 게시된 [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness)를 바로 쓸 수 있는 데스크톱 앱으로 묶습니다: **no c

**최신 릴리스:** [v1.9.1](https://github.com/gatesenman/dsh-desktop/releases/tag/v1.9.1)

<h1 align="center">DSH Desktop</h1>

비공식 데스크톱 클라이언트(<a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness (dsh)</a>용) · macOS / Windows / Linux

[Latest release](https://github.com/gatesenman/dsh-desktop/releases/latest) · [All releases](https://github.com/gatesenman/dsh-desktop/releases) · [LICENSE](LICENSE)

中文  |  English

DSH Desktop은 공식적으로 공개된 [`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness)를 바로 쓸 수 있는 데스크톱 앱으로 패키징합니다. **명령줄 없음, 수동 Node.js 설정 없음** — 설치 프로그램을 내려받아 두 번 클릭하면, 앱이 모든 것을 자동으로 구성하고 UI로 바로 안내합니다.

## 스크린샷

![기본 창](assets/main-window.png)

*기본 창*

![에이전트 받은편지함](assets/inbox.png)

*에이전트 받은편지함*

![설정](assets/settings.png)

*설정*

## 설치

- **첫 실행 자동 설정**: 시스템 Node.js(22.19+ / 24+)를 감지 → **내장 Node.js 런타임**으로 대체 → 최후의 수단으로만 자동 다운로드. 이어서 `@deepseek-ai/dsh`를 설치하고 서비스를 시작합니다. 단계별 애니메이션 설치 화면이 있으며, 시스템의 「동작 줄이기」 설정을 따릅니다.
- **이후 실행은 즉시**: 환경 설정은 한 번만 실행됩니다. 이후에는 가벼운 스플래시가 나타나고, 서비스가 준비되는 대로 주 창이 열립니다.
- **단일 인스턴스 + 자가 복구**: 다시 실행하면 기존 창에 초점을 둡니다. `dsh web` 서비스가 예기치 않게 종료되면 자동으로 다시 시작합니다. 시작 실패 시 한 번 클릭으로 재시도하거나 로그를 볼 수 있습니다.

## 관련 문서

- [라이선스 파일](LICENSE)

## 기여

이슈와 풀 리퀘스트를 환영합니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요. [SECURITY.md](SECURITY.md)가 있으면 그 안내에 따라 보안 문제를 비공개로 보고하고, 참여 시 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)를 지켜 주세요.

## 라이선스

이 프로젝트는 MIT 라이선스입니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참고하세요.
