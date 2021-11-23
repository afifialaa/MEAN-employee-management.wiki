# Account Routes
| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /account/signup  |creates a new user  |
| POST           | /account/login  |authenticates  a user|
| POST           | /account/forgot  |create new password|


## **/account/signup**

* **URL**

    /account/signup

* **Description**

    Creates a new user

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. email: string
    2. password: string
    3. role: number


    `{'email':'email@email.com', 'password':'password123', 'role': 1}`

*  **cURL command**

*  **Success Response**
    * code 201
    ```json
    {
        msg: 'user was created successfully'
    }
    ```

*  **Error Response**
    ```json
    {
        msg: 'failed to create user'
    }
    ```






## **/account/login**

* **URL**

    /account/login

* **Description**

    Logs user in

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. email: string
    2. password: string

    `{'email':'email@email.com', 'password':'password123'}`

*  **cURL command**

*  **Success Response**
    ```json
    {
        token: <JSON Web Token>,
        email: email@email.com,
        role: 1
    }
    ```

*  **Error Response**
    ```json
    {
        msg: 'Wrong password or email'
    }
    ```






## **/account/forgot**

* **URL**

    /account/forgot

* **Description**

    Resets password for a user

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**


*  **cURL command**

*  **Success Response**
  

*  **Error Response**
   