```xml
<Operation Class="XmlExtensions.Setting.IntAdjuster">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <countChange></countChange>
    <min>default = 0</min>
</Operation>
```
# Description
`XmlExtensions.Setting.IntAdjuster` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It creates two buttons that either increment or decrement the value associated with `key` by `countChange`. It will create a new integer setting for your mod with key value `key` if it doesn't already exist. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSettings` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 24px.

# Parameters
* `string key`: This is they key of the float you want to assign to this slider.

* `int defaultValue`: the default value of this setting. This may be skipped if you didn't use `key` in any `XmlExtensions.UseSettings` operation.

* `int countChange`: The amount of value to increment or decrement the value by.

* `int min = 0`: The minimum value the value can be.

# Example


