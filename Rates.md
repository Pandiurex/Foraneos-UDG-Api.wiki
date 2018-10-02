## Get (all)
```javascript
path = /locations/:locationId/rates
input = {
  "locationdId": number
}

output = [
  {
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
    "userFullname": string
  }
]
```

## Get (one)
```javascript
path = /locations/:locationId/rates/:rateId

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
  "userFullname": string
}
```

## Post
```javascript
path = /locations/:locationId/rates

input = {
  "userId": number,
  "locationId": number,
  "commentTitle": string,
  "comment": string,
  "date": date,
  "servicesRate": number,
  "securityRate": number,
  "localizationRate": number,
  "costBenefictRate": number
}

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
  "userFullname": string
}
```

## Delete  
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
  "userFullname": string
}
```
