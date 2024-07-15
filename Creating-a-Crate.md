![](https://i.imgur.com/C8bVPZA.png)
# Introduction
Creating a crate is a very simple yet versatile process. There are only two things that matter when it comes to crate configuration.  
First, the animation type. This determines the process that players go through in opening said crate. Look below for examples of animation types.  
The other thing is the reward tier section. This section contains all information about reward tiers including their probability, pity, and rewards.  
There is also the UUID. Don't bother with this, if a UUID is not found a new one will be generated.

# Animation Types
![](https://i.imgur.com/ZM7ybLi.gif)  
INTERFACE type with 9 pulls, after a brief countdown the reward tiers display items are shown, and a player may click on them to reveal them. The rewards will be given once the player closes their inventory.  
![](https://i.imgur.com/Yg4ck3x.gif)  
PHYSICAL type with 5 pulls. Wisps of charged colored clouds stream from the crate into a thundercloud forming above the crate. The colored cloud streams each represent its own reward and displays the color of the generated reward tier.  
Once all cloud streams have collected at the top, lighting strikes the crate originating from its original stream destination.  
All rewards are then given to the player.  
![](https://i.imgur.com/JzL0b1G.gif)  
PHYSICAL type with 10 pulls. Notice how the thundercloud has grown bigger due to more charged cloud streams joining it.

# Reward Tiers
The other section titled "Reward-Tiers" should contain all reward tiers.  
For information on how to create a reward tier visit [Creating a Reward Tier](https://github.com/Keinamvy/Gacha-Crates/wiki/Creating-a-Reward-Tier)

# Example Crate
```
Normal:
  Animation-Type: INTERFACE
  Reward-Tiers:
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
    C:
      Pity: true
      Pity-Limit: 20
      Chance: 1
      Insurance:true
      Display-Item: "red_stained_glass_pane name:&c&lC lore:&7Click_to_reveal_reward"
      Color:
        R: 255
        G: 125
        B: 125
      Rewards:
        Diamond-Pouch:
          Display-Item: "diamond 32"
          Chance: 100
          Featured: true
          Items:
            - "diamond 32"
```
A crate with three reward tiers: A, B, and C. Only C has pity enabled and with the current set up, every 20 pulls without C will guarantee C will drop next.  

For more examples of crates, view crates.yml