```xml
<Operation Class="XmlExtensions.PatchOperationCopy">
    <xpath></xpath>
    <paste></paste>
</Operation>
```
# Description
`XmlExtensions.PatchOperationCopy` is a patch operation that copies the node referenced by the xpath, and pastes it as a child to the node referenced by the xpath in `paste`.
 
# Parameters
* `string xpath`: The xpath of the nodes you want to copy.

* `string paste`: The xpath of the nodes you want to paste to.

# Example
Here is an example of copying all the `comps` of one ThingDef to another:
```xml
<Operation Class="XmlExtensions.PatchOperationCopy">
    <xpath>/Defs/ThingDef[defName="someDef1"]/comps/*</xpath>
    <paste>/Defs/ThingDef[defName="someDef2"]/comps</paste>
</Operation>
```
