```xml
<li Class="XmlExtensions.Setting.ToggleableSettings">
    <key></key>
    <caseTrue>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </caseTrue>
    <caseFalse>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </caseFalse>
</li>
```
# Description
`XmlExtensions.Setting.ToggleableSettings` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It will check to see whether a setting is true or false, and display settings depending on that value. It is useful, for example, if you want to enable/disable a certain feature of a mod, but only want to display the settings for that feature if the feature is enabled.

This is a special case of `XmlExtensions.Setting.SwitchSettings`.

# Parameters
* `string key`: The boolean setting that will be checked.

* `List<SettingContainer> caseTrue`: The list of settings that will be displayed if the setting associated with `key` is true.

* `List<SettingContainer> caseFalse`: The list of settings that will be displayed if the setting associated with `key` is false.

# Example

Read "How to Create Mod Settings"
