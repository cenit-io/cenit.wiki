
## POST /webhooks.json

curl --data @./webhook.json -i -X POST -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/webhooks.json

# webhook.json
{
  "webhook": {
      "name": "Add Product",
      "path": "add_product",
      "purpose": "send"
  }
}

# POST /connections.json
========================

curl --data @./connection.json -i -X POST -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connections.json

# connection.json
{
 "connection": {
   "name": "Store I",
   "slug": "store-i",
   "url": "http://localhost:3001"
  }
}

# POST /connection_roles.json
=============================

curl --data @./connection_role.json -i -X POST -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connection_roles.json

{
 "connection_role": {
    "name": "Seller",
    "slug": "seller",
    "webhooks_attributes": [
        {
          "name": "Update Product",
          "slug": "update-product",
          "path": "update_product",
          "purpose": "send"
        },
        {
          "name": "Add Product",
          "slug": "add-product",
          "path": "update_product",
          "purpose": "send"
        }
    ],
    "connections_attributes": [
      {
       "name": "Store I",
       "slug": "store-i",
       "url": "http://localhost:3001"
      },
      {
       "name": "Store II",
       "slug": "store-ii",
       "url": "http://localhost:3002"
      }
    ]
  }  
}



curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connections.json