```xml
<Operation Class="XmlExtensions.PatchOperationInsert">
    <xpath></xpath>
    <Order>default = Prepend</Order>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.PatchOperationInsert` is a patch operation that is identical to `PatchOperationInsert`, but can be run in custom XML documents by using the `<xmlDoc>` node. See [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) for more info.