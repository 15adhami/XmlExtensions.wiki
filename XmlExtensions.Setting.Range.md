```xml
<Operation Class="XmlExtensions.Setting.Range">
    <key></key>
    <label></label>
    <defaultValue></defaultValue>
    <min></min>
    <max></max>
</Operation>
```
# Description
`XmlExtensions.Setting.Range` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It creates an integer range selector in the mod settings window, to edit the value associated with `key`. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSettings` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 44px.

# Parameters
* `string key`: This is they key of the setting value you want to assign to this range assignor.

* `string label`: This string will be printed right above the setting. All occurrences of `{key}` will be replaced with the actual value in real-time. Example: assume the key is `exampleKey`, then we can print the value of the key by typing `<label>This is the value you selected: {exampleKey}</label>`.

* `IntRange defaultValue`: the default value of this setting. This may be skipped if you didn't use `key` in any `XmlExtensions.UseSettings` operation.

* `int min`: The minimum value of the slider.

* `int max`: The maximum value of the slider.

# Example


