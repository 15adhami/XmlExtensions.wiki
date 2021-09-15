```xml
<Operation Class="XmlExtensions.PatchOperationSortList">
    <xpath></xpath>
    <xpathLocal>default = null</xpathLocal>
    <nonNumeric>default = false</nonNumeric>
    <reverse>default = false</reverse>
</Operation>
```
# Description
`XmlExtensions.PatchOperationSortList` is a patch operation that sorts any list in XML.
 
# Parameters
* `string xpath`: The xpath of the list(s) you want to sort.

* `string xpathLocal = null`: This is the xpath that will be checked within each `<li>` nodes of the list. If you are sorting a direct list of values rather than a list of nodes, then leave this blank.

* `bool nonNumeric = false`: If this is true, then the values will be interpreted as strings and will be sorted in dictionary order instead.

* `bool reverse = false`: If this is true, the list will be sorted in descending order instead of ascending.

# Example
1. Here is an example of sorting a list of numbers:
```xml
<Operation Class="XmlExtensions.PatchOperationSortList">
    <xpath>Defs/ThingDef[defName="someDef"]/someList</xpath>
</Operation>
```
If the list of numbers was originally:
```xml
<someList>
    <li>3</li>
    <li>1</li>
    <li>2</li>
</someList>
```
It will now be:
```xml
<someList>
    <li>1</li>
    <li>2</li>
    <li>3</li>
</someList>
```