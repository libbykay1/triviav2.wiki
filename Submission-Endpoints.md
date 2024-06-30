### `POST api/v1/submission/{roundId}/{teamId}`
Creates a new submission for the current round for the team submitting, compares answers to correct answers, and returns the team's score for that round. Returns an error if the team with the provided Id has already submitted for the round with the provided Id.

#### Request
``` javascript
{
  submittedAnswers: [string],
  doubleOrNothing: boolean

}
```

#### Response
``` javascript
{
  id: int,
  teamId: int,
  roundId: int,
  submittedAnswers: [string],
  doubleOrNothing: boolean,
  points: int
}
```