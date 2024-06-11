Will help on adding the data for your custom Achievements.

# How to start?
Just use `Achievement(string displayName, string description, Sprite unlockSprite, string id_ACH)`

Example: `Achievement myAchievement = new Achievement("Fish Tamer", "Pat every fish in the game.", myAchievementSprite, "FishTamer_ACH");`

After that fill all the information needed:
* SpecialLockedSprite
  * Default: none.
  * If you want the locked sprite to be different, like the 100% achievement, you can set this one up.

Use `SetAsSecretAchievemet(string secretDescription)` to mark the achievement as secret, so the description is customized. Mung and Mordrake achievements use this.

That is it.

# Adding your achievement to the DataBases
You have two options here:
Use `AddNewAchievementToInGameCategory(AchievementCategoryIDs category);` to add your achievement into an already existing In-Game Category.

Use `AddNewAchievementToCUSTOMCategory(string categoryID, string displayName);` to add your achievement into a Custom Category.
* categoryID has two purposes: 
  * first is the unique ID of the category, so anyone can add into it. 
  * second, if any crazy person wants to localise the displayName, it also serves as the localisationID
* displayName is the text that will show on the stats.
  * If the Category does not exists, the first mod that adds it will be setting the displayName