```xml
<Operation Class="XmlExtensions.ApplyInDocument">
    <docName></docName>
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.ApplyInDocument` is a patch operation that allows you to run any patches within `<apply>` in any XML document. All operations added by XML Extensions have an `<xmlDoc>` node, allowing you to select which document each operation is run. `ApplyInDocument` is mostly useful if you are trying to run patch operations added by other mods, or have many patches you want run in the same document. All operations in `<apply>` without a specified `<xmlDoc>` node will be run in the document provided in `<docName>`.

# Parameters
* `string docName`: The name of the XML document that will be used.

* `XmlContainer apply`: The patches that will be run.

# Example
Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches).