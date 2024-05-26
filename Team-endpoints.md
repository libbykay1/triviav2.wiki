### `POST api/v1/team/{gameId}/new`
Creates a new team for the current game. 

#### Request
``` javascript
{
  teamName: string

}
```

#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int
}
```

### `PATCH api/v1/team/{teamId}/changename`
Changes the name of an existing team. 

#### Request
``` javascript
{
  teamName: string

}
```

#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int
}
```

### `PATCH api/v1/team/{teamId}/{gameId}/join`
Assigns a team to the current game. 


#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int
}
```

### `GET api/v1/team/{userId}/team`
Retrieves the team of the given user. 


#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int
}
```