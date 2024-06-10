This class takes care of helping you create Enemy encounters and add them into the different zones from the game.

[**Here is a link to the Enemy Encounter code.**](https://github.com/kondorriano/BrutalAPI/blob/main/BrutalAPI/Classes/Tools/EnemyEncounter.cs)

In the game, there are two types of Encounters you can create: Random and Specific.
* For Random Encounters you will just need to set up a list of random enemies that could appear.
* For Specific ones you set up a list and also the position you want your enemies to be on combat.

# How to start?
Use `EnemyEncounter(EncounterType encounterType, string id_EB, string signID)`

Example: `EnemyEncounter myEncounter = new EnemyEncounter(EncounterType.Random, "EvilNowak_EB", "EvilNowak");`

And then start filling the information required:
* Music and Roars
  * Default: none
  * Check the [Data Sheet](https://docs.google.com/spreadsheets/
* BossID
  * Default: "None"
  * If you are creating a Boss, add the ID you have set of your boss so it properly loads the VS screen animation.

## Adding you enemy encounters

Use `CreateNewEnemyEncounterData(string[] enemyIDs, int[] slots = null);` to add your different encounters to your EnemyEncounter.
Depending if you are creating a Random or Specific Encounter you will need to work a bit more.

* For Random, you just need to use enemyIDs.
  * Example: `myEncounter.CreateNewEnemyEncounterData(new string[]{Mung_EN, MudLung_EN, Keko_EN });`
  * This example would create a Mung, MudLung, Keko encounter with random positions.
* For Specific, you also need to set the slots! (Remember that slots go from 0 to 4)
  * Example: `myEncounter.CreateNewEnemyEncounterData(new string[]{Mung_EN, MudLung_EN, Keko_EN }, new int[]{3, 0, 2});`
  * This example would create a Mung on position 3, MudLung on position 0, and Keko on position 2.

## Extra data you can add
* Use `AddDialogueEvent(string eventReference);` to add a dialogue before combat.
* Use `AddSpecialEnvironment(string id);` to add custom combat environment. (Used on bosses a lot!)
* Use `AddCustomOverworldRoom(string id);` to add a custom Overworld Enemy Encounter Environment. (This is never used in game)

# Finalizing your Enemy Encounter
Once you are done, call `myEncounter.AddEncounterToDataBases();` so your encounter can be loaded in game.

But wait...
This is just an EnemyEncounter, how do you add it into the zones?
You need to use `EnemyEncounterUtils`
There are two In-Game functions to add your encounters into the game data and 2 more to add them into custom made zones.

## In-Game Zones
Use `EnemyEncounterUtils.AddEncounterToZoneSelector(string encounterID, int priority, ZoneType_GameIDs zoneID, BundleDifficulty difficulty);` to add your encounter into a zone.
* **encounterID** is the ID you set when you created your EnemyEncounter
* **priority** is a value that makes your encounter more or less possible to be selected when generating encounters. The higher the value the more chance to appear.
* **zoneID** Is the ID of the In-Game zone. Check ZoneType_GameIDs to see all the options.
* **difficulty** Is the difficulty of your Encounter. Check BundleDifficulty  to see all the options.

Use `EnemyEncounterUtils.AddEncounterToZoneSpecialSelector(string encounterID, ZoneType_GameIDs zoneID, BundleDifficulty difficulty);` for a Special zone encounter like The Unfinished Heir or Bronzo.

## Custom Zones
The only difference between these functions and the In-Game ones is that they don't use ZoneType_GameIDs  for the zone IDs
Use `EnemyEncounterUtils.AddEncounterToCustomZoneSelector(string encounterID, int priority, string zoneID, BundleDifficulty difficulty);` for non-special encounters.
Use `EnemyEncounterUtils.AddEncounterToCustomZoneSpecialSelector(string encounterID, string zoneID, BundleDifficulty difficulty);` for special encounters.