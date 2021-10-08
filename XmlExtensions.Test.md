```xml
<Operation Class="XmlExtensions.Test">
    <xpath></xpath>
</Operation>
```
# Description
`XmlExtensions.Test` is a patch operation that is identical to `PatchOperationTest`, but can be run in custom XML documents by using the `<xmlDoc>` node. See [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) for more info.

This operation is mostly useful as a debugging tools. Normallly you should not use this operation in your actual mod, use `XmlExtensions.Conditional` or `PatchOperationConditional` instead.