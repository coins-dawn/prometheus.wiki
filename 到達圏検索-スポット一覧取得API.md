# 概要
* パス `GET /area/spots`
* 機能
  * 到達圏検索APIで `target-spots` に指定可能なspot typeの一覧と、それぞれに属する具体的なspotを一覧で返却する
* 備考
  * 現状はgoogle mapでいくつかの地点を適当にあつめている
  * そのうちオープンデータ（OSM?）からごそっともってくるようにしたい

# 入力
* なし

# 出力
* `spots` : list[Spot]
  * spot一覧
* `types` : list[str]
  * spot type一覧

### Spotクラス
* `id` : str
  * 対象spotのid。バックエンドの内部的にはこの値でスポットを特定する
* `lat` : float
  * 緯度。世界測地系degree表記
* `lon` : float
  * 経度。世界測地系degree表記
* `name` : str
  * スポット名称
* `type` : str
  * spot type