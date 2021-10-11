## Get player
*GET /player/{id}*

Returns a [player](https://github.com/Jenya705/mcapi/wiki/Player) object with a given [id](https://github.com/Jenya705/mcapi/wiki/Player#player-id)

## Get player location
*GET /player/{id}/location*

Returns a [player](https://github.com/Jenya705/mcapi/wiki/Player) [location](https://github.com/Jenya705/mcapi/wiki/Location) object with a given [id](https://github.com/Jenya705/mcapi/wiki/Player#player-id)

## Send message
*POST /player/{selector}/send*

Sends a message to [players](https://github.com/Jenya705/mcapi/wiki/Player) found by a [selector](https://github.com/Jenya705/mcapi/wiki/Player#player-selector)

## Ban player
*PUT /player/{selector}/ban*

Bans and kicks [players](https://github.com/Jenya705/mcapi/wiki/Player) found by a [selector](https://github.com/Jenya705/mcapi/wiki/Player#player-selector)

## Kick player
*DELETE /player/{selector}/kick*

Kicks [players](https://github.com/Jenya705/mcapi/wiki/Player) found by a [selector](https://github.com/Jenya705/mcapi/wiki/Player#player-selector)

## Get player permission
*GET /player/{id}/permission/{permission}*

Returns a [players](https://github.com/Jenya705/mcapi/wiki/Player) permission with given [player id](https://github.com/Jenya705/mcapi/wiki/Player#player-id) and given permission name

## Get bot links
*GET /bot/{selector}/linked*

Returns a [bot links](https://github.com/Jenya705/mcapi/wiki/Player-list) with given selector

## Get bot global permission
*GET /bot/{selector}/permission/{permission}*

Returns a bot [global permission](https://github.com/Jenya705/mcapi/wiki/Permission#global-permission) with given selector and given permission name

## Get bot target permission
*GET /bot/{selector}/permission/{permission}/{target}*

Returns a bot [target permission](https://github.com/Jenya705/mcapi/wiki/Permission#target-permission) with given selector, given permission name and given target

## Create command
*POST /command*

Creates command

## Delete command
*Delete /command/{path}*

Deletes command with given command path

## Request linking
*POST /player/{id}/link*

Requests a link with player with given id

## Get offline player
*GET /offline/{id}*

Returns a [offline player](https://github.com/Jenya705/mcapi/wiki/Offline-player) with given [id](https://github.com/Jenya705/mcapi/wiki/Offline-player#offline-player-id)

## Ban offline player
*PUT /offline/{selector}/ban*

Bans and kicks (if online) [offline players](https://github.com/Jenya705/mcapi/wiki/Offline-player) found by given [selector](https://github.com/Jenya705/mcapi/wiki/Offline-player#offline-player-selector)







