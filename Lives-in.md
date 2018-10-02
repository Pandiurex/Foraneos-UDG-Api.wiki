## Get (all)
```javascript
path = /users/:userId/livesIn

input = {}

output = [
  {
    "id": number,
    "userId": number,
    "locationId": number, 
    "active": bool,
    "startDate": date,
    "endDate": date,
    "rated": bool
  }
]
```

## Post
```javascript
path = /users/:userId/livesIn/

input = {
  "userId": number,
  "locationId": number, 
  "active": bool,
  "startDate": date,
  "endDate": date
}

output = {
  "id": number,
  "userId": number,
  "locationId": number, 
  "active": bool,
  "startDate": date,
  "endDate": date,
  "rated": bool
}
```

## Put
```javascript
path = /users/:userId/livesIn/:livesInId

input = {
  "active": bool,
  "startDate": date,
  "endDate": date
}

output = {
  "id": number,
  "userId": number,
  "locationId": number, 
  "active": bool,
  "startDate": date,
  "endDate": date,
  "rated": bool
}
```

## Patch
```javascript
path = /users/:userId/livesIn/:livesInId

input = {
  "active": bool,
  "startDate": date,
  "endDate": date
}

output = {
  "id": number,
  "userId": number,
  "locationId": number, 
  "active": bool,
  "startDate": date,
  "endDate": date,
  "rated": bool
}
```