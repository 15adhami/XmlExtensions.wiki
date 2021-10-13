```xml
<Operation Class="XmlExtensions.DefDatabaseOperationRemove">
    <defType></defType>
    <defName></defName>
    <objPath></objPath>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationRemove` is a patch operation that removes an object from a list in the DefDatabase. It behaves identically to `PatchOperationRemove`.

# Parameters

* `string defType`: The type of Def you want to modify (ThingDef, etc).

* `string defName`: The defName of the Def you want to modify.

* `string objPath`: The `objPatch` pointing to the element of list you want to remove.