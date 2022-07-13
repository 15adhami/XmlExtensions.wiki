```xml
<Operation Class="XmlExtensions.CreateVariable">
    <storeIn></storeIn>
    <value></value>
    <value2>default = null</value2>
    <fromXml>default = false</fromXml>
    <fromXml2>default = false</fromXml2>
    <defaultValue>default = null</defaultValue>
    <defaultValue2>default = null</defaultValue2>
    <operation>default = null</operation>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.CreateVariable` is a patch operation that is meant to allow the modder to reference some data, potentially apply a mathematical operation to it, then store it into a variable to use later. This operation can also be used to simply apply a mathematical operation between any two values. This contrasts with `XmlExtensions.PatchOperationMath` because in that operation one of the two inputs to the mathematical operation must the xpath of the node you are trying to edit.

This operation can be used to store any data type.

The string that is stored in `value` will be placed into the variable defined by `storeIn`. If `fromXml = true`, then `value` will be interpreted as an xpath to an `XmlNode`, and the value stored in there will be used instead. If `value2` is also given, then the mathematical operation given by `operation` will be applied to both values and stored in the variable. Finally, all occurrences of the variable in `apply` will be replaced by the value the operation returned, and then every patch operation in `apply` is run. Compatible with all patch operations, including those introduced by other mods.

# Parameters
* `string storeIn`: This is name of the variable that the final value will be stored in.

* `string value`: This is the value that will be stored in the variable. If `value2` is also defined, then the mathematical operation given by `operation` will be applied to both of these values.

* `string value2 = null`: If this is given, then the mathematical operation given by `operation` will be applied to both of these values.

* `bool fromXml = false`: If this is `true`, then `value` will be interpreted as an xpath to an `XmlNode` containing a value.

* `bool fromXml2 = false`: If this is `true`, then `value2` will be interpreted as an xpath to an `XmlNode` containing a value.

* `string defaultValue = null`: If `fromXml` is true but a node was failed to be found when using `value` as an xpath, then this value will be used instead.

* `string defaultValue2 = null`: If `fromXml2` is true but a node was failed to be found when using `value2` as an xpath, then this value will be used instead.

* `string operation = null` If `value2` is given, then this operation will be applied between `value` and `value2`, then stored into the variable. List of operations given below.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

### Possible operations:
* `+`: `var = value + value2`

* `-`: `var = value - value2`

* `*`: `var = value * value2`

* `/`: `var = value / value2`

* `%`: `var = value % value2`

* `^`: `var = value ^ value2`

* `log`: `var = log(value) with base value2`

* `min`: `var = Min(value, value2)`

* `max`: `var = Max(value, value2)`

* `average`: `var = (value + value2) / 2`

* `roundup`: Rounds up `value` to the nearest integer. If `value2` is given, rounds up `value` to the nearest multiple of `value2`

* `rounddown`: Rounds down `value` to the nearest integer. If `value2` is given, rounds down `value` to the nearest multiple of `value2`

* `roundnearest`: Rounds `value` to the nearest integer. If `value2` is given, rounds `value` to the nearest multiple of `value2`

* `concat`: `var = value | value2` where `|` represents concatenation

# Example
1. Here is a simple example of setting the value of gold to be equal to the mass of plasteel:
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

2. Another use for this is applying mathematical operations on other variables. This can be used to convert between units. You can ask for number of days or hours in your settings menu, but convert it to ticks to be used in the actual XML (days/hours are much more user-friendly compared to ticks). Here is an example of converting a percentage to a decimal:

```xml
<Operation Class="XmlExtensions.UseSetting">
    <modId>exampleMod</modId>
    <key>percentValue</key>
    <apply>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{percentValue}</value>
            <value2>100</value2>
            <operation>/</operation>
            <storeIn>decimalValue</storeIn>
            <apply>
                <Operation Class="SomePatchOperation">
                    <!--Use {decimalValue} wherever you want-->
                </Operation>
                <!--As many operations as you want-->
            </apply>
        </Operation>
    </apply>
</Operation>
```