```xml
<Operation Class="XmlExtensions.UseSettingsExternal">
    <ModSettingsClass></ModSettingsClass>
    <brackets>default = {}</brackets>
    <fields>
        <li>fieldHere</li>
        <!--As many fields as you want-->
    </fields>=   
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.UseSettingsExternal` is an alternative to `XmlExtensions.UseSettingExternal`, meant to allow you to use multiple settings at the same time. It is meant for modders who want to use settings in their patches, but would prefer to use the vanilla style setting menus rather than XML Extension's. It's purpose is simply to save time and typing by not requiring you to nest multiple `XmlExtensions.UseSettingExternal` operations.

# Parameters
* `string ModSettingsClass`: The name of the class for the mod settings. The class is the one that inherits from `Verse.ModSettings`. Don't forget to prepend your namespace.

* `List<string> fields`: The list of fields.

* `string brackets = {}`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `XmlContainer apply`: The patch operations in this container will be run, after replacing all occurrences of the variables with the values stored in the mod settings.

# Example
Here is an example of using three different settings:
```xml
<Operation Class="XmlExtensions.UseSettingsExternal">
    <modId>exampleId</modId>
    <fields>
	<li>field1</li>
	<li>field2</li>
	<li>field3</li>
    </fields>
    <apply>
        <Operation Class="SomePatchOperation">
        </Operation>
    </apply>
</Operation>
```

