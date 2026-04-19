Here is a list of different argument options for Brig Commands.

# NUMBERS:
### Integer:
Pattern: `int[eger]`
- Represents an integer argument.      
When using in the register arg effect, `with %objects%` will actually be used as min/max values.     
ex: `register int arg "blah" using 1 and 100`    
1 being the min amount and 100 being the max amount.

### Long:
Pattern: `long`
- Represents a long argument.      
When using in the register arg effect, `with %objects%` will actually be used as min/max values.     
ex: `register long arg "blah" using 1 and 100`    
1 being the min amount and 100 being the max amount.

### Integer Range:
Pattern: `int[eger][ ]range`    
- Represents a range of integers, typed as `1..10`.    
This will return a special IntRange object, which SkBriggy has an expression to get the high/low of the range.    

### Float:
Pattern: `float`
- Represents a float argument.      
When using in the register arg effect, `with %objects%` will actually be used as min/max values.     
ex: `register float arg "blah" using 1 and 2`    
1 being the min amount and 2 being the max amount.

### Double:      
Pattern: `double`
- Represents a double argument.      
When using in the register arg effect, `with %objects%` will actually be used as min/max values.     
ex: `register double arg "blah" using 1 and 5`    
1 being the min amount and 5 being the max amount. 

# MINECRAFT:      
### Angle:
Pattern: `angle`
- Represents a yaw angle, measured in degrees with float number. -180.0 for due north, -90.0 for due east, 0.0 for due south, 90.0 for due west, to 179.9 for just west of due north, before wrapping back around to -180.0. Tilde(~) notation can be used to specify a rotation relative to the executor's yaw angle.
- Returns as a number (float).

### Biome:
Pattern: `biome`         
- Represents a biome that is registered to the server. This will return as a biome object.  

### Biome Key:
Pattern: `biome[ ]key`
- Represents a biome that is registered to the server. This will return as a [**NamespacedKey**](https://github.com/ShaneBeee/SkBriggy/wiki/Brig-Argument-Type#namespacedkey)

### Block POS:
Pattern: `block[ ]pos`
- Represents the pos of a block. Similar to the location argument, but using integers instead of doubles.     
This will return a Location which can be used in Skript.     
See [**McWiki**](https://minecraft.wiki/w/Argument_types#block_pos) for more details.

### BlockState:
Pattern: `block[[ ](state|data)]`     
- Represents a block state in Minecraft. Typed like `minecraft:oak_stairs[facing=east,waterlogged=false]`.      
This will return a BlockData which can be used in Skript.    
See [**McWiki**](https://minecraft.wiki/w/Argument_types#minecraft:block_state) for a more detailed description of what you can do.

### Block Predicate:
Pattern: `block[ ]predicate`
- Represents a predicate object which can be used to filter blocks.     
This will return a Predicate object which can be used with SkBriggy's predicate expression and condition.    
See [**McWiki**](https://minecraft.wiki/w/Argument_types#minecraft:block_predicate) for a more detailed description of what you can do.

### Command:
Pattern: `command`     
- Represents a command. This allows users to enter the name and arguments of any other command as an argument to this command.    

### Component:
Pattern: `component`    
- Represents a json component. If running SkBee will return as a text component otherwise will return as a string.      
See [**McWiki**](https://minecraft.wiki/w/Argument_types#minecraft:component) for more details.

### Dimension:
Pattern: `dimension`
- Represents a dimension in Minecraft (referred to as a World in Bukkit).      
Same as the [world](https://github.com/ShaneBeee/SkBriggy/wiki/Brig-Argument-Type#world) arg type, but will use Minecraft namespaces in suggestions.

### Enchantment:
Pattern: `enchant[ment]`   
- Represents an enchantment in Minecraft.

### Entity Type:
Pattern: `entity[ ]type`     
- Represents a type of entity in Minecraft. (Skript doesn't support this but SkBee does as [Minecraft Entity Type](https://skripthub.net/docs/?id=11377))   

### Game Mode:
Pattern: `game[ ]mode`   
- Represents a [game mode](https://docs.skriptlang.org/classes.html?search=#gamemode) for a player.     

### ItemStack:
Pattern: `item[stack]`     
- Represents an ItemStack which also supports NBT, just like Minecraft's give command.    
Typed as `minecraft:diamond_sword{Damage:500}`.       
If you want to not have the NBT available, see [**ItemType**](#itemtype)

### ItemStack Predicate:
Pattern: `item[[ ]stack][ ]predicate`
- Represents a predicate object which can be used to filter items.     
This will return a Predicate object which can be used with SkBriggy's predicate expression and condition.    
See [**McWiki**](https://minecraft.wiki/w/Argument_types#minecraft:item_predicate) for a more detailed description of what you can do.
    
### LootTable:
Pattern: `loot[ ]table`   
- Represents a LootTable.

### Message:
Pattern: `message`
- Represents a text argument that also supports entity selectors.       
See [**McWiki**](https://minecraft.wiki/w/Argument_types#minecraft:message) for more details

### NBT:
Pattern: `nbt`
- Represents an NBT string.      
If you have SkBee with NBT enabled, this will return as an NBT Compound, otherwise as a string.
      
### Objective:
Pattern: `objective`         
- Represents an objective in a scoreboard. Do note this is referring to a vanilla scoreboard, not something like SkBee's FastBoards.  

### Particle:
Pattern: `particle`         
- Represents a particle. This will return as an object called [**ParticleData**](https://skripthub.net/docs/?id=9799).    
You can retrieve the data type and particle from this, see docs for [**ParticleData - Data Type**](https://skripthub.net/docs/?id=9797) and [**ParticleData - Particle**](https://skripthub.net/docs/?id=9798)

### PotionEffectType:
Pattern: `potion[ ]effect[ type]`
- Represents a potion effect type.   
Not to be confused with potion effect.   
See [Potion Effect Type](https://docs.skriptlang.org/classes.html#potioneffecttype) on Skript's docs for more details.  

### Recipe:
Pattern: `recipe`       
- Represents a recipe. If you have an addon (such as SkBee) which supports NamespacedKeys it will return as a NamespacedKey otherwise it will return as a string.      

### Rotation:
Pattern: `rotation`
- Represents a rotation as a yaw/pitch. Will return as a Location object which you can therefore get the yaw/pitch from.

### Sound:
Pattern: `sound`         
- Represents a sound, returned as a string.      

### Team:
Pattern: `team`      
- Represents a Minecraft team. If you have an addon (such as SkBee) that has the Team type registered this will return as a team object, otherwise it will return as the name of the team.    
   
### Time:
Pattern: `time`         
- Represents a Minecraft world time. Ex `1d` would be 1 minecraft day or 24000 ticks.  
- This will return as an integer (so `1d` would return as `24000`).

### World:
Pattern: `world`
- Represents a world. Similar to the [dimension](https://github.com/ShaneBeee/SkBriggy/wiki/Brig-Argument-Type#dimension) arg type but using Bukkit world names not Minecraft namespaces for suggestions.

# ENTITY:
### Entity:
Pattern: `entity`        
- Represents a SINGLE entity, which supports Minecraft's command selectors.      
 
### Entities:
Pattern: `entities`    
- Represents a LIST of entities, which supports Minecraft's command selectors.      

### Player:
Pattern: `player`    
- Represents a SINGLE player, which supports Minecraft's command selectors.      
      
### Players:
Pattern: `players`  
- Represents a LIST of players, which supports Minecraft's command selectors.      
       
### OfflinePlayer:
Pattern: `offline[ ]player`
- Represents an offline player, which supports Minecraft's command selectors. 

# BUKKIT:
### Location:
Pattern: `loc[ation]`
- Represents a location.       
If no world is included it will default to the world of the executor of the command. 
    
### Location 2D:
Pattern: `loc[ation][ ]2d`         
- Represents a location with just the x/z coordinates.        
The y coord will default to 0.       
If no world is included it will default to the world of the executor of the command.     

### NamespacedKey:
Pattern: `(namespacedkey|mckey)`    
- Represents a Minecraft ResourceLocation/Identifier, commonly known as NamespacedKey in Bukkit.   
If you have an addon (such as SkBee) which supports NamespacedKeys it will return as such otherwise it will return as a string.    
     
# SKRIPT:
### EntityData:
Pattern: `entity[ ]data`
- Represents a Skript EntityData. Similar to a Minecraft EntityType but using Skript's custom class.

### ItemType:
Pattern: `item[ ]type`     
- Represents a Skript ItemType. Similar to a Minecraft ItemStack but without the "minecraft:" namespace and without NBT. 

### Skriptcolor:
Pattern: `skript[ ]color`
- Represents a color in Skript.  

### Timespan:
Pattern: `time[ ]span`
- Represents a [Timespan](https://docs.skriptlang.org/classes.html?search=#timespan) in Skript.  
- Supports `forever` (as an infinity timespan).
- Suggestions will show different timespan periods.
- Supports things like `10t`, `10ticks`, `10d`, `10days`, etc.

# OTHER:
### Boolean:
Pattern: `boolean`
- Represents a true/false boolean.

### String: 
Pattern: `string`      
- Represents a single word. These words can only contain alphanumeric characters (A-Z, a-z and 0-9), and the underscore character.

### Literal:
Pattern: `lit[eral]`
- Represents a literal string. This is the same as a string arg, but player's will not be able to enter words that aren't in the suggestions.
- You're going to definitely want to use the `using %strings%` part of the pattern to identify your literal strings.
- This argument does not support using the register arg section (you will need to use as an effect)

### Text:
Pattern: `text`         
- Represents a string. These can be single words, like the `string` argument, or have additional characters (e.g. spaces, symbols) if surrounded by quotes. To type quotation marks, you can use `\"` to escape these special characters.     

### GreedyString:
Pattern: `greedy[ ]string`
- Represents a string of text. This operates just like the text argument does but without the need of quotes.      
**NOTE:** This argument type can ONLY BE LAST. You can't put other args after it.       
`brig command /test <int> <greedystring>:` 👍       
`brig command /test <greedystring> <int>:` 👎        