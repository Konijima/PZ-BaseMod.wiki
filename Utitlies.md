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
```lua
IsSinglePlayer()
IsClientAdminOrDebug()
IsModActive(modName)
GetPlayerFromUsername(username)
WriteFile(filename, str)
ReadFile(filename)
WriteTable(filename, tbl)
ReadTable(filename)
TableToJson(data)
JsonToTable(str)
```