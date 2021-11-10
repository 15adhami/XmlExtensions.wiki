Here is a summary of what each category of patch operations do:

* Patch Operations - These are just standard operations that you would expect. They each edit the XML document in a unique way. Includes operations such as `PatchOperationAddOrReplace` and `PatchOperationMath`.
* DefDatabase Operations - These are like the regular patch operations, but they directly patch the DefDatabase rather than the XML Document. You can use this to avoid dealing with inheritance or to patch generated Defs such as meat. Includes operations such as `DefDatabaseOperationAdd` and `DefDatabaseOperationReplace`.
* Data Operations - These operations are focused on manipulating or accessing data, potentially from the XML document itself. Includes operations such as `CreateVariable` and `GetAttribute`.
* Control Operations - These operations control how other operations should run. Includes operations such as `FindMod`, `ForLoop`, and `IfStatement`.
* Performance Operations - These operations are meant to help you increase the speed of your patches. Includes operations such as `CreateDocument` and `StopwatchStart`. Other debugging related operations are included here as well, such as `Log`.
* Boolean - These are a special operation type that are meant to only be used in `IfStatement` or `EvaluateBoolean`. They allow you to form boolean statements which are then evaluated.
* Mod Settings - These patch operations are all related to mod settings. You can use these operations to reference mod settings in your patch operations. Includes operations such as `UseSetting` and `OptionalPatch`.
* Setting - These are special containers that are meant to be used in SettingsMenuDefs. Read [How to Create Mod Settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings) to learn more.