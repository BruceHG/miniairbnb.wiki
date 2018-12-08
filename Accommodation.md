### Search
```http
GET /item/search/
```
##### Parameters:
- **keyword**

    - match the `title` first
    - match the `address` then
    - then the `desc`

- **page_size** *optional* default 16
- **page** *optional* index of current request, default 0
- **check_in** *optional*
- **check_out** *optional*
- **guest_num** *optional*

- **min_price** *optional*, for filter
- **max_price** *optional*, for filter

- **min_rating** *optional*, for filter
- **max_rating** *optional*, for filter

- **sortby** *optional*, for filter default is ranking by price increasing
    We only support:
    - 0: ranking by price inc
    - 1: ranking by price dec
    - 2: ranking by rating inc
    - 3: ranking by rating dec

- **types** *optional*, for filter

    We only support:

    - 0: house
    - 1: flat
    - 2: apartment
    - 3: townhouse
    - 4: others

    as build-in enum, split by `,`

- **features** *optional*, for filter
    
    Like `type`, split by `,`.

    Available values can be required from server.

##### Possible error codes:
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "host request list",
    "data": {
        "total_page": 40,
        "accommodations": [
            {
                "i_id": 123,
                "username": "host",
                "title": "天上人间",
                "i_type": 0,
                "price_per_day": 140,
                "rating": 3,
                "album_first": "http://a.b/q.jpg",
                "address": "5 Anzac Parade, Kingsford, NSW",
                "latitude": "-33.87499010001059",
                "longitude": "151.19755490986574"
            }
        ]
    }
}
```
- **pic** is the first image in album

**NOTICE** frontend should sort the response data by price (asc, desc)


### Get features
To get all the features server supports
```http
GET /item/features/
```
##### Possible error codes:
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "features",
    "data": {
        "0": "Wi-Fi",
        "1": "Parking",
        "2": "non-smoking"
    }
}
```
### Item detail
```http
GET /item/{$item_id}/
```
##### Possible error codes:
- **400** item not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "accommodation detail",
    "data": {
        "i_id": 123,
        "username": "host",
        "title": "天上人间",
        "desc": "龙哥活儿全！
        
        手机不挣钱，交个朋友。
        。。。
        ",
        "i_type": 0,
        "price_per_day": "$138",
        "guest_num": 2,
        "bedroom_num": 1,
        "bed_num": 1,
        "bathroom_num": 1,
        "address": "5 Anzac Parade,Kingsford,NSW",
        "latitude": "-33.86515254975741",
        "longitude": "151.19189588780822",
        "rating": 3.5,
        "rules": 0,
        "album": [
            "item/album/17061/12351/0.jpg",
            "http://a.b/2.jpg",
            "http://a.b/3.jpg"
        ],
        "features": [
            "0",
            "1",
            "2"
        ]
    }
}
```
- **rules** enum
    - 0: free cancel
    - 1: free cancel before 24h
    - 2: charging 10% for cancellation
    - ...
### Accommodation available date and max guests number
```http
GET /item/{$item_id}/available_info/
```
##### Possible error codes:
- **400** item not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "accommodation detail",
    "data": {
        "max_guests": 5,
        "available_date": [
            {
                "begin": "2018-08-01",
                "end": "2018-08-15"
            },
            {
                "begin": "2018-08-18",
                "end": "2018-08-21"
            }
        ]
    }
}
```
### Update item
```http
POST /item/update_item/{$item_id}/
```
##### HEADERS:
- **username**
##### Parameters:
- **title**
- **desc**
- **i_type**

    We only support:

    - 0: house
    - 1: flat
    - 2: apartment
    - 3: townhouse
    - 4: others

- **price_per_day**
- **avaliable** eg "checkin_1,checkout_1,checkin_2,checkout_2"
- **guest_num** 1
- **bedroom_num** 1
- **bed_num** 1
- **bathroom_num** 1
- **address**
- **rules** 0 or 1 or 2
- **album** url(s), separated by ',' eg "static/album/tmp/whatever.png,static/album/xxx/xxx/123.jpg"
- **features** separated by `,`. eg 0,1,2

    We currently support:

    - 0: Wifi
    - 1: Parking
    - 2: Nonsmoking

##### Possible error codes:
- **400** invalid user
- **400** invalid update
- **400** user not found
- **400** item not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "update successful"
}
```
### Upload item album
```http
POST /item/upload_image/
```
##### HEADERS:
- **username**
- **Content-Type: multipart/form-data**
##### Parameters:
- **image** binary
##### Possible error codes:
- **400** invalid host
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "update successful",
    "data": {
        "url": "static/album/tmp/xxx.jpg"
    }
}
```
### Create item
```http
POST /item/create_item/
```
##### HEADERS:
- **username**
##### Parameters:
- **title**
- **desc**
- **i_type**

    We only support:

    - 0: house
    - 1: flat
    - 2: apartment
    - 3: townhouse
    - 4: others

- **price_per_day**
- **avaliable** eg "checkin_1,checkout_1,checkin_2,checkout_2"
- **guest_num** 1
- **bedroom_num** 1
- **bed_num** 1
- **bathroom_num** 1
- **address**
- **rules** 0 or 1 or 2
- **album** *optional* url(s), separated by ',' eg "static/album/tmp/whatever.png,static/album/xxx/xxx/123.jpg"
- **features** separated by `,`. eg 0,1,2

    We currently support:

    - 0: Wifi
    - 1: Parking
    - 2: Nonsmoking

##### Possible error codes:
- **400** invalid host
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "creation successful",
    "data": {
        "item_id": 21341
    }
}
```