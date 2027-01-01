---
layout: post
title: "OpenClaw REST APIで始めるカスタム連携：WSL2・Linuxでの設定と運用"
date: 2027-01-01 09:00:00 +0900
tags: [openclaw, api, wsl2, linux, automation]
description: "WSL2・Linux環境でOpenClawのHTTP APIを有効にし、curlでカスタム連携を検証する手順を解説します。認証、ログ確認、定期実行時の注意点も紹介します。"
---

毎日の運用タスクを自動化すると、実行漏れや手順のばらつきを減らせます。この記事では、OpenClawのHTTP APIをWSL2またはLinuxから呼び出し、応答を確認するところまでを扱います。

**結論：最小構成でAPIを呼び出し、ログと応答を確認してから、自動化の範囲を段階的に広げましょう。**

## Background

OpenClaw Gatewayは、OpenAI互換のChat Completions APIを提供できます。このエンドポイントはデフォルトでは無効で、有効化すると通常のエージェント実行と同じ設定や権限でリクエストが処理されます。詳しくは[公式ドキュメント](https://docs.openclaw.ai/gateway/openai-http-api)を参照してください。

最初の成功条件は、「ローカルからAPIにリクエストを送り、要約の応答を受け取れること」とします。定期実行や外部サービスへの通知は、手動での検証が終わってから追加します。

## Step-by-step

### 1. Gatewayと認証情報を準備する

OpenClawがインストールされ、Gatewayが起動している環境を用意します。以下の例は、Gatewayが同じLinux環境の `127.0.0.1:18789` で待ち受け、トークン認証を使用していることを前提とします。

トークンはGatewayの設定済みトークンを使います。設定方法は[Gateway設定のFAQ](https://docs.openclaw.ai/help/faq/config-basics)を確認してください。

### 2. HTTPエンドポイントを有効にする

OpenClawの設定ファイル `~/.openclaw/openclaw.json` の既存の `gateway` 設定に、次の設定を追加します。`OPENCLAW_CONFIG_PATH` を指定している場合は、そのファイルを編集してください。

```json5
{
  gateway: {
    http: {
      endpoints: {
        chatCompletions: {
          enabled: true,
        },
      },
    },
  },
}
```

上記は追加する設定部分の例です。既存の設定ファイルを丸ごと置き換えず、すでにある項目と統合してください。設定の反映後に接続できない場合は、Gatewayの状態とログを確認します。

Gatewayのトークンは強い権限を持つ認証情報です。信頼できるプロセスにのみ渡し、Gatewayやトークンを不用意に外部公開しないでください。認証方式と権限の詳細は[APIのセキュリティに関する説明](https://docs.openclaw.ai/gateway/openai-http-api)を参照できます。

### 3. APIを呼び出す

Gatewayのトークンを対話的に入力し、モデル一覧を取得します。入力値は画面に表示されません。

```bash
read -r -s -p "Gatewayトークン: " OPENCLAW_GATEWAY_TOKEN
printf '\n'

curl --fail-with-body --silent --show-error \
  http://127.0.0.1:18789/v1/models \
  -H "Authorization: Bearer ${OPENCLAW_GATEWAY_TOKEN}"
```

応答に `openclaw/default` が含まれることを確認します。続いて、同じシェルで要約をリクエストします。

```bash
curl --fail-with-body --silent --show-error \
  http://127.0.0.1:18789/v1/chat/completions \
  -H "Authorization: Bearer ${OPENCLAW_GATEWAY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openclaw/default",
    "messages": [
      {
        "role": "user",
        "content": "次の運用メモを一文で要約してください：バックアップは成功。ディスク使用率は70%。"
      }
    ]
  }'
```

JSON応答の `choices[0].message.content` に要約が含まれることを確認します。スクリプトに組み込む場合は、HTTPステータスと応答の両方を検証し、トークンや機密情報をログに出力しないようにします。

このAPIは、デフォルトではリクエストごとに新しいセッションを開始します。会話を継続する連携では、会話単位で同じ `user` 値を指定します。[公式ドキュメント](https://docs.openclaw.ai/gateway/openai-http-api)

### 4. ログを確認し、定期実行へ広げる

手動実行が成功したら、Gatewayのログと応答を確認します。失敗時は、認証、Gatewayの稼働状況、モデル提供元への接続を順に調べてから再実行します。

定期実行する場合は、実行時刻とタイムゾーン、実行環境へのトークンの渡し方、失敗時の通知先を先に決めます。外部サービスを更新する処理に広げる場合は、再実行による二重処理も防げるように設計しましょう。

## Common pitfalls

- **認証エラーが発生する**：クライアントが送るトークンと、Gatewayに設定されたトークンが一致しているか確認します。トークンをログやリポジトリに保存しないようにします。
- **エンドポイントに接続できない**：Gatewayが起動しているか、ポートと `chatCompletions.enabled` の設定が正しいか確認します。WSL2では、まずGatewayと同じLinux環境内から `127.0.0.1` に接続して切り分けます。
- **APIは応答するが要約に失敗する**：Gatewayのログを確認し、モデル提供元の認証情報や、利用しているローカルLLMなどの稼働状況を調べます。
- **定期実行の時刻がずれる**：スケジューラが使用するタイムゾーンを確認し、日本時間で実行する場合は `Asia/Tokyo` を明示できる設定を使います。
- **WSL2の停止中に処理が動かない**：WindowsのスリープやWSL2の停止を含め、予定時刻に実行環境が稼働していることを確認します。常時実行が必要な場合は、稼働を維持できる環境を選びます。

## Summary

OpenClawのカスタム連携は、GatewayのHTTPエンドポイントを有効にし、ローカルから小さなリクエストを送るところから始められます。

応答とログを確認し、認証や依存サービスの問題を切り分けられる状態にしてから、定期実行や通知を追加しましょう。