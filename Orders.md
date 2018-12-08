Need backend to refine this after the data structure has been decided in backend.
### Booking
```http
POST /order/booking/
```
##### HEADERS:
- **username**
##### Parameters:
- **item_id**
- **check_in**
- **check_out**
- **guest_num**
- **comment** *optinal*, the message the guest gonna pass to the host
##### Possible error codes:
- **101** check_in/check_out date error
- **102** number of guests error
- **400** item not found
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "booking successfully",
    "data": {
        "order_id": 3
    }
}
```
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
### Guest view orders
```http
GET /order/orders/
```
##### HEADERS:
- **username**
##### Possible error codes:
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
            "o_id": 4,
            "item": 21177793,
            "checkin": "2018-10-27",
            "checkout": "2018-11-14",
            "guest_num": 1,
            "price_per_day": 333,
            "comment": "",
            "status": 0 or 1 or 2 or 3 or 4,
            "rules": 0 or 1 or 2,
            "rating": 2
        },
        {
            "title": xxxx,
            "album_first": xxx/xxx/xxx.jpg,
            "o_id": 4,
            "item": 21177793,
            "checkin": "2018-10-27",
            "checkout": "2018-11-14",
            "guest_num": 1,
            "price_per_day": 333,
            "comment": "",
            "status": 0 or 1 or 2 or 3 or 4, (Pending, Accepted, Completed, Rejected, Completed_and_rated)
            "rules": 0 or 1 or 2,
            "rating": null
        }
    ]
}
```
### Order cancellation
```http
DELETE /order/cancel/{$order_id}/
```
##### HEADERS:
- **username**
##### Possible error codes:
- **400** order and user do not match
- **400** cancel failed, completed or rejected order
- **400** user not found
- **400** order not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "cancellation successful"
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
### Order rating
```http
POST /order/rating/{$order_id}/
```
##### HEADERS:
- **username**
##### Parameters:
- **rating** 0 - 5
##### Possible error codes:
- **400** order and user do not match
- **400** uncompleted order
- **400** rated order
- **400** rating must between 0 - 5
- **400** order not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "rating successful"
}
```