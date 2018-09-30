## Get (one)
```javascript
path = /emails/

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

## Get (all)
```javascript
path = /emails

input = {
  "userId": number
}

output = [
  {
    "id": number,
    "userId": number,
    "email": string
  }
]
```

## Post
```javascript
path = /emails

input = {
  "userId": number,
  "email": string
}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```

## Delete
```javascript
path = /emails/:emailId

input = {}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```

## Put
```javascript
put = /emails/:emailId

input = {
  "email": string
}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```

## Patch
```javascript
put = /emails/:emailId

input = {
  "email": string
}

output = {
  "id": number,
  "userId": number,
  "email": string
}
```