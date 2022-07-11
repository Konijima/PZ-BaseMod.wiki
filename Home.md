# Getting Started

Edit the mod config file at `lua/shared/MyModName/Config.lua`
1) Change the `ModName`.
2) Change the `ModInfo` with your own.
3) Define the Global ModData needed for your mod.
4) Add custom events into the `ClientEvents` and `ServerEvents` tables.
>*If you need to, add new fields to the config object and access it using `Client.Config.MyField` and `Server.Config.MyField`.*
