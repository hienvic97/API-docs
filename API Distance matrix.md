# API Distance matrix

## Giới thiệu

Distance Matrix API là api tính toán 1 chuỗi các lộ trình di chuyển từ một danh sách điểm đến một điểm (hay gọi là ma trận điểm - điểm). Ý nghĩa của api này là liệt kê được theo thứ tự từ gần đến xa của 1 ma trận các điểm, phục vụ cho việc tối ưu dịch vụ.

## Params

```http
GET https://egw-development.emddi.net/api/v1/distance-matrix?origins=10.74821917%2C106.661378311%7C10.7482432%2C106.6614453%7C10.7483532%2C106.6613751&destinations=21.03876%2C105.79810&mode=car&weighting=1
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `key` | `string` | **Required**. API Key lấy từ TOPTOP Maps |
 `origin` | `string` | **Required**. Tọa độ bắt đầu, ví dụ: 20.981971,105.864323 |
| `destination` | `string` | **Required**. Tọa độ kết thúc, ví dụ: 21.03876,105.79810 |
| `mode` | `string` | **Required**.Loại phương tiện, ví dụ: car hoặc bike|
| `weighting` | `string` | **Required**.Sắp xếp kết quả theo: 0 là ngắn nhất; 1 là nhanh nhất, ví dụ: 1|
## Request mẫu
```http
curl --location 'https://egw-development.emddi.net/api/v1/distance-matrix?origins=10.74821917%2C106.661378311%7C10.7482432%2C106.6614453%7C10.7483532%2C106.6613751&destinations=21.03876%2C105.79810&mode=car&weighting=1'
```
## Responses
```javascript
{
    "data": {
        "destination_addresses": [
            "3 Đ. Nguyễn Khánh Toàn, Quan Hoa, Cầu Giấy, Hà Nội, Việt Nam"
        ],
        "origin_addresses": [
            "PMX6+8H2, Phường 11, Quận 8, Thành phố Hồ Chí Minh, Việt Nam",
            "PMX6+8H2, Phường 11, Quận 8, Thành phố Hồ Chí Minh, Việt Nam",
            "10 Đ. Vĩnh Nam, Phường 11, Quận 8, Thành phố Hồ Chí Minh, Việt Nam"
        ],
        "rows": [
            {
                "elements": [
                    {
                        "distance": {
                            "text": "1.697 km",
                            "value": 1696864
                        },
                        "duration": {
                            "text": "1 ngày 4 giờ",
                            "value": 101173
                        },
                        "status": "OK"
                    }
                ]
            },
            {
                "elements": [
                    {
                        "distance": {
                            "text": "1.697 km",
                            "value": 1696865
                        },
                        "duration": {
                            "text": "1 ngày 4 giờ",
                            "value": 101173
                        },
                        "status": "OK"
                    }
                ]
            },
            {
                "elements": [
                    {
                        "distance": {
                            "text": "1.697 km",
                            "value": 1696878
                        },
                        "duration": {
                            "text": "1 ngày 4 giờ",
                            "value": 101176
                        },
                        "status": "OK"
                    }
                ]
            }
        ],
        "status": "OK"
    },
    "paging": null,
    "filter": null,
    "error": null
}
## Status Codes

| Status Code | Description |
| :--- | :--- |
| 200 | `OK` |
| 400 | `BAD REQUEST` |
| 404 | `NOT FOUND` |
| 500 | `INTERNAL SERVER ERROR` |

