### Get the list of 'Become Host' requests
```http
GET /hostadmin/requests
```
##### Headers:
- **username** the `username` of admin
##### Possible error codes:
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "host request list",
    "data": [
        {
            "username": "test",
            "avatar": null,
            "phone": "123456"
        }
    ]
}
```
### Approve one request
```http
POST /hostadmin/approve/
```
##### Headers:
- **username** the `username` of admin
##### Parameters:
- **username** the `username` of the applicant
##### Possible error codes:
- **400** user not found
- **400** host request mismatch
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "request has been approved"
}
```
### Decline one request
```http
POST /hostadmin/decline/
```
##### Headers:
- **username** the `username` of admin
##### Parameters:
- **username** the `username` of the applicant
##### Possible error codes:
- **400** user not found
- **400** host request mismatch
- **400** other Exceptions
##### Success response:
```json
{
    "code": 200,
    "msg": "request has been declined"
}
```