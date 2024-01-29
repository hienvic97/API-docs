# API Autocomplete

## Giới thiệu

Autocomplete là API cho phép người dùng nhập vào một từ khoá, hệ thống sẽ gợi ý tên đường phù hợp với từ khoá nhập vào.

## Params

```http
GET https://egw-development.emddi.net/api/v1/autocomplete?merchant_id=3132131&location=21.013715429594125,105.79829597455202&input=31 Mac Thi Buoi
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `key` | `string` | **Required**. API Key lấy từ TOPTOP Maps |
| `location` | `float` | **Required**. Kinh độ, Vĩ độ|
| `input` | `string` | **Required**. Địa điểm người dùng nhập vào|

## Request mẫu
```http
curl --location 'https://egw-development.emddi.net/api/v1/autocomplete?merchant_id=3132131&location=21.013715429594125%2C105.79829597455202&input=31%20Mac%20Thi%20Buoi'
```
## Responses
```javascript
{
    "data": {
        "status": "OK",
        "predictions": [
            {
                "id": "",
                "name": "",
                "is_gate": "",
                "gate": null,
                "distance": 0,
                "province_id": "",
                "location": null,
                "matched_substrings": [
                    {
                        "length": 2,
                        "offset": 0
                    },
                    {
                        "length": 12,
                        "offset": 3
                    }
                ],
                "reference": "ChIJydAuikYvdTERTLyg54vfZFs",
                "structured_formatting": {
                    "main_text": "31 Mạc Thị Bưởi",
                    "main_text_matched_substrings": [
                        {
                            "length": 2,
                            "offset": 0
                        },
                        {
                            "length": 12,
                            "offset": 3
                        }
                    ],
                    "secondary_text": "Bến Nghé, Quận 1, Thành phố Hồ Chí Minh, Việt Nam",
                    "secondary_text_matched_substrings": []
                },
                "description": "31 Mạc Thị Bưởi, Bến Nghé, Quận 1, Thành phố Hồ Chí Minh, Việt Nam",
                "place_id": "ChIJydAuikYvdTERTLyg54vfZFs",
                "terms": [
                    {
                        "offset": 0,
                        "value": "31"
                    },
                    {
                        "offset": 3,
                        "value": "Mạc Thị Bưởi"
                    },
                    {
                        "offset": 17,
                        "value": "Bến Nghé"
                    },
                    {
                        "offset": 27,
                        "value": "Quận 1"
                    },
                    {
                        "offset": 35,
                        "value": "Thành phố Hồ Chí Minh"
                    },
                    {
                        "offset": 58,
                        "value": "Việt Nam"
                    }
                ],
                "type": [
                    "street_address",
                    "geocode"
                ]
            },
            {
                "id": "",
                "name": "",
                "is_gate": "",
                "gate": null,
                "distance": 0,
                "province_id": "",
                "location": null,
                "matched_substrings": [
                    {
                        "length": 2,
                        "offset": 0
                    },
                    {
                        "length": 12,
                        "offset": 3
                    }
                ],
                "reference": "ChIJSw3OAnkdcjERIBW7iilaK8M",
                "structured_formatting": {
                    "main_text": "31 Mạc Thị Bưởi",
                    "main_text_matched_substrings": [
                        {
                            "length": 2,
                            "offset": 0
                        },
                        {
                            "length": 12,
                            "offset": 3
                        }
                    ],
                    "secondary_text": "Thống Nhất, Thành phố Buôn Ma Thuột, Đắk Lắk, Việt Nam",
                    "secondary_text_matched_substrings": []
                },
                "description": "31 Mạc Thị Bưởi, Thống Nhất, Thành phố Buôn Ma Thuột, Đắk Lắk, Việt Nam",
                "place_id": "ChIJSw3OAnkdcjERIBW7iilaK8M",
                "terms": [
                    {
                        "offset": 0,
                        "value": "31"
                    },
                    {
                        "offset": 3,
                        "value": "Mạc Thị Bưởi"
                    },
                    {
                        "offset": 17,
                        "value": "Thống Nhất"
                    },
                    {
                        "offset": 29,
                        "value": "Thành phố Buôn Ma Thuột"
                    },
                    {
                        "offset": 54,
                        "value": "Đắk Lắk"
                    },
                    {
                        "offset": 63,
                        "value": "Việt Nam"
                    }
                ],
                "type": [
                    "premise",
                    "geocode"
                ]
            },
            {
                "id": "",
                "name": "",
                "is_gate": "",
                "gate": null,
                "distance": 0,
                "province_id": "",
                "location": null,
                "matched_substrings": [
                    {
                        "length": 2,
                        "offset": 0
                    },
                    {
                        "length": 12,
                        "offset": 7
                    }
                ],
                "reference": "ChIJzyDyjQasNTERvM81vM1qCuc",
                "structured_formatting": {
                    "main_text": "31 Phố Mạc Thị Bưởi",
                    "main_text_matched_substrings": [
                        {
                            "length": 2,
                            "offset": 0
                        },
                        {
                            "length": 12,
                            "offset": 7
                        }
                    ],
                    "secondary_text": "Vĩnh Tuy, Hai Bà Trưng, Hà Nội, Việt Nam",
                    "secondary_text_matched_substrings": []
                },
                "description": "31 Phố Mạc Thị Bưởi, Vĩnh Tuy, Hai Bà Trưng, Hà Nội, Việt Nam",
                "place_id": "ChIJzyDyjQasNTERvM81vM1qCuc",
                "terms": [
                    {
                        "offset": 0,
                        "value": "31"
                    },
                    {
                        "offset": 3,
                        "value": "Phố Mạc Thị Bưởi"
                    },
                    {
                        "offset": 21,
                        "value": "Vĩnh Tuy"
                    },
                    {
                        "offset": 31,
                        "value": "Hai Bà Trưng"
                    },
                    {
                        "offset": 45,
                        "value": "Hà Nội"
                    },
                    {
                        "offset": 53,
                        "value": "Việt Nam"
                    }
                ],
                "type": [
                    "street_address",
                    "geocode"
                ]
            },
            {
                "id": "",
                "name": "",
                "is_gate": "",
                "gate": null,
                "distance": 0,
                "province_id": "",
                "location": null,
                "matched_substrings": [
                    {
                        "length": 2,
                        "offset": 0
                    },
                    {
                        "length": 12,
                        "offset": 3
                    }
                ],
                "reference": "ChIJ7fEaET-bNTERpjsoh40St4Y",
                "structured_formatting": {
                    "main_text": "31 Mạc Thị Bưởi",
                    "main_text_matched_substrings": [
                        {
                            "length": 2,
                            "offset": 0
                        },
                        {
                            "length": 12,
                            "offset": 3
                        }
                    ],
                    "secondary_text": "Thành phố Hải Dương, Hải Dương, Việt Nam",
                    "secondary_text_matched_substrings": []
                },
                "description": "31 Mạc Thị Bưởi, Thành phố Hải Dương, Hải Dương, Việt Nam",
                "place_id": "ChIJ7fEaET-bNTERpjsoh40St4Y",
                "terms": [
                    {
                        "offset": 0,
                        "value": "31"
                    },
                    {
                        "offset": 3,
                        "value": "Mạc Thị Bưởi"
                    },
                    {
                        "offset": 17,
                        "value": "Thành phố Hải Dương"
                    },
                    {
                        "offset": 38,
                        "value": "Hải Dương"
                    },
                    {
                        "offset": 49,
                        "value": "Việt Nam"
                    }
                ],
                "type": [
                    "premise",
                    "geocode"
                ]
            },
            {
                "id": "",
                "name": "",
                "is_gate": "",
                "gate": null,
                "distance": 0,
                "province_id": "",
                "location": null,
                "matched_substrings": [
                    {
                        "length": 15,
                        "offset": 0
                    }
                ],
                "reference": "EkAzMSBN4bqhYyBUaOG7iyBCxrDhu59pLCBUUC4gTmFtIMSQ4buLbmgsIE5hbSDEkOG7i25oLCBWaeG7h3QgTmFtIjASLgoUChIJyfPUKkbnNTERxAdT6j2wtWsQHyoUChIJWfc-y0XnNTERNXN6Ngf24UQ",
                "structured_formatting": {
                    "main_text": "31 Mạc Thị Bưởi",
                    "main_text_matched_substrings": [
                        {
                            "length": 15,
                            "offset": 0
                        }
                    ],
                    "secondary_text": "TP. Nam Định, Nam Định, Việt Nam",
                    "secondary_text_matched_substrings": []
                },
                "description": "31 Mạc Thị Bưởi, TP. Nam Định, Nam Định, Việt Nam",
                "place_id": "EkAzMSBN4bqhYyBUaOG7iyBCxrDhu59pLCBUUC4gTmFtIMSQ4buLbmgsIE5hbSDEkOG7i25oLCBWaeG7h3QgTmFtIjASLgoUChIJyfPUKkbnNTERxAdT6j2wtWsQHyoUChIJWfc-y0XnNTERNXN6Ngf24UQ",
                "terms": [
                    {
                        "offset": 0,
                        "value": "31 Mạc Thị Bưởi"
                    },
                    {
                        "offset": 17,
                        "value": "TP. Nam Định"
                    },
                    {
                        "offset": 31,
                        "value": "Nam Định"
                    },
                    {
                        "offset": 41,
                        "value": "Việt Nam"
                    }
                ],
                "type": [
                    "street_address",
                    "geocode"
                ]
            }
        ]
    },
    "paging": null,
    "filter": null,
    "error": null
}
```
## Status Codes

| Status Code | Description |
| :--- | :--- |
| 200 | `OK` |
| 400 | `BAD REQUEST` |
| 404 | `NOT FOUND` |
| 500 | `INTERNAL SERVER ERROR` |

