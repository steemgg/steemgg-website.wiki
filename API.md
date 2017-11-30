## Upload File API：http://yoursite/upload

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