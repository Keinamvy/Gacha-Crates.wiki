![](https://i.imgur.com/C8bVPZA.png)
# Introduction
Rewards are what gets generated whenever a player pulls from a crate. They contain information about any potential rewards (items/commands), the chance of dropping, and the item that gets displayed in GUIs to represent the reward.

# Example Rewards
```
Masters-Weaponset:
   Display-Item: "diamond_sword 1 sharpness:5 fire_aspect:2 unbreaking:3 looting:3 name:&eMaster's_Weaponset lore:&7Contains_1x_Master's_Sword|&7aand 1x Master's_Axe|&7&o50.00%_Chance"  
   Chance: 50  
   Items:  
     - "diamond_sword 1 sharpness:5 fire_aspect:2 unbreaking:3 looting:3 name:&e&lMaster's_Blade"
     - "diamond_axe 1 efficiency:5 sharpness:5 fire_aspect:2 unbreaking:3 looting:3 name:&e&lMaster's_Axe"
```
A reward that only contains items and has a 50% chance of dropping  
```
Spawner-Pack:
  Display-Item: "spawner 1 name:&eSpawner_Pack lore:&7Contains_1x_IG_Spawner_1x_Enderman_Spawner|&7|&7&o33.34%_Chance"
    Chance: 33.34
    Commands:
      - "spawner give %player% iron_golem 1"
      - "spawner give %player% enderman 1"
```
A reward that only contains commands and has a 33.34% chance of dropping
```
Small-Riches:
  Display-Item: "diamond 1 name:&bSmall_Riches lore:&7Contains_$10,000_and_16_diamonds|&7|&7&o60.00%_Chance"
    Chance: 60
    Commands:
      - "eco give %player% 10000"
    Items:
      - "diamond 16"
```
A reward that contains items and commands, and has a 60% chance of dropping