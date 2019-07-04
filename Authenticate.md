## Create a new session

**POST** `/api/v1/users/sign_in`

**PARAMS**
```javascript
{ 
    "email": "email@localhost.com"
    "password": "[Password]"
}
```

**RESPONSE**
```javascript
{
  "data": {
    "id": 1,
    "email": "email@localhost.com",
    "provider": "email",
    "uid": "email@localhost.com",
    "allow_password_change": false,
    "name": null,
    "nickname": null,
    "image": null,
    "type": "user"
    ...
  }
}
```

## Destroy a session:

**DELETE** `/api/v1/users/sign_out`

**HEADERS**

```javascript
"Content-Type" : application/json
"access-token":  [access-token]
"client" : [client]
"uid" : [uid]
```
| Tables         | value            |
| -------------- |:----------------:|
| Content-Type   | application/json |
| access-token   | [access-token]   |
| client         | [client]         |
| uid            | [uid]            |

**RESPONSE**

```javascript
{
  "success": true
}
```
