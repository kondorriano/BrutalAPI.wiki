This class will help you on setting up the Sprite and colour that a portal will show for your custom encounters.
Use `Portals.AddPortalSign(string id, Sprite sprite, string colorID);` to assign a **sprite**  with a portal **colorID** into your own portal sign **id**

Use `Portals.AddPortalColor(string id, Color color);` to assign a **color** into your own  color **id**

And finally you can use `Portals.ModifyPortalColor(string id, Color color);` to modify existing colours from the game or other mods.

You can find the in In-Game Colour IDs here:

`Portals.NPCIDColor;`
`Portals.EnemyIDColor;`
`Portals.BossIDColor;`
`Portals.LootIDColor;`