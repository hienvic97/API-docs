# API Direction

## Giới thiệu

Direction API là api tính toán lộ trình di chuyển từ điểm A tới điểm B và xác định được quãng đường đi.

## Params

```http
GET https://egw-development.emddi.net/api/v1/directions?key=ABCEDFDJ&origin=20.981971%2C105.864323&destination=21.03876%2C105.79810&mode=driving&language=vi
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `key` | `string` | **Required**. API Key lấy từ TOPTOP Maps |
| `origin` | `string` | **Required**. Tọa độ bắt đầu, ví dụ: 20.981971,105.864323 |
| `destination` | `string` | **Required**. Tọa độ kết thúc, ví dụ: 21.03876,105.79810 |
| `mode` | `string` | **Required**.Loại phương tiện, ví dụ: car hoặc bike|
## Request mẫu
```http
curl --location 'https://egw-development.emddi.net/api/v1/directions?key=ABCEDFDJ&origin=20.981971%2C105.864323&destination=21.03876%2C105.79810&mode=driving&language=vi'
```
## Responses
```javascript
{
    "data": {
        "geocoded_waypoints": [
            {
                "geocoder_status": "OK",
                "place_id": "ChIJp5AxsyKsNTERBA7tFyWww_E",
                "types": [
                    "establishment",
                    "point_of_interest"
                ]
            },
            {
                "geocoder_status": "OK",
                "place_id": "ChIJ3RRWJRarNTERPbvvNeMDGco",
                "types": [
                    "establishment",
                    "food",
                    "point_of_interest",
                    "restaurant"
                ]
            }
        ],
        "routes": [
            {
                "bounds": {
                    "northeast": {
                        "lat": 21.038806,
                        "lng": 105.8641218
                    },
                    "southwest": {
                        "lat": 20.9819265,
                        "lng": 105.7975144
                    }
                },
                "legs": [
                    {
                        "distance": {
                            "text": "11,4 km",
                            "value": 11361
                        },
                        "duration": {
                            "text": "34 phút",
                            "value": 2069
                        },
                        "duration_in_traffic": {
                            "text": "51 phút",
                            "value": 3053
                        },
                        "end_address": "3 Đ. Nguyễn Khánh Toàn, Quan Hoa, Cầu Giấy, Hà Nội, Việt Nam",
                        "end_location": {
                            "lat": 21.038806,
                            "lng": 105.7980496
                        },
                        "start_address": "443 Tam Trinh, Hoàng Văn Thụ, Hoàng Mai, Hà Nội, Việt Nam",
                        "start_location": {
                            "lat": 20.9819265,
                            "lng": 105.8641218
                        },
                        "steps": [
                            {
                                "distance": {
                                    "text": "1,0 km",
                                    "value": 1024
                                },
                                "duration": {
                                    "text": "3 phút",
                                    "value": 201
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9910763,
                                    "lng": 105.8630979
                                },
                                "html_instructions": "Đi về hướng <b>Bắc</b> lên <b>Tam Trinh</b> về phía <b>Cầu Đền Lừ</b>/<wbr/><b>P. Tân Mai</b><div style=\"font-size:0.9em\">Đi qua Tiệm Sửa Xe Vạn Lợi Motor (ở bên phải cách 650m)</div>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "a`a_CwqceSo@JyAPq@FwCL[@o@@]BG?q@DW@G@m@B_@BW@U@w@DwAHkAD_DPc@BwAHy@FI?uDRo@Dk@DS?sAHsAFY@yAFS?"
                                },
                                "start_location": {
                                    "lat": 20.9819265,
                                    "lng": 105.8641218
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "50 m",
                                    "value": 50
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 12
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9910392,
                                    "lng": 105.8626201
                                },
                                "html_instructions": "Rẽ <b>trái</b> vào <b>Cầu Ku 1</b>/<wbr/><b>P. Mai Động</b>",
                                "maneuver": "turn-left",
                                "polyline": {
                                    "points": "gyb_CkkceSF~A"
                                },
                                "start_location": {
                                    "lat": 20.9910763,
                                    "lng": 105.8630979
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,6 km",
                                    "value": 568
                                },
                                "duration": {
                                    "text": "2 phút",
                                    "value": 110
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9961148,
                                    "lng": 105.8620224
                                },
                                "html_instructions": "Rẽ <b>phải</b> vào <b>Tam Trinh</b>",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "_yb_CkhceSeBLo@F_BJkBHmAF{@Fo@Da@@e@BeAHg@BA?uAHc@@A@oBLu@D"
                                },
                                "start_location": {
                                    "lat": 20.9910392,
                                    "lng": 105.8626201
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "1,3 km",
                                    "value": 1302
                                },
                                "duration": {
                                    "text": "3 phút",
                                    "value": 160
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9961193,
                                    "lng": 105.8499366
                                },
                                "html_instructions": "Rẽ <b>trái</b> vào <b>P. Minh Khai</b><div style=\"font-size:0.9em\">Đi qua AQUA MINH KHAI - 179 MINHKHAI (ở bên phải cách 700m)</div>",
                                "maneuver": "turn-left",
                                "polyline": {
                                    "points": "uxc_CsdceSs@HNp@x@nDh@zBf@xBRpAPxAJ|AB|@@t@AjBKtCQ|CKjBMhBGrAEv@Af@QtCQlCEz@I`BIp@KhAMfD"
                                },
                                "start_location": {
                                    "lat": 20.9961148,
                                    "lng": 105.8620224
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,8 km",
                                    "value": 794
                                },
                                "duration": {
                                    "text": "2 phút",
                                    "value": 120
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9976277,
                                    "lng": 105.8424761
                                },
                                "html_instructions": "Tiếp tục vào <b>P. Đại La</b>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "wxc_Ccy`eSIzA?DEj@Ed@Ej@El@Ix@GjAI`AEb@ARIz@Gf@EVOv@Y~ACZQhACNY`BOhAER?Da@xBKn@G\\Kl@Ip@Eb@Ih@"
                                },
                                "start_location": {
                                    "lat": 20.9961193,
                                    "lng": 105.8499366
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "74 m",
                                    "value": 74
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 20
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9977914,
                                    "lng": 105.8417884
                                },
                                "html_instructions": "Tiếp tục vào <b>Đ. Trường Chinh</b>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "ebd_Coj_eSEV?@CNIl@Kp@"
                                },
                                "start_location": {
                                    "lat": 20.9976277,
                                    "lng": 105.8424761
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "1,1 km",
                                    "value": 1104
                                },
                                "duration": {
                                    "text": "3 phút",
                                    "value": 189
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0075799,
                                    "lng": 105.8414405
                                },
                                "html_instructions": "Rẽ <b>phải</b> vào <b>Giải Phóng</b>",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "ecd_Cef_eSk@`@QJURMLG?I?O?_@Ae@?}DCmA?]DI?I?gDC_AA}@?e@?]?eD?qA?U?Y?gCCa@?c@AeAEO?}F?cC?eBF"
                                },
                                "start_location": {
                                    "lat": 20.9977914,
                                    "lng": 105.8417884
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "1,7 km",
                                    "value": 1727
                                },
                                "duration": {
                                    "text": "5 phút",
                                    "value": 302
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0183046,
                                    "lng": 105.829821
                                },
                                "html_instructions": "Rẽ <b>trái</b> vào <b>P. Xã Đàn</b><div style=\"font-size:0.9em\">Đi qua Kính Mắt An Phát (ở bên phải cách 600m)</div>",
                                "maneuver": "turn-left",
                                "polyline": {
                                    "points": "k`f_C_d_eSi@@AZGf@Kf@GXAF[vAYr@]x@S^U\\UTeCfCYXs@t@S\\eAr@EDm@`@s@b@KF_@T_An@UN[Xo@l@e@d@WVg@b@_CzBQPe@b@SPkAfAeB~A_@`@eHnGa@^KHUVWX_BrBo@x@s@~@Y\\CDkClDi@p@"
                                },
                                "start_location": {
                                    "lat": 21.0075799,
                                    "lng": 105.8414405
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,5 km",
                                    "value": 505
                                },
                                "duration": {
                                    "text": "2 phút",
                                    "value": 105
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0207914,
                                    "lng": 105.8257852
                                },
                                "html_instructions": "Đi thẳng vào <b>P. Ô Chợ Dừa</b>",
                                "maneuver": "straight",
                                "polyline": {
                                    "points": "kch_Ck{|dSQPuApAuAnCgB|D}@pBEHgCvF"
                                },
                                "start_location": {
                                    "lat": 21.0183046,
                                    "lng": 105.829821
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "41 m",
                                    "value": 41
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 19
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0211219,
                                    "lng": 105.8259493
                                },
                                "html_instructions": "Rẽ <b>phải</b> vào <b>P. Hoàng Cầu</b>",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "}rh_Ceb|dSEA{@]"
                                },
                                "start_location": {
                                    "lat": 21.0207914,
                                    "lng": 105.8257852
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,1 km",
                                    "value": 116
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 27
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0220605,
                                    "lng": 105.8264258
                                },
                                "html_instructions": "Tiếp tục vào <b>P. Hào Nam</b>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "_uh_Cec|dSk@Su@YKEUKw@_@"
                                },
                                "start_location": {
                                    "lat": 21.0211219,
                                    "lng": 105.8259493
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,1 km",
                                    "value": 116
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 37
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0213885,
                                    "lng": 105.8258546
                                },
                                "html_instructions": "Vòng <b>ngược lại</b>",
                                "maneuver": "uturn-left",
                                "polyline": {
                                    "points": "{zh_Cef|dSQf@RHHBDBZL`@Nt@Z"
                                },
                                "start_location": {
                                    "lat": 21.0220605,
                                    "lng": 105.8264258
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "2,3 km",
                                    "value": 2348
                                },
                                "duration": {
                                    "text": "8 phút",
                                    "value": 505
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0285269,
                                    "lng": 105.8054568
                                },
                                "html_instructions": "Rẽ <b>phải</b> vào <b>Đ. La Thành</b>/<wbr/><b>Đê la Thành</b><div style=\"font-size:0.9em\">Đi qua hiệu thuốc (ở bên trái cách 500m)</div>",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "uvh_Cqb|dSDFFLBHBJ?JELKZYv@w@jBIV[`AMZo@jBUt@g@|AIVWv@ETQx@_@lBK^ETSbBEh@Gb@Mr@I`@CTAl@AXIv@Gv@CPC`@Gn@IfAKrAObBI|@Eb@KdAC\\Ej@ARK~@SbCCPCPIt@SfBSrBCNWbCIx@QfBABINCFWR_@V}EvDiCpBu@^?@YVGFGFMTMTO^M\\GNMj@Qz@CXMp@Id@Gd@AHQjAM`AEN?HOvAKj@AHENCLMh@"
                                },
                                "start_location": {
                                    "lat": 21.0213885,
                                    "lng": 105.8258546
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "1,0 km",
                                    "value": 1009
                                },
                                "duration": {
                                    "text": "3 phút",
                                    "value": 181
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0337288,
                                    "lng": 105.7976716
                                },
                                "html_instructions": "Tiếp tục vào <b>Đ. Cầu Giấy</b><div style=\"font-size:0.9em\">Đi qua hiệu thuốc (ở bên phải cách 550m)</div>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "icj_CccxdSQh@KXOf@UhAQn@Ob@K\\OZKZKToAvDi@hA]z@Mb@Kd@y@`BcAlAg@n@}CdD[\\YV]Zu@z@WXYZCBON_A`AoBvB"
                                },
                                "start_location": {
                                    "lat": 21.0285269,
                                    "lng": 105.8054568
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,5 km",
                                    "value": 542
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 75
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0385523,
                                    "lng": 105.7977689
                                },
                                "html_instructions": "Rẽ <b>phải</b> vào <b>Đ. Nguyễn Văn Huyên</b>",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "yck_CmrvdSE?A?{@PMDA?GFkD[wCWu@Gc@C]CUAW?I?gEDS@i@BsABI@O?"
                                },
                                "start_location": {
                                    "lat": 21.0337288,
                                    "lng": 105.7976716
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "41 m",
                                    "value": 41
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 6
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.038806,
                                    "lng": 105.7980496
                                },
                                "html_instructions": "Rẽ <b>phải</b><div style=\"font-size:0.9em\">Điểm đến sẽ ở bên phải</div>",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "}al_CasvdSSW_@_@"
                                },
                                "start_location": {
                                    "lat": 21.0385523,
                                    "lng": 105.7977689
                                },
                                "travel_mode": "DRIVING"
                            }
                        ],
                        "traffic_speed_entry": [],
                        "via_waypoint": []
                    }
                ],
                "overview_polyline": {
                    "points": "a`a_CwqceSiC\\q@FwCLkABe@B_CLeCLyTjAcET{EPF~AeBLoCReH^uDR}BLeDRs@HNp@bBjHf@xBRpAPxAJ|ADrBAjBKtC]hG]|Gc@bHO|CUzBWbGQbCa@tFYzCUnA]zB_AdGs@bE]|Bo@vE}@l@c@`@aAAcFCmA?]DS?gFEgH?iGCeAAuAEaK?oCHIbAS`A]~Aw@lBi@|@{C|CmAnAS\\eAr@s@f@_Aj@_BdAq@h@uCnCkEbEqDfDeIpHm@h@m@p@}EjGoCrD{@bAuApAuAnCeDnHmC`GaA_@cC_Aw@_@Qf@\\LxB|@LTFT?JELe@rAaAbCi@|AwBvG]lAq@fDQt@YlCc@nCCfAQnBYjDcA|Lg@fFu@`Hu@hHMVw@j@gJhHu@`@a@^U\\]t@Ul@_@fBQjAe@`DSpAO`BWrA_@rA[`Ag@xB[`AwBdGgAdCYhAy@`BcAlAg@n@}CdDu@t@sAvAeAhAoDxDG?iAVIF}K_AuAE{EF}BFY@s@w@"
                },
                "summary": "Đ. La Thành/Đê la Thành",
                "warnings": null,
                "waypoint_order": null
            },
            {
                "bounds": {
                    "northeast": {
                        "lat": 21.038806,
                        "lng": 105.8641218
                    },
                    "southwest": {
                        "lat": 20.9819265,
                        "lng": 105.7975144
                    }
                },
                "legs": [
                    {
                        "distance": {
                            "text": "11,8 km",
                            "value": 11784
                        },
                        "duration": {
                            "text": "33 phút",
                            "value": 1998
                        },
                        "duration_in_traffic": {
                            "text": "50 phút",
                            "value": 2992
                        },
                        "end_address": "3 Đ. Nguyễn Khánh Toàn, Quan Hoa, Cầu Giấy, Hà Nội, Việt Nam",
                        "end_location": {
                            "lat": 21.038806,
                            "lng": 105.7980496
                        },
                        "start_address": "443 Tam Trinh, Hoàng Văn Thụ, Hoàng Mai, Hà Nội, Việt Nam",
                        "start_location": {
                            "lat": 20.9819265,
                            "lng": 105.8641218
                        },
                        "steps": [
                            {
                                "distance": {
                                    "text": "1,0 km",
                                    "value": 1024
                                },
                                "duration": {
                                    "text": "3 phút",
                                    "value": 201
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9910763,
                                    "lng": 105.8630979
                                },
                                "html_instructions": "Đi về hướng <b>Bắc</b> lên <b>Tam Trinh</b> về phía <b>Cầu Đền Lừ</b>/<wbr/><b>P. Tân Mai</b><div style=\"font-size:0.9em\">Đi qua Tiệm Sửa Xe Vạn Lợi Motor (ở bên phải cách 650m)</div>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "a`a_CwqceSo@JyAPq@FwCL[@o@@]BG?q@DW@G@m@B_@BW@U@w@DwAHkAD_DPc@BwAHy@FI?uDRo@Dk@DS?sAHsAFY@yAFS?"
                                },
                                "start_location": {
                                    "lat": 20.9819265,
                                    "lng": 105.8641218
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "50 m",
                                    "value": 50
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 12
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9910392,
                                    "lng": 105.8626201
                                },
                                "html_instructions": "Rẽ <b>trái</b> vào <b>Cầu Ku 1</b>/<wbr/><b>P. Mai Động</b>",
                                "maneuver": "turn-left",
                                "polyline": {
                                    "points": "gyb_CkkceSF~A"
                                },
                                "start_location": {
                                    "lat": 20.9910763,
                                    "lng": 105.8630979
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,6 km",
                                    "value": 568
                                },
                                "duration": {
                                    "text": "2 phút",
                                    "value": 110
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9961148,
                                    "lng": 105.8620224
                                },
                                "html_instructions": "Rẽ <b>phải</b> vào <b>Tam Trinh</b>",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "_yb_CkhceSeBLo@F_BJkBHmAF{@Fo@Da@@e@BeAHg@BA?uAHc@@A@oBLu@D"
                                },
                                "start_location": {
                                    "lat": 20.9910392,
                                    "lng": 105.8626201
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "1,3 km",
                                    "value": 1302
                                },
                                "duration": {
                                    "text": "3 phút",
                                    "value": 160
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9961193,
                                    "lng": 105.8499366
                                },
                                "html_instructions": "Rẽ <b>trái</b> vào <b>P. Minh Khai</b><div style=\"font-size:0.9em\">Đi qua AQUA MINH KHAI - 179 MINHKHAI (ở bên phải cách 700m)</div>",
                                "maneuver": "turn-left",
                                "polyline": {
                                    "points": "uxc_CsdceSs@HNp@x@nDh@zBf@xBRpAPxAJ|AB|@@t@AjBKtCQ|CKjBMhBGrAEv@Af@QtCQlCEz@I`BIp@KhAMfD"
                                },
                                "start_location": {
                                    "lat": 20.9961148,
                                    "lng": 105.8620224
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,8 km",
                                    "value": 794
                                },
                                "duration": {
                                    "text": "2 phút",
                                    "value": 120
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9976277,
                                    "lng": 105.8424761
                                },
                                "html_instructions": "Tiếp tục vào <b>P. Đại La</b>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "wxc_Ccy`eSIzA?DEj@Ed@Ej@El@Ix@GjAI`AEb@ARIz@Gf@EVOv@Y~ACZQhACNY`BOhAER?Da@xBKn@G\\Kl@Ip@Eb@Ih@"
                                },
                                "start_location": {
                                    "lat": 20.9961193,
                                    "lng": 105.8499366
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,3 km",
                                    "value": 269
                                },
                                "duration": {
                                    "text": "2 phút",
                                    "value": 94
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 20.9982587,
                                    "lng": 105.8399738
                                },
                                "html_instructions": "Tiếp tục vào <b>Đ. Trường Chinh</b>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "ebd_Coj_eSEV?@CNIl@Kp@YrAIl@Mx@Gb@Ib@G\\QhA"
                                },
                                "start_location": {
                                    "lat": 20.9976277,
                                    "lng": 105.8424761
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "1,9 km",
                                    "value": 1928
                                },
                                "duration": {
                                    "text": "3 phút",
                                    "value": 203
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.002696,
                                    "lng": 105.8220754
                                },
                                "html_instructions": "Đi <b>bên trái</b> để đi tiếp <b>Đ. Vành Đai 2</b>",
                                "maneuver": "keep-left",
                                "polyline": {
                                    "points": "cfd_Cyz~dSKf@QdAGVo@lEu@xEUvAQjCA\\B`@ALEr@Gn@Et@Ix@AHATCRIt@EVKbACTCJAHEV?@Ih@Kl@ShAGb@EVEVCF]xBYdBKp@Q|@S`Aq@rCI`@?@K`@IVYhAEPMf@Sv@Sx@GXEZKh@a@hBKb@IZK^Ih@CNOx@AFI`@Ip@CLIh@AHCLGZa@pCKl@Q|@Kv@CPGVALIf@G`@CJ?V"
                                },
                                "start_location": {
                                    "lat": 20.9982587,
                                    "lng": 105.8399738
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,2 km",
                                    "value": 178
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 71
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0031085,
                                    "lng": 105.8204172
                                },
                                "html_instructions": "Đi thẳng vào <b>Đ. Trường Chinh</b>/<wbr/><b>Đ. Vành Đai 2</b>",
                                "maneuver": "straight",
                                "polyline": {
                                    "points": "{ae_C_k{dSMp@Kj@Kt@WnBSfA"
                                },
                                "start_location": {
                                    "lat": 21.002696,
                                    "lng": 105.8220754
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "3,1 km",
                                    "value": 3086
                                },
                                "duration": {
                                    "text": "10 phút",
                                    "value": 577
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0225696,
                                    "lng": 105.8001887
                                },
                                "html_instructions": "Tiếp tục vào <b>Đ. Láng</b>",
                                "maneuver": "",
                                "polyline": {
                                    "points": "mde_Cs`{dSObA[~AI`@CNGZGLU`@QXOXY\\a@`@}@bAiAjBOPa@Z]T]Rm@^s@`@s@b@o@^EBu@b@y@j@aBbAiA~@CBMHKJy@n@c@\\QL{@n@[ZU\\U`@Uf@CDKTGLKRk@jAKN[h@Sd@e@x@q@jAS`@w@|ASTINQ^KLq@bAc@t@c@v@o@bAa@p@U\\}B`EKRMNiAfBa@n@oAjBUXc@n@]j@QTi@h@yA`Ba@Pq@n@KLKLCBGHi@l@MLSRcAz@k@d@UTGDSN]RqBrAYPkAf@gBx@mCfAi@TiChASJUJMFE@i@Ta@TQJwB`AUNMF]TYRiBnB"
                                },
                                "start_location": {
                                    "lat": 21.0031085,
                                    "lng": 105.8204172
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,4 km",
                                    "value": 369
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 89
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.0234184,
                                    "lng": 105.803605
                                },
                                "html_instructions": "Rẽ <b>phải</b> sau 2 Closet (ở bên phải)",
                                "maneuver": "turn-right",
                                "polyline": {
                                    "points": "a~h_CebwdSSs@Qg@EOEMEOG[GUGWI]GWK]CKAIAIEi@IyACYA[E[WkC"
                                },
                                "start_location": {
                                    "lat": 21.0225696,
                                    "lng": 105.8001887
                                },
                                "travel_mode": "DRIVING"
                            },
                            {
                                "distance": {
                                    "text": "0,6 km",
                                    "value": 568
                                },
                                "duration": {
                                    "text": "1 phút",
                                    "value": 86
                                },
                                "duration_in_traffic": {
                                    "text": "",
                                    "value": 0
                                },
                                "end_location": {
                                    "lat": 21.028178,
                                    "lng": 105.8050842
                                },
                                "html_instructions":"Rẽ <b>trái</b> vào <b\
```
## Status Codes

| Status Code | Description |
| :--- | :--- |
| 200 | `OK` |
| 400 | `BAD REQUEST` |
| 404 | `NOT FOUND` |
| 500 | `INTERNAL SERVER ERROR` |

"# API-docs" 
