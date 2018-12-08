### Login
```http
POST /login/
```
##### Parameters:
- **username**
- **password**
##### Possible error response:
- **400** Wrong password
- **400** User not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "Successful login",
    "data": {
        "username": "a",
        "status": 0,
        "avatar": null
    }
}
```
- **status** 

    0: guest
    
    1: pending_host
    
    2: host
    
    3: admin

### Register
```http
POST /login/
```
##### Parameters:
- **username**
- **email**
- **password**
- **avatar** *optinal*
- **firstname** *optinal*
- **lastname** *optinal*
- **birthday** *optinal*
##### Possible error codes:
- **400** username has been registered
- **400** email has been registered
- **400** User not found
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "Successful register",
    "data": {
        "username": "a",
        "status": 0,
        "avatar": null
    }
}
```