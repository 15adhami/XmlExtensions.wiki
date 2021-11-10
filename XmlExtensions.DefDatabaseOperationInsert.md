```xml
<Operation Class="XmlExtensions.DefDatabaseOperationInsert">
    <objPath></objPath>
    <order>default = Append</order>
    <objPath2></objPath2>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationInsert` is a patch operation that adds a new object to a list in the DefDatabase. It behaves identically to `PatchOperationInsert`.

# Parameters
* `string objPath`: The `objPatch` pointing to the objects you want to insert next to.

* `Order order = Prepend`: Can be `Append` or `Prepend`.

* `string objPath2`: The `objPatch` pointing to the objects you want to Add. Either provide this or `value`.

* `XmlContainer value`: The objects you want to Add. Either provide this or `objPath2`.