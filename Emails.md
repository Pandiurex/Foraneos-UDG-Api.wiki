## Get (all)
```javascript
path = /emails

input = {
  "userId": number
}

output = [
  {
    "id": number,
    "userId": number,
    "email": string
  }
]
```

## Post
```javascript
path = /emails

input = {
  "userId": number,
  "email": string
}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```

## Delete
```javascript
path = /emails/:emailId

input = {}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```

## Put
```javascript
put = /emails/:emailId

input = {
  "email": string
}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```

## Patch
```javascript
put = /emails/:emailId

input = {
  "email": string
}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```