# Description
This patch operation computes a unary operation on a given value, or a binary operation between two given values, and stores them into a node given by an xpath.

# Parameters
* `string xpath`: The xpath of the node you want to edit and replace.

* `string value = 0`: This is the second value that will be used if doing a binary operation. Will be interpreted as either a float, an xpath, or a string depending on `operation` and `fromXml`.

* `string operation = "+"`: Determines the mathematical operation that will be applied. If doing a unary operation, `value` will be ignored. Operations listed below.

* `bool fromXml = false`: If `true`, then the string stored in `value` will be interpreted as the xpath to a node instead. Default value is `false`.

## Possible operations:
* `+`: `out = {xpath} + value`

* `-`: `out = {xpath} - value`

* `*`: `out = {xpath} * value`

* `/`: `out = {xpath} / value`

* `%`: `out = {xpath} % value`

* `min`: `out = Min({xpath}, value)`

* `max`: `out = Max({xpath}, value)`

* `average`: `out = ({xpath} + value) / 2`

* `concat`: `out = {xpath} || value` where `||` represents concatenation.

# Example
Here is an example of ha