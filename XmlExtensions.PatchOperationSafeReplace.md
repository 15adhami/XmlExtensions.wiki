```xml
<Operation Class="XmlExtensions.PatchOperationSafeReplace">
    <xpath></xpath>
    <compare>default = Name</compare>
    <checkAttributes>default = false</checkAttributes>
    <safetyDepth>default = -1</safetyDepth>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```

# Description
`XmlExtensions.PatchOperationSafeReplace` is a patch operation that recursively checks all of the subnodes in `value`. If a child in `value` matches a child in the xpath, then the node will be replaced if it is a leaf node. If the node contains another child, then it will be recursively applied on it instead. If there is no match, nothing happens. See examples to see how this operation works.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to replace with the nodes in `value`.

* `compare = Name`: Defines how the patch operation determines when two nodes are equal. Can be set to `Name`, `InnerText`, or `Both`. Nodes with children only have their names compared. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `int safetyDepth = -1`: The recursive depth of the safety checks. If this is negative, then it will apply the safety check to all sub-children.

* `XmlContainer value`: The nodes that will be replace the children of the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

# Example
At its most basic usage, this operation can be applied as a combination of `PatchOperationConditional` along with a `PatchOperationReplace` in one step. The following patch will replace the level requirement of every plant that has a level requirement to level 2. If the plant doesn't have a level requirement defined, nothing will happen to it.
```xml
<Operation Class="XmlExtensions.PatchOperationSafeReplace">
    <xpath>Defs/ThingDef/plant</xpath>
    <value>
        <sowMinSkill>2</sowMinSkill>
    </value>
</Operation>
```