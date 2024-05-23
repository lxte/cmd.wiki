This page will show you how to create plugins on Commando. Plugins are used as a way to add custom commands to Commando for you to use!

## Before we start
It is recommended for you to have at least a little bit of knowledge when it comes to `LuaU scripting`, or else this tutorial might be confusing.

## Finding the plugins folder
To access Commando's plugin folder (which will be where you put the lua files to make plugins work), you can find them in `workspace/Cmd/Plugins`
[workspace is refered to the exploit's workspace folder, it basically is the folder where scripts like Commando store file data]

## Scripting
Now that you have found the folder where the Plugins will be put in, now we will begin the scripting phase!
It's very easy to make a plugin here is an example;

### One alias plugin
```lua
Command.Add({
	Aliases = { "print" },
	Description = "prints what you input, into the console",
	Arguments = {
            { Name = "Input", Type = "String" }, -- types; String, Number, Bool, Player
        },
	Plugin = true,
	Task = function(Input)		
	     print(Input)
	end,
})

```

This plugin adds a command with the alias `print` meaning that if we run the following `;print hello world` it will run the command and give the `Input` argument the following string `hello world`.

You can also add multiple aliases, here's an example;

### Multi alias plugin
```lua
Command.Add({
	Aliases = { "command1", "command2" },
	Description = "lets you run this function in different aliases",
	Arguments = {},
	Plugin = true,
	Task = function()		
	     print("ran one of the aliases")
	end,
})

```

## Functions
Here is a list of functions that can be used in your plugins to make things easier;

### Player functions
- GetPlayer(string) - whatever input into the `string` will return a table full of players that have the following `string` in their username or display name
- Character(player) - returns the character of the following `player`
- GetRoot(Character) - returns the `HumanoidRootPart` of the `character`
- GetHumanoid(Character) - returns the `Humanoid` of the `character`
- GetTools(player) - returns a table which shows every tool the `player` has, checks equipped AND unequipped tools
- R6Check(player) - returns a bool value saying if the player's character rigtype is set to `R6`
- Chat(message) - sends a message in the chat
### Other
- SetNumber(number, minimum, maximum) - if `number` is a string, uses tonumber on it, if `number` is set to `nil or less than the minimum` will return the `minimum (default 0, if you havent set one)`, and if the number is over `maximum` will just return the `maximum value`
- StringToInstance(path) - returns an `instance` if theres one with the same path that's inputted, the `path` NEEDS to be a `string`