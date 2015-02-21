1st connection
```
{
 'message' : 'connectToServer'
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
{
 'message' : 'rooms',
 'rooms' : [room_id, author_id, actual_players, max_players]
}

roomUpdate
```
{
 'message': 'roomUpdate'
 'players': []
}

select game
---
{
  'message' : 'selectGame'
  'room_id' : room_id,
  'player_id' : player_id 
}


```