**Global ModData can be useful to store information into the World.**  
Both client and server can have their own Global ModData but clients can request that ModData to the server to get the latest version of it.

For example if you wanted to have a **Price List** synchronized between everybody you would create the same table on both client and server.
When the player connect it would request the latest snapshot of that table and using commands you would keep it up-to-date.
```lua
ClientModData = {
    PriceList = true, -- true mean we request to the server on connect
},

ServerModData = {
    "PriceList", -- server table names are just a string
},
```
>*To have a client and server GlobalModData table synchronized it must have the same name.*

Some Global ModData table don't need to be networked, they are only relevant to the server or to the client itself.
```lua
        ClientModData = {
LocalPlayer = false, -- false mean we do not request the server ever and is only available to this client
},
```

<br>

## Access Global ModData after it's initialized

The custom event `OnModDataInitialized` is an internal event you do not need to add it to your config. It is triggered after the GlobalModData is initialized.

**OnModDataInitialized on the client:**
```lua
local function onModDataInitialized()
    Client.Log( Client.Data.LocalPlayer ) --- Table is ready

    Client.Log( Client.Data.PriceList )   --- Is ready but not received yet
end
Client.AddEvent("OnModDataInitialized", onModDataInitialized);
```
>*Global ModData that request data to the server will not have received the data in `OnModDataInitialized` yet.*

**OnModDataInitialized on the server:**
```lua
local function onModDataInitialized()
    Server.Log( Server.Data.PriceList ) --- Table is ready
end
Server.AddEvent("OnModDataInitialized", onModDataInitialized);
```

>*Never set the GlobalModData table directly, eg: `Client.Data.LocalPlayer = {}` or it will not point to the ModData reference anymore.*

>*GlobalModData tables can be `array table` and or `key:value table` only.*

>*It is not recommended to save instance object into ModData, it cannot load it back properly.* 
