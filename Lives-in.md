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
    "rated": bool,
    "userFullname": string,
    "locationStreet": string,
    "locationExtNum": string
  }
]
```