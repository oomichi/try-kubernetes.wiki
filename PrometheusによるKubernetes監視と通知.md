[Monitoring Kubernetes with Prometheus and Alertmanager: Setting up alearts with Slack integration](https://awsmorocco.com/monitoring-kubernetes-with-prometheus-and-alertmanager-setting-up-alerts-with-slack-integration-b6e6413b1120) の意訳

このチュートリアルでは、異常を Slack チャネルに通知するために PrometheusルールとAlertmanagerをどのように設定するのかを学ぶ。
Prometheus は Kubernetes エコシステムにおいて有名な監視と異常検知ソリューションである。
Alertmanagerは異常通知を管理する。Slack と統合することで、Kubernetesクラスタにおける、いかなる障害や異常をリアルタイムの通知を受けることが可能となる。
では、始めていきましょう。

目次
---
1. 前提条件
2. Prometheus ルールの設定
3. Alertmanagerの設定
4. Slackとの統合
5. セットアップのテスト
6. 最後に

前提条件
-------
- Kubernetesクラスタへのアクセス
- Prometheus と AlertmanagerのKubernetesクラスタへのインストール
- Kubernetesに関する基本知識

Prometheus ルールの設定
-------
Prometheusルールは、Prometheusによって収集されたメトリックスを基にアラートを生成する条件を定義する。
この例では、PrometheusRuleリソースを作成している。

```
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: z4ck404-alerts
  namespace: monitoring
spec:
  groups:
  - name: blackbox.alerts
    rules:
    - alert: backbox probe check failed! 
      expr: |
        probe_success != 1
      for: 2m
      labels:
        severity: warning
        namespace: monitoring
      annotations:
        summary:  BlackBox prob check failed. Service might be down
        description: 'Target {{`{{`}} printf "%v" $labels.target {{`}}`}} probe is down.'
```
これは下記のような例だ。
- spec セクションにおいて、rule groupsを含んでいる。これはルールのリストを含んでいる。
- blackbox.alerts という名のルールを定義している。probe_successが1かどうかをチェックしている。
- アラート時間として2分を指定し、そのアラートのためにlabelsとannnotationsを定義している。

Alertmanagerの設定
-------
Alertmanagerは異なるReceiversへのアラートのルーティングと送信を処理する。
このステップでは、Alertmanagerを設定するために AlertmanagerConfigリソースを作成する。
```
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: z4ck404-alertmanagerconfig
spec:
  route:
    groupBy: ['alertname', 'job']
    groupWait: 10s
    groupInterval: 5m
    repeatInterval: 12h
    continue: true
    matchers:
      - name: severity
        matchType: "="
        value: "warning"
    receiver: slack
  receivers:
    - name: slack
      slackConfigs:
        - channel: "#alerts"
          apiURL:
            key: slack_webhook
            name: alertmanager-slack-notification
          sendResolved: true
          title: >-
            {{`{{`}} if eq .Status "firing" {{`}}`}}:fire: *FIRING* {{`{{`}} else {{`}}`}}:ok_hand: *RESOLVED* {{`{{`}} end {{`}}`}}
          text: >-
            {{`{{`}} range .Alerts {{`}}`}}
                {{`{{`}} if .Annotations.summary {{`}}`}}*Alert:* {{`{{`}} .Annotations.summary {{`}}`}} - `{{`{{`}} .Labels.severity {{`}}`}}`{{`{{`}} end {{`}}`}}
                {{`{{`}} if .Annotations.description {{`}}`}}*Description:* {{`{{`}} .Annotations.description {{`}}`}}{{`{{`}} end {{`}}`}}
                *Details:*
                {{`{{`}} range .Labels.SortedPairs {{`}}`}} • *{{`{{`}} .Name {{`}}`}}:* `{{`{{`}} .Value {{`}}`}}`
                {{`{{`}} end {{`}}`}}
            {{`{{`}} end {{`}}`}}
          footer: "z4ck404-alertmanager"
```
これは下記のような例だ。
- specセクションにおいて、アラートのためのrouting rulesを定義した。
- groupBy フィールドによって、通知におけるアラートのグループ化をどのように行うのかを決める。
- groupWait, groupInterval, repeatInterval において、タイミングに関連した設定を行う。
- matchers セクションはLabelの値をベースにアラートをフィルタリングする。
- receiverフィールドにおいて、該当するアラートのために使う receiverを指定する。
- receivers配下にて、slackというreceiverを定義している。これはSlack固有の設定だ。

Slackとの統合
-------
Slackチャネルでアラートを受信するため、正しいSlack webhoook URLをAlertmanagerを設定する。
そのwebhook URLを格納する Secretリソースを作成する。
```
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-slack-notification
type: Opaque
data:
  slack_webhook: "https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX"
```
これは下記のような例だ。
- dataセクションに、Slack webhook URLをBase64エンコーディングを使ってエンコードし、格納する。

セットアップのテスト
-------

最後に
-------
