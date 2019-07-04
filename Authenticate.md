## Create a new session

**POST** `/api/v1/users/sign_in`

**PARAMS**
```javascript
{ 
    "user": {
        "email": "email@localhost.com"
        "password": "[Password]"
    } 
}
```

**RESPONSE**
```javascript
{
  "data": {
    "id": "1",
    "type": "users",
    "attributes": {
      "email": "email@localhost.com",
      "access-token": "b9fd219e93f889280c400aa3bf4928046538f09e"
      ...
    }
  }
}
```

## Destroy a session:

**DELETE** `/api/v1/users/sign_out`

**HEADER**

```javascript
"Content-Type" : application/json
"access-token":  b9fd219e93f889280c400aa3bf4928046538f09e
```
**RESPONSE**

```javascript
{
  "message": "Session has beed closed successfully",
  "status" : "success"
}
```
