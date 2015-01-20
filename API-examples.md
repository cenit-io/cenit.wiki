#Webhooks

## Create: POST /webhooks.json

```ruby
# /setup/webhooks_controller.rb
def create
  @webhook = Setup::Webhook.new(permited_attributes)
  if @webhook.save
    render json: @webhook, status: :created, location: @webhook
  else
    render json: @webhook.errors, status: :unprocessable_entity
  end
end

...
def permited_attributes 
  params[:webhook].permit(:id, :name, :path, :purpose, 
        data_type_attributes: [:id, :name], 
        data_type_response_attributes: [:id, :name], 
        connection_roles_attributes: [:id, :name, connections_attributes: [:id, :name, :url]])
end
```

```
curl --data @./webhook.json -i -X POST -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/webhooks.json
```

```json
// webhook.json
{
  "webhook": {
      "name": "Add Product",
      "path": "add_product",
      "purpose": "send"
  }
}
```

## Index: GET /webhooks

```ruby
# /setup/webhooks_controller.rb
def index
  @webhooks = Setup::Webhook.all
end
```

```ruby
#/setup/webhooks/index.json.rabl

collection @webhooks
extends "setup/webhooks/show"
```

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/webhooks.json
```

```json
[
    {
        "name": "Update Product",
        "path": "update_product",
        "purpose": "send",
        "connection_roles": [
            {
                "name": "Seller",
                "connections": [
                    {
                        "name": "Store I",
                        "id": "54bc92036d6967233b0a0000"
                    },
                    {
                        "name": "Store II",
                        "id": "54bc92036d6967233b0b0000"
                    }
                ],
                "id": "54bc92036d6967233b0d0000"
            }
        ],
        "url_parameters": [],
        "headers": [],
        "id": "54bc92036d6967233b080000"
    },
    {
        "name": "Add Product",
        "path": "update_product",
        "purpose": "send",
        "connection_roles": [
            {
                "name": "Seller",
                "connections": [
                    {
                        "name": "Store I",
                        "id": "54bc92036d6967233b0a0000"
                    },
                    {
                        "name": "Store II",
                        "id": "54bc92036d6967233b0b0000"
                    }
                ],
                "id": "54bc92036d6967233b0d0000"
            }
        ],
        "url_parameters": [],
        "headers": [],
        "id": "54bc92036d6967233b090000"
    }
]
```

## Show: GET /webhooks/54bc92036d6967233b090000

```ruby
# /setup/webhooks_controller.rb
def show
end
```

```ruby
#/setup/webhooks/show.json.rabl

object @webhook

node(:id){|e| e.id.to_s }
attributes :name, :path, :purpose

child(:connection_roles, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name
  
  child(:connections, object_root: false) do
    node(:id){|e| e.id.to_s }
    attributes :name 
  end  
end

child(:data_type, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name
end

child(:data_type_response, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name
end  

child(:url_parameters, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :key, :value
end  

child(:headers, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :key, :value
end
```

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/webhooks/54bc92036d6967233b090000.json
```

```json
{
    "name": "Add Product",
    "path": "update_product",
    "purpose": "send",
    "connection_roles": [
        {
            "name": "Seller",
            "connections": [
                {
                    "name": "Store I",
                    "id": "54bc92036d6967233b0a0000"
                },
                {
                    "name": "Store II",
                    "id": "54bc92036d6967233b0b0000"
                }
            ],
            "id": "54bc92036d6967233b0d0000"
        }
    ],
    "url_parameters": [],
    "headers": [],
    "id": "54bc92036d6967233b090000"
}
```



# Connections
## Create: POST /connections.json

```ruby
# /setup/connections_controller.rb
def create	  
  @connection = Setup::Connection.new(permited_attributes)
  if @connection.save
    render json: @connection, status: :created, location: @connection
  else
    render json: @connection.errors, status: :unprocessable_entity
  end
end

...
def permited_attributes
  params[:connection].permit(:id, :name, :url, 
    connection_roles_attributes: [:id, :name, webhooks_attributes: [:id, :name, :path, :purpose]])
end
```

```
curl --data @./connection.json -i -X POST -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connections.json
```

```json
[
    {
        "name": "Store I",
        "url": "http://localhost:3001",
        "key": "C037574135",
        "token": "8KA2ntkwNyxrayz1ifHj",
        "connection_roles": [
            {
                "name": "Seller",
                "webhooks": [
                    {
                        "name": "Update Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b080000"
                    },
                    {
                        "name": "Add Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b090000"
                    }
                ],
                "id": "54bc92036d6967233b0d0000"
            }
        ],
        "id": "54bc92036d6967233b0a0000"
    },
    {
        "name": "Store II",
        "url": "http://localhost:3002",
        "key": "C776126437",
        "token": "rzxsYBch2iLPsP8tH3ka",
        "connection_roles": [
            {
                "name": "Seller",
                "webhooks": [
                    {
                        "name": "Update Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b080000"
                    },
                    {
                        "name": "Add Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b090000"
                    }
                ],
                "id": "54bc92036d6967233b0d0000"
            }
        ],
        "id": "54bc92036d6967233b0b0000"
    }
]
```

## Index: GET /connections.json

```ruby
# /setup/connections_controller.rb
def index
  @connections = Setup::Connection.all
end
```

```ruby
# /setup/connections/index.json.rabl

collection @connections
extends "setup/connections/show"
```

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connections.json
```

```json
[
    {
        "name": "Store I",
        "url": "http://localhost:3001",
        "key": "C037574135",
        "token": "8KA2ntkwNyxrayz1ifHj",
        "connection_roles": [
            {
                "name": "Seller",
                "webhooks": [
                    {
                        "name": "Update Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b080000"
                    },
                    {
                        "name": "Add Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b090000"
                    }
                ],
                "id": "54bc92036d6967233b0d0000"
            }
        ],
        "id": "54bc92036d6967233b0a0000"
    },
    {
        "name": "Store II",
        "url": "http://localhost:3002",
        "key": "C776126437",
        "token": "rzxsYBch2iLPsP8tH3ka",
        "connection_roles": [
            {
                "name": "Seller",
                "webhooks": [
                    {
                        "name": "Update Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b080000"
                    },
                    {
                        "name": "Add Product",
                        "path": "update_product",
                        "purpose": "send",
                        "id": "54bc92036d6967233b090000"
                    }
                ],
                "id": "54bc92036d6967233b0d0000"
            }
        ],
        "id": "54bc92036d6967233b0b0000"
    }
]
```

# Show: GET /connections/54bc92036d6967233b0b0000

```ruby
# /setup/connections_controller.rb
def show
end
```

```ruby
# /setup/connections/show.json.rabl

object @connection

node(:id){|e| e.id.to_s }
attributes :name, :url, :key, :token

child(:connection_roles, object_root: false) do
  node(:id){|e| e.id.to_s }
  attributes :name

  child(:webhooks, object_root: false) do
    node(:id){|e| e.id.to_s }
    attributes :name, :path, :purpose
  end  
end
```

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connections/54bc92036d6967233b0b0000.json
```

```
{
    "name": "Store II",
    "url": "http://localhost:3002",
    "key": "C776126437",
    "token": "rzxsYBch2iLPsP8tH3ka",
    "connection_roles": [
        {
            "name": "Seller",
            "webhooks": [
                {
                    "name": "Update Product",
                    "path": "update_product",
                    "purpose": "send",
                    "id": "54bc92036d6967233b080000"
                },
                {
                    "name": "Add Product",
                    "path": "update_product",
                    "purpose": "send",
                    "id": "54bc92036d6967233b090000"
                }
            ],
            "id": "54bc92036d6967233b0d0000"
        }
    ],
    "id": "54bc92036d6967233b0b0000"
}
```

# ConnectionRole
## Create: POST /connection_roles.json

```ruby
# /setup/connection_roles_controller.rb
def create
  @connection_role = Setup::ConnectionRole.new(permited_attributes)
  if @connection_role.save
    render json: @connection_role, status: :created, location: @connection_role
  else
    render json: @connection_role.errors, status: :unprocessable_entity
  end
end
...
def permited_attributes
  params[:connection_role].permit(:id, :name, 
    webhooks_attributes: [ :id, :name, :path, :purpose], 
    connections_attributes: [:id, :name, :url] )
end
```

```
curl --data @./connection_role.json -i -X POST -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connection_roles.json
```

```json
{
    "name": "Store II",
    "url": "http://localhost:3002",
    "key": "C776126437",
    "token": "rzxsYBch2iLPsP8tH3ka",
    "connection_roles": [
        {
            "name": "Seller",
            "webhooks": [
                {
                    "name": "Update Product",
                    "path": "update_product",
                    "purpose": "send",
                    "id": "54bc92036d6967233b080000"
                },
                {
                    "name": "Add Product",
                    "path": "update_product",
                    "purpose": "send",
                    "id": "54bc92036d6967233b090000"
                }
            ],
            "id": "54bc92036d6967233b0d0000"
        }
    ],
    "id": "54bc92036d6967233b0b0000"
}
```


## Index: GET /connection_roles

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connection_roles.json
```

```json
[
    {
        "name": "Seller",
        "webhooks": [
            {
                "name": "Update Product",
                "path": "update_product",
                "purpose": "send",
                "id": "54bc92036d6967233b080000"
            },
            {
                "name": "Add Product",
                "path": "update_product",
                "purpose": "send",
                "id": "54bc92036d6967233b090000"
            }
        ],
        "connections": [
            {
                "name": "Store I",
                "url": "http://localhost:3001",
                "id": "54bc92036d6967233b0a0000"
            },
            {
                "name": "Store II",
                "url": "http://localhost:3002",
                "id": "54bc92036d6967233b0b0000"
            }
        ],
        "id": "54bc92036d6967233b0d0000"
    }
]
```

## Show: GET /connection_roles/54bc92036d6967233b0d0000

```
# /setup/connection_roles/show.json.rabl

object @connection_role

node(:id){|e| e.id.to_s }
attributes :name

child(:webhooks, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name, :path, :purpose
end  

child(:connections, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name, :url
end  
```

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connection_roles/54bc92036d6967233b0d0000.json
```

```json
{
    "name": "Seller",
    "webhooks": [
        {
            "name": "Update Product",
            "path": "update_product",
            "purpose": "send",
            "id": "54bc92036d6967233b080000"
        },
        {
            "name": "Add Product",
            "path": "update_product",
            "purpose": "send",
            "id": "54bc92036d6967233b090000"
        }
    ],
    "connections": [
        {
            "name": "Store I",
            "url": "http://localhost:3001",
            "id": "54bc92036d6967233b0a0000"
        },
        {
            "name": "Store II",
            "url": "http://localhost:3002",
            "id": "54bc92036d6967233b0b0000"
        }
    ],
    "id": "54bc92036d6967233b0d0000"
}
```

# Flow
## Create: POST /flows.json

```ruby
# /setup/flows_controller.rb
def create
  @flow = Setup::Flow.new(permited_attributes)
  if @flow.save
    render json: @flow, status: :created, location: @flow
  else
    render json: @flow.errors, status: :unprocessable_entity
  end
end
...
def permited_attributes 
  params[:flow].permit(:id, :name, :purpose, :active, :data_type_id, :connection_role_id, :webhook_id, :event_id)
end
```

```
curl --data @./connection_role.json -i -X POST -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/flows.json
```


## Index: GET /flows

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/flows.json
```

```json
[
    {
        "name": "Add Product",
        "purpose": "send",
        "active": true,
        "data_type": {
            "name": "Product",
            "id": "54bc22d36d696740cd4c0000"
        },
        "event": {
            "name": "Product on created_at",
            "id": "54bc22d46d696740cd870000"
        },
        "id": "54bc22d46d696740cd9e0000"
    },
    {
        "name": "Update Product",
        "purpose": "send",
        "active": true,
        "data_type": {
            "name": "Product",
            "id": "54bc22d36d696740cd4c0000"
        },
        "event": {
            "name": "Product on updated_at",
            "id": "54bc22d46d696740cd8a0000"
        },
        "id": "54bc22d46d696740cda00000"
    }
]
```

## Show: GET /flows/54bc92036d6967233b0d0000

```
# /setup/flows/show.json.rabl

object @flow

node(:id){|e| e.id.to_s }
attributes :name, :purpose, :active

child(:connection_role, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name
  
  child(:connections, object_root: false) do  
    node(:id){|e| e.id.to_s }
    attributes :name, :url
  end   
end

child(:data_type, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name
end  

child(:webhook, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name, :path, :purpose
end  

child(:event, object_root: false) do
  node(:id){|e| e.id.to_s }
  attributes :name
end  

child(:schedule, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :name, :period, :active
end   

child(:batch, object_root: false) do 
  node(:id){|e| e.id.to_s }
  attributes :size
end 
```

```
curl -i -X GET -H 'X-User-Key: N074165467' -H 'X-User-Access-Token: GL3Vv62WX5kqDbhw12cL' -H 'Content-type:application/json' http://localhost:3000/hub/setup/connection_roles/54bc22d46d696740cda00000.json
```

```json
{
    "name": "Update Product",
    "purpose": "send",
    "active": true,
    "data_type": {
        "name": "Product",
        "id": "54bc22d36d696740cd4c0000"
    },
    "event": {
        "name": "Product on updated_at",
        "id": "54bc22d46d696740cd8a0000"
    },
    "id": "54bc22d46d696740cda00000"
}
```