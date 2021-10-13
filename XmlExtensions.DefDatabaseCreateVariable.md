```xml
<Operation Class="XmlExtensions.DefDatabaseCreateVariable">
    <defType></defType>
    <defName></defName>
    <objPath></objPath>
    <storeIn></storeIn>
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseCreateVariable` is a patch operation that searches the DefDatabase for an object, and stores the value in a variable. It is similar to `XmlExtensions.CreateVariable`.

# Parameters

* `string defType`: The type of Def (ThingDef, etc).

* `string defName`: The defName of the Def.

* `string objPath`: The `objPatch` pointing to the object you want to store.

* `string storeIn`: The name of the variable that the value will be stored in.

* `XmlContainer apply`: These patches will be run after variable substitution.