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
  - ![SignUp drawio](https://github.com/khoaquocngo/ecommerce/assets/56310352/9721c7fb-0142-4d16-be04-ce03a235579f)

