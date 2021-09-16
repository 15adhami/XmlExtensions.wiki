```xml
<Operation Class="XmlExtensions.Boolean.ConditionalInherited">
    <xpathDef></xpathDef>
    <xpathLocal></xpathLocal>
</Operation>
```
# Description
`XmlExtensions.Boolean.ConditionalInherited` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement`, `XmlExtensions.EvaluateBoolean`, or other `XmlExtensions.Boolean` patch operations. It is the Boolean equivalent of `XmlExtensions.ConditionalInherited`.

# Parameters
* `string xpathDef`: The xpath of the Def you want to check. Must point to a single node.

* `string xpathLocal`: The xpath of the node within the Def you want to check. Must point to a single node.