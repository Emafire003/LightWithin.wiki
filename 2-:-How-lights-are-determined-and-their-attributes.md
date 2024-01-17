## How are lights determined
They are determined upon the first time a player joins the world/server and they are different for each player (mostly)

This is done by reading the player's UUID a unique string of numbers in hexadecimal format that gets assigned to every entity in Minecraft.

By analysing some sections of it, the attributes of each player's light are determined.

## The attributes
These are what makes your light unique. They are stored as NBT data for the players and consist in:

### Type
This determines the type of your light, and it's the main thing you will be looking at. It is the main effect of your light, the one that determines if it heals someone or it freezes them. They are discussed in detail in the dedicates page.

TODO ADD A LINK TO THE PAGE

### Target
The second-most important attribute. It's responsible for chosing who/what will your light target if anything. It could be that you will be targeting yourself or your enemies. Not every target is available for each light type, for example the **Heal light** can't have e as `ENEMIES` target.

The chance of having one particular target instead of another one is NOT homogeneous, meaning that some are more likely than others. These have a dedicated page too, remember to check it out