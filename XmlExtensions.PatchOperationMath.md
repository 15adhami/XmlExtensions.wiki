```xml
<Operation Class="XmlExtensions.PatchOperationMath">
	<xpath></xpath>
	<value>default = 0</value>
	<operation>default = +</operation>
        <fromXml>default = false</fromXml>
</Operation>
```
# Description
This patch operation computes a unary operation on the value stored in a node given by an xpath, or a binary operation between the value in the xpath and a given value, and stores them into the node referenced by the xpath.

# Parameters
* `string xpath`: The xpath of the node you want to edit and replace.

* `string value = 0`: This is the second value that will be used if doing a binary operation. Will be interpreted as either a numeric value, an xpath, or a string depending on `operation` and `fromXml`.

* `string operation = "+"`: Determines the mathematical operation that will be applied. If doing a unary operation, `value` will be ignored. Operations listed below.

* `bool fromXml = false`: If `true`, then the string stored in `value` will be interpreted as the xpath to a node instead.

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

* `concat`: `{xpath} = {xpath} | value` where `|` represents concatenation.

* `concat2`: `{xpath} = value | {xpath}`.

# Example
Here is an example of halving the hunger rate of every herbivorous animal in the game:
```xml
<Operation Class="XmlExtensions.ForEach">
	<xpath>/Defs/ThingDef/race[foodType="VegetarianRoughAnimal"]</xpath>
	<storeIn>DEF</storeIn>
	<apply> 
		<Operation Class="XmlExtensions.PatchOperationMath">
			<xpath>{DEF}/race/baseHungerRate</xpath>
			<value>2</value>
			<operation>/</operation>
		</Operation>
	</apply>
</Operation>
```