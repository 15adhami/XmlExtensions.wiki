```xml
<Operation Class="XmlExtensions.UseSettings">
    <modId></modId>
    <keys>
        <li>keyHere</li>
        <!--As many keys as you want-->
    </keys>
    <defaultValues>
        <li>defaultValueHere</li>
        <!--defaultValue for every key-->
    </defaultValues>
    <brackets>default = {}</brackets>    
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.UseSettings` is an alternative to `XmlExtensions.UseSetting`, meant to allow you to use multiple settings at the same time. It's purpose is simply to save time and typing by not requiring you to nest multiple `XmlExtensions.UseSetting` operations.

If a setting doesn't already yet exist, one will be created.

# Parameters
* `string modId`: A string which uniquely identifies your mod. Usually your mod name with no spaces is sufficient, it just needs to be unique enough where no one else will use the same ID for their mod.

* `List<string> keys`: The list of strings that identifies the mod settings

* `List<string> defaultValues`: The list of default values for the mod settings.

* `string brackets = {}`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `XmlContainer apply`: The patch operations in this container will be run, after replacing all occurrences of the variables with the values stored in the mod settings.

# Example
Here is an example of using three different settings:
```xml
<Operation Class="XmlExtensions.UseSettings">
    <modId>exampleId</modId>
    <keys>
	<li>key1</li>
	<li>key2</li>
	<li>key3</li>
    </keys>
    <defaultValues>
	<li>1</li>
	<li>2</li>
	<li>3</li>
    </defaultValues>
    <apply>
        <Operation Class="SomePatchOperation">
        </Operation>
    </apply>
</Operation>
```

