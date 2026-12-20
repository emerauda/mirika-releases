# Mirika downloads

**ここは配布用のミラーです。アプリのソースコードは置いていません。**

Mirika 本体のダウンロード(Windows / macOS / Linux)と、Chrome 拡張・OBS オーバーレイ・SDK・書類一式を配っています。
製品情報と使い方は [mirika.dev](https://mirika.dev/)、VRChat 用の公式 VPM リポジトリは [vpm.mirika.dev](https://vpm.mirika.dev/) をご覧ください。
質問・不具合報告は [公式 Discord](https://discord.gg/fnmUau5qzB) へ、最新情報は [X @mirika_dev](https://x.com/mirika_dev) でどうぞ。

## ダウンロード

ふだん使う方は[最新の正式版](https://github.com/emerauda/mirika-releases/releases/latest)を開き、**Assets** からお使いの OS に合うファイルを選んでください。
[リリース一覧](https://github.com/emerauda/mirika-releases/releases)には、`-beta` や `-rc` が付いた先行版も並びます。新機能を試したい方向けです。

| ファイル | 中身 |
| --- | --- |
| `Mirika-Setup-<版>.exe` | Windows 通常版。初回起動時に NVIDIA の GPU を検出すると CUDA を自動で追加します |
| `Mirika-Setup-<版>-cuda.exe` | Windows CUDA 同梱版。NVIDIA の GPU をお使いの方におすすめです |
| `Mirika-<版>-mac-arm64.dmg` | macOS (Apple Silicon)。**未署名・未公証**のため、Gatekeeper がアプリの起動をブロックすることがあります |
| `Mirika-<版>-linux-x86_64.AppImage` | Linux |
| `mirika-obs-overlays.zip` | 配信用の OBS オーバーレイ(HTML) |
| `mirika-sdk.zip` | ゴースト作者向けのツール(v0.6.9-beta.13 以降は ZIP 単体で梱包ツール実行可) |
| `mirika-chrome-extension.zip` | ブラウザ連携の拡張機能 |
| `mirika-docs-ja.zip` | 日本語の PDF 6 点(要件定義書・基本設計書・詳細設計書・機能仕様書・運用手順書・テスト仕様書)。v0.6.9-beta.8 から添付 |

**SDK を使う方へ**　v0.6.8 と v0.6.9-beta.11 に添付された SDK では、`mirika-package.mjs` に必要なファイルが足りず、ZIP だけではゴーストの雛形作成・梱包・検証ができません(v0.6.9-beta.13 以降の SDK で解消済みです)。人格回帰テスト用の `mirika-test.mjs` は別に使えます。

## リリース一覧データ (`releases.json`)

リポジトリ直下の `releases.json` は、`sync-releases-feed.yml`（リリースの公開・編集・削除・非公開化、および手動実行）で自動更新される静的なメタデータ一覧です。[mirika.dev](https://mirika.dev/) の `/api/releases` が GitHub REST API のレート制限を受けた際のフォールバックとして使用します。

## 「Source code (zip)」について

GitHub が自動で付ける「Source code (zip)」「Source code (tar.gz)」には、この配布用リポジトリのファイルが入っています。Mirika 本体をインストールするには、上の表からお使いの OS に合うファイルを選んでください。

なお、上の表のうち **OBS オーバーレイ・SDK・Chrome 拡張は中身をそのまま読めます** —— 手を入れて使っていただくためのものです。

## 不具合のご報告

アプリの `/log file` で動作ログのフォルダが開きます。その日のファイルを添えていただけると原因がすぐ分かります(API キーなどの秘密は伏せ字になっています)。

---

**This is a download mirror. It does not contain the application's source code.**

For everyday use, open the [latest stable release](https://github.com/emerauda/mirika-releases/releases/latest) and choose your installer under **Assets**. The [full release list](https://github.com/emerauda/mirika-releases/releases) also includes previews marked `-beta` or `-rc`.
For product info and docs, see [mirika.dev](https://mirika.dev/) (official VPM repository for VRChat: [vpm.mirika.dev](https://vpm.mirika.dev/)). Questions and updates: [official Discord](https://discord.gg/fnmUau5qzB) and [X @mirika_dev](https://x.com/mirika_dev).

| File | Contents |
| --- | --- |
| `Mirika-Setup-<version>.exe` | Windows standard (auto-adds CUDA on first launch if an NVIDIA GPU is detected) |
| `Mirika-Setup-<version>-cuda.exe` | Windows with CUDA (recommended for NVIDIA GPUs) |
| `Mirika-<version>-mac-arm64.dmg` | macOS (Apple silicon). **Unsigned and not notarized**; Gatekeeper may block launch |
| `Mirika-<version>-linux-x86_64.AppImage` | Linux |
| `mirika-obs-overlays.zip` | OBS overlays (HTML) for streaming |
| `mirika-sdk.zip` | Ghost author SDK (standalone packaging tool from v0.6.9-beta.13+) |
| `mirika-chrome-extension.zip` | Browser integration extension |
| `mirika-docs-ja.zip` | Six Japanese PDFs (requirements, basic design, detailed design, functional spec, operations guide, test spec), attached since v0.6.9-beta.8 |

> **VRChat integration**: Requires `v0.6.9-beta.9` or later and the official VPM repository at [vpm.mirika.dev](https://vpm.mirika.dev/).

## Release feed (`releases.json`)

`releases.json` at the repository root is a static release metadata feed automatically updated by `sync-releases-feed.yml` (on release `published`/`edited`/`deleted`/`unpublished` events and `workflow_dispatch`). It serves as the fallback source for `https://mirika.dev/api/releases` when GitHub REST API rate limiting occurs.

**SDK limitation**

The SDK archives attached to v0.6.8 and v0.6.9-beta.11 lack a dependency of `mirika-package.mjs`, so you need additional files to create, package, or validate ghosts (fixed in v0.6.9-beta.13 and later, where the SDK ZIP runs standalone). You can still run `mirika-test.mjs` separately for persona regression tests.

GitHub's “Source code” archives contain the files in this download mirror. To install [Mirika](https://mirika.dev/), choose the installer for your OS under **Assets**.

## Reporting bugs

Run `/log file` inside the app to open the runtime log folder and attach the day's log file on our [official Discord](https://discord.gg/fnmUau5qzB) (secrets such as API keys are redacted automatically).
