## Get (one)
```javascript
path = /locations/:locationId/chats/:chatId/messages/:mesaggeId

input = {}

output = {
  "id": integer,
  "userOriId": integer,
  "message": string,
  "date": date
}
```

## Get (all)
```javascript
path = /locations/:locationId/chats/:chatId/messages

input = {}

output = 
[
 {
   "id": integer,
  "userOriId": integer,
  "message": string,
  "date": date
 }
]
```

## Post
```javascript
path = /locations/:locationId/chats/:chatId/messages

input = {
  "userOriId": integer,
  "message": string,
  "date": date
}

output = {}
```

## Delete
```javascript
path = /locations/:locationId/chats/:chatId/messages/:mesaggeId

input = {
  "id": integer
}

output = {}
```

## Patch
```javascript
path = /locations/:locationId/chats/:chatId/messages

input = {
  "userOriId": integer
  "message": string
  "date": date
}

output = {}
```