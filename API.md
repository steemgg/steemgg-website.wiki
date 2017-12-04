## Upload File API
http://yoursite/upload

```
curl --request POST \
  --url http://yoursite/upload \
  --header 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  --form file=undefined
```
Response:
```json
{
    "uploaded": true,
    "path": {
        "size": 202077,
        "path": "/src/app/upload/image/1512011420505.jpg",
        "name": "001.jpg",
        "type": "image/jpeg",
        "mtime": "2017-11-30T03:10:20.511Z"
    },
    "ipfsHash": "QmUNLLsPACCz1vLxQVkXqqLX5R1X345qqfHbsf67hvA3Nn"
}
```

## User Info (Steemit Callback)

http://yousite/me?token=xxxx

```
curl --request GET \
  --url 'http://yoursite/me?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoiYXBwIiwicHJveHkiOiJzdGVlbWl0Z2FtZS5hcHAiLCJ1c2VyIjoiYm9uam92aXMiLCJzY29wZSI6WyJsb2dpbiIsIfZGVsZXRlIiwiY29tbWVudF9vcHRpb25zIiwiY3VzdG9tX2pzb24iLCJjbGFpbV9yZXdhcmRfYmFsYW5jZSJdLCJpYXQiOjE1MTE4NTI5OUV-2KvvgKDqrNHapvBvmir1Mfe4'
```

## Login Auth (ConnectSteemit v2)

https://v2.steemconnect.com/oauth2/authorize?client_id=steemitgame.app&redirect_uri=http%3A%2F%2Fdev.steemitgame.com%2Fcallback&scope=login,offline,vote,comment,comment_delete,comment_options,custom_json,claim_reward_balance

## Greate Game
```
curl --request POST \
  --url http://dev.steemitgame.com/add \
  --header 'content-type: application/json' \
  --cookie at=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoiYXBwIiwicHJveHkiOiJzdGVlbWl0Z2FtZS5hcHAiLCJ1c2VyIjoiYm9uam92aXMiLCJzY29wZSI6WyJsb2dpbiIsIm9mZmxpbmUiLCJ2b3RlIiwiY29tbWVudCIsImNvbW1lbnRfZGVsZXRlIiwiY29tbWVudF9vcHRpb25zIiwiY3VzdG9tX2pzb24ipbV9yZXdhcmRfYmFsYW5jZSJdLCJpYXQiOjE1MTIzMDEwNDUsImV4cCI6MTUxMjkwNTg0NX0.dlBnFTQHHWEvX3Tk4RnW_UxMWfxgHT2KL9cNAUA_Ymo \
  --data '{"title":"steemitgame","coverImg":"xxx","desc":"steemit desc","category":"cate1","gameIndex":"xxxx"}'
```

```json
response:
{
    "title": "steemitgame",
    "coverImg": "xxx",
    "desc": "steemit desc",
    "category": "cate1",
    "gameIndex": "xxxx",
    "userid": 452006,
    "status": 1,
    "createtime": 1512376161,
    "updatetime": 1512376161,
    "id": 8
}
```

