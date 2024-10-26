# api gatewayのタイムアウト
## サーバーレスアーキテクチャでネックなところと、現状のタイムアウト回避方法
- api gatewayの30秒制限の縛りが厳しい
- api gatewayの制限を回避するために状態監視APIを独自に実装することもできるが、長時間を要するAPIの処理結果はDBやストレージに一時保存しておいて、監視APIで処理が完了したことがわかったときに返してあげる必要がある。クライアントからのリクエストに対して直接返せないのが手間
  - また、一時保存したデータを削除するのをバッチ処理で行うのも手間に感じる

# もっと良い方法がある？
情報収集してみたところ、step functionsというものがあることが分かった。
- 以下の記事がちょうど求めていた要件と一致したので参考になった。
  - https://dev.classmethod.jp/articles/apigateway-stepfunctions-asynchronous/
- フロー概要

![image](https://github.com/user-attachments/assets/9a961479-fcbf-4234-bff8-b83c7d6c38a9)
