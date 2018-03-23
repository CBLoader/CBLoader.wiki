Custom Sources
The Character Builder will create proper links to sources anywhere on the Internet if you format them.

Example
```xml
<RulesElement name="Greyhawk Folio" type="source" internal-id="ID_WOG_SOURCE_TSR9025" source="Core">
<specific name="IsBeta"> 0 </specific>
<specific name="URL"> http://en.wikipedia.org/wiki/Greyhawk </specific>
<specific name="Release Date"> 8/1/1980 </specific>
</RulesElement>
```

You can name the URL to any location on the Internet. The "IsBeta" attribute is used by Campaign Settings tab under the Manage tab. If you set this to 1 you will see the red angry looking beta logo on that page next to your source. Once you set this source rules element up anything that references that source will have a valid link to the Internet and be selectable on your Campaign Settings page as well. 