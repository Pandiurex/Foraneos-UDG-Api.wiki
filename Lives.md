## Get (all)
```javascript
path = /locations/:locationId/lives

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
path = /locations/:locationId/lives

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
path = /locations/:locationId/lives/:livesId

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
path = /locations/:locationId/lives/:livesId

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