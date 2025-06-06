The backend will return an id, which would correspond to a specific error / return message in a given context.

# 0000 : General
Code | Error
---  | ---  
0400 | Bad Request
0401 | Forbiden
0403 | User not logged in
0404 | Not found
0413 | Argument is too long
0500 | Generic internal server error
0503 | Service Unavailable
4001 | Unauthorized (WebSocket)
4002 | Not found (WebSocket)
4003 | Forbidden (WebSocket)
4003 | Conflict (WebSocket)
4500 | Internal server error (WebSocket)

# 0001 : Auth

## Register

Code | Error
--   | --
1001 | Password must contain lowercase letters, uppercase letters, and digits
1002 | Password is too short
1003 | User already exists
1004 | Invalid email format (regex)
1005 | Invalid username format (regex)
1007 | Please specify an email
1008 | Please specify a name
1009 | Please specify a password
1010 | Your passwords doesn't match
1011 | Bio too long

## Login

Code | Error
--   | --
1006 | Invalid username or password
1013 | User is banned
1014 | Account was created using an external provider
1018 | Already logged in
1016 | Invalid token provided

##  2Fa

Code | Error
--   | --
1015 | Failed to log in with Google
1017 | Invalid code
1020 | User not logged in with 2fa

# 2000: User

## isBlockedBy
Code | Error
--   | --
2001 | target do not exist
2002 | by do not exist

## BlockUser

Code | Error
---  | ---    
2011 | User is yourself
2012 | User doesn't exists
2013 | User is admin

## sendFriendRequest

Code | Error
---  | ---
2011 | User is yourself
2012 | User doesn't exists
2013 | A friend request was already send

## editUser

Code | Error
---  | ---
2017 | User is a google account

## /api/user/:name
Code | Error
---  | ---    
2021 | user not found

# 3000: Chat

## msg 
Code | Error
--   | --
3001 | target blocked you
3002 | you blocked target
3003 | target is you
3004 | target do not exist
3005 | msg too long (length > 200)

## refresh
Code | Error
--   | --
3010 | too many msg requested

# 5000: Game

## lobby (private game)
Code | Error
--   | --
5002 | This lobby is already full 
5003 | Cannot create game/tournament with odd number of players




## launch lobby's game
Code | Error
--   | --
4004 | Cannot launch without required number of players
4005 | Lobby name 1 < lenght < 20
4006 | Lobby player count need to be pair
4007 | Lobby player count 4 < number < 32

# 6000: Upload

## lobby (private game)
Code | Error
--   | --
6001 | File format forbidden
6002 | File missing

# Websockets: 4000 - 4999

## connect to lobby
Code | Error
--   | --
4001 | not logged in
4004 | Not existing lobby
4003 | This game is private
4009 | Already joined this lobby

## tournament
Code | Error
--   | --
4510 | tournament not found
4511 | game in tournament not found
4512 | player not in game