```xml
<Operation Class="XmlExtensions.Boolean.Conditional">
    <xpath></xpath>
</Operation>
```
# Description
`XmlExtensions.Boolean.Conditional` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement`, `XmlExtensions.EvaluateBoolean`, or other `XmlExtensions.Boolean` patch operations. It is the Boolean equivalent of `XmlExtensions.Conditional`.

# Parameters
* `string xpath`: The xpath of the Def you want to check. Must point to a single node.