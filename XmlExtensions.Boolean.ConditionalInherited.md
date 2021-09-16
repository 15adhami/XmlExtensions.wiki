```xml
<Operation Class="XmlExtensions.Boolean.ConditionalInherited">
    <xpathDef></xpathDef>
    <xpathLocal></xpathLocal>
</Operation>
```
# Description
`XmlExtensions.Boolean.ConditionalInherited` is the Boolean equivalent of `XmlExtensions.ConditionalInherited`. It is to be identical to `PatchOperationConditional`, but takes into account inheritance.

# Parameters
* `string xpathDef`: The xpath of the Def you want to check. Must point to a single node.

* `string xpathLocal`: The xpath of the node within the Def you want to check. Must point to a single node.