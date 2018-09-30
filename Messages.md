## Get (one)
```javascript
path = /message/:messageId

input = {}

output = {
  "id": number,
  "senderUserId": number,
  "receiverChatLocationId": string,
  "message": string,
  "time": date
}
```

## Get (all)
```javascript
path = /message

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

## Post
```javascript
path = /message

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

## Delete
```javascript
// No permitiremos borrar mensajes
path = /message/:messageId

input = {
  "id": integer
}

output = {}
```

## Patch
```javascript
// No permitiremos modificar mensajes
path = /message/:messageId

input = {
  "userOriId": integer
  "message": string
  "date": date
}

output = {}
```