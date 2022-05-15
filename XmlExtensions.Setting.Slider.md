```xml
<li Class="XmlExtensions.Setting.Slider">
    <key></key>
    <label>default = null</label>
    <defaultValue>default = null</defaultValue>
    <min></min>
    <max></max>
    <decimals>default = 6</decimals>
</li>
```
# Description
`XmlExtensions.Setting.Slider` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a slider in the mod settings window, to edit the float associated with `key`. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSetting` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 44px. If `label` is empty, then it is 22px. (The height of the slider is taller than how it visually appears).

# Parameters
* `string key`: This is the key of the setting you want to assign to this range assignor.

* `string label = null`: If provided, This string will be printed right above the setting. All occurrences of `{key}` will be replaced with the actual value in real-time. Example: assume the key is `exampleKey`, then we can print the value of the key by typing `<label>This is the value you selected: {exampleKey}</label>`. If left blank, no label will be printed.

* `bool defaultValue = null`: The default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSetting` or `XmlExtensions.OptionalPatch` operation. This is generally only used if the setting will only be accessed with C# code.

* `float min`: The minimum value of the slider.

* `float max`: The maximum value of the slider.

* `int decimals = 6`: The number of decimals places to round to. Set to 0 if you want integers only.

# Example
```xml
<li Class="XmlExtensions.Setting.Slider">
    <key>someKey1</key>
    <defaultValue>1.5</defaultValue>
    <min>0</min>
    <max>3</max>
    <label>The value you selected is: {someKey1}</label>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132070411-c1e08fdc-8a95-4646-91f8-d9f7b80e5f98.png)