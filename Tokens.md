## Verify if access token is active:

**GET** `/api/v1/user/verify_token`

**HEADER**

```javascript
"Content-Type" : application/json
"access-token":  b9fd219e93f889280c400aa3bf4928046538f09e
```

**RESPONSE**

```javascript
{
  "access_token": "b9fd219e93f889280c400aa3bf4928046538f09e",
  "active": true
}
```