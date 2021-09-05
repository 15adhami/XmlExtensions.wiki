```xml
<XmlExtensions.SettingsMenuDef>
    <defName></defName>
    <modId></modId>
    <label></label>
    <defaultSpacing>default = 2</defaultSpacing>
    <settings>
        <!--List of settings here-->
        <li Class="XmlExtensions.Setting.Something">
            <!-- Setting code here-->
        </li>        
    </settings>
</XmlExtensions.SettingsMenuDef>
```
# Description
`XmlExtensions.SettingsMenuDef` Is a type of Def that allows you to create a mod settings window for your mod. The mod settings window will appear under "More Mod Settings" under the normal "Mod Settings" button. You must provide the `modId` for your mod. The name of your mod in the settings window will appear as whatever you enter in `label`.

This only creates the settings listed and defines the settings window for your mod. You must use the settings either in the patch operation `XmlExtensions.UseSetting` or in your C# code using `XmlExtensions.SettingsManager.GetSetting(string modId, string key)`, which will return the value as a string.

# Parameters
* `string defName`: the defName of the Def. It can be anything unique, as long as it has no periods in it. You may choose to use your modId but with any periods replaced by underscores.

* `string modId`: A string which uniquely identifies your mod. Usually your mod name with no spaces is sufficient, it just needs to be unique enough where no one else will use the same ID for their mod.

* `string label`: The string that will appear in the "More Mod Settings" menu. Usually should set to the name of your mod.

* `int defaultSpacing = 2`: The default spacing in pixels between settings in your mod setting window.

* `List<XmlExtensions.Setting> settings`: List of settings you want to appear in your mod settings window. They will appear in the same order you list them, with `defaultSpacing` number of pixels in between each setting.

# Example
Read "How to Create Mod Settings".

