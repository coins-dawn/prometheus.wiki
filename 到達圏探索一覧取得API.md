# 概要
* パス `GET /area/search/all`
* コミュニティバスを利用しない到達圏検索の結果を、すべてのspot, 時間上限、徒歩距離上限ごとに返却する
  * 時間上限：30, 40, 50, 60, 70, 80, 90[分]
  * 徒歩距離上限：500, 1000[m]
* spotの数をKとすると、（時間上限数）×（徒歩距離上限数）× K = 7 × 2 × K = 14K 個の結果がリストで返却される

# 入力
* なし

# 出力
* `reachables` : list[Reachable]
  * 到達圏検索の結果のリスト

### Reachable構造体
* `polygon` : polygon
  * 到達圏ポリゴン
* `score` : int
  * 到達圏検索のスコア。ポリゴンと共通部分のあるメッシュの人口の和
* `spot` : str
  * スポットオブジェクト
* `time-limit` : int
  * 時間上限[分]
* `walk-distance-limit` : int
  * 徒歩距離上限[m]

# サンプル
### レスポンス
[response.json](https://github.com/user-attachments/files/24355127/response.json)
