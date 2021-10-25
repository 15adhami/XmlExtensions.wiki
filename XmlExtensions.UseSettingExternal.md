```xml
<Operation Class="XmlExtensions.UseSettingExternal">
    <ModClass></ModClass>
    <field></field> 
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.UseSettingExternal` allows you to use values stored in vanilla mod settings in your patch operations.

This is intended for modders who want to use mod settings in their patches, but don't want to use XML Extension's mod settings framework.

# Parameters
* `string ModClass`: The name of the class for the mod. The class is the one that inherits from `Verse.Mod`. Don't forget to prepend your namespace.

* `string field`: The name of the field that stores the setting you want to access. It should come from the class that inherits from `Verse.ModSettings`.

* `XmlContainer apply`: The patch operations in this container will be run, after replacing all occurrences of the variable with the value stored in the mod setting.

# Example
Here is an example of logging the value of a setting:
```xml
<Operation Class="XmlExtensions.UseSettingExternal">
    <ModSettingsClass>yourNamespace.yourSettingsClass</ModSettingsClass>
    <field>someField</field>
    <apply>
        <Operation Class="XmlExtensions.Log">
            <text>{someField}</text>
        </Operation>
    </apply>
</Operation>
```

