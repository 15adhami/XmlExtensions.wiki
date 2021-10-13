```xml
<Operation Class="XmlExtensions.DefDatabaseOperationInsert">
    <defType></defType>
    <defName></defName>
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

* `string defType`: The type of Def you want to modify (ThingDef, etc).

* `string defName`: The defName of the Def you want to modify.

* `string objPath`: The `objPatch` pointing to the element of list you want to insert next to.

* `Order order = Prepend`: Can be `Append` or `Prepend`.