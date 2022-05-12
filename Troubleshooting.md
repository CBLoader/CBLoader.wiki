# Troubleshooting

##### Q. Character Builder/Windows Explorer crashes whenever I look at a folder with a saved character:

A. This is a known bug with CBLoader 1.4.0. Please upgrade to the latest version, then [reset your file associations](https://winaero.com/reset-file-associations-windows-10/) to clean up the corrupted settings. 

##### Q. Why is it merging everything twice?

A. You've either put a folder in your config file twice, are referring to it through both the config file and a command line argument, or put the custom folder in your config file.
Basically, if your files are merging twice, remove that folder from your config file.

**Delete `<Custom> custom </Custom>` from the file `default.cbconfig` file shown below:**
```
<Settings>
  <Folders>
    <Custom>Custom</Custom>
  </Folders>
  <Ignore>
    <Part>Ignored.part</Part>
  </Ignore>
</Settings>
```

##### Q. I see the following error:
```
ERROR:
Error decrypting the rules file. This usually indicates a key problem. Check into using a keyfile!
```

A. This can be caused by one of two issues, an improperly installed character builder or an out of date .encrypted file. If you are getting this error after copying character builder to a new machine, check into the `-r` and `-k` [[command-line options|Command-line-Reference]]. Alternatively, if you are getting this error, but are having no problem loading regular character builder you very likely have the incorrect .encrypted file in your character builder folder. We have not resolved the exact cause for this, but it is likely that the character builder is working with a different .encrypted than the one in the character builder directory when it loads. If this is happening to you, let us know -- perhaps you can help us debug the issue! In the mean time, if you can locate an up to date .encrypted file from someone, you should be able to copy that into the cbloader directory and things should start working.

##### Q. When I try to use CBLoader I receive this error (or similar)
`'Access to the path 'C:\Program Files (x86)\Wizards of the Coast\Character Builder\CharBuilderFull_p\combined.dnd40.main' is denied.'`

A. This is a known issue with `v1.1.2` of CBLoader on some systems. Please upgrade to the latest version, it was resolved in Version `1.1.3`.
