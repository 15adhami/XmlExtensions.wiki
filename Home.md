Welcome to the XML Extensions wiki! Use the sidebar to navigate the wiki. This framework supports RimWorld version 1.3. Version 1.2 also exists, but is no longer supported. You may still use it, but expect the UI to look different and expect a few missing features.

NuGet link: https://www.nuget.org/packages/15adhami.XmlExtensions/

Join the discord! https://discord.gg/mrrEhHnSQy

Steam link: https://steamcommunity.com/sharedfiles/filedetails/?id=2574315206

# Overview
XML Extensions includes many new patch operations for you to use in your mod. One of the main use-cases is to write auto-patchers for your mod for easy compatibility. For a quick summary of what is available, read [Patch Operations](https://github.com/15adhami/XmlExtensions/wiki/Patch-Operations).

Tools to help you debug and analyze your XML code are also included; look at [Debugging Tools](https://github.com/15adhami/XmlExtensions/wiki/Debugging-Tools) for more details. One of the main features is the addition of stack traces for XML patch operation errors.

XML Extensions allows you to create mod settings for your mod, all through XML! All the available pre-built UI elements are listed under "Setting" in the Reference. Read [How to Create Mod Settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings) to learn more.

Want a full example? Read [Creating An Entire Mod: Mood Matters](https://github.com/15adhami/XmlExtensions/wiki/Creating-An-Entire-Mod:-Mood-Matters). This mod uses many of the core features offered by XML Extensions, and is a good way to learn what this framework has to offer. 

The reference contains all the info about this framework.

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