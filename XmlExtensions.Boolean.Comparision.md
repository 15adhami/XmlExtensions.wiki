```xml
<Operation Class="XmlExtensions.Boolean.Comparision">
    <value1></value1>
    <value2><value2>
    <fromXml>default = false</fromXml>
    <nonNumeric>default = false</nonNumeric>
    <relation></relation>
    <logic>default = "and"</logic>
</Operation>
```
# Description
`XmlExtensions.Boolean.Comparision` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if the relation holds between `value1` and `value2`, otherwise returns `false`. If `fromXml1 = true`, then `value1` will be interpreted as an xpath to an `XmlNode` instead. Same with `fromXml2`. 

# Parameters
* `string value1`: This is the first value for comparison.

* `string value2`: This is the second value for comparison.

* `bool fromXml1`: If this is `true`, then `value1` will be interpreted as an xpath to an `XmlNode` instead.

* `bool fromXml2`: If this is `true`, then `value2` will be interpreted as an xpath to an `XmlNode` instead.

* `string relation`: The relation you want to compare between the values. List of relations given below.

* `bool nonNumeric`: If this is `true`, then the values will be interpreted as strings, and the comparisons will be based on dictionary order.

* `string logic`: can either be set to `and` or `or`. It is possible to use an xpath in `value` that points to more than one `XmlNode`. In those cases, if this is `and`, then the condition will return `true` only if the condition holds true for every node, if this is `or`, then the condition will return `true` only if the condition holds true for at least one node.

### Possible Relations
* `eq`: `a == b`

* `neq`: `a != b`

* `sl`: `a < b`

* `leq`: `a <= b`

* `sq`: `a > b`

* `geq`: `a >= b`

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

