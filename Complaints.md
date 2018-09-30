## Get (all)
```javascript
path = /complaints

input = {
  "locationId": number
}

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
path = /complaints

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
path = /users/:userId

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