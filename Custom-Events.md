Add the **Custom Events** you want to create into your config file.
```lua
ClientEvents = {
    "MyCustomClientEvent",
    "OnPlayerJumpCompleted",
    "OnPlayerPunchGround",
},

ServerEvents = {
    "MyCustomServerEvent",
    "OnPlayerDied",
},
```
>*All custom events are internally prefixed with your **ModName** to prevent conflict between mods.*

<br>

## AddEvent

Add a callback to a **Custom Event** to be executed when the event is triggered.

```lua
local function myCustomEventCallback(arg1, ...)
    Client.Log("My custom client event has been triggered!");
end
Client.AddEvent("OnMyCustomClientEvent", myCustomEventCallback);
```
```lua
local function myCustomEventCallback(arg1, arg2, arg3)
    Server.Log("My custom server event has been triggered!");
end
Server.AddEvent("OnMyCustomServerEvent", myCustomEventCallback);
```

<br>

## RemoveEvent

Remove a callback from a **Custom Event** to stop it from being executed when the event is triggered.

```lua
Client.RemoveEvent("OnMyCustomClientEvent", myCustomEventCallback);
```
```lua
Server.RemoveEvent("OnMyCustomServerEvent", myCustomEventCallback);
```

<br>

## TriggerEvent

Trigger a **Custom Event** and pass any parameters that you need.

```lua
Client.TriggerEvent("OnMyCustomClientEvent", "param1", "param2", "param3");
```
```lua
Server.TriggerEvent("OnMyCustomServerEvent", "param1", "param2", "param3", "param4", "param5", "param6", "param7", "param8");
```

> The game engine limits us to a maximum of 8 parameters.