```xml
<Operation Class="XmlExtensions.DefDatabaseOperationInsert">
    <objPath></objPath>
    <order>default = Append</order>
    <objPath2>default = null</objPath2>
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

* `string objPath2`: The `objPath` pointing to the objects you want to Insert. Either provide this or `value`. (Can be used to Insert an existing Def to the products of a RecipeDef, for example)

* `XmlContainer value`: The objects you want to Insert. Either provide this or `objPath2`.