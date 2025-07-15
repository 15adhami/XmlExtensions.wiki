```xml
<Operation Class="XmlExtensions.PatchOperationReplace">
    <xpath></xpath>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.PatchOperationReplace` is a patch operation that is identical to `PatchOperationReplace`, but can be run in custom XML documents by using the `<xmlDoc>` node. See [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) for more info.

This operation is included in [HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch).