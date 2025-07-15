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
`XmlExtensions.PatchOperationSafeReplace` safely and recursively replaces XML nodes based on content in `<value>`. It traverses the target node(s) selected by `<xpath>`, comparing each child node with those in `<value>`:

If a match is found and the node is a leaf node (i.e., contains no children), it is replaced.

If a match is found and the node contains children, the operation is recursively applied to those children instead.

If no match is found, nothing is changed.


This operation is useful when you want to override parts of deeply nested structures only if they already exist, without risking unintended additions.

This operation is included in [HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch).
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `compare = Name`: Determines how to compare existing nodes against those in `<value>`. Accepts:<br>
Name — compares only the node names.<br>
InnerText — compares only inner text (useful for lists like `<li>` elements).<br>
Both — compares both name and inner text.<br>
Nodes with child elements are always compared by name.<br>

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `int safetyDepth = -1`: The maximum depth (relative to the target node) at which to check for existing duplicates.<br>
If negative, checks all descendants.<br>
If 0, only the direct children of the target node are checked.<br>
If positive, checks up to that many levels deep.

* `XmlContainer value`: The XML content to add to the target node(s). Each child node inside `<value>` is processed independently.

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