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
  "userFullname": string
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

## Post
```javascript
path = /rates/:rateId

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
// No sabemos si ponerlo, ya que no se eliminaran los mensajes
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

## Put
```javascript
path = /rates/:rateId

input = {
  "usefulCounter": number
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

## Patch
```javascript
path = /rates/:rateId

input = {
  "usefulCounter": number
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