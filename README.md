# ClipSky2

[日本語](#日本語) | [English](#english)

> This repository hosts distribution files and public documentation for ClipSky2. **The source code is not included here.**
> このリポジトリはClipSky2の配布物と公開ドキュメント用です。**ソースコードは含まれていません。**

---

## 日本語

Windows のシステムトレイに常駐して動作するクリップボード履歴アプリです。コピーしたテキストを自動的に記録し、Alt キーを2回連続で押すだけでいつでも履歴を呼び出せます。

### 主な機能

- クリップボードへのテキストコピーを自動検知して履歴に追加
- 履歴一覧から選択するだけで、直前まで使っていたウィンドウへ自動貼り付け
- インクリメンタル検索で目的の履歴をすぐに発見
- グローバルホットキー（Alt キー2連打）でウィンドウの表示／格納を切り替え
- 定型文（よく使う文章）の登録・呼び出し
- Windows サインイン時の自動起動に対応
- 終了せずシステムトレイに常駐し、右クリックメニューからいつでも「開く」「設定」「終了」
- 多言語対応（日本語 / 英語）

### プライバシーとセキュリティ

- 履歴はすべてお使いの PC 内（`%LOCALAPPDATA%\ClipSky2\`）にのみ保存され、外部サーバーへ送信されることはありません
- 履歴ファイルは Windows DPAPI により暗号化され、同じ Windows ユーザーアカウントでのみ復号可能です
- 本アプリはインターネット通信を行いません

詳細は [プライバシーポリシー（日本語）](docs/privacy-policy.md) をご覧ください。

### 入手方法

- Microsoft Store（審査・公開準備中）
- ダウンロード版インストーラー：このリポジトリの [Releases](../../releases) に公開され次第、掲載します

### サポート・お問い合わせ

- メールアドレス: cool.sky.ys@gmail.com

---

## English

ClipSky2 is a clipboard history manager for Windows that lives in your system tray. It automatically records every piece of text you copy, and you can bring up the history at any time with a double-tap of the Alt key.

### Key features

- Automatically detects text copied to the clipboard and adds it to the history
- Select an entry (or press Enter) to paste it directly into the window you were last using
- Incremental search to instantly find the entry you need
- Global hotkey (double-tap Alt) to show/hide the window
- Save and reuse frequently-used text snippets
- Launches automatically at Windows sign-in
- Stays resident in the system tray — right-click for Open / Settings / Exit
- Multilingual UI (Japanese / English)

### Privacy & security

- History is stored only on your own PC (`%LOCALAPPDATA%\ClipSky2\`) and is never sent to any external server
- The history file is encrypted with the Windows Data Protection API (DPAPI) and can only be decrypted under the same Windows user account
- The app performs no internet communication

See the [Privacy Policy (English)](docs/privacy-policy-en.md) for details.

### Getting the app

- Microsoft Store (submission in progress)
- Standalone installer: will be published to this repository's [Releases](../../releases) once available

### Support

- Email: cool.sky.ys@gmail.com

---

## License / ライセンス

Copyright of the distributed packages and the contents of this repository belongs to the developer (Cool Sky). The source code is not public.
配布パッケージおよび本リポジトリの内容の著作権は開発者（Cool Sky）に帰属します。ソースコードは非公開です。

© 2026 Cool Sky. All rights reserved.
