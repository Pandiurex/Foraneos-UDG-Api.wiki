## Get (all)
```javascript
path = /locations/:locationId/complaints

input = {}

output = [
  {
    "userId": number,
    "locationId": number,
    "complaintTypeId": number,
    "comment": string,
    "complaintDescription": string
  }
]
```

## Post
```javascript
path = /locations/:locationId/complaints

input = {
  "userId": number,
  "locationId": number,
  "complaintTypeId": number,
  "comment": string
}

output = {
  "userId": number,
  "locationId": number,
  "complaintTypeId": number,
  "comment": string,
  "complaintDescription": string
}
```

## Delete
```javascript
path = /locations/:locationId/complaints/:userId

input = {}

output = {
  "userId": number,
  "locationId": number,
  "complaintTypeId": number,
  "comment": string,
  "complaintDescription": string
}
```