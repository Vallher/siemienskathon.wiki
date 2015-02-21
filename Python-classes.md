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

Help on module Game:
```
NAME
    Game

CLASSES
    builtins.object
        Game
    
    class Game(builtins.object)
     |  Methods defined here:
     |  
     |  __init__(self)
     |  
     |  destroy(self)
     |  
     |  load(self)
     |  
     |  start(self)
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  getGamesArray()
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

