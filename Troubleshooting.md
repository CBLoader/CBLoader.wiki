# Troubleshooting

## Q. Character Builder/Windows Explorer crashes whenever I look at a folder with a saved character or try to save a character:

A. This was a known bug with CBLoader 1.4.0. Please upgrade to the latest version, then [reset your file associations](https://winaero.com/reset-file-associations-windows-10/) to clean up the corrupted settings. 

## Q. Why is it merging everything twice?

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

## Q. When I launch CBLoader, I can only build characters up to level 3, and a lot of content is missing

A. You may be launching the Character Builder rather than CBLoader. Right-click on the shortcut and look at the "Target". If it ends with `CharacterBuilder.exe`, delete that shortcut and do not use it. Create a new shortcut to the file `%APPDATA%\CBLoader\CBInstaller.exe`. You may need to use the full path, which can vary on your system, but should be `C:\Users\[your username]\AppData\Roaming\CBLoader\CBInstaller.exe`. If you cannot see the AppData folder, you will need to edit your Explorer View settings to enable "Show Hidden files and folders".

## Q. I'm getting an error HRESULT: 0x... (E_HANDLE)

A. This is a catch-all error coming up from Windows. The number in question is the important detail about the error.

Currently known errors:
* `0x80070006`: CBLoader is currently being scanned by your virus scanner.  Give it a few seconds, then relaunch.


## Q. When trying to install CBLoader on Windows 11, I get this error:
```Unhandled Exception: System.NullReferenceException: Object reference not set to an instance of an object.
   at CBInstaller.LCB.Install()
   at CBInstaller.Program.Main(String[] args)
```

Windows 11 no longer comes with all the necessary versions of older Visual C++ Redistributable. You can attempt to resolve this issue by installing the 2010 Visual C++ Redistributable from Microsoft, which you can get here: https://www.microsoft.com/en-us/download/details.aspx?id=26999

## Q. I am having installation problems and want to start over, or I want to completely uninstall CBLoader and the Character Builder.

First, always use Windows "Add/Remove Programs" feature to remove the Character Builder, as well as "CBLoader" if it appears there, then restart your computer. If you are still finding there are problems installing, you can try removing any remnant files in the following locations. Make sure to back up any character files you have at these locations before deleting them, and make sure not to delete any folders for other Wizards of the Coast software that may be in these locations, such as "MTGA" folders for the "Magic: The Gathering: Arena" game:
* `C:\Program Files (x86)\Wizards of the Coast`
* `C:\Users\[your username]\AppData\Roaming\Wizards of the Coast`
* `C:\Users\[your username]\Documents\ddi`
* `C:\Users\[your username]\Documents\D&D Characters`
* `C:\Users\[your username]\AppData\Local\CBLoader`
* `C:\Users\[your username]\AppData\Local\Wizards of the Coast`
* `C:\Users\[your username]\AppData\Roaming\CBLoader`

## Q. I see the following error:
```
ERROR:
Error decrypting the rules file. This usually indicates a key problem. Check into using a keyfile!
```

A. This can be caused by one of two issues, an improperly installed character builder or an out of date .encrypted file. If you are getting this error after copying character builder to a new machine, check into the `-r` and `-k` [[command-line options|Command-line-Reference]]. Alternatively, if you are getting this error, but are having no problem loading regular character builder you very likely have the incorrect .encrypted file in your character builder folder. We have not resolved the exact cause for this, but it is likely that the character builder is working with a different .encrypted than the one in the character builder directory when it loads. If this is happening to you, let us know -- perhaps you can help us debug the issue! In the mean time, if you can locate an up to date .encrypted file from someone, you should be able to copy that into the cbloader directory and things should start working.

## Q. When I try to use CBLoader I receive this error (or similar)
`'Access to the path 'C:\Program Files (x86)\Wizards of the Coast\Character Builder\CharBuilderFull_p\combined.dnd40.main' is denied.'`

A. This is a known issue with `v1.1.2` of CBLoader on some systems. Please upgrade to the latest version, it was resolved in Version `1.1.3`.