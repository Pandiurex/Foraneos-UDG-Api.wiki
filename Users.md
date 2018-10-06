## Get (all)
```javascript
path = /users

input = {}

output = [
  {
    "id": number,
    "mainEmailId": number,
    "active": bool,
    "userType": number, 
    "username": string,
    "password": string,
    "name": string,
    "firstSurname": string,
    "secondSurname": string,
    "profileImage": string,
    "birthdate": string,
    "gender": boolean,
    "mainEmail": string
  }
]
```

## Get (one)
```javascript
path = /users/:userId

input = {}

output = {
  "id": number,
  "mainEmailId": number,
  "active": bool,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ 
    {
      "id": number,
      "email": string,
      "verified": bool
    }
  ]
}
```

## Post
```javascript
path = /users

input = {
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "mainEmail": string
}

output = {
  "id": number,
  "mainEmailId": number,
  "active": bool,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "mainEmail": string
}
```

## Put
```javascript
path = /users/:userId

input = {
  "mainEmailId": number,
  "userType": number,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "secondaryEmails": [ 
    {
      "id": number,
      "email": string,
      "verified": bool
    }
  ]
}

output = {
  "id": number,
  "mainEmailId": number,
  "active": bool,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ 
    {
      "id": number,
      "email": string,
      "verified": bool
    }
  ]
}
```

## Patch
```javascript
path = /users/:userId

input = {
  "mainEmailId": number,
  "userType": number,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "secondaryEmails": [ 
    {
      "id": number,
      "email": string,
      "verified": bool
    }
  ]
}

output = {
  "id": number,
  "mainEmailId": number,
  "active": bool,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ 
    {
      "id": number,
      "email": string,
      "verified": bool
    }
  ]
}
```


## Delete
```javascript
path = /users/:userId

input = {}

output = {
  "id": number,
  "mainEmailId": number,
  "active": bool,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": string,
  "birthdate": string,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ 
    {
      "id": number,
      "email": string,
      "verified": bool
    }
  ]
}
```
