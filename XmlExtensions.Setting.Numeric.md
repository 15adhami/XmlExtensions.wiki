```xml
<li Class="XmlExtensions.Setting.Numeric">
    <key></key>
    <label>default = null</label>
    <defaultValue>default = null</defaultValue>
    <decimals>default = 0</decimals>
    <percent>default = false</percent>
    <min>default = null</min>
    <max>default = null</max>
</li>
```
# Description
`XmlExtensions.Setting.Numeric` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a textbox that only allows numerical input, and saves it into the value associated with `key`.

The default height of this setting, not including any extra spacing, is 22px.

# Parameters
* `string key`: This is the key of the float you want to assign to this textbox.

* `string label = null`: If provided, this string is printed next to the textbox.

* `float defaultValue = null`: The default value of this setting.

* `int decimals = 0`: The number of decimals places to round to. Set to 0 to only allow integer input.

* `bool percent = false`: Set to true to display a percent symbol after the textbox.

* `float min = null`: The minimum value the value can be.

* `float max = null`: The maximum value the value can be.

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
![image](https://github.com/user-attachments/assets/0902132f-ac24-46f0-977b-15f76622a3bd)
