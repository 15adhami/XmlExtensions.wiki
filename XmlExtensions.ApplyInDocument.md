```xml
<Operation Class="XmlExtensions.ApplyInDocument">
    <docName></docName>
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.ApplyInDocument` is a patch operation that allows you to run any patches within `<apply>` in any XML document. All operations added by XML Extensions have an `<xmlDoc>` node, making this redundant. This is mostly useful if you are trying to run patch operations added by other mods. XML Extensions includes a copy of every vanilla patch operation, so you may use those versions instead.

# Parameters
* `string docName`: The name of the XML document that will be used.

* `XmlContainer apply`: The patches that will be run.

# Example
Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches).