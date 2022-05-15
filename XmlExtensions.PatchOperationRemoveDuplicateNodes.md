```xml
<Operation Class="XmlExtensions.PatchOperationRemoveDuplicateNodes">
    <xpath></xpath>
    <compare>default = Name</compare>
    <checkAttributes>default = false</checkAttributes>
    <operation>default = Remove</operation>
</Operation>
```

# Description
`XmlExtensions.PatchOperationRemoveDuplicateNodes` is a patch operation that removes any copies of the node pointed to by the xpath. It deletes all the siblings of a given node that are duplicates of it, and optionally, combine all the children of those nodes into one node.

This operation can be useful if a Def has multiple `<comps>` nodes defined; this operation can delete the extra nodes and combine the children into one node (see example).
 
# Parameters
* `string xpath`: The xpath of the node you want to delete duplicates of.

* `compare = Name`: Defines how the patch operation determines when two nodes are duplicates of each other. Can be set to `Name`, `InnerText`, or `Both`. Nodes with children only have can only have their names compared. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `operation = Remove`: Determines what the patch operation will do to the duplicates that it finds. If set to `Remove`, it will simply delete all duplicates and keep the first occurrence found. If set to `Merge`, it will merge all children from the duplicate nodes, then delete the duplicate nodes.

# Example

1. In this example, the given Def has multiple `<comps>` nodes, all with their own comps defined within them. We want to delete the extra `<comps>` nodes while combining all of the comps into one `<comps>` node; this can be done with the following patch:
```xml
<Operation Class="XmlExtensions.PatchOperationRemoveDuplicateNodes">
    <xpath>Defs/ThingDef[defName="exampleDef"]/comps</xpath>
    <operation>Merge</operation>
</Operation>
```

2. If we have a list of integers, but there may be duplicate entries of the number "5", we can remove them like so:
```xml
<Operation Class="XmlExtensions.PatchOperationRemoveDuplicateNodes">
    <xpath>Defs/ThingDef[defName="exampleDef"]/someList/li[text()="5"]</xpath>
    <compare>InnerText</compare>
</Operation>
```


