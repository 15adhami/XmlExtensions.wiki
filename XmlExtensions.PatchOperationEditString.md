```xml
<Operation Class="XmlExtensions.PatchOperationEditString">
    <xpath></xpath>
    <substring>default = null</substring>
    <replaceWith></replaceWith>
</Operation>
```
# Description
`XmlExtensions.PatchOperationEditString` is a patch operation that allows you to edit a string contained in a node. Currently it supports the ability to replace a substring with another substring.

# Parameters
* `string xpath`: The xpath of the node containing the string that you want to edit.

* `string substring = null`: The substring you want to replace. By default, it will replace the entire string.

* `string replaceWith`: The string you want to replace with.
