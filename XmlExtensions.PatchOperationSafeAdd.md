```xml
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath></xpath>
    <forceAddLeafNodes>default = false</forceAddLeafNodes>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.PatchOperationSafeAdd` is a patch operation that does the same thing as `PatchOperationAdd`, but if any of the nodes in `value` already exist in the node that the xpath is pointing to, then that node is skipped being added. Explained in more detail in the examples.

This operation is useful if, for example, you want to add a comp to a ThingDef that may or may not already have a `<comp>` node defined. If a comp is already defined, then the comp you want to be added will be added to it. If a comp doesn't already yet exist, it will first create a comp node before adding the comp as element to the list (See examples).
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

* `bool forceAddLeafNodes`: If this is true, then all the leaf nodes in `value` will always be added. Useful for adding elements to lists. Note that if this is false and you are trying to add an element to a list, it will likely fail since there will probably already be a `<li>` node.

# Example
The following patch begins by navigating to the node for the ThingDef with `defName = "someDef"`. From here, it checks to see if it has a node named "comps". If it does, then it will add the `<li Class="...">` node it, since `<forceAddLeafNodes>` is set to true and the `<li>` node is a leaf node (it contains no other child nodes). If it did not have the `<comps>` node, then it will add the entire `<comps>` from `<value>` to the ThingDef.
```xml
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath>Defs/ThingDef[defName="someDef"]</xpath>
    <forceAddLeafNodes>true</forceAddLeafNodes>
    <value>
        <comps>
            <li Class="someCompClass">
                <!--Comp definition here-->
            </li>
        </comps>
    </value>
</Operation>
```

