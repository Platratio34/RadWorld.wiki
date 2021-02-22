The `/rads` command has 3 options for it's first parameter.  
# /rads player  
> `/rads player <add|remove|level|set|enabled> [player] {args}`  
>> `[player]` is replaced with the player who is being effected.  
## Add player  
> `/rads player add [player]`  
> Used to add a player to the plugin causing it to track that player.  
## Remove player  
> `/rads player remove [player]  
> Removes a player from being tracked by the plugin.  
## Show level  
> `/rads player level [player]`  
> Displays in chat the current exposure and cumulative exposure of player `[player]`.  
## Set exposure  
> `/rads player set [player] [level]`  
> Sets player `[player]`'s cumulative exposure to `[level]`.  
## Accumulation enabled  
> `/rads player enabled [player] <true|false>`  
> Sets if the player `[player]` will accumulate exposure.  
  
  
# /rads global  
> `/rads global <damage|recovery|radMultip|armorProt> [value]`  
## Deal damage  
> `/rads global damage <true|false>`  
> Sets if damage is to be dealt to players.  
## Recovery rate  
> `/rads global recovery [rate]`  
> Sets the recovery rate to `[rate]` rads per second.  
> `[rate]` should be greater that 0, and less than the `[maximum penetration distance]^2 * 2`  
## Radiation multiplier  
> `/rads global radMultip [multip]`  
> Sets the radiation exposure multiplier to `[multip]`.  
> `[multip]` must be greater than 0, and should be less than the maximum penetration distance.  
## Armor Protection  
> `/rads global armorProt [prot]`  
> Sets the armor protection to `[prot]`.  
> `[prot]` must be in the range 0-1.  
> `[prot]` represents the percentage of radiation exposure blocked.  
  
  
# /rads disable  
> `/rads disable <true|dalse>`  
> Sets if the plugin should be inactive  
  
# /rads version  
> `/rads version`  
> Shows the version of the plugin  
  
***
As of version 0.2.1