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



# Cart

#### Dynamo Database Schema
Tablename : cart-table
<code>Key : user_id</code>

<details>
<summary><code>GET</code> <code><b>/cart/{user_id}</b></code> <code>Get the cart of a specific user</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id   |  required | string   | The ID of the user for which to get the cart |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `{"user_id": str, "products": [{"product_id":str, "quantity":int, ...}, ...]}` | Success
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The table is not found
> | `400`         | `application/json`                | `{"code":"400","message":"Invalid user_id parameter"}` | The parameter user_id is invalid
> | `404`         | `application/json`                | `{"code":"404","message":"No cart for user_id"}` | The user_id does not have a cart entry in the table
> | `500`         | `application/json`                | `{"code":"500","message":"Duplicates the products of a cart found"}` | If a cart contains duplicates products entries, abort
> | `500`         | `application/json`                | `{"code":"500","message":"Negative quantity found"}` | If a product in a cart contains a negative quantity, abort

##### Schema cart
The items of the cart follow this schema. Each object in the `products` array can contain any other fields.
```json
{
    "user_id": {
        "type": "string"
    },
    "products": {
        "type": "array",
        "minItems": 0,
        "items": {
            "type": "object",
            "required": [
                "product_id",
                "quantity"
            ],
            "properties": {
                "product_id": {
                    "type": "string"
                },
                "quantity": {
                    "type": "number"
                }
            }
        }
    }
}
```
</details>

<details>
<summary><code>POST</code> <code><b>/cart/{user_id}</b></code> <code>Create an empty cart for a specific user</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id   |  required | string   | The ID of the user for which to create the cart |

##### Request Body
empty

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `{"user_id":user_id, "products":[]}` | Success, cart for user_id created
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found or pathParameter not found or invalid or the put operation failed"}` | The DynamoDB table for the cart is not found, or the pathParameter is not found or invalid, or the put operation failed
> | `409`         | `application/json`                | `{"code":"409","message":"There is already a cart with this user_id"}` | There is already a cart with this user_id in the table

##### Schema cart item
The items in the request body contain at least those fields
```json
{
    "user_id": {
        "type": "string"
    },
    "products": {
        "type": "array"
    }
}
```
</details>

<details>
<summary><code>PUT</code> <code><b>/cart/{user_id}</b></code> <code>Increase quantity for an existing cart for a specific user for a product by one. Create a new entry in the products array if the product does not yet exist in the cart</code></summary>

##### Note
The PUT method does not create a new cart if there is no cart entry for the given user_id, but returns 404. Creation of cart items is restricted to the POST method. Also, this method (unlike the `PUT /batch/{user_id}`) does only accept one product_id to increase the quantity on.

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id   |  required | string   | The ID of the user for which to update the cart |

##### Request Body
```json
"type" : "object",
"required" : ["product_id"],
"properties" : {
    "product_id" : {
        "type": "string"
    }
}
```

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `{"user_id":user_id, "products":[]}` | Success, cart for user_id updated
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found or pathParameter not found or invalid or the put operation failed"}` | The DynamoDB table for the cart is not found, or the pathParameter is not found or invalid, or the put operation failed
> | `404`         | `application/json`                | `{"code":"404","message":"There is no cart with user_id"}` | There is no cart for user_id
> | `500`         | `application/json`                | `{"code":"500","message":"There are duplicates in the carts product array or negative quantities in the products array"}` | If a cart contains duplicated product_id or a negative quantity abort

##### Schema cart item
The items in the request body contain at least those fields
```json
{
    "user_id": {
        "type": "string"
    },
    "products": {
        "type": "array",
        "items": {
            "type": "object",
            "required": [
                "product_id",
                "quantity"
            ],
            "properties": {
                "product_id": {
                    "type": "string"
                },
                "quantity": {
                    "type": "number"
                }
            }
        }
    }
}
```
</details>

<details>
<summary><code>PUT</code> <code><b>/cart/batch/{user_id}</b></code> <code>Replace an existing products array for a user_id with the new products array from the body. It will always overwrite the table entry for user_id, if found.</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id   |  required | string   | The ID of the user for which to update the whole cart |

##### Request Body
```json
"type": "object",
"required": [
    "products"
],
"properties": {
    "products": {
    "type": "array",
    "minItems": 0,
    "items": {
        "type": "object",
        "required": [
            "product_id",
            "quantity"
        ],
        "properties": {
            "product_id": {
                "type": "string"
            },
            "quantity": {
                "type": "number"
            }
        }
    }   
}
```

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `{"user_id":user_id, "products":[]}` | Success, cart for user_id updated
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found or pathParameter not found or invalid or the put operation failed"}` | The DynamoDB table for the cart is not found, or the pathParameter is not found or invalid, or the put operation failed
> | `404`         | `application/json`                | `{"code":"404","message":"There is no cart with user_id"}` | There is no cart for user_id

##### Schema cart item
The items in the request body contain at least those fields
```json
{
    "user_id": {
        "type": "string"
    },
    "products": {
        "type": "array",
        "minItems": 0,
        "items": {
            "type": "object",
            "required": [
                "product_id",
                "quantity"
            ],
            "properties": {
                "product_id": {
                    "type": "string"
                },
                "quantity": {
                    "type": "number"
                }
            }
        }
    }
}
```
</details>

<details>
<summary><code>DELETE</code> <code><b>/cart/{user_id}</b></code> <code>Decrease or delete a product in an existing cart for a specific user. If the quantity before the execution is 1, remove the product from the products array. Do nothing if the product specified in the body is not present in the cart.</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id   |  required | string   | The ID of the user for which to decrease a product by one in the cart |

##### Request Body
```json
"type" : "object",
"required" : ["product_id"],
"properties" : {
    "product_id" : {
        "type": "string"
    }
}
```

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `Updated cart` | Success, cart for user_id updated
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found or pathParameter not found or invalid or the put operation failed"}` | The DynamoDB table for the cart is not found, or the pathParameter is not found or invalid, or the put operation failed
> | `404`         | `application/json`                | `{"code":"404","message":"There is no cart with user_id"}` | There is no cart for user_id
> | `500`         | `application/json`                | `{"code":"500","message":"There are duplicates in the carts product array or negative quantities in the products array"}` | If a cart contains duplicated product_id or a negative quantity abort

##### Schema cart item
The items in the request body contain at least those fields
```json
{
    "user_id": {
        "type": "string"
    },
    "products": {
        "type": "array",
        "minItems": 0,
        "items": {
            "type": "object",
            "required": [
                "product_id",
                "quantity"
            ],
            "properties": {
                "product_id": {
                    "type": "string"
                },
                "quantity": {
                    "type": "number"
                }
            }
        }
    }
}
```
</details>




# Category

#### Dynamo Database Schema
Tablename : category-table
<code>Key : category_id</code>


<details>
<summary><code>GET</code> <code><b>/category/{category_id}</b></code> <code>Get all categories or a specific category</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | category_id      |  optional | string   | If specified, the category for which the database entry should be fetched  |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `Iterable containing categories`                          | Success. Iterable can be empty.
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found

##### Schema product
The items in the response contain objects with this schema
```json
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "type": "object",
    "properties": {
        "category_id": {
            "type": "string"
        },
        "name": {
            "type": "string"
        },
        "options": {
            "type": "array",
            "items": {
                "type": "string"
            }
        }
    },
    "required": ["category_id", "name", "options"]
}
```
</details>





# Distributor

#### Dynamo Database Schema
Tablename : distributor-table
<code>Key : distributor_id</code>

<details>
<summary><code>GET</code> <code><b>/distributor/{distributor_id}</b></code> <code>Get all distributors or a specific distributor</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | distributor_id      |  optional | string   | If specified, the distributor for which the database entry should be fetched  |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `Iterable containing distributors`                          | Success. Iterable can be empty.
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found

##### Schema product
The items in the response contain objects with this schema
```json
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "type": "object",
    "properties": {
        "distributor_id": {
            "type": "string"
        },
        "name": {
            "type": "string"
        },
        "industry": {
            "type": "string"
        },
        "headquarters": {
            "type": "string"
        },
        "numberOfEmployees": {
            "type": "number"
        },
        "foundationYear": {
            "type": "number"
        }
    },
    "required": ["distributor_id", "name", "industry", "headquarters", "numberOfEmployees", "foundationYear"]
}
```
</details>



# MyShop

#### Dynamo Database Schema
Tablename : product-table
<code>Key : product_id</code>


<details>
<summary><code>GET</code> <code><b>/my-shop/{seller_id}</b></code> <code>Get all products listed under a specific seller</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | seller_id      |  required | string   | The seller for which all the products should be fetched  |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `Iterable containing products`                          | Success. Iterable can be empty.
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found

##### Schema product
The items in the response contain objects with this schema
```json
{
    "type": "object",
    "properties": {
        "product_id": {
            "type": "string"
        },
        "product": {
            "type": "string"
        },
        "highlighted": {
            "type": "boolean"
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
        "formatted_text": {
            "type": "string"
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
    },
    "required": ["product_id", "product", "price", "seller_id"]
}
```
</details>






# Order

#### Dynamo Database Schema
Tablename : order-table
<code>Key : user_id</code>

<details>
<summary><code>GET</code> <code><b>/order/{user_id}</b></code> <code>Get all orders or orders for a specific user</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id      |  optional | string   | If specified, the user for which the database entry with the orders should be fetched  |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `Iterable containing orders`                          | Success. Iterable can be empty.
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found

##### Schema order item
The items in the response contain objects with this schema
```json
{
    "type": "object",
    "properties": {
        "user_id": {
            "type": "string"
        },
        "orders": {
            "type": "array",
            "minItems": 0,
            "items": {
                "type": "object",
                "properties": {
                    "order_id": {
                        "type": "string"
                    },
                    "status": {
                        "type": "string"
                    },
                    "products": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    }
                },
                "required": ["order_id", "status", "products"]
            }
        }
    },
    "required": ["user_id", "orders"]
}
```
</details>

<details>
<summary><code>POST</code> <code><b>/order/{user_id}</b></code> <code>Create a new order for a specific user and delete all corresponding cart entries in the cart table</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id      |  required | string   | The user for which to add an order and delete the cart  |

##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `The new order we created`                          | Success. Iterable can be empty.
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found
> | `400`         | `application/json`                | `{"code":"400","message":"Parameter not found or invalid"}` | The parameter is invalid
> | `404`         | `application/json`                | `{"code":"404","message":"No cart found for this user"}` | The supplied user does not have a cart in the cart table

##### Schema order
```json
{
    "type": "object",
    "properties": {
        "order_id": {
            "type": "string"
        },
        "status": {
            "type": "string"
        },
        "products": {
            "type": "array",
            "minItems": 0,
            "items": {
                "type": "object",
                "required": [
                    "product_id",
                    "quantity"
                ],
                "properties": {
                    "product_id": {
                        "type": "string"
                    },
                    "quantity": {
                        "type": "number"
                    }
                }
            }
        }
    },
    "required": ["user_id", "orders"]
}
```
</details>

<details>
<summary><code>PUT</code> <code><b>/order/{user_id}</b></code> <code>Update a specific order for a specific user to a new status</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | user_id      |  required | string   | The user for which to update the order status  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | order_id |  required | string   | The ID of the order for which we update the status |
> | status |  required | string   | The new status |


##### Responses

> | http code     | content-type                      | response                                     | description |
> |---------------|-----------------------------------|----------------------------------------------|----------------|
> | `200`         | `application/json`        | `The new order item`                          | Success. Iterable can be empty.
> | `400`         | `application/json`                | `{"code":"400","message":"Table not found"}` | The Dynamo table is not found
> | `400`         | `application/json`                | `{"code":"400","message":"Parameter not found or invalid"}` | The parameter is invalid
> | `400`         | `application/json`                | `{"code":"400","message":"Body invalid"}` | The body is invalid and cannot be parsed
> | `404`         | `application/json`                | `{"code":"404","message":"No order item found for this user"}` | The supplied user does not have an order item on which we can update the status

##### Schema order
```json
{
    "type": "object",
    "properties": {
        "user_id": {
            "type": "string"
        },
        "orders": {
            "type": "array",
            "minItems": 0,
            "items": {
                "type": "object",
                "properties": {
                    "order_id": {
                        "type": "string"
                    },
                    "status": {
                        "type": "string"
                    },
                    "products": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    }
                },
                "required": ["order_id", "status", "products"]
            }
        }
    },
    "required": ["user_id", "orders"]
}
```
</details>

