# 概要
* パス： `POST /area/search`
* 機能：対象となるスポットのタイプ、コミュニティバスの経路、上限時間を指定して到達圏検索を実行し、到達可能な範囲をGeoJson形式で返却する
  * 10/5現在、コミュニティバスの経路の考慮は非対応

# 入力
* `target-spots` : list[str]
  * 到達圏検索の起点となるスポットのtypeのリスト
  * キー名称は `target-spot-types` が正しいのでそのうち修正したい
  * 有効なtype一覧は `/area/spots` で取得できる
* `max-minute` : int
  * 到達圏検索を行う際の上限時間[分]
  * 0 <= max-minute <= 120 の範囲で指定する。この範囲外の場合はエラー
* `combus-stops` : list[str]
  * コミュニティバスのバス停列を指定する

# 出力
* spot typeごとに計算結果がdict型式で出力される
  * 以下、単一のspot typeの結果のvalueについて仕様を記載する
* `spots` : list[Spot]
  * 対象のspot typeのスポット一覧
* `reachable` : dict
  * 直下に、さらに下記のキーが格納される。いずれもvalueはPolygon型（GeoJson形式のdict）
    * `original` : Polygon
      * 既存の公共交通＋徒歩の到達圏検索のポリゴン
    * `with-combus` : Polygon
      * コミュニティバスを考慮することで、 `original` では到達できなかったが到達できるようになったエリアのポリゴン
    * `original-score` : int
      * original Polygonでカバーされている人口。国勢調査の結果とポリゴンの重ね合わせによって計算している
    * `with-combus-score` : int
      * with comubus Polygonでカバーされている人口。国勢調査の結果とポリゴンの重ね合わせによって計算している
    * `original-score-rate` : int
      * original-score の総人口に対する割合(%)
    * `with-combus-score-rate` : int
      * with-combus-score` の総人口に対する割合(%)
  * Polygonはspot typeごとにマージされて返却される
  * 到達圏検索における徒歩の移動距離は最大で1000[m]としている
    * 例えばmax-minuteを60分で指定されたとしても、1000m以上歩かないと到達できないエリアはPolygonに含まれない
    * お年寄りは長い時間歩くのは困難なので、交通空白地域の分析においてはこの仕様が自然と考える
  * 到達圏検索においては出発時刻は一律で2025/10/1 10:00出発で計算している

### Spot型
* `lat` : float
  * 緯度。世界測地系 degree表記
* `lon` : float
  * 経度。世界測地系 degree表記
* `type` : str
  * spot typeを表す文字列
* `name` : str
  * spotの名称

# サンプル
### 入力
```

{
    "target-spots": [
        "hospital"
    ],
    "max-minute": 60,
    "combus-stops": [
      "comstop48",
      "comstop35",
      "comstop43",
      "comstop38",
      "comstop47"
    ]
}

```

### 出力
[response.json](https://github.com/user-attachments/files/23428460/response.json)


