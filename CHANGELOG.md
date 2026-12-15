# Changelog

このファイルは [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) の形式に従います。
バージョン番号は [Semantic Versioning](https://semver.org/lang/ja/) に従います
（0.x のあいだは minor で破壊的変更が入りえます。詳細は
[docs/adr/0009-versioning.md](docs/adr/0009-versioning.md)）。

## [Unreleased]

## [0.2.0] - 2026-12-16

### Changed

- **破壊的変更**: 合成したプロンプトの定型文から、カスタマーサポート固有の語を外した（[ADR 0010](docs/adr/0010-neutral-fixed-wording.md)）。同じレイヤーでも本文と `built.fingerprint` が 0.1.0 と変わる
  - 語彙の前置き「この窓口で扱う用語。」→「扱う用語。」
  - escalation の見出し「引き継ぎ:」→「自分で判断せず、次の対応をとる場面:」
  - out_of_scope の前置き「範囲外の問い合わせには次のように答える:」→「扱う範囲の外の依頼には次のように答える:」
  - 優先順位の表の「業務手順」→「手順」

## [0.1.0] - 2026-08-23

### Added

- 5レイヤー（ロール・語彙・ガバナンス・チャネル・手順）の YAML からシステムプロンプトを合成する機能
- レイヤーはすべて任意。存在するものだけを順に連結し、空の見出しを残さない
- 規則の優先順位（禁止事項 > チャネル > 手順 > 役割 > 語彙）をプロンプト冒頭に書き込む機能
- ビルド時変数（`$var`。`string.Template` による展開）
- `built.fingerprint`（本文の sha256 先頭12桁）と `built.sources`
- 層をまたぐ検査（`promptstrata lint`）— スキーマ違反、`id` の重複、語彙の別名衝突、変数の書式と不足、レイヤー0件の検出
- CLI（`promptstrata build` / `promptstrata lint`）
- 動くサンプル `examples/sorairo-pay/`

[Unreleased]: https://github.com/shogo-hs/promptstrata/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/shogo-hs/promptstrata/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/shogo-hs/promptstrata/releases/tag/v0.1.0
