```xml
<li Class="XmlExtensions.Setting.CollapsibleSettings">
    <label></label>
    <tooltip>default = null</tooltip>
    <headerFont>default = Small</headerFont>
    <defaultState>default = Closed</defaultState>
    <anchor>default = Left</anchor>
    <settings>
        <li Class="XmlExtensions.Setting.*">
        </li>
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.ToggleableSettings` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It will check to see whether a setting is true or false, and display settings depending on that value. It is useful, for example, if you want to display the settings for a feature of your mod only if the feature is enabled.

This is a special case of `XmlExtensions.Setting.SwitchSettings`.

# Parameters
* `string label`: The label to be displayed as the header.

* `string tooltip = null`: If provided, this text will be shown as a tooltip when you hover your mouse over the heading.

* `GameFont headerFont = Small`: The font size for the header of the `CollapsibleSettings`. Can be `Tiny`, `Small`, or `Medium`.

* `State defaultState = Closed`: The default state of the `CollapsibleSettings` each time the settings menu is opened. Can be `Open` or `Closed`.

* `Anchor anchor = Left`: The position of the label in the heading. Can be `Left` or `Middle`.

* `List<SettingContainer> settings`: The list of settings that will be displayed when the collapsible settings is toggled open.

# Example
An example of putting each collapsible setting in a `Setting.Section`:
![image](https://github.com/user-attachments/assets/1c910a82-7d2a-4001-bce0-69d0f5f59ea2)