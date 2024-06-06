So. You are creating some abilities. Giving it a cool name and description, adding some cool effects.
But way! Where do the effects target?
This class is a helper to use the Targeting the game uses. Or even creating new ones.

Whenever your ability is targeting something, it can target a Unit or a Slot. 99% of the time you want to target a Unit, but Field Effects might try to target just a Slot.

Anyways, there are different types of Targeting scripts:

### Targeting By Slot Index
This one is the most common one. It can target ally or opponent slots surrounding the Unit that is using the ability.
Here are all the In-Game options you can use for Self slots:

`Targeting.Slot_SelfSlot;`
`Targeting.Slot_SelfAndLeft;`
`Targeting.Slot_SelfAndRight;`
`Targeting.Slot_SelfAndSides;`
`Targeting.Slot_SelfAndFarRight;`
`Targeting.Slot_SelfAndFarSides;`

Here are Ally Slots:

`Targeting.Slot_AllyLeft;`
`Targeting.Slot_AllyRight;`
`Targeting.Slot_AllySides;`
`Targeting.Slot_AllyFarSides;`
`Targeting.Slot_AlliesAllLefts;`
`Targeting.Slot_AlliesAllRights;`
`Targeting.Slot_AllyRightAndFarRight;`
`Targeting.Slot_AllySidesAndFarRight;`
`Targeting.Slot_AllySidesAndFarSides;`

Opponent Slots:

`Targeting.Slot_Front;`
`Targeting.Slot_FrontAndRight;`
`Targeting.Slot_FrontAndSides;`
`Targeting.Slot_FrontAndRightAndFarRight;`
`Targeting.Slot_FrontAndFarSides;`
`Targeting.Slot_FrontAndSidesAndFarSides;`
`Targeting.Slot_Front_ThenAllRights_ThenAllLefts;`

`Targeting.Slot_OpponentLeft;`
`Targeting.Slot_OpponentSides;`
`Targeting.Slot_OpponentRight;`
`Targeting.Slot_OpponentAllLefts;`
`Targeting.Slot_OpponentAllRights;`
`Targeting.Slot_OpponentAllSlots;`
`Targeting.Slot_OpponentFarRight;`
`Targeting.Slot_OpponentFarSides;`
`Targeting.Slot_OpponentSidesAndFarSides;`
`Targeting.Slot_OpponentFarSidesAndFartherSides;`

And finally, whenever you try to select you own Slot, the Targeting only gives you the first slot your Unit occupies. But maybe a big enemy wants to shield all its slots. In such cases you can use these ones:

`Targeting.Slot_SelfAll;`
`Targeting.Slot_SelfAll_AndLeft;`
`Targeting.Slot_SelfAll_AndSides;`
`Targeting.Slot_SelfAll_AndSidesAndFarSides;`
`Targeting.Slot_AllyAllSlots;`

### Targeting By Unit Side
Ok, that was nice, but it is not useful if you want to target all possible Units in combat or similar.
This type of Targeting takes care of targeting groups of units. Here are all the options:

`Targeting.Unit_AllAllies;`
`Targeting.Unit_AllAllySlots;`
`Targeting.Unit_OtherAllies;`
`Targeting.Unit_OtherAlliesSlots;`
`Targeting.Unit_AllOpponents;`
`Targeting.Unit_AllOpponentSlots;`

### Targeting All Units
Just in case, you evil modders want to target everything on the field here is this option:

`Targeting.AllUnits;`

### Generic Targeting
You want more? Here is the option to target slots dependant on the combat field. You can make abilities always target the middle positions, for example.
We don't use them as much in game so there are only these two In-Game options:

`Targeting.Generic_Ally_Middle;`
`Targeting.Generic_Opponent_Middle;`

Although at the end of this page you have functions to create your own!

### Big Unit Targeting
So. Roids has an ability to punch the Front Opponent on the Right and another to punch Front-Left. You cannot do this kind of targeting with the other options. Here is where you will be able to manage that

`Targeting.BigEnemy_Front_Offset_0;` (Front-First slot from the left) (Front-Left for Roids) 

`Targeting.BigEnemy_Front_Offset_1;` (Front-Second slot from the left) (Front-Right for Roids; but would be Front-Center for Mobius, for example)

`Targeting.BigEnemy_Front_Offset_0and2;` (Front-First and Front-Third from the left) (Front-Left and Front-Right for Xiphactinus) 

### Creating your own Targeting options
Not all the possible target options are listed above, only the ones used In-Game. So if you want to create new ones here is how:

* Use `Targeting.GenerateSlotTarget(int[] slots, bool targetAllies = false, bool getAllSelfSlots = false);` for the "Targeting By Slot Index" type.
  * "slots" are the position you want to target relative to the Unit that uses the ability. 0 is yourself or Front, 1 is right, -1 is left, etc
  * "targetAllies" to target your own team or the opposing
  * "getAllSelfSlots" in case you are targeting yourself and want to target all your slots. Good for Field effects.

* Use `Targeting.GenerateGenericTarget(int[] genericSlots, bool targetAllies = false);` for the "Generic Targeting" type.
  * "genericSlots" are the slots you want to target. They go from (leftmost slot) 0 to 4 (rightmost slot)
  * "targetAllies "to target your own team or the opposing

* Use `Targeting.GenerateBigUnitSlotTarget(int[] frontalUnitOffsets, int[] pointerDirections = null);` for the  "Big Unit Targeting" type.
  * "pointerDirections" you normally want to set this up to 0, that means to aim at the front and use the offsets. But using 1 (right), -1 (left) or others could let you set more targets apart from the frontal ones
  * "frontalUnitOffsets" use 0 and 1 for Size 2 enemies; 0, 1 and 2 for size 3; 0,1,2,3 size 4; 0,1,2,3,4 size 5 (but at this point just use generic)

