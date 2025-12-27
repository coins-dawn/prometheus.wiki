# 概要
* パス `GET /combus/stop-sequences`
* 機能
  * スポット、時間上限、徒歩距離上限ごとの、最適なバス停の列を返却する
  * ここで返却されたバス停の列を、そのまま到達圏探索APIの `combus-stops` に入れる想定
* 備考
  * 時間上限：30, 40, 50, 60, 70, 80, 90[分]
  * 徒歩距離上限：500, 1000[m]

# 入力
* なし

# 出力
* `best-combus-stop-sequences` list[StopSequence]
  * スポット、時間上限、徒歩距離上限ごとの、最適なバス停の列の情報

### StopSequence型
* `spot` : str
  * 対象となるスポット
* `time-limit-m` : int
  * 時間上限
* `walk-distance-limit-m` : int
  * 徒歩距離上限[m]
* `stop-sequence` : str
  * コミュニティバスのバス停キーの列
* `score` : int
  * 当該の上限時間、徒歩距離上限、コミュニティバスで到達圏を行った場合の、 `with-combus` ポリゴンのスコア

# サンプル
### 入力
* なし

### 出力
[response.json](https://github.com/user-attachments/files/24355134/response.json)
