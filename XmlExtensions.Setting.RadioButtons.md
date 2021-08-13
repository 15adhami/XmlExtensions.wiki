```xml
<Operation Class="XmlExtensions.Setting.RadioButtons">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <spacing>default = -1</spacing>
    <buttons>
        <li>
            <label></label>
            <value></value>
        </li>
        <!--All buttons listed here-->
    </buttons>
</Operation>
```
# Description
`XmlExtensions.Setting.RadioButtons` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It creates a set of radio buttons in the settings menu. Each options has a label that is printed to the user, and a value that gets assigned to the setting associated with `key`. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSettings` operation, otherwise it may be left blank.

The default height of this setting, not including any extra spacing, is 28px.

# Parameters
* `string key`: This is they key of the setting value you want to assign to this range assignor.

* `string defaultValue`: the default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSettings` operation.

* `int spacing = -1`: The number of pixels between each radio button. If negative, will default to the value defined in `XmlExtensions.CreateSettings`.

# Example


