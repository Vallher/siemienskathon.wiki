Help on module Player:
```
NAME
    Player

FILE
    Player.py

CLASSES
    __builtin__.object
        Player
    
    class Player(__builtin__.object)
     |  Methods defined here:
     |  
     |  __init__(self, socket, nick)
     |  
     |  addToRoom(self, room)
     |  
     |  removeFromRoom(self)
     |  
     |  setNick(self, nick)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
```

class Game
```
#initialize game
def __init__(self):

#start game
def start(self)

#destroy game (unused)
def destroy(self)

#load game data from json
def load(self)

#get array of games from directory /Games/
@staticmethod
def getGamesArray()
return: [{
  data from /Games/<game_name>/game.json
}, ..]
```

Help on module Demo:
```
NAME
    Demo

CLASSES
    Game.Game(builtins.object)
        Demo
    
    class Demo(Game.Game)
     |  Method resolution order:
     |      Demo
     |      Game.Game
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, players)
     |  
     |  destroy(self)
     |  
     |  start(self)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Game.Game:
     |  
     |  load(self)
     |  
     |  ----------------------------------------------------------------------
     |  Static methods inherited from Game.Game:
     |  
     |  getGamesArray()
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Game.Game:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
```

