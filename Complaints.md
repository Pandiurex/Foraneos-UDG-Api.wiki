## Get (all)
```javascript
path = locations/:locationId/complaints

input = {}

output = [
  {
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
  "userId": number,
  "locationId": number,
  "complainTypeId": number,
  "comment": string,
  "complainDescription": string
}
```

## Delete
```javascript
path = locations/:locationId/complaints/:userId

input = {}

output = {
  "userId": number,
  "locationId": number,
  "complainTypeId": number,
  "comment": string,
  "complainDescription": string
}
```