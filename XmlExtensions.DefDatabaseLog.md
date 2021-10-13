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

* `string defType`: The type of Def (ThingDef, etc).

* `string defName`: The defName of the Def.

* `string objPath`: The `objPatch` pointing to the object you want to print.