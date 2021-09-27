```xml
<Operation Class="XmlExtensions.SetRoot">
    <xpath></xpath>
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.SetRoot` is a patch operation whose purpose is to speed up the patches in your mod. It temporarily sets the root of the XML document to the node pointed to by `<xpath>`, and then applies the patches in `<apply>`. Can drastically speed up your patches if your mod is applying many of them.

Because the root of the document is being set, you still need to repeat the name of the node at the start of all of your xpaths, just like how you need to include the `Defs` root node in every xpath normally (see example).

# Parameters
* `string xpath`: The xpath of the node(s) you want to root. If there are multiples nodes in this xpath, then each one will be iterated through.

* `XmlContainer apply`: The patches that will be run.

# Example
Here's an example of printing the label and defName of all ResearchProjectDefs:
```xml
<Operation Class="XmlExtensions.SetRoot">
    <xpath>Defs/ResearchProjectDef[defName and label]</xpath>
    <apply>
        <Operation Class="XmlExtensions.Log">
            <!--Need to start the xpath with the name of the root node (ResearchProjectDef)-->
            <xpath>ResearchProjectDef/defName</xpath>
        </Operation>
        <Operation Class="XmlExtensions.Log">
            <xpath>ResearchProjectDef/label</xpath>
        </Operation>
    </apply>
</Operation>
```