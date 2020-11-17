Welcome to the MonkAPI wiki.

For endpoint instructions, please follows the links in the right sidebar 😇

To generate a user and log in with it, do the following:
## POST /signup/
Body:
```json
{
  "user": {
    "email": "a@bc.com",
    "password": "Aa123456"
  }
}
```
Should return:

```json
{
    "status": "CREATED",
    "message": "User registered",
    "data": {
        "id": 14,
        "email": "a@bc.com",
        "created_at": "2020-11-17T15:16:23.775Z",
        "updated_at": "2020-11-17T15:16:23.775Z",
        "is_admin": false
    }
}
```

## POST /login/
Body:
```json
{
  "user": {
    "email": "a@bc.com",
    "password": "Aa123456"
  }
}
```

Should return:
```json
{
    "status": "OK",
    "message": "Login completed",
    "data": {
        "token": "Long random token 🔢 "
    }
}
```
