# API
We use RESTful API.

All in all, the uniform style of our RESTful API response is like:
```json
{
    "code": 200,
    "msg": "Successful Login",
    "data": {
        "username": "test",
        ...
        }
}
```
and
```json
{
    "code": 400,
    "msg": "Wrong password"
}
```
- **code** the code specifies this response, especially for error response
- **msg** the msg could be displayed to user
- **data** the response payload, **ONLY** appears in success response

[Register and Login](Register_Login)

[Guest](Guest)

[Admin](Admin)

[Host](Host)

[Accommodation](Accommodation)

[Orders](Orders)

[Requests](Requests)