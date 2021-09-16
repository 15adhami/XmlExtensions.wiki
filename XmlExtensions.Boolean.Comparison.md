```xml
<Operation Class="XmlExtensions.Boolean.Comparison">
    <value1></value1>
    <value2></value2>
    <relation>default = eq</relation>
    <fromXml1>default = false</fromXml1>
    <fromXml2>default = false</fromXml2>
    <nonNumeric>default = false</nonNumeric>    
    <logic>default = "and"</logic>
</Operation>
```
# Description
`XmlExtensions.Boolean.Comparison` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement`, `XmlExtensions.EvaluateBoolean`, or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if the relation holds between `value1` and `value2`, otherwise returns `false`. If `fromXml1 = true`, then `value1` will be interpreted as an xpath to an `XmlNode` instead. Same with `fromXml2` and `value2`. 

# Parameters
* `string value1`: This is the first value for comparison.

* `string value2`: This is the second value for comparison.

* `string relation = eq`: The relation you want to compare between the values. List of relations given below.

* `bool fromXml1 = false`: If this is `true`, then `value1` will be interpreted as an xpath to an `XmlNode` instead.

* `bool fromXml2 = false`: If this is `true`, then `value2` will be interpreted as an xpath to an `XmlNode` instead.

* `bool nonNumeric = false`: If this is `true`, then the values will be interpreted as strings, and the comparisons will be based on dictionary order.

* `string logic = and`: can either be set to `and` or `or`. It is possible to use an xpath in `value` that points to more than one `XmlNode`. In those cases, if this is `and`, then the condition will return `true` only if the condition holds true for every node, if this is `or`, then the condition will return `true` only if the condition holds true for at least one node.

### Possible Relations
* `eq`: `a == b`

* `neq`: `a != b`

* `sl`: `a < b`

* `leq`: `a <= b`

* `sg`: `a > b`

* `geq`: `a >= b`

# Example
Look [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.IfStatement#example).

