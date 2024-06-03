### `POST api/v1/auth/register`
Registers a new user with PLAYER permissions and creates a new team if a team name is provided.

#### Request
``` javascript
{
  email: string,
  password: string,
  teamRequestDto: { teamName: string }

}
```

#### Response
``` javascript
{
  token: string,
  userId: integer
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


#### Response
``` javascript
{
  token: string,
  userId: integer
}
```

### `POST api/v1/auth/logout`
Logs out the current user. 

