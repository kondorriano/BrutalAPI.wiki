This is a helper class to make the In-Game Pigment and Custom Pigment easier to access.

[**Here is a link to the Pigmentcode.**](https://github.com/kondorriano/BrutalAPI/blob/main/BrutalAPI/Classes/Tools/Pigments.cs)

# How to Create and Get Custom Pigment
You can use `Pigments.AddNewPigment(string id, ManaColorSO pigment);` to add your custom pigment into the Pigment DataBase. This way every modder will be able to access that pigment and use it on their mods.
* The id is what modders will need to access your custom pigment.
* ManaColorSO pigment is the In-Game Pigment class. You will need to set it all up.
  * Now, the pigment types are strings so you just need to set the types you want.
  * Use the enum PigmentType_GameIDs for the In-Game types. `PigmentType_GameIDs.Red.ToString();`

To Get a Custom Pigment use `Pigments.GetPigmentWithID(string id);`
* You will need the id provided by the mod you want to get the pigment from.

# Easy In-Game Pigment Access
`Pigments.Blue;`

`Pigments.Purple;`

`Pigments.Red;`

`Pigments.Yellow;`

`Pigments.Grey;`

`Pigments.Green;`

`Pigments.BluePurple;`

`Pigments.BlueRed;`

`Pigments.BlueYellow;`

`Pigments.PurpleBlue;`

`Pigments.PurpleRed;`

`Pigments.PurpleYellow;`

`Pigments.RedBlue;`

`Pigments.RedPurple;`

`Pigments.RedYellow;`

`Pigments.YellowBlue;`

`Pigments.YellowRed;`

`Pigments.YellowPurple;`