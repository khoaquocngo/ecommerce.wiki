# Sign Up

- URL

  ```
  /v1/api/shop/signUp
  ```

- Method: `POST`

- Headers

  ```js
  {
      "x-api-key": String
  }
  ```

- Body

  ```js
  {
    "email": String,
    "password": String
  }
  ```

- Response

  ```js
  {
    "message": String,
    "status": Number,
    "metadata": {
      "shop": {
        "_id": String,
        "email": String
      }
    },
    "tokens": {
        "accessToken": String,
        "refreshToken": String
    }
  }
  ```

- Workflow