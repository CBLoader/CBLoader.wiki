# CBLoader FAQs

##### Q. What is CBLoader?
A. CBLoader is a tool that allows users to create their own content for the 4e Character Builder.

##### Q. What is the current version of CBLoader?
A. You can get the latest version at https://github.com/CBLoader/CBLoader/releases

##### Q. What is the CBLoader Wiki?
A. This wiki is a resource for people to document the character builder XML data format. And to ask for/provide support in creating their own content.

##### Q. What about the mods I've heard about for official content?
A. Those mods are available out there, but this wiki is not a platform to distribute Wizards of the Coast's copyrighted material. Please refrain from posting copyrighted information here. If you have a question about something in the .main file, please replace or remove the relevant rules/flavor information from the XML you paste!

##### Q. When I try to use CBLoader I do not see any custom content, and I see the message 'Pipeline is not debugging any processes. Waiting for a debug event will hang' after I close the character builder.
A. This is a known issue that has been difficult to reproduce. The current workaround is to run the character builder in HardPatch mode.

##### Q. When I try to use CBLoader I receive this error (or similar)
`'Access to the path 'C:\Program Files (x86)\Wizards of the Coast\Character Builder\CharBuilderFull_p\combined.dnd40.main' is denied.'`

A. This is a known issue with `v1.1.2` of CBLoader on some systems. The current workaround is to right click CBLoader.exe and choose 'Run as Administrator'. This has been resolved in Version `1.1.3`.

##### Q. What the hell is the LCB?
A. Its an acronym people are using for the old Offline Character Builder, or as it is now known, the _**Legacy Character Builder*__. Yes, I had to stop and think about that for a little while okay.

##### Q. I see the following error:
```
ERROR:
Error decrypting the rules file. This usually indicates a key problem. Check into using a keyfile!
```

A. This can be caused by one of two issues, an improperly installed character builder or an out of date .encrypted file. If you are getting this error after copying character builder to a new machine, check into the `-r` and `-k` [[command-line options|Command-line-Reference]]. Alternatively, if you are getting this error, but are having no problem loading regular character builder you very likely have the incorrect .encrypted file in your character builder folder. We have not resolved the exact cause for this, but it is likely that the character builder is working with a different .encrypted than the one in the character builder directory when it loads. If this is happening to you, let us know -- perhaps you can help us debug the issue! In the mean time, if you can locate an up to date .encrypted file from someone, you should be able to copy that into the cbloader directory and things should start working.

##### Q. Character Builder/Windows Explorer crashes whenever I look at a folder with a saved character:

This is a known bug with CBLoader 1.4.0. Please upgrade to the latest version, then [reset your file associations](https://winaero.com/reset-file-associations-windows-10/) to clean up the corrupted settings. 

##### Q. How do I get the Character Builder?:

A. Wizards finally fully removed the Character Builder from their website. There isn't a legal way to get the builder anymore. Sorry! You were too late :(


##### Q. Why is it merging everything twice?

A. You've either put a folder in your config file twice, are referring to it through both the config file and a command line argument, or put the custom folder in your config file.
Basically, if your files are merging twice, remove that folder from your config file.

**Delete `<Custom> custom </Custom>` from the file `default.cbconfig` file shown below:**
```
<Settings xmlns="http://code.google.com/p/cbloader/cbconfig.xsd">
  <Folders>
    <Custom> custom </Custom>
  </Folders>
  <FastMode> false </FastMode>
  <UpdateFirst> false </UpdateFirst>
  <Ignore>
    <Part>Ignored.part</Part>
  </Ignore>
</Settings>
```