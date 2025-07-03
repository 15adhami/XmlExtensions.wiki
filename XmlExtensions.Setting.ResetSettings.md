```xml
<li Class="XmlExtensions.Setting.ResetSettings">
    <label>default = Reset Settings</label>
    <confirm>default = true</confirm>
    <keys>default = null</keys>
    <message>default = null</message>
    <tKeyMessage>default = null</tKeyMessage>
</li>
```
# Description
`XmlExtensions.Setting.ResetSettings` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a button that resets the settings of your mod back to default. You may choose to reset specific settings, or all of them. You may also choose whether a confirmation message should appear. If you want to set settings to a specific value, use [XmlExtensions.Setting.ApplyActions](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.ApplyActions) along with [XmlExtensions.Action.SetSetting](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Action.SetSetting).

The default height of this setting, not including any extra spacing, is 30px.

# Parameters
* `string label = "Reset Settings"`: The text that appears on the button.

* `bool confirm = true`: If this is true, a confirmation dialog will appear when the button is pressed.

* `List<string> keys = null`: The list of settings that will be reset to default when this button is pressed. If this is null, then it will reset every setting.

* `string message = null`: This is the message that will be displayed in the confirmation dialogue. If not provided, the default message will be "Are you sure?"

* `string tKeyMessage = null`: The translation key for the confirmation message.

# Example

1. The quickest way to reset every setting with one button. Because the list of keys defaults to null, it will reset every setting.
```xml
<li Class="XmlExtensions.Setting.ResetSettings"/>
```
![image](https://user-images.githubusercontent.com/35755361/132070254-f15c50fc-a125-411f-a6e9-61f2220c1062.png)

2. Resetting a specific setting with no confirmation:
```xml
<li Class="XmlExtensions.Setting.ResetSettings">
    <label>Reset someKey</label>
    <confirm>false</confirm>
    <keys>
        <li>someKey</li>
    </keys>
</li>
```
