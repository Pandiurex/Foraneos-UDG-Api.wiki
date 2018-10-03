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
    "avgRate": number,
    "avgServicesRate": number,
    "avgSecurityRate": number,
    "avgLocalizationRate": number,
    "avgCostBenefictRate": number,
    "image": string,
    "services": [
      {
        "id": number,
        "description": string,
        "iconRef": string
      }
    ]
  }
]
```

## Get (one)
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
  "numComplaints": number,
  "avgRate": number,
  "avgServicesRate": number,
  "avgSecurityRate": number,
  "avgLocalizationRate": number,
  "avgCostBenefictRate": number,
  "ownerFullname": string,
  "images": [ 
    {
      "id": number,
      "image": string,
      "description": string
    }
  ],
  "services": [
    {
      "id": number,
      "description": string,
      "iconRef": string
    }
  ]
}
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
  "images": [  
    {
      "image": string,
      "description": string
    }
  ],
  "services": [ number ]
}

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
  "numComplaints": number,
  "avgRate": number,
  "avgServicesRate": number,
  "avgSecurityRate": number,
  "avgLocalizationRate": number,
  "avgCostBenefictRate": number,
  "ownerUserName": string,
  "images": [ 
    {
      "id": number,
      "image": string,
      "description": string
    }
  ],
  "services": [
    {
      "id": number,
      "description": string,
      "iconRef": string
    }
  ]
}
```

## Put
```javascript
path = /locations/:locationId

input = {
  "postalCode": number,
  "numRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "services": [ number ]
}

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
  "numComplaints": number,
  "avgRate": number,
  "avgServicesRate": number,
  "avgSecurityRate": number,
  "avgLocalizationRate": number,
  "avgCostBenefictRate": number,
  "ownerUserName": string,
  "images": [ 
    {
      "id": number,
      "image": string,
      "description": string
    }
  ],
  "services": [
    {
      "id": number,
      "description": string,
      "iconRef": string
    }
  ]
}
```

## Patch
```javascript
path = /locations/:locationId

input = {
  "numRooms": number,
  "description": string,
  "restrictions": string,
  "cost": number,
  "services": [ number ]
}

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
  "numComplaints": number,
  "avgRate": number,
  "avgServicesRate": number,
  "avgSecurityRate": number,
  "avgLocalizationRate": number,
  "avgCostBenefictRate": number,
  "ownerUserName": string,
  "images": [ 
    {
      "id": number,
      "image": string,
      "description": string
    }
  ],
  "services": [
    {
      "id": number,
      "description": string,
      "iconRef": string
    }
  ]
}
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
  "numComplaints": number,
  "avgRate": number,
  "avgServicesRate": number,
  "avgSecurityRate": number,
  "avgLocalizationRate": number,
  "avgCostBenefictRate": number,
  "ownerUserName": string,
  "images": [ 
    {
      "id": number,
      "image": string,
      "description": string
    }
  ],
  "services": [
    {
      "id": number,
      "description": string,
      "iconRef": string
    }
  ]
}
```
