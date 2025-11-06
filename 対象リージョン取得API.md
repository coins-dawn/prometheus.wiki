# 概要
* パス `GET /target-region`
* サービスの対象となるリージョン（南西の緯度経度、北東の緯度経度）を返却する
* バックエンドにおけるあらゆる計算はこの範囲内で行われる

# 入力
* なし

# 出力
* `north-east` : Coord
  * 対象リージョンの北東を表す座標
* `south-west` : Coord
  * 対象リージョンの南西を表す座標

### Coord型
* `lat` : float
  * 緯度。世界測地系度分秒
* `lon` : float
  * 経度。世界測地系度分秒

# サンプル
```
{
    "result": {
        "north-east": {
            "lat": 36.79659576973084,
            "lon": 137.3963186386241
        },
        "south-west": {
            "lat": 36.550071366242115,
            "lon": 137.05662344824745
        }
    },
    "status": "OK"
}
```

上記が表しているエリアは次の通り。富山市の市街地全体くらい。
<img width="1032" height="723" alt="スクリーンショット 2025-11-06 170506" src="https://github.com/user-attachments/assets/e44028e9-f8b8-4c06-abd2-12f3bd709e0d" />
