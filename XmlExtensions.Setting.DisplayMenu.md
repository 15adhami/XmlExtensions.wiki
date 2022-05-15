```xml
<li Class="XmlExtensions.Setting.DisplayMenu">
    <label></label>
    <menu></menu>
</li>
```
# Description
`XmlExtensions.Setting.DisplayMenu` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a button that changes the displayed menu to the menu given in `<menu>` when pressed.

The default height of this setting, not including any extra spacing, is 30px.

# Parameters
* `string label`: The text that appears on the button.

* `string menu`: The defName of the SettingsMenuDef you want to display.