## Get (all)
```javascript
path = /livesIn

input = {
  "userId": number,
  "locationId": number
}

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
