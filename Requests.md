### View orders
```http
GET /order/requests/
```
##### HEADERS:
- **username**
##### Possible error codes:
- **400** item not found
- **400** host not found
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "orders",
    "data": [
        {
            "title": xxxx,
            "album_first": xxx/xxx/xxx.jpg,
            "o_id": 1,
            "user": 2,
            "checkin": "2018-09-22",
            "checkout": "2018-10-14",
            "guest_num": 1,
            "price_per_day": 79,
            "comment": ""
        },
        {
            "title": xxxx,
            "album_first": xxx/xxx/xxx.jpg,
            "o_id": 2,
            "user": 2,
            "checkin": "2018-09-22",
            "checkout": "2018-10-14",
            "guest_num": 1,
            "price_per_day": 79,
            "comment": ""
        }
    ]
}
```
### Order approve
```http
POST /order/approve/{$order_id}/
```
##### HEADERS:
- **username**
##### Possible error codes:
- **400** order and host do not match
- **400** user not found
- **400** host not found
- **400** order not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "approve successful"
}
```
### Order reject
```http
POST /order/reject/{$order_id}/
```
##### HEADERS:
- **username**
##### Possible error codes:
- **400** order and host do not match
- **400** reject failed, accepted, completed or rejected order
- **400** user not found
- **400** host not found
- **400** order not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "reject successful"
}
```