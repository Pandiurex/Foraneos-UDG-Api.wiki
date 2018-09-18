# Users

## Get (one)
```javascript
path = /users/:userId

input = {}

output = {
  id:{integer},
  username:{string},
  firstName:{string},
  lastName:{string},
  profileImg:{img},
  email:{string},
  password:{string},
  gender:{char},
  tel:{integer}
}
```

## Get (all)
```javascript
path = /users

input = {}

output = [{
  id:{integer},
  username:{string},
  firstName:{string},
  lastName:{string},
  email:{string},
  password:{string},
  profileImg:{img},
  gender:{char},
  tel:{integer}
}]
```

## Post
```javascript
path = /location

input = {
  userId:{integer},
  coordenates:{integer},
  street:{string},
  col:{string},
  numExt:{integer},
  streetAcross1:{string},
  streetAcross2:{string},
  tel:{integer}
}

output = {}
```

## Delete
```javascript
path = /users/:userId

input = {
  id:{integer}
}

output = {}
```
## Patch
```javascript
path = /users

input = {
  username:{string},
  firstName:{string},
  lastName:{string},
  email:{string},
  password:{string},
  gender:{char},
  tel:{integer}
}

output = {}
```

# Locations

## Get (one)
```javascript
path = locations/:locationId

input = {}

output = {
  id:{integer}
  idUser:{integer},
  coordenates:{integer},
  street:{string},
  col:{string},
  numExt:{integer},
  streetAcross1:{string},
  streetAcross2:{string}
}
```

## Get (all)
```javascript
path = /locations

input = {}

output = {
  id:{integer},
  userId:{integer},
  coordenates:{integer},
  street:{string},
  col:{string},
  numExt:{integer},
  streetAcross1:{string},
  streetAcross2:{string}
}
```

## Post
```javascript
path = /locations

input = {
  userId:{integer},
  coordenates:{integer},
  street:{string},
  col:{string},
  numExt:{integer},
  streetAcross1:{string},
  streetAcross2:{string}
}

output = {}
```

## Delete
```javascript
path = /locations/:locationId

input = {
  id:{integer}
}

output = {}
```

## Patch
```javascript
path = /locations

input = {
  coordenates:{integer},
  street:{string},
  col:{string},
  numExt:{integer},
  streetAcross1:{string},
  streetAcross2:{string},
}

output = {}
```

# Rates

## Get (one)
```javascript
path = /locations/:locationId/rates/:rateId

input = {}

output = {
  id:{integer},
  commentTitle:{string},
  usefulCounter:{integer},
  locationId:{integer},
  date:{date},
  userId{integer},
  servicesRate:{integer},
  seucirtyRate:{integer},
  localizationRate:{integer},
  cost-Benefit:{integer},
  comment:{string}
}
```

## Get (all)
```javascript
path = /locations/:locationId/rates

input = {}

output = [{
  id:{integer},
  commentTitle:{string},
  usefulCounter:{integer},
  locationId:{integer},
  date:{date},
  userId{integer},
  servicesRate:{integer},
  seucirtyRate:{integer},
  localizationRate:{integer},
  cost-Benefit:{integer},
  comment:{string}
}]
```

## Delete
```javascript
path = /locations/:locationId/rates/:rateId

input = {
  id:{integer}
}

output = {}
```

## Post
```javascript
path = /locations/:locationId/rates

input = {
  id:{integer},
  commentTitle:{string},
  usefulCounter:{integer},
  locationId:{integer},
  date:{date},
  userId{integer},
  servicesRate:{integer},
  seucirtyRate:{integer},
  localizationRate:{integer},
  cost-Benefit:{integer},
  comment:{string}
}

output = {}
```

## Patch
```javascript
path = /locations/:locationId/rates

input = {
  commentTitle:{string}
  usefulCounter:{integer}
  locationId:{integer}
  date:{date}
  userId{integer}
  servicesRate:{integer}
  seucirtyRate:{integer}
  localizationRate:{integer}
  cost-Benefit:{integer}
  comment:{string}
}

output = {}
```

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

# Messages

## Get (one)
```javascript
path = /locations/:locationId/chats/:chatId/messages/:mesaggeId

input = {}

output = {
  id:{integer},
  userOriId:{integer},
  message:{string},
  date:{date}
}
```

## Get (all)
```javascript
path = /locations/:locationId/chats/:chatId/messages

input = {}

output = [{
  id:{integer},
  userOriId:{integer},
  message:{string},
  date:{date}
}]
```

## Post
```javascript
path = /locations/:locationId/chats/:chatId/messages

input = {
  userOriId:{integer},
  message:{string},
  date:{date}
}

output = {}
```

## Delete
```javascript
path = /locations/:locationId/chats/:chatId/messages/:mesaggeId

input = {
  id:{integer}
}

output = {}
```

## Patch
```javascript
path = /locations/:locationId/chats/:chatId/messages

input = {
  userOriId:{integer}
  message:{string}
  date:{date}
}

output = {}
```