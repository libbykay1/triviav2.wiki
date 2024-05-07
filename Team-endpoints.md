### `POST api/v1/team/{gameId}/new`
Creates a new team for the specified game. 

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