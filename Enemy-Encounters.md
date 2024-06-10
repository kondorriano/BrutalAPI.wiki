This class takes care of helping you create Enemy encounters and add them into the different zones from the game.

[**Here is a link to the Enemy Encounter code.**](https://github.com/kondorriano/BrutalAPI/blob/main/BrutalAPI/Classes/Tools/EnemyEncounter.cs)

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