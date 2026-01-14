# TikLurker
TikTokのウェブ版において他者のプロフィールを閲覧した際に足跡をつけないための拡張機能
# TikTok Silent Viewer (No Footprints)

<p align="center">
  <img src="https://img.shields.io/badge/Status-Experimental-orange" alt="Status">
  <img src="https://img.shields.io/badge/Manifest-V3-blue" alt="Manifest V3">
</p>

## ⚠️ 免責事項 (Disclaimer) - 必ずお読みください

**本ツールは教育および研究目的で公開されている実験的なプロジェクトです。**
本ソフトウェアの使用によって生じたいかなる損害、トラブル、アカウントの制限（凍結・シャドウバン等）について、開発者は一切の責任を負いません。

ご利用は全て**自己責任**でお願いいたします。

- 本ツールは TikTok (ByteDance Ltd.) の公式アプリではありません。
- TikTokの仕様変更により、予告なく機能しなくなる可能性があります。
- 足跡がつかないことを100%保証するものではありません。

---

## 概要 (Overview)

TikTokウェブ版（ブラウザ）において、ログイン状態を維持したまま、**プロフィール閲覧履歴（足跡）や行動ログの送信をブロックする**ためのChrome拡張機能です。

通常、TikTokは閲覧時にバックグラウンドで `mon.tiktokv.com` や `tea.tiktok.com` といったログ収集サーバーへ通信を行います。本拡張機能は、`declarativeNetRequest` APIを使用し、これらのテレメトリ通信のみをネットワーク層で遮断します。

## 機能 (Features)

- **テレメトリのブロック**: 足跡や行動追跡に関連する主要なAPIリクエストを遮断。
- **ログイン維持**: 認証用Cookieやメインのコンテンツ取得（動画・プロフィール表示）は阻害しません。
- **軽量・高速**: 余計なスクリプトを注入せず、ブラウザ標準のフィルタリング機能のみを使用。

## 仕組み (Technical Details)

Manifest V3の `declarativeNetRequest` を使用し、以下のドメインへの通信をブロックしています。これらは主に行動ログ、アナリティクス、モニタリングに使用されるドメインです。

- `mon.tiktokv.com`
- `tea.tiktok.com`
- `log.tiktokv.com`
- `libra.tiktokv.com`

**注意**: プロフィール情報を取得する `GET` リクエスト自体はブロックしないため、画面は正常に表示されますが、「見ました」という報告（`POST`）だけがサーバーに届かなくなる仕組みです。

## インストール方法 (Installation)

本拡張機能はChromeウェブストアには公開していません。以下の手順で手動インストールしてください。

1. このリポジトリを [ZIPでダウンロード](archive/main.zip) して解凍するか、`git clone` してください。
2. Google Chrome (または Brave, Edge 等のChromium系ブラウザ) を開きます。
3. アドレスバーに `chrome://extensions/` と入力して移動します。
4. 右上の **「デベロッパーモード (Developer mode)」** をONにします。
5. **「パッケージ化されていない拡張機能を読み込む (Load unpacked)」** をクリックします。
6. 手順1で用意したフォルダ（`manifest.json` が入っているフォルダ）を選択します。

## 使用方法 (Usage)

インストール後、拡張機能は自動的に有効になります。特別な操作は必要ありません。
TikTokウェブ版を閲覧する際、自動的にログ送信リクエストがブロックされます。

### 動作確認
Chromeの「デベロッパーツール (F12)」 > 「Network」タブを開き、TikTokを操作した際に `tea.tiktok.com` などの通信が赤字で `(blocked)` となっていれば正常に動作しています。

## 既知の制限とリスク (Limitations & Risks)

- **サーバー側の仕様変更**: TikTok側が「プロフィールデータの取得リクエスト」そのものを足跡のトリガーに変更した場合、本ツールによる回避は不可能になります。
- **UIへの影響**: ログ送信が失敗することで、一部のUI（おすすめフィードの精度など）に影響が出る可能性があります。
- **100%の匿名性ではない**: IPアドレスや基本的なアクセスログはWebサーバーに残るため、完全に存在を消せるわけではありません。あくまで「足跡機能」への対策です。

## License

[MIT License](LICENSE)
