```xml
<Operation Class="XmlExtensions.PatchOperationSafeReplace">
    <xpath></xpath>
    <safetyDepth>default = -1</safetyDepth>
    <checkAttributes>default = false</checkAttributes>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
Warning: Due to the nature of this operation, it will be harder to test if there is an error.

# Description
`XmlExtensions.PatchOperationSafeReplace` is a patch operation that recursively checks all of the subnodes in `value`. If a child in `value` matches a child in the xpath, then the node will be replaced if it is a leaf node. If the node contains another child, then it will be recursively applied on it instead. If there is no match, nothing happens. See examples to see how this operation works.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to replace with the nodes in `value`.

* `XmlContainer value`: The nodes that will be replace the children of the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

* `int safetyDepth = -1`: How deep the safety checks go. If this is negative, then it will apply the safety check to all sub-children of the nodes given in `value`. After passing this depth, it will immediately apply a conditional replaced instead of recursing further.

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