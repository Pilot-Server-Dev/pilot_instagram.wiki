## RequestMapping
**Post**
`/api/post/new`


## Request Body
```
{
  "content" : "게시글 내용"
}
```


## Response

> Created 201
```
{
    "code": 201,
    "status": "CREATED",
    "message": "CREATED",
    "data": {
        "id": 2,
        "content": "게시글 내용",
        "userId": "7l.tae",
        "comments": [],
        "likes": [],
        "medias": [],
        "postTags": []
    }
}
```

<br>

> BAD REQUEST 400
```
{
    "code": 400,
    "status": "BAD_REQUEST",
    "message": "게시글 내용은 필수로 입력해야 합니다.",
    "data": null
}
```
