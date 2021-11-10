```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <text>default = null</text>
    <warning>default = null</warning>
    <error>default = null</error>
    <objPath>default = null</objPath>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseLog` is identical to `XmlExtensions.Log`, but uses objPath instead of xpath.

# Parameters
* `string text = null`: If provided, this string will be printed to the Log.

* `string warning = null`: If provided, this string will be printed as a warning to the Log.

* `string error = null`: If provided, this string will be printed as an error to the Log.

* `string objPath = null`: If provided, all the objects this objPath is pointing to will be printed to the Log.

# Example
Here is an example of printing the label of every "Word of" psycast (the `<category>` node is actually an AbilityCategoryDef):
```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <objPath>AbilityDef/[category/defName="WordOf"]/label</objPath>
</Operation>
```