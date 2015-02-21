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
Request
{
 'message' : 'connectToRoom',
 'room_id' : room_id,
 'name' : name
}
Response (cyclic)
{
 'message': 'roomUpdate'
 'players': [],
 'game' : game_name
}
```
Exit room
```
Request
{
 'message' : 'exitRoom',
 'room_id' : room_id,
 'name' : name
}

```

select game
```
Request
{
  'message' : 'selectGame'
  'room_id' : room_id,
  'player_id' : player_id 
}

```