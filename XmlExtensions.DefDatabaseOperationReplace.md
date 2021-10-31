```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplace">
    <objPath></objPath>
    <value>
        <!--XmlNode here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationReplace` is a patch operation that replaces any object with another object in the DefDatabase. It behaves identically to `PatchOperationReplace`, but `<value>` can only contain one item at most.

# Parameters
* `string objPath`: The `objPatch` pointing to the object you want to replace.

* `XmlContainer value`: The XmlContainer that contains the object (in XML format) you want to replace with.