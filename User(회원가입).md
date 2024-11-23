## RequestMapping
**Post**
`/api/user/new`


## Request Body
```
{
  "id" : "2yepppi",
  "name" : "이예빈"
}
```


## Response

> Created 201
```
{
  "code" : 201,
  "status" : "CREATED",
  "message" : "CREATED",
  "data" : {
    "id" : "2yepppi",
    "name" : "이예빈"
  }
}
```

<br>

> BAD REQUEST 400
```
{
  "code" : 400,
  "status" : "BAD_REQUEST",
  "message" : "DUPLICATED_ID",
  "data" : null
}
```
