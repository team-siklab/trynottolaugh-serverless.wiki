Orchestration API
===

The orchestration API is a set of HTTPS endpoints that can be invoked to manage running games, players, and state parameters for devices intending to host TNTLC games.

<details>
<summary>Table of Contents (Click to expand)</summary>

> 
> * [`/devices/register`](#devicesregister)
> * [`/devices/ping`](#devicesping)
> * [`/games/create`](#gamescreate)
> * [`/games/:gameid/players/register`](#gamesgameidplayersregister)
> * [`/games/:gameid/start`](#gamesgameidstart)
> * [`/games/:gameid/cancel`](#gamesgameidcancel)
> * [`/games/:gameid/end`](#gamesgameidend)
> * [`/games/:gameid/results`](#gamesgameidresults)
> * [ `/highscores`](#highscores)
>
</details>

---
### `POST /devices/register`
---
### `POST /devices/ping`
---
### `POST /games/create`

Creates a game, and readies the lobby for it to accept players.
Each game will need to be created before players can be registered (to it), and it can be started.

When a game is created:
- A record of the game is created in the games history,
- The game is set to `IN-LOBBY` state (making it ready to accept players).

> #### Request Params
>
> None.

> #### Response Envelope
> 
> The response will return a generated Game ID for the game that was just created. 
> This Game ID can be used to refer to this particular game in future API calls.
> 
> The Game ID will be a UUID v4 formatted string.
> 
> ```
> {
>   gameid: '10ba038e-48da-487b-96e8-8d3b99b6d18a'
> }
> ```
---
### `POST /games/:gameid/players/register`
---
### `POST /games/:gameid/start`
---
### `POST /games/:gameid/cancel`
---
### `POST /games/:gameid/end`
---
### `GET /games/:gameid/results`
---
### `GET /highscores`
---