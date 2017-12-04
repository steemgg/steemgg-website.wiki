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