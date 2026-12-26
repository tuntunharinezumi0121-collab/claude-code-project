# claude-code-project

## line-inbox
公式LINEの新着メッセージを受け取り、AIが読めるようにする受信箱です(Cloudflare Workers + D1)。LINEへ送信する機能はありません。

- `line-inbox/worker.js`：本体
- `line-inbox/sakae/worker.js`：2つ目のアカウント用
- `line-inbox/手順.md`：設定手順
- テスト：`cd line-inbox && npm install && npm test`

このリポジトリは公開です。鍵、チャネルシークレット、受信箱のアドレス、お客様の情報は入れないでください。
