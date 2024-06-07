This class will have useful functions to let you load your custom assets into the game.

If you work with enemies, animations and other Unity-required Assets, you will need you load the Asset Bundle that the Unity project will generate.
Use `AssetBundle myAsset = ResourceLoader.LoadAssetBundle(string bundlePath);` to load your custom Unity-assets into your mod.
You should just load your asset once, so save this somewhere where is accessible to any part of your code just in case you need it!
Some Enemy and Environment stuff will require for you to use your Asset as a function parameter.

Use `Sprite mySprite = ResourceLoader.LoadSprite(string name, Vector2? pivot = null, int ppu = 32, Assembly assembly = null);` to load your images as Sprites. Most of the parameters required for LoadSprite are optional just in case it is needed, but you could easily just use `Sprite mySprite = ResourceLoader.LoadSprite(string name);`

Other functions you could use are:

`Texture2D myTexture = ResourceLoader.LoadTexture(string name, Assembly assembly = null);`

`byte[] myBinary = ResourceBinary(string name, Assembly assembly = null);`