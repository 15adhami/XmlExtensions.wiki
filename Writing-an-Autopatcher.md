One of the most powerful features of XML Extensions is the ability to write autopatchers — patches that automatically generate other patches based on data. This eliminates the need to manually maintain long patch lists, making your mod easier to develop and extend.


## Example: Automatically Adding Neolithic Research
Let's say that we are making a mod that adds a new scenario that starts off with every Neolithic research project. Normally to make this mod you must hand-write the list of all the vanilla Neolithic research, and conditionally patch others from other mods. With XML Extensions, you may use the patch operation `XmlExtensions.ForEachLoop` (or any of its variations), to write autopatchers.

In this case, we need to iterate through every Neolithic ResearchProjectDef and use PatchOperationAdd to add it as a `ScenPart_StartingResearch` to the ScenarioDef. We will use [XmlExtensions.ForEachLoop](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ForEachLoop) for this. This operation will iterate through all the Neolithic ResearchProjectDefs, and at each iteration store the xpath of the ResearchProjectDef. We need to extract the defName of the ResearchProjectDef, so we will use [XmlExtensions.CreateVariable](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.CreateVariable) to get the defName and store it in a variable. Finally, we can do the `PatchOperationAdd`:
```xml
<Operation Class="XmlExtensions.ForEachLoop">
    <xpath>Defs/ResearchProjectDef[techLevel="Neolithic"]</xpath>
    <!--Store the xpath into {path}-->
    <storeIn>path</storeIn>
    <apply>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{path}/defName</value>
            <!--Store the defName into {defName}-->
            <storeIn>defName</storeIn>
            <fromXml>true</fromXml>
            <apply>
                <Operation Class="PatchOperationAdd">
                    <xpath>Defs/ScenarioDef[defName="ExampleScenario"]/scenario/parts</xpath>
                    <value>
                        <li Class="ScenPart_StartingResearch">
                            <def>StartingResearch</def>
                            <project>{defName}</project>
                        </li>
                    </value>
                </Operation>
            </apply>
        </Operation>
    </apply>
</Operation>
```
This was a simple example of an autopatcher, but it is possible to create more complex ones. You can also add settings to your SettingsMenuDef dynamically by doing this. Combine with [HybridPatches](https://github.com/15adhami/XmlExtensions/wiki/Hybrid-Patching) and [PatchDefs](https://github.com/15adhami/XmlExtensions/wiki/Custom-Patches-Using-PatchDefs) to make your mod even more easy to maintain.

## Speeding Up the Patch

Although the above patch works, it is a bit slow. In general, doing xpath lookups is slow, so we want to minimize the number of XPath lookups we do. We can use the `<mode>` parameter in the `ForEachLoop` to automatically extract the `defName`, allowing us to skip the `CreateVariable` and the additional XPath lookup:

```xml
<Operation Class="XmlExtensions.ForEachLoop">
    <xpath>Defs/ResearchProjectDef[techLevel="Neolithic"]/defName</xpath>
    <mode>InnerText</mode>  <!-- Store in InnerText of the node rather than the path -->
    <storeIn>name</storeIn> <!-- Store the defName in {name} -->
    <apply>
        <Operation Class="PatchOperationAdd">
            <xpath>Defs/ScenarioDef[defName="ExampleScenario"]/scenario/parts</xpath>
            <value>
                <li Class="ScenPart_StartingResearch">
                    <def>StartingResearch</def>
                    <project>{name}</project> <!-- Use the stored defName -->
                </li>
            </value>
        </Operation>
    </apply>
</Operation>
```