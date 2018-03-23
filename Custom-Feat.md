```xml
<RulesElement name="Feat Name" type="Feat" internal-id="ID_XZY_FEAT_(NUMBER)" source="SOURCE" revision-date="x/x/x">
<Category> INTERNAL IDs that will allow this feat to be selected. Usually used to show that it is a Multiclass feat. </Category>
<Prereqs> A list of requirements for the feat. Can use Ability mods (Dex 12, or Str 15, etc). To make this feat non-selectable when something happens
put ! in front of requirement, (ex: !ID_FMP_CLASS_WHATEVER will not allow you to take this feat if you have chose the WHATEVER class) </Prereqs>
<print-prereqs> Will show the requirements on the Feat Card </print-prereqs>
<Flavor> Text displayed in italics that add flavor. </Flavor>
<specific name="Tier"> Heroic OR Paragon OR Epic </specific>
<specific name="Short Description"> Short Description shows in the Feat list under the build tab. </specific>
<specific name="Special"> Will show as "Special" on the feat display </specific>
<specific name="type"> Displays this text in brackets after the Feat name on the right panel of Feat choice: Feat Name [Special] </specific>
<specific name="Associated Power Info"> Shows what happens when you use a power that is listed below. </specific>
<specific name="Associated Powers"> A list of powers changed by this feat. </specific>
<specific name="_DisplayPowers"> ID_XYZ_POWER_(NUMBER) </specific>
This will display the power ID_XYZ_POWER_(NUMBER) in the feat pane.
<rules>
SEE BELOW
</rules>
Detailed text explaining what the feat does and what it changes.
</RulesElement>
```

# Some Examples of Rules in Feats (All would be contained between `<rules>` and `</rules>`:

## Add a +1 per tier to implement and weapon attacks
```xml
<statadd name="Feat Name" value="+1" />
<statadd name="Feat Name" value="+1" requires="Paragon Tier" />
<statadd name="Feat Name" value="+1" requires="Epic Tier" />
<statadd name="implement:attack" value="+Feat Name" type="Feat" requires="Feat Name" />
<statadd name="weapon:attack" value="+Feat Name" type="Feat" requires="Feat Name" />
```

## Grant the power ID_XYZ_POWER_(NUMBER). You can also input the Power's name, but it has to be exactly the same as name="WHATEVER'.
```xml
<grant name="ID_XYZ_POWER_(NUMBER)" type="Power" />
```

## Adds 2 to a various Skill. Replace Skill with Thievery, for instance, to add 2 to Thievery. Will work for any skill. Also works: AC, Reflex Defense, Will Defense, Fortitude Defense, etc.
```xml
<statadd name="SKILL Misc" value="+2" type="Feat" />
```

## Add a resist to "whatever" and show the calculations on the character sheet. Replace whatever with what you want to resist, (fire, cold, necrotic, poison, etc.).
```xml
<statadd name="resist:whatever" value="+2" type="resist" />
```
## Allow you to select a Class Feature that has CATEGORY in between its <Category> </Category> tags. Usually CATEGORY is an Internal-ID.
```xml
<select type="Class Feature" number="1" Category="CATEGORY" />
```

## Allow you to select between ID_FMP_POWER_1 or ID_FMP_POWER_2.
```xml
<select type="Power" number="1" Category="ID_FMP_POWER_1|ID_FMP_POWER_2" />
```

## Add new circumstances to powers or modify fields already in a power card. For instance, to change the hit damage to 1d8 + Dexterity you would replace FEAT NAME with HIT and put 1d8 + Dexterity in value=.
```xml
<modify name="POWER NAME" type="Power" Field="FEAT NAME" value="NEW TEXT ADDED TO POWER CARD" />
```

## Adds 1 Ritual of ID ID_FMP_RITUAL_NUMBER of your character. 
```xml
<statadd name="FREEBEE:ID_FMP_RITUAL_NUMBER" value="+1" />
```
You can also give your character gear with this using the appropriate ID_FMP_GEAR_(NUMBER). 