Connection
----------

Usage
=====
Object initialization:
```
var connection = new Connection(game, server_address, server_port);
```
To send message:
```
connection.sendMessage("message string");
```
To send Data
```
connection.sendData("message string", json_object_containing_data);
```