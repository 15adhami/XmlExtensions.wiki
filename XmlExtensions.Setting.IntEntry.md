```xml
<li Class="XmlExtensions.Setting.IntEntry">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <multiplier>default = 1</multiplier>
    <min>default = null</min>
    <max>default = null</max>
</li>
```
# Description
`XmlExtensions.Setting.IntEntry` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a textbox in the mod settings window, to edit the integer associated with `key`. The textbox will have buttons on either side of it that will increment or decrement the value by either 1 or 10. It will create a new integer setting for your mod with key value `key` if it doesn't already exist. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSetting` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 24px.

# Parameters
* `string key`: This is the key of the float you want to assign to this slider.

* `int defaultValue = null`: The default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSetting` operation. This is generally only used if the setting will only be accessed with C# code.

* `int multiplier = 1`: Multiplies the button values. The default values allow the user to increment or decrement the value by either 1 or 10.

* `int min = null`: If provided, this will be the minimum value for the IntEntry.

* `int max = null`: If provided, this will be the maximum value for the IntEntry.

# Example
```xml
<li Class="XmlExtensions.Setting.IntEntry">
    <key>someKey1</key>
    <defaultValue>1</defaultValue>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132069033-a52f8de9-618a-4c8d-82ed-8c30327b053f.png)