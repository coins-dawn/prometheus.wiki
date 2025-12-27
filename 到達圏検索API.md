# 概要
* パス： `POST /area/search`
* 機能：対象となるスポット、コミュニティバスの経路、時間上限、徒歩距離上限を指定して到達圏検索を実行し、到達可能な範囲をGeoJson形式で返却する

# 入力
* `target-spot` : str
  * 到達圏検索の起点となるスポットのキー
  * 有効なスポットの一覧は `/area/spots` で取得できる
* `max-minute` : int
  * 到達圏検索を行う際の時間上限[分]
  * 30, 40, 50, 60, 70, 80, 90 のいずれかで指定する
* `max-walk-distance` : int
  * 到達圏検索を行う際の徒歩距離上限[m]
  * 500, 1000のいずれかで指定する
* `combus-stops` : list[str]
  * コミュニティバスのバス停列を指定する

# 出力
* `result` 直下に `area` `combus` の二つのオブジェクトが出力される

### area
* `spots` : list[Spot]
  * 入力の `target-spot` に相当するスポットのオブジェクトのみが入ったリスト
* `reachable` : dict
  * 直下に、さらに下記のキーが格納される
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
      * with-combus-score の総人口に対する割合(%)
  * 到達圏検索においては出発時刻は一律の時刻としている
* `route-pairs`: list[dict]
  * コミュニティバスの利用によって新たに到達可能となったいずれかの地点を目的地としたサンプル経路のリスト
  * 次のキーを持つdictのリストとして返却される
    * `original` : Route
      * 既存の公共交通＋徒歩の経路。所要時間が、指定した上限を超える経路になっている
    * `with-combus` : Route
      * 既存の公共交通＋徒歩＋コミュニティバスの経路。所要時間が、指定した上限以下の経路になっている

### combus
* `section-list`: list
  * コミュニティバスを構成する区間（隣接するバス停間の区間）のリスト
* `stop-list`: list
  * コミュニティバスを構成するバス停のリスト
* NOTE
  * コミュニティバスは必ず周回するので、section-listとstop-listの数は等しい
  * section-list[i]の出発バス停はstop-list[i], 到着バス停はstop-list[i+1]
    * ただし最後の区間の場合は到着バス停がstop-list[0]になるので注意

### Spot型
* `lat` : float
  * 緯度。世界測地系 degree表記
* `lon` : float
  * 経度。世界測地系 degree表記
* `type` : str
  * spot typeを表す文字列
* `name` : str
  * spotの名称

### Route型
* `duration-m` : int
  * 所要時間の合計[分]
* `distance-m` : int
  * 移動距離の合計[m]
* `walk-distance-m` : int
  * 経路全体の徒歩距離[m]
* `geometry` : str
  * 経路全体の形状。Google Polyline形式
* `from` : dict
  * 出発地点を表すdict
  * `name` と `coord` をキーにもつ。`name` は固定で `Origin`
    * 出発地点は何らかのスポット（病院など）なので、その名前を `name` に詰めたほうがいいかも
* `to` : dict
  * 目的地点を表すdict
  * `name` と `coord` をキーにもつ。`name` は固定で `Destination`
    * 目的地点は住所とかを `name` に詰めたほうがいいかも
* `sections` : list[Section]
  * 経路を構成する区間のリスト

### Section型
* `mode` : str
  * 移動手段。以下のいずれか
    * `walk` : 徒歩
    * `bus` : 通常のバス
    * `combus` : コミュニティバス
    * `tram` : 電車
* `distance-m` : int
  * 移動距離[m]
* `duration-m` : int
  * 所要時間[分]
* `from` : dict
  * 出発地点を表すdict
* `to` : dict
  * 目的地点を表すdict
* `geometry` : str
  * 当該の区間の形状。Google Polyline形式

# サンプル
### 入力
```
{
  	"target-spot": "sho1",
    "max-minute": 40,
    "max-walk-distance": 1000,
    "combus-stops": [
                "comstop1",
                "comstop97",
                "comstop87",
                "comstop39",
                "comstop3",
                "comstop60"
    ]
}
```

### 出力
[response.json](https://github.com/user-attachments/files/24355078/response.json)
