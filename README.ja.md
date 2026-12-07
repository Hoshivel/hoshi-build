<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
    <img alt="hoshi-build — Go & npm 向け再現可能ビルド・検証・開発 CLI" src="docs/assets/banner-light.svg" width="100%">
  </picture>

  <p>
    <a href="README.md">繁體中文</a> ·
    <a href="README.en.md">English</a> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <strong>日本語</strong>
  </p>

  <p>
    <a href="https://github.com/Hoshivel/hoshi-build/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Hoshivel/hoshi-build/ci.yml?branch=main&label=CI&style=flat-square&color=10b981" alt="CI ステータス"></a>
    <a href="https://github.com/Hoshivel/hoshi-build/releases/latest"><img src="https://img.shields.io/github/v/release/Hoshivel/hoshi-build?style=flat-square&color=d97706&label=Release" alt="最新リリース"></a>
    <img src="https://img.shields.io/badge/Build-CGO__ENABLED%3D0-1e242c?style=flat-square" alt="CGO_ENABLED=0">
    <img src="https://img.shields.io/badge/Targets-Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-0e7490?style=flat-square" alt="対応プラットフォーム">
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-363f4a?style=flat-square" alt="Apache-2.0 ライセンス"></a>
  </p>

  <p>
    <strong>Go・Go + npm・静的フロントエンドリポジトリ向けの決定論的ビルド・テスト・リリース証跡・マルチプロセス開発 CLI。</strong><br>
    単一の <code>.hoshi-build.yaml</code> で静的リンク・ELF 検証・SHA-256 リリース記述子・開発プロセス管理を統一します。
  </p>
</div>

---

## クイックスタート

```sh
hoshi setup                                      # Go モジュール・npm 依存関係をインストール
hoshi check                                      # 設定スキーマ・構成・.gitignore を検証
hoshi test                                       # gofmt → vet → build → test → npm scripts
hoshi build -target linux/amd64,windows/amd64    # マルチターゲット静的ビルド & .release.json 生成
hoshi dev -open                                  # 開発プロセスをフォアグラウンド起動し準備完了後に開く
hoshi run [name]                                 # カスタムコマンドの一覧表示・単独実行
```

---

## 実機ターミナル出力

![hoshi check と hoshi test の実行結果](docs/screenshots/cli-check-test.png)

![hoshi build マルチターゲットビルドと .release.json 記述子](docs/screenshots/cli-build-provenance.png)

![hoshi run と hoshi dev のマルチプロセス出力](docs/screenshots/cli-dev-run.png)

---

## 主な設計保証

- **強制される静的ビルド規約**：すべての Go ビルドで `CGO_ENABLED=0`・`-mod=readonly`・`-buildvcs=true`・`-trimpath`・`-ldflags "-s -w"` を固定適用し、Linux ELF バイナリに `PT_INTERP` が含まれないことを自動検査します。
- **VCS 証跡 & SHA-256 リリース記述子**：生成された各バイナリから埋め込み済み Go バージョンと `vcs.revision`/`vcs.modified` を読み戻して一致検証し、`<artifact>.release.json`（`hoshi.release/v1`）を出力します。
- **厳格な検証パイプライン**：`gofmt -l` に 1 行でも差分があれば失敗。`-race` 用の C ツールチェインが無い環境では `-count 2` へ明示的にフォールバックし、偽陽性の安全宣言を行いません。
- **確実なマルチプロセス終了処理**：`hoshi dev` は整列されたカラープレフィックス付きでログを統合し、終了時は Windows Job Object／Unix プロセスグループ単位で子プロセスツリーを確実に回収します。
- **最小限の依存構成**：サードパーティ Go 依存は `gopkg.in/yaml.v3` のみ。Linux / macOS / Windows 向け単一バイナリを配布しています。

インストール手順および完全な設定リファレンスは [`README.md`](README.md)・[`README.en.md`](README.en.md)・[`docs/config.md`](docs/config.md) をご参照ください。

## ライセンス

[Apache License 2.0](LICENSE) の下で公開されています。
