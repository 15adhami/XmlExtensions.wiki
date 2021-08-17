```xml
<Operation Class="XmlExtensions.PatchOperationCopy">
    <xpath></xpath>
    <paste></paste>
    <childNodes>default = false</childNodes>
</Operation>
```
# Description
`XmlExtensions.PatchOperationCopy` is a patch operation that copies the node referenced by the xpath, and pastes it as a child to the node referenced by the xpath in `paste`.
 
# Parameters
* `string xpath`: The xpath of the node you want to copy. If `childNodes` is true, then it will only copy all the children instead of the entire node.

* `string paste`: The xpath of the node you want to paste to. Must point to a single node.

* `bool childNodes = false`: If this is true, only the children of the node referenced by the xpath will be copied, instead of the entire node. For example, you can copy all the comps of one ThingDef and paste them into the comps of another ThingDef.

# Example
Here is an example of copying all the `comps` of one ThingDef to another:
```xml
<Operation Class="XmlExtensions.PatchOperationCopy">
    <xpath>Defs/ThingDef[defName="someDef1"]/comps</xpath>
    <paste>Defs/ThingDef[defName="someDef2"]/comps</paste>
    <childNodes>true</childNodes>
</Operation>
```
