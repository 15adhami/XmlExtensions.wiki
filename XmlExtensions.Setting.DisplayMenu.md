```xml
<Operation Class="XmlExtensions.Setting.DisplayMenu">
    <label></label>
    <menu></menu>
</Operation>
```
# Description
`XmlExtensions.Setting.DisplayMenu` is a setting that is meant to only be used in SettingsMenuDefs. It creates a button that displays the menu given in `<menu>` when pressed.

The default height of this setting, not including any extra spacing, is 30px.

# Parameters
* `string label`: The text that appears on the button.

* `string name`: The defName of the SettingsMenuDef you want to display.

