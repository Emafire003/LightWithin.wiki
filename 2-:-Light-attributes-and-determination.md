## How are lights determined
They are determined upon the first time a player joins the world/server and they are different for each player (mostly)

This is done by reading the player's UUID a unique string of numbers in hexadecimal format that gets assigned to every entity in Minecraft.

By analysing some sections of it, the attributes of each player's light are determined.

## The attributes
These are what makes your light unique. They are stored as NBT data for the players and consist in:

### Type
This determines the type of your light, and it's the main thing you will be looking at. It is the main effect of your light, the one that determines if it heals someone or it freezes them. They are discussed in detail in the [dedicated page](https://github.com/Emafire003/LightWithin/wiki/4:-The-light-Types).

Each of the light types present in 1.0.0 release have a 12.5% chance of appearing. Except the easter egg one.

### Target
The second-most important attribute. It's responsible for chosing who/what will your light target if anything. It could be that you will be targeting yourself or your enemies. Not every target is available for each light type, for example the **Heal light** can't have e as `ENEMIES` target.

More information on the [dedicated page](https://github.com/Emafire003/LightWithin/wiki/3-:-The-light-Targets) of the wiki.

The chance of having one particular target instead of another one is NOT homogeneous, meaning that some are more likely than others (depending on the light type).
The distribution is roughly as it follows:
- 5 possible target types: 39% 21% 16% 14% 8%
- 4 possible target types: 48% 21% 16% 14%
- 3 possible target types: 48% 35.5% 16%
- 2 possible target types: 64% 35.6%
- And well, 100% for 1 target type

### Power
Also known as power multiplier is a number from `1-10` that is used to scale your light's effect. The higher the stronger the effect. Most commonmy it's associated with the levels of the status effect granted by the lights or the damage dealt directly, but non only that. (For example in the Earthen light it used to check which structure to spawn and how big it will be)

### Duration
It's a number from `1-16` (1-F hexadecimal) and it also multiplied by a factor of 1.3 adjustable in the configuration file, so `1-21` by default. This is the amount of time (in seconds) for which your light is active, usually meaning the duration of the status effects.

### Cooldown
This is the amount of time required to be able to trigger your light again. A number from `10-170` in seconds, going 10 by 10. It is represent as a status effect of a pale light with a small clock, and no milk won't get rid of it. You can also set a multiplier if you want to make it shorter or longer in the config file.


### Max LightCharges
This is maximum number of light charges that a player can store in a given time. It ranges from `0-8` and optionally you can cut the lowest and higher value in the config making it range from `1-7`.