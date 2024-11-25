## RequestMapping
**GET**
`/api/post/myPostList?size={}&page={}`


## Response

> OK 200
```
{
    "code": 200,
    "status": "OK",
    "message": "OK",
    "data": {
        "content": [
            {
                "id": 2,
                "content": "인스타그램 content",
                "userId": "7l.tae"
            },
            {
                "id": 1,
                "content": "인스타그램 content",
                "userId": "7l.tae"
            }
        ],
        "page": {
            "size": 2,
            "number": 1,
            "totalElements": 4,
            "totalPages": 2
        }
    }
}
```