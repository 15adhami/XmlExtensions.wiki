```xml
<Operation Class="XmlExtensions.DefDatabaseOperationInsert">
    <objPath></objPath>
    <order>default = Append</order>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationInsert` is a patch operation that adds a new object to a list in the DefDatabase. It behaves identically to `PatchOperationInsert`.

# Parameters
* `string objPath`: The `objPatch` pointing to the element of list you want to insert next to.

* `Order order = Prepend`: Can be `Append` or `Prepend`.