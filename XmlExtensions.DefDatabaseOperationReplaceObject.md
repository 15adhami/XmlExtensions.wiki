```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplaceObject">
    <defType></defType>
    <defName></defName>
    <objPath></objPath>
    <defType2></defType2>
    <defName2></defName2>
    <objPath2>default = null</objPath2>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationSetObject` is a patch operation that sets any object in the DefDatabase to another object contained in the DefDatabase. This operation is used to get around the fact that Def binding takes place only once. See examples for usage.

# Parameters

* `string defType`: The type of Def you want to modify (ThingDef, etc).

* `string defName`: The defName of the Def you want to modify.

* `string objPath`: The `objPatch` pointing to the object you want to replace.

* `string defType2`: The type of Def of the object you want to copy.

* `string defName2`: The defName of the Def you want to copy.

* `string objPath2`: The `objPath` pointing to the object you want to copy. If this is empty, then it will copy the entire Def.

# Examples
In this example, we will change the prerequisite research of Cocoa from TreeSowing to RecurveBow:
```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplaceObject">
    <defType>ResearchProjectDef</defType>
    <defName>Cocoa</defName>
    <objPath>prerequisites/[defName="TreeSowing"]</objPath> <!--prerequisites is a list of ResearchProjectDefs-->
    <defType2>ResearchProjectDef</defType2>
    <defName2>RecurveBow</defName2>
</Operation>
```