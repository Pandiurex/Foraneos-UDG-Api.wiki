## Get (all)
```javascript
path = /complaints

input = {
  "locationId": number
}

output = [
  {
    "id": number,
    "userId": number,
    "locationId": number,
    "complainTypeId": number,
    "comment": string,
    "complainDescription": string
  }
]
```

## Post
```javascript
path = /complaints

input = {
  "userId": number,
  "locationId": number,
  "complainTypeId": number,
  "comment": string
}

output = {
  "id": number,
  "userId": number,
  "locationId": number,
  "complainTypeId": number,
  "comment": string,
  "complainDescription": string
}
```

## Delete
```javascript
path = /users/:userId

input = {}

output = {
  "id": number,
  "mainEmailId": number,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": image,
  "birthDay": number,
  "birthMonth": number,
  "birthYear": number,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ 
    {
      "id": number,
      "email": string
    }
  ]
}
```