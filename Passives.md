This class is a helper to easily access In-Game Passives.
### **ATENTION**
* This class is just here to help you set up In-Game Passives into your characters or use them as an example.
* Modyfing the In-Game passives directly will affect the enemies that use them! 

To create your own passive you will need to create them from scratch!
As an example, do you want to create Skittish (4)?
Start with `PerformEffectPassiveAbility myPassive = ScriptableObject.CreateInstance<PerformEffectPassiveAbility>();`
Then, you can access the In-Game Skittish to as a helper `Passives.Skittish;`, copy the data it uses and expand on it.
There are lots of Passives classes and you can also create your own.

# Adding your passives into the Pool
You don't need to do this, but would help other modders access your custom passives easier!

Use `Passives.AddCustomPassiveToPool(BasePassiveAbilitySO passive);` to add it. YOU NEED TO GIVE IT AN ID.
To give your passive an ID do it like this: `myPassive.name = "myCoolIDName";`

Then, other modder will be able to load that passive using: `Passives.GetCustomPassive(string passiveID);`

# Easy In-Game Passive Access
As these 3 passives depend on each enemy, I just give you access to 1 example of each:

`Passives.Example_Parental_Vengeance;`

`Passives.Example_BonusAttack_Mangle;`

`Passives.Example_Decay_MudLung;`

Here you have the rest:

`Passives.Abomination1;`

`Passives.Absorb;`

`Passives.Anchored;`

`Passives.BoneSpurs1;`
`Passives.BoneSpurs2;`
`Passives.BoneSpurs3;`

`Passives.BronzosBlessing;`

`Passives.Cashout;`

`Passives.Catalyst;`

`Passives.Confusion;`

`Passives.Constricting;`

`Passives.Construct;`

`Passives.Delicate;`

`Passives.Dying;`

`Passives.Enfeebled;`

`Passives.EssenceBlue;`
`Passives.EssencePurple;`
`Passives.EssenceRed;`
`Passives.EssenceYellow;`
`Passives.EssenceUntethered;`

`Passives.FinancialHyperinflation;`

`Passives.Fleeting1;`
`Passives.Fleeting3IgnoreFirst;`
`Passives.Fleeting3;`
`Passives.Fleeting4;`
`Passives.Fleeting6;`

`Passives.Focus;`

`Passives.ForbiddenFruitInHerImage;`
`Passives.ForbiddenFruitInHisImage;`

`Passives.Forgetful;`

`Passives.Formless;`

`Passives.Immortal;`

`Passives.Inanimate;`

`Passives.Infantile;`

`Passives.Inferno;`

`Passives.Infestation0;`
`Passives.Infestation1;`
`Passives.Infestation2;`

`Passives.Leaky1;`
`Passives.Leaky3;`

`Passives.Masochism1;`

`Passives.MultiAttack2;`
`Passives.MultiAttack3;`
`Passives.MultiAttack4;`
`Passives.MultiAttack50;`
`Passives.MultiAttack5;`

`Passives.Obscure;`

`Passives.Overexert10;`
`Passives.Overexert1;`
`Passives.Overexert2;`
`Passives.Overexert6;`

`Passives.PanicAttack;`

`Passives.ParasiteMutualism;`
`Passives.ParasiteMutualismTapeWormPills;`
`Passives.ParasiteParasitism;`

`Passives.Pure;`

`Passives.RebornToInHerImage;`
`Passives.RebornToInHisImage;`

`Passives.Skittish10;`
`Passives.Skittish2;`
`Passives.Skittish3;`
`Passives.Skittish;`

`Passives.Slippery;`

`Passives.Transfusion;`

`Passives.TwoFaced;`

`Passives.Unstable;`

`Passives.Withering;`