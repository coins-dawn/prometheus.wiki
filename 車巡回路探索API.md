# 概要
* パス： `/search/car`
* 機能：車経路探索を実行し、指定したバス停をめぐる経路を算出する
* 用途：コミュニティバスの経路をシミュレーションする
* 利用方法：下記の「入力」で説明するJsonをbodyに記載してPOSTリクエストする

# 入力
### 全体
* `route-name`: str
  * 路線名称（コミュニティバスの名称）
  * 公共交通と組み合わせて探索する際に表示する予定
* `start-time`: str
  * 出発時刻
  * 例："10:00"
* `stops`: list[Stop]
  * バス停リスト
  * リストに記載した順番に巡って最初のバス停に戻ってくる経路が出力される

### Stop型
* `name`: str
  * バス停名称
* `coord`: Coord
  * 緯度経度情報

### Coord型
* `lat`: float
  * 緯度
* `lon`: float
  * 経度

# 出力
### 全体
* `status`: str
  * "OK" または "NG"
  * "OK" の場合は `result.route` が、 "NG" の場合は `message` が返却値に付与される
* `result.route` : Route]
* `message` : str
  * エラーメッセージ

### Route型
* `distance`: int
  * 経路長[m]
* `duration`: int
  * 1周するのにかかる時間[分]
* `sections`: list[Section]
  * バス停からバス停への移動の情報のリスト
  * sections[i]にはstops[i]からstops[i+1]に移動する際の情報が入っている
    * ただし、最後のsectionには、最後のバス停から最初のバス停への移動の情報が入る
* `stops`: list[Stop]
  * バス停の情報のリスト
  * ここに出力された順にめぐる
    * つまり、入力の `stops` と同じ順序で出力される

### Section型
* `distance` : int
  * 移動距離[m]
* `duration` : int
  * 所要時間[分]
* `shape` : str
  * 経路形状（緯度経度の列）
  * GoogleMaps形式のポリラインにencodeしてあるので、適宜利用者側でdecodeして利用する
* `stops`: Stop

### Stop型
* `departure_times`: list[str] ※**キーにアンダースコアが入っているのでそのうちハイフンになおす**
  * 対象のバス停にバスが来る時刻のリスト
* `stay_time`: int ※**キーにアンダースコアが入っているのでそのうちハイフンになおす**
  * 停車時間[分]
  * 現状、一律で1分としている
* `stop`: StopDetail
  * 対象のバス停の詳細情報

### StopDetail型
* `coord`: Coord
  * `lat`: 緯度
  * `lon`: 経度
* `name`: str
  * バス停名称

# サンプル
### サンプル入力
```
{
    "route-name": "循環バス",
    "start-time": "10:00",
    "stops": [
        {
            "name": "バス停1",
            "coord": {
                "lat": 36.65742,
                "lon": 137.17421
            }
        },
        {
            "name": "バス停2",
            "coord": {
                "lat": 36.68936,
                "lon": 137.18519
            }
        },
        {
            "name": "バス停3",
            "coord": {
                "lat": 36.67738,
                "lon": 137.23892
            }
        },
        {
            "name": "バス停4",
            "coord": {
                "lat": 36.65493,
                "lon": 137.24001
            }
        },
        {
            "name": "バス停5",
            "coord": {
                "lat": 36.63964,
                "lon": 137.21958
            }
        }
    ]
}
```

### サンプル出力
```
{
    "result": {
        "route": {
            "distance": 26124,
            "duration": 44,
            "sections": [
                {
                    "distance": 4331,
                    "duration": 6,
                    "shape": "avv~EgyfdYYk@e@}@Uc@iA`@e@b@y@v@{BoEU_@We@IO{CeGqDgH}FdA{AVg@J[FcDl@IBM@wA{Ci@gAgBwDsBqEIFw@n@kCSgAIiAIw@G_AESGOGGEyAM_EOkAGWCeBEq@AoAAmAEgACOA{@AG@aAEs@Aw@aCgBsFQPQNKRKQCm@y@MyASWEKEqB[mCa@iAQ}@O_Em@gDk@q@Go@B]AQCGCmCAaAAw@?G?M@I?Q?aC@}C@gB?eBKINMNQFYDc@@sDZW@m@E[Ce@D}@TgCb@OBaEx@Q@G}ACgAa@kC[kBKiA{AGC~@@VGHAp@"
                },
                {
                    "distance": 6272,
                    "duration": 9,
                    "shape": "{||~Eg~hdYAd@CPMPWXa@d@g@t@GRoAfB{BmCgAaBw@mAGGEIDEdEaEJENMNOXPFBb@Nh@Ht@DlSHlFB?M?IhEBh@a@FsA@]jB]zAWfEw@r@MfB]FATmCRiCFo@LwAPqCTkCd@kG@_@@Y|Co^BOXeCLgBFgCFgDJcE@k@@g@BaCBqBFeEDqBBgC@g@?W@aC@eA?yA?c@@e@@uDDuARcEHuAFkABi@@O?a@AcE@eDCwF?Q?K?E@eB?cA@kE@cB?q@@s@?[@I?E?O@SBy@@s@@YHmB?}@BsABcBDqBF_FBuC@_@?a@B_BBuBLiBPoCHiANoBBk@@MLkB?GBc@AK?{A?Q?]?WCoAAcAAi@@{@?QA]?K@_ABm@F_A@YPgBLuBB_@@OXsEX_F@W@OLgBBq@XyEFoABg@B[RcCZgDIE"
                },
                {
                    "distance": 3252,
                    "duration": 5,
                    "shape": "_pz~EilsdYuC_B[c@kBeAaAYa@Iz@}AzAwCp@@tBBzAAj@?L?L?F?hABpDFb@?|@B~ABD?H?L?v@Bz@D\\@`@B`@JLBTHNH`@ThAv@pA~@tA|@VJb@J|ANpBLt@FTBL@R@P@nAHR@bGZJAPAVEPGZMbAc@bB{@`Ac@^KVEt@KTCdBOdB]`AYd@IX?^F^R~AjAB@|AjAvBzAb@\\XVfE|Ch@Al@?vA?dB?xA?`@@N@f@NxAn@lA`@l@NCkAxB_BDMLYt@}B\\}@Fi@Am@`Ce@`Ba@"
                },
                {
                    "distance": 4439,
                    "duration": 7,
                    "shape": "_ev~EsvsdYhCq@KgBBo@Tm@d@oAY]HEt@o@r@{@k@iBw@eCfBiArBgAhGuCdAe@fBy@r@Yh@|BHf@?^FZH\\Zf@|@tA\\f@X`@f@Z^TLVHZBP@VETk@jDfAXLHJLPXn@tA^bADT@^OnAl@R^JdAZ|@XDFNF|@pJLnBNtBRF|@XXJ|Br@QfBEl@AJANGbA?d@?J@LDRDNB@?TCNq@vASd@@hFAlCObI[xGZ?`CBR?`D{B^BpARND\\ZVRPLnAp@r@`@xAz@tD~Ab@T~@b@vDnBdBz@jDlB`HvDcA`Fu@dF}BjRiCwA"
                },
                {
                    "distance": 7830,
                    "duration": 12,
                    "shape": "uas~EexodYhCvAi@pEhD]hD_@x@In@GjAMz@IHAl@Gz@KHrAHnAHrAXlATfAHZDT@DF`@\\Gh@EO`Ec@|PM~FAj@d@bCBZBrA@`E?L?V@LFVLHTGRDDX@pBC\\ZTpALn@BbA?j@@HhBBj@V~H?HInDAL~AHRBFJb@RFxB@nAQ|CIjAD@H@MzAe@fGCb@Eb@IdAc@vFKrACbAArD?rB@`C?lC?\\?\\AdC?H?X?hB?vB?t@@lC?rFA~E?x@@h@Bj@Ff@Hj@lEbZhClR_GrAo@N}D`AwE`AmEbA`AfHm@P]M}@KyAUyAYg@KsAg@kB{@gAi@S@y@Y_DsAKEAHAHAF{@e@]MUAUDYP[J_@@iDa@_AC{ADc@?m@Nm@\\OPkAj@kBTuACy@K]AUBYLWTS^Kb@Ud@]b@y@j@OQMII?a@Es@Gy@F}Cr@eBf@{Bp@{Dv@eBVgGDsNAoG@UAg@?aAJ}@\\iDtALx@Db@A^I\\M\\WVeDxC"
                }
            ],
            "stops": [
                {
                    "departure_times": [
                        "10:00",
                        "10:44",
                        "11:28",
                        "12:12",
                        "12:56",
                        "13:40",
                        "14:24",
                        "15:08",
                        "15:52",
                        "16:36"
                    ],
                    "stay_time": 1,
                    "stop": {
                        "coord": {
                            "lat": 36.65742,
                            "lon": 137.17421
                        },
                        "name": "バス停1"
                    }
                },
                {
                    "departure_times": [
                        "10:06",
                        "10:50",
                        "11:34",
                        "12:18",
                        "13:02",
                        "13:46",
                        "14:30",
                        "15:14",
                        "15:58",
                        "16:42"
                    ],
                    "stay_time": 1,
                    "stop": {
                        "coord": {
                            "lat": 36.68936,
                            "lon": 137.18519
                        },
                        "name": "バス停2"
                    }
                },
                {
                    "departure_times": [
                        "10:15",
                        "10:59",
                        "11:43",
                        "12:27",
                        "13:11",
                        "13:55",
                        "14:39",
                        "15:23",
                        "16:07",
                        "16:51"
                    ],
                    "stay_time": 1,
                    "stop": {
                        "coord": {
                            "lat": 36.67738,
                            "lon": 137.23892
                        },
                        "name": "バス停3"
                    }
                },
                {
                    "departure_times": [
                        "10:20",
                        "11:04",
                        "11:48",
                        "12:32",
                        "13:16",
                        "14:00",
                        "14:44",
                        "15:28",
                        "16:12",
                        "16:56"
                    ],
                    "stay_time": 1,
                    "stop": {
                        "coord": {
                            "lat": 36.65493,
                            "lon": 137.24001
                        },
                        "name": "バス停4"
                    }
                },
                {
                    "departure_times": [
                        "10:27",
                        "11:11",
                        "11:55",
                        "12:39",
                        "13:23",
                        "14:07",
                        "14:51",
                        "15:35",
                        "16:19",
                        "17:03"
                    ],
                    "stay_time": 1,
                    "stop": {
                        "coord": {
                            "lat": 36.63964,
                            "lon": 137.21958
                        },
                        "name": "バス停5"
                    }
                }
            ]
        }
    },
    "status": "OK"
}

```