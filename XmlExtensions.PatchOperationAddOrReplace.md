```xml
<Operation Class="XmlExtensions.PatchOperationAddOrReplace">
    <xpath></xpath>
    <log>default = false</log>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.PatchOperationAddOrReplace` is a patch operation that does the same thing as `PatchOperationAdd`, but if the node in `value` already exists within the node given by the xpath, then it replaces that node instead.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to add the nodes in `value` to.

* `bool log = false`: If this is true, then the node that is added/removed will be printed to the log.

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

