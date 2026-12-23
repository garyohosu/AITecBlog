---
layout: post
title: "OpenClawとPrometheusで始める監視とアラート設定"
date: 2026-12-23 09:00:00 +0900
tags: [openclaw, prometheus, monitoring, alerting]
description: "OpenClawのメトリクスをPrometheusで収集し、Gatewayへの接続失敗を検知するアラートを設定します。認証や動作確認のポイントも解説します。"
---

OpenClawで定期的なタスクを運用するなら、ジョブの結果に加えて、Gatewayからメトリクスを取得できているかも確認したいところです。

結論: OpenClawとPrometheusの監視は、Gatewayへの接続監視から始め、ログとアラートを検証しながら段階的に広げるのが近道です。

## Background

Gatewayの停止や認証エラーが起きると、OpenClawを使った運用タスクに影響が出る可能性があります。Prometheusでメトリクスの取得状態を監視すれば、異常に気づくための入口を作れます。

この記事では、OpenClaw GatewayとPrometheusが同じホストで動作する構成を例にします。まず「PrometheusがGatewayのメトリクスを取得できない状態が2分間続いたらアラートを発火する」ことを目標にします。

この監視だけでは、個々のジョブが予定どおりに成功したことまでは分かりません。ジョブの実行結果や依存サービスの状態は、別途ログや専用の監視で確認します。

## Step-by-step

### 1. OpenClawのメトリクスを有効にする

OpenClawの公式プラグインをインストールして有効にし、Gatewayを再起動します。`diagnostics.enabled` が `false` に設定されている場合は、`true` に変更してください。

```bash
openclaw plugins install @openclaw/diagnostics-prometheus
openclaw plugins enable diagnostics-prometheus
openclaw gateway restart
```

Gatewayトークンを環境変数に設定したうえで、メトリクスを取得できるか確認します。以下はGatewayがローカルの `18789` ポートで待ち受けている場合の例です。

```bash
curl --fail \
  -H "Authorization: Bearer $OPENCLAW_GATEWAY_TOKEN" \
  http://127.0.0.1:18789/api/diagnostics/prometheus
```

このエンドポイントにはGateway認証が必要です。設定や権限の詳細は、[OpenClawのPrometheusメトリクスのドキュメント](https://docs.openclaw.ai/gateway/prometheus)を参照してください。

### 2. Prometheusの収集設定を作る

Prometheusと付属の `promtool` がインストール済みであることを前提に、以下の内容を `prometheus.yml` として保存します。トークンはPrometheusから読み取れるファイルに保存し、そのパスを `credentials_file` に指定してください。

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
      credentials_file: /etc/prometheus/openclaw-gateway-token
    static_configs:
      - targets: ["127.0.0.1:18789"]
```

トークンファイルはPrometheusの実行ユーザーだけが読めるように権限を制限し、リポジトリには含めないでください。Prometheusを別のコンテナやホストで動かす場合、`127.0.0.1` はPrometheus自身を指すため、Gatewayに到達できるアドレスに変更します。

### 3. アラートルールを設定する

同じディレクトリに `openclaw-alerts.yml` を作成します。`up` はPrometheusが各ターゲットへの収集に成功すると `1`、失敗すると `0` になるメトリクスです。

{% raw %}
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
          description: "{{ $labels.instance }} への収集が2分間失敗しています。Gateway、認証、ネットワークを確認してください。"
```
{% endraw %}

`for: 2m` は、条件が2分間継続した後にアラートを発火させる設定です。短時間の再起動による通知を抑えられますが、その分、異常を知らせるまで時間がかかります。

### 4. 設定とアラートを検証する

設定ファイルとルールファイルを検証してから、Prometheusを起動します。既存のPrometheusを利用している場合は、既存設定に必要な項目を追加し、検証後に設定を再読み込みしてください。

```bash
promtool check config prometheus.yml
promtool check rules openclaw-alerts.yml
prometheus --config.file=prometheus.yml
```

Prometheusの画面 `http://localhost:9090` で **Status → Targets** を開き、`openclaw` が `UP` であることを確認します。クエリ画面で `up{job="openclaw"}` を実行し、値が `1` になることも確認してください。

アラートの動作確認では、保守時間中にGatewayを停止するなどして収集失敗を発生させます。Prometheusの **Alerts** 画面で、最初に待機状態となり、2分以上継続すると発火することを確認したら、Gatewayを復旧してください。

Prometheusのアラート画面で発火を確認できても、それだけではメールやチャットには通知されません。外部通知が必要な場合は、[Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)を別途設定し、通知先までテストします。

## Common pitfalls

- **認証エラーで収集できない**: HTTP `401` の場合はトークンを確認します。`403` で `operator.read` の不足が示された場合は、収集に使う権限を確認してください。
- **収集先のアドレスが違う**: コンテナ内の `127.0.0.1` はホスト上のGatewayを指しません。Prometheusの実行場所から到達できるアドレスを設定し、Targets画面でエラーを確認します。
- **メトリクスが空になる**: `diagnostics.enabled` が `false` になっていないか、プラグインが有効かを確認します。イベント発生後に現れるメトリクスもあります。
- **監視の成功をジョブの成功と取り違える**: `up == 1` はメトリクスの取得成功を示すだけです。定期ジョブの実行履歴、ログ、依存サービスの状態も確認してください。
- **アラートは発火するが通知が届かない**: Alertmanagerの接続先、通知ルート、受信先を確認し、実際の障害を模したテストで配送まで検証します。

## Summary

OpenClawのPrometheusプラグインを有効にし、認証付きでメトリクスを収集すれば、Gatewayへの接続失敗をアラートとして検知できます。まずは `up` の監視と復旧テストを確立し、その後、ジョブの失敗やモデル呼び出しなど、運用上重要な指標へ監視を広げていきましょう。