# 概要
* パス `GET /target/mesh`
* 対象リージョン中のメッシュの情報を取得する
* 対象リージョン取得API（ `/target/region` ）と `population-mesh.json` があれば、このAPIを使わなくても同等の情報は取得できる
  * が、利便性のために整備してみた

# 入力
* なし

# 出力
* 出力は `Mesh` の構造体

### Mesh
* `population` : int
  * 対象メッシュの人口
* `mesh_code` : str
  * 対象メッシュのメッシュコード
* `geometroy` : Polygon
  * 対象メッシュのポリゴン

# サンプル
### レスポンス
[mesh.json](https://github.com/user-attachments/files/23389617/mesh.json)
