So you want to register a new command? Well that's simple.

# COMMAND STRUCTURE:
Let's first look at the syntax:
```vb
brig command /commandName <argType> [<argName:argType>]:
```
`commandName` = What your command will be.   
`argType` = The type of arg to use. (see HERE). While some of these may match Skript types, Skript types are not accepted here, only Brig Argument types are available. Note: Spaces currently not supported (will error).   
`argName` = The name of the arg. This is used to create a local variable for the argument to be used in the command trigger. If this isn't set, the name will default to the name of the arg type.   
`[]` = Just like Skript, wrapping the arg with brackets makes it optional.    
**NOTE:** Currently there are no arg defaults at the moment.

Let's try a quick example:
```hs
brig command /move <player> <location>:
```

# ENTRIES:
Just like a Skript command, we have a few entries.   
`permission:` = Same as Skript, a string that represents the permission a player will be required to have to run this command.    
`description:` = A string that will show up to describe your command in the Minecraft `/help` command.

## Example:
```hs
brig command /move <player> <location>:
  permission: myscript.move
  description: Teleport a player to another location
```

# SECTIONS:
Just like a Skript command, we have a few sections to do stuff.     
`arguments:` = In this section you can register arguments (mostly useless as you can do this in the command itself, but useful for custom string args with suggestions, see `Register Argument` effect).    
`trigger:` = Just like Skript, this is where your code will run.

### Examples:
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