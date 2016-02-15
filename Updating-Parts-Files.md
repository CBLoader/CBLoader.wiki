# Updating your `.parts`

CBLoader 1.2 supports several new elements and a new file type for the purpose of keeping your parts up to date.

If you just use CBLoader, and don't modify parts, all you need to do is wait for your favorite parts to get configured for the updater, and perform one more manual update. After that, CBLoader does the rest.
If you are the person responsible for editing a part, read on! (Or, if you're lazy, skip straight to the automatic updater tool)

## .Part Files
##### <UpdateInfo>

The first and most important element added by 1.2 is the <UpdateInfo> element.
```xml
  <UpdateInfo>
    <Version>Version Number/Letter/Name</Version>
    <Filename>The name of the .part</Filename>
    <PartAddress>The url from which you download your part</PartAddress>
    <VersionAddress>The url of a file with the latest version string</VersionAddress>
  </UpdateInfo>
```

Note two things about the version:
* It doesn't need to be a number. This allows you to say <Version>Playtest 4</Version>
* CBLoader doesn't care about higher or lower. This is because of the above fact. All CBLoader cares about is that the version it has is different from the version you say it has.

Both the Version and Part Files must be directly accessible. (This means no putting the files on mediafire, rapidshare, etc)

Here's a sample UpdateInfo: (This is from an actual file, and you can follow the links)
```xml
  <UpdateInfo>
    <Version>4</Version>
    <Filename>CursedItems.part</Filename>
    <PartAddress>http://dl.dropbox.com/u/4187827/CharBuilder/Blood-of-the-Moon/CursedItems.part</PartAddress>
    <VersionAddress>http://dl.dropbox.com/u/4187827/CharBuilder/Blood-of-the-Moon/CursedItems.txt</VersionAddress>
  </UpdateInfo>
``` 

##### <Obsolete>
The other important element within your .part file is the <Obsolete/> element. This tells CBLoader that your file is obsolete, and should be deleted. (IE: If a playtest .part were to be superseded by the latest version of a Dragon magazine part, the playtest .part would be updated to contain the <Obsolete/> element, and CBLoader would clean it up next time it runs.

Please use this element sparingly.

## .Index Files
The other major feature available for updating your parts is the .index file.
An index file also supports <UpdateInfo>, and is used exactly the same way it is for a .part file.
Index files consist of three element types. These are <UpdateInfo>, <Part>, and <Obsolete>

##### <Part>

```xml
  <Part>
    <Filename>Name of your .part</Filename>
    <PartAddress>Download address of your .part</PartAddress>
  </Part>
```
 
You'll notice that it's pretty much a truncated UpdateInfo.

##### <Obsolete>

An Obsolete tag looks pretty much identical to a <Part> tag, except with a different name.

```xml
  <Obsolete>
    <Filename>99 Cursed_Items.part</Filename>
  </Obsolete>
```
 
It tells CBLoader that you don't need the specified part anymore. (In the example, because we renamed "99 Cursed_Items.part" to "CursedItems.part")

An entire .index file should look something like this:

```xml
<PartIndex>
  <UpdateInfo>
    <Version>2</Version>
    <Filename>Blood of the Moon.index</Filename>
    <PartAddress>http://dl.dropbox.com/u/4187827/CharBuilder/Blood-of-the-Moon/Blood of the Moon.index</PartAddress>
    <VersionAddress>http://dl.dropbox.com/u/4187827/CharBuilder/Blood-of-the-Moon/Blood of the Moon.txt</VersionAddress>
  </UpdateInfo>
  <Obsolete>
    <Filename>99 Cursed_Items.part</Filename>
  </Obsolete>
  <Part>
    <Filename>CursedItems.part</Filename>
    <PartAddress>http://dl.dropbox.com/u/4187827/CharBuilder/Blood-of-the-Moon/CursedItems.part</PartAddress>
  </Part>
  <Part>
    <Filename>People.part</Filename>
    <PartAddress>http://dl.dropbox.com/u/4187827/CharBuilder/Blood-of-the-moon/People.part</PartAddress>
  </Part>
</PartIndex>
```

## Other notes:

A <Part> element can actually contain an index. So if you wanted to add my campaign's homebrew to your own, you could add the following to your index.
```xml
  <Part>
    <Filename>Blood of the Moon.index</Filename>
    <PartAddress>http://dl.dropbox.com/u/4187827/CharBuilder/Blood-of-the-moon/Blood of the Moon.index</PartAddress>
  </Part>
```

Keep obsolete files lying around on the web host for a while. Some people may only open Character Builder once a month, and if you delete the file before CBLoader updates to the obsoleted version, then they'll just get 404 errors. But you can delete the rest of the part, so it looks like this.

```xml
<D20Rules game-system="D&amp;D4E">
  <Obsolete/>
</D20Rules>
```

Note than an index file does not ensure files are up to date. All an index file will do is download files that don't already exist, or delete obsolete ones that do. You must use the `<UpdateInfo>` element to keep your parts up to date once the index downloads them.