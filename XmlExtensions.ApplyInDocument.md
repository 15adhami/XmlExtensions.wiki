```xml
<Operation Class="XmlExtensions.ApplyInDocument">
    <docName></docName>
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.ApplyInDocument` is a patch operation that allows you to run any patches within `<apply>` in any XML document.

# Parameters
* `string docName`: The name of the XML document that will be used.

* `XmlContainer apply`: The patches that will be run.

# Example
Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches).