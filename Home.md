1st connection
```
Request
{
 'message' : 'connectToServer'
}
Response
{
 'message' : 'rooms',
 'rooms' : [room_id, author_id, actual_players, max_players]
}
```
Join to room
```
{
 'message' : 'connectToRoom',
 'room_id' : room_id,
 'name' : name
}
```
Existing rooms
```

```

roomUpdate
```
{
 'message': 'roomUpdate'
 'players': []
}
```

select game
```
{
  'message' : 'selectGame'
  'room_id' : room_id,
  'player_id' : player_id 
}


```