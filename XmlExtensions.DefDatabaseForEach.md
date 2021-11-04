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
`XmlExtensions.DefDatabaseForEach` is a patch operation that is similar to `XmlExtensions.ForEach`, but iterates over every Def of the given type in the DefDatabase, and stores the `defName` of the Def rather than an xpath.

# Parameters

* `string defType`: The type of Def (ThingDef, etc).

* `string storeIn`: The name of the variable you want to store the defName in.

* `XmlContainer apply`: An XmlContainer that contains the patches that will be run, after variable substitution.

# Example
Basic example of iterating through every ThingDef:
```xml
<Operation Class="XmlExtensions.DefDatabaseForEach">
    <defType>ThingDef</defType>
    <storeIn>var</storeIn>
    <apply>
        <Operation Class="SomeDefDatabaseOperation">
            <objPath>ThingDef/[defName="{var}"]</objPath> <!--Make any objPath using {var}-->
        </Operation>
    </apply>
</Operation>
```