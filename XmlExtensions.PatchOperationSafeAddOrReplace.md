```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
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
`XmlExtensions.PatchOperationSafeAddOrReplace` is a patch operation that does the same thing as `PatchOperationAddOrReplace`, but if any of the nodes in `value` already exist in the node that the xpath is pointing to, then that node is skipped. It will keep applying the safety check until the depth limit is reached, and then will apply PatchOperationAddOrReplace on the resulting nodes.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to add or replace the nodes in `value` to.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

* `int safetyDepth = -1`: How deep the safety checks go. If this is negative, then it will apply the safety check to all sub-children of the nodes given in `value`.

# Example
The following patch operation adds the `<ingestible>` tag to beer if it doesn't already exist. Since safetyDepth is 1, the safety checks stop there, and PatchOperationAddOrReplace is applied on the `<joy>` node; if it exists it will be replaced with 0.2, if not, it will be added with 0.2.
```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
    <xpath>Defs/ThingDef[defName="Beer"]</xpath>
    <safetyDepth>1</safetyDepth>
    <value>
        <ingestible>
            <joy>0.20</joy>
        </ingestible>
    </value>
</Operation>
```

