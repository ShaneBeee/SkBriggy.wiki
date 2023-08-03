Here is a list of different argument options for Brig Commands.

## NUMBERS:
### Integer:
Pattern: `int[eger]`         

### Integer Range:
Pattern: `int[eger][ ]range`    
- Represents a range of integers, typed as `1..10`.    
This will return a special IntRange object, which SkBriggy has an expression to get the high/low of the range.    

### Float:
Pattern: `float`

### Double:      
Pattern: `double`   

## MINECRAFT:      
### Biome:
Pattern: `biome`         
- Represents a biome that is register to the server.    
NOTE: While it may show custom biomes from data packs, Bukkit (and therefor Skript) will not recognize the custom biomes.    

### BlockState:
Pattern: `block[[ ](state|data)]`     
- Represents a block state in Minecraft. Typed like `minecraft:oak_stairs[facing=east,waterlogged=false]`.      
This will return a BlockData which can be used in Skript.    

### Command:
Pattern: `command`     
- Represents a command. This allows users to enter the name and arguments of any other command as an argument to this command.    

### Component:
Pattern: `component`    
- Represents a json component. If running SkBee will return as a text component otherwise will return as a string.

### Dimension:
Pattern: `dimension`
- Represents a dimension in Minecraft (referred to as a World in Bukkit).      
Same as a world but will use Minecraft namespaces.

### Enchantment:
Pattern: `enchant[ment]`   

### EntityType:
Pattern: `entitytype`     
- Represents a type of entity in Minecraft. Will return as a Skript EntityData (which is basically entity type in Skript)     

### ItemStack:
Pattern: `item[stack]`     
- Represents an ItemStack which also supports NBT, just like Minecraft's give command.    
Typed as `minecraft:diamond_sword{Damage:500}`.       
If you want to not have the NBT available, see [**ItemType**]()
    
Type: `loottable` Pattern: `loot[ ]table`         
Type: `objective` Pattern: `objective`         
Type: `particle` Pattern: `particle`         
Type: `potioneffect` Pattern: `potion[ ]effect[ type]`         
Type: `recipe` Pattern: `recipe`       
- Represents a recipe. If you have an addon (such as SkBee) which supports NamespacedKeys it will return as a NamespacedKey otherwise it will return as a string.      

Type: `sound` Pattern: `sound`         
- Represents a sound, returned as a string.      

Type: `team` Pattern: `team`      
- Represents a Minecraft team. If you have an addon (such as SkBee) that has the Team type registered this will return as a team object, otherwise it will return as the name of the team.    
   
Type: `time` Pattern: `time`         
- Represents a Minecraft world time. Ex `1d` would be 1 minecraft day or 24000 ticks.      

Type: `world` Pattern: `world`     

Type: `entity` Pattern: `entity`        
- Represents a SINGLE entity, which supports Minecraft's command selectors.      
 
Type: `entities` Pattern: `entities`    
- Represents a list of entities, which supports Minecraft's command selectors.      

Type: `player` Pattern: `player`    
- Represents a SINGLE player, which supports Minecraft's command selectors.      
      
Type: `players` Pattern: `players`  
- Represents a list of players, which supports Minecraft's command selectors.      
       
Type: `offlineplayer` Pattern: `offline[ ]player`         
Type: `location` Pattern: `loc[ation]`         
Type: `location 2d` Pattern: `loc[ation][ ]2d`         
- Represents a location with just the x/z coordinates. The y coord will default to 0.      

Type: `namespaced key` Pattern: `(namespacedkey|mckey)`    
- Represents a Minecraft Resource Location, commonly known as NamespacedKey in Bukkit. If you have an addon (such as SkBee) which supports NamespacedKeys it will return as such otherwise it will return as a string.    
     
## SKRIPT:
### ItemType:
Pattern: `itemtype`     
- Represents a Skript ItemType. Similar to a Minecraft ItemStack but without the "minecraft:" namespace and without NBT.   

## OTHER:
Type: `boolean` Pattern: `boolean`         
Type: `text` Pattern: `text`         
- Represents a string. These can be single words, like the `string` argument, or have additional characters (e.g. spaces, symbols) if surrounded by quotes. To type quotation marks, you can use `\"` to escape these special characters.     

Type: `string` Pattern: `string`      
- Represents a single word. These words can only contain alphanumeric characters (A-Z, a-z and 0-9), and the underscore character.