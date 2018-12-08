### Ads List
To get all released Ads for the host (distinguished by the username)
```http
GET /user/ads/
```
##### HEADERS:
- **username** It must be provided by the Get request.
##### Possible error codes:
- **400** invalid host
- **400** host not found
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "host ads list",
    "data": [
        "total_ads": 5,
        "accommodations": [
            {
                "i_id": 123,
                "description":[
                    {
                    "title": "天上人间",
                    "price_per_day": 140,
                    "album_first": "http://a.b/q.jpg",
                    "address": "5 Anzac Parade, Kingsford, NSW"
                    }
                ]
            }
        ]
    ]
}
```
**Note**: the value of "description" is a array type, it contains only one element which is a dictionary element.

### Ads delete
This type of Get request is used to delete a released Ad
```http
DELETE /user/ad_delete/{$item_id}/
```
##### HEADERS:
- **username** It must be provided by the Get request.
##### Possible error codes:
- **400** invalid host
- **400** item not found
- **400** host not found
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "host ads list",
    "data": [
        "total_ads": 5,
        "accommodations": [
            {
                "i_id": 123,
                "description":[
                    {
                    "title": "天上人间",
                    "price_per_day": 140,
                    "album_first": "http://a.b/q.jpg",
                    "address": "5 Anzac Parade, Kingsford, NSW"
                    }
                ]
            }
        ]
    ]
}
```