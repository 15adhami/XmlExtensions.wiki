```xml
<XmlExtensions.SettingsMenuDef>
    <modId></modId>
    <defName>default = null</defName>
    <label>default = null</label>
    <defaultSpacing>default = 0</defaultSpacing>
    <settings>
        <!-- List of settings here -->
        <li Class="XmlExtensions.Setting.*">
            <!-- Setting code here -->
        </li>        
    </settings>
    <preOpenActions>
        <!-- Optional: Actions to run before menu opens -->
    </preOpenActions>
    <postCloseActions>
        <!-- Optional: Actions to run after menu closes -->
    </postCloseActions>
    <keyedActions>
        <!-- Optional: C# hooks triggered when specific settings are saved -->
    </keyedActions>
</XmlExtensions.SettingsMenuDef>
```
# Description
`XmlExtensions.SettingsMenuDef` Is a type of Def that allows you to create a mod settings window for your mod. Your mod settings menu will appear listed under the normal Mod Options menu. You must provide the `modId` for your mod, which is usually just set to your PackageID. The name of your mod in the settings window will appear as whatever you enter in `label`.

This only creates the settings listed and defines the settings window for your mod. You must use the settings either in the patch operation `XmlExtensions.UseSetting` or in your C# code using `XmlExtensions.SettingsManager.GetSetting(string modId, string key)`, which will return the value as a string (you must parse the string as the data type you want).

# Parameters
* `string modId`: A string which uniquely identifies your mod. Using your PackageID is standard.

* `string defName`: the defName of the Def. You can usually skip this, as XML Extensions will automatically assign a defName based on your modId if left blank. It is useful to provide a defName to make submenus for `Setting.EmbedMenu` or `Setting.DisplayWindow`, or to target via xpath.

* `string label = null`: The name of your mod. If this node is skipped, then this menu will become a _submenu_ and must be displayed using `Setting.DisplayMenu`, `Setting.DisplayWindow`, or `Setting.EmbedMenu`.

* `int defaultSpacing = 0`: Pixel spacing between each setting in the menu.

* `List<XmlExtensions.Setting> settings`: A list of settings (e.g. sliders, checkboxes, text inputs). They will be displayed in the order listed.

* `List<ActionContainer> preOpenActions = null`: List of Actions that are executed each time the menu is opened. Can be used to run any Actions or custom C# code.

* `List<ActionContainer> postCloseActions = null`: List of Actions that are executed each time the menu is closed. Can be used to run any Actions or custom C# code.

* `List<KeyedAction> keyedActions = null`: List of KeyedActions that will be applied when the associated keys are saved. This is used only to allow you to add C# code to your menu.

# Example
Read [How to Create Mod Settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings).
