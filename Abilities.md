You seek the information needed to finalize your Characters and Enemies, eh?

You seek an easy way to create your cool Ability ideas, EH?

YOU WANT TO SEE THE PLAYERS ABOVE AND BELOW WEEP,

EH!?

[**Here is a link to the Ability code.**](https://github.com/kondorriano/BrutalAPI/blob/main/BrutalAPI/Classes/Tools/Ability.cs)

# How to start?
Use `Ability(string name, string id)`

Example: `Ability myDreamAbility = new Ability("Coolest punch", "CoolestPunch_A");`

And then start filling the information required:
* Description
  * Default: none
  * Do you really need a description of what Description does? It is the ability decsription.
* AbilitySprite
  * Default: none
  * Use the [Resource Loader](https://github.com/kondorriano/BrutalAPI/wiki/ResourceLoader) to load Sprites
* Priority
  * Default: Normal
  * You can increase the priority values changing this variable.
  * Check [Priorities](https://github.com/kondorriano/BrutalAPI/wiki/Priorities) to easily assign a different priority
* Visuals
  * Default: none
  * The animation your ability plays when used.
  * Check [Priorities](https://github.com/kondorriano/BrutalAPI/wiki/Visuals) to easily assign a visual.
* AnimationTarget
  * Default: none
  * This is the location where your ability animation will play.
  * Check [Targeting](https://github.com/kondorriano/BrutalAPI/wiki/Targeting) to easily assign a target.
* UnitStoreData
  * Default: none
  * This is used when you want your ability to show a Tooltip with extra information (Like Arnold's Punch and Tears abilities)
  * **ADD MORE STUFF HERE**
* Effects
  * Default: none
  * Just set this variable up: `myAbility.Effects= new EffectInfo[] { effect1, effect2, effect3};`
  * Check [Effects](https://github.com/kondorriano/BrutalAPI/wiki/Effects) for more information about how to create them.

# Intents
You just need the ID of an Intent and the Targeting slots you want the intent to be on.
Use `AddIntentsToTarget(BaseCombatTargettingSO targets, string[] intents)`
For the In-Game intent IDs you can just use the enumeration IntentType_GameIDs. As an example:
`myAbility.AddIntentsToTarget(Targeting.Slot_SelfSlot, IntentType_GameIDs.Damage_3_6)`
To create your own Intents check [Intents](https://github.com/kondorriano/BrutalAPI/wiki/Intents)

# Creating a Character Ability
You will also need to add a Cost to your ability to generate a Character Ability for your beautiful creation.
* Cost
  * Default: none
  * Check [Pigments](https://github.com/kondorriano/BrutalAPI/wiki/Pigments) to easily assign colours
  * Example: `myAbility.Cost = new ManaColorSO[]{Pigments.Red, Pigments.Red, Pigments.Purple };`
Whenever you set up the abilities into your character, the API already takes care of this next step.
So ignore this step if you just set up the abilities into a Character. This is used for extra abilities, slaps, or other special character abilities:
`GenerateCharacterAbility(bool addToDB = false)`
addToDB to true will add the ability to the Character Ability Database, so it could get randomly selected by other effects.

# Creating an Enemy Ability
You will need to add an Ability Rarity to your ability to generate an Enemy Ability for your nightmarish monster.
* Rarity
 * Default: Common
 * Check [Ability Rarities](https://github.com/kondorriano/BrutalAPI/wiki/Ability-Rarities) to easily assign a rarity
 * Example: `myAbility.Rarity = Rarity.VeryRare;`
Whenever you set up the abilities into your enemy, the API already takes care of this next step.
So ignore this step if you just set up the abilities into an Enemy. This is used for abilities that passives can assign or others:
`GenerateEnemyAbility(bool addToDB = false)`
addToDB to true will add the ability to the Enemy Ability Database, so it could get randomly selected by other effects.
 