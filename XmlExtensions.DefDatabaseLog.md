```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <defType></defType>
    <defName></defName>
    <objPath></objPath>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationLog` is a patch operation that simply prints an object in the DefDatabase. The object must contain a `.ToString()` method for it to work.

# Parameters

* `string defType`: The type of Def you want to modify (ThingDef, etc).

* `string defName`: The defName of the Def you want to modify.

* `string objPath`: The `objPatch` pointing to the object you want to print.