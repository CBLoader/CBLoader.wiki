```xml
<RulesElement name="Corgi" type="Race" internal-id="ID_TGW_RACE_100" source="TGWiki" revision-date="8/27/2010 12:39:05 PM" >
<Prereqs> ~CORGI </Prereqs>
<Flavor> What a cuddly widdle puppy </Flavor>
<specific name="Size"> Small </specific>
<specific name="Speed"> 6 squares </specific>
<specific name="Characteristics"> Brave, curious, friendly, caring, loyal </specific>
<specific name="Physical Qualities"> Corgis stand about 3 feet tall and weigh about 50 pounds. They look like the dog under your desk. Yes, that one chewing on your slippers. </specific>
<specific name="Playing"> Corgis are energetic, fun loving free spirits, found almost anywhere there are people and settlements. Wandering Corgi are friendly and helpful, and fellow travelers take them as a sign of good luck. Depending on the individual, Corgis can be extremely hard-working or lackadaisical vagabonds who wish nothing more than to sleep under a shady tree. Above all Corgis are caring, loyal, and curious to a fault. </specific>
<specific name="Vision"> Low-Light </specific>
<specific name="Average Height"> 2&apos; 8&quot;-3&apos; 0&quot; </specific>
<specific name="Average Weight"> 25-38 lb. </specific>
<specific name="Ability Scores"> +2 Charisma, +2 Dexterity or +2 Wisdom </specific>
<specific name="Languages"> Canine, Common </specific>
<specific name="Skill Bonuses"> +2 Bluff, +2 Nature </specific>
<specific name="Male Names" />
<specific name="Female Names" />
<specific name="Short Description"> Its a dog. </specific>
<specific name="Racial Traits"> ID_TGW_RACIAL_TRAIT_5000, ID_TGW_RACIAL_TRAIT_5001, ID_TGW_RACIAL_TRAIT_5002 </specific>
<rules>
<grant name="ID_INTERNAL_GRANTS_CORGI" type="Grants" />
<statadd name="Speed" value="+6" />
<textstring name="Average Height" value="2&apos; 8&quot;-3&apos; 0&quot;" />
<textstring name="Average Weight" value="25-38 lb." />
<textstring name="Size" value="Small" />
<select type="Race Ability Bonus" number="1" Category="Dexterity|Wisdom" />
</rules>
 
 
Play a Corgi if you want ...
- to be adorable
 
</RulesElement>
```
Elements granted to Race at time of creation:

```xml
<RulesElement name="Corgi" type="Grants" internal-id="ID_INTERNAL_GRANTS_CORGI" source="TGWiki" >
<specific name="_SupportsID"> ID_TGW_RACE_100 </specific>
<rules>
<grant name="ID_INTERNAL_SIZE_SMALL" type="Size" />
<grant name="ID_INTERNAL_VISION_LOW-LIGHT" type="Vision" />
<grant name="ID_TGW_RACIAL_TRAIT_5000" type="Racial Trait" />
<grant name="ID_TGW_RACIAL_TRAIT_5001" type="Racial Trait" />
<grant name="ID_TGW_RACIAL_TRAIT_5002" type="Racial Trait" />
<grant name="ID_INTERNAL_RACE_ABILITY_BONUS_CHARISMA" type="Race Ability Bonus" />
<grant name="ID_FMP_LANGUAGE_1" type="Language" />
<grant name="ID_TGW_LANGUAGE_100" type="Language" />
<grant name="ID_INTERNAL_RACIAL_TRAIT_BLUFF_BONUS" type="Racial Trait" />
<grant name="ID_INTERNAL_RACIAL_TRAIT_NATURE_BONUS" type="Racial Trait" />
</rules>
</RulesElement>
```

Racial Traits granted at time of creation:
```xml
<RulesElement name="Guard Dog" type="Racial Trait" internal-id="ID_TGW_RACIAL_TRAIT_5000" source="TGWiki" revision-date="x/x/x" >
<specific name="Short Description"> You gain a +5 racial bonus to saving throws against fear. </specific>
<specific name="Level"> 1 </specific>
<rules>
<statadd name="Saving Throws" value="+5" type="Racial" condition="against fear" />
</rules>
You gain a +5 racial bonus to saving throws against fear.
</RulesElement><RulesElement name="Occasional Quadruped" type="Racial Trait" internal-id="ID_TGW_RACIAL_TRAIT_5001" source="TGWiki" revision-date="x/x/x" >
<specific name="Short Description"> You can carry, push and drag 25% more weight for your Strength, just like a quadruped. </specific>
<specific name="Level"> 1 </specific>
 
You can carry, push and drag 25 percent more weight for your Strength, just like a quadruped.
</RulesElement><RulesElement name="Good Dog Racial Power" type="Racial Trait" internal-id="ID_TGW_RACIAL_TRAIT_5002" source="TGWiki" revision-date="x/x/x" >
<specific name="Short Description" />
<specific name="Level"> 1 </specific>
<specific name="_PARSED_SUB_FEATURES"> ID_TGW_RACIAL_TRAIT_4998, ID_TGW_RACIAL_TRAIT_4999 </specific>
<rules>
<select type="Racial Trait" number="1" Category="Good Dog Racial Power" />
</rules>
Once per encounter, you can use either the puppy eyes or valiant bark power.
</RulesElement><RulesElement name="Puppy Eyes" type="Racial Trait" internal-id="ID_TGW_RACIAL_TRAIT_4998" source="TGWiki" revision-date="x/x/x" >
<Category> ID_TGW_RACIAL_TRAIT_5002 </Category>
<specific name="Short Description"> You can use puppy eyes as an encounter power. </specific>
<specific name="Level"> 1 </specific>
<specific name="Powers"> ID_TGW_POWER_80000 </specific>
<specific name="type"> Encounter </specific>
<specific name="Class" />
<specific name="_DisplayPowers"> ID_TGW_POWER_80000 </specific>
<rules>
<grant name="ID_TGW_POWER_80000" type="Power" />
</rules>
You can use puppy eyes as an encounter power.
</RulesElement><RulesElement name="Valiant Bark" type="Racial Trait" internal-id="ID_TGW_RACIAL_TRAIT_4999" source="TGWiki" revision-date="x/x/x" >
<Category> ID_TGW_RACIAL_TRAIT_5002 </Category>
<specific name="Short Description"> You can use valiant bark as an encounter power. </specific>
<specific name="Level"> 1 </specific>
<specific name="Powers"> ID_TGW_POWER_80001 </specific>
<specific name="type"> Encounter </specific>
<specific name="Class" />
<specific name="_DisplayPowers"> ID_TGW_POWER_80001 </specific>
<rules>
<grant name="ID_TGW_POWER_80001" type="Power" />
</rules>
You can use valiant bark as an encounter power.
</RulesElement><RulesElement name="Puppy Eyes" type="Power" internal-id="ID_TGW_POWER_80000" source="TGWiki" revision-date="x/x/x" >
<Category> ID_TGW_RACIAL_TRAIT_4998,ID_INTERNAL_CATEGORY_ENCOUNTER_USAGE,ID_INTERNAL_CATEGORY_IMMEDIATE_INTERRUPT,ID_INTERNAL_CATEGORY_MISS </Category>
<Prereqs> Unselectable </Prereqs>
<Flavor> You are just too adorable to hit. </Flavor>
<specific name="Power Usage"> Encounter </specific>
<specific name="_SkillPower" />
<specific name="Display"> Corgi Racial Power </specific>
<specific name="Action Type"> Immediate Interrupt </specific>
<specific name="Attack Type"> Personal </specific>
<specific name="Trigger"> You are hit by a close attack or a melee attack </specific>
<specific name="Target"> The attacking creature </specific>
<specific name="Attack"> Charisma +2 vs. Will </specific>
<specific name="Hit"> The target's attack fails without expending their power. </specific>
<specific name="Miss"> The target's attack hits you. </specific>
<specific name="_Associated Feats" />
<specific name="_ParentFeature"> ID_TGW_RACIAL_TRAIT_4998 </specific>
</RulesElement><RulesElement name="Valiant Bark" type="Power" internal-id="ID_TGW_POWER_80001" source="TGWiki" revision-date="x/x/x" >
<Category> ID_TGW_RACIAL_TRAIT_4999,ID_INTERNAL_CATEGORY_ENCOUNTER_USAGE,ID_INTERNAL_CATEGORY_MINOR_ACTION </Category>
<Prereqs> Unselectable </Prereqs>
<Flavor> Your bark is worse than your bite. </Flavor>
<specific name="Power Usage"> Encounter </specific>
<specific name="_SkillPower" />
<specific name="Display"> Corgi Racial Power </specific>
<specific name="Action Type"> Minor Action </specific>
<specific name="Attack Type"> Close burst 3 </specific>
<specific name="Target"> Each enemy in burst </specific>
<specific name="Attack"> Wisdom + 2 vs. Will, or Charisma + 2 vs. Will </specific>
<specific name="Hit"> The target takes a -1 penalty to attack rolls until the end of your next turn.
Increase to +4 bonus and -2 penalty at 11th level, and to +6 bonus and -3 penalty at 21st level. </specific>
<specific name="Special"> When you create your character, choose Wisdom or Charisma as the ability score you use when making attack rolls with this power. This choice remains throughout your character's life and does not change the power's other effects. </specific>
<specific name="_Associated Feats" />
<specific name="_ParentFeature"> ID_TGW_RACIAL_TRAIT_4999 </specific>
<rules>
<select type="Racial Trait" number="1" Category="Valiant Bark,Ability Choice" >
Valiant Bark Key Ability
</select>
</rules>
</RulesElement><RulesElement name="Valiant Bark Wisdom" type="Racial Trait" internal-id="ID_INTERNAL_RACIAL_TRAIT_VALIANT_BARK_WISDOM" source="TGWiki" >
<Category> Valiant Bark,Ability Choice </Category>
<specific name="Short Description"> Use WIS for Valiant Bark </specific>
<specific name="_SupportsID"> ID_TGW_POWER_80001 </specific>
You use Wisdom as your key ability with &lt;i&gt;valiant bark&lt;/i&gt;.
</RulesElement>
<RulesElement name="Valiant Bark Charisma" type="Racial Trait" internal-id="ID_INTERNAL_RACIAL_TRAIT_VALIANT_BARK_CHARISMA" source="TGWiki" >
<Category> Valiant Bark,Ability Choice </Category>
<specific name="Short Description"> Use CHA for Valiant Bark </specific>
<specific name="_SupportsID"> ID_TGW_POWER_80001 </specific>
You use Charisma as your key ability with &lt;i&gt;valiant bark&lt;/i&gt;.
</RulesElement>
```
Racial Feats (Heroic Tier):
```xml
<RulesElement name="Adorable by Association" type="Feat" internal-id="ID_TGW_FEAT_6000" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
You grant allies within 5 squares of you a +1 bonus to Diplomacy checks and Bluff checks.
</RulesElement>
<RulesElement name="Ankle Biter" type="Feat" internal-id="ID_TGW_FEAT_6001" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, rogue, Sneak Attack class feature </Prereqs>
<print-prereqs> Corgi, rogue, Sneak Attack class feature </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When you hit a Large or larger enemy and would deal Sneak Attack damage against that target, you can forgo rolling Sneak Attack damage and instead cause the target to be slowed until the end of your next turn. Using this option counts as using Sneak Attack for the round.
</RulesElement><RulesElement name="Beastkind" type="Feat" internal-id="ID_TGW_FEAT_6002" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, ranger, Beast Mastery class feature, valiant bark racial power </Prereqs>
<print-prereqs> Corgi, ranger, Beast Mastery class feature, valiant bark racial power </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
Your beast companion can act as the origin square for your valiant bark racial power.
</RulesElement><RulesElement name="Claw Fighter" type="Feat" internal-id="ID_TGW_FEAT_6003" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
You possess vicious claws, which you can use as weapons with a +3 proficiency bonus and 1d6 damage. For purpose of powers and feats, you can treat your claws as light blades, and you are considered to have a weapon in each hand. You may enchant and disenchant your claws. When you disenchant your claws, they do not turn to dust.
</RulesElement><RulesElement name="Dog Caster" type="Feat" internal-id="ID_TGW_FEAT_6004" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, any arcane class </Prereqs>
<print-prereqs> Corgi, any arcane class </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When you use an arcane encounter attack power, you can shift 2 squares before or after the action.
</RulesElement><RulesElement name="Dogged Determination" type="Feat" internal-id="ID_TGW_FEAT_6005" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, any martial class </Prereqs>
<print-prereqs> Corgi, any martial class </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
You gain a +1 bonus to Will if all your martial encounter attack powers are expended.
</RulesElement><RulesElement name="Faithful Hound" type="Feat" internal-id="ID_TGW_FEAT_6006" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, any divine class </Prereqs>
<print-prereqs> Corgi, any divine class </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When you use your valiant bark racial power, you may spend a healing surge.
</RulesElement><RulesElement name="Harmonious Howling" type="Feat" internal-id="ID_TGW_FEAT_6007" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, bard </Prereqs>
<print-prereqs> Corgi, bard </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
<rules>
<statadd name="attack rolls" value="+1" requires="!Implement" />
</rules>
You gain a +1 bonus to attack rolls for bard powers when not using an implement.
</RulesElement><RulesElement name="Keen Senses" type="Feat" internal-id="ID_TGW_FEAT_6008" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
You gain a +5 feat bonus to Perception checks made to track and to Insight checks made to penetrate an illusion or disguise. You can use this bonus during a skill challenge if you can convince the DM that scent is relevant to the check.
</RulesElement><RulesElement name="Pack Leader" type="Feat" internal-id="ID_TGW_FEAT_6009" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, any leader class </Prereqs>
<print-prereqs> Corgi, any leader class </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
Adjacent allies gain a +1 bonus to attack rolls.
</RulesElement><RulesElement name="Thick Coat" type="Feat" internal-id="ID_TGW_FEAT_6010" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
<rules>
<statadd name="Thick Coat" value="+HALF-LEVEL" />
<statadd name="Thick Coat" value="+5" />
<statadd name="resist:cold" value="+Thick Coat" type="resist" />
</rules>
You have resist cold 5 + one-half your level.
</RulesElement><RulesElement name="Underdog" type="Feat" internal-id="ID_TGW_FEAT_6011" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
<rules>
<statadd name="AC" value="+1" type="Feat" condition="against the attacks of Large or larger foes" />
<statadd name="Reflex Defense" value="+1" type="Feat" condition="against the attacks of Large or larger foes" />
</rules>
You gain a +1 bonus to AC and Reflex defense against the attacks of Large or larger foes.
</RulesElement><RulesElement name="Wild Nature" type="Feat" internal-id="ID_TGW_FEAT_6012" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, druid </Prereqs>
<print-prereqs> Corgi, druid </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When you hit an enemy within 3 squares of you with a druid encounter or daily power, you gain a +2 feat bonus to Will until the start of your next turn.
</RulesElement><RulesElement name="Wolf Lineage" type="Feat" internal-id="ID_TGW_FEAT_6013" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi, any primal class </Prereqs>
<print-prereqs> Corgi, any primal class </print-prereqs>
<specific name="Tier"> Heroic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
<rules>
<statadd name="Wolf Lineage" value="+2" />
<statadd name="Wolf Lineage" value="+2" requires="Paragon Tier" />
<statadd name="Wolf Lineage" value="+2" requires="Epic Tier" />
<statadd name="damage rolls" value="+Wolf Lineage" condition="against bloodied enemies marked by you" />
</rules>
You gain a +2 feat bonus to damage rolls against bloodied enemies. This increases to +4 at 11th level, and +6 at 21st level.
</RulesElement>
```
Racial Feats (Paragon Tier):
```xml
<RulesElement name="Abrupt Betrayal" type="Feat" internal-id="ID_TGW_FEAT_6014" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 11th level, corgi, puppy eyes racial power; Paragon Tier </Prereqs>
<print-prereqs> 11th level, corgi, puppy eyes racial power </print-prereqs>
<specific name="Tier"> Paragon </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When an attack fails to hit you because of your puppy eyes racial power, you can make a basic melee attack against the triggering enemy as an free action.
</RulesElement><RulesElement name="Dashing Chaser" type="Feat" internal-id="ID_TGW_FEAT_6015" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 11th level, corgi, Dex 16; Paragon Tier </Prereqs>
<print-prereqs> 11th level, corgi, Dex 16 </print-prereqs>
<specific name="Tier"> Paragon </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
<rules>
<statadd name="Speed" value="+1" type="Feat" />
</rules>
You gain a +1 racial bonus to your speed.
</RulesElement><RulesElement name="Hounding Their Heels" type="Feat" internal-id="ID_TGW_FEAT_6016" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 11th level, corgi; Paragon Tier </Prereqs>
<print-prereqs> 11th level, corgi </print-prereqs>
<specific name="Tier"> Paragon </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When you bloody an adjacent foe, you can choose to deal an extra 1d6 + Strength modifier damage against the target.
</RulesElement><RulesElement name="Improved Puppy Eyes" type="Feat" internal-id="ID_TGW_FEAT_6017" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 11th level, corgi, puppy eyes racial power; Paragon Tier </Prereqs>
<print-prereqs> 11th level, corgi, puppy eyes racial power </print-prereqs>
<specific name="Tier"> Paragon </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
<rules>
<modify name="Puppy Eyes" type="Power" Field="Improved Puppy Eyes" value="you gain combat advantage over the triggering enemy until the end of your next turn." />
</rules>
When you use your puppy eyes racial power, you gain combat advantage over the triggering enemy until the end of your next turn.
</RulesElement><RulesElement name="Underfoot" type="Feat" internal-id="ID_TGW_FEAT_6018" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 11th level, corgi; Paragon Tier </Prereqs>
<print-prereqs> 11th level, corgi </print-prereqs>
<specific name="Tier"> Paragon </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
You can move through the space of a creature two or more sizes larger than you (Large or larger) without provoking opportunity attacks from that creature. You don't provoke when you leave an adjacent square to enter the target creature's space, or when you leave the target creature's space to enter an adjacent square. You still provoke attacks from other creatures. You can't end your move in another creature's space.
</RulesElement><RulesElement name="Valiant Heart" type="Feat" internal-id="ID_TGW_FEAT_6019" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 11th level, corgi, cleric; Paragon Tier </Prereqs>
<print-prereqs> 11th level, corgi, cleric </print-prereqs>
<specific name="Tier"> Paragon </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
If you have not yet used your racial power in an encounter, as a free action you can expend valiant bark to regain one use of your healing word power. If you do so, you don't gain the normal effect of valiant bark.
</RulesElement>
```
Racial Feats (Epic Tier):
```xml
<RulesElement name="Perfect Senses" type="Feat" internal-id="ID_TGW_FEAT_6020" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 21st level, corgi, trained in Perception; Epic Tier </Prereqs>
<print-prereqs> 21st level, corgi, trained in Perception </print-prereqs>
<specific name="Tier"> Epic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
You ignore concealment and total concealment when attacking creatures that are within 2 squares of you. You also don't need to make Perception checks to determine the location of invisible creatures that are within 2 squares of you.
</RulesElement><RulesElement name="Scrapper" type="Feat" internal-id="ID_TGW_FEAT_6021" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 21st level, corgi, Con 17; Epic Tier </Prereqs>
<print-prereqs> 21st level, corgi, Con 17 </print-prereqs>
<specific name="Tier"> Epic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
You can use your second wind as a minor action.
</RulesElement><RulesElement name="Superior Puppy Eyes" type="Feat" internal-id="ID_TGW_FEAT_6022" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 21st level, corgi, puppy eyes racial power; Epic Tier </Prereqs>
<print-prereqs> 21st level, corgi, puppy eyes racial power </print-prereqs>
<specific name="Tier"> Epic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
<rules>
<modify name="Puppy Eyes" type="Power" Field="Superior Puppy Eyes" value="you can choose for the interrupted attack to hit an enemy adjacent to you instead, provided that enemy is not already affected by the attack." />
</rules>
When you use your puppy eyes racial power, you can choose for the interrupted attack to hit an enemy adjacent to you instead, provided that enemy is not already affected by the attack.
</RulesElement><RulesElement name="Unstoppable Dashing" type="Feat" internal-id="ID_TGW_FEAT_6023" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 21st level, corgi, any martial class; Epic Tier </Prereqs>
<print-prereqs> 21st level, corgi, any martial class </print-prereqs>
<specific name="Tier"> Epic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When you charge, you can choose to make an encounter melee attack power instead of a melee basic attack.
</RulesElement><RulesElement name="Valiant Warrior" type="Feat" internal-id="ID_TGW_FEAT_6024" source="TGWiki" revision-date="x/x/x" >
<Prereqs> 21st level, corgi, Cha 17; Epic Tier </Prereqs>
<print-prereqs> 21st level, corgi, Cha 17 </print-prereqs>
<specific name="Tier"> Epic </specific>
<specific name="Short Description" />
<specific name="Special" />
<specific name="type" />
<specific name="Associated Power Info" />
<specific name="Associated Powers" />
When you are first bloodied in an encounter, you regain the use of the valiant bark racial power if you have used it during this encounter.
</RulesElement>
```
Racial Backgrounds:
```xml
<RulesElement name="Corgi - Faithful Retainer" type="Background" internal-id="ID_TGW_BACKGROUND_997" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="type"> Racial </specific>
<specific name="Common Knowledge"> You were born into service as a squire or servant to a noble house. Did you like working for your master? Were you a good dog? Did you dream of greater things? Perhaps you were taught what you know by your doting patron. Or were your studies or your training done in secret? </specific>
<specific name="Benefit" />
<specific name="Short Description" />
<specific name="Campaign"> General </specific>
<specific name="Associated Skills"> Diplomacy, Endurance, Insight </specific>
<specific name="Associated Languages" />
<rules>
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_DIPLOMACY" type="Background Association" />
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_ENDURANCE" type="Background Association" />
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_INSIGHT" type="Background Association" />
</rules>
</RulesElement><RulesElement name="Corgi - Feral and Free" type="Background" internal-id="ID_TGW_BACKGROUND_998" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="type"> Racial </specific>
<specific name="Common Knowledge"> You were born out in the wilderness, and so you are more in tune with your animal nature. Is this your first time among civilised people? Do you dislike cities, or find them fascinating? Perhaps you were born in the Feywild itself, and have an understanding of the fey races. You might get on exceptionally well with primal classes, even if you are not one yourself. </specific>
<specific name="Benefit" />
<specific name="Short Description" />
<specific name="Campaign"> General </specific>
<specific name="Associated Skills"> Nature, Perception </specific>
<specific name="Associated Languages"> Giant, Goblin </specific>
<rules>
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_NATURE" type="Background Association" />
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_PERCEPTION" type="Background Association" />
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_GIANT" type="Background Association" />
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_GOBLIN" type="Background Association" />
</rules>
</RulesElement><RulesElement name="Corgi - Stray Dog" type="Background" internal-id="ID_TGW_BACKGROUND_999" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<specific name="type"> Racial </specific>
<specific name="Common Knowledge"> You raised yourself on the streets of a bustling city. Did you have to steal food to survive? Are you naturally good at slipping through packed crowds? Did you make enemies during your time as a stray? Did your life on the streets give you the skills you needed to become who you are? </specific>
<specific name="Benefit" />
<specific name="Short Description" />
<specific name="Campaign"> General </specific>
<specific name="Associated Skills"> Streetwise, Thievery </specific>
<specific name="Associated Languages" />
<rules>
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_STREETWISE" type="Background Association" />
<grant name="ID_INTERNAL_BACKGROUND_ASSOCIATION_THIEVERY" type="Background Association" />
</rules>
</RulesElement>
```
Racial Paragon Path:
```xml
<RulesElement name="Dog of War" type="Paragon Path" internal-id="ID_TGW_PARAGON_PATH_800" source="TGWiki" revision-date="x/x/x" >
<Prereqs> Corgi </Prereqs>
<print-prereqs> Corgi </print-prereqs>
<Flavor> You! That way! You! This way! Arf </Flavor>
<specific name="Class Features"> ID_TGW_CLASS_FEATURE_4000, ID_TGW_CLASS_FEATURE_4001, ID_TGW_CLASS_FEATURE_4002 </specific>
<specific name="Powers"> ID_TGW_POWER_80002,ID_TGW_POWER_80003,ID_TGW_POWER_80004 </specific>
<specific name="_DisplayPowers"> ID_TGW_POWER_80002,ID_TGW_POWER_80003,ID_TGW_POWER_80004 </specific>
<rules>
<grant name="ID_TGW_CLASS_FEATURE_4000" type="Class Feature" Level="11" />
<grant name="ID_TGW_CLASS_FEATURE_4001" type="Class Feature" Level="11" />
<grant name="ID_TGW_CLASS_FEATURE_4002" type="Class Feature" Level="16" />
<grant name="ID_TGW_POWER_80002" type="Power" Level="11" />
<grant name="ID_TGW_POWER_80003" type="Power" Level="12" />
<grant name="ID_TGW_POWER_80004" type="Power" Level="20" />
</rules>
</RulesElement><RulesElement name="Encouraging Companion" type="Class Feature" internal-id="ID_TGW_CLASS_FEATURE_4000" source="TGWiki" revision-date="x/x/x" >
<Category> 11 </Category>
<specific name="Short Description"> When you spend an action point to take an extra action, all allies within 10 squares of you gain temporary hit points equal to your Charisma modifier. </specific>
<specific name="Level"> 11 </specific>
<rules>
<textstring name="Action Point" value="Encouraging Companion:level):When you spend an action point to take an extra action, all allies within 10 squares of you gain temporary hit points equal to your Charisma modifier." />
</rules>
When you spend an action point to take an extra action, all allies within 10 squares of you gain temporary hit points equal to your Charisma modifier.
</RulesElement>
<RulesElement name="Shepherd of Battle" type="Class Feature" internal-id="ID_TGW_CLASS_FEATURE_4001" source="TGWiki" revision-date="x/x/x" >
<Category> 11 </Category>
<specific name="Short Description"> Any push, pull or slide you cause increases in range by 2 squares. </specific>
<specific name="Level"> 11 </specific>
Any push, pull or slide you cause increases in range by 2 squares.
</RulesElement>
<RulesElement name="Superior Wrangler" type="Class Feature" internal-id="ID_TGW_CLASS_FEATURE_4002" source="TGWiki" revision-date="x/x/x" >
<Category> 16 </Category>
<specific name="Short Description"> Whenever you score a critical hit, you can push the target a number of squares equal to your Charisma modifier. </specific>
<specific name="Level"> 16 </specific>
Whenever you score a critical hit, you can push the target a number of squares equal to your Charisma modifier.
</RulesElement><RulesElement name="Herding Bark" type="Power" internal-id="ID_TGW_POWER_80002" source="TGWiki" revision-date="x/x/x" >
<Category> ID_INTERNAL_CATEGORY_ATTACK,ID_INTERNAL_CATEGORY_ENCOUNTER,ID_INTERNAL_CATEGORY_ENCOUNTER_USAGE,ID_TGW_PARAGON_PATH_800,ID_FMP_CATEGORY_7,ID_FMP_CATEGORY_16,ID_INTERNAL_CATEGORY_STANDARD_ACTION,11 </Category>
<Prereqs> Dog of War </Prereqs>
<Flavor> You let out a torrent of snapping barks, confusing your enemies and driving them where you want. </Flavor>
<specific name="Power Usage"> Encounter </specific>
<specific name="Display"> Dog of War 11 </specific>
<specific name="Keywords"> Fear, Psychic </specific>
<specific name="Action Type"> Standard action </specific>
<specific name="Attack Type"> Close blast 5 </specific>
<specific name="Target"> Each enemy in blast </specific>
<specific name="Attack"> Charisma + 4 vs. Will </specific>
<specific name="Hit"> Charisma modifier psychic damage, and you slide the target a number of squares equal to your Charisma modifier. </specific>
<specific name="21st level"> Increases to Charisma + 6 vs. Will </specific>
<specific name="Class"> ID_TGW_PARAGON_PATH_800 </specific>
<specific name="Level"> 11 </specific>
<specific name="Power Type"> Attack </specific>
</RulesElement><RulesElement name="Nimble Rush" type="Power" internal-id="ID_TGW_POWER_80003" source="TGWiki" revision-date="x/x/x" >
<Category> ID_INTERNAL_CATEGORY_UTILITY,ID_INTERNAL_CATEGORY_ENCOUNTER_USAGE,ID_TGW_PARAGON_PATH_800,ID_INTERNAL_CATEGORY_MOVE_ACTION,12 </Category>
<Prereqs> Dog of War </Prereqs>
<Flavor> You dash through your enemies like a blur, ready to herd them elsewhere. </Flavor>
<specific name="Power Usage"> Encounter </specific>
<specific name="Display"> Dog of War Utility 12 </specific>
<specific name="Action Type"> Move Action </specific>
<specific name="Attack Type"> Personal </specific>
<specific name="Effect"> You shift twice your speed. </specific>
<specific name="Class"> ID_TGW_PARAGON_PATH_800 </specific>
<specific name="Level"> 12 </specific>
<specific name="Power Type"> Utility </specific>
</RulesElement><RulesElement name="Drive Them Back" type="Power" internal-id="ID_TGW_POWER_80004" source="TGWiki" revision-date="x/x/x" >
<Category> ID_INTERNAL_CATEGORY_ATTACK,ID_INTERNAL_CATEGORY_DAILY,ID_INTERNAL_CATEGORY_DAILY_USAGE,ID_TGW_PARAGON_PATH_800,ID_FMP_CATEGORY_7,ID_FMP_CATEGORY_16,ID_INTERNAL_CATEGORY_IMMEDIATE_INTERRUPT,ID_INTERNAL_CATEGORY_MISS,20 </Category>
<Prereqs> Dog of War </Prereqs>
<Flavor> When you see one of your allies under threat, you turn your ferocity upon the enemy. </Flavor>
<specific name="Power Usage"> Daily </specific>
<specific name="Display"> Dog of War Attack 20 </specific>
<specific name="Keywords"> Fear, Psychic </specific>
<specific name="Action Type"> Immediate Interrupt </specific>
<specific name="Attack Type"> Close burst 5 </specific>
<specific name="Trigger"> An ally within 5 squares of you is attacked by an enemy </specific>
<specific name="Target"> The triggering enemy in burst </specific>
<specific name="Attack"> Charisma +6 vs. Reflex </specific>
<specific name="Hit"> 3d8 + Charisma modifier psychic damage, and you push the target 5 squares. </specific>
<specific name="Miss"> Half damage, and the target is dazed until the end of your next turn. </specific>
<specific name="Class"> ID_TGW_PARAGON_PATH_800 </specific>
<specific name="Level"> 20 </specific>
<specific name="Power Type"> Attack </specific>
</RulesElement>
```
Custom Language for new Race
```
<RulesElement name="Canine" type="Language" internal-id="ID_TGW_LANGUAGE_100" source="TGWiki" revision-date="8/30/2010 3:41:50 PM" >
<Category> ID_INTERNAL_CATEGORY_STARTING </Category>
<rules>
<statadd name="Language Count" value="+1" />
</rules>
Canine is a form of communication used by dogs. Woof.
</RulesElement>
```

CountsAsRace Category to allow Revenant Selection:
```
<RulesElement name="Corgi" type="CountsAsRace" internal-id="ID_INTERNAL_COUNTSASRACE_CORGI" source="TGWiki" >
<specific name="_SupportsID"> ID_TGW_RACE_100 </specific>
You count as a Corgi for meeting prerequisites.
</RulesElement><RulesElement name="Past Spirit (Corgi)" type="Racial Trait" internal-id="ID_INTERNAL_RACIAL_TRAIT_PAST_SPIRIT_(CORGI)" source="TGWiki" revision-date="x/x/x" >
<Category> ID_TGW_CLASS_FEATURE_2064 </Category>
<Prereqs> !Corgi Race,!Corgi CountsAsRace </Prereqs>
<specific name="_SupportsID"> ID_TGW_CLASS_FEATURE_2064 </specific>
<rules>
<grant name="ID_INTERNAL_COUNTSASRACE_CORGI" type="CountsAsRace" />
</rules>
You are considered a Corgi for the purpose of meeting feat prerequisites.
</RulesElement>
```
