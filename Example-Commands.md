Here are some simple examples

# Ban Command
```hs
brig command /leban:
	arguments:
		register player arg "player"
		register int arg "time"
		register string arg "span" using "minutes", "hours" and "days"
		register greedy string arg "reason" using "cheating", "harassment", "racism", "bad language" and "<type your own>"
	trigger:
		set {_timespan} to "%{_time}% %{_span}%" parsed as time span
		set {_reason} to "&c%{_reason}%"
		ban {_player} due to {_reason} for {_timespan}
		kick {_player} due to {_reason}
		send "&7[&bBan&7] &eYou banned &b%{_player}% &efor &b%{_timespan}% &edue to &f""%{_reason}%&f"""
```
### Usage:
`/leban ShaneBee 10 days "you were super bad today"`

# Teleport Command
```hs
brig command /letp <player> <location>:
	trigger:
		teleport {_player} to {_location}
```
### Usage:
`/letp ShaneBee ~ ~20 ~`    
`/letp ShaneBee 1 100 1`

# Item Command
```hs
brig command /i <item> [<amount:int>]:
	permission: customcommands.items.give
	trigger:
		set {_amount} to 1 if {_amount} is not set
		give {_amount} of {_item} to player
```
### Usage:
`/i minecraft:diamond_sword{Damage:500}`     
`/i diamond 100`      
`/i minecraft:oak_stairs 64` 