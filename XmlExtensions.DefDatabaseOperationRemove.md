```xml
<Operation Class="XmlExtensions.DefDatabaseOperationRemove">
    <objPath></objPath>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationRemove` is a patch operation that removes objects from lists in the DefDatabase. It behaves identically to `PatchOperationRemove`, but only works on lists.

# Parameters
* `string objPath`: The `objPath` pointing to the objects you want to remove.