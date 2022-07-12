Edit or add new utility functions into:
```
lua/shared/MyModName/Utils.lua
```

## How to use the Utils
Import the Utils:
```lua
local Utils = require 'MyModName/Utils'
```
Or use the **Client** & **Server** object:
```lua
Client.Utils
Server.Utils
```

## Methods

Check if the script is running in SinglePlayer.
```lua
IsSinglePlayer()
```
Check if the current client is admin or debug mode enabled.
```lua
IsClientAdminOrDebug()
```
Check if a mod is activated.
```lua
IsModActive(modName)
```
Get a player object from a username *(function work on both client and server)*
```lua
GetPlayerFromUsername(username)
```
Write a string to a file.
```lua
WriteFile(filename, str)
```
Read a file and return the content as a string.
```lua
ReadFile(filename)
```
Write a table to a file as a json string.
```lua
WriteTable(filename, tbl)
```
Read a json string from a file and return a table.
```lua
ReadTable(filename)
```
Convert a table to json string.
```lua
TableToJson(data)
```
Convert a json string to table.
```lua
JsonToTable(str)
```