```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
    <xpath></xpath>
    <safetyDepth>default = -1</safetyDepth>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
Warning: Since this won't always throw an error, it will be harder to debug.

# Description
`XmlExtensions.PatchOperationSafeAddOrReplace` is a patch operation that does the same thing as `PatchOperationAddOrReplace`, but if any of the nodes in `value` already exist in the node that the xpath is pointing to, then that node is skipped. It will keep applying the safety check until the depth limit is reached, and then will apply PatchOperationAddOrReplace on the resulting nodes.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to add or replace the nodes in `value` to.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

* `int safetyDepth = -1`: How deep the safety checks go. If this is negative, then it will apply the safety check to all sub-children of the nodes given in `value`.

# Example
The following patch operation adds the comp "SomeCompClass" to the ThingDef with defName "someDef". If no comps exist yet, then a `<comps>` node will be created and the comp will be inserted. If a comp already exists, then the `<comps>` node won't be added, now that we are past the safety depth, PatchOpeartionAddOrReplace will be applied on the `<li>` node, and so all other comps are replaced by the given comp (since they are all inside an `<li>` node).
```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
    <xpath>Defs/ThingDef[defName="someDef"]</xpath>
    <safeyDepth>1</safetyDepth>
    <value>
        <comps>
            <li Class="SomeCompClass">
            </li>
        </comps>
    </value>
</Operation>
```

