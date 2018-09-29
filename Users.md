## Get (one)
```javascript
path = /users/:userId

input = {}

output = {
  id:{integer},
  username:{string},
  firstName:{string},
  lastName:{string},
  profileImg:{img},
  email:{string},
  password:{string},
  gender:{char},
  tel:{integer}
}
```

## Get (all)
```javascript
path = /users

input = {}

output = [{
  id:{integer},
  username:{string},
  firstName:{string},
  lastName:{string},
  email:{string},
  password:{string},
  profileImg:{img},
  gender:{char},
  tel:{integer}
}]
```
## Post
```javascript
path = /users

input = {
id:{integer},
  username:{string},
  firstName:{string},
  lastName:{string},
  email:{string},
  password:{string},
  profileImg:{img},
  gender:{char},
  tel:{integer}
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
## Patch
```javascript
path = /users

input = {
  username:{string},
  firstName:{string},
  lastName:{string},
  email:{string},
  password:{string},
  gender:{char},
  tel:{integer}
}

output = {}
```