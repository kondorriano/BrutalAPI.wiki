This class will help you generate your custom enemies and add them to the proper locations required.
Although, Enemies are not as easy as Characters, as you will need to create a 3D Asset to make your enemy show properly in the game!
To do that, [here is a useful Unity Project](https://github.com/kondorriano/BrutalModchestra ) prepared with some templates to help you on your mod creation:

[**Here is a link to the Enemy code.**](https://github.com/kondorriano/BrutalAPI/blob/main/BrutalAPI/Classes/Tools/Enemy.cs)

# How to start?
Use `Enemy(string displayName, string id_EN)`

Example: `Enemy myEnemy = new Enemy ("Evil Nowak", "EvilNowak_EN");`

And then start filling the information required:
* Health
  * Default: 1
  * Change it to make your enemy resist more slaps.
* HealthColor
  * Default: none.
  * Check [Pigments](https://github.com/kondorriano/BrutalAPI/wiki/Pigments) to easily assign a colour
* Size
  * Default: 1
  * Change it to between 1 to 5 to make your enemy occupy more slots.
* Abilities
  * Default: none
  * Just set this variable up and the API should do the rest: `myEnemy.Abilities = new Ability[] { ability1, ability2, ability3};`
  * Check [Abilities](https://github.com/kondorriano/BrutalAPI/wiki/Abilities) for more information about how to create them.
* AbilitySelector
  * Default: Selection by Rarity
  * You can change how your enemy selects its abilities by creating your own class, but normally this is left on default.
* UnitTypes
  * Default: none
  * They are now strings! No more enumerations!
  * Use the function `AddUnitType(string unitType)` to add a single one.
  * Or use `AddUnitTypes(string[] unitTypes)` to add multiple.
* Priority
  * Default: Normal
  * Do you want your enemy to attack before others? You can increase their priority values changing this variable.
  * Check [Priorities](https://github.com/kondorriano/BrutalAPI/wiki/Priorities) to easily assign a different priority
* CombatSprite, OverworldAliveSpriteand OverworldDeadSprite
  * Default: none
  * Use the [Resource Loader](https://github.com/kondorriano/BrutalAPI/wiki/ResourceLoader) to load Sprites
* DamageSound and DeathSound
  * Default: none
  * Check the [Data Sheet](https://docs.google.com/spreadsheets/d/16GpyrFWPDiDpoiVOfefhDSJTr9IycEp83g_J0aMUJW4/edit#gid=0) to see the event names for easier access.

# Adding Passives
Use `AddPassive(BasePassiveAbilitySO passive)` for a single Passive 
Or use `AddPassives(BasePassiveAbilitySO[]` passives) for multiple Passives

# Setting up your Enemy 3D Asset
Enemies require a Unity "prefab" to work, and those ones are created directly using Unity. [Check this Unity Project](https://github.com/kondorriano/BrutalModchestra) where all the 3D Asset templates will be ready to use.
You will need to create your 3D Asset on Unity, generate an Asset Bundle and load it from your Mod's code.
To load your Asset Bundle you can use `LoadAssetBundle(string bundlePath)` from the [Resource Loader](https://github.com/kondorriano/BrutalAPI/wiki/ResourceLoader). (Your Asset Bundle just needs to be loaded once!)
Once you have your Asset Bundle, you can use the Enemy function `PrepareEnemyPrefab(string prefabBundlePath, AssetBundle fileBundle)` to prepare your 3D Asset!

# Special Enemy Enter and Exit Effects
These ones are used to help the enemy set up some things at the start or end of combat. Normally most of the enemies won't use this but as an example, the Bronzos take care of changing environments, setting up passives, etc.
You can set the effects by using the **CombatEnterEffects** and **CombatExitEffects** variables.

# Enemy Loot
Is your enemy so cool that you want it o drop some Treasure or Shop items? 
Good.
Use `AddLootData(EnemyLootItemProbability[] data)` for that!

# The Last steps of every Enemy creation
Did you set up all the data your enemy needs? Neat.
Now you need to add your enemy into the proper databases.
How?
Keep reading.
Read a bit more.
Don't skip sentences, you might miss important info.
Just call `AddEnemy(bool addToBronzoPool = false, bool addToSepulchrePool = false, bool addToSmallPool = false)`
* Set addToBronzoPool to true so Bronzo can spawn your enemy.
* Set addToSepulchrePool to true so the Sepulchre can spawn your enemy.
* Set addToSmallPool to true so the Scrungie can spawn your enemy.

# Adding your Enemy to custom pools
There are some extra functions to set up your enemy into other Spawn/Transform pools if required.
For In-Game pools you can use this:
* `AddEnemyToSpawnPool(EnemySO enemy, PoolList_GameIDs poolListID)` (used by Bronzo, Incarnate, SmallEnemy, Visage, SilverSuckle, GildedGulper)
* `AddEnemyToHealthSpawnPool(EnemySO enemy, PoolList_GameIDs poolListID)` (used by Sepulchre, Kekastle)
* `AddEnemyToTransformationPool(EnemySO enemy, PoolList_GameIDs poolListID)` (used by MusicMan, Conductor)
For Custom Pools use these ones:
* `AddEnemyToCustomSpawnPool(EnemySO enemy, string poolListID)` 
* `AddEnemyToCustomHealthSpawnPool(EnemySO enemy, string poolListID)`
* `AddEnemyToCustomTransformationPool(EnemySO enemy, string poolListID)`