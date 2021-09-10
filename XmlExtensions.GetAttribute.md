```xml
<Operation Class="XmlExtensions.GetAttribute">
    <xpath></xpath>
    <attribute></attribute>
    <storeIn></storeIn>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.XmlExtensions.GetAttribute` is a patch operation that finds the attribute in the node pointed to by an xpath, and stores it into a variable.

# Parameters
* `string xpath`: The xpath of the node you want to get the attribute of.

* `string attribute`: The name of the attribute you want to check.

* `string storeIn`: This is name of the variable that the attribute will be stored in.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

