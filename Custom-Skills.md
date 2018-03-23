The addition of new skills requires modification of multiple sections to provide full support for those skills. Here is an example for adding a Dexterity-based skill called Leatherworking.

First you will need to define the ID for the new skill. In this case We've chosen to use the XYZ namespace and an ID of 90.

```xml
<RulesElement name="Leatherworking" type="Skill" internal-id="ID_XYZ_SKILL_90" source="Houserule">
<specific name="Key Ability"> Dexterity </specific>
You can treat leather to craft clothing, armor and other items (e.g., backpacks, reins, saddles, saddlebags). Of course, the character must have leatherworking tools (e.g., awl, hammer. knife. needle, thread, measuring tape) and materials (leather) to do so with proficiency.
</RulesElement>
```
You will then need to add your new skill to the SkillRules element.

We use `<AppendNodes>` to prevent conflicts with other mods while modifying the core skills element.
Note that it is possible to use a `<RulesElement>` completely overwrite the skills list, but it is not recommended.
```xml
<AppendNodes name="SkillRules" type="Level1Rules" internal-id="ID_INTERNAL_LEVEL1RULES_SKILLRULES">
<rules>
<grant name="ID_XYZ_SKILL_90" type="Skill"/>
<statadd name="Leatherworking" value="+HALF-LEVEL"/>
<statadd name="Leatherworking" value="+ABILITYMOD(Dexterity)" type="Ability"/>
<statadd name="Leatherworking" value="+Leatherworking Trained"/>
<statadd name="Leatherworking" value="+Leatherworking Misc"/>
</rules>
</AppendNodes>
```
Then we'll need to add the ability to train that skill, like so:
```xml
<RulesElement name="Leatherworking" type="Skill Training" internal-id="ID_INTERNAL_SKILL_TRAINING_LEATHERWORKING" source="Houserule">
<Category> ID_XYZ_SKILL_90 </Category>
<rules>
<statadd name="Leatherworking Trained" value="+5" type="trained"/>
</rules>
</RulesElement>
```
Of course training a skill means we should also add a Feat for Skill Training in that new skill:
```xml
<RulesElement name="Skill Training (Leatherworking)" type="Feat" internal-id="ID_INTERNAL_FEAT_SKILL_TRAINING_(LEATHERWORKING)" source="Houserule">
<specific name="_SupportsID"> ID_FMP_FEAT_166 </specific>
<specific name="_RequiresID"> ID_XYZ_SKILL_90 </specific>
<specific name="Short Description"> Gain training in Leatherworking </specific>
<specific name="Tier"> Heroic </specific>
<rules>
<grant name="ID_INTERNAL_SKILL_TRAINING_LEATHERWORKING" type="Skill Training"/>
</rules>
You gain training in the Leatherworking skill.
</RulesElement>
```
And finally we can add a Feat for Skill Focus in the new skill:
```xml
<RulesElement name="Skill Focus (Leatherworking)" type="Feat" internal-id="ID_INTERNAL_FEAT_SKILL_FOCUS_(LEATHERWORKING)" source="Houserule">
<Prereqs> Trained in Leatherworking </Prereqs>
<print-prereqs> Trained in Leatherworking </print-prereqs>
<specific name="_SupportsID"> ID_FMP_FEAT_165 </specific>
<specific name="_RequiresID"> ID_XYZ_SKILL_90 </specific>
<specific name="Short Description"> +3 to Leatherworking checks </specific>
<specific name="Tier"> Heroic </specific>
<rules>
<statadd name="Leatherworking Misc" value="+3" type="Feat"/>
</rules>
You gain a +3 feat bonus to Leatherworking checks.
</RulesElement>
```