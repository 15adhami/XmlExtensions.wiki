```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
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
`XmlExtensions.PatchOperationSafeAddOrReplace` is a patch operation that does the same thing as `PatchOperationAddOrReplace`, but also has the same safety checks from `PatchOperationSafeAdd`. It will keep applying the safety check until the depth limit is reached, and then will apply PatchOperationAddOrReplace on the resulting nodes.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to add or replace the nodes in `value` to.

* `compare = Name`: Defines how the patch operation determines when two nodes are equal. Can be set to `Name`, `InnerText`, or `Both`. Nodes with children only have their names compared. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `int safetyDepth = -1`: The recursive depth of the safety checks. If this is negative, then it will apply the safety check to all sub-children.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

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

