### `GET api/v1/team/{teamId}`
Retrieves the team with the provided id. 


#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int,
  owner: {
   id: int,
   email: string,
   teamId: int
  }
}
```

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
  points: int,
  owner: null
}
```

### `PATCH api/v1/team/{teamId}/changename`
Changes the name of an existing team. 

#### Request
``` javascript
{
  id: int,
  teamName: string,
  points: int,
  owner: {
   id: int,
   email: string,
   teamId: int
  }

}
```

#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int,
  owner: {
   id: int,
   email: string,
   teamId: int
  }
}
```

### `PATCH api/v1/team/{teamId}/{gameId}/join`
Assigns a team to the current game. 


#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int,
  owner: {
   id: int,
   email: string,
   teamId: int
  }
}
```

### `GET api/v1/team/{userId}/team`
Retrieves the team of the given user. 


#### Response
``` javascript
{
  id: int,
  teamName: string,
  points: int,
  owner: {
   id: int,
   email: string,
   teamId: int
  }
}
```

### `GET api/v1/team/{gameId}/teams`
Retrieves the teams for a given game. 


#### Response
``` javascript
[
{
  id: int,
  teamName: string,
  points: int,
  owner: {
   id: int,
   email: string,
   teamId: int
  }
}
]
```