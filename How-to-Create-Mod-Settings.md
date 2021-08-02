One of the main features of `XmlExtensions` is the ability to easily create and use mod settings, just through XML. You can use these settings in your C# code as you normally would, but you can also use them in your patch operations! Let's take a look at an example to see how:

Let's say that in your mod you are editing the cost of the recurve bow research project too 500 via the following patch operation:

```xml
<Operation Class="PatchOperationReplace">
    <xpath>Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</xpath>
    <value>
        <baseCost>500</baseCost>
    </value>
</Operation>
```

If you wanted to instead make it a mod setting which the user can edit, you first need to change the operation to this:
```xml
<Operation Class="XmlExtensions.UseSetting">
    <modId>exampleMod</modId>
    <key>cost</key>
    <defaultValue>500</defaultValue>
    <apply>
        <Operation Class="PatchOperationReplace">
            <xpath>Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</xpath>
            <value>
                <baseCost>{cost}</baseCost>
            </value>
        </Operation>
    </apply>
</Operation>
```