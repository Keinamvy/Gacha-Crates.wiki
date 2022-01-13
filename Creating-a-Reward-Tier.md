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
See Creating an Item to learn the item syntax.

### Color
The color settings determine the color of the in-game particle animations for PHYSICAL type crates  
Any RGB values are accepted (0-255) for each section. I recommend [Google's Color Picker](https://g.co/kgs/BwbAP6) for this. Just find a color you like and copy the RGB values at the bottom. 