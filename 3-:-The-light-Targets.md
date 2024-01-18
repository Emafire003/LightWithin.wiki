These are the targets of your light. Every light has a few of this available and they shape which effect that particular light type will have, and most importantly who or what it will target. Here is a list of them:

## SELF
This is the most common target and it referes to the "caster" aka the player that activates the light. Generally it grants a buff of some kind.

## ALLIES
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

## ENEMIES
This targets the caster's enemies, which are defined by:
- Being Hostile Entities that are not summoned by the caster or are their ALLIES (look above). So for example an Husk that is in your team is considered as an ally and won't be counted as an enemy
- Being in an Enemy faction
- In the config you can specify if not being an Ally equals being an enemy. If so, every entity that is not a caster's ally will be considered as an enemy

Generally the targets are damaged by the caster's light triggering, in some form or another.

## ALL
This targets every entity, except the player, mostly. It can do damage or summon a big structure or some mobs.

## VARIANT
This is a special target that varies deeply between each light. It usually represent something that does not fit in the above categories, and was also known as OTHER in past versions. 