# 概要
* パス `GET /combus/stop-sequences`
* 機能
  * spot type, コミュニティバス可動上限時間ごとの、バス停列を一覧で返却する
  * ここで返却されたバス停の列を、そのまま到達圏探索APIの `combus-stops` に入れる想定
* 備考
  * 現状、spot typeと上限時間ごとにランダムにバス停の列を100個生成して、最もスコアの高かったバス停列を返却している
    * ここはもっとちゃんと最適化する余地がある
  * コミュニティバスの可動上限時間は60分から120分まで、10分刻み

# サンプル
### 入力
* なし

### 出力
```
{
    "result": [
        {
            "spot-type": "hospital",
            "stop-sequence": [
                "comstop25",
                "comstop38",
                "comstop43"
            ],
            "time-limit": 60
        },
        {
            "spot-type": "hospital",
            "stop-sequence": [
                "comstop38",
                "comstop12",
                "comstop43",
                "comstop13"
            ],
            "time-limit": 70
        },
        {
            "spot-type": "hospital",
            "stop-sequence": [
                "comstop37",
                "comstop13",
                "comstop47",
                "comstop40",
                "comstop43"
            ],
            "time-limit": 80
        },
        {
            "spot-type": "hospital",
            "stop-sequence": [
                "comstop43",
                "comstop13",
                "comstop18",
                "comstop12"
            ],
            "time-limit": 90
        },
        {
            "spot-type": "hospital",
            "stop-sequence": [
                "comstop48",
                "comstop35",
                "comstop43",
                "comstop38",
                "comstop47",
                "comstop39",
                "comstop44",
                "comstop30"
            ],
            "time-limit": 100
        },
        {
            "spot-type": "hospital",
            "stop-sequence": [
                "comstop25",
                "comstop38",
                "comstop39",
                "comstop10",
                "comstop48",
                "comstop40",
                "comstop43"
            ],
            "time-limit": 110
        },
        {
            "spot-type": "hospital",
            "stop-sequence": [
                "comstop38",
                "comstop39",
                "comstop31",
                "comstop15",
                "comstop20",
                "comstop28",
                "comstop8",
                "comstop9",
                "comstop48",
                "comstop43"
            ],
            "time-limit": 120
        },
        {
            "spot-type": "shopping",
            "stop-sequence": [
                "comstop7",
                "comstop30",
                "comstop40",
                "comstop2",
                "comstop5",
                "comstop23"
            ],
            "time-limit": 60
        },
        {
            "spot-type": "shopping",
            "stop-sequence": [
                "comstop9",
                "comstop23",
                "comstop7",
                "comstop14",
                "comstop26"
            ],
            "time-limit": 70
        },
        {
            "spot-type": "shopping",
            "stop-sequence": [
                "comstop23",
                "comstop7",
                "comstop5",
                "comstop41",
                "comstop6"
            ],
            "time-limit": 80
        },
        {
            "spot-type": "shopping",
            "stop-sequence": [
                "comstop1",
                "comstop49",
                "comstop33",
                "comstop11",
                "comstop28",
                "comstop8",
                "comstop38"
            ],
            "time-limit": 90
        },
        {
            "spot-type": "shopping",
            "stop-sequence": [
                "comstop23",
                "comstop24",
                "comstop28",
                "comstop19",
                "comstop20"
            ],
            "time-limit": 100
        },
        {
            "spot-type": "shopping",
            "stop-sequence": [
                "comstop32",
                "comstop11",
                "comstop19",
                "comstop20",
                "comstop21",
                "comstop34",
                "comstop5"
            ],
            "time-limit": 110
        },
        {
            "spot-type": "shopping",
            "stop-sequence": [
                "comstop7",
                "comstop24",
                "comstop35",
                "comstop32",
                "comstop11",
                "comstop16",
                "comstop17"
            ],
            "time-limit": 120
        },
        {
            "spot-type": "public-facility",
            "stop-sequence": [
                "comstop11",
                "comstop15",
                "comstop28",
                "comstop3"
            ],
            "time-limit": 60
        },
        {
            "spot-type": "public-facility",
            "stop-sequence": [
                "comstop31",
                "comstop11",
                "comstop28"
            ],
            "time-limit": 70
        },
        {
            "spot-type": "public-facility",
            "stop-sequence": [
                "comstop28",
                "comstop19",
                "comstop31",
                "comstop32",
                "comstop18"
            ],
            "time-limit": 80
        },
        {
            "spot-type": "public-facility",
            "stop-sequence": [
                "comstop28",
                "comstop19",
                "comstop11",
                "comstop33",
                "comstop2"
            ],
            "time-limit": 90
        },
        {
            "spot-type": "public-facility",
            "stop-sequence": [
                "comstop15",
                "comstop19",
                "comstop47",
                "comstop34",
                "comstop26",
                "comstop20"
            ],
            "time-limit": 100
        },
        {
            "spot-type": "public-facility",
            "stop-sequence": [
                "comstop30",
                "comstop39",
                "comstop20",
                "comstop19",
                "comstop13",
                "comstop10",
                "comstop1",
                "comstop43"
            ],
            "time-limit": 110
        },
        {
            "spot-type": "public-facility",
            "stop-sequence": [
                "comstop7",
                "comstop30",
                "comstop28",
                "comstop33",
                "comstop11",
                "comstop19",
                "comstop38",
                "comstop24"
            ],
            "time-limit": 120
        }
    ],
    "status": "OK"
}

```