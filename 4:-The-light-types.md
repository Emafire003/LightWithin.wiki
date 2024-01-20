These are the core of the light and the mod, they are the main abilities that you activate and correspond to much of the fancy things happening around you. Beacuse of this, I suggest that instead of reading trough this you just play with the mod, and find out which light you have by "randomly" triggering it while playing. At least that's how it would work in my head. 

The factors specified in the **Triggers when** don't all have to happen at the same time, a combination of them, or even just one in some cases may be enough to trigger it.

Low health is calculated by predicting the next attack's damage (including armor, potions, etc.), and considering how much HP would be left. If it's below a certein percentage, then it triggers.

Having said this, here are all the details regarding the multiple light types of the mod:

## ![heal_light](https://user-images.githubusercontent.com/29462910/171918792-79693d99-249f-45b6-82cc-a2bb81facbea.png) Heal Light ![heal_light](https://user-images.githubusercontent.com/29462910/171918792-79693d99-249f-45b6-82cc-a2bb81facbea.png)
**Possible Target  Types:** `SELF`, `ALLIES`, `VARIANT`

**Triggers when:** 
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

