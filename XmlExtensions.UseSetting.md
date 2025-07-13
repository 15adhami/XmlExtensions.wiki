```xml
<Operation Class="XmlExtensions.UseSetting">
    <modId></modId>
    <key></key>
    <defaultValue></defaultValue>
    <brackets>default = {}</brackets>    
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.UseSetting` allows you to use one of the values saved in your mod settings in your patch operations. You need to give `XmlExtensions` your mod's `modId`, which is a string that uniquely identifies your mod. Usually your mod name with no spaces is sufficient. You also need to supply a `key`, which is a string that identifies the setting you want to use. The setting value will be stored in a variable which is created using the `key` and `brackets`, then the operations in `apply` are run after replacing the variable with the appropriate value.

If a setting with `key` doesn't already yet exist, one will be created.

If you want the value of the setting to be editable by the user, you must create a SettingsMenuDef. Because this is a patch operation, changes to settings will only apply upon restarting the game.

# Parameters
* `string modId`: A string which uniquely identifies your mod. Usually your mod name with no spaces is sufficient, it just needs to be unique enough where no one else will use the same ID for their mod.

* `string key`: A string that identifies the mod setting value.

* `string defaultValue`: The default value of the mod setting. You MUST supply a value here, even if you already did in `XmlExtensions.CreateSettings`.

* `string brackets = {}`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable. Primarily used when you want to use the value within the name of an XML node itself (example: <(yourKey)></(yourKey)>)

* `XmlContainer apply`: The patch operations in this container will be run, after replacing all occurrences of the variable with the value stored in the mod setting.

# Example
Here is an example of changing the market value of gold to a setting defined by the user.
```xml
<Operation Class="XmlExtensions.UseSetting">
    <modId>exampleId</modId>
    <key>valGold</key>
    <defaultValue>10</defaultValue>
    <apply>
        <Operation Class="PatchOperationReplace">
            <xpath>Defs/ThingDef[defName="Gold"]/statBases/MarketValue</xpath>
            <value>
                <MarketValue>{valGold}</MarketValue>
            </value>
        </Operation>
    </apply>
</Operation>
```

