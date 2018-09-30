## Get (one)
```javascript
path = locations/:locationId

input = {}

output = {
  "id": number,
  "ownerUserId": number,
  "ownerUserName": string,
  "active": boolean,
  "lattitude": number,
  "longitude": number,
  "street": string,
  "colony": string,
  "postalCode": number,
  "streetAcross1": string,
  "streetAcross2":string,
  "extNum": number,
  "intNum": number,
  "numRooms": number,
  "availableRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "numComplaints": number,
  "images": [ image ]
  "services": [
    {
      "description": string,
      "iconRef": string
    }
  ]
  "averageRate": number,
  "servicesRate": number,
  "securityRate": number,
  "localizationRate": number,
  "costBenefictRate": number
}
```

## Get (all)
```javascript
path = /locations

input = {}

output = [
  {
    "id": number,
    "ownerUserId": number,
    "active": boolean,
    "lattitude": number,
    "longitude": number,
    "colony": string,
    "numRooms": number,
    "availableRooms": number,
    "cost": number,
    "images": [ image ]
    "services": [
      {
        "description": string,
        "iconRef": string
      }
    ],
    "averageRate": number,
  }
]
```

## Post
```javascript
path = /locations

input = {
  "ownerUserId": number,
  "lattitude": number,
  "longitude": number,
  "street": string,
  "colony": string,
  "postalCode": number,
  "streetAcross1": string,
  "streetAcross2":string,
  "extNum": number,
  "intNum": number,
  "numRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "images": [ image ]
  "services": [
    {
      "description": string,
      "iconRef": string
    }
  ]
}

output = {}
```

## Delete
```javascript
path = /locations/:locationId

input = {}

output = {
  "id": number,
  "ownerUserId": number,
  "active": boolean,
  "lattitude": number,
  "longitude": number,
  "street": string,
  "colony": string,
  "postalCode": number,
  "streetAcross1": string,
  "streetAcross2":string,
  "extNum": number,
  "intNum": number,
  "numRooms": number,
  "availableRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "numComplaints": number
}
```

## Put
```javascript
path = /locations/:locationId

input = {
  "numRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "services": [
    {
      "description": string,
      "iconRef": string
    }
  ]
}

output = {}
```

## Patch
```javascript
path = /locations/:locationId

input = {
  "numRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "services": [
    {
      "description": string,
      "iconRef": string
    }
  ]
}

output = {}
```