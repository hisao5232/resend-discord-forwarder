# Mail Webhook to Discord
Resend の Inbound Webhook を受け取り、メールの内容（送信元、件名、本文）を Discord チャンネルに転送する Flask アプリケーションです。

## 機能
- Resend API を利用した受信メール本文の動的取得
- Discord へのリッチなメッセージ通知
- Docker 化による簡単デプロイ
- Traefik 経由の HTTPS 通信に対応

## セットアップ手順

### 1. 環境変数の設定
`.env` ファイルを作成し、以下の値を設定してください。

```
DOMAIN=example.com
DISCORD_WEBHOOK=[https://discord.com/api/webhooks/](https://discord.com/api/webhooks/)...
RESEND_API_KEY=re_...
```
## 2. インフラ側の準備
​このアプリは共通ネットワーク traefik-public を使用します。事前にインフラ側でネットワークを作成しておいてください。
​
## 3. 起動
```
docker compose up -d --build
```

## エンドポイント
​POST /inbound: Resend の Webhook 設定画面でこのパスを指定してください。
(例: https://resend-mail.${DOMAIN}/inbound)

## ​技術スタック
​- Python 3.12 (Flask)
​- Docker / Docker Compose
​- Traefik (Reverse Proxy)
​
