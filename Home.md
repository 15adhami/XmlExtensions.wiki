Welcome to the XML Extensions wiki! Use the sidebar to the right to navigate the wiki. This framework supports RimWorld version 1.3. Version 1.2 also exists, but is no longer supported. You may still use it, but expect the UI to look different and expect a few missing features.

While XML Extensions is loaded in your mod list, any patch operations that fail will now generate a stack trace, so you may pinpoint specifically which operation failed. However, only errors related to patch operations can be detected (read Debugging Help for more info).

If using this mod as a dependency, don't forget to include these tags in your About.xml:
```xml
<modDependencies>
    <li>
        <packageId>imranfish.xmlextensions</packageId>
	<displayName>XML Extensions</displayName>
	<downloadUrl>https://github.com/15adhami/XmlExtensions/releases</downloadUrl>
        <steamWorkshopUrl>steam://url/CommunityFilePage/2574315206</steamWorkshopUrl>
    </li>
</modDependencies>
<loadAfter>
    <li>imranfish.xmlextensions</li>
</loadAfter>
``` 

[How to create mod settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings)