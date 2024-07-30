# Info
All messages in chat or titles, etc... are supported with & colors, HEX (&#) colors and PlaceholderAPI.

# Tags
## [MESSAGE]
Send a message to the player

Example:
```
- "[MESSAGE] &aThis a test &#c03afem&#af31fae&#9e28f5s&#8e1ff1s&#7d15eda&#6c0ce8g&#5b03e4e for %player_name%" 
```

## [TITLE]
Send a title and subtitle to the player

Example:
```
- "[TITLE] Title:subtitle"
```

## [PLAYER_COMMAND]
Execute a command as a player

Example:
```
- "[PLAYER_COMMAND] warp survival"
```

## [CONSOLE_COMMAND]
Execute a command as a console

Example:
```
- "[CONSOLE_COMMAND] kill {player}"
```

## [SOUND]
Plays a sound when executing the command

Example:
```
- "[SOUND] AMBIENT_CRIMSON_FOREST_MOOD"
```

## [PARTICLE]
Executes a particle at the player's coordinates when executing the command

Example:
```
- "[PARTICLE] CHERRY_LEAVES"
```

## [TELEPORT]
Teleports the player to a specific coordinate when executing the command

Example:
```
- "[TELEPORT] world;54;70;23"
```

## [ACTION_BAR]
Displays an action bar when executing the command

Example:
```
- "[ACTION_BAR] &bThis a test action bar!"
```

## [INVENTORY]
Interacts with the player's inventory

ADD - Add an item to the player's inventory

REMOVE - Removes an item from player's inventory

CHANGE- Checks to see if he has the first item and if he does, removes it and gives him the second item

Example:
```
- "[INVENTORY] ADD DIRT 1"
- "[INVENTORY] REMOVE APPLE 1"
- "[INVENTORY] CHANGE DIRT 1 GRASS_BLOCK 1"
```

## [POTION_EFFECT]
Interacts with player's potion effects (add/remove)

Example:
```
- "[POTION_EFFECT] ADD SPEED:240:2"
```
(240 = time in seconds | 2 = effect level)

## [BUNGEECORD]
Moves a server from the bungeecord to the player when executing a command

Example:
```
- "[BUNGEECORD] lobby"
```

## [CLICK_ACTION]
Send a message with action on click (Text Component)

Example:
```
- "[CLICK_ACTION] OPEN https://tect.host/ | Click here to go to tect.host
- "[CLICK_ACTION] EXECUTE /msg %player% This is a test MSG from TChat by Tect.host | Click here to execute a test command
- "[CLICK_ACTION] SUGGEST /spawn | Click here to get a suggested command
```

## Conditionals
[Click here](https://github.com/TectHost/TChat/wiki/Custom-Commands-Conditionals#comparators)