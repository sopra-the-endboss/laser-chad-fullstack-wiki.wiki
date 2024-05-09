The following subpages document our different microservice API endpoints.  
In order to enable CORS support, each endpoint of any microservice must offer an OPTION endpoint which sends the appropriate headers for the prefetch with the server. See [here](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html) for more information

# Options
<details>
<summary><code>OPTIONS</code> <code><b>/**/*</b></code> <code>Respond with appropirate CORS headers</code></summary>

### Response Code
<code>200</code>

##### Responses Headers
> | name      |  value  |
> |-----------|-----------|
> | Access-Control-Allow-Headers | '*' |
> | Access-Control-Allow-Origin | '*' |
> | Access-Control-Allow-Methods | 'GET,POST,PUT,DELETE,OPTIONS' |
> | Content-Type | 'application/json' |
</details>




# Product

#### Dynamo Database Schema
<code>Key : product_id</code>


#### Get all products

<details>
<summary><code>GET</code> <code><b>/product</b></code> <code>Get all products from the data base</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | N/A   | N/A  |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `Iterable containing products`                          | Success
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found

##### Schema product
The items in the response contain at least those fields
```json
{
    "product_id": {
        "type": "string"
    },
    "product": {
        "type": "string"
    },
    "images": {
        "type": "array",
        "items": {
            "type": "string"
        }
    },
    "price": {
        "type": "number"
    },
    "category": {
        "type": "string"
    },
    "brand": {
        "type": "string"
    },
    "seller_id": {
        "type": "string"
    }
}
```

</details>



#### Create new product

<details>
<summary><code>POST</code> <code><b>/product</b></code> <code>Creates a new product in the database with product_id</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | N/A   | N/A  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | product_id|  required | string   | The ID of the product to create|
> | seller_id|  required | string   | The ID of the seller who offers the product to create|


##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `{"product_id":product_id}`                          | Success
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found
> | `400`         | `application/json`                | `{"code":"400","message":"Invalid body"}`    | The passed body is invalid
</details>

