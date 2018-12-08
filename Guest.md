### Requst to become host
```http
PUT /user/becomehost/
```
##### Headers:
- **username**
##### Parameters:
- **phone**
##### Possible error codes:
- **400** you already are a host
- **400** user not found
- **400** this user is waiting authentication
- **400** this phone number has been used
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "request has been sent",
    "data": {
        "username": "a",
        "status": 0,
        "avatar": "http://aa.bb.cc/1.png"
    }
}
```
### Get profile detail
```http
GET /user/profile/
```
##### Headers:
- **username**
##### Possible error codes:
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "User profile",
    "data": {
        "username": "a",
        "email": "a@a.com",
        "status": 0,
        "avatar": "http://aa.bb.cc/1.png",
        "firstname": "test",
        "lastname": "test",
        "birthday": "1999-01-01",
        "guest_c_time": "",
        "phone": "0415999999",
        "host_c_time": ""
    }
}
```
These fileds only appear when `status` is `2`(Host):

- **phone** 
- **host_c_time**
### edit profile detail
```http
POST /user/update_profile/
```
##### Headers:
- **username**
##### Parameters:
- **avatar**
- **firstname**
- **lastname**
- **birthday**
##### Possible error codes:
- **400** user not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "update successful"
}
```