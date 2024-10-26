# step functions検証

## 概要
- 30秒以上かかる処理で、api gateway経由だとタイムアウトエラーになってしまうlambdaを実行する

![image](https://github.com/user-attachments/assets/74f45172-c2a4-4990-ac99-683586bffd53)

- api gatewayだとタイムアウトエラーになってしまうためstep functionsから実行する（赤枠で囲んだところでstep functionsを呼び出し）

<img width="328" alt="image" src="https://github.com/user-attachments/assets/10020176-facc-442d-aafa-082f09b8dcf9">

- sfn.asl.jsonにてstep functionsのフローを定義し、template.yaml側から読み込んであげる
  - sfn.asl.json側ではlambdaのArnで実行するlambdaを指定し、invokeしている。

![image](https://github.com/user-attachments/assets/0b7da5af-28a5-458a-9cc0-b82b3b7bc4e2)
