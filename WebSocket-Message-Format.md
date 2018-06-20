## Client to Server

### New Contestant

Creates a contestant, with the specified name, and adds them to the quiz room specified by its room code.

```json
{
  "command": "new_contestant",
  "room_code": "1234f",
  "contestant_name": "Joe Bloggs"
}
```

### Start Quiz

Indicates all players are ready, and questions will start being pushed.

```json
{
  "command": "start_quiz",
}
```

### Submit Answer

Sent from client to server with a clients answer to the last question.

```json
{
  "command": "submit_answer",
  "question_num": "<qu_num>",
  "answer": "Chosen Answer"
}
```

## Server to Client

### Contestant List

Sent from server to client with the list of contestants. This message will be propagated to all members of the room when a 'New Contestant' message has been received, and actioned successfully.

```json
{
  "command": "contestant_list",
  "contestants": [
    "Joe Bloggs"
  ]
}
```

### Quiz Starting

Broadcasts indication that the quiz has been triggered, and is beginning. The client will then use this message as a prompt to being a countdown timer to the start of the quiz.

```json
{
  "command": "quiz_starting",
}
```

### Question

Broadcasts a new question to all members of the Room. Once received the client will display the 

```json
{
  "command": "question",
  "question_num": "<qu_num>",
  "question": "Sample question test",
  "timeout": "<secs_remaining>",
  "answers": [
    "Sample answer #1",
    "Sample answer #2",
    "Sample answer #3",
    "Sample answer #4"
  ]
}
```

### Status

Broadcasts the status of the current question (i.e. for each contestant in the room).

```json
{
  "command": "status",
  "results": [
    {
      "contestant": "Joe Bloggs",
      "status": "Answered|Waiting",
      "question_num": "<qu_num>"
    },
    ...
  ]
}
```

### Result

Broadcasts the result of a question once all contestants have answered the question.

```json
{
  "command": "result",
  "results": [
    {
      "contestant": "Joe Bloggs",
      "result": "correct|incorrect",
      "question_num": "<qu_num>"
    },
    ...
  ]
}
```


### Summary

Broadcasts the quiz summary to to all members of the Room.

```json
{
  "command": "quiz_summary",
  "results": [
    {
      "contestant": "Joe Bloggs",
      "prev_score": 123,
      "new_score": 124
    }
  ],
  "complete": "True"
}
```
When `new_score` is `null` the contestant has yet to submit answer for the current question. When `complete` is `False` the round has yet to complete, and when it is `True` this signals the end of the round/game.

## Message Order
|# | Client            |    |             Server | Notes       |
|--| ----------------- |:--:| ------------------ | ----------- |
|0 | REST.GetTags      | -> |                    |
|1 | REST.CreateRoom   | -> |                    |
|2 | WS.connect        | -> |                    |
|3 | WS.new_contestant | -> |                    |
|4 |                   | <- | WS.contestant_list | This message will be received for every contestant that connects to same room |
|5 | WS.start_quiz     | -> |                    |
|6 |                   | <- | WS.quiz_starting   |
|7 |                   | <- | WS.question        |
|8 | WS.submit_answer  | -> |                    |
|9 |                   | <- | WS.status          | Broadcast to all. Repeat through 7 |
|10 |                   | <- | WS.result          | Once all answers have been submitted |
|11 |                   | <- | WS.summary         | Go to 7 if question remains |

## Notes
* Server will assume that all clients receive `question`.
* If a client disconnects or misses a question, it can send a `resend_question` message to server, and the server will send a unicast response.
* If the client sends `resend_question` after the answer timeout (as known by the server), that question will be missed. The server will reply with a `question_expired` message.

# TODO
* How will each client know if they are right or wrong? Through the result and then client / server will each keep their own copies of the contestant's score?