1st connection
```
Request
{'message' : 'serverModule',
 'data' : {
           'message' : 'connectToServer',
           'data' : {
                     'player_name' : 'test_nick'
                     } 
          }
}
 Response:
  {'message': "connectSuccess",
    'data': {
         'player_id' : self.player.id
       }
 }           


Request:
{'message' : 'serverModule',
 'data' : {
           'message' : 'getRoomsList',
           'data' : {} 
          }
}

Response:
{
 'message' : 'rooms',
 'data' : { 
   'rooms' : [room_id, author_id, actual_players, max_players, room_name]
    }
}

New room
```
Request
{
'message': 'serverModule',
'data': {
  'message': 'newRoom'
  'data':{
    'room_name': room_name
         }
}
Response(Reaction)
add new room to list
send "rooms" update


NOT WORK LINE: D
________________________________________________________
```
Join room
```
Request
{
 'message' : 'connectToRoom',
 'data' : {
   'room_id' : room_id,
   'name' : name
 }
}

Response (cyclic)
{
 'message': 'roomUpdate'
 'data' : {
     'players': [],
     'game' : game_name,
     'game_script' : game_script
  }
}
```
Exit room
```
Request
{
 'message' : 'exitRoom',
 'data': {
    'room_id' : room_id,
    'name' : name
  }
}

```

Select game
```
Request
{
  'message' : 'selectGame'
  'data': {
     'room_id' : room_id,
     'player_id' : player_id
   } 
}

```
Ready
```
Request
{
  'message' : 'ready',
   'data': {
     'player_id' : player_id,
     'room_id' : room_id
    }
}
```


```

Game List

```
Request
{
  'message' : 'gameList',
}
Response
{
  'message' : 'gameList',
  'data' : {
    "game_list": [{"description": description,
                   "version": version,
                   "name": game_name,
                   "author": author_name}]   
     }
}
```