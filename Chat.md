# Chat

## Get (one)
```javascript
path = /locations/:locationId/chats/:chatId

input = {}

output = {
  id:{integer},
  idLocations:{integer},
  userDestId:{integer},
  userOriId:{integer}
}
```

## Get (all)
```javascript
path = /locations/:locationId/chats

input = {}

output = [{
  id:{integer},
  idLocations:{integer},
  userDestId:{integer},
  userOriId:{integer}
}]
```

## Post
```javascript
path = /locations/:locationId/chats

input = {
  id:{integer},
  idLocations:{integer},
  userDestId:{integer},
  userOriId:{integer}
}

output = {}
```

## Delete
```javascript
path = /locations/:locationId/chats/:chatId

input = {
  id:{integer}
}

output = {}
```

## Patch
```javascript
path = /locations/:locationId/chats

input = {
  idLocations:{integer},
  userDestId:{integer},
  userOriId:{integer}
}

output = {}
```
