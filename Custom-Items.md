## Custom Item Example
```xml
<RulesElement name="Agrona Harbinger of the Maelstrom" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1004" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> The most precious instrument in the world for strife, war, and carnage. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Wondrous Item </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon" />
      <specific name="Item Slot" />
      <specific name="Requirement" />
      <specific name="Critical"> +8d6 damage </specific>
      <specific name="Special" />
      <specific name="Power"> Power (Encounter): Standard. As the wizard&apos;s illusory ambush power (Arcane Power, page 101), which is reproduced below. </specific>
      <specific name="Power"> Power (Daily * Teleportation): Move Action. Teleport yourself, an ally within 5 squares of you, and an enemy within 5 squares of you each 8 squares. </specific>
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Enhancement"> +8 attack rolls and damage rolls </specific>
      <specific name="Granted Powers"> ID_FMP_POWER_3214 </specific>
      <specific name="Property"> Bards can use this item as an implement for bard powers and bard paragon path powers. </specific>
      <specific name="Property"> After you hit an enemy with the illusory ambush power, when that enemy attacks while it&apos;s taking the penalty to attack rolls, it takes 11 psychic damage. </specific>
      <specific name="Property"> On a critical hit you teleport the target 8 squares. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="_ImplementForPower"> ID_FMP_CLASS_104,PP ID_FMP_CLASS_104(Bard) </specific>
      <specific name="_DisplayPowers"> ID_FMP_POWER_3214 </specific>
      <rules>
         <modify name="this" Field="_ImplementForPower" value="ID_FMP_CLASS_104,PP ID_FMP_CLASS_104(Bard)" />
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Agrona Harbinger of the Maelstrom" />
     <grant name="ID_FMP_POWER_3214" type="Power" />
      </rules>
</RulesElement>
```

The Magic Item Type sorts it into its proper list, and the three `ID_MSR_ITEM_SET_1` are used to identify it as part of an Item Set.

## Weapon that is part of an Item Set:
```xml
<RulesElement name="Riss the Gatekeeper" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1005" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> The edge of this weapon is so sharp that it seems to cut through the unseen forces separating the planes. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Weapon </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon"> Dagger </specific>
      <specific name="Item Slot" />
      <specific name="Requirement" />
      <specific name="Critical"> +5d6 damage </specific>
      <specific name="Special" />
      <specific name="Power" />
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Enhancement"> +5 attack rolls and damage rolls </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> While wielding this weapon, you can perform the Dimensional Rift Ability. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Riss the Gatekeeper" />
      </rules>
   </RulesElement>
```

Notice that the ID_MSR_ITEM_SET_1 Set Count will increase when this item is added to the inventory. This will allow item set benefits when you reach the required number of items.

## Item Set Example:
```xml
<RulesElement name="Ragnarok the World Breaker" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1000" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> The final destiny of the gods. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Weapon </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon"> Staff </specific>
      <specific name="Item Slot" />
      <specific name="Requirement" />
      <specific name="Critical"> +6d6 and 2d8 damage </specific>
      <specific name="Special" />
      <specific name="Power"> Power (Encounter): Standard. Make a ranged basic attack with this spear. On a hit, the target is also immobilized (save ends). The spear doesn&apos;t return to you until the immobilized effect on the target imposed by this weapon is ended. </specific>
      <specific name="Power"> Power (Daily): Free Action. Use this power when you hit with the weapon. Slide the target a number of squares equal to the weapon&apos;s enhancement bonus. </specific>
      <specific name="Power"> Power (Daily * Thunder): Free Action. Use this power when you would push one or more creatures with one of your powers. Instead of pushing those creatures, knock them prone and deal xd6 thunder damage to each one, where x equals the number of squares you would normally push each one. </specific>
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Enhancement"> +8 attack rolls and damage rolls </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> Each time you hit with this weapon in melee, your target takes a cumulative –1 penalty to AC. The target can make a saving throw to end the entire penalty, but it can receive the penalty again with future attacks. </specific>
      <specific name="Property"> When you use a power with the weapon keyword that slides a target, you can add this weapon&apos;s enhancement bonus to the number of squares the target slides, and the target is knocked prone. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Ragnarok the World Breaker" />
      </rules>
   </RulesElement>
 
   <RulesElement name="Bishomonten the Divine Judgment" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1001" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> The divine treasure that both guards and gives away. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Weapon </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon"> Longsword </specific>
      <specific name="Item Slot" />
      <specific name="Requirement" />
      <specific name="Critical"> +7d6 damage </specific>
      <specific name="Special" />
      <specific name="Power"> Power (Daily): Free. Negate a target&apos;s regeneration for the duration of the encounter. </specific>
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Enhancement"> +7 attack rolls and damage rolls </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> Overcomes all resistances and inflicts all weaknesses. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Bishomonten the Divine Judgment" />
      </rules>
   </RulesElement>
 
   <RulesElement name="Phlegethon" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1002" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor>  A stream of fire coils round this blade and flows into the depths. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Weapon </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon"> Short sword </specific>
      <specific name="Item Slot" />
      <specific name="Requirement" />
      <specific name="Critical"> +6d6 damage </specific>
      <specific name="Special" />
      <specific name="Power"> Power (Daily): Minor Action. You have combat advantage against the next creature you attack with this weapon on this turn. </specific>
      <specific name="Power"> Power (At-Will * Fire): Free Action. All damage dealt by this weapon is fire damage. Another free action returns the damage to normal.
Power (Daily * Fire): Free Action. Use this power when you hit with the weapon. Deal 1d6 fire damage, and the target takes ongoing 5 fire damage (save ends). </specific>
      <specific name="Power"> Power (Daily * Fire): Minor Action. The next ranged basic attack you make with this weapon before the end of your turn becomes a burst 1 centered on the target. Use your normal attack bonus for the basic attack, but against Reflex. Instead of normal damage, each target hit takes ongoing 5 fire damage (save ends). </specific>
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Enhancement"> +6 attack rolls and damage rolls </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> On a critical hit you deal +2d8 damage instead of +2d6 if you have combat advantage. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Phlegethon" />
      </rules>
   </RulesElement>
 
   <RulesElement name="Cocytus" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1003" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor>  The blade of ice and wailing. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Weapon </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon"> Short sword </specific>
      <specific name="Item Slot" />
      <specific name="Requirement" />
      <specific name="Critical"> +6d6 damage </specific>
      <specific name="Special" />
      <specific name="Power"> Power (Daily): Minor Action. You have combat advantage against the next creature you attack with this weapon on this turn. </specific>
      <specific name="Power"> Power (At-Will * Cold): Free Action. All damage dealt by this weapon is cold damage. Another free action returns the damage to normal.
Power (Daily * Cold): Free Action. Use this power when you hit with the weapon. Deal 1d6 cold damage, and the target takes ongoing 5 cold damage (save ends). </specific>
      <specific name="Power"> Power (Daily * Cold): Minor Action. The next ranged basic attack you make with this weapon before the end of your turn becomes a burst 1 centered on the target. Use your normal attack bonus for the basic attack, but against Reflex. Instead of normal damage, each target hit takes ongoing 5 cold damage (save ends). </specific>
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Enhancement"> +6 attack rolls and damage rolls </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> On a critical hit you deal +2d8 damage instead of +2d6 if you have combat advantage. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Cocytus" />
      </rules>
   </RulesElement>
<RulesElement name="Cloak of the Godslayer" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1006" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> This cloak is made from the skin of a slain god, and tingles with energy </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Neck Slot Item </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon" />
      <specific name="Item Slot"> Neck </specific>
      <specific name="Requirement" />
      <specific name="Critical" />
      <specific name="Special" />
      <specific name="Power"> Power (Daily * Teleportation): Free. Trigger: You reduce
an enemy to 0 hit points. Effect: You can teleport one enemy 6 squares as a free action and make a melee basic attack against it. </specific>
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Enhancement"> +6 Fortitude, Reflex, and Will </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> When you use a daily power, you and each ally adjacent to you can shift 1 square as a free action. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Cloak of the Godslayer" />
         <statadd name="Fortitude Defense" value="+6" type="Enhancement" />
         <statadd name="Reflex Defense" value="+6" type="Enhancement" />
         <statadd name="Will Defense" value="+6" type="Enhancement" />
      </rules>
   </RulesElement>
 
   <RulesElement name="Claws of the Dead God" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1007" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> These gauntlets, crafted from the remains of a fallen god give you the strength of one. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Hands Slot Item </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon" />
      <specific name="Item Slot"> Hands </specific>
      <specific name="Requirement" />
      <specific name="Critical" />
      <specific name="Special" />
      <specific name="Power" />
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> These gauntlets give you a +2 item bonus to Strength. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="Claws of the Dead God" />
      </rules>
   </RulesElement>
 
   <RulesElement name="God Feet" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1008" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> These supple boots lend you a god&apos;s strength. </Flavor>
      <specific name="Level"> 30 </specific>
      <specific name="Gold"> 50000000 </specific>
      <specific name="Magic Item Type"> Feet Slot Item </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Armor" />
      <specific name="Weapon" />
      <specific name="Item Slot"> Feet </specific>
      <specific name="Requirement" />
      <specific name="Critical" />
      <specific name="Special" />
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> You gain a +6 item bonus to Athletics checks to jump, a +6 item bonus to Stealth, and a +6 item bonus to Endurance. </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="Athletics Misc" value="+6" type="item" />
         <statadd name="Stealth Misc" value="+6" type="item" />
         <statadd name="Endurance Misc" value="+6" type="item" />
         <statadd name="ID_MSR_ITEM_SET_1 Set Count" value="+1" type="God Feet" />
      </rules>
   </RulesElement>
```

## Item Set Elements:
These Elements are required for the Item Set to work properly. The Benefits will be granted after the required number of items have been added to the inventory. 
```xml
<RulesElement name="Godslaying Items" type="Item Set" internal-id="ID_MSR_ITEM_SET_1" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <specific name="Tier"> Epic </specific>
      <specific name="Lore"> History DC 7: These items are made from the carcasses of dead gods.
History DC 12: Brave adventurers of the past reached the point where they were more powerful than the gods. These items are carved from the corpses of dead gods they have slain, and when combined with others, will give you the power of the gods, so that you can rule in your own image.
History DC 17: The gods in which these items were created  from were minor gods, but whithin these items you can feel the potential to slay the mighty gods if you so desire. These items are instruments of your own making, and the power they grant will be in turn granted upon the planes.</specific>
      <specific name="Set Items"> ID_MSR_MAGIC_ITEM_1000,ID_MSR_MAGIC_ITEM_1001,ID_MSR_MAGIC_ITEM_1002,ID_MSR_MAGIC_ITEM_1003,ID_MSR_MAGIC_ITEM_1004,ID_MSR_MAGIC_ITEM_1005,ID_MSR_MAGIC_ITEM_1006,ID_MSR_MAGIC_ITEM_1007,ID_MSR_MAGIC_ITEM_1008 </specific>
      <specific name="Benefits"> ID_MSR_ITEM_SET_BENEFIT_9,ID_MSR_ITEM_SET_BENEFIT_10 </specific>
These items represent the pinnacle of magical items found in the planes, as they were created from the corpses of the dead creators themselves. They grant the ultimate power to those who can weild them.
   </RulesElement>
 
   <RulesElement name="Godslaying Items (3)" type="Item Set Benefit" internal-id="ID_MSR_ITEM_SET_BENEFIT_9" source="MustacheRide" revision-date="x/x/x" >
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Piece Count"> 3 </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
      <rules>
         <statadd name="attack rolls" value="+6" condition="when you&apos;re adjacent to three or more enemies you can see" />
      </rules>
When you&apos;re adjacent to three or more enemies you can see, you gain a +6 bonus to attack rolls.
   </RulesElement>
   <RulesElement name="Godslaying Items (5)" type="Item Set Benefit" internal-id="ID_MSR_ITEM_SET_BENEFIT_10" source="MustacheRide" revision-date="x/x/x" >
      <specific name="_Item_Set_ID"> ID_MSR_ITEM_SET_1 </specific>
      <specific name="Piece Count"> 5 </specific>
      <specific name="_SupportsID"> ID_MSR_ITEM_SET_1 </specific>
You can use the Dimensional Rift ability at-will, and do not need to roll skill checks to do so. Also, you have the power of the gods, and can spend your second wind as a free action.
   </RulesElement>
```
 At this time it is not possible to add new item categories to the character builder. You must try and fit everything in to the already existing categories available.

> Just wanted to add, if you are creating an item set that includes a holy symbol make sure the line for Item slot says nothing. Otherwise the Holy Symbol does not get added to the set count. -IppoMakin

## Custom Tattoo:
```xml
<RulesElement name="I Heart Mom Tattoo (heroic tier)" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_300" source="Mustache's Demented Mind" revision-date="x/x/x" >
      <Flavor> This tattoo shows a big heart with "I LOVE MOM" crudely written over it. </Flavor>
      <specific name="Level"> 8 </specific>
      <specific name="Gold"> 3400 </specific>
      <specific name="Magic Item Type"> Wondrous Item </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID" />
      <specific name="Armor" />
      <specific name="Weapon" />
      <specific name="Item Slot"> Tattoo </specific>
      <specific name="Requirement" />
      <specific name="Critical" />
      <specific name="Special" />
      <specific name="Power" />
      <specific name="_Rarity"> Uncommon </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> When you drop to 0 hit points, your mother comes barreling out of nowhere and clobbers the enemy that downed you with a rolling pin, leaving it unconscious. She then vanishes before you awake. </specific>
   </RulesElement>
```

## Custom Shield 
```xml
<RulesElement name="Barn Door" type="Magic Item" internal-id="ID_MSR_MAGIC_ITEM_1337" source="Mustache's Demented Mind" revision-date="9/21/2010 2:24:14 PM" >
      <Flavor> You couldn't hit the side of this large wooden shield I'm holding. </Flavor>
      <specific name="Level"> 13 </specific>
      <specific name="Gold"> 17000 </specific>
      <specific name="Magic Item Type"> Arms Slot Item </specific>
      <specific name="Tier" />
      <specific name="_Item_Set_ID" />
      <specific name="Armor" />
      <specific name="Weapon" />
      <specific name="Item Slot"> Arms </specific>
      <specific name="Requirement" />
      <specific name="Critical" />
      <specific name="Special" />
      <specific name="Power"> Power (Daily): Immediate Reaction. Trigger: A ranged attack misses you. Effect: The triggering enemy takes a -2 penalty to attack rolls for attacks that include you as a target until the end of your next turn. </specific>
      <specific name="_Rarity"> Common </specific>
      <specific name="Granted Powers" />
      <specific name="Property"> You gain resist 10 to all damage from ranged attacks. </specific>
      <specific name="_IsEnchant"> Shield </specific>
      <rules>
         <statadd name="Barn Door" value="+5" />
         <statadd name="resist:ranged" value="+Barn Door" type="resist" />
      </rules>
   </RulesElement>
```