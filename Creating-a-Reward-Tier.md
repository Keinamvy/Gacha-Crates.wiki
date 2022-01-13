![](https://i.imgur.com/NmpRcxr.png)
# Introduction
Reward tiers are essential to the gacha-style crate mechanic, and as such they contain a lot of different settings not only tied to rewards and probability, but in game animations as well.  

# Pity System
Each reward tier has the option of enabling pity. When a reward tier has pity **enabled**, the plugin will count the number of rewards a player has received that hasn't been the specific reward tier. For example, say you have a crate with 3 reward tiers: A, B, C. A and B do not have pity enabled, but C does. If a player were to pull the A reward tier, B would not gain pity, but C would gain one pity to its tracker.  
If a player were to reach the set **pity-limit** for a reward tier, that pull is guaranteed to be said reward tier and the counter will be reset.  

# Chance
The chance setting changes how likely it is for a reward tier dropped. To ensure that the reward tier generation method works as intended, the chances of all reward tiers in a crate should equal to 100.  
If this is not the case, some tiers may never get pulled while others may have a much higher than intended drop rate. 

# Aesthetic Settings
### Display Item
The display item is the item that represents the reward tier in GUI menus.  
See [Creating an Item](https://github.com/Parse-exe/Gacha-Crates/wiki/Creating-an-Item) to learn the item syntax.

### Color
The color settings determine the color of the in-game particle animations for PHYSICAL type crates  
Any RGB values are accepted (0-255) for each section. I recommend [Google's Color Picker](https://g.co/kgs/BwbAP6) for this. Just find a color you like and copy the RGB values at the bottom. 

# Examples
```
A:
  Pity: false
  Pity-Limit: 0
  Chance: 60
  Display-Item: "yellow_stained_glass_pane name:&e&lA lore:&7Click_to_reveal_reward"
  Color:
    R: 219
    G: 227
    B: 145
  Rewards:
    Apple-Bunch:
      Display-Item: "apple 8"
      Chance: 60
      Items:
        - "apple 8"
    Apple-Bundle:
      Display-Item: "apple 16"
      Chance: 40
      Items:
        - "apple 16"
```
```
B:
  Pity: false
  Pity-Limit: 0
  Chance: 39
  Display-Item: "light_blue_stained_glass_pane name:&b&lB lore:&7Click_to_reveal_reward"
  Color:
    R: 145
    G: 224
    B: 227
  Rewards:
    Apple-Bundle:
      Display-Item: "apple 16"
      Chance: 60
      Items:
        - "apple 16"
    Bamboo-Bundle:
      Display-Item: "bamboo 32"
      Chance: 40
      Items:
        - "bamboo 32"
```
```
C:
  Pity: true
  Pity-Limit: 20
  Chance: 1
  Display-Item: "red_stained_glass_pane name:&c&lC lore:&7Click_to_reveal_reward"
  Color:
    R: 255
    G: 125
    B: 125
  Rewards:
    Diamond-Pouch:
      Display-Item: "diamond 32"
      Chance: 50
      Items:
        - "diamond 32"
    Small-Riches:
      Display-Item: "diamond 1 name:&bSmall_Riches lore:&7Contains_$10,000_and_16_diamonds|&7|&7&o60.00%_Chance"
      Chance: 50
      Commands:
        - "eco give %player% 10000"
      Items:
        - "diamond 16"
```