1st connection
{
 'message' : 'connectToServer'
}

Join to game
{
 'message' : 'connectToRoom',
 'room_id' : room_id,
 'name' : name
}

Json samples:

{
 'message' : 'rooms',
 'rooms' : [game_id, author_id, actual_players, max_players]
}
