```xml
<Operation Class="XmlExtensions.SetSetting">
    <modId></modId>
    <key></key>
    <value></value>
    <value2>default = null</value2>
    <isKey>default = false</isKey>
    <isKey2>default = false</isKey2>
    <operation>default = null</operation>
</Operation>
```
# Description
`XmlExtensions.SetSetting` is a patch operation that allows you to manually change the value of a key to a given, or computed, value.
 
# Parameters
* `string modId`: The modId of your mod.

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
Updating the value of the setting `keyA` to be equal to the value 5:
```xml
<Operation Class="XmlExtensions.SetSetting">
    <modId>exampleModId</modId>
    <key>keyA</key>
    <value>5</value>
</Operation>
```