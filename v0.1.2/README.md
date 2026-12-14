# LAIMUI v0.1.2

ローカルの LLM（Ollama など）を使って、文書やコードの作業を Task として頼めるデスクトップアプリです。
既定ではこの PC の中だけで動き、あなたが選んだときだけ外の AI（Claude / OpenAI）を使います。

> **開発中の版です。** 大事なフォルダは Git などで控えを取ってから使ってください。無保証です（[MIT ライセンス](../LICENSE)）。

## ダウンロード

| ファイル | 大きさ | SHA-256 |
|---|---|---|
| [LAIMUI_0.1.2_x64-setup.exe](https://github.com/DayLami-777/laimui-release/releases/download/v0.1.2/LAIMUI_0.1.2_x64-setup.exe) | 13.8 MB（14,420,720 バイト） | `4ADE5867D46732D3FB772F6A241D1EF8E3F5E585F8CFC97BF002E20D3DA7DF71` |

## 動く環境

- Windows 11（64bit）のみ
- メモリ 8GB 以上（使うモデルによります）
- [Ollama](https://ollama.com/)（AI の推論に使います。無くても起動はします）
- Git for Windows（任意。Git 画面を使うとき）

## 入れ方

1. ダウンロードしたファイルが壊れていないか確かめます（PowerShell）

   ```powershell
   Get-FileHash .\LAIMUI_0.1.2_x64-setup.exe -Algorithm SHA256
   ```

   出た値が上の表と同じなら OK です。違うときは開かないでください。
2. `LAIMUI_0.1.2_x64-setup.exe` を開きます。
3. **この版は署名していません。** 「Windows によって PC が保護されました」と出たら、
   「詳細情報」→「実行」と押して進めます。
4. 画面の指示どおりに進めます。

## 最初にすること

1. Ollama を起動し、モデルを 2 つ入れます（会話用と、検索用の埋め込み）。

   ```powershell
   ollama pull qwen2.5-coder:14b
   ollama pull nomic-embed-text
   ```

   モデルは何でも構いません。会話用は手元のメモリに収まるものを選んでください。
2. LAIMUI を起動し、「新規 Project」で作業フォルダとモデルを選びます。
3. Task 画面から依頼を出します。使い方は [操作ガイド](https://daylami-777.github.io/laimui-release/v0.1.2/操作ガイド.html) を見てください。

## 消し方

「設定 → アプリ」から LAIMUI をアンインストールします。
データ（`%APPDATA%\com.laimui.app`）は残るので、完全に消すときはこのフォルダも消してください。

## 知っておいてほしいこと

- Task が書き換えるのは、依頼で選んだ範囲だけです。承認の要る操作は、あなたが承認するまで待ちます。
- Task はコミットしません。コミットや push は Git 画面であなたが行います。
- LAIMUI があなたのデータを集めて送ることはありません。

## ライセンス

MIT。使っている部品のライセンスは [NOTICE.md](../NOTICE.md) にあります。
