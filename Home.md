Welcome to the bonobo-calling-express wiki!

###  **API Documentation**
`https://bonobo-server.herokuapp.com` or `localhost:8001` if you running localy

**Create an admin user**

 **POST** `/api/signup` form-data

 username: foo

 organization: bar

**Responce:**

`{
    "success": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoidGVzdGFkbWluMiIsInBhc3N3b3JkIjoicEV5dFBKRGZna0YxNjRJIiwicm9sZSI6ImFkbWluIiwiaWF0IjoxNTI3MzAwMjM5fQ.pnypH09DzUZ_S4AzMqiPK1HtfuSQI-YAdfvoeT8kEXE",
    "password": "pEytPJDfgkF164I"
}`

**POST** `/api/signup/user` form-data

This endpoint needs Bearer token in headers from `/api/signup`

 username: foo

 organization: bar

 password: foobarpassword

**Responce:**

`{
    "success": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoidGVzdCIsInBhc3N3b3JkIjoiMTIzNDUiLCJyb2xlIjoidXNlciIsImlhdCI6MTUyNzMwMTcyOH0.vO7Z9SxnFhzAV1_v2ue7YISQqh6toOAOPPd3UPk6HAI"
}`


**POST** `/api/upload` form-data

This endpoint needs Bearer token in headers from `/api/signup`

 xlsx: uploadfile.xlsx

 name: fooname

 type: active/sleep

 comment: Lorem Ipsum

**Responce:**

`{
    "status": "OK",
    "match": {
        "_id": "5af146dc35f76e741969d3ba",
        "name": "Залупа Ивановна 3",
        "type": "active",
        "comment": "Звонить обязательно",
        "__v": 0
    }
}`