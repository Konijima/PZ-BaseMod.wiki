# BaseMod Concept

BaseMod Concept can be used as an example or template to structure a Project Zomboid LUA mod. It show how to use the famous `require` function to define load order of your scripts.

## What does it do?
- Offer a base to quick start a new project.
- Quickly define Custom Events from your config file.
- Quickly define global ModData and easily access it anywhere.
- Handling of receiving Global ModData is already done for you.
- Offer a clean & easy way to structure your project as it grow bigger.

## Getting Started

Edit the mod config file at `lua/shared/MyModName/Config.lua`
1) Change the `ModName`.
2) Change the `ModInfo` with your own.
3) Define the Global ModData needed for your mod.
4) Add custom events into the `ClientEvents` and `ServerEvents` tables.
>*If you need to, add new fields to the config object and access it using `Client.Config.MyField` and `Server.Config.MyField`.*
