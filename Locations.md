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
  streetAcross2:{string},
  tel:{integer}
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