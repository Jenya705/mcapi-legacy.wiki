# Player

Player object represents **online** player, inherits from offline player and command sender 

## Fields

| Field name | Field description |
|------------|-------------------|
| uuid       | Player unique id  |
| type       | Player type       |
| location   | Player location   |
| name       | Player name       |

## Methods

| Method name          | Method description              |
|----------------------|---------------------------------|
| sendMessage(message) | Sends message to a player       |
| kick(reason)         | Kicks a player                  |
| ban(reason)          | Bans a player                   |
| hasPermission(name)  | Checks if player has permission |