```xml
<Operation Class="XmlExtensions.PatchOperationAddOrReplace">
    <xpath></xpath>
    <compare>default = Name</compare>
    <checkAttributes>default = false</checkAttributes>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.PatchOperationAddOrReplace` is a patch operation that does the same thing as `PatchOperationAdd`, but if the node in `value` already exists within the node given by the xpath, then it replaces that node instead.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to add the nodes in `value` to.

* `compare = Name`: Defines how the patch operation determines when two nodes are equal. Can be set to `Name`, `InnerText`, or `Both`. Nodes with children only have their names compared. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

# Example
The following patch operation adds a skill requirement of 2 to every plant. If a plant already has a skill level requirement, then it is replaced by level 2. 
```xml
<Operation Class="XmlExtensions.PatchOperationAddOrReplace">
    <xpath>Defs/ThingDef/plant</xpath>
    <value>
        <sowMinSkill>2</sowMinSkill>
    </value>
</Operation>
```

