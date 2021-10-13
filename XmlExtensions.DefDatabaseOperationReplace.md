```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplace">
    <defType></defType>
    <defName></defName>
    <objPath></objPath>
    <value>
        <!--XmlNode here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationReplace` is a patch operation that replaces any object with another object in the DefDatabase. It behaves identically to `PatchOperationReplace`, but `<value>` can only contain one item at most.

# Parameters

* `string defType`: The type of Def you want to modify (ThingDef, etc).

* `string defName`: The defName of the Def you want to modify.

* `string objPath`: The `objPatch` pointing to the object you want to replace.

* `XmlContainer value`: The XmlContainer that contains the object (in XML format) you want to replace with.