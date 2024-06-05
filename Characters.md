This class will help you generate your custom characters and add them to the proper locations required.

[**Here is a link to the Character code.**](https://github.com/kondorriano/BrutalAPI/blob/main/BrutalAPI/Classes/Tools/Character.cs)

# How to start?
Just use `Character(string displayName, string id_CH)`

Example: `Character myCharacter = new Character("Bronzo", "Bronzo_CH");`

After that fill all the information needed:
* HealthColor
  * Default: none.
  * Check [Pigments](https://github.com/kondorriano/BrutalAPI/wiki/Pigments) to easily assign a colour
* UnitTypes 
  * Default: none
  * They are now strings! No more enumerations!
  * Use the function `AddUnitType(string unitType)` to add a single one.
  * Or use `AddUnitTypes(string[] unitTypes)` to add multiple.
* UsesBasicAbility 
  * Default: false
  * Set it true if you want your character to use the **"Slap"**
* BasicAbility
  * Default: **"Slap"**
  * You can use `SetBasicAbility(CharacterAbility ab)` if you want to add a different ability.
* UsesAllAbilities 
  * Default: false
  * Set it true if you want your character to use all of their abilities.
* MovesOnOverworld 
  * Default: true
  * Set it to false so your character teleports on the overworld when moving.
* FrontSprite, BackSprite and OverworldSprite 
  * Default: none
  * Use the [Resource Loader](https://github.com/kondorriano/BrutalAPI/wiki/ResourceLoader) to load Sprites
* DamageSound, DeathSound and DialogueSound 
  * Default: none
  * Check the [Data Sheet](https://docs.google.com/spreadsheets/d/16GpyrFWPDiDpoiVOfefhDSJTr9IycEp83g_J0aMUJW4/edit#gid=0) to see the event names for easier access.
* Animator 
  * Default: none, **Not required**
  * In case you want to add your custom animations.
  * Use the [Resource Loader](https://github.com/kondorriano/BrutalAPI/wiki/ResourceLoader) to load your required files
  * **ADD MORE INFO HERE**
* ExtraSprites 
  * Default: none, **Not required**
  * You can create your custom rules to change your character’s Sprite
  * **ADD MORE INFO HERE**

# Adding Level Data
Check [Abilities](https://github.com/kondorriano/BrutalAPI/wiki/Abilities) for more information about how to create them.
You can add the Health, and Abilities you want to your character by using: `AddLevelData(int health, Ability[] abilities)`

# Adding Passives
Use `AddPassive(BasePassiveAbilitySO passive)` for a single Passive 
Or use `AddPassives(BasePassiveAbilitySO[]` passives) for multiple Passives

# Adding Boss Achievement Unlocks
Setting this up will make your character show the **“Pearls”** of the bosses they have defeated.
You will need to use:
`AddFinalBossAchievementData(string bossID, string achievementID)`
This function requires the ID your Boss has and the ID your achievement has.

# Character Selection SetUP
You want your character to be selectable? This is what you need:
* Use `GenerateMenuCharacter(Sprite unlocked, Sprite locked)` To set up the locked and unlocked sprites. 
(If your character is always unlocked I suppose you can set whatever to the locked sprite.)
* Use `SetMenuCharacterAsFullSupport()` To make it a Support character when the BIAS is active
* Use `SetMenuCharacterAsFullDPS()` To make it a DPS character when the BIAS is active
You can manually set up **IgnoredAbilitiesForSupportBuilds** and **IgnoredAbilitiesForDPSBuilds** in case you want more control over the BIAS selection
* MenuCharacterIsSecret
  * Set it to true to not show until it is unlocked
* MenuCharacterIgnoreRandom
  * Set it to true to not let the character be selected on random
* MenuCharacterTrackData
  * This is used to give players a hint of the character unlock’s progress
  * **ADD MORE INFO HERE**

# The Last step of every Character creation
You happy with your character?
Awesome.
Call `AddCharacter(bool unlockCharacter = false, bool omitOnFoolsBoard = false)` to set up the character to all the proper Data Bases.
As you can see, you can set **unlockCharacter** to true so it is directly available. And you can also set **omitOnFoolsBoard** to true so it does not appear on Fools shops.