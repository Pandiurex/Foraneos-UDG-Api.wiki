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
    "time": date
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
  "locationId": string,
  "viewed": bool,
  "message": string,
  "time": date
}
```

## Post
```javascript
path = /locations/:locationId/messages

input = {
  "senderUserId": number,
  "locationId": string,
  "message": string,
  "time": date
}

output = {
  "id": number,
  "senderUserId": number,
  "locationId": string,
  "viewed": bool,
  "message": string,
  "time": date
}
```