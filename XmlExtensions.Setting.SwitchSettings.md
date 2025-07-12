```xml
<li Class="XmlExtensions.Setting.SwitchSettings">
    <key></key>
    <cases>
        <li>
            <value>value here</value>
            <settings>
                <li Class="XmlExtensions.Setting.Something">
                </li>
                <!--As many settings as you want-->
            </settings>
        </li>
        <!--As many cases as you want-->
    </cases>
</li>
```
# Description
`XmlExtensions.Setting.SwitchSettings` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It is similar to a switch-case block in programming. You give a key, and depending on the value of that key, it will display a different set of settings with a matching value.

This is a generalization of `XmlExtensions.Setting.ToggleableSettings`.

# Parameters
* `string key`: The setting that will be checked.

* `List<SwitchSetting> cases`: The list of cases. Each case contains a list of settings to display and a value that the key must be in order to display those settings.

# Example

This is mostly useful for displaying a different set of settings depending on which option is selected in a Setting.RadioButton.