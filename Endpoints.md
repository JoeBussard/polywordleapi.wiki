
### PING SERVER

**URL:** `/`

**METHOD:** `[any]`

*Returns...*

`Polywordle is live at version /v1/`


### MAKE A NEW GAME

**URL:** `/v1/game` 

**METHOD:** `POST`

**REQUEST BODY MAY INCLUDE:** `JSON: {"solution":"<solution>"}` or `FORM-DATA: solution=<solution>`


*Returns...*

`
{
    "game_uuid": "<string>"
}`

*or...*

    {
      "error":"<error message>"
    }

### CHECK GAME STATUS

**URL:** `/v1/game/<uuid>` 

**METHOD:** `GET`

*Returns...*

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

*or...*

    {
      "error":"<error message>"
    }

### GUESS A WORD

**URL:** `/v1/game/<uuid>`

**METHOD:** `POST`

**REQUEST BODY REQUIRES:** `JSON: {"guess":"<guess>"}` or `FORM-DATA: guess=<guess>`

*Returns...*

    {
      "success": "<success message>"
    }

*or...*

    {
      "error": "<error message>"
    }

### LIST ENDPOINTS

**URL:** `/v1`

**METHOD:** [any]

*Returns...*

    {
      /v1/game, POST: "Start a new game. Include /solution/ in request to set solution.",
      /v1/game/<game_uuid>, POST: "Post a new guess - include /guess/ in request.",
      /v1/game/<game_uuid>, GET: "Get the status of a given game."
    }