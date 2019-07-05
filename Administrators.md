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
        "name": "Sr. Administrator"
      }
    }
   ....
  ],
  "links": {
    "self": "http://localhost:3000/api/v1/administrators?page%5Bnumber%5D=1&page%5Bsize%5D=25",
    "first": "http://localhost:3000/api/v1/administrators?page%5Bnumber%5D=1&page%5Bsize%5D=25",
    "prev": null,
    "next": null,
    "last": "http://localhost:3000/api/v1/administrators?page%5Bnumber%5D=1&page%5Bsize%5D=25"
  }
}
```