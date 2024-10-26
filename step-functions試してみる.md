# step functions検証

## ざっとした概要
- 30秒以上かかる処理で、api gateway経由だとタイムアウトエラーになってしまうlambdaを実行する

![image](https://github.com/user-attachments/assets/74f45172-c2a4-4990-ac99-683586bffd53)

- api gatewayだとタイムアウトエラーになってしまうためstep functionsから実行する（赤枠で囲んだところでstep functionsを呼び出し）

<img width="328" alt="image" src="https://github.com/user-attachments/assets/10020176-facc-442d-aafa-082f09b8dcf9">

- sfn.asl.jsonにてstep functionsのフローを定義し、template.yaml側から読み込んであげる
  - sfn.asl.json側ではlambdaのArnで実行するlambdaを指定し、invokeしている。

![image](https://github.com/user-attachments/assets/0b7da5af-28a5-458a-9cc0-b82b3b7bc4e2)

- api route
  - **/api/hello **
    - 30秒以上かけてhello worldを返すlambdaをstep functionsから起動
  - **/api/good-morning **
    - 30秒以上かけてgood morningを返すlambdaをstep functionsから起動
  - **/api/check-step **
    - lambdaの処理状況監視

## 動作検証
- /api/helloを実行すると、step functionsの実行IDが返ってくる。

![image](https://github.com/user-attachments/assets/1c22b8c1-3c1d-4d86-90f4-a75daa7ef340)

- 上記レスポンスから取得した実行IDをリクエストで投げ、そのIDをもとに実行結果を監視する（進行中）

![image](https://github.com/user-attachments/assets/f7cddcfc-8ca8-41f6-84da-9e8a4ca47779)

- 繰り返しリクエストする（実行完了していたためhello worldが返ってきた）

![image](https://github.com/user-attachments/assets/31018ed5-5654-436a-85e1-a263a2dd56db)

## 結果
30秒以上かかるlambdaの処理もstep functionsから実行すればapi gatewayのタイムアウト制限にひっかからない
