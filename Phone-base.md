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

