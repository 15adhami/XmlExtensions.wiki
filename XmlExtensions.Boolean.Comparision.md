```xml
<Operation Class="XmlExtensions.Boolean.Comparision">
    <value></value>
    <value2>default = ""<value2>
    <fromXml>default = false</fromXml>
    <isString>default = false</isString>
    <relation></relation>
    <logic>default = "and"</logic>
</Operation>
```
# Description
`XmlExtensions.Boolean.Comparision` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if relation holds between the value stored in the xpath and `value`, otherwise returns `false`. If `fromXml = true`, then value will be interpreted as an xpath to an `XmlNode` instead. If `value2` is supplied, then the comparison is done between `value` and `value2`.

# Parameters
* `string value`: This is the value that the xpath will be compared to. Or will be compared to `value2` if it is supplied.

* `string value2`: If this is supplied, then this will be compared to `value` instead of the xpath.

* `bool fromXml`: If this is `true`, then value will be interpreted as an xpath to an `XmlNode` instead.

* `bool isString`: If this is `true`, then the values will be interpreted as strings, and the comparisons will be based on dictionary order.

* `string relation`: The relation you want to compare between the values. List of relations given below.

* `string logic`: can either be set to `and` or `or`. It is possible to use an xpath that points to more than one `XmlNode`. In those cases, if this is `and`, then the condition will return `true` only if the condition holds true for every node, if this is `or`, then the condition will return `true` only if the condition holds true for at least one node.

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

