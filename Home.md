Welcome to the XML Extensions wiki! Use the sidebar to the right to navigate the wiki. This framework supports RimWorld version 1.3. Version 1.2 also exists, but it missing a few features and isn't fully up to date. You may still use it, but expect the UI to look different and expect a few missing features.

If using XML Extensions for settings, remember to mention in your mod's description that the settings are located under "More Mod Settings". XML Extensions is a new framework and users will be expecting settings to be in their normal place, so you will have to tell them manually that this menu exists in the first place. 

If using this mod as a dependency, don't forget to include these tags in your About.xml:
```xml
<modDependencies>
    <li>
        <packageId>Imranfish.XMLExtensions</packageId>
	<displayName>XML Extensions</displayName>
	<downloadUrl>https://github.com/15adhami/XmlExtensions/releases</downloadUrl>
        <steamWorkshopUrl>steam://url/CommunityFilePage/2574315206</steamWorkshopUrl>
    </li>
</modDependencies>
<loadAfter>
    <li>Imranfish.XMLExtensions</li>
</loadAfter>
``` 

[How to create mod settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings)