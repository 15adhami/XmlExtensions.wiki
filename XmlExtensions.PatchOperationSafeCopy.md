```xml
<Operation Class="XmlExtensions.PatchOperationSafeCopy">
    <xpath></xpath>
    <paste></paste>
    <safetyDepth>default = -1</safetyDepth>
    <checkAttributes>default = false</checkAttributes>
</Operation>
```
# Description
`XmlExtensions.PatchOperationSafeCopy` is a patch operation that copies the node referenced by the xpath, and pastes it as a child to the node referenced by the xpath in `paste`, using the `XmlExtensions.PatchOperationSafeAdd` operation.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to copy.

* `string paste`: The xpath of the nodes you want to paste to.

* `int safetyDepth = -1`: How deep the safety checks go. If this is negative, then it will apply the safety check to all sub-children of the nodes given in the xpath.

# Example
