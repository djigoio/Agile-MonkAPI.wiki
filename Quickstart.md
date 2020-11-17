A test admin user is generated whenever you seed the database. Here are their credentials
```json
  email: test@monkey.com
  password: Aa123456
```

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
Now you can access the users and customers endpoints. For futher information about these two, please visit their pages.