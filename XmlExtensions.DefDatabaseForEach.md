NOTE: This operation is being reworked

```xml
<Operation Class="XmlExtensions.DefDatabaseForEach">
    <defType></defType>
    <storeIn></storeIn>
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseForEach` is a patch operation that is similar to `XmlExtensions.ForEach`, but iterates over objects in the DefDatabase.

# Parameters

* `string objPath`: The objPath of the objects you want to iterate over.

* `string storeIn`: The name of the variable you want to store the objPath of the current iteration in.

* `XmlContainer apply`: An XmlContainer that contains the patches that will be run, after variable substitution.

# Example
Basic example of iterating through every ThingDef:
```xml
<Operation Class="XmlExtensions.DefDatabaseForEach">
    <objPath>ThingDef/*</objPath>
    <storeIn>path</storeIn>
    <apply>
        <Operation Class="SomeDefDatabaseOperation">
            <objPath>{path}/...</objPath> <!--Make any objPath using {path}-->
        </Operation>
    </apply>
</Operation>
```