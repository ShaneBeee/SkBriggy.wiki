So you want to register a new command? Well that's simple.

# COMMAND STRUCTURE:
Let's first look at the syntax:
```vb
brig command /commandName <argType> [<argName:argType>]:
```
`commandName` = What your command will be.   

`argType` = The type of arg to use. See a list of [**Brig Argument Types**](https://github.com/ShaneBeee/SkBriggy/wiki/Brig-Argument-Type)           
. While some of these may match Skript types, Skript types are not accepted here, only Brig Argument types are available.         

`argName` = The name of the arg.    
This is used to create a local variable for the argument to be used in the command trigger.      
If this isn't set, the name will default to the name of the arg type.   

`[]` = Just like Skript, wrapping the arg with brackets makes it optional.    
**NOTE:** Currently there are no arg defaults at the moment.

Let's try a quick example:
```hs
brig command /move <player> <location>:
```

# ARGUMENTS:
Brig command arguments act very similar to Skript. These ones do not take in Skript types, they take in special SkBriggy Brig Argument types.    
When an argument is created, such as `<player>`, a local variable is created that matches the name, like `{_player}`, which can be used in your trigger section.      
If the argument type is a list, such as `<players>`, the local variable will be a list variable, like `{_players::*}`.       
You can also give them your own names, `<bloop:player>` which would create the variable `{_bloop}`.    
If two names/argTypes match, a number will be appended in the local variable, ex:   
`<player> <player>` would create the variables `{_player}` and `{_player2}`

# ENTRIES:
Just like a Skript command, we have a few entries.   
`permission:` = Same as Skript, a string that represents the permission a player will be required to have to run this command.    
`description:` = A string that will show up to describe your command in the Minecraft `/help` command.       
`usage:` = The usage that will show up in the `/help` command.     
`aliases:` = A list of command aliases.       

## Example:
```hs
brig command /move <player> <location>:
  permission: myscript.move
  description: Teleport a player to another location
  usage: /move <player to move> <where to move to>
  aliases: push, frolic
```

# SECTIONS:
Just like a Skript command, we have a few sections to do stuff.     
`arguments:` = In this section you can register arguments (mostly useless as you can do this in the command itself, but useful for custom string args with suggestions, see `Register Argument` effect).    
`trigger:` = Just like Skript, this is where your code will run.

## Examples:
```hs
brig command /move <player> <location>:
  permission: myscript.move
  description: Teleport a player to another location
  trigger:
    teleport {_player} to {_location}
```
```hs
brig command /leban:
	arguments:
		register player arg "player"
		register int arg "time"
		register string arg "span" using "minutes", "hours" and "days"
		register text arg "reason"
	trigger:
		set {_timespan} to "%{_time}% %{_span}%" parsed as time span
		ban {_player} due to {_reason} for {_timespan}
		kick {_player} due to {_reason}
```

And that's it... it's that easy!