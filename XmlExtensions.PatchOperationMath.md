# `XmlExtensions.PatchOperationMath`

This patch operations computes a unary operation on a node given by an xpath, or a binary operation on the xpath and a given input, and stores it into the node given by the xpath. Parameters:

`string xpath`: This is the xpath of the node you want to edit and replace.

`string value = 0`: This is the second value that will be used if doing a binary operation. Will be interpreted as either a constant, an xpath, or a string dependong on `operation` and `fromXml`. (WIP)

`string operation = "+"`: Determines the mathematical operation that will be applied. If doing a unary operation, `value` will be ignored. Operations listed below.

`bool fromXml = false`: If `true`, then the string stored in `value` will be interpreted as the xpath to a node instead. Default value is `false`.


## Possible operations:

`+`: `out = {xpath} + value`

`-`: `out = {xpath} - value`

`*`: `out = {xpath} * value`

`/`: `out = {xpath} / value`

`%`: `out = {xpath} % value`

`min`: `out = Min({xpath}, value)`

`max`: `out = Max({xpath}, value)`

`average`: `out = ({xpath} + value) / 2`

`concat`: `out = {xpath} || value` where `||` represents concatenation.

## Example

Here is an example of ha