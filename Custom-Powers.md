```xml
<RulesElement name="" type="Power" internal-id="ID_XYZ_POWER_" source="" revision-date="x/x/x" >
      <Category> </Category>
      <Prereqs> </Prereqs>
      <print-prereqs> </print-prereqs>
      <Flavor> </Flavor>
      <specific name="Power Usage"> </specific>
      <specific name="_SkillPower" />
      <specific name="Display"> </specific>
      <specific name="Keywords"> </specific>
      <specific name="Action Type"> </specific>
      <specific name="Attack Type"> </specific>
      <specific name="Target"> </specific>
      <specific name="Attack"> </specific>
      <specific name="Hit"> </specific>
      <specific name="Effect"> </specific>
      <specific name="Special"> </specific>
      <specific name="_Associated Feats" />
      <specific name="Class"> </specific>
      <specific name="Level"> </specific>
      <specific name="Prerequisite"> </specific>
   </RulesElement>
```
Each power has a unique internal-id, and each new power should have one that you create.

The name in the first RulesElement is the name of the Power. This is the one shown on the power in the character builder and as a power card, so spell it correctly, and use proper capitalization. The source should be made up by you, as that is also shown, and makes the power easy to identify. Don't worry about the revision date, it doesn't matter.

The `<Category> </Category>` tags are the largest pain in creating a new power. These tags will change the power's color, as well as add modifiers if you have feats or items that increase damage with keywords. They also will let you choose when you can pick the power, and what Category it fits in. These categories are separated by commas and NO SPACES.

Here is an example of the categories for an At-Will Power, Bond of Censure.
`ID_INTERNAL_CATEGORY_ATTACK,ID_INTERNAL_CATEGORY_AT-WILL,ID_INTERNAL_CATEGORY_AT-WILL_USAGE,ID_FMP_CLASS_129,ID_FMP_CATEGORY_6,ID_FMP_CATEGORY_32,ID_FMP_CATEGORY_25,
ID_FMP_CATEGORY_2,ID_INTERNAL_CATEGORY_STANDARD_ACTION,1`

The first category is ID_INTERNAL_CATEGORY_ATTACK. This shows that its an Attack Power. If the power you're creating is a Utility power, then this would be ID_INTERNAL_CATEGORY_UTILITY. Most Racial or Feat powers do not have this category.

Next we have ID_INTERNAL_CATEGORY_AT-WILL. This sorts this power as an At-Will Power. Utility powers do not need this, nor do Racial or Feat powers.

ID_INTERNAL_CATEGORY_AT-WILL_USAGE will change the color of the power in the character builder. The choices here are AT-WILL_USAGE, ENCOUNTER_USAGE, and DAILY_USAGE. This is present in every power, and your power will not work without it.

The next categories usually deal with what it is attached to. If you are adding a power to a specific class, you need to put the internal-id for that class in here. If you're adding a power to a Paragon Path or Epic Destiny, you need to put that internal-id in here. Multiple classes just have multiple internal-ids here. As you can see, the class here is ID_FMP_CLASS_129, which, if we search in the .main file, is the Avenger class. So this power, Bond of Censure is an at will power for the Avenger class.

The next categories are keywords for the attack. The keywords for this attack are Charm, Divine, Implement, and Radiant, and their corresponding categories are ID_FMP_CATEGORY_6, ID_FMP_CATEGORY_32, ID_FMP_CATEGORY_25, and ID_FMP_CATEGORY_2. When you add keywords to your power, you need to make sure that the corresponding keyword category is in here. The full list is [here](https://github.com/CBLoader/CBLoader/wiki/Category-Reference).

After keyword is the action category. There are several options here, the most common are:
* Standard Action: ID_INTERNAL_CATEGORY_STANDARD_ACTION
* Minor Action: ID_INTERNAL_CATEGORY_MINOR_ACTION
* Move Action: ID_INTERNAL_CATEGORY_MOVE_ACTION
* Immediate Interrupt: ID_INTERNAL_CATEGORY_IMMEDIATE_INTERRUPT
* Immediate Reaction: ID_INTERNAL_CATEGORY_IMMEDIATE_REACTION

Next we have an option for a special category, the miss category. If your power has a Miss option, you need to add ID_INTERNAL_CATEGORY_MISS.

Finally, you put the level this power is available and close the category tag with `</Category>`

After Categories, you have the prerequisite tag. This tag is used if you only want to give a power when the character has another option. WotC coded this tag to be name based, so if you only want the power available to, say, Dwarves, your `<Prereqs>` tag just needs to be: `<Prereqs> Dwarf </Prereqs>`. You can put as many options in here as you want. They are separated by commas with spaces.

The `<print-prereqs>` tag will print the text within as Prerequisites. It should be similar to the above, or you're going to confuse people.

Next we have Power Usage. This is either At-Will, Encounter, or Daily. The `<Flavor>` tag is the space where the italicized text goes that adds flavor to the power. The Display tag next is what is shown in the upper right corner of the power card. Usually it will be "Avenger Power 1" or whatever the power is. The "_SkillPower" tag is used when the power is a skill power (usually a utility power granted with training in a skill). Otherwise leave this alone.

Most of the other tags are self explanatory. Also, the tags that do not start with _ have the name of the tag usually displayed. These include Requirement, Effect, Attack, Effect, Hit, Target, Trigger, etc, etc. If you add a space inside the quotes, it will add a space before it shows the name.

The only other thing you need to worry about with powers is if a power is something like this:
```xml
<RulesElement name="Fallen from the Thread [Movement Technique]" type="Power" internal-id="ID_FMP_POWER_13237" source="Dragon Magazine 389" revision-date="8/27/2010 12:07:57 PM" >
      <Category> ID_INTERNAL_CATEGORY_ENCOUNTER_USAGE,ID_FMP_PARAGON_PATH_747,ID_FMP_CATEGORY_60,ID_FMP_CATEGORY_35,ID_INTERNAL_CATEGORY_MINOR_ACTION </Category>
      <Prereqs> Unselectable </Prereqs>
      <Flavor> You pass right through your enemies&apos; grasp, even when one has you held. </Flavor>
      <specific name="Power Usage"> Encounter </specific>
      <specific name="_SkillPower" />
      <specific name="Display" />
      <specific name="Keywords"> Full Discipline, Psionic </specific>
      <specific name="Action Type"> Minor Action </specific>
      <specific name="Attack Type"> Personal  </specific>
      <specific name="Effect"> If any creature is grabbing you, you automatically end that grab and then shift 1 square. </specific>
      <specific name="_Associated Feats" />
      <specific name="_ParentPower"> ID_FMP_POWER_13238 </specific>
      <specific name="Class"> ID_FMP_PARAGON_PATH_747 </specific>
 
   </RulesElement>
   <RulesElement name="Fallen from the Thread" type="Power" internal-id="ID_FMP_POWER_13238" source="Dragon Magazine 389" revision-date="8/27/2010 12:07:57 PM" >
      <Category> ID_INTERNAL_CATEGORY_ATTACK,ID_INTERNAL_CATEGORY_ENCOUNTER,ID_INTERNAL_CATEGORY_ENCOUNTER_USAGE,ID_FMP_PARAGON_PATH_747,ID_FMP_CATEGORY_60,ID_FMP_CATEGORY_25,ID_FMP_CATEGORY_35,ID_INTERNAL_CATEGORY_STANDARD_ACTION,11 </Category>
      <Prereqs> Falling Needle Itinerant </Prereqs>
      <Flavor> You pass right through your enemies&apos; grasp, even when one has you held. </Flavor>
      <specific name="Power Usage"> Encounter </specific>
      <specific name="_SkillPower" />
      <specific name="_ChildPower"> ID_FMP_POWER_13237 </specific>
      <specific name="_DisplayPower"> ID_FMP_POWER_13237 </specific>
      <specific name="Display"> Falling Needle Itinerant Attack 11 </specific>
      <specific name="Keywords"> Full Discipline, Implement, Psionic </specific>
      <specific name="Action Type"> Standard action </specific>
      <specific name="Attack Type"> Melee touch </specific>
      <specific name="Effect"> Before or after the attack, you shift your speed. You can shift through enemies during this movement. </specific>
      <specific name="Target"> One or two creatures </specific>
      <specific name="Attack"> Dexterity vs. Reflex </specific>
      <specific name="Hit"> 2d8 + Dexterity modifier damage. </specific>
      <specific name="_Associated Feats" />
      <specific name="Class"> ID_FMP_PARAGON_PATH_747 </specific>
      <specific name="Level"> 11 </specific>
      <specific name="Power Type"> Attack </specific>
      <rules>
         <grant name="ID_FMP_POWER_13237" type="Power" />
      </rules>
   </RulesElement>
```
As you can see, this power displays a child power inside of itself. This is usually used for stances, and is the format to follow when you do this.

Note that you need _DisplayPower to have the power show up correctly in the power descriptions.

Other than that, Powers are pretty self explanatory. But again, your best bet to creating new powers is to find a power that is similar to the one you want to create, and copy that. 