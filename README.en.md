# tapflow — Overview and getting started

[English](https://github.com/remorser58/tapflow/blob/main/README.en.md) · [日本語](https://github.com/remorser58/tapflow/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/tapflow/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/tapflow/blob/main/README.zh-CN.md)

tapflow gives a team browser access to iOS simulators and Android emulators running on its own Macs, using a self-hosted relay and dashboard for manual mobile QA.

This is a concise guide to this fork, not a full translation of the original README.

This repository is a public fork of: [jo-duchan/tapflow](https://github.com/jo-duchan/tapflow).

## What it does

- Share running simulators and emulators through a browser dashboard.
- Host the relay on Linux or macOS while the device agents run on macOS.
- Keep manual testing as the primary workflow; flow-runner and MCP automation are documented as experimental.

## Getting started

The upstream package can be installed with the command below. Follow the main README's setup steps on the agent Mac, start local mode, then create the first administrator at http://localhost:4000.

```sh
npm install -g tapflow
```

## Requirements and scope

Node.js 22+ is required. iOS agents require macOS with Xcode and an iOS Simulator runtime; Android agents require macOS, Java, Android SDK and an AVD. Browser users do not need the host's development tools. This is simulator/emulator access, not a physical-device farm.

## Questions and answers

### Can the relay and device agents run on the same host?

Yes. The documented tapflow start command starts the relay and agent together on one Mac. A separate relay deployment uses relay start and agent start.

### Does the Docker image run the simulators?

No. The documented image contains the relay. Device agents and their simulator/emulator toolchains stay on the Macs.

## Source documentation

- [README.md](https://github.com/remorser58/tapflow/blob/main/README.md)
- [docs/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/get-started/quick-start.md)
- [docs/ko/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/ko/get-started/quick-start.md)
- [docs/reference/security.md](https://github.com/remorser58/tapflow/blob/main/docs/reference/security.md)
- [LICENSE](https://github.com/remorser58/tapflow/blob/main/LICENSE)

Source baseline: [67df6640f96b](https://github.com/remorser58/tapflow/commit/67df6640f96b7c0473b709a247ae4b105da75335).
