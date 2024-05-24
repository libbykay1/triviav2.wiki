### `POST api/v1/auth/register`
Registers a new user with PLAYER permissions. 

#### Request
``` javascript
{
  email: string,
  password: string

}
```

#### Response
``` javascript
{
  token: string

}
```

### `POST api/v1/auth/authenticate`
Authenticates current user. 

#### Request
``` javascript
{
  email: string,
  password: string

}
```

#### Authorization Header
``` javascript
Authorization: Bearer <token>
```

#### Response
``` javascript
{
  token: string

}
```

### `POST api/v1/auth/logout`
Logs out the current user. 

