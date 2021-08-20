```xml
<Operation Class="XmlExtensions.Setting.Slider">
    <key></key>
    <label></label>
    <defaultValue>default = null</defaultValue>
    <min></min>
    <max></max>
    <integer>default = false</integer>
</Operation>
```
# Description
`XmlExtensions.Setting.Slider` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It creates a slider in the mod settings window, to edit the float associated with `key`. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSetting` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 44px.

# Parameters
* `string key`: This is they key of the setting value you want to assign to this range assignor.

* `string label`: This string will be printed right above the setting. All occurrences of `{key}` will be replaced with the actual value in real-time. Example: assume the key is `exampleKey`, then we can print the value of the key by typing `<label>This is the value you selected: {exampleKey}</label>`.

* `float defaultValue`: The default value of this setting. This may be skipped if you didn't use `key` in any `XmlExtensions.UseSettings` operation.

* `float min`: The minimum value of the slider.

* `float max`: The maximum value of the slider.

* `bool integer = false`: If this is true, then the slider will be restricted to integral values.

# Example

Read "How to Create Mod Settings"
