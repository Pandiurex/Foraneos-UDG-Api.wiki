## Get (all)
```javascript
path = /locations/:locationId/messages

input = {
  "receiverChatLocationId": number
}

output = [
  {
    "id": number,
    "senderUserId": number,
    "receiverChatLocationId": number,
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
  "receiverChatLocationId": string,
  "message": string,
  "time": date
}
```

## Post
```javascript
path = /locations/:locationId/messages

input = {
  "senderUserId": number,
  "receiverChatLocationId": string,
  "message": string,
  "time": date
}

output = {
  "id": number,
  "senderUserId": number,
  "receiverChatLocationId": string,
  "message": string,
  "time": date
}
```

## Put
```javascript
// No permitiremos modificar mensajes.
path = /messages/:messageId

input = {
  "userOriId": integer
  "message": string
  "date": date
}

output = {}
```

## Patch
```javascript
// No permitiremos modificar mensajes.
path = /messages/:messageId

input = {
  "userOriId": integer
  "message": string
  "date": date
}

output = {}
```

## Delete
```javascript
// No permitiremos borrar mensajes.
path = /messages/:messageId

input = {
  "id": integer
}

output = {}
```
