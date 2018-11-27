# API series endpoint request

## /api/series/

### POST
JWT token from registered user is required.
The params for it to work is _nombre_, _total_rating_, _plot_, _episodes_, _seasons_ and _release_date_.
* nombre: max length 25 chars
* total_rating: any float type
* plot: any length
* episodes: any integer
* seasons: any integer
* release_date: date following convention YYYY-MM-DD

The header should look like this
``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/series/",
  "method": "POST",
  "headers": {
    "Authorization": "JWT eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6Im5vcm1hbHVzZXIiLCJleHAiOjE1NDE3MzUyNzAsImVtYWlsIjoiIn0.oovEoxSjjqxA-SiPU3T1WHBWo_qHUBh-ArE_CaEXebA",
    "Content-Type": "application/x-www-form-urlencoded",
    "cache-control": "no-cache",
    "Postman-Token": "3fe7ee4b-f0e2-42fa-8bc2-2c477f572718"
  },
  "data": {
    "total_rating": ".5",
    "episodes": "12",
    "seasons": "2",
    "plot": "the good ol rekt",
    "release_date": "2019-5-25",
    "nombre": "warcraft3"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### GET

JWT token from registered user is required.
The params for it to work is _id_.
* id: existing series id number

Header should look like this
``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/series/?id=1",
  "method": "GET",
  "headers": {
    "Authorization": "JWT eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxLCJ1c2VybmFtZSI6ImFkbWluIiwiZXhwIjoxNTQxNzI1MTM1LCJlbWFpbCI6ImFkbWluQGFkbWluLmNvbSJ9.-lP8oPhDpfsgWWySeLXFNd-shuwH2xzoJuk1cQoj-iQ",
    "cache-control": "no-cache",
    "Postman-Token": "ac53a6dd-1337-418c-9959-2ab9e7beeb42"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
Request answer is JSON format and contains the following

```JSON
[
    {
        "id": 1,
        "total_rating": ".5",
        "episodes": "12",
        "seasons": "2",
        "plot": "the good ol rekt",
        "release_date": "2019-5-25",
        "nombre": "warcraft3"
    }
]
```

### GET WITH PARAMS

JWT token from registered user is required.
The params for it to work is _serie_name_.
* serie_name: existing or non existing serie name or aproximation

Header should look like this
## WORKS WITH  _serie_name_.
``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/series/",
  "method": "GET",
  "headers": {
    "Authorization": "JWT eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6InVzZXIiLCJleHAiOjE1NDMzODA5MDIsImVtYWlsIjoidXNlckB1c2Vycy5jb20ifQ.2TzFKiZ0yTY9TDCXEJ5v3lOyTPwAQ20EesU2pU9h7o0",
    "Content-Type": "application/x-www-form-urlencoded",
    "cache-control": "no-cache",
    "Postman-Token": "d86dc4e2-1188-4962-a394-1bc4dfc929d6"
  },
  "data": {
    "serie_name": "welperino the sereis"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
Request answer is JSON format and contains the following

```JSON
[
    {
        "id": 1,
        "nombre": "welperino the sereis",
        "total_rating": 0.5,
        "plot": "welp",
        "episodes": 8,
        "seasons": 2,
        "release_date": "1255-06-15"
    },
    {
        "id": 2,
        "nombre": "welperino the sereis",
        "total_rating": 0.5,
        "plot": "welp",
        "episodes": 8,
        "seasons": 2,
        "release_date": "1255-06-15"
    },
    {
        "id": 3,
        "nombre": "welperino the sereis 2",
        "total_rating": 0.5,
        "plot": "welp",
        "episodes": 8,
        "seasons": 2,
        "release_date": "1255-06-15"
    }
]
```