```xml
<Operation Class="XmlExtensions.Action.SetSetting">
    <key></key>
    <value></value>
    <value2>default = null</value2>
    <isKey>default = false</isKey>
    <isKey2>default = false</isKey2>
    <operation>default = null</operation>
</Operation>
```
# Description
`XmlExtensions.Action.SetSetting` is an Action that allows you to change the value of a key to a given, or computed, value.
 
# Parameters
* `string key`: The key that you want to edit.

* `string value`: The value you want to set the key to.

* `string value2`: If applying a mathematical operation, this is the second value.

* `bool isKey = false`:, If set to true, then `value` will be interpreted as a key to a setting, and its value will be used instead.

* `bool isKey2 = false`:, If set to true, then `value2` will be interpreted as a key to a setting, and its value will be used instead.

* `string operation = null`: The operation you want to apply between `value` and `value2`, leave blank if you do not want to apply a mathematical operation.

### Possible operations:
`+`: `var = value + value2`

`-`: `var = value - value2`

`*`: `var = value * value2`

`/`: `var = value / value2`

`%`: `var = value % value2`

`^`: `var = value ^ value2`

`log`: `var = log(value) with base value2`

`min`: `var = Min(value, value2)`

`max`: `var = Max(value, value2)`

`average`: `var = (value + value2) / 2`

`concat`: `var = value | value2 where | represents concatenation`

# Example
Setting a setting to a specific value:
```xml
<li Class="XmlExtensions.Action.SetSetting">
    <key>keyA</key>
    <value>2</value>
</li>
```


Updating the value of the setting `keyA` to be the sum of two other keys on every frame that the settings menu is open:
```xml
<XmlExtensions.SettingsMenuDef>
    <defName>ExampleMenu</defName>
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
        <!-- Settings here -->
    </settings>
    <onFrameActions>
        <li Class="XmlExtensions.Action.SetSetting">
            <key>keyA</key>
            <value>keyB</value>
            <value2>keyC</value2>
            <isKey>true</isKey>
            <isKey2>true</isKey2>
            <operation>+</operation>
        </li>
    </onFrameActions>
</XmlExtensions.SettingsMenuDef>
```