---
layout: post
title: "OpenClawとPrometheusで始める監視とアラート設定：WSL2・Linux運用ガイド"
date: 2026-12-24 09:00:00 +0900
tags: [openclaw, prometheus, monitoring, alerting, linux]
description: "WSL2・Linux環境でOpenClawのメトリクスをPrometheusに取り込み、Gatewayの取得失敗を検知するまでの手順を解説します。認証、アラートの動作確認、運用時の注意点も紹介します。"
---

OpenClawを日常の自動化に使うなら、Gatewayの停止や認証エラーに気づける監視が必要です。この記事では、同じWSL2またはLinux環境で動くOpenClawとPrometheusを接続します。

**結論：まずGatewayのメトリクス取得と取得失敗アラートを構成し、ログと検知結果を確認してから監視対象を広げましょう。**

## Background

OpenClawのGatewayが停止したり、依存サービスへの認証が切れたりすると、定期ジョブが期待どおりに動かないことがあります。監視の第一歩として、PrometheusがGatewayのメトリクスを継続して取得できているかを確認します。

OpenClawの公式プラグイン `diagnostics-prometheus` は、Gatewayの認証付きエンドポイントからメトリクスを公開します。Prometheusのアラートルールで異常を検知できますが、メールやチャットへの通知には別途Alertmanagerなどの通知先が必要です。

## Step-by-step

### 1. 前提条件を確認する

ここでは、OpenClaw GatewayとPrometheusを同じWSL2ディストリビューションまたはLinuxホストで実行し、Gatewayが `127.0.0.1:18789` で待ち受けているとします。Prometheusと `promtool` がインストール済みで、Gatewayの読み取り権限を持つトークンを利用できることも前提です。

Prometheusをコンテナで動かす場合、コンテナ内の `127.0.0.1` はGatewayのあるホストを指しません。接続先とトークンファイルのマウント方法を、その構成に合わせて変更してください。

### 2. OpenClawのメトリクスを有効にする

プラグインをインストールして有効化し、Gatewayを再起動します。

```bash
openclaw plugins install @openclaw/diagnostics-prometheus
openclaw plugins enable diagnostics-prometheus
openclaw gateway restart
```

`diagnostics.enabled` はデフォルトの `true` に保ちます。明示的に `false` にしている場合は有効にしてください。設定項目やプラグインの詳細は[OpenClaw公式ドキュメント](https://docs.openclaw.ai/gateway/prometheus)を参照できます。

続いて、Gatewayトークンを環境変数に設定し、エンドポイントを確認します。トークンは画面共有やシェル履歴に残さないよう、対話的に入力します。

```bash
read -r -s -p "Gateway token: " OPENCLAW_GATEWAY_TOKEN
echo
export OPENCLAW_GATEWAY_TOKEN

curl --fail --silent --show-error \
  -H "Authorization: Bearer ${OPENCLAW_GATEWAY_TOKEN}" \
  http://127.0.0.1:18789/api/diagnostics/prometheus
```

認証に成功すると、Prometheus形式のテキストが返ります。応答が空の場合は診断設定とプラグインの有効状態を確認し、Gatewayでイベントを発生させてから再確認してください。

### 3. Prometheusの取得設定を作る

以下は、現在のユーザーでPrometheusを起動するための最小構成です。既存のPrometheusサービスを使う場合は、そのサービスが読み取れる場所にトークンを置き、既存の設定へ `scrape_configs` を追加してください。

```bash
mkdir -p "$HOME/openclaw-monitoring"
chmod 700 "$HOME/openclaw-monitoring"

# 環境変数に設定したトークンを、所有者だけが読めるファイルに保存する
umask 077
printf '%s' "$OPENCLAW_GATEWAY_TOKEN" > "$HOME/openclaw-monitoring/gateway-token"
unset OPENCLAW_GATEWAY_TOKEN
```

`~/openclaw-monitoring/prometheus.yml` を作成します。`credentials_file` は環境変数を展開しないため、以下の `/home/your-user` を実際のホームディレクトリの絶対パスに置き換えてください。

```yaml
global:
  scrape_interval: 30s
  evaluation_interval: 30s

rule_files:
  - openclaw-alerts.yml

scrape_configs:
  - job_name: openclaw
    metrics_path: /api/diagnostics/prometheus
    authorization:
      credentials_file: /home/your-user/openclaw-monitoring/gateway-token
    static_configs:
      - targets: ["127.0.0.1:18789"]
```

### 4. 取得失敗のアラートを設定する

`~/openclaw-monitoring/openclaw-alerts.yml` を作成します。Gatewayへの接続失敗や認証エラーなどにより、メトリクスを取得できない状態が2分間続くと発火します。

```yaml
groups:
  - name: openclaw
    rules:
      - alert: OpenClawScrapeFailed
        expr: up{job="openclaw"} == 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "OpenClawのメトリクスを取得できません"
          description: "Gatewayの稼働状態、接続先、認証情報を確認してください。"
```

設定を検証してから、Prometheusを起動します。既存のPrometheusサービスを利用している場合は、設定を検証したうえで、そのサービスの手順に従って再読み込みしてください。

```bash
cd "$HOME/openclaw-monitoring"

promtool check config prometheus.yml
promtool check rules openclaw-alerts.yml

# このターミナルでPrometheusを起動する
prometheus \
  --config.file=prometheus.yml \
  --storage.tsdb.path=./data \
  --web.listen-address=127.0.0.1:9090
```

ブラウザで `http://127.0.0.1:9090/targets` を開き、OpenClawの状態が `UP` であることを確認します。検索画面で `up{job="openclaw"}` を実行し、値が `1` になることも確認できます。

### 5. アラートを検証する

検証可能な環境でGatewayを一時停止し、Prometheusの `/alerts` 画面で `OpenClawScrapeFailed` が `pending` を経て `firing` になることを確認します。確認後はGatewayを再起動し、ターゲットが `UP` に戻ることを確かめてください。

この設定だけでは外部への通知は送られません。通知が必要なら、[Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)を別途設定し、実際の通知先まで届くことを検証します。

## Common pitfalls

- **認証エラーで取得できない**：`/targets` のエラーを確認します。`401` ならトークン、`403` なら読み取り権限を確認し、トークンを更新した場合はファイルも更新します。
- **PrometheusからGatewayに接続できない**：Gatewayの待ち受けアドレスとポートを確認します。特にコンテナ内の `127.0.0.1` はホスト自身を指さないため、到達可能なアドレスを設定してください。
- **メトリクスの応答が空になる**：`diagnostics.enabled` が `false` でないことと、`openclaw plugins list --enabled` にプラグインが表示されることを確認します。イベント発生後に再度取得します。
- **WSL2が停止すると監視も止まる**：Windowsの終了やWSLの停止中は、同じ環境内のPrometheusもアラートを評価できません。常時監視が必要なら、別ホストからの監視も検討してください。
- **ジョブの成否まで監視できたと思い込む**：`up` が示すのはメトリクス取得の成否です。定期ジョブの実行結果や依存サービスの状態は、ログや追加のメトリクスで別途確認します。

## Summary

まずはOpenClawの認証付きメトリクスをPrometheusで取得し、取得失敗をアラートとして検知します。停止と復旧を試してから通知先を接続し、ジョブの失敗や依存サービスなど、運用に必要な監視を段階的に追加しましょう。