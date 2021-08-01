```xml
<Operation Class="XmlExtensions.CreateVariable">
    <storeIn></storeIn>
    <brackets>default = {}</brackets>
    <value></value>
    <value2>default = ""</value2>
    <fromXml>default = false</fromXml>
    <fromXml2>default = false</fromXml2>
    <operation>default = ""</operation>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.CreateVariable` is a patch operation that is meant to allow the modder to reference some data, potentially apply a mathematical operation to it, then store it into a variable to use later. This operation can also be used to simply apply a mathematical operation between any two values. This contrasts with `XmlExtensions.PatchOperationMath` because in that operation one of the two inputs to the mathematical operation must the xpath of the node you are trying to edit.

The string that is stored in `value` will be placed into the variable defined by `storeIn` and `brackets`. If `fromXml = true`, then `value` will be interpreted as an xpath to an `XmlNode`, and the value stored in there will be used instead. If `value2` is also given, then the mathematical operation given by `operation` will be applied to both values and stored in the variable. Finally, all occurrences of the variable in `apply` will be replaced by the value the operation returned, and then every patch operation in `apply` is run. Compatible with all patch operations, including those introduced by other mods.

# Parameters
* `string storeIn`: This is name of the variable that the final value will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `string value`: This is the value that will be stored in the variable. If `value2` is also defined, then the mathematical operation given by `operation` will be applied to both of these values.

* `string value2 = ""`: If this is given, then the mathematical operation given by `operation` will be applied to both of these values.

* `bool fromXml = false`: If this is `true`, then `value` will be interpreted as an xpath to an `XmlNode` containing a value.

* `bool fromXml = true`: If this is `true`, then `value2` will be interpreted as an xpath to an `XmlNode` containing a value.

* `string operation = ""` If `value2` is given, then this operation will be applied between `value` and `value2`, then stored into the variable. List of operations given below.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

### Possible operations:
* `+`: `{xpath} = {xpath} + value`

* `-`: `{xpath} = {xpath} - value`

* `-2`: `{xpath} = value - {xpath}`

* `*`: `{xpath} = {xpath} * value`

* `/`: `{xpath} = {xpath} / value`

* `/2`: `{xpath} = value / {xpath}`

* `%`: `{xpath} = {xpath} % value`

* `%2`: `{xpath} = value % {xpath}`

* `^`: `{xpath} = {xpath} ^ value`

* `^2`: `{xpath} = value ^ {xpath}`

* `log`: `{xpath} = log({xpath}) with base value`

* `log2`: `{xpath} = log(value) with base {xpath}`

* `min`: `{xpath} = Min({xpath}, value)`

* `max`: `{xpath} = Max({xpath}, value)`

* `average`: `{xpath} = ({xpath} + value) / 2`

* `concat`: `{xpath} = {xpath} | value` where `|` represents concatenation

* `concat2`: `{xpath} = value | {xpath}`

# Example
Here is a simple example of setting the value of gold to be equal to the mass of plasteel:
```xml
<Operation Class="XmlExtensions.CreateVariable">
    <storeIn>valPlasteel</storeIn>
    <value>Defs/ThingDef[defName="Plasteel"]/statBases/Mass</value>
    <fromXml>true</fromXml>
    <apply>
        <Operation Class="PatchOperationReplace">
            <xpath>Defs/ThingDef[defName="Gold"]/statBases/MarketValue</xpath>
            <value>
                <MarketValue>{valPlasteel}</MarketValue>
            </value>
        </Operation>
    </apply>
</Operation>
```

