# API users endpoint request

## /api/users/

### POST
JWT token from registered user is **NOT** required.
The params for it to work is _username_, _email_ and _password_.
* username: any length
* email: valid email type
* password: any length

### Note: Extend Django basic user so can use any params defined on the user object statement from django
[Django User Object Documentation](https://docs.djangoproject.com/en/2.1/topics/auth/default/#user-objects)

The header should look like this

``` JAVASCRIPT
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:8000/api/users/",
  "method": "POST",
  "headers": {
    "Content-Type": "application/x-www-form-urlencoded",
    "cache-control": "no-cache",
    "Postman-Token": "1eb2dfd7-342d-4331-a3ac-fe180e6417cc"
  },
  "data": {
    "username": "user",
    "email": "user@users.com",
    "password": "userpassword"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### GET

**NO GET**
**to see if user is registered and such request JWT**