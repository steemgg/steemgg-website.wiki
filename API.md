
# Front-End API:

### Get the steemit account from the iframe URL

The steeemit account will be passed into the iframe as the parameter `account`, a typical game URL is something like  
https://ipfs.io/ipfs/hashOfIndexHTLMFromYourGame?account=bizheng
  
# Back-end API: 

## Upload File API
### POST /api/v1/upload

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
### GET /api/v1/me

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
    "created": "2018-02-02T14:50:56Z",
    "gamePostingInterval": "10"
}
```

## Greate Game
### POST /api/v1/game

```
Cookie: at=xx
Content-Type: application/json
```
Request:
```json
{
  "title":"steemitgame",
  "coverImage":"{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
  "description":"steemit desc",
  "category":"cate1",
  "gameUrl":"{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
  "version":"1.0.0",
  "width":1000,
  "height":800
}

```


Response:
```json
{
    "title": "steemitgame",
    "coverImage": "{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
    "description": "steemit desc",
    "category": "cate1",
    "gameUrl": "{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
    "version": "1.0.0",
    "userid": 88,
    "account": "apple",
    "status": 0,
    "vote": 0,
    "payout": 0,
    "activities": 1,
    "width":1000,
    "height":800,
    "created": "2018-02-02T14:50:56Z",
    "lastModified": "2018-02-02T14:50:56Z",
    "id": 14
}
```

## Post Game To Steemit
### POST /api/v1/post

```
Cookie: at=xx
Content-Type: application/json
```
Request:
```json
{
    "gameid":17,
    "activityTitle": "steemitgame",
    "activityDescription": "steemit desc",
    "tags": ["steemitgame","test","haha"],
    "reward": 100，
　　 "post":true
}
```
reward：100为100%steemsp ,50为50% SBD 50% steemsp_

Response:
```json
{
    "userid": 88,
    "account": "apple",
    "status": 0,
    "gameid": "4",
    "lastModified": "2018-02-02T14:50:56Z",
    "vote": 0,
    "payout": 0,
    "permlink": "6jqzyf-steemitgame"
}
```


## Update Game
### PUT /api/v1/game/{gameId}

```
Cookie: at=xx
Content-Type: application/json
```

Request:
```json
    {

            "title": "steemitgame",
            "coverImage": "xxx",
            "description": "steemit desc",
            "category": "cate1",
            "version": "1.0.0",
            "gameUrl": "xxxxxxxx",
            "width":1000,
            "height":800,
            "recommend":1
    }
```

Response:
HTTPCODE 200 OK 

## Delete Game
### Delete /api/v1/game/{gameId}

```
Cookie: at=xx
Content-Type: application/json
```

Response:
HTTPCODE 200 OK 


## Game Detail
### Get /api/v1/game/{gameId}

```
Cookie: at=xx
Content-Type: application/json
```

Response:
```json
{
    "id": 15,
    "account": "apple",
    "userid": 88,
    "title": "steemitgame",
    "coverImage": "{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
    "description": "steemit desc",
    "category": "cate1",
    "version": "1.0.0",
    "gameUrl": "{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
    "vote": 0,
    "payout": 0,
    "created": "2018-02-02T14:50:56Z",
    "lastModified": "2018-02-02T14:50:56Z",
    "status": 0,
    "recommend": 0,
    "width":1000,
    "height":800,
    "activities": [{
            "id": 18,
            "gameid": 18,
            "account": "steemitgame.test",
            "userid": 477514,
            "permlink": "6z97ty-steemitgame",
            "vote": 0,
            "payout": 0,
            "lastModified": "2018-02-02T14:50:56Z",
            "status": 0
        }],
    "reportComments": [
        {
            "id": 8,
            "gameid": 9,
            "account": "steemitgame.test",
            "permlink": "re-steemitgametest-5mjkok-abcssss-20180312t082043516z",
            "userid": 477514,
            "comment": "report ",
            "lastModified": "2018-03-12T08:20:49Z"
        }
    ],
    "auditComments": [
        {
            "id": 8,
            "gameid": 9,
            "account": "steemitgame.test",
            "permlink": "re-steemitgametest-5mjkok-abcssss-20180312t082043516z",
            "userid": 477514,
            "comment": "report ",
            "lastModified": "2018-03-12T08:20:49Z"
        }
    ]
}
```

## List Game
### GET /api/v1/games

```
Cookie: at=xxx
```
Request:
```
offset=0&limit=2&creator=xxx&category=rpg&sort=created/vote/payout_desc/asc&column&report=1/0&status=0/1/2/3&recommend=0/1
```

Response:
```json
{
    "offset": 0,
    "limit": 2,
    "next": "",
    "href": "/v1/game?offset=0&pageSize=20&category=&sort=desc&column=created&creator=steemitgame.test&status=0&report=0",
    "items": [
 {
            "id": 15,
            "account": "apple",
            "userid": 88,
            "title": "steemitgame",
            "coverImage": "{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
            "description": "steemit desc",
            "category": "cate1",
            "version": "1.0.0",
            "gameUrl": "{\"path\":\"1516972036037.jpg\",\"hash\":\"Qmcy6aCxrauqXy6WBy9KHbdEe3PwTHiojoU7foQummTJiL\",\"size\":395545}",
            "vote": 0,
            "payout": 0,
            "activities": 1,
            "width":1000,
            "height":800,
            "created": "2018-02-02T14:50:56Z",
            "lastModified": "2018-02-02T14:50:56Z",
            "status": 0,
            "recommend": 1
        }
    ],
    "totalCount": 12
}
```
## Comment
### POST /api/v1/comment/{author}/{permlink}

```
Cookie: at=xxx
Content-Type: application/json
```
Request:
```json
{
	"content":"test content"
}
```

Response:

HttpCode :200

## Vote
### POST /api/v1/vote/{author}/{permlink}

```
Cookie: at=xxx
Content-Type: application/json
```
Request:
```json
{
	"weight": "2000"
}

```

Response:
HttpCode :200

## Audit Game
### POST /api/v1/audit/{gameid}
```
Cookie: at=xxx
Content-Type: application/json
```
Request:
```json
{
	"status":"1",
	"comment":"sssss"
}
```
status：1为审核通过 ,2为审核未通过，0为未审核

Response:
```json
{
    "comment": "report xxxx",
    "parentAuthor": "steemitgame.test",
    "parentPermlink": "5mjkok-abcssss",
    "author": "steemitgame.test",
    "permlink": "re-steemitgametest-5mjkok-abcssss-20180206t090125670z"
}
```
HttpCode :200

## Report Game
### POST /api/v1/report/{gameid}
```
Cookie: at=xxx
Content-Type: application/json
```
Request:
```json
{
	"report":"1",
	"comment":"report"
}
```
report：1为举报游戏 ,0为取消举报

Response:
```json
{
    "comment": "report xxxx",
    "parentAuthor": "steemitgame.test",
    "parentPermlink": "5mjkok-abcssss",
    "author": "steemitgame.test",
    "permlink": "re-steemitgametest-5mjkok-abcssss-20180206t090125670z"
}
```
HttpCode :200

## Auditor List
GET /api/v1/auditor

Response:
```json
{
    "auditors": [
        {
            "id": 7,
            "account": "apple",
            "userid": 88,
            "role": 1,
            "status": 1,
            "created": "2017-1211T08:04:28Z"
        },
        {
            "id": 8,
            "account": "kiwi",
            "userid": 888,
            "role": 1,
            "status": 1,
            "created": "2017-1211T08:04:28Z"
        },
        {
            "id": 16,
            "account": "stg.audit",
            "userid": 729261,
            "role": 1,
            "status": 1,
            "created": "2018-0206T10:10:24Z"
        }
    ]
}
```

## Add Auditor
PUT /api/v1/auditor/{account}

Response:
HttpCode :200

## Delete Auditor
DELETE /api/v1/auditor/{account}

Response:
HttpCode :200

## Logout
GET /api/v1/logout 
Response:
```json
{
    "resCode": 0
}
```

## Recommend Game
### PUT /api/v1/recommend/{gameId}

```
Cookie: at=xx
Content-Type: application/json
```

Request:
```json
    {
            "recommend":1
    }
```

Response:
HTTPCODE 200 OK 

## Claim Reward 
### GET api/v1/claimReward

```
Cookie: at=xxx
```
Request:
```
rewardSteem=0.000 STEEM&rewardSbd=0.000 SBD&rewardVest=0.000000 VESTS
```

Response:
```json
```

## Login Auth (ConnectSteemit v2)

https://v2.steemconnect.com/oauth2/authorize?client_id=steemitgame.app&redirect_uri=http%3A%2F%2Fdev.steemitgame.com%2Fcallback&scope=login,offline,vote,comment,comment_delete,comment_options,custom_json,claim_reward_balance
