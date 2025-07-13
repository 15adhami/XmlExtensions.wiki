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

# Description
`XmlExtensions.PatchOperationSafeAdd` functions similarly to `PatchOperationAdd`, but with an added compatibility safeguard: it checks whether the nodes specified in `<value>` already exist in the target node selected by `<xpath>`. If a matching node is found, it is skipped, avoiding duplication. This makes SafeAdd much more compatible when used with other mods

It is especially useful in scenarios where the presence of certain parent nodes (like `<comps>`) isn't guaranteed. SafeAdd will create those parent nodes as needed before adding the desired content.
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `compare = Name`: Defines how the patch operation determines when two nodes are equal. Can be set to `Name`, `InnerText`, or `Both`. Nodes with children only have their names compared. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `int safetyDepth = -1`: The recursive depth of the safety checks. If this is negative, then it will apply the safety check to all sub-children.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node given in here, then it will apply the patch operation separately to each one.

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