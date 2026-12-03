---
title: ランチャーのインストール
description: Windows、macOS、Linux でのダウンロード、展開、権限付与、実行手順、および WebView 依存関係の確認。
updated: 2026-12-03
---

# ランチャーのインストール

正式版 3.0.6 は Node.js ランタイムの自動ダウンロードを復旧し、独立したミラー選択・自動切替・SHA-256 検証に対応しています。[更新と修復](/ja/launcher/user/maintenance)を参照してください。

Windows ではインストーラー（例：`AzurPilot_Setup_3.1.4_x64.exe`）とポータブル版を配布しています。macOS / Linux は対応アーカイブを使用します。初回実行時または「デプロイ」を選択すると、ランタイム部品と Python 環境、コアリポジトリを準備します。

## <DocIcon name="download" /> ダウンロード

| 配布チャネル | アドレス |
| --- | --- |
| GitHub Releases | `github.com/wess09/AzurPilotLauncher/releases/latest` |
| 公式サイトダウンロードページ | `azurpilot.com/download.html` |
| CNB | 中国本土ミラー |

お使いの **OS および CPU アーキテクチャに適合するパッケージ**を選択してください：

| ファイル名（3.1.4） | 対応環境 |
| --- | --- |
| `AzurPilot_Setup_3.1.4_x64.exe` | Windows x64 インストーラー |
| `AzurPilot_Setup_3.1.4_arm64.exe` | Windows ARM64 インストーラー |
| `AzurPilot-Windows-x86_64.tar.xz` / `AzurPilot-Windows-arm64.tar.xz` | Windows x64 / ARM64 ポータブル版（CPU に合わせて選択） |
| `AP-macOS-arm64.tar.xz` | macOS（Apple Silicon） |
| `AzurPilot-Linux-x86_64.tar.xz` | Linux x86_64 |

表には正式版 3.1.4 の実際の配布ファイルを掲載しています。この版には Intel Mac と Linux ARM64 向けのビルド済みパッケージはありません。

## <DocIcon name="folder" /> 展開先の配置場所

アーカイブは**恒久的で、書き込み権限があり、シンプルなパス**のディレクトリに展開してください：

- ✅ `D:\AzurPilot\`
- ✅ `~/Applications/AzurPilot/`
- ❌ `C:\Program Files\`（一般ユーザー権限での書き込み不可）
- ❌ パス内にスペースや日本語、記号が含まれる場所（一部ツールチェーンの互換性低下）
- ❌ クラウド同期フォルダ（OneDrive / iCloud 等が `.venv` 内のファイルをロックする原因になります）

::: danger 一時フォルダへの展開禁止
ランチャーはコアリポジトリ、`.venv`、設定ファイル、ログをすべて自身のディレクトリ配下に生成します。一時フォルダ（Temp）に配置するとクリーンアップツール等に削除され、設定が消失します。
:::

## <DocIcon name="monitor" /> Windows

<Steps>
<Step title="インストールまたは展開">

`AzurPilot_Setup_*.exe` はインストールウィザードに従ってください。ポータブル版では 7-Zip または OS 機能で書き込み可能なフォルダーに展開し、アーカイブ内から直接実行しないでください。

</Step>
<Step title="管理者権限の承認">

`AzurPilot.exe` のマニフェストには `requireAdministrator` が宣言されているため、起動時に UAC（ユーザーアカウント制御）プロンプトが表示されます。これは ADB の配置やシステムディレクトリ書き込みに必要となります。

</Step>
<Step title="SmartScreen の警告への対処">

SmartScreen でブロックされた場合は、まず[公式 Releases](https://github.com/wess09/AzurPilotLauncher/releases/latest) から取得したファイルかを確認し、発行元と署名を検証してください。未確認のまま警告を無視しないでください。

</Step>
<Step title="WebView2 の確認">

Windows 11 には標準搭載されています。Windows 10 で不足エラーが表示された場合は、[WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) を導入してください。

</Step>
</Steps>

## <DocIcon name="laptop" /> macOS

```bash
# 展開後、Applications フォルダへ配置
tar -xf AP-macOS-arm64.tar.xz
mv "AzurPilot.app" /Applications/
xattr -dr com.apple.quarantine /Applications/AzurPilot.app
open /Applications/AzurPilot.app
```

Apple の開発者署名がないため、初回起動時は Gatekeeper によりブロックされます。上記コマンドで Quarantine（隔離）属性を削除してから起動してください。

::: warning 「右クリック → 開く」の繰り返し操作は避けてください
一部の macOS バージョンでは拒否状態がキャッシュされます。`xattr` コマンドで属性を解除するのが最も確実です。
:::

## <DocIcon name="wrench" /> Linux

```bash
tar -xf AzurPilot-Linux-x86_64.tar.xz
cd AzurPilot
chmod +x AzurPilot
./AzurPilot
```

必要パッケージ：

| パッケージ | 概要 |
| --- | --- |
| `libwebkit2gtk-4.1` | WebView 描画エンジン |
| 新しめの glibc | CI ビルド環境は Ubuntu 22.04 を使用 |
| `libgtk-3` | ウィンドウ描画ライブラリ |

Debian / Ubuntu 系でのインストール：

```bash
sudo apt install libwebkit2gtk-4.1-0 libgtk-3-0
```

ディストリビューションが古くランチャーが動作しない場合でも、コアプログラム単体であれば `uv run python gui.py`（要 Python 3.14 + uv）として直接実行可能です。

## <DocIcon name="circle-check" /> 初回起動の正常性チェック

初回起動時は完全な環境自律初期化が実行されます。所要時間は通信速度に依存します。成功の判断基準：

| チェック項目 | 期待される動作 |
| --- | --- |
| スプラッシュ画面 | `.venv` 作成 → Python 取得 → リポジトリ更新 → 依存同期が順次表示される |
| ウィンドウ表示 | 完了後、ログイン画面を挟まずに直接 WebUI が表示される |
| ポート | デフォルトで `22267` が使用される |
| フォルダ | ディレクトリ内に `.venv/`、`config/`、`frontend/`、`log/` が生成されている |

## <DocIcon name="file-pen" /> 起動コマンドライン引数

| 引数 | 役割 |
| --- | --- |
| `--lang <zh-CN|zh-TW|ja|en>` | ランチャーの表示言語を強制指定 |
| `--skip-update` | リポジトリの更新確認をスキップ（オフライン時や障害調査用） |
| `--start-minimized` | 起動時にトレイへ最小化（OS 起動時自動実行用） |

## <DocIcon name="circle-off" /> アンインストール

ポータブル版は終了後にフォルダーを削除できます。Windows インストーラー版は「インストールされているアプリ」からアンインストールしてください。インストーラーは削除用の登録情報を作成します。事前に設定と統計を保存してください。

**削除前に必ず `config/` ディレクトリをバックアップ**してください。バックアップを行わない場合、インスタンス設定や統計データ、アカウントヴォールトが完全に失われます。

```text
保存が必要なデータ：config/、AzurPilot_Data_Backup/
削除してよいデータ：.venv/、frontend/、log/、cache/
```

## <DocIcon name="message" /> インストール時によくあるトラブル

| 現象 | 主な原因と対策 |
| --- | --- |
| ダブルクリックしても反応がない | UAC プロンプトで拒否された、またはセキュリティソフトによる隔離 |
| WebView2 の不足エラー | WebView2 ランタイムが未導入 |
| macOS で「壊れているため開けません」 | Quarantine 隔離属性が残存。`xattr` コマンドで解除 |
| Linux で `libwebkit2gtk` が見つからない | 4.1 バージョンのライブラリが未インストール |
| パスにスペースが含まれ異常終了 | スペースを含まないパスへ移動 |
| ランチャーが再起動を繰り返す | 環境初期化の失敗。[初回起動](/ja/launcher/user/first-run#初始化失败)を参照 |
