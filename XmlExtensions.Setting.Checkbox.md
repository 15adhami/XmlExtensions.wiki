```xml
<Operation Class="XmlExtensions.Setting.Checkbox">
    <key></key>
    <label></label>
    <defaultValue>default = null</defaultValue>
    <tooltip>default = null</tooltip>
    <spacing>default = -1</spacing>
</Operation>
```
# Description
`XmlExtensions.Setting.Checkbox` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It creates a checkbox in the mod settings window, to edit the boolean associated with `key`. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSettings` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 22px.

# Parameters
* `string key`: This is they key of the setting value you want to assign to this checkbox.

* `string label`: This string will be printed next to the checkbox.

* `bool defaultValue`: the default value of this setting. This may be skipped if you didn't use `key` in any `XmlExtensions.UseSettings` operation.

* `string tooltip`: This will be displayed when the user hovers their mouse over this setting.

# Example


