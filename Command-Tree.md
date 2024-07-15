A command tree is just like any other command, but comes with an easier way to handle arguments.     
Arguments can be registered within a command tree as well as within other arguments.      
Each argument can have more arguments and their own triggers. 

## Registering a Command Tree:
### Syntax:
`brig[(gy|adier)] command[ ]tree /<.+>:`

### Example:
```applescript
brig command tree /leban:
```

### Entries:
- `permission` = Just like Skript, the permission the player will require for this command.
- `description` = Just like Skript, this is a string that will be used in the help command.
- `usages` = This is the usage which is shown in the specific `/help <command>` page. Separate multiple usages by comma.
- `aliases` = Aliases for this command.

### Sections:
Both of these are optional, but you will require one or the other.
- `register arg` = Register another subcommand within this one. Supports multiple. [Optional]
- `trigger` = Like any other command, this is what will execute when the command is run. [Optional]

## Registering an Arg/SubCommand:
### Entries:
- `permission` = Each subcommand can have its own permission.

### Sections:
Just like the command tree, arguments and triggers are optional, but you will require one or the other.
- `suggestions` = You can apply suggestions (with tooltips) to a subcommand. See `apply suggestion` effect, and examples. [Optional]
- `register arg` = Register another subcommand within this one. Supports multiple. [Optional]
- `trigger` = Like any other command, this is what will execute when the command is run. [Optional]