A config file is a file that CBLoader can use in place of [[Command-line Arguments|Command-line-Reference]]. You can either load a config file by specifying it with the `-c` switch, or by naming it `default.cbconfig`

A config file is an XML file with the following layout:

```
<Settings xmlns="http://code.google.com/p/cbloader/cbconfig.xsd">
  <Folders>
    <Custom> a custom folder path </Custom>
    <Custom> another custom filder path </Custom>
  </Folders>
  <FastMode> false </FastMode>
  <BasePath> the path to store cbloader files. You _must_ have write access to this path </BasePath>
  <CBPath> the path to the character builder </CBPath>
  <KeyFile> the name of your keyfile </KeyFile>
  <VerboseMode> true or false</VerboseMode>
  <AlwaysRemerge> true or false </AlwaysRemerge>
  <LaunchBuilder> true or false (default true) </LaunchBuilder>
  <UpdateFirst> true or false (default false) </UpdateFirst>
  <Ignore>
    <Part>Ignored.part</Part>
  </Ignore>
</Settings>
```

Notes:
* Any value pointing to a path or file can use Environmental Variables (%userprofile%, %programdata%, %appdata%, %random%, etc), and can be refered to in either full or relative paths.
* You can use the environmental variable %CBLOADER% to refer to the CBLoader folder.
* Some values do not currently exist within config files, and will need to be passed via Command Line References, either by oversight or design - Hard-Patch will not get a config file entry, as it should not be run every launch.
* Ignored .part files will not be merged but will be updated/obsoleted as appropriate if named in an .index file.