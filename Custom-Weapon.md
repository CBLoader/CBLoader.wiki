This is an implementation of Fighter's Sword-chucks from 8-bit Theater.

The following xml creates a new weapon (Sword-Chucks), and adds them to the Weapon Proficiency Group Flail. Note that it Appends to the group rather than redefining it.

Weapon Definition

# Weapon Proficiency
```xml
<RulesElement name="Weapon Proficiency (Sword-Chucks)" type="Proficiency" internal-id="ID_INTERNAL_PROFICIENCY_WEAPON_PROFICIENCY_(SWORDCHUCKS)" source="Core">
<Category> ID_FMP_WEAPON_GROUP_10,ID_INTERNAL_CATEGORY_SUPERIOR,ID_INTERNAL_CATEGORY_MELEE </Category>
</RulesElement>
```
# Weapon Proficiency Feat
```xml
<RulesElement name="Weapon Proficiency (Sword-Chucks)" type="Feat" internal-id="ID_INTERNAL_FEAT_WEAPON_PROFICIENCY_(SWORDCHUCKS)" source="8-Bit Theater">
<specific name="_SupportsID"> ID_FMP_FEAT_178 </specific>
<specific name="_RequiresID"> ID_FMP_WEAPON_127 </specific>
<specific name="Short Description"> Gain proficiency with the Sword-Chucks. </specific>
<specific name="Tier"> Heroic </specific>
<rules>
<grant name="ID_INTERNAL_PROFICIENCY_WEAPON_PROFICIENCY_(SWORDCHUCKS)" type="Proficiency" />
</rules>
 
You gain proficiency with the Sword-Chucks.
</RulesElement>
```

Weapon Group

This is the useful part of the code; Rather than redefining the entire weapon group (With the side effect of conflicting with any other content that does the same (Dark sun, Essentials, etc), we just append to the original content.
```xml
<AppendNodes name="Weapon Group (Flail)" type="Proficiency" internal-id="ID_INTERNAL_PROFICIENCY_WEAPON_GROUP_(FLAIL)" source="Core" >
<rules>
<grant name="ID_INTERNAL_PROFICIENCY_WEAPON_PROFICIENCY_(SWORDCHUCKS)" type="Proficiency" />
</rules>
</AppendNodes>
```