## Upload File API
### POST /upload

```
Cookie: at=xxx
Content-Type: image/jpeg
Content-Disposition: form-data; name="file"; filename="001.jpg"
```
Response:
```json
[
    {
        "path": "1513151572814..jpg",
        "hash": "QmRCgYKZ8vyHu7E2KhLMhYkkgjTvizizRGQ3LmZrPCnpF1",
        "size": 202091
    }
]
```

## User Info (Steemit Callback)
### GET /me

```
Cookie: at=xxx
```
Response:
```json
{
    "id": 9,
    "username": "orange",
    "userid": 8888,
    "role": 0,
    "status": 1,
    "createtime": 1512979468
}
```

## Greate Game
### POST /game

```
Cookie: at=xx
Content-Type: application/json
```
Request:
```json
{
    "title": "steemitgame",
    "coverImg": "xxx",
    "desc": "steemit desc",
    "category": "cate1",
    "gameIndex": "xxxx",
    "activity": "sdfsd",
    "comment": "xxxx"
}
```

Response:
```json
{
    "title": "steemitgame",
    "coverImg": "xxx",
    "desc": "steemit desc",
    "category": "cate1",
    "gameIndex": "xxxx",
    "activity": "sdfsd",
    "comment": "xxxx",
    "userid": 88,
    "account": "apple",
    "status": 0,
    "createtime": 1513151706,
    "updatetime": 1513151706,
    "id": 25
}
```

## Update Game
### PATCH /game/{gameId}

```
Cookie: at=xx
Content-Type: application/json
```

Request:
```json
    {
        "title": "1s111",
        "coverImg": "xxx",
        "desc": "steemit desc",
        "category": "cate1",
        "activity": "sdfsd",
        "comment": "xxxx",
        "gameIndex": "xxxx"
    }
```

Response:
HTTPCODE 200 OK 

## Delete Game
### Delete /game/{gameId}

```
Cookie: at=xx
Content-Type: application/json
```

Response:
HTTPCODE 200 OK 


## Game Detail
### Get /game/{gameId}

```
Cookie: at=xx
Content-Type: application/json
```

Response:
```json
[
    {
        "id": 14,
        "account": "apple",
        "userid": 88,
        "title": "1s111",
        "coverImg": "xxx",
        "desc": "steemit desc",
        "category": "cate1",
        "activity": "sdfsd",
        "comment": "xxxx",
        "gameIndex": "xxxx",
        "vote": 0,
        "payout": 0,
        "createtime": 1513042517,
        "updatetime": 1513562757,
        "status": 3
    }
]
```

## List Game
### GET /games

```
Cookie: at=xxx
```
Request:
```
offset=0&limit=2&type=index,me,audit
```

Response:
```json
{
    "offset": 0,
    "limit": 2,
    "next": "games?offset=2&limit=2&type=index",
    "href": "games?offset=0&limit=2&type=index",
    "items": [
        {
            "id": 25,
            "account": "apple",
            "userid": 88,
            "title": "steemitgame",
            "coverImg": "xxx",
            "desc": "steemit desc",
            "category": "cate1",
            "activity": "sdfsd",
            "comment": "xxxx",
            "gameIndex": "xxxx",
            "vote": 0,
            "payout": 0,
            "createtime": 1513151706,
            "updatetime": 1513151706,
            "status": 0
        },
        {
            "id": 24,
            "account": "apple",
            "userid": 88,
            "title": "steemitgame",
            "coverImg": "xxx",
            "desc": "steemit desc",
            "category": "cate1",
            "activity": "sdfsd",
            "comment": "xxxx",
            "gameIndex": "xxxx",
            "vote": 0,
            "payout": 0,
            "createtime": 1513147809,
            "updatetime": 1513147809,
            "status": 0
        }
    ],
    "totalCount": 12
}
```
## Logout
GET /logout 
Response:
```json
{
    "resCode": 0
}
```

## Login Auth (ConnectSteemit v2)

https://v2.steemconnect.com/oauth2/authorize?client_id=steemitgame.app&redirect_uri=http%3A%2F%2Fdev.steemitgame.com%2Fcallback&scope=login,offline,vote,comment,comment_delete,comment_options,custom_json,claim_reward_balance
