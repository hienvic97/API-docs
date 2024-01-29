# API Geocoding Reverse

## Giới thiệu

Geocoding Reverse API cho phép xác định ĐỊA CHỈ từ một toạ độ nhập vào, hoặc có thể xác định được TỌA ĐỘ từ một địa chỉ nhập vào.

## Params

```http
GET https://egw-development.emddi.net/api/v1/reverse-geocoding?merchant_id=3132131&location=21.013715429594125,105.79829597455202
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `key` | `string` | **Required**. API Key lấy từ TOPTOP Maps |
| `location` | `string` | **Required**. Tọa độ hoặc địa chỉ, ví dụ: 20.981971,105.864323 hoặc số 2 Nguyễn Hoàng |
## Request mẫu
```http
curl --location 'https://egw-development.emddi.net/api/v1/reverse-geocoding?merchant_id=3132131&location=21.013715429594125%2C105.79829597455202'
```
## Responses
```javascript
{
    "data": {
        "status": "OK",
        "plus_code": {
            "compound_code": "2Q7X+F8M Cầu Giấy, Hà Nội, Việt Nam",
            "global_code": "7PH72Q7X+F8M"
        },
        "results": [
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "Tầng 7 số",
                        "short_name": "Tầng 7 số",
                        "types": [
                            "subpremise"
                        ]
                    },
                    {
                        "long_name": "91",
                        "short_name": "91",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Phố Trung Kính",
                        "short_name": "P. Trung Kính",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "Tầng 7 số, 91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {},
                        "southwest": {}
                    },
                    "location": {
                        "lat": 21.0136748,
                        "lng": 105.798245
                    },
                    "location_type": "ROOFTOP",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0150237802915,
                            "lng": 105.7995939802915
                        },
                        "southwest": {
                            "lat": 21.0123258197085,
                            "lng": 105.7968960197085
                        }
                    }
                },
                "place_id": "ChIJczraY0qrNTERJkUR1heR61M",
                "types": [
                    "establishment",
                    "point_of_interest"
                ],
                "distance": 6.958,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "2Q7X+F7 Cầu Giấy, Hà Nội, Việt Nam",
                    "global_code": "7PH72Q7X+F7"
                },
                "secondary_text": "Tầng 7 số, 91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 11.957999999999998,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "91",
                        "short_name": "91",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Phố Trung Kính",
                        "short_name": "P. Trung Kính",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {},
                        "southwest": {}
                    },
                    "location": {
                        "lat": 21.0136459,
                        "lng": 105.7982677
                    },
                    "location_type": "ROOFTOP",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0149948802915,
                            "lng": 105.7996166802915
                        },
                        "southwest": {
                            "lat": 21.0122969197085,
                            "lng": 105.7969187197085
                        }
                    }
                },
                "place_id": "ChIJdWRXnlirNTERE1fa3otEONc",
                "types": [
                    "street_address"
                ],
                "distance": 8.27,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "2Q7X+F8 Cầu Giấy, Hà Nội, Việt Nam",
                    "global_code": "7PH72Q7X+F8"
                },
                "secondary_text": "91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 23.27,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "89",
                        "short_name": "89",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Phố Trung Kính",
                        "short_name": "P. Trung Kính",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "89 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {},
                        "southwest": {}
                    },
                    "location": {
                        "lat": 21.0137466,
                        "lng": 105.7983712
                    },
                    "location_type": "RANGE_INTERPOLATED",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0150955802915,
                            "lng": 105.7997201802915
                        },
                        "southwest": {
                            "lat": 21.01239761970849,
                            "lng": 105.7970222197085
                        }
                    }
                },
                "place_id": "EkA4OSBQLiBUcnVuZyBLacyBbmgsIFRydW5nIEhvw6AsIEPhuqd1IEdp4bqleSwgSMOgIE7hu5lpLCBWaWV0bmFtIhoSGAoUChIJZwqEv1irNTER43QLm6DdEeoQWQ",
                "types": [
                    "street_address"
                ],
                "distance": 8.543,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "89 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 23.543,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "91",
                        "short_name": "91",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Phố Trung Kính",
                        "short_name": "P. Trung Kính",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 21.0136968,
                            "lng": 105.7983164
                        },
                        "southwest": {
                            "lat": 21.0135694,
                            "lng": 105.7982213
                        }
                    },
                    "location": {
                        "lat": 21.0136133,
                        "lng": 105.7982323
                    },
                    "location_type": "ROOFTOP",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0149820802915,
                            "lng": 105.7996178302915
                        },
                        "southwest": {
                            "lat": 21.01228411970849,
                            "lng": 105.7969198697085
                        }
                    }
                },
                "place_id": "ChIJt8omvlirNTERDhlenmokTIg",
                "types": [
                    "premise"
                ],
                "distance": 13.14,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 28.14,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "93-91",
                        "short_name": "93-91",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Phố Trung Kính",
                        "short_name": "P. Trung Kính",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "93-91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 21.0137924,
                            "lng": 105.7983115
                        },
                        "southwest": {
                            "lat": 21.0137607,
                            "lng": 105.798043
                        }
                    },
                    "location": {
                        "lat": 21.0137766,
                        "lng": 105.7981773
                    },
                    "location_type": "GEOMETRIC_CENTER",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0151255302915,
                            "lng": 105.7995262302915
                        },
                        "southwest": {
                            "lat": 21.0124275697085,
                            "lng": 105.7968282697085
                        }
                    }
                },
                "place_id": "ChIJ-bZQlVirNTERYEt1X5MsYK4",
                "types": [
                    "route"
                ],
                "distance": 14.072,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "93-91 Phố Trung Kính, Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 29.072,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "2Q7X+F8",
                        "short_name": "2Q7X+F8",
                        "types": [
                            "plus_code"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "2Q7X+F8 Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 21.01375,
                            "lng": 105.798375
                        },
                        "southwest": {
                            "lat": 21.013625,
                            "lng": 105.79825
                        }
                    },
                    "location": {
                        "lat": 21.0137154,
                        "lng": 105.798296
                    },
                    "location_type": "GEOMETRIC_CENTER",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0150364802915,
                            "lng": 105.7996614802915
                        },
                        "southwest": {
                            "lat": 21.0123385197085,
                            "lng": 105.7969635197085
                        }
                    }
                },
                "place_id": "GhIJmXM62oIDNUARxSEbSBdzWkA",
                "types": [
                    "plus_code"
                ],
                "distance": 0.004,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "2Q7X+F8 Cầu Giấy, Hà Nội, Việt Nam",
                    "global_code": "7PH72Q7X+F8"
                },
                "secondary_text": "2Q7X+F8 Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 1000,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "Trung Hoà",
                        "short_name": "Trung Hoà",
                        "types": [
                            "political",
                            "sublocality",
                            "sublocality_level_1"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 21.0174944,
                            "lng": 105.8134782
                        },
                        "southwest": {
                            "lat": 21.0006932,
                            "lng": 105.7885711
                        }
                    },
                    "location": {
                        "lat": 21.0101531,
                        "lng": 105.7988345
                    },
                    "location_type": "APPROXIMATE",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0174944,
                            "lng": 105.8134782
                        },
                        "southwest": {
                            "lat": 21.0006932,
                            "lng": 105.7885711
                        }
                    }
                },
                "place_id": "ChIJbz9hIKGsNTERICI4KhW4qhE",
                "types": [
                    "political",
                    "sublocality",
                    "sublocality_level_1"
                ],
                "distance": 400.038,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 1000,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "Trung Hoà",
                        "short_name": "Trung Hoà",
                        "types": [
                            "administrative_area_level_3",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 21.0188531,
                            "lng": 105.8139039
                        },
                        "southwest": {
                            "lat": 21.001137,
                            "lng": 105.7887099
                        }
                    },
                    "location": {
                        "lat": 21.0096566,
                        "lng": 105.7967419
                    },
                    "location_type": "APPROXIMATE",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0188531,
                            "lng": 105.8139039
                        },
                        "southwest": {
                            "lat": 21.001137,
                            "lng": 105.7887099
                        }
                    }
                },
                "place_id": "ChIJt1Nj6KCsNTER-rOML3eci8o",
                "types": [
                    "administrative_area_level_3",
                    "political"
                ],
                "distance": 479.284,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "Trung Hoà, Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 1000,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "Cầu Giấy",
                        "short_name": "Cầu Giấy",
                        "types": [
                            "administrative_area_level_2",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "Cầu Giấy, Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 21.0562211,
                            "lng": 105.8139039
                        },
                        "southwest": {
                            "lat": 21.001137,
                            "lng": 105.7679239
                        }
                    },
                    "location": {
                        "lat": 21.0362368,
                        "lng": 105.7905825
                    },
                    "location_type": "APPROXIMATE",
                    "viewport": {
                        "northeast": {
                            "lat": 21.0562211,
                            "lng": 105.8139039
                        },
                        "southwest": {
                            "lat": 21.001137,
                            "lng": 105.7679239
                        }
                    }
                },
                "place_id": "ChIJMxD5VlerNTER_UtnLUQXaVc",
                "types": [
                    "administrative_area_level_2",
                    "political"
                ],
                "distance": 2629.122,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "Cầu Giấy, Hà Nội, Việt Nam",
                "sort_distance": 1000,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "Hà Nội",
                        "short_name": "Hà Nội",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    },
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "Hà Nội, Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 21.3850271,
                            "lng": 106.0198859
                        },
                        "southwest": {
                            "lat": 20.5623231,
                            "lng": 105.2854659
                        }
                    },
                    "location": {
                        "lat": 21.0031177,
                        "lng": 105.8201408
                    },
                    "location_type": "APPROXIMATE",
                    "viewport": {
                        "northeast": {
                            "lat": 21.3850271,
                            "lng": 106.0198859
                        },
                        "southwest": {
                            "lat": 20.5623231,
                            "lng": 105.2854659
                        }
                    }
                },
                "place_id": "ChIJKQqAE44ANTERDbkQYkF-mAI",
                "types": [
                    "administrative_area_level_1",
                    "political"
                ],
                "distance": 2555.491,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "Hà Nội, Việt Nam",
                "sort_distance": 1000,
                "vicinity": ""
            },
            {
                "id": "",
                "is_gate": "",
                "gate": [],
                "images": "",
                "source": "",
                "address_components": [
                    {
                        "long_name": "Việt Nam",
                        "short_name": "VN",
                        "types": [
                            "country",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "Việt Nam",
                "geometry": {
                    "bounds": {
                        "northeast": {
                            "lat": 23.3926504,
                            "lng": 109.6765
                        },
                        "southwest": {
                            "lat": 8.1952001,
                            "lng": 102.1440178
                        }
                    },
                    "location": {
                        "lat": 14.058324,
                        "lng": 108.277199
                    },
                    "location_type": "APPROXIMATE",
                    "viewport": {
                        "northeast": {
                            "lat": 23.3926504,
                            "lng": 109.6765
                        },
                        "southwest": {
                            "lat": 8.1952001,
                            "lng": 102.1440178
                        }
                    }
                },
                "place_id": "ChIJXx5qc016FTERvmL-4smwO7A",
                "types": [
                    "country",
                    "political"
                ],
                "distance": 816776.204,
                "main_text": "",
                "name": "",
                "plus_code": {
                    "compound_code": "",
                    "global_code": ""
                },
                "secondary_text": "Việt Nam",
                "sort_distance": 1000,
                "vicinity": ""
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

