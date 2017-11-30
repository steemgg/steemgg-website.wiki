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

## Login Auth (ConnectSteemit v2)

https://v2.steemconnect.com/oauth2/authorize?client_id=steemitgame.app&redirect_uri=http%3A%2F%2Fdev.steemitgame.com%2Fcallback&scope=login,offline,vote,comment,comment_delete,comment_options,custom_json,claim_reward_balance

