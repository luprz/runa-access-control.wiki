## All administrators:

**GET** `/api/v1/administrators`

**HEADER**

```javascript
"Content-Type" : application/json
"access-token":  [access-token]
"client": [client]
"uid": [uid]
```

**RESPONSE**

```javascript
{
  "data": [
    {
      "id": "13",
      "type": "administrators",
      "attributes": {
        "email": "admin@admin.com",
        "name": "Sr. Administrator",
        "position": "RRHH"
      }
    }
   ....
  ],
  "links": {...}
}
```