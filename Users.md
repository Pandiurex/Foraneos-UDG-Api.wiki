## Get (one)
```javascript
path = /users/:userId

input = {}

output = {
  "id": integer,
  "mainEmailId": integer,
  "mainEmail": string,
  "secondaryEmail": [string,string...],
  "userType": integer, 
  "username": string,
  "password": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": buffer,
  "birthDay": integer,
  "birthMonth": integer,
  "birthYear": integer,
  "gender": boolean
}
```

## Get (all)
```javascript
path = /users

input = {}

output = [{
  "id": integer,
  "mainEmailId": integer,
  "mainEmail": string,
  "userType": integer, 
  "username": string,
  "password": string,
  "firstSurname": string,
  "secondSurname": string,
  "birthDay": integer,
  "birthMonth": integer,
  "birthYear": integer,
  "gender": boolean
}]
```
## Post
```javascript
path = /users

input = {
  "id": integer,
  "mainEmailId": integer,
  "mainEmail": string,
  "secondaryEmail": [string,string...],
  "userType": integer, 
  "username": string,
  "password": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": buffer,
  "birthDay": integer,
  "birthMonth": integer,
  "birthYear": integer,
  "gender": boolean
}

output = {}
```

## Delete
```javascript
path = /users/:userId

input = {
  id:{integer}
}

output = {}
```
## Put
```javascript
put = /users/:userId

input = {
  "id": integer,
  "mainEmailId": integer,
  "mainEmail": string,
  "secondaryEmail": [string,string...],
  "userType": integer, 
  "username": string,
  "password": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": buffer,
  "birthDay": integer,
  "birthMonth": integer,
  "birthYear": integer,
  "gender": boolean
}

output = {}
```

## Patch
```javascript
path = /users/:userId

input = {
  "id": integer,
  "mainEmailId": integer,
  "mainEmail": string,
  "secondaryEmail": [string,string...],
  "userType": integer, 
  "username": string,
  "password": string,
  "firstSurname": string,
  "secondSurname": string,
  "profileImage": buffer,
  "birthDay": integer,
  "birthMonth": integer,
  "birthYear": integer,
  "gender": boolean
}

output = {}
```