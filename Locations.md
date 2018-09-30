## Get (one)
```javascript
path = locations/:locationId

input = {}

output = {
  "id": number,
  "ownerUserId": number,
  "active": boolean,
  "lattitude": number,
  "longitude": number,
  "street": string,
  "colony": string,
  "postalCode": number,
  "streetAcross1": string,
  "streetAcross2":string,
  "extNum": number,
  "intNum": number,
  "numRooms": number,
  "availableRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "numComplaints": number,
  "images": [
    "image": 
  ]
  "services": [
    "description": string,
    "iconRef": string
  ]
}
```

## Get (all)
```javascript
path = /locations

input = {}

output = {
  "id": number,
  "active": boolean,
  "colony": string,
  "numRooms": number,
  "availableRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "numComplaints": number
}
```

## Post
```javascript
path = /locations

input = {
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