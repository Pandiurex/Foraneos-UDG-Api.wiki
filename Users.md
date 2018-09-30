## Get (one)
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
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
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

## Get (all)
```javascript
path = /users

input = {}

output = [
  {
    "id": number,
    "mainEmailId": number,
    "userType": number, 
    "username": string,
    "password": string,
    "name": string,
    "firstSurname": string,
    "secondSurname": string,
    "profileImage": image,
    "birthYear": number,
    "birthMonth": number,
    "birthDay": number,
    "gender": boolean,
    "mainEmail": string
  }
]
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
  "profileImage": image,
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
  "gender": boolean,
  "mainEmail": string
}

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
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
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
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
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
## Put
```javascript
put = /users/:userId

input = {
  "mainEmailId": number,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": image,
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
  "gender": boolean
}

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
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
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

## Patch
```javascript
path = /users/:userId

input = {
  "mainEmailId": number,
  "userType": number, 
  "username": string,
  "password": string,
  "name": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": image,
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
  "gender": boolean
}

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
  "birthYear": number,
  "birthMonth": number,
  "birthDay": number,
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