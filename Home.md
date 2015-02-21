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
 'rooms' : [game_id, author_id, actual_players, max_players]
}
```