### Queries name, location and station picture of 'Frankfurt Hbf' (evaId: 8000105)
```javascript
{
  stationWithEvaId(evaId: 8000105) {
    name
    location {
       latitude
       longitude
    }
    picture {
      url
    }
  }
}
```

### Queries 5 stations within a distance of 2000m and their corresponding facilities and location
```javascript
{
  nearby(latitude: 50.11, longitude: 8.66, radius: 2000) {
    stations(count: 5) {
      name
      primaryEvaId
      location {
        latitude
        longitude
      }
      facilities {
        type
        state
        description
        equipmentNumber
      }
    }
  }
}
```

### Queries stations and operationLocations (Betriebsstellen) matching the search term "Flughafen"

```javascript
{
  search(searchTerm: "Flughafen") {
    stations {
      name
      primaryEvaId
    }
    operationLocations {
      name
      id
      regionId
      abbrev
      locationCode
    }
  }
}
```