```xml
<li Class="XmlExtensions.Setting.Numeric">
    <key></key>
    <label></label>
    <defaultValue>default = null</defaultValue>
    <min></min>
    <max></max>
</li>
```
# Description
`XmlExtensions.Setting.Numeric` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a textbox that only allows numeric entry, and saves it into the value associated with `key`. It will create a new float setting for your mod with key value `key` if it doesn't already exist. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSetting` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 22px.

# Parameters
* `string key`: This is the key of the float you want to assign to this textbox.

* `string label`: This string is printed next to the textbox.

* `float defaultValue = null`: The default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSetting` operation. This is generally only used if the setting will only be accessed with C# code.

* `float min`: The minimum value the value can be.

* `float max`: The maximum value the value can be.

# Example
```xml
<li Class="XmlExtensions.Setting.Numeric">
    <key>someKey1</key>
    <label>Numeric label here</label>
    <defaultValue>1</defaultValue>
    <min>0</min>
    <max>10</max>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132069171-74da7656-8189-4096-8bc7-37075c3aa09e.png)
