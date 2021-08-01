```xml
<Operation Class="XmlExtensions.CumulativeMath">
    <xpath></xpath>
    <storeIn></storeIn>
    <brackets>default = {}</brackets>
    <operation>default = ""</operation>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.CumulativeMath` is a patch operation that allows you to apply mathematical operations to all nodes returned by a given xpath, and store the result into a variable to use later. 

# Parameters
* `string storeIn`: This is name of the variable that the final value will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `string value`: This is the value that will be stored in the variable. If `value2` is also defined, then the mathematical operation given by `operation` will be applied to both of these values.

* `string value2 = ""`: If this is given, then the mathematical operation given by `operation` will be applied to both of these values.

* `bool fromXml = false`: If this is `true`, then `value` will be interpreted as an xpath to an `XmlNode` containing a value.

* `bool fromXml2 = false`: If this is `true`, then `value2` will be interpreted as an xpath to an `XmlNode` containing a value.

* `string operation = ""` If `value2` is given, then this operation will be applied between `value` and `value2`, then stored into the variable. List of operations given below.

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

* `concat`: `var = value | value2` where `|` represents concatenation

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

