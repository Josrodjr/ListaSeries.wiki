# API episodes endpoint request

## /api/episodes/

### POST
JWT token from registered user is required.
The params for it to work is _serie_id_, _name_, _plot_, _rating_ and _release_date_.
* serie_id: existing serie_id number
* name: max length 25 chars
* plot: any length
* rating: any float type
* release_date: date following convention YYYY-MM-DD

The header should look like this
``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/episodes/",
  "method": "POST",
  "headers": {
    "Authorization": "JWT eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6Im5vcm1hbHVzZXIiLCJleHAiOjE1NDE3MzUyNzAsImVtYWlsIjoiIn0.oovEoxSjjqxA-SiPU3T1WHBWo_qHUBh-ArE_CaEXebA",
    "Content-Type": "application/x-www-form-urlencoded",
    "cache-control": "no-cache",
    "Postman-Token": "3fe7ee4b-f0e2-42fa-8bc2-2c477f572718"
  },
  "data": {
    "serie_id": "1",
    "name": "sampleepisodename",
    "plot": "arthas kills all",
    "rating": "5.5",
    "release_date": "2019-5-25"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### GET

JWT token from registered user is required.
The params for it to work is _serie_id.
* serie_id: existing serie_id number

Header should look like this
``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/episodes/?id=1",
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
        "nombre": "w3frzn",
        "total_rating": 0.5,
        "plot": "arthas kills all",
        "duration": "00:00:50",
        "release_date": "2019-05-25"
    }
]
```