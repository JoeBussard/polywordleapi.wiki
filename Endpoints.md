## Ping server

**URL:** `/`

**Method:** `[any]`

**Response**

    Polywordle is live at version /v1/


## Make a new game

**URL:** `/v1/game` 

**Method:** `POST`

**Optional request params:** `JSON: {"solution":"<solution>"}` or `form data: solution=<solution>`

**Response**

    {
      "game_uuid": "<string>"
    }

*or*

    {
      "error":"<error message>"
    }

## Check game status

**URL:** `/v1/game/<uuid>` 

**Method:** `GET`

**Response**

    { 
     "uuid": "<string>",
     "user_id": "Anon",
     "progress": "in progress",
     "turn": 0,
     "guess_history": [],
     "guess_map": [],
     "efficient_key_map": {
         "plain": [],
         "absent": [],
         "present": [],
         "correct": []
     }
    }

*or*

    {
      "error":"<error message>"
    }

## Guess a word

**URL:** `/v1/game/<uuid>`

**Method:** `POST`

**Required request params:** `JSON: {"guess":"<guess>"}` or `form data: guess=<guess>`

**Response**

    {
      "success": "<success message>"
    }

*or*

    {
      "error": "<error message>"
    }

## List endpoints

**URL:** `/v1`

**Method:** [any]

**Response**

    {
      /v1/game, POST: "Start a new game. Include /solution/ in request to set solution.",
      /v1/game/<game_uuid>, POST: "Post a new guess - include /guess/ in request.",
      /v1/game/<game_uuid>, GET: "Get the status of a given game."
    }