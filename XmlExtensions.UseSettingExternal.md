```xml
<Operation Class="XmlExtensions.UseSettingExternal">
    <ModSettingsClass></ModSettingsClass>
    <field></field>
    <brackets>default = {}</brackets>   
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.UseSettingExternal` allows you to use values stored in vanilla mod settings in your patch operations. It can be used to access any static C# value from any class, however.

This is intended for modders who want to use mod settings in their patches, but don't want to use XML Extension's mod settings framework.

# Parameters
* `string ModSettingsClass`: The name of the class for the mod settings. The class is the one that inherits from `Verse.ModSettings`. Don't forget to prepend your namespace.

* `string field`: The name of the field that stores the setting you want to access.

* `string brackets = {}`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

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

