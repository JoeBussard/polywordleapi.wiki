
### PING SERVER

**URL:** `/`

**Method:** `[any]`

**Response**

`Polywordle is live at version /v1/`


### MAKE A NEW GAME

**URL:** `/v1/game` 

**Method:** `POST`

**Required request params:** `JSON: {"solution":"<solution>"}` or `FORM-DATA: solution=<solution>`

**Response**

`
{
    "game_uuid": "<string>"
}`

*or*

    {
      "error":"<error message>"
    }

### CHECK GAME STATUS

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

### GUESS A WORD

**URL:** `/v1/game/<uuid>`

**Method:** `POST`

**Required request params:** `JSON: {"guess":"<guess>"}` or `FORM-DATA: guess=<guess>`

**Response**

    {
      "success": "<success message>"
    }

*or*

    {
      "error": "<error message>"
    }

### LIST ENDPOINTS

**URL:** `/v1`

**Method:** [any]

**Response**

    {
      /v1/game, POST: "Start a new game. Include /solution/ in request to set solution.",
      /v1/game/<game_uuid>, POST: "Post a new guess - include /guess/ in request.",
      /v1/game/<game_uuid>, GET: "Get the status of a given game."
    }