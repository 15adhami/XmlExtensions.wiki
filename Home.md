Welcome to the XML Extensions wiki! Use the sidebar to navigate the wiki. This framework supports RimWorld version 1.3. Version 1.2 also exists, but is no longer supported. You may still use it, but expect the UI to look different and expect a few missing features.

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
NuGet link: https://www.nuget.org/packages/15adhami.XmlExtensions/

Join the discord! https://discord.gg/mrrEhHnSQy

Steam link: https://steamcommunity.com/sharedfiles/filedetails/?id=2574315206

# Overview
XML Extensions includes many patch operations and features for you to use in your mod. Tools to help you debug and analyze your XML code are also included; look at [Debugging Tools](https://github.com/15adhami/XmlExtensions/wiki/Debugging-Tools) to read a summary.

Here is a summary of what each category of patch operations do:

* Patch Operations - These are just standard operations that you would expect. They each edit the XML document in a unique way. Includes operations such as `PatchOperationAddOrReplace` and `PatchOperationMath`.
* DefDatabase Operations - These are like the regular patch operations, but they directly patch the DefDatabase rather than the XML Document. You can use this to avoid dealing with inheritance or to patch generated Defs such as meat. Includes operations such as `DefDatabaseOperationAdd` and `DefDatabaseOperationReplace`.
* Data Operations - These operations are focused on manipulating or accessing data, potentially from the XML document itself. Includes operations such as `CreateVariable` and `GetAttribute`.
* Control Operations - These operations control how other operations should run. Includes operations such as `FindMod`, `ForLoop`, and `IfStatement`.
* Performance Operations - These operations are meant to help you increase the speed of your patches. Includes operations such as `CreateDocument` and `StopwatchStart`. Other debugging related operations are included here as well, such as `Log`.
* Boolean - These are a special operation type that are meant to only be used in `IfStatement` or `EvaluateBoolean`. They allow you to form boolean statements which are then evaluated.
* Mod Settings - These patch operations are all related to mod settings. You can use these operations to reference mod settings in your patch operations. Includes operations such as `UseSetting` and `OptionalPatch`.
* Setting - These are special containers that are meant to be used in SettingsMenuDefs. Read [How to Create Mod Settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings) to learn more.

