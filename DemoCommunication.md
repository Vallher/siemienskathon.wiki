JSON object:
```
{
    action: "type of message",
    player: "id of player (must be get from server earlier)"
    value: "value for some actions"
    playerTo: "optional for some actions, id of player to make interact with"
}
```

action: "start"

if game is playable do nothing
else check if game is started
return object:

```
{
    "action": "updateStatus",
    "gameStatus": "playable",
    "playerData": playerData (description bottom v)
}
```

action: "moveValueToWeight"
move value to weight
need parameter object[weight] = (0|1)
return this same with object[sucess] = True


action: "moveValueFromWeight"
similar to: action "moveValueToWeight"

action: "setProposition"
move value to proposition field
required:

```
player
playerTo
value
```

action: "removeProposition"
required:

```
player
playerTo
```

---
response codes:

if game is ended:

```
{
   "gameStatus": "end",
   "action": "updateStatus",
   "winner": self.winner (now is team object, possibility crash)
}
```

update player status

```
{
    "action" : "update"
    "playerData" : playerData (description below v)
}
```

validate of (set|remove)Proposition

```
{
    "action": (set|remove)Proposition,
    "success": (True|False),
    "playerData: playerData
}
```

---

playerData (used javascript)

```
{
    "players": [{"name": Player.nick, "id": Player.id}, ...],
    "values": values list,
    "weight1": values list,
    "weight2": values list,
    "from": [{"id": Player.id, "value": value}, ...],
    "to": [{"id": Player.id, "value": value}, ...]
}
```

playerData (used Python)

```
player.data['dataGame'] = {
    "summary": int, 
    "propositions": {
        "from": {Player player: int, ...}, 
        "to": {Player player: int, ...}
    }, 
    "weight1": [list of values], 
    "weight2": [list of values],
    "count": int(count of weights),
    "values": list of values
}
```

