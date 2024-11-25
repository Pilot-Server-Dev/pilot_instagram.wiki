## RequestMapping
**GET**
`/api/post/{postId}`


## Response

> OK 200
```
{
    "code": 200,
    "status": "OK",
    "message": "OK",
    "data": {
        "id": 1,
        "content": "인스타그램 content",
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
    "message": "게시글을 찾을 수 없습니다.",
    "data": null
}
```
