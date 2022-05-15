```xml
<li Class="XmlExtensions.Setting.RadioButton">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <label></label>
    <value></value>
    <tooltip>default = null</tooltip>
    <highlight>default = true</highlight>
</li>
```
# Description
`XmlExtensions.Setting.RadioButton` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It is similar to `Setting.RadioButtons`, but only creates one button. It allows for more flexibility in how you use radio buttons, since you can place other settings in-between these radio buttons.

If you want to apply a different patch depending on the button that is selected, [XmlExtensions.PatchByCase](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchByCase) will be useful as well.

The default height of each button, not including any extra spacing, is 28px.

# Parameters
* `string key`: This is the key of the setting that will be associated with the radio button.

* `string defaultValue = null`: The default value of this setting. You only need to define this tag for one of the radio buttons associated with the key.

* `string label`: The label that will be printed to the settings menu.

* `string value`: The value that the key will be set to if the button is selected.

* `string tooltip = null`: The string that will appear when the user hovers their mouse over the button.

* `bool highlight = true`: Whether or not the button should be highlighted when the mouse is hovered over it.

# Example
```xml
<li Class="XmlExtensions.Setting.RadioButton">
    <key>somekey</key>
    <defaultValue>value1</defaultValue>
    <value>value1</value>
    <label>option 1</label>
</li>
<li Class="XmlExtensions.Setting.RadioButton">
    <key>somekey</key>
    <value>value2</value>
    <label>option 2</label>
</li>
<li Class="XmlExtensions.Setting.RadioButton">
    <key>somekey</key>
    <value>value3</value>
    <label>option 3</label>
</li>
```