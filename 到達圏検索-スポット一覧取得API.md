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

# サンプル
### レスポンス
```
{
    "result": {
        "spots": [
            {
                "id": "hos1",
                "lat": 36.67323562203093,
                "lon": 137.212407295933,
                "name": "富山市立富山市民病院",
                "type": "hospital"
            },
            {
                "id": "hos2",
                "lat": 36.66056758585597,
                "lon": 137.17481195887558,
                "name": "富山西総合病院",
                "type": "hospital"
            },
            {
                "id": "sho1",
                "lat": 36.66283403781648,
                "lon": 137.17148034531544,
                "name": "フューチャーシティ　ファボーレ",
                "type": "shopping"
            },
            {
                "id": "sho2",
                "lat": 36.700630148411605,
                "lon": 137.21399060274754,
                "name": "マリエとやま",
                "type": "shopping"
            },
            {
                "id": "sho3",
                "lat": 36.67853964071433,
                "lon": 137.23575470083216,
                "name": "グリーンモール山室",
                "type": "shopping"
            },
            {
                "id": "pub1",
                "lat": 36.696062656272225,
                "lon": 137.2137813272164,
                "name": "富山市役所",
                "type": "public-facility"
            }
        ],
        "types": [
            "hospital",
            "shopping",
            "public-facility"
        ]
    },
    "status": "OK"
}

```