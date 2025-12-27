# 概要
* パス `GET /combus/stop-sequences`
* 機能
  * スポット、時間上限、徒歩距離上限ごとの、最適なバス停の列を返却する
  * ここで返却されたバス停の列を、そのまま到達圏探索APIの `combus-stops` に入れる想定
* 備考
  * 時間上限：30, 40, 50, 60, 70, 80, 90[分]
  * 徒歩距離上限：500, 1000[m]

# サンプル
### 入力
* なし

### 出力
[response.json](https://github.com/user-attachments/files/24355134/response.json)
