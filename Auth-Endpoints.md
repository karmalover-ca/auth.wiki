## Auth Endpoints

This contains all of the auth endpoints, as well as the required request format, and an example of a response for said request.

All requests and responses will be sent using application/json, tokens must be sent as Bearer Tokens.

### Login `/auth/login` POST

Used to make a user login, and to obtain that users token,

Request example

```
{
    "username": "example",
    "password": "exmaplePassword"
}
```

Response example `status 200`
```
{
    "access_token": "exampleToken",
    "created_at": SystemTime(Number),
    "user": "example",
    "_id": "MongoDB_ID"
}
```

### Create `/auth/create` POST

Used to create a new user, if user creating has scope `users.create`

Request example
```
{
    "username": "example",
    "password": "examplePassword",
    "scopes": [ "scope.example", "scope.exmapleTwo" ]
    "email": "example@example.com"
}
```

Response example `status 201`
```
{
    "username": "exmaple"
{
```

### Signup `/auth/signup` POST

Used for when userless people want to create an account with only default scopes

Request example
```
{
    "username": "example",
    "password": "examplePassword",
    "name": "Dr. Placeholder McDoctorate",
    "email": "example@example.com"
}
```

Response example `status 201`
```
{
    "username": "example"
}
```

### Delete `/auth/delete` POST

Used to delete a user, user must have scope `users.delete` and/or `users.delete.all`

Request example
```
{
    "username": "example"
}
```

Response example `status 200`

`No response data is given`

### Change Password `/auth/change_password` POST

Used to change the users password, and purge all access tokens

Request example
```
{
    "password": "examplePassword"
}
```

Response example `status 200`

`No response data is given`

### Purge `/auth/purge` POST

Used to purge all access tokens of the user

`Request data not required`

Response example `status 200`

`No response data is given`

### Logout `/auth/logout` POST

Used to logout and remove current access token

`Request data not required`

Response example `status 200`

`No response data is given`

### Identify `/auth/identify` POST

Used to get all information stored about used except password hash

Request example

`Request data not required`

Response example `status 200`
```
{
    "username": "example",
    "scopes": [
        "scope.example",
        "scope.exampleTwo"
    ],
    "name": "Dr. Placeholder McDoctorate",
    "creator": "exampleAdmin",
    "email": "example@example.com"
}
```

### Users `/auth/users` POST

Used to get all stored information about all users in the database, expect password hashes, requires scope `users.list`

Request example

`No request data required`

Response example `status 200`
```
[
    {
        "username": "example",
        "scopes": [
            "scope.example",
            "scope.exampleTwo"
        ],
        "name": "Dr. Placeholder McDoctorate",
        "creator": "exampleAdmin",
        "email": "example@example.com"
    }.
    {
        "username": "exampleTwo",
        "scopes": [
            "scope.example",
            "scope.exampleTwo"
        ],
        "name": "Dr. Placeholder McDoctorate Jr.",
        "creator": "exampleAdmin",
        "email": "exampleTwo@example.com"
    }
]
```

### Edit `/auth/edit` PATCH

Used to edit a user, all in optional except `username`, requires scope `users.edit` and/or `users.edit.all`

Request example

```
{
    "username": "example",
    "scopes": [
        "scope.example",
        "scope.exampleTwo"
    ],
    "name": "Dr. Placeholder McDoctorate",
    "creator": "exampleAdmin",
    "email": "example@example.com"
}
```

Response example

```
{
    "username": "example"
}
```