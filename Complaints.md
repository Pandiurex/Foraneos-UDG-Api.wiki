## Get (all)
```javascript
path = locations/:locationId/complaints

input = {}

output = [
  {
    "id": number,
    "userId": number,
    "locationId": number,
    "complainTypeId": number,
    "comment": string,
    "complainDescription": string
  }
]
```

## Post
```javascript
path = locations/:locationId/complaints

input = {
  "userId": number,
  "locationId": number,
  "complainTypeId": number,
  "comment": string
}

output = {
  "id": number,
  "userId": number,
  "locationId": number,
  "complainTypeId": number,
  "comment": string,
  "complainDescription": string
}
```

## Delete
```javascript
path = locations/:locationId/complaints/:complaintsId

input = {}

output = {
  "id": number,
  "userId": number,
  "locationId": number,
  "complainTypeId": number,
  "comment": string,
  "complainDescription": string
}
```