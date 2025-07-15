```xml
<Operation Class="XmlExtensions.PatchOperationAdd">
    <xpath></xpath>
    <Order>default = Append</Order>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.PatchOperationAdd` is a patch operation that is identical to `PatchOperationAdd`, but can be run in custom XML documents by using the `<xmlDoc>` node. See [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) for more info.

This operation is included in [HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch).