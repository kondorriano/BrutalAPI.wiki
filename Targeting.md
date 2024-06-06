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
