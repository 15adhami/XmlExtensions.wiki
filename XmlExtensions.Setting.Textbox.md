```xml
<li Class="XmlExtensions.Setting.Textbox">
    <key></key>
    <label></label>
    <anchor>default = Left</anchor>
    <defaultValue>default = null</defaultValue>
</li>
```
# Description
`XmlExtensions.Setting.Textbox` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a textbox that saves its string into the value associated with `key`. It will create a new string setting for your mod with key value `key` if it doesn't already exist. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSetting` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 22px.

# Parameters
* `string key`: This is the key of the string you want to assign to this textbox.

* `string label`: This string is printed next to the textbox.

* `string anchor = Left`: The alignment of the label. Can be Left, Middle, or Right.

* `string defaultValue = null`: the default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSetting` operation. This is generally only used if the setting will only be accessed with C# code.

# Example
```xml
<li Class="XmlExtensions.Setting.Textbox">
    <key>someKey</key>
    <label>Label for textbox</label>
    <defaultValue>Some text</defaultValue>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132083777-23cc0993-af91-42dc-8dca-0354a589de5c.png)
