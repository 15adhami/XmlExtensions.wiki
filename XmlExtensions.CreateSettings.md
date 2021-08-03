```xml
<Operation Class="XmlExtensions.CreateSettings">
    <modId></modId>
    <label></label>
    <defaultSpacing>default = 2</defaultSpacing>
    <settings>
        <!--List of settings here-->
        <li Class="XmlExtensions.Setting.Something">
            <!-- Setting code here-->
        </li>        
    </settings>
</Operation>
```
# Description
`XmlExtensions.CreateSettings` allows you to create a mod settings window for your mod. The mod settings window will appear under "More Mod Settings" under the normal "Mod Settings" window. You must provide the `modId` for your mod. The name of your mod in the settings window will appear as whatever you enter in `label`. If you use this operation multiple times, then it will start appending more settings to your mod settings screen if they all have the same `modId`. This can be useful if you are trying to add settings using a loop.

This operation only creates the settings listed and defines the settings window for your mod. You must use the settings either in the patch operation `XmlExtensions.UseSetting` or in your C# code using ```c# XmlExtensions.XmlMod.GetSetting(string modId, string key)```, which will return the value as a string.

# Parameters
* `string modId`: A string which uniquely identifies your mod. Usually your mod name with no spaces is sufficient, it just needs to be unique enough where no one else will use the same ID for their mod.

* `string label`: The string that will appear in the "More Mod Settings" menu. Usually should set to the name of your mod.

* `string defaultSpacing`: The default spacing in pixels between settings in your mod setting window. Individual settings may override this value.

* `List<XmlExtensions.Setting> settings`: List of settings you want to appear in you mod settings window. They will appear in the same order you list them, with `defaultSpacing` number of pixels in between each setting.

# Example
Here is an example of a simple mod settings window.
```xml
<Operation Class="XmlExtensions.CreateSettings">
    <modId>exampleId</modId>
    <label>Example Mod</label>
    <settings>
        <li Class="XmlExtensions.Setting.Checkbox">
            
        </li>
    </settings>
</Operation>
```

