```xml
<Operation Class="XmlExtensions.SetScope">
    <xpath></xpath>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```

# Description
`XmlExtensions.SetScope` is a patch operation that sets the scope of a given list of patch operations to a given single node. This operation allows you to apply many operations to a single Def or node without making the game search through every single Def for each operation.

This operation is identical to creating a temporary xml document using `CreateDocument` on a single node, applying a sequences of patches in that document, then calling `MergeDocument`.

This operation is similar to `HybridPatch` in how it reduces xpath lookups, but it can be used with any patch operation that `HybridPatch` does not support, such as `PatchOperationMatch` or `CreateVariable`, etc; however it does not reduce XML line count.

The operation will only apply the operations to the first found node in `<xpath>`. If you want to apply the operations to multiple nodes, use `ForEachLoop` with `<mode>` set to `SetScope`.

# Parameters
* `string xpath`: The xpath of the node or Def that you want to apply a sequence of patch operations to. Always selects the first found node.

* `XmlContainer apply`: The patch operations to apply in the given scope. Inside `<apply>`, use relative paths from the selected element; don’t start at `/Defs`.

# Example
Here is a simple example showing how to use the operation:

```xml
<Operation Class="XmlExtensions.SetScope">
    <xpath>Defs/ResearchProjectDef[defName="ExampleResearch"]</xpath>
    <apply>
        <Operation Class="PatchOperationReplace">
            <xpath>ResearchProjectDef/description</xpath>
            <value> <!-- XPath changes because the root node is now <ResearchProjectDef> -->
                <description>new description</description>
            </value>
        </Operation>
        <Operation Class="PatchOperationReplace">
            <xpath>ResearchProjectDef/baseCost</xpath>
            <value> <!-- The inner XPath lookups are extremely fast -->
                <baseCost>500</baseCost>
            </value>
        </Operation>
    </apply>
</Operation>
```
