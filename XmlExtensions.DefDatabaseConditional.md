```xml
<Operation Class="XmlExtensions.DefDatabaseConditional">
    <defType></defType>
    <defName></defName>
    <objPath></objPath>
    <caseTrue>
        <!--Patch operation here-->
    </caseTrue>
    <caseFalse>
        <!--Patch operation here-->
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseConditional` is a patch operation that tests whether or not an object exists, and runs patch operations depending on the result. It is identical to `PatchOperationConditional`, but checks the DefDatabase instead.

# Parameters

* `string defType`: The type of Def you want to check (ThingDef, etc).

* `string defName`: The defName of the Def you want to check.

* `string objPath`: The `objPatch` pointing to the object you want to add test.

* `XmlContainer caseTrue`: If the object is found, these patches will be run.

* `XmlContainer caseFalse`: If the object is not found, these patches will be run.