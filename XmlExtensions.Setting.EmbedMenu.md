```xml
<li Class="XmlExtensions.Setting.EmbedMenu">
    <menu></menu>
</li>
```
# Description
`XmlExtensions.Setting.DisplayMenu` is a setting that is meant to only be used in SettingsMenuDefs. It is used to make it easier to manage large SettingsMenuDefs. It essentially copy/pastes all of the setting from the given menu.

For example, assume your menu has 4 tabs, and each have a lot of settings. Then you can define each tab's settings own SettingsMenuDef, and simply call this setting in each of the 4 tabs instead. That way you can write the settings of each tab in their own separate XML file.

# Parameters
* `string name`: The defName of the SettingsMenuDef you want to display the settings of.

