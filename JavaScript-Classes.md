Connection
==========

Usage
-----
Object initialization:
```
var connection = new Connection(game, server_address, server_port);
```
To send message:
```
connection.sendMessage("message string");
```
To send data:
```
connection.sendData("message string", json_object_containing_data);
```

GamePrototype
=============
Description
-----------
Interface object which all JavaScript games should implement.
Throws exception if child class doesn't implement obligatory method.

Subclassing
-----------

Function clone is implemented in GamePrototype.js 

```
var Game = function() {
    // something
};

Game.prototype = clone(GamePrototype.prototype);
```

