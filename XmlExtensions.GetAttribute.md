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

# Example
Here is an example of printing the Name attribute of every Abstract AbilityDef:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>/Defs/AbilityDef[@Abstract="True"]</xpath>
    <storeIn>DEF</storeIn>
    <apply>
        <Operation Class="XmlExtensions.GetAttribute">
            <xpath>{DEF}</xpath>
            <attribute>Name</attribute>
            <storeIn>attr</storeIn>
            <apply>
                <Operation Class="XmlExtensions.Log">
                    <text>{attr}</text>
                </Operation>
            </apply>
        </Operation>
    </apply>
</Operation>
```