# API assignment endpoint request

## /api/assignment/

### POST
JWT token from registered user is required.
The params for it to work is _user_id_, _serie_id_, _status_ and _current_episode_.
* user_id: existing user id
* serie_id: existing series id
* status: boolean for if watching or not
* current_episode: integer set on default 1 

The header should look like this
``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/assignment/",
  "method": "POST",
  "headers": {
    "Authorization": "JWT eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6Im5vcm1hbHVzZXIiLCJleHAiOjE1NDE3MzUyNzAsImVtYWlsIjoiIn0.oovEoxSjjqxA-SiPU3T1WHBWo_qHUBh-ArE_CaEXebA",
    "Content-Type": "application/x-www-form-urlencoded",
    "cache-control": "no-cache",
    "Postman-Token": "3fe7ee4b-f0e2-42fa-8bc2-2c477f572718"
  },
  "data": {
    "user_id": "1",
    "serie_id": "1",
    "status": "True",
    "current_episode": "25"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### GET

JWT token from registered user is required.
The params for it to work is _user_id_.
* user_id: existing user id

Header should look like this
``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/assignment/?user_id=1",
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
        "user_id": "1",
        "serie_id": "1",
        "status": "True",
        "current_episode": "25"
    },
    {
         "user_id": "1",
         "serie_id": "2",
         "status": "False",
         "current_episode": "3"
    }
...multiple series here...
]
```