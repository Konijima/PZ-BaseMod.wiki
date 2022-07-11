# Commands

Communication between the client & server is done using commands.

## Sending Commands

Send a command from a **client** to the **server**
```lua
Client.SendCommand("MyCommand", {})
```

Send a command from the **server** to a **client**
```lua
Server.SendCommand("MyCommand", {}, targetPlayer)
```

Send a command from the **server** to **all clients**
```lua
Server.SendCommand("MyCommand", {})
```

<br>

## Receiving Commands

To make it easier to reload a specific command, each command handler is defined into its own file.

>*Check template commands **Ping** & **Pong** to see how it works.* 