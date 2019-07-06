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

## Create a administrator:

**POST** `/api/v1/administrators`

**HEADER**

```javascript
"Content-Type" : application/json
"access-token":  [access-token]
"client": [client]
"uid": [uid]
```

**PARAMS**

```javascript
{
  "administrator": {
    "name": "Sr. Administrator",
    "email": "admin@admin.com",
    "password": "[PASSWORD]",
    "position": "RRHH"
  }
} 
```

**RESPONSE**

```javascript
{
  "data": {
    "id": "14",
    "type": "administrators",
    "attributes": {
      "email": "admin@admin.com",
      "name": "Sr. Administrator",
      "position": "RRHH"
    }
  }
}
```

## Show an administrator:

**GET** `/api/v1/administrators/:id`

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
  "data": {
    "id": "6",
    "type": "administrators",
    "attributes": {
      "email": "admin@admin.com",
      "name": "Sr. Admin",
      "position": "RRHH"
    }
  }
}
```

## Update a administrator:

**PATCH** `/api/v1/administrators/:id`

**HEADER**

```javascript
"Content-Type" : application/json
"access-token":  [access-token]
"client": [client]
"uid": [uid]
```

**PARAMS**

```javascript
{
  "administrator": {
    "name": "Sr. Administrator",
    "email": "admin@admin.com",
    "password": "[PASSWORD]",
    "position": "RRHH"
  }
} 
```

**RESPONSE**

```javascript
{
  "data": {
    "id": "14",
    "type": "administrators",
    "attributes": {
      "email": "admin@admin.com",
      "name": "Sr. Administrator",
      "position": "RRHH"
    }
  }
}
```

## Delete an administrator:

**DELETE** `/api/v1/administrators/:id`

**HEADER**

```javascript
"Content-Type" : application/json
"access-token":  [access-token]
"client": [client]
"uid": [uid]
```

**RESPONSE**

```javascript

  no_content

```
