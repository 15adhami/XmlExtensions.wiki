```xml
<Operation Class="XmlExtensions.PatchOperationSafeRemove">
    <xpath></xpath>
    <log>default = false</log>
</Operation>
```
# Description
`XmlExtensions.PatchOperationSafeRemove` is a patch operation that removes every node that matches the xpath given, but if the node doesn't exist then it does nothing. It can be used to remove any nodes you want while safely avoiding errors.
 
# Parameters
* `string xpath`: The xpath of the node you want to remove.

* `bool log = false`: If this is true, then this operation will log the name of every node it removes.

# Example


