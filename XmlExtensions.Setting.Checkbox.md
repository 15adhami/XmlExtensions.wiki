```xml
<li Class="XmlExtensions.Setting.Checkbox">
    <key></key>
    <label></label>
    <defaultValue>default = null</defaultValue>
    <tooltip>default = null</tooltip>
    <highlight>default = true</highlight>
</li>
```
# Description
`XmlExtensions.Setting.Checkbox` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a checkbox in the mod settings window, to edit the boolean associated with `key`. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSetting` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 22px.

# Parameters
* `string key`: This is the key of the setting you want to assign to this checkbox.

* `string label`: This string will be printed next to the checkbox.

* `bool defaultValue = null`: The default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSetting` or `XmlExtensions.OptionalPatch` operation. This is generally only used if the setting will only be accessed with C# code.

* `string tooltip = null`: This will be displayed when the user hovers their mouse over this setting.

* `bool highlight = true`: If this is true, then the setting will be highlighted when the mouse is placed over it.

# Example
Creating two checkboxes, one that is true, the other false:
```xml
<li Class="XmlExtensions.Setting.Checkbox">
    <label>Checkbox 1 label</label>
    <key>someKey1</key>
    <defaultValue>true</defaultValue>
</li>
<li Class="XmlExtensions.Setting.Checkbox">
    <label>Checkbox 2 label</label>
    <key>someKey2</key>
    <defaultValue>false</defaultValue>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132068357-00ac75b8-5797-4de5-9fa8-e089987324c1.png)

