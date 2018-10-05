## Get (all)
```javascript
path = /locations/:locationId/messages

input = {}

output = [
  {
    "id": number,
    "senderUserId": number,
    "locationId": number,
    "viewed": bool,
    "message": string,
    "time": date // (YYYY-MM-DD HH:MM:SS)
   }
]
```

## Get (one)
```javascript
path = /locations/:locationId/messages/:messageId

input = {}

output = {
  "id": number,
  "senderUserId": number,
  "locationId": number,
  "viewed": bool,
  "message": string,
  "time": date // (YYYY-MM-DD HH:MM:SS)
}
```

## Post
```javascript
path = /locations/:locationId/messages

input = {
  "senderUserId": number,
  "locationId": number,
  "message": string,
  "time": date // (YYYY-MM-DD HH:MM:SS)
}

output = {
  "id": number,
  "senderUserId": number,
  "locationId": number,
  "viewed": bool,
  "message": string,
  "time": date // (YYYY-MM-DD HH:MM:SS)
}
```