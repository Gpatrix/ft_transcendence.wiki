# Join a random Game

## 1. Connect to the matchmaking

connect to /api/game/matchmaking with a WebSocket Secure (wss)


### responce:

```
{
    "message": string,
    "gmaeId": number,
    "tournamentId": number
}
```

if message == gameLaunched, go to step 2

else an error occurred ether by waiting too long a en internal server error

## 2. Join a Game

connect to /api/game/connect/:tournamentId/:gameId with a WebSocket Secure (wss)

with the previous receive id