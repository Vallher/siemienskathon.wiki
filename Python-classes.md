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

Example game: Games/demo/game.py
```
#init game
def __init__(self, Player players)

def addPlayer(self, Player player)

#description of data in other WikiPage
def doAction(self, Dictionary data)

#start game if all players are ready (checking no
def start(self)

#in this version is use as private, so if you want to change team numbers wait for new releases
def prepareTeams(self, teamNumber = 2)

#just prepare the players for game (random values)
def preparePlayers(self)

#move value to weight (weight is reference)
def moveValueToWeight(self, Player player, value, list &weight)

#move value from weight (weight is reference)
def moveValueFromWeight(self, Player player, value, list &weight)

#set proposition of exchange
def setProposition(self, Player playerFrom, Player playerTo, value)

#remove proposition of exchange
def removeProposition(self, Player playerFrom, Player playerTo)

#randomize values by super algorithm (summary is sum of values)
def randomizeValues(self,summary)

#check if game can be finished
def checkWinStatement(self):

#just get player from self.players by id
def getPlayerById(self, id_):

#get info of player to change mind
def getPlayerUpdate(self, Player player):
```

