The following subpages document our different microservice API endpoints.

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
> | `200`         | `application/json`        | `{"product_id":product_id}`                          | Success
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found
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

