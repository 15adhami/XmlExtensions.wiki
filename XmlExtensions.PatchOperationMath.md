```xml
<Operation Class="XmlExtensions.PatchOperationMath">
    <xpath></xpath>
    <value></value>
    <operation></operation>
    <fromXml>default = false</fromXml>
    <rangeMin>
        default = null
    <rangeMin>
    <rangeMax>
        default = null
    <rangeMax>
</Operation>
```
# Description
This patch operation computes a binary operation between the value in the xpath and `value`, and stores it into the node referenced by the xpath.

# Parameters
* `string xpath`: The xpath of the node you want to edit and replace.

* `string value`: This is the second value that will be used for binary operation. Will be interpreted as either a numeric value, an xpath, or a string depending on `operation` and `fromXml`.

* `string operation`: Determines the mathematical operation that will be applied. If doing a unary operation, `value` will be ignored. Operations listed below.

* `bool fromXml = false`: If `true`, then the string stored in `value` will be interpreted as the xpath to a node instead.

* `rangeMin = null`: Used when the node being operated on is a range value. This node accepts the tags `value`, `operation`, and `fromXml`. When the node being operated on is a range, then minimum value being operated on will use these values instead. See examples.

* `rangeMax = null`: Used when the node being operated on is a range value. This node accepts the tags `value`, `operation`, and `fromXml`. When the node being operated on is a range, then maximum value being operated on will use these values instead. See examples.

### Possible operations:
* `negate`: the node the xpath points to becomes true if it was false, and false it was true.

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
1. Here is an example of halving the hunger rate of every herbivorous animal in the game:
```xml
<Operation Class="XmlExtensions.PatchOperationMath">
    <xpath>Defs/ThingDef/race[foodType="VegetarianRoughAnimal"]/baseHungerRate</xpath>
    <value>2</value>
    <operation>/</operation>
</Operation>
```

2. An example of operating on a range. Assume that we want to add 2 to the lower value, but add 4 to the upper value. Then we could use following patch:
```xml
<Operation Class="XmlExtensions.PatchOperationMath">
    <xpath>Defs/SomeDef/SomeRange</xpath>
    <value>2</value> <!--Default to adding 2-->
    <operation>+</operation>
    <rangeMax>
        <value>4</value> <!--For the upper value add 4 instead-->
    </rangeMax>
</Operation>
```