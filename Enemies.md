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
  * Check [Pigments](...) to easily assign a colour
* Size
  * Default: 1
  * Change it to between 1 to 5 to make your enemy occupy more slots.
* UnitTypes
  * Default: none
  * They are now strings! No more enumerations!
  * Use the function `AddUnitType(string unitType)` to add a single one.
  * Or use `AddUnitTypes(string[] unitTypes)` to add multiple.
* Priority
  * Default: Normal
  * Do you want your enemy to attack before others? You can increase their priority values changing this variable.
  * Check [Priorities](...) to easily assign a different priority
