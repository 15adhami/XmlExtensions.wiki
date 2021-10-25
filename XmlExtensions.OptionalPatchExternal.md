```xml
<Operation Class="XmlExtensions.OptionalPatchExternal">
    <ModClass></ModClass>
    <field></field>
    <caseTrue>
        <!--Patch operations here-->
    </caseTrue>
    <caseFalse>
        <!--Patch operations here-->
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.OptionalPatchExternal` allows you to optionally apply patches depending on a boolean value stored in a vanilla mod settings menus.

This is intended for modders who want to use mod settings in their patches, but don't want to use XML Extension's mod settings framework.

# Parameters
* `string ModClass`: The name of the class for the mod. The class is the one that inherits from `Verse.Mod`. Don't forget to prepend your namespace.

* `string field`: The name of the field that stores the setting you want to access. It should come from the class that inherits from `Verse.ModSettings`.

* `XmlContainer caseTrue = null`: The patches in this container will be run if the setting is true. Can be skipped if no patches are needed to be run.

* `XmlContainer caseFalse = null`: The patches in this container will be run if the setting is false. Can be skipped if no patches are needed to be run.
