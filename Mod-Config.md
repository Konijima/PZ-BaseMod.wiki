Your mod config must contains these fields:

```lua
ModName         --- String, your mod ID, preferably don't use spaces into a mod ID.

ModVersion      --- String, yThe version of your mod for logging purpose.

ModInfo         --- KeyPair Table, your mod Meta data to be printed when the mod is loaded.

ClientModData   --- KeyPair table, GlobalModData names to create on the client.

ServerModData   --- Array table, GlobalModData name to create on the server.

ClientEvents    --- Array table, Custom Event names to create on the client.

ServerEvents    --- Array table, Custom Event names to create on the server.
```
