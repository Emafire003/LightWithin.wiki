These are the targets of your light. Every light has a few of this available and they shape which effect that particular light type will have, and most importantly who or what it will target. Here is a list of them:

## SELF ![self](https://github.com/Emafire003/LightWithin/assets/29462910/40b2582c-5a04-4122-9fd5-610dee7807e3)
*BottledLight ingredient*: `minecraft:apple`

This is the most common target and it referes to the "caster" aka the player that activates the light. Generally it grants a buff of some kind.

## ALLIES ![allies](https://github.com/Emafire003/LightWithin/assets/29462910/b977be81-a173-4b8d-b22d-57a20e0d9b7d)
*BottledLight ingredient*: `minecraft:glow_berries`

This affects the caster's Allies, which are defined by: 
- Being a vanilla team member (using the /team command in vanila)
- Being the caster's pet (like wolfs and cats, even modded ones if they extend TamableEntity)
- Being in the same Faction, from the [Factions mod](https://modrinth.com/mod/factions)
- Being in mutually allied factions
- Being in the same Guild, from the [Argonauts mod](https://modrinth.com/mod/argonauts)
- Being in the same Party, from the Argonauts mod as well
- Being in the same Party, from the [OPAC mod](https://modrinth.com/mod/open-parties-and-claims)
- Being in allied parties, from the OPAC mod as well
- Being in the same Team, from the FTB Teams mod
- Being in allied Party / the same party, from the FTB Teams mod

The caster is also included in the ALLIES target but they don't recive buffs as strong as their allies (if they were, it would be just a SELF+ which I didn't really like)

## ENEMIES ![enemies](https://github.com/Emafire003/LightWithin/assets/29462910/03b50a18-bf47-43cc-a228-da7f6e9d3ed2)
*BottledLight ingredient*: `minecraft:nether_wart`

This targets the caster's enemies, which are defined by:
- Being Hostile Entities that are not summoned by the caster or are their ALLIES (look above). So for example an Husk that is in your team is considered as an ally and won't be counted as an enemy
- Being in an Enemy faction
- In the config you can specify if not being an Ally equals being an enemy. If so, every entity that is not a caster's ally will be considered as an enemy

Generally the targets are damaged by the caster's light triggering, in some form or another.

## ALL ![all](https://github.com/Emafire003/LightWithin/assets/29462910/0e185581-b67b-4002-aebf-a5a458f7d37c)
*BottledLight ingredient*: `minecraft:allium`

This targets every entity, except the player, mostly. It can do damage or summon a big structure or some mobs. Also, ahah all-ium as in ingredient very funny eh?

## VARIANT ![variant](https://github.com/Emafire003/LightWithin/assets/29462910/a61c6010-f63c-4832-a285-3ee324c00941)
*BottledLight ingredient*: `minecraft:echo_shard`

This is a special target that varies deeply between each light. It usually represent something that does not fit in the above categories, and was also known as OTHER in past versions. 