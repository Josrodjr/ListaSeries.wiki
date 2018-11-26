# API request for the JWT token

## /api-token-auth/

The request type is x-www-form-urlencoded example of call shown below

The params for it to work is _username_ and _password_
The answer is a JSON type object and it has _token_, _username_, _user_id_ and _email_

## Example for a call in javascript

```javascript
var details = {
    'username': 'user',
    'password': 'password'
};

var formBody = [];
for (var property in details) {
  var encodedKey = encodeURIComponent(property);
  var encodedValue = encodeURIComponent(details[property]);
  formBody.push(encodedKey + "=" + encodedValue);
}
formBody = formBody.join("&");

fetch('localhost:8000/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded;charset=UTF-8'
  },
  body: formBody
})
```

### It returns the values in a json, also includes the username, user_id and email for the user requested

```JSON
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxLCJ1c2VybmFtZSI6InVzZXIiLCJleHAiOjE1NDMzMjY1NjQsImVtYWlsIjoidXNlckB1c2Vycy5jb20ifQ.1_skUGFH_uNV7VbkaIZc3Q-jM4NrLmkHDgsYgPS90Q0",
    "user": {
        "user_id": 1,
        "username": "user",
        "email": "user@gmail.com"
    }
}
```