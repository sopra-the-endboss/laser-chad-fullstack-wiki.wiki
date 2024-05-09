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
Tablename : product-table
<code>Key : product_id</code>

#### API methods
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



<details>
<summary><code>DELETE</code> <code><b>/product/{product_id}</b></code> <code>Delete a specific product from the database</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | product_id|  required | string   | The ID of the product to be deleted |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `{"product_id": product_id of the to delete product}` | Success
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The product with the given ID is not found in the Dynamo table
> | `400`         | `application/json`                | `{"code":"400","message":"Missing parameter product_id in request"}` | The parameter product_id is not supplied

##### Notes
If the product_id is not found in the database, 200 is returned together with the product_id. Nothing is deleted.  
The table `product-comment-table` is also checked an all comments with the product_id are deleted.

</details>





# Product Comment

#### Dynamo Database Schema
Tablename : product-comment-table
<code>Key : product_id</code>

#### API methods

<details>
<summary><code>GET</code> <code><b>/product-comment/{product_id}</b></code> <code>Get all comments for all or a specific product</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | product_id|  optional | string   | The ID of the product for which to get comments. If omitted, get all comments |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `[Iterable of product with reviews, see below]` | Success. Iterable can be empty
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The table does not exist

##### Schema product with reviews
The items in the response contain at least those fields
```json
{
"product_id": {
        "type": "string"
    },
    "reviews": {
        "type": "array",
        "items": {
            "type": "object",
            "properties": {
                "user": {
                    "type": "string"
                },
                "user_id": {
                    "type": "string"
                },
                "rating": {
                    "type": "integer"
                },
                "title": {
                    "type": "string"
                },
                "review": {
                    "type": "string"
                },
                "date": {
                    "type": "string"
                },
                "review_id": {
                    "type": "string"
                }
            },
            "required": ["user", "user_id", "rating", "title", "review", "date", "review_id"]
        }
    }
}
```
</details>

<details>
<summary><code>POST</code> <code><b>/product-comment/{product_id}</b></code> <code>Post a comment for a specific product</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | product_id|  required | string   | The ID of the product for which to post a comment |

##### Request Body
> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user      |  required | string   | The username of the user posting the comment |
> | user_id   |  required | string   | The ID of the user posting the comment |
> | rating    |  required | number   | The rating of the comment |
> | review    |  required | string   | The review text |
> | title     |  required | string   | The title of the comment |
> | date      |  required | string   | The date of the comment |
> | review_id |  required | string   | The ID of the comment |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | product_id and reviews with the added review. See below | Success
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The table does not exist
> | `400`         | `application/json`                | `{"code":"400","message":"Invalid body"}` | The body is invalid
> | `400`         | `application/json`                | `{"code":"400","message":"Parameter product_id not found"}` | The paramter product_id is not found or invalid

##### Schema comment
The item that is retunred contains the following fields
```json
{
    "product_id": {
        "type": "string"
    },
    "reviews": {
        "type": "array",
        "items": {
            "type": "object",
            "properties": {
                "user": {
                    "type": "string"
                },
                "user_id": {
                    "type": "string"
                },
                "rating": {
                    "type": "integer"
                },
                "title": {
                    "type": "string"
                },
                "review": {
                    "type": "string"
                },
                "date": {
                    "type": "string"
                },
                "review_id": {
                    "type": "string"
                }
            },
            "required": ["user", "user_id", "rating", "title", "review", "date", "review_id"]
        }
    }
}
```
</details>

<details>
<summary><code>DELETE</code> <code><b>/product-comment/{product_id}</b></code> <code>Delete a comment for a specific product</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | product_id|  required | string   | The ID of the product for which to post a comment |

##### Request Body
> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id   |  required | string   | The ID of the user deleting the comment |
> | review_id |  required | string   | The ID of the comment to be deleted |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | product_id and reviews with the deleted review. See below | Success
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The table does not exist
> | `400`         | `application/json`                | `{"code":"400","message":"Invalid body"}` | The body is invalid
> | `400`         | `application/json`                | `{"code":"400","message":"Parameter product_id not found"}` | The paramter product_id is not found or invalid
> | `401`         | `application/json`                | `{"code":"400","message":"user_id not allowed to delete review_id"}` | The user with user_id is not authorized to delete the comment with review_id. This happens if the user_id is not the one which created the review
> | `404`         | `application/json`                | `{"code":"400","message":"Product not found"}` | There is no entry for product_id
> | `404`         | `application/json`                | `{"code":"400","message":"Review not found"}` | There is no entry for review_id for the given product_id

##### Schema comment
The item that is retunred contains the following fields
```json
{
    "product_id": {
        "type": "string"
    },
    "reviews": {
        "type": "array",
        "items": {
            "type": "object",
            "properties": {
                "user": {
                    "type": "string"
                },
                "user_id": {
                    "type": "string"
                },
                "rating": {
                    "type": "integer"
                },
                "title": {
                    "type": "string"
                },
                "review": {
                    "type": "string"
                },
                "date": {
                    "type": "string"
                },
                "review_id": {
                    "type": "string"
                }
            },
            "required": ["user", "user_id", "rating", "title", "review", "date", "review_id"]
        }
    }
}
```
</details>