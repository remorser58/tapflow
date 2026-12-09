# tapflow — 개요와 시작 안내

[English](https://github.com/remorser58/tapflow/blob/main/README.en.md) · [日本語](https://github.com/remorser58/tapflow/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/tapflow/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/tapflow/blob/main/README.zh-CN.md)

tapflow는 팀이 보유한 Mac의 iOS 시뮬레이터와 Android 에뮬레이터를 브라우저에서 사용할 수 있게 하는 자체 호스팅 모바일 QA 도구입니다.

이 포크의 핵심을 정리한 안내이며 기존 README 전체 번역은 아닙니다.

이 저장소의 원본 프로젝트: [jo-duchan/tapflow](https://github.com/jo-duchan/tapflow).

## 주요 기능

- 실행 중인 시뮬레이터와 에뮬레이터를 브라우저 대시보드로 공유합니다.
- 릴레이는 Linux 또는 macOS에 두고 기기 에이전트는 macOS에서 실행합니다.
- 수동 테스트가 주된 사용 흐름이며 flow-runner와 MCP 자동화는 실험적 기능으로 안내됩니다.

## 시작 방법

아래 명령으로 원본 프로젝트의 배포 패키지를 설치할 수 있습니다. 에이전트를 실행할 Mac에서 기본 README의 환경 설정을 완료하고 로컬 모드를 시작한 뒤 http://localhost:4000에서 첫 관리자 계정을 만드세요.

```sh
npm install -g tapflow
```

## 요구사항과 지원 범위

Node.js 22 이상이 필요합니다. iOS 에이전트에는 macOS, Xcode와 iOS Simulator 런타임이, Android 에이전트에는 macOS, Java, Android SDK와 AVD가 필요합니다. 브라우저 사용자는 호스트의 개발 도구를 설치할 필요가 없습니다. 실물 기기 팜이 아니라 시뮬레이터·에뮬레이터 접근 도구입니다.

## 자주 묻는 질문

### 릴레이와 기기 에이전트를 같은 호스트에서 실행할 수 있나요?

네. 문서의 tapflow start는 Mac 한 대에서 릴레이와 에이전트를 함께 시작합니다. 릴레이를 별도로 배포할 때는 relay start와 agent start를 사용합니다.

### Docker 이미지가 시뮬레이터도 실행하나요?

아니요. 문서의 이미지는 릴레이용입니다. 기기 에이전트와 시뮬레이터·에뮬레이터 도구는 Mac에서 실행합니다.

## 원문과 참고 문서

- [README.md](https://github.com/remorser58/tapflow/blob/main/README.md)
- [docs/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/get-started/quick-start.md)
- [docs/ko/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/ko/get-started/quick-start.md)
- [docs/reference/security.md](https://github.com/remorser58/tapflow/blob/main/docs/reference/security.md)
- [LICENSE](https://github.com/remorser58/tapflow/blob/main/LICENSE)

참고한 소스 기준: [67df6640f96b](https://github.com/remorser58/tapflow/commit/67df6640f96b7c0473b709a247ae4b105da75335).
