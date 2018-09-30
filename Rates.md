## Get (one)
```javascript
path = /rates/:rateId

input = {}

output = {
  "id": number,
  "userId": number,
  "locationId": number,
  "commentTitle": string,
  "comment": string,
  "date": date,
  "servicesRate": number,
  "securityRate": number,
  "localizationRate": number,
  "costBenefictRate": number,
  "usefulCounter": number,
  "userName": string
}
```

## Get (all)
```javascript
path = /rates/:rateId
input = {
  "locationdId": number
}

output = [
  {
    "id": number,
    "userId": number,  // Usuario que comento
    "locationId": number,
    "commentTitle": string,
    "comment": string,
    "date": date,
    "servicesRate": number,
    "securityRate": number,
    "localizationRate": number,
    "costBenefictRate": number,
    "usefulCounter": number,
    "userName": string
  }
]

```

## Post
```javascript
path = /locations/:locationId/rates

input = {
  id:{integer},
  commentTitle:{string},
  usefulCounter:{integer},
  locationId:{integer},
  date:{date},
  userId{integer},
  servicesRate:{integer},
  seucirtyRate:{integer},
  localizationRate:{integer},
  cost-Benefit:{integer},
  comment:{string}
}

output = {}
```

## Delete
```javascript
path = /locations/:locationId/rates/:rateId

input = {
  id:{integer}
}

output = {}
```

## Patch
```javascript
path = /locations/:locationId/rates

input = {
  commentTitle:{string}
  usefulCounter:{integer}
  locationId:{integer}
  date:{date}
  userId{integer}
  servicesRate:{integer}
  seucirtyRate:{integer}
  localizationRate:{integer}
  cost-Benefit:{integer}
  comment:{string}
}

output = {}
```