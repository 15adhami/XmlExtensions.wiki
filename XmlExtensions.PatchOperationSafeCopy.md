```xml
<Operation Class="XmlExtensions.PatchOperationSafeCopy">
    <xpath></xpath>
    <paste></paste>
    <compare>default = Name</compare>
    <checkAttributes>default = false</checkAttributes>
    <safetyDepth>default = -1</safetyDepth>
</Operation>
```
# Description
`XmlExtensions.PatchOperationSafeCopy` is a patch operation that copies the node referenced by the xpath, and pastes it as a child to the node referenced by the xpath in `paste`, using the `XmlExtensions.PatchOperationSafeAdd` operation.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to copy.

* `string paste`: The xpath of the nodes you want to paste to.

* `compare = Name`: Defines how the patch operation determines when two nodes are equal. Can be set to `Name`, `InnerText`, or `Both`. Nodes with children only have their names compared. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `int safetyDepth = -1`: Recursive depth of the safety checks. If this is negative, then it will apply the safety check to all sub-children of the nodes given in the xpath.

# Example
