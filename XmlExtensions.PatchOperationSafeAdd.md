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