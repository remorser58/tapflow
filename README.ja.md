# tapflow — 概要と使い方

[English](https://github.com/remorser58/tapflow/blob/main/README.en.md) · [日本語](https://github.com/remorser58/tapflow/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/tapflow/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/tapflow/blob/main/README.zh-CN.md)

tapflow は、自分たちの Mac 上で動く iOS シミュレーターと Android エミュレーターを、チームがブラウザーから使えるようにするセルフホスト型のモバイル QA ツールです。

このフォークの概要です。既存 README 全文の翻訳ではありません。

このリポジトリは次のプロジェクトの公開フォークです: [jo-duchan/tapflow](https://github.com/jo-duchan/tapflow).

## 主な機能

- 実行中のシミュレーターとエミュレーターをブラウザーダッシュボードで共有します。
- リレーは Linux または macOS に置き、機器用エージェントは macOS で動かします。
- 手動テストが主な用途です。フローランナーと MCP 自動操作は実験的機能として説明されています。

## 始め方

次のコマンドで上流の配布パッケージを導入できます。エージェント用 Mac でメイン README の環境設定を行い、ローカルモードを起動してから http://localhost:4000 で最初の管理者を作成します。

```sh
npm install -g tapflow
```

## 動作条件と範囲

Node.js 22 以降が必要です。iOS エージェントには macOS、Xcode、iOS Simulator ランタイム、Android エージェントには macOS、Java、Android SDK、AVD が必要です。ブラウザー利用者にはホスト側の開発ツールは不要です。実機ファームではなく、シミュレーターとエミュレーターを共有します。

## よくある質問

### リレーと機器用エージェントを同じホストで動かせますか。

はい。文書の tapflow start は、ひとつの Mac でリレーとエージェントを起動します。別ホストのリレー構成では relay start と agent start を使います。

### Docker イメージがシミュレーターも動かしますか。

いいえ。文書にあるイメージはリレー用です。機器用エージェントとシミュレーターの環境は Mac に置きます。

## 元のドキュメント

- [README.md](https://github.com/remorser58/tapflow/blob/main/README.md)
- [docs/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/get-started/quick-start.md)
- [docs/ko/get-started/quick-start.md](https://github.com/remorser58/tapflow/blob/main/docs/ko/get-started/quick-start.md)
- [docs/reference/security.md](https://github.com/remorser58/tapflow/blob/main/docs/reference/security.md)
- [LICENSE](https://github.com/remorser58/tapflow/blob/main/LICENSE)

参照したソース: [67df6640f96b](https://github.com/remorser58/tapflow/commit/67df6640f96b7c0473b709a247ae4b105da75335).
