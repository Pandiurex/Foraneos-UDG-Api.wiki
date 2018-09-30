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
  "birthDay": number,
  "birthMonth": number,
  "birthYear": number,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ string ]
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
    "birthDay": number,
    "birthMonth": number,
    "birthYear": number,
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
  "birthDay": number,
  "birthMonth": number,
  "birthYear": number,
  "gender": boolean,
  "mainEmail": string
}

output = {}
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
  "secondaryEmails": [ string ]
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
  "birthDay": number,
  "birthMonth": number,
  "birthYear": number,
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
  "birthDay": number,
  "birthMonth": number,
  "birthYear": number,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ string ]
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
  "birthDay": number,
  "birthMonth": number,
  "birthYear": number,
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
  "birthDay": number,
  "birthMonth": number,
  "birthYear": number,
  "gender": boolean,
  "mainEmail": string,
  "secondaryEmails": [ string ]
}
```