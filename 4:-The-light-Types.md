These are the core of the light and the mod, they are the main abilities that you activate and correspond to much of the fancy things happening around you. Beacuse of this, I suggest that instead of reading trough this you just play with the mod, and find out which light you have by "randomly" triggering it while playing. At least that's how it would work in my head. 

The factors specified in the **Conditions** don't all have to happen at the same time, a combination of them, or even just one in some cases may be enough to trigger it.

Low health is calculated by predicting the next attack's damage (including armor, potions, etc.), and considering how much HP would be left. If it's below a certein percentage, then it triggers. By default the percentages are: 30% for SELF, and 50% for ALLIES and VARIANT.

Having said this, here are all the details regarding the multiple light types of the mod:

## ![heal_light](https://user-images.githubusercontent.com/29462910/171918792-79693d99-249f-45b6-82cc-a2bb81facbea.png) Heal Light ![heal_light](https://user-images.githubusercontent.com/29462910/171918792-79693d99-249f-45b6-82cc-a2bb81facbea.png)
**Possible Target  Types:** `SELF`, `ALLIES`, `VARIANT`

**Trigger actions**: Getting attacked

**Conditions:** 
- **`SELF`**: `Low Health`, `Very low Health`, `Poisoned`, `Low armor durability`, `Surrounded`
- **`ALLIES`**: `Ally's low Health`, `Very low Health`, `Ally Poisoned`, `Ally low armor durability`, `Surrounded`
- **`VARIANT`**: `Passive mob low Health`, `Passive mob or ally with Hamrful potion effect`, `Harmful potion effect (self)`, `Ally low health`, `Very low health`

**Effect:**
- **`SELF`**: When activated, the player will recive a Regeneration status effect, with power and duration equal to the player's power multiplier and duration attributes. Particles of Heal light will spawn around the player.
- **`ALLIES`**: When activated, any nearby allies with low health (or not, configurable in the config) will recive a Regeneration status effect, with power and duration equal to the player's power multiplier and duration attributes. The player will instead recive the same status effect but with the power reduced (configurable). Particles of Heal light will spawn around the player and allies.
- **`VARIANT`**: When activated, the player and any passive entity nearby will be cleard of any harmful status effect (except Ligth Fatigue), such as poison, weakness and such. Particles of Heal light will spawn around the player and the entities.

TODO add some images/gifs/videos

[Demo video](https://youtu.be/n2U2m_OYyW8) (a bit old)

*Trivia: This was the first light that was developed!*

## ![defense_light](https://user-images.githubusercontent.com/29462910/171918951-fc2e9a01-0384-48a5-9472-b0f212053f4b.png) Defence light ![defense_light](https://user-images.githubusercontent.com/29462910/171918951-fc2e9a01-0384-48a5-9472-b0f212053f4b.png)
**Possible Target  Types:** `SELF`, `ALLIES`, `VARIANT`

**Trigger actions**: Getting attacked

**Conditions:** 
- **`SELF`**: `Low Health`, `Very low Health`, `Low armor durability`, `Surrounded`
- **`ALLIES`**: `Ally's low Health`, `Very low Health`, `Ally low armor durability`, `Surrounded`
- **`VARIANT`**: `Passive mob low Health`

**Effect:**
- **`SELF`**: When activated, the player will recive a Resistance status effect, with power and duration equal to the player's power multiplier and duration attributes. Particles of Defence light will spawn around the player.
- **`ALLIES`**: When activated, any nearby allies with low health (or not, configurable in the config) will recive a Defence status effect, with power and duration equal to the player's power multiplier and duration attributes. The player will instead recive the same status effect but with the power reduced (configurable). Particles of Defence light will spawn around the player and allies.
- **`VARIANT`**: When activated, any passive mob nearby, and the player if they are on very low health, will recive a Resistance status effect, with power and duration equal to the player's power multiplier and duration attributes. Particles of Defence light will spawn around the player.

TODO add images gif and stuff

A little old
[Demo video](https://youtu.be/vaMZ8sPw9bY)

*Trivia: This was the first light to recive the particle/logo in development!*

## ![strength_light](https://user-images.githubusercontent.com/29462910/171918991-6c40ce1f-9aca-4a2c-ba3f-1c7b8ace63c7.png) Strength light ![strength_light](https://user-images.githubusercontent.com/29462910/171918991-6c40ce1f-9aca-4a2c-ba3f-1c7b8ace63c7.png)

**Possible Target  Types:** `SELF`, `ALLIES`, `VARIANT`

**Trigger actions**: Attacking

**Conditions:** 
- **`SELF`**: `Low Health`, `Very low Health`, `Low armor durability`, `Surrounded`
- **`ALLIES`**: `Ally's low Health`, `Very low Health`, `Ally low armor durability`, `Surrounded`
- **`VARIANT`**: Same as SELF

**Effect:**
- **`SELF`**: When activated, the player will recive a Stregth status effect, with power and duration equal to the player's power multiplier and duration attributes. Particles of Strength light will spawn around the player.
- **`ALLIES`**: When activated, any nearby allies with low health (or not, configurable in the config) will recive a Strength status effect, with power and duration equal to the player's power multiplier and duration attributes. The player will instead recive the same status effect but with the power reduced (configurable). Particles of Defence light will spawn around the player and allies.
- **`VARIANT`**: When activated, the player will recive a Mining Speed status effect, meant to increase the attack speed, with power and duration equal to the player's power multiplier and duration attributes. Particles of Strength light will spawn around the player.

TODO add images gif and stuff

A bit old
[Demo video](https://youtu.be/fR4cRF6opM8)

## ![blazing_light](https://github.com/Emafire003/LightWithin/assets/29462910/f71fbf5f-6aca-46fb-83ad-9d7388b607e9) Blazing light ![blazing_light](https://github.com/Emafire003/LightWithin/assets/29462910/f71fbf5f-6aca-46fb-83ad-9d7388b607e9)

**Possible Target  Types:** `ENEMIES`, `ALL`

**Trigger actions**: Attacking, Burning

**Conditions:** 
- **`ENEMIES`**: `Very low Health`, `Low armor durability`, `Ally low armor durability`, `Surrounded`, `Blazing conditions`
- **`ALL`**: `Low Health`, `Very low Health`, `Low armor durability`, `Surrounded`, `Blazing conditions`

Blazing conditions:
- Being on fire
- Being near of these blocks: LAVA, MAGMA_BLOCK, FIRE, SOUL_FIRE, TORCH, SOUL_TORCH, SOUL_WALL_TORCH, WALL_TORCH, CAMPFIRE, SOUL_CAMPFIRE
- Holding one of this items: TORCH, FIRE_CHARGE, FLINT_AND_STEEL, CAMPFIRE, SOUL_CAMPFIRE, SOUL_TORCH, LAVA_BUCKET

**Effect:**
- **`ENEMIES`**: When activated, nearby enemies will be set on fire, damaged by fire of an amount equal to the Blazing base damage multiplied by the player's power multiplier. The terrain beneath the caster will be burnt, and a structure will spawn representing the burnt terrain, unless the structure spawning is turned off in the config. The player will recive the Fire Resistance effect for a duration equal to their light's duration. Both the player and the targets will be engulfed by Blazing light particles.
Moreover, there is chance (10%) to make a critical hit. If this happens, the target is set on fire for more time and will recive more damage (configurable in the config file). A fire ring will also appear around the player, and a column of fire particles will spawn on the targets. A custom audio will also be played.
 
- **`ALL`**: Same as ENEMIES, but the damage done is more, configurable as well. It also targets everyone in the radious, and not just the enemies so watch out!

<details>
  <summary>Show Easter Egg</summary>
  
  ```There is also a "VARIANT" blazing light target, which is the same as enemies, but has Soul Fire instead of normal fire.```
  
</details>

TODO add images gif and stuff


## ![frost_light](https://github.com/Emafire003/LightWithin/assets/29462910/f8c677c8-8eb5-474f-a97d-0166b15a6a69) Frost light ![frost_light](https://github.com/Emafire003/LightWithin/assets/29462910/f8c677c8-8eb5-474f-a97d-0166b15a6a69)

**Possible Target  Types:** `ENEMIES`, `ALL`, `ALLIES`, `SELF`

**Trigger actions**: Getting attacked, Freezing

**Conditions:** 
- **`ENEMIES`**: `Very low health`, `Allies low health`, `Ally low armor durability`, `Low armor durability`, `Surrounded`, `Frost conditions`
- **`ALL`**: `Low Health`, `Very low Health`, `Low armor durability`, `Surrounded`, `Frost conditions`
- **`SELF`**: `Low Health`, `Very low Health`, `Low armor durability`, `Surrounded`, `Frost conditions`
- **`ALLIES`**: `Ally's low Health`, `Very low Health`, `Ally low armor durability`, `Surrounded`, `Frost conditions`

Frost conditions:
- Freezing
- Being near of these blocks: POWDER_SNOW, SNOW, ICE, PACKED_ICE, BLUE_ICE, SNOW, SNOW_BLOCK, POWDER_SNOW_CAULDRON
- Holding one of this items: ICE, PACKED_ICE, BLUE_ICE, SNOW, SNOW_BLOCK, SNOWBALL, POWDER_SNOW_BUCKET

**Effect:**
- **`ENEMIES`**: When activated, nearby enemies will be frozen in Clear Ice, blocking all their movements and make them freeze like in powder snow thanks to the Frost status effect that lasts for the duration of the light's duration attribute. They will also be instantly damaged by an amount equal to the player's power multiplier (alone). A structure of snow and ice will also be spawned. 
A snowflake of particles will also spawn around the caster, along with Frost light particles.
- **`ALL`**: Same as ENEMIES, but will target everyone in range so be careful!
- **`SELF`**: A wall of ice will spawn around the player, with the open end being oriented behind the player. They will also get the Freeze Resistance effect, for the duration of the light. It works like Fire resistance but against Frost damage. A snowflake of particles will also spawn around the caster, along with Frost light particles.
- **`ALLIES`**: Same as SELF, but will target allies as well! (The duration of the Frost resistance for the caster is reduced, configurable)

TODO add images gif and stuff

*Trivia: This with the target Enemies is my favourite currently!*