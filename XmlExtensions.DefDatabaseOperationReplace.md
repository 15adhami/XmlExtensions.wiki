```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplace">
    <objPath></objPath>
    <objPath2>default = null</objPath2>
    <value>
        <!--XmlNode here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationReplace` is a patch operation that replaces any object with another object in the DefDatabase. It behaves identically to `PatchOperationReplace`, but `<value>` can only contain one item at most.

# Parameters
* `string objPath`: The `objPath` pointing to the objects you want to replace.

* `string objPath2`: The `objPatch` pointing to the objects you want to Add. Either provide this or `value`.

* `XmlContainer value`: The XmlContainer that contains the object (in XML format) you want to replace with. Either provide this or `objPath2`.