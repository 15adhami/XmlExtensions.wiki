```xml
<Operation Class="XmlExtensions.CreateDocument">
    <docName></docName>
    <xpath></xpath>
    <emptyDocument>default = false</emptyDocument>
</Operation>
```
# Description
`XmlExtensions.CreateDocument` is a patch operation that creates a new XML document whose root is `docName`, and whose children are the nodes pointed to by the xpath. If the document already exists, it will add more nodes to it. After calling this operation, remember to call [MergeDocument](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.MergeDocument).

This operation can be used to greatly speedup your patches, as the XML lookups will be much faster.

# Parameters
* `string docName`: The name of the XML document that will be created.

* `string xpath`: The nodes that will be added to the document.

* `bool emptyDocument = false`: If set to `true`, then the xpath will be ignored and the created XML document will have no nodes, other than the root node.

# Example
Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches).