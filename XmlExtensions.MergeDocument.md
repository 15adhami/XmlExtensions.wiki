```xml
<Operation Class="XmlExtensions.MergeDocument">
    <docName></docName>
</Operation>
```
# Description
`XmlExtensions.MergeDocument` is a patch operation that merges an XML document back to the main "Defs" document.

* Any nodes that were edited in the document will have their changes reflected in the original document.
* Any new nodes that were added to the document will be added as a child to the root `<Defs>` node.
* If a node was deleted in the document, then the corresponding node will be deleted in the main document.
* Finally, if a node was deleted in the main `Defs` document while their was a copy of it in the other document, then it will stay deleted even after being merged.

After merging is complete, the document is deleted, and the name of the document is free to be used again.

# Parameters
* `string docName`: The name of the XML document that will be used.

* `XmlContainer apply`: The patches that will be run.

# Example
Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches).