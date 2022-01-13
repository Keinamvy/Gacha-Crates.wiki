![](https://i.imgur.com/Eof2IlO.png)
# Introduction
Creating an item is very simple and I took heavy inspiration from Essentials' item format.  
An item string is consisted of "fields" and each field is separated with a space

# Item Fields
## Required Fields
`Material:` A material must be specified somewhere within the string, it does not have to be at the beginning of the string.  
For a list of acceptable materials, view the [Spigot Material JavaDocs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
## Optional Fields
`Amount:` An amount may be specified anywhere within the string. As long as the field **only** has an integer in it.  
`Name:` A name may be specified and traditional color codes used. An underscore `_` is used in place of spaces.  
`Lore:` A lore may be added and allows for multiple lines and color codes. An underscore `_` is used in place of spaces and a vertical line `|` is used to indicate a new lore line should start.  
`Enchantments` An enchantment field must follow the format of `<enchant>:<level>`. Only new enchant names are supported, refer to this post for a list of most likely incomplete updated enchantment names: [Enchantment Namespaced Keys](https://www.spigotmc.org/threads/1-13-enchantment-namespacedkeys.351275/)

# Examples
`"diamond_sword sharpness:3 fire_aspect:2 name:&7Refined_Blade"`  
A diamond sword with sharpness 3, and fire aspect 2 named 'Refined Blade'.  
`"apple 16"`  
16 apples.  
`"spawner 1 name:&eIron_Golem_Spawner lore:&7May_be_placed_by_VIP+_users"`  
An iron golem spawner with a name and lore. Note that Gacha Crates does *not* support for actually setting mob data in spawners and there is no way to specify what mob to use.