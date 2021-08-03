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

1. In this example, every plant is checked to see if it contains a skill level requirement. If it does not, then one is added with a value of 2.
```xml
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath>Defs/ThingDef/plant</xpath>
    <value>
        <sowMinSkill>2</sowMinSkill>
    </value>
</Operation>
```

2. The following patch creates a `<comps>` node in the ThingDef for "someDef" if one doesn't already yet exist. Then the comp "someCompClass" is added to that `<comps>` node.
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



