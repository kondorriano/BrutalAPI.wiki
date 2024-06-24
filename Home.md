# BrutalAPI’s Modding Wiki
Welcome to the BrutalAPI wiki!

[**Here is a link to access some useful Modding Data**](https://docs.google.com/spreadsheets/d/16GpyrFWPDiDpoiVOfefhDSJTr9IycEp83g_J0aMUJW4/edit?usp=sharing)

This wiki is meant to help modders getting to know what tools the API has to make things easier for mod creation.

This is what every mod should start with:

    IModInformation myModInfo = ModConfiguration.PrepareAndAddMyModInformation("MyModID");
    myModInfo.DisplayName = "Cool Mod";
    myModInfo.Description = "This mod does cool things";
    myModInfo.Credits = "Made by me";
    myModInfo.ShowIconOnMainMenu = true;
    myModInfo.Icon = Pigments.Green.manaSprite;
    if(!myModInfo.CanILoadTheMod)
        return;

### Table of Contents:
##### Main Stuff:
[Characters](https://github.com/kondorriano/BrutalAPI/wiki/Characters)

[Enemies](https://github.com/kondorriano/BrutalAPI/wiki/Enemies)

[Abilities](https://github.com/kondorriano/BrutalAPI/wiki/Abilities)

[Effects](https://github.com/kondorriano/BrutalAPI/wiki/Effects)

Items

[Passives](https://github.com/kondorriano/BrutalAPI/wiki/Passives)

Status and Field Effects

[Pigments](https://github.com/kondorriano/BrutalAPI/wiki/Pigments)

##### Overworld Stuff:
[Enemy Encounters](https://github.com/kondorriano/BrutalAPI/wiki/Enemy-Encounters)

[Portals](https://github.com/kondorriano/BrutalAPI/wiki/Portals)

Rooms

VS Boss Animations

##### Achievement Stuff:
[Achievements](https://github.com/kondorriano/BrutalAPI/wiki/Achievements)

Unlocks

##### Dialogues and Localisation Stuff:

Localisation

Dialogues

Game Over Dialogues

##### Other Cool Stuff:
Your Mod Description

SFX and Music

Glossary

Tutorials

##### Misc Stuff:
[Targeting](https://github.com/kondorriano/BrutalAPI/wiki/Targeting)

[Visuals](https://github.com/kondorriano/BrutalAPI/wiki/Visuals)

[Ability Rarities](https://github.com/kondorriano/BrutalAPI/wiki/Ability-Rarities)

[Enemy and Ability Priorities](https://github.com/kondorriano/BrutalAPI/wiki/Priorities)

Intents

Unit Store Data

Combat Sounds and Colours

##### Tools:
[Resource Loader](https://github.com/kondorriano/BrutalAPI/wiki/Resource-Loader)
