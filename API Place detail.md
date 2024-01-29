# API Place details

## Giới thiệu

Place detail là API cho phép người dùng truyền vào place_id (là đầu ra từ API Autocomplete phía bên trên), khi đó kết quả trả về là toạ độ (latitude/longitude) của place_id vừa truyền.

## Params

```http
GET https://egw-development.emddi.net/api/v1/place/details?place_id=ChIJydAuikYvdTERTLyg54vfZFs&merchant_id=3132131
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `key` | `string` | **Required**. API Key lấy từ TOPTOP Maps |
| `place_id` | `string` | **Required**. Place ID lấy từ Autocomplete |

## Request mẫu
```http
curl --location 'https://egw-development.emddi.net/api/v1/place/details?place_id=ChIJydAuikYvdTERTLyg54vfZFs&merchant_id=3132131'
```
## Responses
```javascript
{
    "data": {
        "html_attributions": null,
        "status": "OK",
        "result": {
            "geometry": {
                "location": {
                    "lat": "10.7751033",
                    "lng": "106.7046913"
                },
                "viewport": {
                    "northeast": {
                        "lat": "10.7764904302915",
                        "lng": "106.7059962302915"
                    },
                    "southwest": {
                        "lat": "10.7737924697085",
                        "lng": "106.7032982697085"
                    }
                }
            },
            "formatted_address": "31 Mạc Thị Bưởi, Bến Nghé, Quận 1, Thành phố Hồ Chí Minh, Việt Nam",
            "name": "31 Mạc Thị Bưởi",
            "address_components": [
                {
                    "value": "",
                    "long_name": "31",
                    "short_name": "31",
                    "types": [
                        "street_number"
                    ]
                },
                {
                    "value": "",
                    "long_name": "Mạc Thị Bưởi",
                    "short_name": "Mạc Thị Bưởi",
                    "types": [
                        "route"
                    ]
                },
                {
                    "value": "",
                    "long_name": "Quận 1",
                    "short_name": "Quận 1",
                    "types": [
                        "administrative_area_level_2",
                        "political"
                    ]
                },
                {
                    "value": "",
                    "long_name": "Thành phố Hồ Chí Minh",
                    "short_name": "Thành phố Hồ Chí Minh",
                    "types": [
                        "administrative_area_level_1",
                        "political"
                    ]
                },
                {
                    "value": "",
                    "long_name": "Việt Nam",
                    "short_name": "VN",
                    "types": [
                        "country",
                        "political"
                    ]
                }
            ],
            "place_id": "ChIJydAuikYvdTERTLyg54vfZFs",
            "format-address": "",
            "province_id": "",
            "type": "",
            "detail": {
                "province_id": "",
                "province_name": "",
                "district_id": "",
                "district_name": "",
                "ward_id": "",
                "ward_name": "",
                "ward_code": ""
            },
            "is_gate": "",
            "gate": null,
            "adr_address": "<span class=\"street-address\">31 Mạc Thị Bưởi</span>, <span class=\"extended-address\">Bến Nghé</span>, <span class=\"locality\">Quận 1</span>, <span class=\"region\">Thành phố Hồ Chí Minh</span>, <span class=\"country-name\">Việt Nam</span>",
            "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/geocode-71.png",
            "icon_background_color": "#7B9EB0",
            "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/generic_pinlet",
            "main_text": "",
            "plus_code": {
                "compound_code": "QPG3+2V Quận 1, Thành phố Hồ Chí Minh, Việt Nam",
                "global_code": "7P28QPG3+2V"
            },
            "reference": "ChIJydAuikYvdTERTLyg54vfZFs",
            "secondary_text": "31 Mạc Thị Bưởi, Bến Nghé, Quận 1, Thành phố Hồ Chí Minh, Việt Nam",
            "types": [
                "street_address"
            ],
            "url": "https://maps.google.com/?q=31+M%E1%BA%A1c+Th%E1%BB%8B+B%C6%B0%E1%BB%9Fi,+B%E1%BA%BFn+Ngh%C3%A9,+Qu%E1%BA%ADn+1,+Th%C3%A0nh+ph%E1%BB%91+H%E1%BB%93+Ch%C3%AD+Minh,+Vi%E1%BB%87t+Nam&ftid=0x31752f468a2ed0c9:0x5b64df8be7a0bc4c",
            "utc_offset": 420,
            "vicinity": ""
        }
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

