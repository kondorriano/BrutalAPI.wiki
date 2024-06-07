Ok. Time to make your mod to things.
Effects are pretty much the core of Brutal Orchestra's combat system. They can do mostly anything and are can be used by pretty much anything in combat.

You will pretty much be using Effects this are the entities that use Effects:
Abilities, Items, Passives, Enemy enter and exit effects and possibly I forgot some others.

Anyways, what does this class do? 
It will help you prepare your effects to easily set them on any Ability, Item, etc you create.

# Creating EffectSO s
Or also known as Effect Scriptable Objects.
There is a very loooooong list of EffectSO that you can use, I'll set up the list of all In-Game options some day [Here](https://docs.google.com/spreadsheets/d/16GpyrFWPDiDpoiVOfefhDSJTr9IycEp83g_J0aMUJW4/edit#gid=0).
But for now, here is an example with **DamageEffect** that is a type of EffectSO:

`DamageEffect damageEffect = ScriptableObject.CreateInstance<DamageEffect>();`

`damageEffect._deathType = DeathType.Slap;`

`damageEffect._indirect = true;`

With this, we have created a Effect that deals INDIRECT damage and if it kills it would count as a SLAP kill.

Cool, but where does the damage go? EffectSO s normally have the code and extra variables to do cool things, but you don't set up the damage, in this case, here.

# Preparing your EffectSO s for your mod creations
NOW we will start using this Effect class!
EffectSO are reusable objects that you can attach to anything that needs it, and the damage/healing variables or others are set directly on the Abilities/Items you create using an `EffectInfo`.

Use `EffectInfo myEffectInfo = Effects.GenerateEffect(EffectSO effect, int entryVariable = 0, BaseCombatTargettingSO target = null, EffectConditionSO condition = null);`

* set your EffectSO on **effect**
* **entryVariable** is where you set the VALUE that your effect will use to make calculations.
   * In case of DamageEffect, it would be the damage it deals
   * In case of HealEffect, the healing
   * In case of GenerateColorManaEffect, would be the amount of pigments it generates!
* **target** is where your effect will be targeting into
   * Check [Targeting](https://github.com/kondorriano/BrutalAPI/wiki/Targeting)
* **condition** is an extra option to make your effect trigger depending on a condition
   * Keep reading for condition options!

# Effect Conditions
There are a lot, and you can even create your own.
I won't write much, as each function has some explanation.

But Here is the function list:
`PercentageEffectCondition myCondition = ChanceCondition(int chance);`

`PercentageByEnemyAmountEffectCondition myCondition = ChancePerEnemyCondition(int chance);`

`PreviousEffectCondition myCondition = CheckPreviousEffectCondition(bool previousWasSuccessful, int previousLocationDistance);`

`MultiPreviousEffectCondition myCondition = CheckMultiplePreviousEffectsCondition(bool[] previousWasSuccessful, int[] previousLocationDistance);`

`HasItemEffectCondition myCondition = CheckCasterHasItemCondition(bool trueIfHasItem);`

`HasCurrencyEffectCondition myCondition = CheckPlayerHasCurrencyCondition(bool trueIfHasCurrency);`

`GameBoolDataEffectCondition myCondition = CheckGameBoolDataCondition(bool passIfTrue, string dataID);`

`DateCheckEffectCondition myCondition = CheckDateCondition(bool usesHour, int hour, bool usesMinute, int minute);`


# Extra helpers
Are you as lazy as me and want to copy other people's work to make your own faster?
No good that you cannot reuse other EffectInfo s without breaiking the game.
BUT! You can copy other EffectInfo s so you can modify them a bit and make them your own.

Use  `EffectInfo myCopy = CopyEffect(EffectInfo data);`