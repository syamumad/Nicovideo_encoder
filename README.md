<div align="center">

# ニコ動コメントプレイヤー

ローカルの動画にニコニコ動画のコメント（JSON / XML）を重ねて再生し、  
コメント付き動画として書き出せるアプリです。

[![Web版を開く](https://img.shields.io/badge/Web版-今すぐ使う-ff6b6b?style=for-the-badge&logo=googlechrome&logoColor=white)](https://syamumad.github.io/nicodou_web/)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge)](LICENSE)

[![HTML5](https://img.shields.io/badge/HTML5-Canvas%20%2F%20MediaRecorder-E34F26?style=flat-square&logo=html5&logoColor=white)](#web版)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](#デスクトップ版)
[![PySide6](https://img.shields.io/badge/PySide6-6.5%2B-41CD52?style=flat-square&logo=qt&logoColor=white)](#デスクトップ版)

**🔗 Web版: <https://syamumad.github.io/nicodou_web/>**  
（インストール不要・サーバー不要。動画とコメントはブラウザ内だけで処理され、どこにもアップロードされません）

<img src="docs/screenshot-web.png" alt="Web版のスクリーンショット" width="600">

</div>

---

## 目次

- [2つのバージョン](#2つのバージョン)
- [Web版](#web版)
  - [使い方](#web版の使い方)
  - [書き出し](#web版の書き出し)
  - [ブラウザ対応・制限](#ブラウザ対応制限)
- [デスクトップ版](#デスクトップ版)
  - [必要環境](#必要環境)
  - [セットアップ](#セットアップ)
  - [起動と使い方](#起動と使い方)
  - [書き出し](#デスクトップ版の書き出し)
  - [音声について](#音声について)
  - [既知の制限](#デスクトップ版の制限)
- [共通仕様](#共通仕様)
  - [コメントファイルの対応形式](#コメントファイルの対応形式)
  - [コマンドの対応状況](#コマンドの対応状況)
  - [キー操作](#キー操作)
- [ファイル構成](#ファイル構成)
- [ライセンス](#ライセンス)

---

## 2つのバージョン

このリポジトリには、同じロジックを移植した **Web版** と **デスクトップ版** の2つがあります。

| | Web版（おすすめ） | デスクトップ版 |
|---|---|---|
| 試し方 | [公開ページ](https://syamumad.github.io/nicodou_web/)を開くだけ | `python niconico_player.py` |
| インストール | 不要 | Python + PySide6 |
| 動作環境 | モダンブラウザ（Chrome / Edge 推奨） | Windows 10 / 11 |
| 書き出し方式 | WebCodecs 高速書き出し＋ MediaRecorder（フォールバック） | FFmpeg（進捗バー・キャンセル対応） |
| 書き出し形式 | WebM（高速書き出し） / MP4・WebM（MediaRecorder フォールバック） | MP4（H.264 / AAC） |
| 書き出しの所要時間 | 動画の約半分（高速書き出し時） | 動画の長さ・解像度に依存 |
| 音声出力デバイスの切替 | ❌ 不可（OS / ブラウザの既定出力） | ✅ 可（Bluetooth 含む） |
| 同名コメントの自動読み込み | ⚠️ 同時にドラッグ＆ドロップでペア読み込み | ✅ 同フォルダから自動 |
| 回転コメントの書き出し | ✅ 対応 | ⚠️ 省略される |

> [!TIP]
> まずは **[Web版](https://syamumad.github.io/nicodou_web/)** をブラウザで開いてみてください。  
> オフラインで使いたい場合も `web/index.html` をローカルで開くだけで動きます。

---

## Web版

`web/` フォルダがそのまま GitHub Pages で公開されています。

- 🌐 **公開URL**: <https://syamumad.github.io/nicodou_web/>
- 📦 **ローカルで使う**: `web/index.html` をブラウザで開く（サーバー・ネット接続不要）
- 🧩 **構成**: HTML + CSS + JavaScript のみ（ビルド不要・外部ライブラリなし）

### Web版の使い方

1. **「動画を開く」** で動画ファイル（MP4 / WebM など）を選択
2. **「JSON/XMLを開く」** でコメントファイル（nvapi JSON / 配列 JSON / ニコ動 XML）を選択
   - 動画とコメントを**同時にドラッグ＆ドロップ**すると、ペアで自動読み込みされます（同じベース名のコメントを優先）
3. 再生・シーク・速度変更・文字サイズ変更・コメント表示切替などができます
4. 動画とコメントが揃うと **「書き出し」** ボタンが有効になります

> [!NOTE]
> ブラウザのセキュリティ制限により、デスクトップ版のような「同じフォルダの同名 JSON を自動で探して読み込む」ことはできません。  
> 動画とコメントを一緒にドロップするか、個別に選択してください。

### Web版の書き出し

デスクトップ版は FFmpeg でデコード→描画→エンコードしますが、Web版は **ブラウザ内で完結する2方式** を使います。

1. **WebCodecs 高速書き出し（対応ブラウザで自動選択）**: 音声をオフラインで Opus エンコードしつつ、動画を2倍速で再生して Canvas に描画した「動画フレーム＋コメント」を `VideoEncoder`（VP8 / VP9）でエンコードし、WebM（VP8/VP9 + Opus）として保存
2. **MediaRecorder 実時間キャプチャ（フォールバック）**: 動画を等速（1x）で再生し、`canvas.captureStream()` の映像と Web Audio の音声を `MediaRecorder` で録画し、`<元のファイル名>_commented.mp4`（非対応ブラウザは `.webm`）として保存

**制限**

- ⏱️ **高速書き出し: 動画の約半分の時間**（例: 10分の動画 → 約5分）／ **MediaRecorder 方式: 動画と同じ長さ**（約10分）
- 🪟 書き出し中は**タブを切り替えたり最小化したりしないでください**（バックグラウンドでは描画が止まり、映像が欠けることがあります）
- 🔊 書き出し中はモニターへの音声出力をミュートして書き出します（出力データには音声が入ります）
- 🎞️ 出力形式は **高速書き出し: WebM**、**MediaRecorder 方式: MP4（Chrome / Edge など）または WebM**
- 💾 保存先はブラウザのダウンロード設定に従います

### ブラウザ対応・制限

| ブラウザ | 再生 | 書き出し |
|---|---|---|
| Chrome / Edge（最新） | ✅ | ✅ 高速書き出し WebM（WebCodecs 非対応時は MediaRecorder で MP4 / WebM） |
| Firefox（最新） | ✅ | ✅ WebM（WebCodecs 対応時は高速、非対応時は MediaRecorder） |
| Safari | 未検証 | 未検証（MediaRecorder の対応状況に依存） |

- 動画の対応コーデックはブラウザ依存です。**MP4（H.264 / AAC）または WebM** を推奨します。MKV / AVI などは再生できない場合があります。
- 音声出力デバイスの切替はできません（OS / ブラウザの既定出力に従います）。
- 環境によっては書き出しや音声処理が制限されることがあります。その場合はローカルサーバー経由（`cd web && python -m http.server 8000`）で開いてください。

---

## デスクトップ版

<img src="docs/screenshot-audio.png" alt="デスクトップ版のスクリーンショット" width="720">

Python + PySide6 製のネイティブアプリです。FFmpeg を使った書き出しや、音声出力デバイスの切替に対応しています。

### 必要環境

| 項目 | 要件 |
|---|---|
| OS | Windows 10 / 11（macOS・Linux も動作する見込みですが未検証） |
| Python | 3.10 以上 |
| PySide6 | 6.5 以上（未導入時は初回起動時に確認ダイアログから自動インストール可能） |
| FFmpeg | **書き出し機能のみ**必要。未導入時は書き出しボタン押下時にワンクリックで自動ダウンロード可能（または `winget install Gyan.FFmpeg`） |

### セットアップ

初回起動時に必要なツールが不足している場合はダイアログで確認の上、自動でセットアップされます。  
手動で事前インストールする場合は以下を実行してください：

```powershell
# 依存ライブラリのインストール（PySide6 のみ）
python -m pip install -r requirements.txt

# （任意）書き出し機能を使う場合、FFmpeg を事前インストール
winget install Gyan.FFmpeg
```

### 起動と使い方

```powershell
# GUI からファイルを選択して起動
python niconico_player.py

# 動画を指定（同名の .json / .xml があれば自動読み込み）
python niconico_player.py sm28492754.mp4

# 動画とコメントファイルを明示的に指定
python niconico_player.py sm28492754.mp4 sm28492754.json
python niconico_player.py video.mp4 comments.xml
```

| 方法 | 説明 |
|---|---|
| ドラッグ＆ドロップ | 動画・JSON・XML をウィンドウへドロップ |
| ボタン | 「動画を開く」「JSONを開く」ボタン（JSON / XML 両方選択可） |
| 自動ペア読み込み | 動画を開いたとき、同フォルダに同名の `.json` → `.xml` があれば自動で読み込む |

### デスクトップ版の書き出し

動画とコメントを合成した MP4 ファイルとして書き出せます。

1. 動画とコメントファイルを開く
2. 「**書き出し**」ボタンをクリック
   - FFmpeg が未インストールの場合は確認ダイアログが表示され、ワンクリックで自動ダウンロードできます
   - 手動インストールする場合は `winget install Gyan.FFmpeg`
3. 保存先を選択 → 合成開始（進捗バー表示、キャンセル可能）

```
入力動画 ──→ FFmpeg デコード ──→ raw RGBA フレーム
                                        │
                               Qt でコメントを描画
                             （PixmapCache を再利用）
                                        │
                               FFmpeg エンコード
                             ＋ 元音声コピー
                                        │
                                出力 MP4（H.264/AAC）
```

> [!NOTE]
> 書き出し中は再生が一時停止します。長い動画や高解像度の場合は時間がかかります。

### 音声について

- 音量スライダー・消音ボタン・出力先ドロップダウンで制御できます
- Windows では接続済みの音声デバイスを自動検出します
- **Bluetooth イヤホンが一覧に出ないとき**: Bluetooth を接続済みにした後、**⟳**（`Ctrl+R`）で再読み込みしてください

### デスクトップ版の制限

- 対応動画コーデックは Qt（Windows は Media Foundation）依存です。**MP4（H.264 / AAC）を推奨**します。再生不可の場合はエラーダイアログが表示されます
- コメントは 1 レーンあたり最大 3 件まで重ねます（それ以上は間引いて読みやすくします）
- `commentCount` より実コメント数が少ない場合（API のページ分けが必要な場合）、ステータスバーに警告を表示します
- 書き出し時に回転コメント（`ender` / `patissier`）は省略されます

---

## 共通仕様

Web版・デスクトップ版は同じコメント解釈・レーン配置ロジックを使っています（JSON パーサーの出力とレイアウト計算結果が Python 版と一致することを検証済み）。

### コメントファイルの対応形式

#### JSON

| 形式 | 例 |
|---|---|
| **nvapi スレッドAPI形式** | `data.threads[].comments[]` を持つ公式 API レスポンス |
| **配列 / オブジェクト形式** | `[{"vpos": 1.5, "body": "test", "commands": ["ue"]}]` など自作 JSON |

時刻キーは `vposMs`・`vpos_ms`・`vpos`・`time`・`start` に対応（秒またはミリ秒を自動判別）。

#### XML

ニコニコ動画の XML エクスポート形式（`<d p="vpos,type,size,color,..." mail="コマンド">本文</d>`）に対応。  
Bilibili 互換の `<chat vpos="...">` 形式にも対応しています。

- `p` 属性の 10進 RGB カラー整数を `#RRGGBB` に自動変換
- `mail` 属性のコマンド文字列（`shita red big` など）を解釈
- 属性値や本文に未エスケープの `<` `>` `&` `"` を含む壊れた XML は自動修復して読み込む（修復時は警告を表示）
- 文字コードは UTF-8（BOM 可）を優先し、読めない場合は Shift_JIS として読み込む

### コマンドの対応状況

| コマンド | 対応状況 |
|---|---|
| `ue` / `shita` / `naka` | ✅ 位置（上・下・中央） |
| `big` / `medium` / `small` | ✅ サイズ |
| 色名（`red` `blue` `green` `yellow` `cyan` `purple` `orange` `pink` `black` `white`） | ✅ |
| `#RRGGBB` | ✅ カスタムカラー |
| `ender` / `patissier` | ✅ 90度回転（Web版は書き出しにも対応） |
| `invisible` | ✅ 非表示 |
| `@vpos` | ✅ 投稿者コメントの時刻指定 |
| `full` / `device:*` / `184` / `@emoji` / `niconicoblack` | ⚠️ 無視（表示に影響なし） |

### キー操作

| キー | 動作 | Web版 | デスクトップ版 |
|---|---|:---:|:---:|
| `Space` | 再生 / 一時停止 | ✅ | ✅ |
| `←` / `→` | 5秒シーク | ✅ | ✅ |
| `Shift+←` / `Shift+→` | 1秒シーク | ✅ | ✅ |
| `↑` / `↓` | 音量 ±5% | ✅ | ✅ |
| `M` | 消音切替 | ✅ | ✅ |
| `F11` | 全画面（操作バーを隠す） | ✅ | ✅ |
| `Esc` | 全画面解除 | ✅ | ✅ |
| `Ctrl+O` | 動画を開く | ✅ | ✅ |
| `Ctrl+J` | コメントファイルを開く（JSON / XML） | ✅ | ✅ |
| `Ctrl+M` | コメント表示の切替 | ✅ | ✅ |
| `Ctrl+R` | 音声デバイスを再読み込み | — | ✅ |
| `Ctrl+Shift+N` | 次のコメントへジャンプ | ✅ | ✅ |

> [!NOTE]
> ブラウザによっては `Ctrl+O` などブラウザ既定のショートカットが優先される場合があります。その場合は画面上のボタンを使ってください。

---

## ファイル構成

```
.
├── web/                          Web版（GitHub Pages で公開）
│   ├── index.html                画面本体
│   ├── style.css                 スタイル
│   ├── README.md                 Web版の詳細
│   └── js/
│       ├── commands.js           コマンド解釈（色・サイズ・位置・回転）
│       ├── parser.js             JSON / XML 読み込み → Comment リスト
│       ├── layout.js             レーン割り当て・スクロール位置計算
│       ├── overlay.js            Canvas 2D コメント描画（キャッシュ付き）
│       ├── exporter.js           MediaRecorder による書き出し（フォールバック）
│       ├── fast_exporter.js      WebCodecs による高速書き出し（WebM 多重化）
│       └── app.js                再生・UI・イベント処理
│
├── niconico_player.py            デスクトップ版 起動スクリプト
├── requirements.txt              依存ライブラリ（PySide6）
├── niconico_comments/
│   ├── commands.py               コマンド解釈
│   ├── comment_parser.py         JSON / XML 読み込み
│   ├── layout.py                 レーン割り当て・スクロール位置計算（GUI非依存）
│   ├── overlay.py                コメント描画（PixmapCache付き）
│   ├── video_view.py             フレーム表示ウィジェット（アスペクト比維持）
│   ├── exporter.py               コメント合成書き出し（FFmpeg連携）
│   └── main_window.py            メインウィンドウ・操作パネル
├── tools/
│   └── inspect_json.py           JSON の時刻分布を確認する補助スクリプト
└── docs/
    ├── screenshot-web.png        Web版スクリーンショット
    └── screenshot-audio.png      デスクトップ版スクリーンショット
```

---

## ライセンス

[MIT](LICENSE)
