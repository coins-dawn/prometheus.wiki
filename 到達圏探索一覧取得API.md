# 概要
* パス `GET /area/search/all`
* コミュニティバスを利用しない到達圏検索の結果を、すべてのspot type, 上限時間ごとに返却する
  * 時間は30分～120分で10分刻み
* レスポンスにかなり時間がかかる（10秒～20秒）のでそのつもりで...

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
* `spot-type` : str
  * スポットタイプ
* `time-limit` : int
  * 上限時間[分]

# サンプル
### レスポンス
[all.json](https://github.com/user-attachments/files/23390482/all.json)