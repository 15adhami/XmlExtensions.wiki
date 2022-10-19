```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplace">
    <objPath></objPath>
    <objPath2>default = null</objPath2>
    <value>
        <!--XmlNode here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationReplace` is a patch operation that replaces any object with another object in the DefDatabase. It behaves identically to `PatchOperationReplace`.

# Parameters
* `string objPath`: The `objPath` pointing to the objects you want to replace.

* `string objPath2`: The `objPatch` pointing to the objects you want to Add. Either provide this or `value`. (Can be used to Replace a Def with an existing Def in the products of a RecipeDef, for example)

* `XmlContainer value`: The XmlContainer that contains the objects (in XML format) you want to replace with. Either provide this or `objPath2`.

# Examples
Changing the joy value of beer:
```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplace">
    <objPath>ThingDef/[defName="Beer"]/ingestible/joy</objPath>
    <value>
        <joy>0.25</joy>
    </value>
</Operation>
```