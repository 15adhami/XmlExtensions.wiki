```xml
<Operation Class="XmlExtensions.DefDatabaseCreateVariable">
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
* `string objPath`: The `objPatch` pointing to the object you want to store.

* `string storeIn`: The name of the variable that the value will be stored in.

* `XmlContainer apply`: These patches will be run after variable substitution.