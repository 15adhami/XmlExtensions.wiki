```xml
<Operation Class="XmlExtensions.PatchOperationSafeRemove">
    <xpath></xpath>
</Operation>
```
Warning: Since this will never throw an error, it will be harder to debug.

# Description
`XmlExtensions.PatchOperationSafeRemove` is a patch operation that removes every node that matches the xpath given, but if the node doesn't exist then it does nothing. It can be used to remove any nodes you want while safely avoiding errors. Much more compatible compared to `PatchOperationRemove`.

This operation is included in [HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch).
 
# Parameters
* `string xpath`: The xpath of the node you want to remove.

# Example
The following patch removes the skill level requirement for planting healroot, and won't throw an error even if another mod already removed it:
```xml
<Operation Class="XmlExtensions.PatchOperationSafeRemove">
    <xpath>Defs/ThingDef[defName="Plant_Healroot"]/plant/sowMinSkill</xpath>
</Operation>
```
