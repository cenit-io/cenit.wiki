##Connection

### Create

```bash
curl --data @./connection.json -i -X POST \
   -H 'X-User-Access-Key: N196371715' \
   -H 'X-User-Access-Token: sAgxA1kviRKnMA3eFx5_' \ 
   -H 'Content-type:application/json' \
   http://localhost:3001/setup/connection
```

```json
{
 "connection":
  {
    "name": "New1111 Connection",
    "url": "http://www.newconnection.org"
  } 
}
```

### Show

```bash
curl -i -X GET \
  -H 'X-User-Access-Key: N196371715' \
  -H 'X-User-Access-Token: sAgxA1kviRKnMA3eFx5_' \
  http://localhost:3001/setup/connection/553995c06d69677e50000000
```

### Update

```bash
curl --data @./connection.json -i -X PUT \
  -H 'X-User-Access-Key: N196371715' \
  -H 'X-User-Access-Token: sAgxA1kviRKnMA3eFx5_' \
  -H 'Content-type:application/json' \
  http://localhost:3001/setup/connection/553995c06d69677e50000000
```

```ruby
{
 "connection":
  {
    "name": "New1112 Connection",
    "url": "http://www.newconnection.org"
  } 
}
```

### Index

```bash
curl -i -X GET \
  -H 'X-User-Access-Key: N196371715' \
  -H 'X-User-Access-Token: sAgxA1kviRKnMA3eFx5_' \ 
  http://localhost:3001/setup/connection
```

### Delete

```bash
curl -i -X DELETE \
  -H 'X-User-Access-Key: N196371715' \
  -H 'X-User-Access-Token: sAgxA1kviRKnMA3eFx5_' \    
  http://localhost:3001/setup/connection/553995c06d69677e50000000
```

## Connection Role

### create
```bash
curl --data @./connection_role.json -i -X POST \
  -H 'X-User-Access-Key: N196371715' \
  -H 'X-User-Access-Token: sAgxA1kviRKnMA3eFx5_' \
  -H 'Content-type:application/json' 
  http://localhost:3001/setup/connection_role
```
create connection_role with nested fields

```json
{
    "connection_role": {
      "webhooks_attributes": [
          {
            "name": "Update Product1",
            "path": "update_product",
            "purpose": "send"
          },
          {
            "name": "Add Product1",
            "path": "update_product",
            "purpose": "send"
          }
      ],
        "name": "Seller1"
    }
}
```