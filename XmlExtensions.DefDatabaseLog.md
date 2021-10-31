```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <objPath></objPath>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseLog` is a patch operation that simply prints an object in the DefDatabase. The object must contain a `.ToString()` method for it to work.

# Parameters
* `string objPath`: The `objPath` pointing to the objects you want to print.

# Example
Here is an example of printing the label of every "Word of" psycast (the `<category>` node is actually an AbilityCategoryDef):
```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <objPath>AbilityDef/[category/defName="WordOf"]/label</objPath>
</Operation>
```