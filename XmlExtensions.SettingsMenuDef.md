```xml
<XmlExtensions.SettingsMenuDef>
    <modId></modId>
    <defName>default = null</defName>
    <label>default = null</label>
    <defaultSpacing>default = 2</defaultSpacing>
    <settings>
        <!--List of settings here-->
        <li Class="XmlExtensions.Setting.Something">
            <!-- Setting code here-->
        </li>        
    </settings>
    <preOpenActions>
        <!--List of ActionContainers here-->
    </preOpenActions>
    <onFrameActions>
        <!--List of ActionContainers here-->
    </onFrameActions>
    <postCloseActions>
        <!--List of ActionContainers here-->
    </postCloseActions>
    <keyedActions>
        <!--List of KeyedActions here-->
    </keyedActions>
</XmlExtensions.SettingsMenuDef>
```
# Description
`XmlExtensions.SettingsMenuDef` Is a type of Def that allows you to create a mod settings window for your mod. Your mod settings menu will appear listed under the normal Mod Options menu. You must provide the `modId` for your mod, which is usually just set to your PackageID. The name of your mod in the settings window will appear as whatever you enter in `label`.

This only creates the settings listed and defines the settings window for your mod. You must use the settings either in the patch operation `XmlExtensions.UseSetting` or in your C# code using `XmlExtensions.SettingsManager.GetSetting(string modId, string key)`, which will return the value as a string (you must parse the string as the data type you want).

# Parameters
* `string modId`: A string which uniquely identifies your mod. Using your PackageID is standard.

* `string defName`: the defName of the Def. You can usually skip this, as XML Extensions will automatically assign a defName based on your modId if left blank. Could be useful if you have multiple submenus and want to reference them with xpath.

* `string label = null`: The name of your mod. If this node is skipped, then this menu will become a submenu and must be displayed using `Setting.DisplayMenu`, `Setting.DisplayWindow`, or `Setting.EmbedMenu`.

* `int defaultSpacing = 2`: The default spacing in pixels between settings in your mod setting window.

* `List<XmlExtensions.Setting> settings`: List of settings you want to appear in your mod settings window. They will appear in the same order you list them, with `defaultSpacing` number of pixels in between each setting.

* `List<ActionContainer> preOpenActions = null`: List of ActionContainers that will be applied when this menu is opened. Can be used to run any patch operations or custom C# code.

* `List<ActionContainer> onFramesActions = null`: List of ActionContainers that will be applied every frame that the menu is opened. Can be used to run any patch operations or custom C# code.

* `List<ActionContainer> postCloseActions = null`: List of ActionContainers that will be applied when this menu is closed. Can be used to run any patch operations or custom C# code.

* `List<KeyedAction> keyedActions = null`: List of KeyedActions that will be applied when the associated keys are saved. This is used only to allow you to add C# code to your menu, otherwise you may skip this.

# Example
Read [How to Create Mod Settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings).
