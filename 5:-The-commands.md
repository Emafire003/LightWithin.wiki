There are a handful of useful commands that you or a server admin can use to do various things, such as setting specific light type and target power etc, or rerolling for a new one.

# Commands in general
They all start with either `/light` or `/lightwithin` and each commands needs a permission to be run, or if you prefer you can grant the `lightwhithin.commands` permission to allow someone to use every commands. Otherwise they would need to be an Operator to use the commands. 

All commands support tab-completion in game and are quite intuitive, so you could just play around with them in game in order to understand how they work.

In this guide I will use the /light alias.

## /light set < attribute > < target > <attribute_value>
**Permission required:** `lightwithin.commands.set`

With this command you can set a light attribute for a player to a specific value. You can change:
- The `type` of the light
- The `target` of the light, but only if it's availabe for that light. (For example you can't set VARIANT to BLAZING)
- The `power` of the light, limited between 1 and 10
- The `duration` of the light, minimum 1
- The `cooldown` of the light, limited between 1-120
- The `locked` status of the light. If set to true, the player won't be able to activate the light no matter what. 

The first argument is one of the values above, the second one it's the target of this change and can be a player or multiple ones. The third one is the value you want the new attribute to have.

## /light get < attribute > < target >
**Permission required:** `lightwithin.commands.get`

With this command you can get information of a player's light attributes. The first argument can be:
- `all` which is going to give you information on all the attributes
- `type` of the light
- `target` of the light
- `power` of the light
- `duration` of the light
- `cooldown` of the light
- `locked` status of the light

- `lights` gives you info about the currently usable lights. (Deprecated, will remove it probably)

The second argument is a player. 
