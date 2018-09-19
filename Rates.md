# Rates

## Get (one)
```javascript
path = /locations/:locationId/rates/:rateId

input = {}

output = {
  id:{integer},
  commentTitle:{string},
  usefulCounter:{integer},
  locationId:{integer},
  date:{date},
  userId{integer},
  servicesRate:{integer},
  seucirtyRate:{integer},
  localizationRate:{integer},
  cost-Benefit:{integer},
  comment:{string}
}
```

## Get (all)
```javascript
path = /locations/:locationId/rates

input = {}

output = [{
  id:{integer},
  commentTitle:{string},
  usefulCounter:{integer},
  locationId:{integer},
  date:{date},
  userId{integer},
  servicesRate:{integer},
  seucirtyRate:{integer},
  localizationRate:{integer},
  cost-Benefit:{integer},
  comment:{string}
}]
```

## Delete
```javascript
path = /locations/:locationId/rates/:rateId

input = {
  id:{integer}
}

output = {}
```

## Post
```javascript
path = /locations/:locationId/rates

input = {
  id:{integer},
  commentTitle:{string},
  usefulCounter:{integer},
  locationId:{integer},
  date:{date},
  userId{integer},
  servicesRate:{integer},
  seucirtyRate:{integer},
  localizationRate:{integer},
  cost-Benefit:{integer},
  comment:{string}
}

output = {}
```

## Patch
```javascript
path = /locations/:locationId/rates

input = {
  commentTitle:{string}
  usefulCounter:{integer}
  locationId:{integer}
  date:{date}
  userId{integer}
  servicesRate:{integer}
  seucirtyRate:{integer}
  localizationRate:{integer}
  cost-Benefit:{integer}
  comment:{string}
}

output = {}
```