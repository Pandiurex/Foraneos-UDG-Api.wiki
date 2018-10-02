## Get (all)
```javascript
path = /services

input = {}

output = [
  {
    "id": number,
    "description": string,
    "iconRef": string
  }
]
```

## Get (one)
```javascript
path = /services/:serviceId

input = {}

output = [
  {
    "id": number,
    "description": string,
    "iconRef": string
  }
]
```

## Post
```javascript
path = /services

input = {
  "description": string,
  "iconRef": string
}

output = [
  {
    "id": number,
    "description": string,
    "iconRef": string
  }
]
```

## Put
```javascript
path = /services/:serviceId

input = {
  "description": string,
  "iconRef": string
}

output = [
  {
    "id": number,
    "description": string,
    "iconRef": string
  }
]
```

## Patch
```javascript
path = /services/:serviceId

input = {
  "description": string,
  "iconRef": string
}

output = [
  {
    "id": number,
    "description": string,
    "iconRef": string
  }
]
```

## Delete
```javascript
path = /services/:serviceId

input = {}

output = [
  {
    "id": number,
    "description": string,
    "iconRef": string
  }
]
```
