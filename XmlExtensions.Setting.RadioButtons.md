```xml
<Operation Class="XmlExtensions.Setting.RadioButtons">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <spacing>default = -1</spacing>
    <buttons>
        <li>
            <label></label>
            <value></value>
            <tooltip>default = null</tooltip>
        </li>
        <!--All buttons listed here-->
    </buttons>
</Operation>
```
# Description
`XmlExtensions.Setting.RadioButtons` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It creates a set of radio buttons in the settings menu. Each option has a label that is printed to the user, and a value that gets assigned to the setting associated with `key`. `defaultValue` is only required if you didn't use `key` in any `XmlExtensions.UseSetting` operation, otherwise it may be left blank.

If you want to apply a different patch depending on the button that is selected, `XmlExtensions.PatchByCase` will be useful as well.

The default height of each button, not including any extra spacing, is 28px.

# Parameters
* `string key`: This is the key of the setting that will be associated with the radio buttons.

* `string defaultValue = null`: The default value of this setting. This may be skipped if you already used `key` in any `XmlExtensions.UseSetting` operation. This is generally only used if the setting will only be accessed with C# code.

* `int spacing = -1`: The number of pixels between each radio button. If negative, will default to the value defined in `XmlExtensions.CreateSettings`.

# Example

Read "How to Create Mod Settings"
