### `GET api/v1/round/{gameId}/{roundNumber}`
Retrieves a round by its game id and round number. 


#### Response
``` javascript
{
  id: int,
  gameId: int,
  roundNumber: int,
  title: string,
  prompt: string,
  visible: boolean,
  published: boolean,
  category: string,
  type: string,
  tags: string[],
  questions: [
   {
    id: int,
    text: string,
    correctAnswer: string,
    type: string,
    imageUrl: string,
    answer: {
     id: int,
     correct: string[]
     numberOfAnswers: int,
     availablePoints: double
    }
   }
 ]
}
```