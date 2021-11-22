One of the many use cases for XML Extensions is to write autopatchers for your mod. Doing so will allow you to avoid having to manually write many patches.

For example, let's say that we are making a mod that adds a new scenario that starts off with every Neolithic research project. Normally to make this mod you must hand-write the list of all the vanilla Neolithic research, and conditionally patch others from other mods. With XML Extensions, you may use the patch operation `XmlExtensions.ForEach` (or any of its variations), to write autopatchers.

In this case, we need to iterate through every Neolithic ResearchProjectDef and use PatchOperationAdd to add it as a `ScenPart_StartingResearch` to the ScenarioDef. We will use [XmlExtensions.ForEach](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ForEach) for this. This operation will iterate through all the Neolithic ResearchProjectDefs, and at each iteration store the xpath of the ResearchProjectDef. We need to extract the defName of the ResearchProjectDef, so we will use [XmlExtensions.CreateVariable](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.CreateVariable) to get the defName and store it in a variable. Finally, we can do the `PatchOperationAdd`:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>Defs/ResearchProjectDef[techLevel="Neolithic"]</xpath>
    <!--Store the xpath into {path}-->
    <storeIn>path</storeIn>
    <apply>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{path}/defName</value>
            <!--Store the defName into {defName}-->
            <storeIn>defName</storeIn>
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
This was a simple example of an autopatcher, but it is possible to create more complex ones. You can also add settings to your SettingsMenuDef dynamically by doing this. If you need to extract many values using `CreateVariable`, you might want to use [XmlExtensions.AggregateValues](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.AggregateValues) to make the code cleaner. 