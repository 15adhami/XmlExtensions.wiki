```xml
<li Class="XmlExtensions.Setting.Checkbox">
    <key></key>
    <label></label>
    <defaultValue>default = null</defaultValue>
    <tooltip>default = null</tooltip>
    <highlight>default = true</highlight>
    <style>default = Checkbox</style>
    <height>default = 30</height>
</li>
```
# Description
`XmlExtensions.Setting.Checkbox` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a checkbox in the mod settings window that allows the user to assign a Boolean to the value associated with the given key.

The default height of this setting, not including any extra spacing, is 22px.

# Parameters
* `string key`: This is the key of the setting you want to assign to this checkbox.

* `string label`: This string will be printed next to the checkbox.

* `bool defaultValue = null`: The default value of this setting.

* `string tooltip = null`: This will be displayed when the user hovers their mouse over this setting.

* `bool highlight = true`: If this is true, then the setting will be highlighted when the mouse is placed over it. Only applies to `Checkbox` style.

* `Style style = Checkbox`: The visual style of the radio buttons. Can be `Checkbox`, `UIButton`, `OptionButton`, or `MainButton`. (See examples)

* `float height = 30`: The height of each button. Only applies if style is `UIButton`, `OptionButton`, or `MainButton`.

# Example
1. Creating two checkboxes, one that is true, the other false:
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

The `Checkbox` style:<br>
![image](https://github.com/user-attachments/assets/a4591144-8916-4512-b7f2-ae2b81b00f17)

The `UIButton` style:<br>
![image](https://github.com/user-attachments/assets/2f4644fb-c05c-487d-a073-78fdd216e6fd)

The `OptionButton` style:<br>
![image](https://github.com/user-attachments/assets/0956b163-3459-463b-bbd3-e16398534842)

The `MainButton` style:<br>
![image](https://github.com/user-attachments/assets/4baa9921-afe5-416a-9f02-ac6457e8ee83)