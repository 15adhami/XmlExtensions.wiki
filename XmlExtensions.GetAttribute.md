```xml
<Operation Class="XmlExtensions.GetAttribute">
    <xpath></xpath>
    <storeIn></storeIn>
    <brackets>default = {}</brackets>
    <attribute></attribute>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.GetAttribute` is a patch operation that allows you to get an attribute of any `XmlNode` and store it into a variable to reference later. This can be useful to get the `Name` or `Class` of a node, for example.

# Parameters
* `string xpath`: xpath of the node you want to get the attribute of.

* `string storeIn`: This is name of the variable that the attribute will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `string attribute` The name of the attribute that you want to get.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the attribute. Then every operation defined in this container is applied.

# Example
Look [here](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#advanced-example).
