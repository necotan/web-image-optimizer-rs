<h1 align="center">web-image-optimizer-rs</h1>

<p align="center">
  <a href="README.md">English</a> | 日本語
</p>

<p align="center">
  フルサイズの JPEG を Web 用にまとめてリサイズ・圧縮するデスクトップアプリです。<br>
  位置情報は自動で削除し、撮影日時・カメラ・露出設定などは残します。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-2024-000000?logo=rust&logoColor=white">
  <img src="https://img.shields.io/badge/GUI-egui-4D4D4D">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <br>
  <img src="https://img.shields.io/badge/Privacy-Location%20Removal-E05D44">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green"></a>
</p>

> Node.js のコマンドライン版 [web-image-optimizer](https://github.com/necotan/web-image-optimizer) の後継です。同じ変換を、GUI つきの実行ファイル 1 つで行います。Node.js のインストール、`git clone`、`npm install` は不要になりました。

## 概要

- フォルダをウィンドウにドロップすると、その直下の `.jpg` / `.jpeg` をすべて処理します。
- 選んだプリセット（`low` / `default` / `high`）または指定した値でリサイズ・圧縮し、`export/` サブフォルダに同じファイル名で書き出します。
- 元のファイルは変更しません。
- 出力からは位置情報を削除します。それ以外の EXIF と色プロファイルは残します。
- プレビューウィンドウで、圧縮前と圧縮後を並べて確認できます。100% 表示にも対応し、元のファイルサイズと変換後のファイルサイズも表示します。
- 表示言語は日本語と英語を切り替えられます。

## ダウンロード

[Releases](https://github.com/necotan/web-image-optimizer-rs/releases/latest) から `web-image-optimizer-<バージョン>-windows-x64.exe` をダウンロードしてください。ファイル 1 つだけで動き、インストールやランタイムは不要です。

実行ファイルにはコード署名がないため、初回の起動時に Windows SmartScreen の「Windows によって PC が保護されました」が表示されることがあります。その場合は **詳細情報** を押してから **実行** を押してください。

## 使い方

1. 実行ファイルを起動します。
2. 写真のフォルダをウィンドウにドロップするか、**フォルダを選択** を押します。フォルダ内の JPEG が一覧に表示されます。
3. プリセットを選びます。quality と長辺は個別に変えることもできます。
4. **変換開始** を押します。変換したファイルは、選んだフォルダの中の `export\` に書き出されます。
5. 終わると、合計と失敗したファイルが表示されます。**出力先を開く** で `export\` を開けます。

変換する前に結果を確認したいときは、一覧でファイルを選んで **プレビュー** を押すか、ファイルをダブルクリックします。プレビューウィンドウは、別のファイルを選んだり設定を変えたりすると更新されます。

設定、表示言語、ウィンドウの大きさは次の起動時に復元されます。保存先は `%APPDATA%\web-image-optimizer-rs\` です。

## プリセット

| プリセット | 長辺 | quality |
|---|---|---|
| `low` | 1600px | 72 |
| `default` | 2400px | 82 |
| `high` | 3200px | 90 |

長辺がすでに設定値以下の画像は拡大せず、圧縮し直すだけにします。

## 残すものと削除するもの

| | |
|---|---|
| 残す | 撮影日時、カメラとレンズ、露出設定、そのほかの EXIF タグ、ICC 色プロファイル |
| 削除する | GPS 情報、XMP、IPTC、Photoshop のデータ、メーカーノート、埋め込みのサムネイル |

XMP、IPTC、メーカーノートにも位置情報が入ることがあるため、まとめて削除します。旧版は XMP を残していたので、そこに書かれた位置情報も残っていました。

縦向きで撮った写真は、どこで見ても正しい向きになるよう画素を回転します。

位置情報が残っていないことは、出力に [ExifTool](https://exiftool.org/) を実行して確認できます。何も表示されなければ問題ありません。

```
exiftool -a -G1 -gps:all -xmp:all export\*.jpg
```

## 注意

- 処理するのはフォルダ直下の `.jpg` / `.jpeg` だけです。サブフォルダは対象外です。
- `export\` に同じ名前のファイルがあると上書きします。
- 変換できないファイル（壊れたファイルや CMYK の JPEG など）があっても、ほかのファイルは処理し、失敗したファイルを理由とともに一覧に表示します。
- 変換はキャンセルできます。処理中のファイルは最後まで処理し、書きかけのファイルは残しません。

## ソースからのビルド

[rustup](https://rustup.rs/) で入れた Rust（`rust-toolchain.toml` のバージョンが自動で入ります）と、`PATH` の通った [NASM](https://www.nasm.us/) が必要です。NASM がなくてもビルドはできますが、JPEG の書き出しが約 2 倍遅くなります。

```
git clone https://github.com/necotan/web-image-optimizer-rs.git
cd web-image-optimizer-rs
cargo build --release -p wio-gui
```

実行ファイルは `target\release\wio-gui.exe` にできます。仕様は [`docs/requirements.md`](docs/requirements.md) と [`docs/design.md`](docs/design.md) にあります。

変更をコミットする場合は、クローン後に一度だけ Git フックを有効にします。`pre-commit` が `cargo fmt --check`、`cargo clippy`、`scripts/check.sh` を、`commit-msg` が 1 行目の書式を検査します。

```
git config core.hooksPath .githooks
```

## 技術スタック

- **Language**: [Rust](https://www.rust-lang.org/)（2024 エディション、ツールチェーンは `rust-toolchain.toml` で固定）
- **GUI**: [egui](https://github.com/emilk/egui) / eframe（glow バックエンド、設定を保存）/ egui_extras（表）
- **JPEG Decoding**: [zune-jpeg](https://github.com/etemesi254/zune-image)
- **Resizing**: [fast_image_resize](https://github.com/Cykooz/fast_image_resize)（Lanczos3）
- **JPEG Encoding**: [mozjpeg](https://github.com/kornelski/mozjpeg-rust)（NASM による SIMD）
- **Metadata**: [img-parts](https://github.com/paolobarbolini/img-parts) で EXIF / ICC を取り出し、残すタグだけで EXIF を組み直す自前実装
- **Parallelism**: [rayon](https://github.com/rayon-rs/rayon)（メモリのピークを抑えるため最大 4 スレッド）
- **File Dialog**: [rfd](https://github.com/PolyMeilex/rfd)
- **i18n**: 自前実装（日本語 / 英語、初期言語は [sys-locale](https://github.com/1Password/sys-locale) で OS から判定）
- **Fonts**: 日本語フォントは OS から読み込む（exe を小さく保つため同梱しない）
- **Distribution**: CRT を静的リンクした単一の exe
- **CI / Release**: GitHub Actions（Windows。fmt、clippy、test、`v*` タグでドラフトリリースを作成）

## プロジェクト構成

```text
/
├── crates/
│   ├── core/                # wio-core: 変換のライブラリ（UI に依存しない）
│   │   ├── src/             # scan.rs, pipeline.rs, orient.rs, encode.rs, metadata.rs, preset.rs, batch.rs, error.rs
│   │   ├── tests/           # 変換のテスト（conversion.rs）
│   │   └── examples/        # convert.rs（比較と exiftool での確認用）
│   └── gui/                 # wio-gui: egui のアプリ（実行ファイル）
│       └── src/             # main.rs, app.rs, preview.rs, fonts.rs, i18n/（ja.rs, en.rs）
├── docs/                    # 仕様書（requirements.md, design.md）
├── scripts/
│   └── check.sh             # clippy で調べられない検査（NASM の有無、wio-core が UI のクレートに依存していないか など）
├── .github/workflows/       # ci.yml（fmt, clippy, テスト, check.sh）、release.yml（v* タグでビルドしてリリースの下書きを作成）
├── .githooks/               # pre-commit, commit-msg
├── .cargo/config.toml       # VC++ ランタイムのない PC でも exe 単体で動くよう CRT を静的リンク
├── rust-toolchain.toml      # 手元と CI でそろえる Rust のバージョン
└── Cargo.toml               # ワークスペースとリリースビルドの設定
```

## ライセンス

[MIT](LICENSE)
