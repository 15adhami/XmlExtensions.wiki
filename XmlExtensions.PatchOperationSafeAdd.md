```xml
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath></xpath>
    <safetyDepth>default = -1</safetyDepth>
    <compare>default = Name</compare>
    <checkAttributes>default = false</checkAttributes>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
Warning: Due to the nature of this operation, it will be harder to test if there is an error.

# Description
`XmlExtensions.PatchOperationSafeAdd` is a patch operation that does the same thing as `PatchOperationAdd`, but if any of the nodes in `value` already exist in the node that the xpath is pointing to, then that node is skipped being added. Much more compatible compared to `PatchOperationAdd`.

This operation is useful if, for example, you want to add a comp to a ThingDef that may or may not already have a `<comps>` node defined. If a `<comps>` node is already defined, then your comp will be added to it. If it doesn't already yet exist, it will first create a `<comps>` node before adding the comp as element to the list (see example).
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `compare = Name`: Defines how the patch operation determines when two nodes are equal. Can be set to `Name`, `InnerText`, or `Both`. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node given in here, then it will apply the patch operation separately to each one.

* `int safetyDepth = -1`: How deep the safety checks go. If this is negative, then it will apply the safety check to all sub-children of the nodes given in `value`.

# Example

1. In this example, every plant is checked to see if it contains a skill level requirement. If it does not, then one is added with a value of 1.
```xml
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath>Defs/ThingDef/plant</xpath>
    <value>
        <sowMinSkill>1</sowMinSkill>
    </value>
</Operation>
```

2. The following patch creates a `<comps>` node in the ThingDef for "someDef" if one doesn't already yet exist. Then the comp "someCompClass" is added to that `<comps>` node. `safetyDepth` is 1 here because we only want to check to see if the `<comps>` node exists or not, and always want to add the comp itself.
```xml
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath>Defs/ThingDef[defName="someDef"]</xpath>
    <safetyDepth>1</safetyDepth>
    <value>
        <comps>
            <li Class="someCompClass">
                <!--Comp definition here-->
            </li>
        </comps>
    </value>
</Operation>
```
Alternatively, we can set `checkAttributes` to `true` and leave `safetyDepth` at -1. This will only add the `<comps>` node if it doesn't already exist, and will only add this specific comp class if it doesn't already exist.
```xml
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath>Defs/ThingDef[defName="someDef"]</xpath>
    <checkAttributes>true</checkAttributes>
    <value>
        <comps>
            <li Class="someCompClass">
                <!--Comp definition here-->
            </li>
        </comps>
    </value>
</Operation>
```


