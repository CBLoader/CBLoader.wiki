Okay, so the code for the theme is as follows:
```xml
<RulesElement name="Theme Name" type="Theme" internal-id="ID_XYZ_THEME_N" source="Whatever" revision-date="x/x/x">
  <Flavor> "Flavor text to show in italics." </Flavor>
  <specific name="Role"> ID_FMP_ROLE_ </specific>
  <specific name="Power Source"> ID_FMP_POWER_SOURCE_ </specific>
  <specific name="Power Name"> Disciplines </specific>
  <specific name="Creating"> Text about creating the character and choosing the right theme. </specific>
  <specific name="Granted Powers"> ID_FMP_POWER_WHATEVER </specific>
  <specific name="_DisplayPowers"> ID_XYZ_POWER_WHATEVER,ID_XYZ_POWER_WHATEVER2,ID_XYZ_POWER_WHATEVER3,ID_XYZ_POWER_WHATEVER4,ID_XYZ_POWER_WHATEVER5,ID_XYZ_POWER_WHATEVER6,ID_XYZ_POWER_WHATEVER7,ID_XYZ_POWER_WHATEVER8 </specific>
    <rules>
      <grant name="ID_XYZ_POWER_WHATEVER" type="Power" />
    </rules>
Description and background of theme goes here. It can be several lines long and as detailed as you want.
</RulesElement>
```

The Role is Defender/Controller/Striker/Leader, and Power Source is Martial, Divine, Arcane, Shadow, whatever. Both of these can be found here or just made up (if you like). The Granted Power is the power that is granted when you take the theme, and the list of other powers in _DisplayPowers are powers that you have the option to take when you level up to various levels.

This is the code for a custom Role:
```xml
   <RulesElement name="Role Name" type="Role" internal-id="ID_XYZ_ROLE_" source="Whatever" revision-date="x/x/x" >
Text about role (I have never seen this anywhere in the character builder but whatever...)
   </RulesElement>
```
Here is the code for a custom Power Source
```xml
<RulesElement name="Power Source Name" type="Power Source" internal-id="ID_XYZ_POWER_SOURCE_" source="Whatever" revision-date="x/x/x" >
Text about the Power Source (again with me never seeing this. Maybe I'm blind).
   </RulesElement>
```

Theme Powers
When you want to add a power to the Theme you structure it as follows. You can add both Attack and Utility powers, and they will show up in a separate box underneath the normal power selection box in the builder.
```xml
<RulesElement name="Power Name" type="Power" internal-id="ID_XYZ_POWER_WHATEVER" source="Whatever" revision-date="x/x/x">
  <Category> ID_INTERNAL_CATEGORY_UTILITY,ID_INTERNAL_CATEGORY_ENCOUNTER_USAGE,ID_INTERNAL_CATEGORY_THEME_POWER,ID_FMP_CLASS_2,ID_FMP_CLASS_3,ID_FMP_CLASS_4,ID_FMP_CLASS_5,ID_FMP_CLASS_6,ID_FMP_CLASS_7,ID_FMP_CLASS_8,ID_FMP_CLASS_9,ID_FMP_CLASS_53,ID_FMP_CLASS_104,ID_FMP_CLASS_124,ID_FMP_CLASS_125,ID_FMP_CLASS_126,ID_FMP_CLASS_127,ID_FMP_CLASS_128,ID_FMP_CLASS_129,ID_FMP_CLASS_134,ID_FMP_CLASS_147,ID_FMP_CLASS_148,ID_FMP_CLASS_362,ID_FMP_CLASS_437,ID_FMP_CLASS_466,ID_FMP_CLASS_472,ID_FMP_CLASS_529,ID_FMP_CLASS_602,ID_FMP_CLASS_705,ID_FMP_CLASS_713,ID_FMP_CLASS_716,ID_FMP_CLASS_719,ID_FMP_CLASS_722,ID_INTERNAL_CLASS_HYBRID,ID_FMP_CATEGORY_35,ID_INTERNAL_CATEGORY_IMMEDIATE_INTERRUPT,2 </Category>
  <Prereqs> Theme Name </Prereqs>
  <Flavor> Power Flavor. </Flavor>
  <specific name="Power Usage"> Encounter </specific>
  <specific name="Display"> Theme Name Utility 2 </specific>
  <specific name="Keywords"> Various </specific>
  <specific name="Action Type"> Standard/Minor/Interrupt/etc </specific>
  <specific name="Attack Type"> Personal/Melee/Ranged/Close Burst/Close Blast/etc </specific>
  <specific name="Trigger"> Trigger Text </specific>
  <specific name="Target"> Target Text </specific>
  <specific name="Effect"> Effect Text </specific>
  <specific name="_ThemePower"> ID_XYZ_THEME_N </specific>
  <specific name="Level"> 2 </specific>
  <specific name="Power Type"> Utility </specific>
  <specific name="Prerequisite"> Theme Name </specific>
</RulesElement>
```

Theme powers are very similar to regular powers. More detail has been laid out in the CUSTOM POWERS page as to how you go about constructing powers. There are a few key differences you need to be aware of.

    In the `<Category>` node you must include ID_INTERNAL_CATEGORY_THEME_POWER.
    The `<Prereqs>` node must contain the Theme Name that you set in the Theme type above.
    `<specific name="_ThemePower">` must contain the internal-id you created for your Theme.
    There is a new node only used with themes called `<specific name="Prerequisite">` that must contain your Theme Name, same as the `<Prereqs>` above.

Theme Feats
```xml
<RulesElement name="Feat Name" type="Feat" internal-id="ID_XYZ_FEAT_" source="Whatever" revision-date="x/x/x">
    <Prereqs>Theme Name theme</Prereqs>
    <print-prereqs>Theme Name theme</print-prereqs>
    <specific name="Tier"> Heroic </specific>
    <specific name="Short Description"> Short Description of Feat</specific>
    <specific name="Special" />
    <specific name="type" />
    <specific name="Associated Power Info"/>
    <specific name="Associated Powers"/>
Long Description of Feat.
</RulesElement>
```

Look at the page on Custom Feats for more info.


Theme Paragon Path
You can create a custom Paragon Path for your Theme. This is done by adding `<Prereqs>` Theme Name theme `</Prereqs>` into the element. Here is an example of a Theme Paragon Path.
```xml
<RulesElement name="Paragon Path Name" type="Paragon Path" internal-id="ID_XYZ_PARAGON_PATH_N" source="Whatever" revision-date="x/x/x">
  <Prereqs> Theme Name theme </Prereqs>
  <print-prereqs> Theme Name theme </print-prereqs>
  <Flavor> Flavor Text about Paragon Path </Flavor>
  <specific name="Class Features"> ID_XYZ_CLASS_FEATURE_Whatever1, ID_XYZ_CLASS_FEATURE_Whatever2, ID_XYZ_CLASS_FEATURE_Whatever3, ID_XYZ_CLASS_FEATURE_Whatever4</specific>
  <specific name="Powers"> ID_XYZ_POWER_Whatever9,ID_XYZ_POWER_Whatever10,ID_XYZ_POWER_Whatever11</specific>
  <specific name="_DisplayPowers"> ID_XYZ_POWER_Whatever9,ID_XYZ_POWER_Whatever10,ID_XYZ_POWER_Whatever11</specific>
  <rules>
      <grant name="ID_XYZ_CLASS_FEATURE_Whatever1" type="Class Feature" Level="11" />
      <grant name="ID_XYZ_CLASS_FEATURE_Whatever2" type="Class Feature" Level="11" />
      <grant name="ID_XYZ_CLASS_FEATURE_Whatever3" type="Class Feature" Level="11" />
      <grant name="ID_XYZ_CLASS_FEATURE_Whatever4" type="Class Feature" Level="16" />
      <grant name="ID_XYZ_POWER_Whatever9" type="Power" Level="11" />
      <grant name="ID_XYZ_POWER_Whatever10" type="Power" Level="12" />
      <grant name="ID_XYZ_POWER_Whatever11" type="Power" Level="20" />
    </rules>
Long Descriptive Text about Paragon Path
</RulesElement>
```

The various Class Features and Powers are similar to others, and not really unique to Themes.

Enabling Themes
If you don't currently have themes available, you can enable them in any file that you add themes to, with the following code:
```xml
   <RulesElement name="Expansion2" type="Level1Rules" internal-id="ID_INTERNAL_LEVEL1RULES_EXPANSION2" source="Core" >
      <rules>
         <select type="Theme" number="1" optional="true" />
      </rules>
   </RulesElement>
```