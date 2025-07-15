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

This operation is included in [HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch).
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `compare = Name`: Determines how to compare existing nodes against those in `<value>`. Accepts:<br>
Name — compares only the node names.<br>
InnerText — compares only inner text (useful for lists like `<li>` elements).<br>
Both — compares both name and inner text.<br>
Nodes with child elements are always compared by name.<br>

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `XmlContainer value`: The XML content to add to the target node(s). Each child node inside `<value>` is processed independently.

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

