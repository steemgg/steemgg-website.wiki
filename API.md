## Upload File API
### POST /upload

```
Cookie: at=apple
Content-Type: image/jpeg
Content-Disposition: form-data; name="file"; filename="001.jpg"
```
Response:
```json
{
    "resCode": 0,
    "resData": [
        {
            "path": "1513060596726..jpg",
            "hash": "QmRCgYKZ8vyHu7E2KhLMhYkkgjTvizizRGQ3LmZrPCnpF1",
            "size": 202091
        }
    ]
}
```

## User Info (Steemit Callback)
### GET /me

```
Cookie: at=orange
```
Response:
```json
{
    "resCode": 0,
    "resData": {
        "id": 9,
        "username": "orange",
        "userid": 8888,
        "role": 0,                
        "status": 1,
        "createtime": 1512979468
    }
}
```

## Greate Game
### POST /add

```
Cookie: at=apple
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
    "resCode": 0,
    "resData": {
        "title": "steemitgame",
        "coverImg": "xxx",
        "desc": "steemit desc",
        "category": "cate1",
        "gameIndex": "xxxx",
        "activity": "sdfsd",
        "comment": "xxxx",
        "userid": 88,
        "account": "apple",
        "status": 1,
        "createtime": 1513060689,
        "updatetime": 1513060689,
        "id": 21
    }
}
```

## List Game
### POST /list

```
Cookie: at=apple
Content-Type: application/json
```
Request:
```
{
    "page": 1,          /*Optional*/
    "pagesize": "20",   /*Optional*/
    "type": "verify"    /*index, me ,verify*/
}
```

Response:
```json
{
    "resultCode": 0,
    "resultData": [
        {
            "id": 21,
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
            "createtime": 1513060689,
            "updatetime": 1513060689,
            "status": 0
        },
        {
            "id": 14,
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
            "createtime": 1513042517,
            "updatetime": 1513042517,
            "status": 0
        }
    ]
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
