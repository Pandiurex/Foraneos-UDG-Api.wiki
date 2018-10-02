## Get (all)
```javascript
path = /livesIn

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

## Get (one)
```javascript
path = /livesIn/:livesInId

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
path = /livesIn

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
path = /livesIn/:livesInId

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

## Patch
```javascript
path = /livesIn/:livesInId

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

## Delete
```javascript
path = /livesIn/:liveInId

input = {}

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
