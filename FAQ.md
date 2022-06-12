# CBLoader FAQs

If you're running into problems, check the [Troubleshooting](https://github.com/CBLoader/CBLoader/wiki/Troubleshooting) FAQ first.

##### Q. What is CBLoader?
A. CBLoader is a tool that allows users to create their own content for the 4e Character Builder.

##### Q. What is the current version of CBLoader?
A. You can get the latest version at https://github.com/CBLoader/CBLoader/releases

##### Q. What is the CBLoader Wiki?
A. This wiki is a resource for people to document the character builder XML data format. And to ask for/provide support in creating their own content.

##### Q. What about the mods I've heard about for official content?
A. Those mods are available out there, but this wiki is not a platform to distribute Wizards of the Coast's copyrighted material. Please refrain from posting copyrighted information here. If you have a question about something in the .main file, please replace or remove the relevant rules/flavor information from the XML you paste!

##### Q. What the hell is the LCB?
A. Its an acronym people are using for the old Offline Character Builder, or as it is now known, the _**Legacy Character Builder*__. Yes, I had to stop and think about that for a little while okay.

##### Q. How do I get the Character Builder?:
A. Wizards finally fully removed the Character Builder from their website. There isn't a legal way to get the builder anymore. Sorry! You were too late :(

# Custom Part File FAQs

##### Q. How do I set a variable to require multiple criteria?
A. When setting an element to have multiple prerequisites, you can simply include the list of prerequisites with commas. When setting a variable inside an element's `<rules>` tag to have multiple prerequisites, you must use an HTML-escaped ampersand:
```xml
<statadd name="Paragon Human Thing" value="+1" requires="Human&amp;Paragon tier" />
```
If one of the prerequisites needs to be a negative prerequisite ("not X"), you must enclose that prerequisite in parentheses:
```xml
<statadd name="Paragon Non-human Thing" value="+1" requires="(!Human)&amp;Paragon tier" />
```

