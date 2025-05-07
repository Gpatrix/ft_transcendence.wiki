# basic struct
```
interface payloadstruct
{
   action: string;
   targetId: number;
   skip?: number;
   take?: number;
   msg?: string;
}
```

## direct message
action: msg

targetId: user to contact

msg: msg to send

ex:
```
{
    "action": "msg",
    "targetId": "345",
    "msg": "hi"
}
```

## msg to game chat
action: game_msg

targetId: id of the channel

msg: msg to send

ex:
```
{
    "action": "game_msg",
    "targetId": "345",
    "msg": "hi"
}
```

## get history of direct message
action: refresh

targetId: id of targeted user

take: number of msg to retrive, max: 20 min: 1

skip: number of msg to skip 
```
{
    "action": "refresh",
    "targetid": "345",
    "take": 5,
    "skip": 0
}
```

# reseve data
## message from direct and game chat
```
{
    "channelId": 1,
    "senderId": 2,
    "content": "hi",
    "sentAt": "2025-05-07T10:06:20.938Z",
    "isGame": false
}
```
## data from refresh
array of msg

ex:

for:
```
{
    "action": "refresh",
    "targetid": "2",
    "take": 2,
    "skip": 0
}
```
result:
```
[
    {
        "channelId": 1,
        "senderId": 2,
        "content": "hi",
        "sentAt": "2025-05-07T10:32:29.566Z"
    },
    {
        "channelId": 1,
        "senderId": 2,
        "content": "hi",
        "sentAt": "2025-05-07T10:32:29.470Z"
    }
]
```